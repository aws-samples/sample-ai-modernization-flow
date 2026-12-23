---
name: migration-observability
description: Phase 5（稼働検証）の Step 5a で、移行済みのアプリに OpenTelemetry の計装（トレース、ログ、メトリクス）と（画面を配信するアプリでは）CloudWatch RUM のスニペットを入れ、ローカルの collector が受け取ったテレメトリとアプリのログを、計装の受け入れ検査（OBS-1 から OBS-8）で機械的に判定する手順であり、計装方式と RUM の要否の判定、ログの出し先と JSON Lines 化、ログとメトリクスの基準、例外の動線の選び方、検査スクリプトの雛形、否定テスト、verify.sh への登録を扱うので、Phase 4 の完了後に計装、観測性、トレース、ログ、メトリクス、RUM、OpenTelemetry に取りかかるときと、計装の検査が落ちたときに参照する。
---

# 計装（Phase 5 の Step 5a）

移行済みのアプリが動いたときの内部状態を、トレース、ログ、メトリクスとして観測できるようにする手順である。
本 skill の範囲は**ローカルの単一ホストで完結する**。
クラウドへのデプロイと、クラウド側のバックエンド（CloudWatch / X-Ray）への送信は、後続の Step で扱う。

ローカルで先に検査する理由は2つある。
1つ目に、計装の漏れはクラウドに上げてから見つけると構築とデプロイのやり直しになる。
2つ目に、受信したテレメトリをファイルに書き出して照合すれば、クラウドへの問い合わせの遅れに左右されない決定論的なゲートにできる。
アプリ側は OTLP で送るだけにしておけば、送り先の collector は設定で入れ替えられる。

## 計装の受け入れ検査（Step 5a の完了条件）

Step 5a の完了は、次の8項目がすべて PASS か WAIVED（見送りを記録した項目）になったことで判定する。
人が目で確かめる項目は置かない。
すべてが PASS か WAIVED になったら、後続の Step（AWS の PoC 環境へのデプロイと負荷テスト）に進む。

| ID | 確かめること | 判定 | データ |
|----|------------|------|-------|
| OBS-1 | 動線の各段階のスパンがある | `EXPECTED_SPANS` がすべてある | `telemetry.jsonl` |
| OBS-2 | スパンがつながっている | 期待するスパンの親が、空（根）か、同じファイルにあるスパンを指している | `telemetry.jsonl` |
| OBS-3 | ログが OTLP で届く | 対象サービスのログが1件以上ある | `telemetry.jsonl` |
| OBS-4 | ログとトレースが相関している | span ID を持つログが1件以上あり、その span ID がすべて実在するスパンを指している | `telemetry.jsonl` |
| OBS-5 | 例外時にログを出している | 例外の動線で、ERROR 以上のログに `exception.type` の属性と span ID があり、同じトレースに ERROR 状態のスパンがある | `telemetry.jsonl` |
| OBS-6 | アプリのログが JSON Lines である | アプリのログファイルの全行が JSON として読め、`trace_id` と `span_id` を持つ行がある | アプリのログファイル |
| OBS-7 | 受け付けるリクエストの RED が取れている | `http.server.request.duration` に、`EXPECTED_SPANS` の HTTP の段階と同じメソッドとルートのデータ点がある | `telemetry.jsonl` |
| OBS-8 | メトリクスの属性の値の種類が限られている | メトリクスのデータ点があり、`url.path`、`url.full`、`url.query`、`user.*`、`session.*`、`enduser.*` の属性がない | `telemetry.jsonl` |

FAIL した項目は、計装かアプリの不足を指している。
FAIL したときの進め方は「FAIL したとき」の節に従う。

## FAIL したとき

FAIL は、計装の実装漏れが見つかったことを意味する。
次の順に進める。

1. **原因を分類する（Tier 0）。**
   テレメトリ、アプリのログ、コードから原因を調べ、下の表の3つのどれにあたるかを決める。
   根拠として、コードの `path:line` と、観測したテレメトリ（該当するスパンやログの抜粋）を添える。
   1つの FAIL が複数の分類にあたることもある。その場合は分類ごとに扱う。
2. **見つかった漏れを移行対応台帳に起こす。**
   `01-plan/adaptation-ledger.md` の台帳に、分類ごとに1行を足す。
   観点の欄には OBS の ID を書き、処理区分は `未対応` から始める。
   例: `| AP-12 | OBS-5 | 3 | app/.../PageServlet.java:480 | 未対応 | |`
3. **分類に応じて直すか止まる。**

   | 分類 | 例 | 扱い |
   |------|----|------|
   | 計装の設定の不足 | エージェントの付け先の誤り、exporter が無効、送信間隔が長い、ログのレイアウトが未適用 | Step 内の作業として直す（Tier 0）。アプリのコードは変えない |
   | 出し方の不足 | 例外をメッセージの文字列にだけ書き、例外のオブジェクトをログのライブラリに渡していない。メトリクスに具体的な URL を属性として付けている | 修正の差分を AI が作り、根拠を添えて承認を得てから直す（Tier 2） |
   | アプリの振る舞いの問題 | エラーを握りつぶして正常の応答（200、302）を返している。失敗が応答にもスパンにも現れない。または、例外をアプリが記録せずにコンテナ（Web サーバー）に任せており、例外が 500 の応答とスパンにだけ現れて、アプリのログに残らない | ADR のドラフトを添えて止まる（HOLD-2）。応答の状態コードを変えることは外部に公開している I/F の変更にあたるので、直すか見送るかは人が決める |

4. **直したら、回帰を確かめてから検査を流し直す。**
   Phase 4 の完了後にアプリのコードや設定を変えたことになるので、先に `./verify.sh` の全体を流し、既存のゲートに回帰がないことを確かめる。
   そのうえで受け入れ検査を流し直し、PASS したら台帳の行を `対応済` にする。
   否定テストの記録（`docs/decisions/decisions.md` の「否定テストの記録」節）には、台帳の行の ID で残す。
5. **見送る場合は、項目ごとに記録する。**
   人が見送りを決めたら、ADR に理由を書き、`docs/decisions/decisions.md` に次の形のマーカーを1行置く。
   台帳の行は `対応不要` にし、理由の欄に ADR の番号を書く。

   ```
   <!-- OBS-WAIVED: OBS-5 — ADR-7 -->
   ```

   `otel-check.sh` は、このマーカーがある項目を FAIL ではなく WAIVED と表示し、終了コードを FAIL にしない。
   ほかの項目の検査はそのまま続く。
   検査全体を `OBSERVABILITY_TESTS` から外すと、残りの項目の検査も失われるので、見送りはこのマーカーで項目ごとに行う。

