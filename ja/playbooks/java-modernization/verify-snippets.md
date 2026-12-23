# verify スニペット — Java モダナイゼーション

verify.sh の各ゲートを本ドメインで実装する際のスニペット集。
（verify.sh の骨格・使い方は harness の verify.sh.template を参照）

## 共通設定

```bash
# JDKとロケールを固定する（システムデフォルトJDKや日本語ロケールでの実行を防ぐ）
export JAVA_HOME="${JAVA_HOME:-/Library/Java/JavaVirtualMachines/amazon-corretto-21.jdk/Contents/Home}"
export MAVEN_OPTS="-Duser.language=en -Duser.country=US"
MVN="${MVN:-mvn}"
```

## build ゲート

```bash
# ★ test-compile を含めること（DP-1）。compile はテスト残存を検出できない
BUILD_CMD="$MVN clean install -DskipTests"

# 期待成果物の例（war/jar）
EXPECTED_ARTIFACTS=(
  "$MODERNIZED/app/target/myapp.war"
  "$MODERNIZED/db-utils/target/db-utils.jar"
)
```

## smoke ゲート

```bash
# --- アプリ起動 + HTTP応答（コンテナプラグイン利用の例） ---
smoke_startup() {
  ( cd "$MODERNIZED" && $MVN jetty:run -pl app ) &   # またはコンテナへのwarデプロイ
  local pid=$!
  for i in $(seq 1 60); do
    code=$(curl -s -o /dev/null -w '%{http_code}' http://localhost:8080/<context>/ || true)
    if [ "$code" = "200" ] || [ "$code" = "301" ] || [ "$code" = "302" ]; then
      pass "startup: HTTP $code"; kill $pid; return 0
    fi
    sleep 2
  done
  fail "startup: no HTTP response"; kill $pid 2>/dev/null
}

# --- ユニットテスト（既存テスト資産がある場合は smoke 相当として毎回実行） ---
smoke_unittest() {
  ( cd "$MODERNIZED" && $MVN test -pl <module> ) && pass "unit tests" || fail "unit tests"
}
```

## integration ゲート（E2E: Selenium + ヘッドレスChrome）

```bash
# 例: 既存E2Eモジュールの実行（ビルド→E2E）
# 02-test/integration/e2e-selenium.sh として自己完結させる
( cd "$MODERNIZED" && $MVN clean install -DskipTests -pl db-utils,app && $MVN verify -pl it-selenium )
```

E2E基盤のモダナイズで必要になる典型変更（work-planのStepとして計上）:
- コンテナプラグイン: `jetty-maven-plugin` → `jetty-ee10-maven-plugin`、
  ゴール `start` → `start-war`（WARオーバーレイでは `start` はオーバーレイ内容を含まない）
- JNDI: `WEB-INF/jetty-env.xml` で定義（`jettyXmls` は無視されるコンテキストがある）
- WebDriver: Firefox → ヘッドレスChrome。Selenium 4 の Duration API
- Chromeオプション:
  ```java
  options.addArguments("--headless=new", "--no-sandbox", "--disable-dev-shm-usage",
                       "--disable-gpu", "--window-size=1920,1080", "--lang=en-US");
  ```
- プロパティのリソースフィルタリング（`${project.basedir}` 解決）を有効化

## 複数リポジトリ構成と診断マーカー走査

```bash
# 1システムが複数リポジトリで構成される場合（例: API と SPA が別リポジトリ）は全て列挙する。
# repository-inventory.md の repo-id と対応させること。
MODERNIZED_TREES=(
  "../api-modernized"
  "../web-modernized"
)

# 診断コードマーカー（DIAG-）の走査対象。Java なら実装ソースに絞ると速い
DIAG_SCAN_PATHS=(
  "app/src"
  "db-utils/src"
)
```

期待成果物・integration テストはリポジトリ横断で1つのリストにまとめる
（ゲートは「システムとして動くか」を見るため、リポジトリ単位に分割しない）。

## 機能欠落の機械検知

