# verify Snippets — Java Modernization

A collection of snippets for implementing each gate of verify.sh in this domain.
(For the skeleton and usage of verify.sh, see the harness's verify.sh.template)

## Common Configuration

```bash
# Pin the JDK and locale (prevents execution under the system default JDK or a Japanese locale)
export JAVA_HOME="${JAVA_HOME:-/Library/Java/JavaVirtualMachines/amazon-corretto-21.jdk/Contents/Home}"
export MAVEN_OPTS="-Duser.language=en -Duser.country=US"
MVN="${MVN:-mvn}"
```

## build Gate

```bash
# ★ Be sure to include test-compile (DP-1). compile alone cannot detect leftover test code
BUILD_CMD="$MVN clean install -DskipTests"

# Example expected artifacts (war/jar)
EXPECTED_ARTIFACTS=(
  "$MODERNIZED/app/target/myapp.war"
  "$MODERNIZED/db-utils/target/db-utils.jar"
)
```

## smoke Gate

```bash
# --- App startup + HTTP response (example using a container plugin) ---
smoke_startup() {
  ( cd "$MODERNIZED" && $MVN jetty:run -pl app ) &   # or deploy the war to a container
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

# --- Unit tests (if existing test assets exist, run every time as the smoke equivalent) ---
smoke_unittest() {
  ( cd "$MODERNIZED" && $MVN test -pl <module> ) && pass "unit tests" || fail "unit tests"
}
```

## integration Gate (E2E: Selenium + headless Chrome)

```bash
# Example: running the existing E2E module (build → E2E)
# Self-contained as 02-test/integration/e2e-selenium.sh
( cd "$MODERNIZED" && $MVN clean install -DskipTests -pl db-utils,app && $MVN verify -pl it-selenium )
```

Typical changes needed when modernizing the E2E foundation (counted as work-plan Steps):
- Container plugin: `jetty-maven-plugin` → `jetty-ee10-maven-plugin`,
  goal `start` → `start-war` (with a WAR overlay, `start` does not include the overlay contents)
- JNDI: defined in `WEB-INF/jetty-env.xml` (some contexts ignore `jettyXmls`)
- WebDriver: Firefox → headless Chrome. Selenium 4's Duration API
- Chrome options:
  ```java
  options.addArguments("--headless=new", "--no-sandbox", "--disable-dev-shm-usage",
                       "--disable-gpu", "--window-size=1920,1080", "--lang=en-US");
  ```
- Enable property resource filtering (resolving `${project.basedir}`)

## Multi-repository setups and diagnostic-marker scanning

```bash
# If one system consists of multiple repositories (e.g. the API and the SPA live in
# separate repositories), list them all. Keep them aligned with the repo-ids in
# repository-inventory.md.
MODERNIZED_TREES=(
  "../api-modernized"
  "../web-modernized"
)

# Paths to scan for diagnostic-code markers (DIAG-). For Java, narrowing to the
# implementation sources is faster
DIAG_SCAN_PATHS=(
  "app/src"
  "db-utils/src"
)
```

Keep the expected artifacts and integration tests as a single cross-repository list
(the gates ask "does it work as a system," so do not split them per repository).

## Mechanical detection of lost functionality

```bash
# An E2E test that drives the real user path in a browser. Mandatory for UI-rendering apps (DP-5)
REQUIRE_GOLDEN_PATH=1
GOLDEN_PATH_TESTS=(
  "02-test/integration/e2e-golden-path.sh"   # register -> log in -> main CRUD -> render
)

# Patterns that must not appear in committed code (a second net for unintended stubbing).
# Tag temporary ones with `// STUB-<id>:` (detected by the repo-sync gate)
FORBIDDEN_PATTERNS=(
  "not implemented"
  "TODO: *implement"
  "return null; *// *(temporary|stub|mock)"
)
# Exclude test code (mocks in tests are legitimate)
FORBIDDEN_SCAN_PATHS=(
  "app/src/main"
)
```

**Patterns that are prone to false positives:**

| Pattern | Caution |
|---------|---------|
| `UnsupportedOperationException` | Legitimately used for immutable collections etc. Narrow the scanned paths if you use it |
| `mock` | Legitimate in test code. Restrict `FORBIDDEN_SCAN_PATHS` to `src/main` |
| `@Disabled` / `@Ignore` | Useful for spotting disabled tests, but handle permanent skips under a separate rule requiring a reason comment |

Minimal golden-path E2E (`02-test/integration/e2e-golden-path.sh`):

```bash
#!/bin/bash
# Drive the real user path in a real browser. This is the first-class verification for
# "no exception, HTTP 200, blank screen", which build/unit/smoke cannot catch.
set -e
cd "${MODERNIZED:-../<PRODUCT>-modernized}"
JAVA_HOME="${JAVA_HOME:?}" mvn -q clean install -DskipTests -pl db-utils,app
JAVA_HOME="${JAVA_HOME:?}" mvn -q verify -pl it-selenium
```

The E2E MUST include **non-empty assertions** (confirm that something was actually rendered).
"HTTP 200 was returned" is not evidence of rendering.

## nonfunc Gate (opt-in)

```bash
# --- Memory/GC observation (long-running — the AI can handle this via background execution + log monitoring) ---
# Example: apply load after startup, record GC stats/heap trends with jstat, and compare against baseline
nonfunc_gc() {
  jstat -gcutil <pid> 10000 60 > /tmp/gc-current.txt
  # Compare against 02-test/test-results/baseline/
}
```

## Instrumentation (Phase 5)

See the harness's skills/migration-observability for the whole procedure. Only the Java-specific way of attaching it is written here.

Automatic instrumentation uses the OpenTelemetry Java agent. The app's code does not change.

```bash
# Keep the agent jar outside the project, pin its version, and record it in the ADR
export OTEL_JAVAAGENT="${OTEL_JAVAAGENT:-$HOME/.otel/opentelemetry-javaagent.jar}"
export OTEL_SERVICE_NAME="<service.name>"
export OTEL_EXPORTER_OTLP_ENDPOINT="http://127.0.0.1:4318"
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
# Attach it to the JVM that runs the app (e.g. java -javaagent:"$OTEL_JAVAAGENT" -jar app.jar)
```

**Attach the agent only to the JVM that runs the app.** Passing it through `JAVA_TOOL_OPTIONS`
attaches it to every JVM started from that shell (Maven itself, the test JVMs), so spans from the
build and the test client mix in under the same `service.name`. When the golden path starts the app
in the same JVM as Maven through a container plugin, either start the app in a separate JVM just for
the instrumentation check, or narrow the checked span names to the app's own (HTTP routes, and so on).

An example launched through a container plugin (the form confirmed with Apache Roller's `mvn jetty:run`).
Pass the agent only in `MAVEN_OPTS` of the Maven that starts the app, not to the Maven that runs the tests.
In this form, only spans with the `OTEL_SERVICE_NAME` arrived, and no spans from the test JVM mixed in.
On the other hand, with jetty:run the app runs in the same JVM as Maven, so the console check in step 3 of the skill also sees the test harness's output (with Apache Roller, 9 stack-trace lines from `DerbyLifeCycle`, which stops the test Derby, mixed in).
That is not the app's log, so exclude it from the check.

```bash
# Attach only to the app (jetty:run) JVM. With NO_AGENT=1 it is not attached (negative test)
agent=""; [ "${NO_AGENT:-0}" != "1" ] && agent="-javaagent:$OTEL_JAVAAGENT"
( cd "$MODERNIZED" && MAVEN_OPTS="$agent" exec mvn -B -q jetty:run ) > jetty-run.log 2>&1 &
# Do not pass MAVEN_OPTS to the Maven that runs the tests
( cd "$MODERNIZED/<E2E module>" && env -u MAVEN_OPTS mvn -B -q verify )
```

For the negative test, run with `NO_AGENT=1` to drop `-javaagent`, and confirm that the golden path passes while the check FAILs.

An example of launching the app in a container (step 4 of the skill, "When the app runs in a container").
Do not bake the agent jar into the image; mount it read-only into the runtime container and attach it with `JAVA_TOOL_OPTIONS`.
On the host, `JAVA_TOOL_OPTIONS` attaches the agent to every JVM started from that shell, but the only JVM inside the container is the app, so spans from build or test JVMs do not mix in.
This form was confirmed by running a Spring Boot app migrated from JPetStore on Finch 1.14.1 (macOS).
The command below is an example whose details (how mounts and environment variables are written) were not confirmed exactly as written, so confirm them in the documentation of the runtime you use.

```bash
# Do not attach when NO_AGENT=1 (negative test)
agent_opts=()
[ "${NO_AGENT:-0}" != "1" ] && agent_opts=(--mount "type=bind,source=$OTEL_JAVAAGENT,target=/otel/agent.jar,readonly" \
  -e JAVA_TOOL_OPTIONS=-javaagent:/otel/agent.jar)
# Pass the OTEL_* values the check script exported as they are (-e without a value passes the host's value)
"$CONTAINER_CLI" run -d --name app --network "$LGTM_NETWORK" -p 127.0.0.1:8080:8080 ${agent_opts[@]+"${agent_opts[@]}"} \
  -e OTEL_SERVICE_NAME -e OTEL_EXPORTER_OTLP_ENDPOINT -e OTEL_EXPORTER_OTLP_PROTOCOL -e OTEL_METRIC_EXPORT_INTERVAL \
  "<app image>"
# After running the paths, capture only stdout into APP_LOG and stderr into a separate file
# The JVM's startup lines (Picked up JAVA_TOOL_OPTIONS and so on) go to stderr, so mixing them makes OBS-6 fail
"$CONTAINER_CLI" logs app > "$APP_LOG" 2> app-stderr.log
```

Make the app's log JSON Lines (OBS-6).
When Spring Boot's structured logging is available, make it the first choice.
Adding `logging.structured.format.console=logstash` to `application.properties` is all it takes, with no added dependency (to log to a file, use `logging.structured.format.file`; besides `logstash`, the formats are `ecs` and `gelf`).
According to the Spring Boot documentation, all three formats add every MDC value to the JSON, so the `trace_id` and `span_id` the agent puts into the MDC also come out as fields.
With a Spring Boot 4.1.2 app migrated from JPetStore, this one line made OBS-6 pass.
Structured logging arrived in Spring Boot 3.4 ( https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.4-Release-Notes ).

When Spring Boot is not used, or log4j2 is configured directly, use log4j2's `JsonTemplateLayout` and emit as fields the `trace_id` and `span_id`
the agent puts into the MDC (ThreadContext). The `log4j-layout-template-json` dependency is required.
When something reads the existing text log (a test, for example), decide whether to replace it or add a separate file by following step 3 of the skill (with Apache Roller, both were tried: adding a separate file, and replacing `roller.log` and making the reading tests read JSON).

```xml
<!-- dependency (pom.xml): org.apache.logging.log4j:log4j-layout-template-json (same version as log4j2) -->
<File name="appJson" fileName="${logging.dir}/app.jsonl">
    <JsonTemplateLayout>
        <EventTemplateAdditionalField key="trace_id" format="JSON" value='{"$resolver": "mdc", "key": "trace_id"}'/>
        <EventTemplateAdditionalField key="span_id" format="JSON" value='{"$resolver": "mdc", "key": "span_id"}'/>
    </JsonTemplateLayout>
</File>
```

With Logback, the agent puts fields of the same names into the MDC. Confirm the choice of JSON encoder in Logback's own documentation.

When the JPA implementation is EclipseLink, confirm the following two points (both observed with Apache Roller).

- Set `eclipselink.logging.exceptions=true` explicitly.
  Without it, EclipseLink's SLF4J logger passes the exception as a string rather than as an object, so the log carries no `exception.type` and OBS-5 fails.
  With Roller, the count in the OBS-5 verdict was 0 and FAILed when it was unset, and became 11 and PASSed with true.
  The Javadoc gives the default as true, which disagrees with this observation
- EclipseLink's log (the `eclipselink.logging.*` loggers) may not match the logger settings in log4j2.xml and appear only on the console.
  If the check in step 3 finds this, route those loggers to the same destination in log4j2.xml

Put the CloudWatch RUM snippet in exactly one place, the shared layout (JSP / Thymeleaf and the like),
and render it only when its configuration (the App monitor ID) is set.