同じ FAIL について仮説を3つ試しても原因を絞れない場合は、HOLD-4 として止まる（skills/migration-troubleshooting）。

## メトリクスの基準

出力するメトリクスは、次の4つの層で決める。
Step 5a で検査するのは層1だけである。

| 層 | 何を測るか | 根拠になる考え方 | Step 5a での扱い |
|----|----------|---------------|---------------|
| 1. 受け付けるリクエスト | 件数、エラー、所要時間 | RED（Rate、Errors、Duration） | OBS-7 で検査する。`http.server.request.duration` に、ルート、メソッド、状態コードが付いていること |
| 2. 実行環境 | CPU、メモリ、GC、スレッド | USE（Utilization、Saturation、Errors） | 検査しない。言語の実行時メトリクス（JVM の GC やヒープなど）は自動計装が出すのでそのまま出し、コンテナの資源はデプロイ先（ECS の Container Insights など）で取る |
| 3. 依存先の呼び出し | DB や外部 API の所要時間 | RED を依存先に当てはめたもの | 検査しない。呼び出しごとの所要時間はスパンで見られる |
| 4. 業務の指標 | 動線の段階ごとの成果（記事の公開数など） | CUJ | Step 5a では作らない。CUJ を選ぶ後続の Step で、SDK による計装として決める（アプリのコード変更なので HOLD-7） |

どの層でも、メトリクスの属性には値の種類が限られるものだけを使う（具体的な URL、ユーザー ID、セッション ID は使わない）。
値の種類が増えると、保存先の費用と負荷が増えるからである（OBS-8）。

自動計装のメトリクスの送信間隔は、既定では 60 秒（`OTEL_METRIC_EXPORT_INTERVAL=60000`）である。
短い動線では送信が間に合わないことがあるので、検査では 5 秒に縮める。

Step 5a では、手順 1 で選んだ計装（自動計装、または SDK と計装ライブラリ）が出すメトリクスだけを使い、メトリクスのためにアプリのコードを足さない。
AIMF は移行を前提にしており、このフェーズでは観測のための出力をアプリに足さないためである（新しいログを足さないこと、トレースを手順 1 で選んだ計装だけにしてスパンを手で足さないことと同じ方針である）。
業務の指標（層 4）と、属性を増やしたメトリクスは、PoC の後に利用者が決める。
そのときは、AWS Observability Best Practices の CloudWatch メトリクスの指針（ https://aws-observability.github.io/observability-best-practices/ja/solutions/cloudwatch-metrics/ ）に沿い、業務の目標からメトリクスを逆算し、境界のない値を属性にせず、高カーディナリティの文脈はログの欄かスパンの属性に置く。

## ログの基準

アプリが出すログは、次の基準に照らして見る。
Step 5a で検査するのは、1 のうち例外の動線の分（OBS-5）だけである。

| 何を | 基準 | Step 5a での扱い |
|-----|-----|---------------|
| 1. 捕捉した例外 | ERROR 以上で、例外のオブジェクトをログのライブラリに渡して出す（`exception.type` とスタックトレースが付く） | 例外の動線は OBS-5 で検査する。ほかの処理は、見つけたら下の扱いにする |
| 2. 受け付けなかった入力と、処理を続けたエラー | 理由と一緒に WARN 以上で出し、黙って捨てない | 検査しない。見つけたら下の扱いにする |
| 3. 資格情報と個人情報（パスワード、トークン、メールアドレスなど） | 出すかどうかと、出す場合にどこで隠すか（アプリで出さない、デプロイ先でマスクする）を、利用者が決める | 検査しない。見つけたら下の扱いにする |

移行元のアプリが持っていたログの出し方を、足りない場合も出しすぎの場合も直すことは、Step 5a の範囲ではない。
基準に合わないログを見つけても、AI は出力を足すことも、止めることも、レベルを変えることもしない。
移行対応台帳に1行を起こし（観点の欄には「ログの基準」と書く）、どこで何をどう出すかの改善案を添えて人に示す。
直すかどうかは人が決める（アプリのコードの変更なので Tier 2）。
例として、検索の構文の誤りを記録せずに捨てている処理は 2 にあたる。

3 の改善案には、アプリで出さない方法と、デプロイ先でマスクする方法（CloudWatch Logs のロググループのデータ保護ポリシーなど。 https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/mask-sensitive-log-data.html ）の両方を選択肢として挙げる。
データ保護ポリシーがマスクするのは、ポリシーを設定した後に取り込まれたログだけなので、マスクを選ぶ場合は、最初のデプロイより前にポリシーを設定する必要がある。
ローカルの LGTM と `telemetry.jsonl` には、マスクされない値が届く。
LGTM が受け取ったデータはコンテナの中にあって止めると消え、`telemetry.jsonl` は記録リポジトリの外の一時ディレクトリにあるので、どちらもコミットされない。

## 前提

- Phase 4 を完了している（`./verify.sh` 全PASS、移行完了宣言の独立検証の記録あり）
- golden-path E2E が `GOLDEN_PATH_TESTS` に登録され、PASS している。計装の検査はこの動線を流してテレメトリを集める
- ローカルにコンテナの実行環境（Docker、Finch、Apple `container` のいずれか。手順 4 の表）と `jq` がある。無ければ導入を利用者に依頼する（HOLD-6 と同じく、ホストへの導入は利用者の操作である）
- コンテナの実行環境のディスクに、空きがある（目安 5 GB 以上。手順 4 の「ディスクの空き」）

## 手順

### 1. 計装方式を決める（HOLD-7）

計装はアプリの起動構成か依存関係を変える。
以後の運用に持続的な制約を課すので、ADR ドラフトを添えて止まる。
移行先ごとの手段は Playbook の `verify-snippets.md` の「計装（Phase 5）」節にある。

| 方式 | 内容 | ADR に書くこと |
|------|------|--------------|
| 自動計装 | 言語の自動計装（Java エージェントなど）を起動時に付ける。アプリのコードは変えない | 付け方（起動引数、環境変数）、エージェントの版と置き場所 |
| SDK による計装 | アプリに SDK の依存を足し、起動時に初期化する | 追加する依存と版、初期化の位置 |
| 計装しない | 移行先の言語に公式の OpenTelemetry 実装が無いなど | 理由と、代わりに何で観測するか（ログ、プロセスの統計など） |

どの方式でも、OTLP の送り先は既定値に頼らず環境変数で明示する。
既定値は実装や版によって文書化の度合いが違い、暗黙の値に頼ると送り先の取り違えに気づけない。

```bash
export OTEL_SERVICE_NAME="<service.name>"
export OTEL_EXPORTER_OTLP_ENDPOINT="http://127.0.0.1:4318"
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
```