```bash
# 実ユーザー動線をブラウザで通す E2E。UI描画型アプリでは必須（DP-5）
REQUIRE_GOLDEN_PATH=1
GOLDEN_PATH_TESTS=(
  "02-test/integration/e2e-golden-path.sh"   # 登録→ログイン→主要CRUD→表示
)

# コミット済みコードに現れてはならないパターン（意図せぬスタブ化の第二の網）
# 一時的なものには `// STUB-<id>:` を付ける（repo-sync ゲートが検出する）
FORBIDDEN_PATTERNS=(
  "not implemented"
  "TODO: *implement"
  "return null; *// *(temporary|stub|mock)"
)
# テストコードは除外する（テストのモックは正当）
FORBIDDEN_SCAN_PATHS=(
  "app/src/main"
)
```

**誤検知しやすいパターンの扱い:**

| パターン | 注意 |
|---------|------|
| `UnsupportedOperationException` | 不変コレクション等で正当に使われる。使うなら対象パスを絞る |
| `mock` | テストコードでは正当。`FORBIDDEN_SCAN_PATHS` を `src/main` に限定する |
| `@Disabled` / `@Ignore` | テスト無効化の検出には有用だが、恒久的な skip は理由コメント必須という別ルールで扱う |

golden-path E2E の最小構成（`02-test/integration/e2e-golden-path.sh`）:

```bash
#!/bin/bash
# 実ブラウザで実ユーザー動線を通す。build/unit/smoke では捕まらない
# 「例外なし・HTTP 200・画面が空」を検出するための一級の検証。
set -e
cd "${MODERNIZED:-../<PRODUCT>-modernized}"
JAVA_HOME="${JAVA_HOME:?}" mvn -q clean install -DskipTests -pl db-utils,app
JAVA_HOME="${JAVA_HOME:?}" mvn -q verify -pl it-selenium
```

E2E は**非空アサーション**を必ず含める（描画されたことまで確認する）。
「HTTP 200 が返った」は描画の証拠にならない。

## nonfunc ゲート（opt-in）

```bash
# --- メモリ/GC観測（長時間 — AIがバックグラウンド実行＋ログ監視で対応可） ---
# 例: 起動後に負荷をかけ、jstat でGC統計・ヒープ推移を記録して baseline と比較
nonfunc_gc() {
  jstat -gcutil <pid> 10000 60 > /tmp/gc-current.txt
  # 02-test/test-results/baseline/ と比較
}
```

## 計装（Phase 5）

手順の全体は harness の skills/migration-observability を参照。ここには Java 固有の付け方だけを書く。

自動計装は OpenTelemetry の Java エージェントを使う。アプリのコードは変えない。

```bash
# エージェントの jar はプロジェクトの外に置き、版を固定して ADR に記録する
export OTEL_JAVAAGENT="${OTEL_JAVAAGENT:-$HOME/.otel/opentelemetry-javaagent.jar}"
export OTEL_SERVICE_NAME="<service.name>"
export OTEL_EXPORTER_OTLP_ENDPOINT="http://127.0.0.1:4318"
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
# アプリを起動する JVM に付ける（例: java -javaagent:"$OTEL_JAVAAGENT" -jar app.jar）
```

**エージェントは、アプリを動かす JVM だけに付ける。** `JAVA_TOOL_OPTIONS` で渡すと、
そのシェルから起動するすべての JVM（Maven 本体、テストの JVM）に付くため、ビルドやテストクライアントの
スパンが同じ `service.name` で混ざる。golden-path がコンテナプラグインでアプリを Maven と同じ JVM で
起動する構成では、計装の検査のときだけアプリを別の JVM で起動するか、検査するスパン名を
アプリ側のもの（HTTP のルートなど）に絞る。

コンテナプラグインで起動する例（Apache Roller の `mvn jetty:run` で確かめた形）。
エージェントは、アプリを起動する Maven の `MAVEN_OPTS` にだけ渡し、テストを流す Maven には渡さない。
この形で、届いたスパンは `OTEL_SERVICE_NAME` のものだけになり、テストの JVM のスパンは混ざらなかった。
一方で、jetty:run ではアプリが Maven と同じ JVM で動くので、skill の手順 3 のコンソールの確認では、テスト用のハーネスの出力も混ざる（Apache Roller では、テスト用の Derby を止める `DerbyLifeCycle` のスタックトレース 9 行が混ざった）。
これはアプリのログではないので、確認の対象から外す。

```bash
# アプリ（jetty:run）の JVM にだけ付ける。NO_AGENT=1 のときは付けない（否定テスト）
agent=""; [ "${NO_AGENT:-0}" != "1" ] && agent="-javaagent:$OTEL_JAVAAGENT"
( cd "$MODERNIZED" && MAVEN_OPTS="$agent" exec mvn -B -q jetty:run ) > jetty-run.log 2>&1 &
# テスト側の Maven には MAVEN_OPTS を渡さない
( cd "$MODERNIZED/<E2E のモジュール>" && env -u MAVEN_OPTS mvn -B -q verify )
```

否定テストでは `NO_AGENT=1` で `-javaagent` を外して流し、golden-path は通るのに検査が FAIL することを確かめる。

アプリをコンテナで起動する例（skill の手順 4「アプリをコンテナで動かす場合」）。
エージェントの jar はイメージに入れず、実行用のコンテナに読み取り専用でマウントし、`JAVA_TOOL_OPTIONS` で付ける。
ホストで `JAVA_TOOL_OPTIONS` を使うと、そのシェルから起動するすべての JVM に付いてしまうが、コンテナの中の JVM はアプリだけなので、ビルドやテストの JVM のスパンは混ざらない。
この形は、JPetStore を移行した Spring Boot のアプリを Finch 1.14.1（macOS）で動かして確かめた。
下のコマンドは例であり、細部（マウントや環境変数の書き方）はこのとおりの形では確かめていないので、使う実行環境の文書で確かめる。

```bash
# NO_AGENT=1 のときは付けない（否定テスト）
agent_opts=()
[ "${NO_AGENT:-0}" != "1" ] && agent_opts=(--mount "type=bind,source=$OTEL_JAVAAGENT,target=/otel/agent.jar,readonly" \
  -e JAVA_TOOL_OPTIONS=-javaagent:/otel/agent.jar)