`OTEL_EXPORTER_OTLP_ENDPOINT` は基底の URL として扱われ、トレースは `v1/traces` を付けたパスに送られる。
シグナル別の変数（`OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` など）はそのままの URL として使われ、パスは補われない。

### 2. CloudWatch RUM の要否を決める

ブラウザに HTML と JS を配信するアプリ（サーバー側テンプレート、SPA）だけが対象である。
CLI、デーモン、API だけのアプリは「対象外」として、理由を worklog に記録する。

対象なら、スニペットをページの共通レイアウトに1か所だけ入れる。
アプリのコード変更なので、差分を示して承認を得てから入れる。
スニペットは**設定値（App monitor の ID など）があるときだけ描画する**形にする。
App monitor はクラウド側のリソースであり、この Step では作らないためである。
ローカルでは仮の ID を設定して、配信される HTML にスニペットが含まれることだけを検査する。
データが届くかどうかは、デプロイ後の Step で確かめる。

後続の Step でフロントエンドとバックエンドのトレースをつなぐ場合は、スニペットの設定で `enableXRay: true` にし、`http` のテレメトリの設定の中で `addXRayTraceIdHeader` を有効にする（例：`['http', { addXRayTraceIdHeader: [/バックエンドの URL の正規表現/] }]`）。
`addXRayTraceIdHeader` には、バックエンドの URL に一致する正規表現の配列を渡し、ほかのサイトへのリクエストにヘッダーを付けないようにする。
設定の項目は aws-rum-web の文書（ https://github.com/aws-observability/aws-rum-web/blob/main/docs/configuration.md ）で確かめる（v3.2.1 で確認）。

バックエンドは OpenTelemetry で計装しているので、既定（`OTEL_PROPAGATORS=tracecontext,baggage`）では `X-Amzn-Trace-Id` ヘッダーを読まず、`traceparent` ヘッダーだけを読む。
そのため、RUM の設定で `enableW3CTraceId: true` にして `traceparent` を送るか、バックエンドの `OTEL_PROPAGATORS` に `xray` を足すかを、後続の Step で決める。
どちらの場合も、バックエンドの CORS で、送るほうのヘッダー（`traceparent` か `X-Amzn-Trace-Id`）を許可しないと、クロスオリジンのリクエストが失敗する。

### 3. アプリのログの出し先を決め、JSON Lines にする（OBS-6）

アプリ自身が書き出すログを、1行が1つの JSON オブジェクトになる形にし、`trace_id` と `span_id` の欄を持たせる。
デプロイ先でログを検索するときに、欄で絞り込め、トレースとつなげられるようにするためである。
ログのライブラリの設定と依存を変えるので、差分を示して承認を得る（Tier 2）。
ライブラリごとの書き方は Playbook の `verify-snippets.md` にある。

先に、デプロイ先でアプリのログをどこに出すかを決め、手順 1 の ADR に書く。
OBS-6 は、ここで決めた出し先のログを読む。
ローカルで検査したログと、デプロイ先で集めるログが別物になると、OBS-6 の PASS がデプロイ先のログについて何も示さないからである。

| 出し先 | 向く場面 | OBS-6 が読むもの |
|-------|---------|---------------|
| stdout | コンテナで動かし、ログをコンテナの実行環境に集めさせる（ECS の awslogs ドライバーは stdout と stderr だけを送り、コンテナの中のファイルは送らない） | 動線のスクリプトが受けたアプリの stdout のファイル（`APP_LOG` で指す） |
| ファイル | ホストで動かし、エージェントがファイルを読んで送る | そのファイル（`APP_LOG` で指す） |
| OTLP だけ | ログを collector に送り、アプリはどこにも書かない | 読むものがない。OBS-6 は見送り、理由を ADR に書く（OTLP のログは OBS-3 と OBS-4 で検査している） |

stdout に出す場合は、golden-path と例外の動線のスクリプトが、アプリの stdout を `APP_LOG` のファイルに受ける（リダイレクトする）ようにする。

既存のテキスト形式のログを、運用やテストが読んでいることがある（セットアップ用のトークンをログから読むテストなど）。
その場合の扱いは次の2つで、どちらにするかは差分を示して承認を得て決める。

- 置き換える：既存のログを JSON Lines に置き換え、ログを読む側（テストなど）を JSON に対応させる。ログは1本になる
- 足す：既存のログを残し、JSON Lines のログを別の出し先として足す。読む側は変えずに済むが、ログが2本になり、デプロイ先でも両方を扱うことになる

読む側がリポジトリの中のテストだけなら、置き換えるほうを先に検討する。
ログが2本あると、デプロイ先でどちらを正とするかを決め、両方の保持と検索を設定することになるからである。

フレームワーク、ORM、Web サーバーは、アプリとは別の logger でログを出すことがある。
golden-path と例外の動線を流したときのコンソールの出力を見て、`APP_LOG` に無い ERROR やスタックトレースがコンソールにだけ出ていないかを確かめる。
出ていたら、その logger をログのライブラリの設定で同じ出し先にまとめる（計装の設定の不足として扱う）。
アプリとテスト用のハーネス（組み込みの DB の起動と停止など）が同じプロセスで動く場合は、コンソールにハーネスの出力も混ざる。
logger の名前やクラス名でハーネスの出力を見分けて対象から外し、外した行とその理由を `02-test/test-results/` に記録する。
出し先が stdout のときは、コンソールに JSON でない行が混ざると OBS-6 が FAIL するので、同じ確認になる。

検査は、`APP_LOG` で指定したファイルを読む。

### 4. ローカルの受け口（LGTM）を用意する

Grafana の公式イメージ `docker.io/grafana/otel-lgtm` を使う。
1つのコンテナに OpenTelemetry Collector（contrib のディストリビューション）、Tempo（トレース）、Loki（ログ）、Prometheus（メトリクス）、Grafana が入っている。
中の collector が OTLP で受け取ったテレメトリを各バックエンドに送るので、3つのシグナルを Grafana で目で見られる。
このイメージは開発とテスト向けとされており、本番の受け口には使わない。
イメージのタグは版を固定し、`02-test/test-procedures.md` の前提条件に記録する。
中の collector の版はイメージのタグで決まるので、起動ログの `Running OpenTelemetry Collector v<版>` から読み取って同じ場所に記録する（`0.40.0` では v0.164.0 だった）。

ゲートの判定に使うのは、中の collector に `fileexporter` を足して書き出したファイルだけである。
Grafana で見ることは判定の条件ではない。
`fileexporter` を足すには、中の collector の既定の設定に、次の差分の設定を重ねる（`--otelcol-config=<ファイル>` で渡すと、既定の設定と合わせて読み込まれる）。

```yaml
# 02-test/observability/otelcol-file.yaml（LGTM の中の collector の既定の設定に重ねる差分）
exporters:
  file:
    path: /out/telemetry.jsonl
    flush_interval: 1s
service:
  pipelines:
    traces:  { exporters: [otlp_http/traces, file] }
    metrics: { receivers: [otlp], exporters: [otlp_http/metrics, file] }
    logs:    { exporters: [otlp_http/logs, file] }
```

pipeline の exporter の一覧は、重ねると置き換わる。
そのため、各バックエンドへ送る既定の exporter（`otlp_http/traces` など）も書き写している。
これらの名前は LGTM の既定の設定（LGTM のリポジトリの `docker/otelcol-config.yaml`）にあるもので、LGTM の版を上げると変わることがある。
版を上げたら既定の設定と照らし合わせ、検査と否定テストを流し直す。

メトリクスの受け口を `otlp` だけにしているのは、既定では collector 自身のメトリクスを毎秒取り込んでいるからである。
そのままでは、ファイルが膨らむうえ、計装が欠けていてもファイルが空にならず、否定テスト（手順 8）の判定が成り立たない。

出力は、1バッチを1行とする改行区切りの OTLP JSON である（1行が1スパンではない）。
`fileexporter` の安定度はトレース、メトリクス、ログのいずれも alpha なので、中の collector の版が変わったら検査を流し直す。
コンテナの実行ユーザーが root でない場合があるので、出力先のディレクトリに書き込み権限があることを確かめる。

LGTM に付属の起動スクリプト（`run-lgtm.sh`）は使わない。
このスクリプトはポートを `-p 3000:3000` の形で公開し、ホストのすべてのアドレスから Grafana と OTLP の受け口に到達できるようにしてしまう。
検査スクリプトは、4318 番（OTLP）と 3000 番（Grafana）を `127.0.0.1` にだけ公開する。

#### コンテナの実行環境

検査スクリプトは、コンテナを動かすコマンドを `CONTAINER_CLI` で受け取る。
読み取り専用のマウントは `--mount type=bind,source=...,target=...,readonly` で書く。
`-v <src>:<dst>:ro` の書き方が使えるかは実行環境ごとに文書の記載が違うためである。

| 実行環境 | `CONTAINER_CLI` | 検証 |
|---------|----------------|------|
| Apple `container`（macOS 26、Apple silicon） | `container` | macOS 26.7.3 で確認済み。既定のメモリ（1G）では足りないので、`-m 4g` を付ける |
| Finch | `finch` | Finch 1.14.1、macOS 26.7.3、Apple M4 で確認済み（LGTM 0.41.2） |
| Docker | `docker` | Docker 25.0.18、Amazon Linux 2023（x86_64）で確認済み（LGTM 0.40.0）。OTLP を送るテスト用のアプリを、ホストとコンテナの両方で動かして確かめた |

Windows のホストは未検証である。
Finch は `run -d` と `--rm` を同時に受け付けない（`flags -d and --rm cannot be specified together`）。
そのため検査スクリプトは `--rm` を使わず、起動の前と判定の後に `"$CLI" rm -f aimf-lgtm` でコンテナを消す。

#### ネットワークのアドレスの範囲

コンテナのネットワークのアドレスがプライベートアドレスの範囲にないと、LGTM の中の Pyroscope が `no private IP address found, and explicit IP not provided` というエラーで終了し、LGTM のコンテナも止まる。
Docker の `daemon.json` の設定で `240.10.0.0/24` が割り当てられていた環境で観測した。
この場合は、プライベートアドレスの範囲を指定してネットワークを作り（`docker network create --subnet 192.168.250.0/24 <名前>`）、その名前を `LGTM_NETWORK` で検査スクリプトに渡す。
アプリをホストで動かすときは、`OTLP_ENDPOINT=http://127.0.0.1:4318` も渡す。
`LGTM_NETWORK` を渡すと、送り先の既定が LGTM のコンテナあてに変わり、ホストのアプリからは届かなくなるためである。
Pyroscope のエラーは、LGTM のコンテナに環境変数 `ENABLE_LOGS_PYROSCOPE=true` を渡すとログに出る。

#### ディスクの空き

LGTM のイメージは、展開後に約 2.5〜2.7 GB ある（0.40.0 で約 2.5 GB、0.41.2 で約 2.7 GB）。
LGTM を取得する前に、コンテナの実行環境のディスクの空きを確かめる。
空きの目安は 5 GB 以上である。
これは、LGTM のイメージ（約 2.7 GB）と、golden-path のブラウザのイメージ（ある案件で約 2.6 GB）を足した観測からの推定である。

Finch と Apple `container` は、ホストの空きとは別に、コンテナの実行環境の側のディスクが尽きることがある（Finch の VM のディスクの既定は 50GB）。
ディスクが尽きても LGTM の起動は通り、その後に作るコンテナ（golden-path のブラウザなど）が `no space left on device` で失敗する。
そのため、症状は golden-path の失敗として見える。

| 実行環境 | 空きか使用量の確かめ方 | 消せるものを消す操作 |
|---------|-------------------|------------------|
| Finch | `LIMA_HOME=/Applications/Finch/lima/data /Applications/Finch/lima/bin/limactl shell finch df -H`（Finch の文書の「Disk Management」） | `finch image prune`、`finch image prune --all`、`finch system prune` |
| Apple `container` | `container system df`（使用量と、消せる量。空きそのものは表示しない） | `container image prune`、`container image rm <イメージ>` |
| Docker | 未検証 | 未検証 |

空きが足りないときは、エージェントはイメージなどを消さずに止まる（HOLD-6）。
消せるもの（使っていないイメージなど）の一覧と、それぞれの大きさを示し、消すかどうかを人に決めてもらう。
消す操作は利用者が行う。
案件で使っているイメージ（golden-path のブラウザ、アプリ、LGTM など）を消すと、取り直しに時間がかかるので、一覧ではそれらを分けて示す。

#### アプリをコンテナで動かす場合

検査スクリプトの既定は、アプリをホストで動かし、`http://127.0.0.1:4318` に送る形である。
アプリをコンテナで動かすと、コンテナの中の `127.0.0.1` はアプリ自身を指すので、テレメトリが LGTM に届かない。
その場合は、アプリと LGTM を同じコンテナのネットワークに入れ、アプリの送り先を LGTM のコンテナにする。