# 送り先などの OTEL_* は、検査スクリプトが export した値をそのまま渡す（-e に値を書かないと、ホストの値が渡る）
"$CONTAINER_CLI" run -d --name app --network "$LGTM_NETWORK" -p 127.0.0.1:8080:8080 ${agent_opts[@]+"${agent_opts[@]}"} \
  -e OTEL_SERVICE_NAME -e OTEL_EXPORTER_OTLP_ENDPOINT -e OTEL_EXPORTER_OTLP_PROTOCOL -e OTEL_METRIC_EXPORT_INTERVAL \
  "<アプリのイメージ>"
# 動線を流した後に、stdout だけを APP_LOG に受け、stderr は別のファイルに受ける
# JVM の起動時の行（Picked up JAVA_TOOL_OPTIONS など）は stderr に出るので、混ぜると OBS-6 が FAIL する
"$CONTAINER_CLI" logs app > "$APP_LOG" 2> app-stderr.log
```

アプリのログを JSON Lines にする（OBS-6）。
Spring Boot の構造化ログが使えるなら、それを第一の選択肢にする。
`application.properties` に `logging.structured.format.console=logstash` を足すだけで済み、依存の追加は要らない（ファイルに出す場合は `logging.structured.format.file`。形式は `logstash` のほかに `ecs` と `gelf` がある）。
Spring Boot の文書によると、この3つの形式はどれも MDC の値をすべて JSON に入れるので、エージェントが MDC に入れる `trace_id` と `span_id` も欄として出る。
JPetStore を移行した Spring Boot 4.1.2 のアプリでは、この1行で OBS-6 が PASS した。
構造化ログは Spring Boot 3.4 で入った（ https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.4-Release-Notes ）。

Spring Boot を使わない場合や、log4j2 を直接設定している場合は、log4j2 の `JsonTemplateLayout` を使い、エージェントが MDC（ThreadContext）に入れる
`trace_id` と `span_id` を欄として出す。依存の `log4j-layout-template-json` が必要である。
既存のテキストのログを読む処理（テストなど）があるときに、置き換えるか別のファイルとして足すかは、skill の手順 3 に従って決める（Apache Roller では、別のファイルとして足す形と、`roller.log` を置き換えて読む側のテストを JSON に対応させる形の両方を試した）。

```xml
<!-- 依存（pom.xml）: org.apache.logging.log4j:log4j-layout-template-json（log4j2 と同じ版） -->
<File name="appJson" fileName="${logging.dir}/app.jsonl">
    <JsonTemplateLayout>
        <EventTemplateAdditionalField key="trace_id" format="JSON" value='{"$resolver": "mdc", "key": "trace_id"}'/>
        <EventTemplateAdditionalField key="span_id" format="JSON" value='{"$resolver": "mdc", "key": "span_id"}'/>
    </JsonTemplateLayout>
</File>
```

Logback を使う場合も、エージェントは MDC に同じ名前の欄を入れる。JSON のエンコーダーの選び方は Logback 側の文書で確かめる。

JPA の実装に EclipseLink を使う場合は、次の2点を確かめる（どちらも Apache Roller で観測した）。

- `eclipselink.logging.exceptions=true` を明示する。
  明示しないと、EclipseLink の SLF4J のロガーは例外をオブジェクトではなく文字列だけで渡すので、ログに `exception.type` が付かず、OBS-5 が FAIL する。
  Roller では、OBS-5 の判定の件数が未設定では 0 件で FAIL し、true にすると 11 件になって PASS した。
  Javadoc では既定値が true とされているが、この観測とは食い違う
- EclipseLink のログ（`eclipselink.logging.*` の logger）が、log4j2.xml の logger の設定に当てはまらず、コンソールにだけ出ることがある。
  手順 3 の確認で見つかったら、log4j2.xml でその logger を同じ出し先にまとめる

CloudWatch RUM のスニペットは、JSP / Thymeleaf などの共通レイアウトに1か所だけ置き、
設定値（App monitor の ID）があるときだけ描画する。