- ネットワークを作り（`"$CLI" network create <名前>`）、その名前を `LGTM_NETWORK` で検査スクリプトに渡す。検査スクリプトは LGTM をそのネットワークにつなぐ。ホスト向けの `127.0.0.1` への公開もそのまま残る
- 送り先は、検査スクリプトが `OTEL_EXPORTER_OTLP_ENDPOINT` に入れて動線のスクリプトに渡す。動線のスクリプトは、その値をアプリのコンテナに環境変数として渡す
- 送り先の既定は、実行環境で違う。Finch と Docker ではコンテナ名（`http://aimf-lgtm:4318`）で届くことを確認した（Finch 1.14.1 は macOS、Docker 25.0.18 は Amazon Linux 2023）。Apple `container`（1.6.1）ではコンテナ名が引けない（`NXDOMAIN`）ので、検査スクリプトは `container inspect` で求めた IP アドレスを使う。`OTLP_ENDPOINT` を指定すれば、その値を使う
- 検査スクリプトは、LGTM の起動を、まず LGTM のログに `are up and running` が出ることで待ち、続けてホストから受け口に届くかを確かめる。ホストから LGTM に届かない環境でも、後者が時間切れになった後に先へ進むので、待てる
- RUM の検査で、ホストからアプリのポートに届かない場合は、同じネットワークの中の HTTP クライアントのコンテナで取得する
- アプリのログの出し先が stdout のときは、`"$CLI" logs <アプリのコンテナ>` の stdout だけを `APP_LOG` に受け、stderr は別のファイルに受ける。JVM などは起動時の行を stderr に出すので、混ぜると OBS-6 が FAIL する

言語ごとのエージェントの付け方（コンテナの中の JVM にだけ付ける方法など）は、Playbook の `verify-snippets.md` にある。

### 5. Grafana で目で確かめる（任意）

OpenTelemetry 自体は保存と可視化の機能を持たず、それらを他のツールに任せている。
ローカルで目で確かめるときは、`KEEP_RUNNING=1` を付けて検査スクリプトを流す。
スクリプトは判定のあとも LGTM のコンテナを止めずに残すので、`http://127.0.0.1:3000` で Grafana を開く。
初回のログインは `admin` / `admin` で、パスワードの変更を求められる。
UI のポートは `127.0.0.1` にだけ公開しているので、ほかのホストからは到達できない。
見終わったら `"$CONTAINER_CLI" rm -f aimf-lgtm` で消す。
消すと、受け取ったデータも消える。
目で見ることは受け入れ検査の条件ではなく、調査の補助である。

Explore の画面で、シグナルごとにデータソースを選ぶ。

- トレース：Tempo。トレース ID（`telemetry.jsonl` かアプリのログの `trace_id`）で開く。サービス名で検索する（`{resource.service.name="<service.name>"}`）と、受け取ってから結果に出るまで 20〜30 秒ほどかかる（LGTM 0.40.0 で観測）
- ログ：Loki。`{service_name="<service.name>"}` で絞り込む
- メトリクス：Prometheus。メトリクスの名前は Prometheus の形に変わることがある（試しに送った `aimf_spike_requests` は `aimf_spike_requests_total` になった）

スパンを開くと、根のスパンの名前はルートのパターン（`http.route`）であり、実際の URL は属性 `url.path` にある。

### 6. 例外の動線を用意する（OBS-5）

golden-path は正常な動線なので、例外の記録を確かめられない。
例外を起こす動線を `02-test/integration/e2e-error-path.sh` として別に用意し、`ERROR_PATH` で渡す。
このスクリプトは golden-path と同じく、アプリの起動から停止までを自己完結させる。

例外の動線は、次の順で探す。
選んだ動線と根拠は `02-test/test-results/` に記録する。

1. アプリのコードから、例外を ERROR で記録している処理（`log.error(..., e)` など）を探し、外からのリクエストで到達できるものを選ぶ
2. 不正な形の入力（存在しない ID、壊れたパラメータなど）を送り、例外が ERROR で記録されるかを観測する
3. 外からの入力で起こせない場合は、依存先（DB など）を止めてから、依存先を使うページを要求する

どの方法でも、アプリのコードに例外を起こすための変更は入れない。
本番で起きうる失敗の形で確かめるためである。

OBS-5 が FAIL するのは、多くの場合アプリの側の不足である。
例外をメッセージの文字列にだけ書き、例外のオブジェクトをログのライブラリに渡していない、あるいはエラーを握りつぶして正常の応答を返している、といった場合である。
この状態では、デプロイ先でも例外の種類で検索できず、エラー率にも現れない。

### 7. 検査スクリプトを置く

`02-test/integration/otel-check.sh` として、起動から判定までを自己完結させる（rc=0 が PASS）。
golden-path と例外の動線を、計装を有効にした環境変数のもとで続けて流し、書き出されたテレメトリとアプリのログを OBS-1 から OBS-8 で判定する。
`CHECK_ONLY=1` を付けると、動線を流さず、`TELEMETRY` と `APP_LOG` で渡したファイルに対して判定だけを行う（否定テスト用）。

テレメトリの出力先（`OUT_DIR`）は、既定で記録リポジトリの外の一時ディレクトリにしている。
出力は実行のたびに数 MB が書き換わるので、記録リポジトリの中に置くと repo-sync のゲートが FAIL する。
完了の根拠にする実行では、判定の出力（PASS と FAIL の行）と、どのコミットに対する実行かを `02-test/test-results/` に保存してコミットする。

```bash
#!/bin/bash
# 02-test/integration/otel-check.sh — 計装の受け入れ検査 OBS-1..OBS-8（skills/migration-observability）
set -uo pipefail
CLI="${CONTAINER_CLI:-docker}"
OUT_DIR="${OUT_DIR:-${TMPDIR:-/tmp}/aimf-otel}"
CONF_DIR="${CONF_DIR:-$PWD/02-test/observability}"
LGTM_IMAGE="${LGTM_IMAGE:-docker.io/grafana/otel-lgtm:<固定した版>}"
# アプリをコンテナで動かすときに、LGTM をつなぐネットワーク（手順 4「アプリをコンテナで動かす場合」）
LGTM_NETWORK="${LGTM_NETWORK:-}"
SERVICE_NAME="${SERVICE_NAME:-<service.name>}"
GOLDEN_PATH="${GOLDEN_PATH:-02-test/integration/e2e-golden-path.sh}"
ERROR_PATH="${ERROR_PATH:-02-test/integration/e2e-error-path.sh}"
APP_LOG="${APP_LOG:-<アプリの JSON Lines のログファイル>}"
TELEMETRY="${TELEMETRY:-$OUT_DIR/telemetry.jsonl}"
DECISIONS_FILE="${DECISIONS_FILE:-docs/decisions/decisions.md}"
# 期待するスパン名。初回の観測から golden-path の各段階を表すものを選び、選んだ根拠を test-results に残す
EXPECTED_SPANS=(
  # "<span name>"
)
command -v jq >/dev/null 2>&1 || { echo "jq not found"; exit 1; }
[ "${#EXPECTED_SPANS[@]}" -gt 0 ] || { echo "EXPECTED_SPANS is empty (no check)"; exit 1; }

# LGTM のコンテナが動いているか。実行中の一覧は、Docker と Finch では ps、Apple container では list で出る
lgtm_running() { { "$CLI" ps 2>/dev/null || "$CLI" list 2>/dev/null; } | grep -qw aimf-lgtm; }

run_paths() {
  "$CLI" rm -f aimf-lgtm >/dev/null 2>&1 || true   # Finch は run -d と --rm を同時に受け付けないので、自分で消す
  rm -rf "$OUT_DIR"; mkdir -p "$OUT_DIR"; chmod 777 "$OUT_DIR"
  rm -f "$APP_LOG"   # この実行で書かれた行だけを判定する
  local net=(); [ -n "$LGTM_NETWORK" ] && net=(--network "$LGTM_NETWORK")
  "$CLI" run -d --name aimf-lgtm ${net[@]+"${net[@]}"} -m 4g -p 127.0.0.1:4318:4318 -p 127.0.0.1:3000:3000 \
    --mount "type=bind,source=$CONF_DIR,target=/etc/aimf,readonly" -v "$OUT_DIR:/out" \
    "$LGTM_IMAGE" --otelcol-config=/etc/aimf/otelcol-file.yaml >/dev/null || exit 1
  trap '"$CLI" rm -f aimf-lgtm >/dev/null 2>&1' EXIT
  # LGTM のログで起動を待つ。ホストから LGTM に届かない環境でも待てる
  for _ in $(seq 1 120); do
    "$CLI" logs aimf-lgtm 2>&1 | grep -q 'are up and running' && break
    lgtm_running || { echo "LGTM exited during startup. Last lines of its log:"; "$CLI" logs aimf-lgtm 2>&1 | tail -n 20; exit 1; }
    sleep 1
  done
  # ホストから受け口に届くなら、受け付けるまでも待つ（届かない環境では時間切れの後に先へ進む）
  for _ in $(seq 1 15); do curl -s -o /dev/null http://127.0.0.1:4318/ && break; sleep 1; done
  local endpoint="${OTLP_ENDPOINT:-http://127.0.0.1:4318}"
  if [ -z "${OTLP_ENDPOINT:-}" ] && [ -n "$LGTM_NETWORK" ]; then
    endpoint="http://aimf-lgtm:4318"
    if [ "$CLI" = container ]; then   # Apple container のネットワークではコンテナ名が引けないので、IP アドレスを使う
      endpoint="http://$("$CLI" inspect aimf-lgtm | jq -r '.[0].status.networks[0].ipv4Address' | cut -d/ -f1):4318"
    fi
  fi
  echo "  OTLP endpoint for the app: $endpoint"
  export OTEL_SERVICE_NAME="$SERVICE_NAME" OTEL_EXPORTER_OTLP_ENDPOINT="$endpoint"
  export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf" OTEL_METRIC_EXPORT_INTERVAL="${OTEL_METRIC_EXPORT_INTERVAL:-5000}"
  # ここで計装を有効にする（Playbook の verify-snippets.md「計装（Phase 5）」）。NO_AGENT=1 のときは有効にしない
  if [ "${NO_AGENT:-0}" != "1" ]; then
    : # 例: export <アプリの JVM だけに渡す変数>="-javaagent:$OTEL_JAVAAGENT"
  fi
  bash "$GOLDEN_PATH" || { echo "golden-path failed"; exit 1; }
  bash "$ERROR_PATH" || { echo "error-path failed"; exit 1; }
  # 判定に使うアプリのログを写す。後でアプリを起動し直してログがローテーションしても、判定に使ったログが残る
  cp "$APP_LOG" "$OUT_DIR/app-log.jsonl" 2>/dev/null && APP_LOG="$OUT_DIR/app-log.jsonl"
  echo "  app log judged: $APP_LOG"
  if [ "${KEEP_RUNNING:-0}" = 1 ]; then
    trap - EXIT
    sleep 5   # 止めずに、残りのバッファがファイルに書き出されるのを待つ
    echo "  LGTM is kept running: http://127.0.0.1:3000 (remove: $CLI rm -f aimf-lgtm)"
  else
    # 止める前に、残りのバッファがファイルに書き出されるのを待つ。止めるときの書き出しだけに頼ると、最後のログが欠けることがある
    sleep 5
    "$CLI" stop aimf-lgtm >/dev/null 2>&1   # 消すのは判定の後の trap に任せる
  fi
}

svc='select(.resource.attributes | any(.key == "service.name" and .value.stringValue == $svc))'
spans()  { jq -c --arg svc "$SERVICE_NAME" "select(.resourceSpans) | .resourceSpans[] | $svc | .scopeSpans[]?.spans[]?" "$TELEMETRY"; }
logs()   { jq -c --arg svc "$SERVICE_NAME" "select(.resourceLogs) | .resourceLogs[] | $svc | .scopeLogs[]?.logRecords[]?" "$TELEMETRY"; }
points() { jq -c --arg svc "$SERVICE_NAME" "select(.resourceMetrics) | .resourceMetrics[] | $svc | .scopeMetrics[]?.metrics[]? | {name, p: (.histogram.dataPoints // .sum.dataPoints // .gauge.dataPoints // [])[]}" "$TELEMETRY"; }

rc=0
# 見送りの記録（<!-- OBS-WAIVED: OBS-N — ADR-M -->）から ADR の番号を返す。無ければ何も出さない
waiver() { grep -oE "<!--[[:space:]]*OBS-WAIVED:[[:space:]]*$1[[:space:]]+—[[:space:]]*ADR-[0-9]+" "$DECISIONS_FILE" 2>/dev/null | grep -oE 'ADR-[0-9]+' | sort -u | tr '\n' ' '; }
result() {
  local w
  if [ "$2" = 0 ]; then echo "  PASS $1"; return; fi
  w="$(waiver "$1")"
  if [ -n "$w" ]; then echo "  WAIVED $1 (${w% }): $3"; else echo "  FAIL $1: $3"; rc=1; fi
}

check_all() {
  local names ids missing orphan n_logs linked bad_ref err_logs err_traces err_ok bad_json corr m r found bad_keys
  [ -s "$TELEMETRY" ] || { echo "  FAIL no telemetry written: $TELEMETRY"; rc=1; return; }
  names="$(spans | jq -r .name | sort -u)"; ids="$(spans | jq -r .spanId | sort -u)"
  # OBS-1 動線の各段階のスパン
  missing=""; for s in "${EXPECTED_SPANS[@]}"; do printf '%s\n' "$names" | grep -qFx "$s" || missing="$missing [$s]"; done
  result OBS-1 "$([ -z "$missing" ]; echo $?)" "missing$missing"
  # OBS-2 期待するスパンの親が実在する
  orphan="$(spans | jq -r --argjson want "$(printf '%s\n' "${EXPECTED_SPANS[@]}" | jq -R . | jq -s .)" \
    'select(.name as $n | $want | index($n)) | select((.parentSpanId // "") != "") | .parentSpanId' | sort -u | comm -23 - <(printf '%s\n' "$ids"))"
  result OBS-2 "$([ -z "$orphan" ] && [ -z "$missing" ]; echo $?)" "parent span not found: ${orphan:-(depends on OBS-1)}"
  # OBS-3 ログが OTLP で届く
  n_logs="$(logs | wc -l | tr -d ' ')"
  result OBS-3 "$([ "$n_logs" -gt 0 ]; echo $?)" "no log records for service.name=$SERVICE_NAME"
  # OBS-4 ログとスパンの相関
  linked="$(logs | jq -r 'select((.spanId // "") != "") | .spanId' | sort -u)"
  bad_ref="$(printf '%s\n' "$linked" | sed '/^$/d' | comm -23 - <(printf '%s\n' "$ids"))"
  result OBS-4 "$([ -n "$linked" ] && [ -z "$bad_ref" ]; echo $?)" "linked=$(printf '%s' "$linked" | grep -c .) unresolved=$(printf '%s' "$bad_ref" | grep -c .)"
  # OBS-5 例外の属性付きの ERROR ログと、ERROR のスパンが同じトレースにある
  err_logs="$(logs | jq -c 'select((.severityNumber // 0) >= 17 and (.spanId // "") != "" and any(.attributes[]?; .key == "exception.type"))')"
  err_traces="$(spans | jq -r 'select(.status.code == 2) | .traceId' | sort -u)"
  err_ok="$(printf '%s\n' "$err_logs" | sed '/^$/d' | jq -r .traceId | sort -u | comm -12 - <(printf '%s\n' "$err_traces"))"
  result OBS-5 "$([ -n "$err_ok" ]; echo $?)" "error logs with exception.type=$(printf '%s' "$err_logs" | grep -c .), error traces=$(printf '%s' "$err_traces" | grep -c .), both in the same trace=0"
  # OBS-6 アプリのログが JSON Lines で、trace_id と span_id を持つ
  if [ ! -s "$APP_LOG" ]; then result OBS-6 1 "app log missing or empty: $APP_LOG"
  else
    bad_json="$(awk 'NF' "$APP_LOG" | while IFS= read -r l; do printf '%s' "$l" | jq -e . >/dev/null 2>&1 || echo x; done | wc -l | tr -d ' ')"
    corr="$(jq -r 'select((.trace_id // "") != "" and (.span_id // "") != "") | 1' "$APP_LOG" 2>/dev/null | wc -l | tr -d ' ')"
    result OBS-6 "$([ "$bad_json" -eq 0 ] && [ "$corr" -gt 0 ]; echo $?)" "non-JSON lines=$bad_json, lines with trace_id+span_id=$corr"
  fi
  # OBS-7 http.server.request.duration に golden-path のルートがある
  missing=""
  for s in "${EXPECTED_SPANS[@]}"; do
    case "$s" in GET\ /*|POST\ /*|PUT\ /*|PATCH\ /*|DELETE\ /*) ;; *) continue ;; esac
    m="${s%% *}"; r="${s#* }"
    found="$(points | jq -r --arg m "$m" --arg r "$r" 'select(.name == "http.server.request.duration") | .p
      | select(any(.attributes[]?; .key == "http.request.method" and .value.stringValue == $m)
           and any(.attributes[]?; .key == "http.route" and .value.stringValue == $r)) | 1' | sort -u)"
    [ -n "$found" ] || missing="$missing [$s]"
  done
  result OBS-7 "$([ -z "$missing" ] && points | jq -e -s 'any(.[]; .name == "http.server.request.duration")' >/dev/null; echo $?)" "no data point for$missing"
  # OBS-8 メトリクスの属性の値の種類が限られている
  bad_keys="$(points | jq -r '.p.attributes[]?.key' | grep -E '^(url\.(path|full|query)|user\.|session\.|enduser\.)' | sort -u | tr '\n' ' ')"
  result OBS-8 "$([ -z "$bad_keys" ] && points | jq -e -s 'length > 0' >/dev/null; echo $?)" "no metric data points, or high-cardinality attribute keys: ${bad_keys:-none}"
}

[ "${CHECK_ONLY:-0}" = 1 ] || run_paths
check_all
exit $rc
```

`EXPECTED_SPANS` が空のときは FAIL にしている。
空の期待リストは「違反なし」ではなく「検査なし」だからである。
同じ理由で、OBS-8 はメトリクスのデータ点が1つもないときも FAIL にしている。

#### 期待するスパンの選び方

初回は、存在しない名前を1つだけ入れたコピーで最後まで流し、`telemetry.jsonl` から実際に出たスパンを集める（観測していない名前を想像で書かない）。
そのうえで、golden-path の段階ごとに、次の2種類から選ぶ。

- その段階の操作を受けるサーバー側のスパン（多くは POST のルート）
- その段階がデータを書くなら、対応する DB への書き込みのスパン（`INSERT <テーブル>` など）

静的ファイルの取得は、多くの場合 `GET /<コンテキスト>/*` のようなルートのパターンにまとめられ、動線のどの段階かを表さないので選ばない。
段階ごとに選んでおくと、検査が落ちたときに、動線のどこで計装が欠けたかを特定できる。
HTTP の段階のスパン名（`<メソッド> <ルート>`）は、OBS-7 でもメトリクスの照合に使う。
選んだスパンと根拠（どの段階に対応するか）を `02-test/test-results/` に記録する。

RUM が対象のときは、同じスクリプトにスニペットの検査を足す。
仮の App monitor ID を設定してアプリを起動し、対象ページの HTML にその ID が含まれることを `curl` と `grep -F` で確かめる。
スニペットの検査はアプリを起動し直すので、起動のたびにログをローテーションする設定（log4j2 の `OnStartupTriggeringPolicy` など）では `APP_LOG` が替わる。
スクリプトは判定の前に `APP_LOG` を `OUT_DIR` に写し、写しで判定するので、判定には影響しない。
判定に使ったログの場所は、実行の出力の `app log judged:` の行に出る。

### 8. 否定テストを記録する（CP-13）

検査が本当に欠落を検出できることを示す。
次の2種類を流し、壊し方と観測した結果を `02-test/test-results/` に記録する。

| 否定テスト | 壊し方 | 期待する結果 |
|----------|-------|------------|
| 計装の欠落 | `NO_AGENT=1` で同じスクリプトを流す | 動線そのものは通り、検査は `no telemetry written` で FAIL する（テレメトリが無いので、項目ごとの判定には進まない） |
| 判定の単体 | `CHECK_ONLY=1` で、合成のファイルを `TELEMETRY` と `APP_LOG` に渡す | JSON でない行を混ぜると OBS-6 が FAIL し、`url.path` の属性を足すと OBS-8 が FAIL する |

OBS-5 が実際のアプリで FAIL する場合は、例外の属性付きの ERROR ログと ERROR 状態のスパンを同じトレースに持つ合成のファイルを `CHECK_ONLY=1` で渡し、PASS することも確かめる。
常に FAIL する検査ではないことを示すためである。

`OTEL_SDK_DISABLED=true` で計装を無効にする方法もあるが、この変数に対応しているかは実装ごとに確かめる。
RUM の検査も、設定値を外したときに FAIL することを同じように確かめる。

### 9. verify.sh に登録する

```bash
REQUIRE_OBSERVABILITY=1
OBSERVABILITY_TESTS=(
  "02-test/integration/otel-check.sh"
)
```

`REQUIRE_OBSERVABILITY=1` にすると、検査が未登録のときに integration ゲートが FAIL する。
計装を入れた後に検査を外すと、計装の欠落が黙って通るようになるので、外すときは HOLD-3（期待リストの変更）として扱う。

`OBSERVABILITY_TESTS` が空のまま移行が完了していると、`./verify.sh` は全PASSの直後に、オブザーバビリティ整備を残タスクとして通知する。
通知は FAIL ではなく、終了コードも変わらない。
検査を登録すると出なくなる。
手順 1 で「計装しない」と決めた案件でも、通知は出続ける。
通知を止めるマーカーは無い。
計装しない理由は ADR に残っているので、この通知への対応は要らない。

## Tier の扱い

| 作業 | Tier |
|------|------|
| 計装方式の決定、計装しない判断 | Tier 2（HOLD-7。ADR ドラフトを添える） |
| アプリのコード変更（SDK の初期化、RUM スニペット、ログのライブラリの設定と依存） | Tier 2（差分を示して承認を得る） |
| collector の設定、検査スクリプトの作成と調整 | Tier 0 |
| 例外の動線の選定 | Tier 1（根拠を残す） |
| `EXPECTED_SPANS` の初回登録と、その後の変更 | 初回は Tier 1（根拠を残す）。変更は HOLD-3 |
| FAIL の原因の分類、台帳への起票、計装の設定の不足の修正 | Tier 0 |
| 出し方の不足の修正（アプリのコードや設定の変更） | Tier 2（差分と根拠を示して承認を得る） |
| アプリの振る舞いの問題（エラーの握りつぶしなど）を直すか見送るかの判断 | Tier 2（HOLD-2。ADR ドラフトを添える） |
| 項目の見送り（`OBS-WAIVED`） | Tier 2（人が決め、ADR に理由を書く） |
| 検査全体を外す、`REQUIRE_OBSERVABILITY` を 0 に戻す | Tier 2（ADR、HOLD-3） |

## 落ちたときの読み方

| 症状 | 最初に疑うこと |
|------|-------------|
| `no telemetry written` | 送り先の環境変数がアプリのプロセスに届いていない。golden-path が子プロセスでアプリを起動する場合、環境変数の引き継ぎを確かめる |
| OBS-1 の `missing` | その操作の経路が自動計装の対象外のライブラリを使っている。または golden-path がその操作を通っていない。テストホスト型（アプリをテストのプロセス内で動かす形）では、service.name がテストのプロセスのものになることがある |
| OBS-3、OBS-4 の FAIL | ログのライブラリが自動計装の対象外か、ログの exporter が無効になっている |
| OBS-5 の FAIL | アプリが例外をメッセージの文字列にだけ書いている（例外のオブジェクトをログのライブラリに渡していない）か、エラーを握りつぶして正常の応答を返している。例外の動線が実際に例外を起こしているかも、アプリのログで確かめる |
| OBS-6 の FAIL | JSON のレイアウトが適用されていない、または MDC の `trace_id` と `span_id` を欄として出していない |
| OBS-7 の FAIL | メトリクスの送信間隔が長く、動線が終わる前に送られていない（`OTEL_METRIC_EXPORT_INTERVAL`）。または HTTP のルートの名前が `EXPECTED_SPANS` と違う |
| OBS-8 の FAIL | SDK による計装で、メトリクスに具体的な URL や ID を属性として付けている |
| LGTM の起動に失敗する | ポート 4318 か 3000 の競合、メモリの不足（`-m`）、出力先の書き込み権限、実行環境によるマウントの書き方の違い。前の実行の `aimf-lgtm` が残っている（`"$CLI" rm -f aimf-lgtm` で消す） |
| `LGTM exited during startup` と出て止まる | LGTM の中のどれかが起動の途中で終了した。続けて出るログの末尾で、どれが終了したかを確かめる。Pyroscope なら、コンテナのネットワークのアドレスがプライベートアドレスの範囲にない可能性がある（手順 4 の「ネットワークのアドレスの範囲」） |
| golden-path が `no space left on device` で失敗する | コンテナの実行環境のディスクが尽きている。LGTM の起動は通るので、後で作るコンテナで初めて失敗する。手順 4 の「ディスクの空き」で確かめ、消せるものを人に示して止まる（HOLD-6） |
| アプリをコンテナで動かすと `no telemetry written` になる | 送り先が `127.0.0.1` のまま。`LGTM_NETWORK` を渡し、アプリのコンテナに `OTEL_EXPORTER_OTLP_ENDPOINT` を渡しているかを確かめる。Apple `container` では、コンテナ名ではなく IP アドレスあてにする |
| 起動はするがファイルが書き出されない | 差分の設定の exporter の名前が、その版の LGTM の既定の設定と食い違っている。起動ログで collector のエラーを確かめる |
| ファイルにはあるが Grafana に出ない | `KEEP_RUNNING=1` を付けずに流した（判定のあとにコンテナを止めるので、データは消える）。または各バックエンドの起動が終わっていない（コンテナのログに `are up and running` が出るまで待つ） |

調査は skills/migration-troubleshooting の仮説ログで記録する。
