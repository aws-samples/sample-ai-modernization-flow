---
name: migration-observability
description: The procedure for Step 5a of Phase 5 (Operational verification) that adds OpenTelemetry instrumentation (traces, logs, metrics) and, for apps that serve pages, the CloudWatch RUM snippet to the migrated app, and mechanically judges the telemetry a local collector received and the app's own logs with the instrumentation acceptance check (OBS-1 to OBS-8); it covers choosing the instrumentation approach and whether RUM applies, where logs go and JSON Lines logs, the log and metric criteria, how to pick the error path, the check script scaffold, negative tests, and registration in verify.sh, so consult it when you start on instrumentation, observability, tracing, logs, metrics, RUM or OpenTelemetry after Phase 4 completes, and when the instrumentation check fails.
---

# Instrumentation (Step 5a of Phase 5)

This is the procedure for making the internal state of the migrated app observable as traces, logs and metrics while it runs.
The scope of this skill is **self-contained on a single local host**.
Deploying to the cloud, and sending to cloud-side backends (CloudWatch / X-Ray), belong to later Steps.

There are two reasons to check locally first.
First, a gap in the instrumentation found only after moving to the cloud means rebuilding and redeploying.
Second, writing the received telemetry to a file and matching against it gives a deterministic gate that does not depend on the delay of querying the cloud.
As long as the app only sends OTLP, the receiving collector can be swapped by configuration.

## Instrumentation acceptance check (the completion criteria of Step 5a)

Step 5a is complete when every one of the eight items below is PASS or WAIVED (an item whose waiver is recorded).
No item relies on a person checking by eye.
When every item is PASS or WAIVED, move on to the later Steps (deploying to an AWS PoC environment and load testing).

| ID | What it confirms | Verdict | Data |
|----|------------|------|-------|
| OBS-1 | Each step of the path has its spans | Every entry in `EXPECTED_SPANS` is present | `telemetry.jsonl` |
| OBS-2 | Spans are connected | The parent of each expected span is empty (a root) or points to a span in the same file | `telemetry.jsonl` |
| OBS-3 | Logs arrive over OTLP | The target service has at least one log record | `telemetry.jsonl` |
| OBS-4 | Logs correlate with traces | At least one log record has a span ID, and every such span ID points to an existing span | `telemetry.jsonl` |
| OBS-5 | Exceptions are logged | On the error path, an ERROR-or-higher log record has the `exception.type` attribute and a span ID, and the same trace has a span in ERROR status | `telemetry.jsonl` |
| OBS-6 | The app's log is JSON Lines | Every line of the app's log file parses as JSON, and some lines have `trace_id` and `span_id` | The app's log file |
| OBS-7 | RED for incoming requests is available | `http.server.request.duration` has data points with the same method and route as the HTTP steps in `EXPECTED_SPANS` | `telemetry.jsonl` |
| OBS-8 | Metric attributes stay low-cardinality | Metric data points exist, and none has the attributes `url.path`, `url.full`, `url.query`, `user.*`, `session.*` or `enduser.*` | `telemetry.jsonl` |

A failing item points to a gap in the instrumentation or in the app.
Follow the "When an item fails" section.

## When an item fails

A FAIL means a gap in the instrumentation has been found.
Proceed in this order.

1. **Classify the cause (Tier 0).**
   Investigate the telemetry, the app's log and the code, and decide which of the three classes in the table below applies.
   Attach as evidence the code's `path:line` and the observed telemetry (an excerpt of the relevant spans or logs).
   One FAIL can fall into more than one class. In that case, handle each class separately.
2. **Open the gap in the adaptation ledger.**
   Add one row per class to the ledger in `01-plan/adaptation-ledger.md`.
   Write the OBS ID in the perspective column, and start the disposition at `未対応` (unaddressed).
   Example: `| AP-12 | OBS-5 | 3 | app/.../PageServlet.java:480 | 未対応 | |`
3. **Fix or stop, depending on the class.**

   | Class | Example | Handling |
   |------|----|------|
   | Instrumentation configuration gap | The agent is attached to the wrong process, an exporter is disabled, the export interval is long, the log layout is not applied | Fix it as work within the Step (Tier 0). The app's code does not change |
   | Emission gap | The exception is written only into the message string and the exception object is not passed to the logging library. A metric carries a concrete URL as an attribute | The AI prepares the fix's diff and gets approval with the evidence before fixing it (Tier 2) |
   | App behavior problem | The app swallows the error and returns a normal response (200, 302). The failure shows neither in the response nor in the span. Or the app does not log the exception and leaves it to the container (web server), so the exception shows only in the 500 response and the span and is not in the app's log | Stop with an ADR draft (HOLD-2). Changing the response status code is a change to an externally exposed interface, so a person decides whether to fix it or waive it |

4. **After fixing, confirm there is no regression, then rerun the check.**
   This means the app's code or configuration changed after Phase 4 completed, so first run the whole `./verify.sh` and confirm the existing gates do not regress.
   Then rerun the acceptance check, and when it PASSes, set the ledger row to `対応済` (addressed).
   Record the negative test in the "Negative test records" section of `docs/decisions/decisions.md` under the ledger row's ID.
5. **To waive an item, record it per item.**
   When a person decides to waive it, write the reason in an ADR and put one marker line of this form in `docs/decisions/decisions.md`.
   Set the ledger row to `対応不要` (not required), and write the ADR number in the reason column.

   ```
   <!-- OBS-WAIVED: OBS-5 — ADR-7 -->
   ```

   `otel-check.sh` shows an item with this marker as WAIVED instead of FAIL, and does not make the exit code a FAIL.
   The checks of the other items continue.
   Removing the whole check from `OBSERVABILITY_TESTS` loses the checks of the remaining items too, so waive per item with this marker.

If three hypotheses about the same FAIL do not narrow down the cause, stop as HOLD-4 (skills/migration-troubleshooting).

## Metric criteria

Decide which metrics to emit through the four layers below.
Step 5a checks layer 1 only.

| Layer | What it measures | Underlying idea | Treatment in Step 5a |
|----|----------|---------------|---------------|
| 1. Incoming requests | Rate, errors, duration | RED (Rate, Errors, Duration) | Checked by OBS-7. `http.server.request.duration` carries the route, method and status code |
| 2. Runtime | CPU, memory, GC, threads | USE (Utilization, Saturation, Errors) | Not checked. Automatic instrumentation emits the language runtime metrics (JVM GC and heap, and so on), so leave them on; container resources come from the deployment target (such as ECS Container Insights) |
| 3. Dependency calls | Duration of DB and external API calls | RED applied to dependencies | Not checked. The duration of each call is visible in spans |
| 4. Business indicators | Outcomes per path step (such as entries published) | CUJ | Not created in Step 5a. Decided as SDK instrumentation in the later Step that selects CUJs (a change to the app's code, so HOLD-7) |

In every layer, use only low-cardinality values as metric attributes (no concrete URLs, user IDs or session IDs).
More distinct values raise the storage cost and load of the backend (OBS-8).

The default export interval for automatic instrumentation metrics is 60 seconds (`OTEL_METRIC_EXPORT_INTERVAL=60000`).
A short path can finish before the first export, so the check shortens it to 5 seconds.

In Step 5a, use only the metrics emitted by the instrumentation chosen in step 1 (automatic instrumentation, or the SDK and instrumentation libraries), and do not add app code for metrics.
AIMF assumes a migration, and in this phase it does not add observability output to the app (the same policy as not adding new logs, and keeping traces to the instrumentation chosen in step 1 without adding spans by hand).
Business metrics (layer 4) and metrics with additional attributes are decided by the user after the PoC.
At that point, follow the CloudWatch metrics guidance in AWS Observability Best Practices ( https://aws-observability.github.io/observability-best-practices/ja/solutions/cloudwatch-metrics/ ): work backward from the business goals to the metrics, do not use unbounded values as attributes, and put high-cardinality context in log fields or span attributes.

## Log criteria

Look at the logs the app emits against the following criteria.
Step 5a checks only the error-path part of item 1 (OBS-5).

| What | Criterion | Handling in Step 5a |
|-----|-----|---------------|
| 1. Caught exceptions | Log at ERROR or above, passing the exception object to the logging library (so `exception.type` and the stack trace are attached) | The error path is checked by OBS-5. For other code, handle findings as described below |
| 2. Rejected input, and errors the processing continues past | Log at WARN or above with the reason; do not discard them silently | Not checked. Handle findings as described below |
| 3. Credentials and personal data (passwords, tokens, email addresses and the like) | The user decides whether to log them and, if so, where to hide them (not logging them in the app, or masking them at the deployment target) | Not checked. Handle findings as described below |

Changing how the migration source already logs, whether it logs too little or too much, is not within Step 5a.
When the AI finds a log that does not meet the criteria, it does not add output, stop output, or change the level.
It opens one row in the adaptation ledger (write "log criteria" in the perspective column), and shows a person an improvement proposal stating where to log what and how.
A person decides whether to fix it (it is a change to the app code, so Tier 2).
For example, code that discards a search syntax error without logging it falls under item 2.

For item 3, the improvement proposal lists both not logging the values in the app and masking them at the deployment target (a CloudWatch Logs log group data protection policy, for example; https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/mask-sensitive-log-data.html ) as options.
A data protection policy masks only the log events ingested after the policy is set, so when masking is chosen, the policy has to be set before the first deploy.
The local LGTM and `telemetry.jsonl` receive the values unmasked.
The data LGTM receives stays inside the container and is discarded when it stops, and `telemetry.jsonl` lives in a temporary directory outside the records repository, so neither is committed.

## Prerequisites

- Phase 4 is complete (`./verify.sh` all PASS, and the independent verification of the migration-complete declaration is recorded)
- The golden-path E2E is registered in `GOLDEN_PATH_TESTS` and passes. The instrumentation check drives this path to collect telemetry
- A container runtime (one of Docker, Finch, Apple `container`; see the table in step 4) and `jq` are available locally. If not, ask the user to install them (as with HOLD-6, installing onto the host is the user's operation)
- The container runtime's disk has free space (5 GB or more as a guide; see "Disk space" in step 4)

## Procedure

### 1. Decide the instrumentation approach (HOLD-7)

Instrumentation changes the app's launch configuration or its dependencies.
It imposes a lasting constraint on later operation, so stop with an ADR draft.
The means for each target are in the "Instrumentation (Phase 5)" section of the Playbook's `verify-snippets.md`.

| Approach | What it is | What to write in the ADR |
|------|------|--------------|
| Automatic instrumentation | Attach the language's automatic instrumentation (such as the Java agent) at launch. The app's code does not change | How it is attached (launch arguments, environment variables), the agent version and where it lives |
| SDK instrumentation | Add the SDK as a dependency of the app and initialize it at startup | The dependencies and versions added, where initialization happens |
| No instrumentation | The target language has no official OpenTelemetry implementation, for example | The reason, and what is observed instead (logs, process statistics, and so on) |

Whatever the approach, set the OTLP destination explicitly through environment variables instead of relying on defaults.
How well the defaults are documented varies by implementation and version, and relying on an implicit value hides a wrong destination.

```bash
export OTEL_SERVICE_NAME="<service.name>"
export OTEL_EXPORTER_OTLP_ENDPOINT="http://127.0.0.1:4318"
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
```

`OTEL_EXPORTER_OTLP_ENDPOINT` is treated as a base URL, and traces are sent to the path with `v1/traces` appended.
Per-signal variables (such as `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`) are used as-is, and no path is added.

### 2. Decide whether CloudWatch RUM applies

Only apps that serve HTML and JS to a browser (server-side templates, SPAs) are in scope.
For an app that is only a CLI, daemon or API, record "not applicable" and the reason in the worklog.

If it applies, put the snippet in exactly one place, the shared page layout.
This is a change to the app's code, so show the diff and get approval before adding it.
Make the snippet **render only when its configuration (such as the App monitor ID) is set**.
The App monitor is a cloud-side resource, and this Step does not create it.
Locally, set a placeholder ID and check only that the served HTML contains the snippet.
Whether data arrives is confirmed in the Step after deployment.

When a later Step connects frontend and backend traces, set `enableXRay: true` in the snippet's configuration, and enable `addXRayTraceIdHeader` inside the `http` telemetry configuration (for example `['http', { addXRayTraceIdHeader: [/regex for the backend URL/] }]`).
Pass `addXRayTraceIdHeader` an array of regular expressions matching the backend URLs, so the header is not added to requests to other sites.
Confirm the configuration fields in the aws-rum-web documentation ( https://github.com/aws-observability/aws-rum-web/blob/main/docs/configuration.md ; confirmed with v3.2.1).

The backend is instrumented with OpenTelemetry, so by default (`OTEL_PROPAGATORS=tracecontext,baggage`) it does not read the `X-Amzn-Trace-Id` header and reads only the `traceparent` header.
In a later Step, therefore, decide between setting `enableW3CTraceId: true` in the RUM configuration so it sends `traceparent`, and adding `xray` to the backend's `OTEL_PROPAGATORS`.
Either way, unless the backend's CORS allows the header being sent (`traceparent` or `X-Amzn-Trace-Id`), cross-origin requests fail.

### 3. Decide where the app's log goes, and make it JSON Lines (OBS-6)

Make the log the app writes itself one JSON object per line, with `trace_id` and `span_id` fields.
This lets the log be filtered by field and connected to traces when searching it at the deployment target.
It changes the logging library's configuration and dependencies, so show the diff and get approval (Tier 2).
How to write it for each library is in the Playbook's `verify-snippets.md`.

First, decide where the app's log goes at the deployment target, and write it in the ADR from step 1.
OBS-6 reads the log at the destination decided here.
If the log checked locally and the log collected at the deployment target are different things, a PASS of OBS-6 says nothing about the deployment target's log.

| Destination | When it fits | What OBS-6 reads |
|-------|---------|---------------|
| stdout | The app runs in a container and the container runtime collects its log (the ECS awslogs driver sends only stdout and stderr, not files inside the container) | The file into which the path scripts captured the app's stdout (pointed to by `APP_LOG`) |
| File | The app runs on a host, and an agent reads the file and ships it | That file (pointed to by `APP_LOG`) |
| OTLP only | The log is sent to the collector and the app writes it nowhere | There is nothing to read. Waive OBS-6 and write the reason in the ADR (OTLP logs are checked by OBS-3 and OBS-4) |

When logging to stdout, make the golden-path and error-path scripts capture (redirect) the app's stdout into the `APP_LOG` file.

Operations or tests sometimes read an existing text log (a test that reads a setup token from the log, for example).
In that case there are two ways to handle it; show the diff and get approval to decide which.

- Replace: replace the existing log with JSON Lines, and make whatever reads the log (tests and the like) read JSON. There is one log
- Add: keep the existing log, and add the JSON Lines log as a separate destination. The readers stay unchanged, but there are two logs, and the deployment target has to handle both

If the only readers are tests in the repository, consider replacing first.
With two logs, the deployment target has to decide which one is authoritative and set up retention and search for both.

Frameworks, ORMs and web servers may log through loggers separate from the app's.
Look at the console output while running the golden path and the error path, and confirm that no ERROR or stack trace appears only on the console without being in `APP_LOG`.
If one does, route that logger to the same destination in the logging library's configuration (handled as an instrumentation configuration gap).
When the app and a test harness (starting and stopping an embedded DB, for example) run in the same process, the harness's output also appears on the console.
Tell the harness's output apart by logger name or class name, exclude it from the check, and record the excluded lines and the reason under `02-test/test-results/`.
When the destination is stdout, non-JSON lines on the console make OBS-6 fail, so this is the same check.

The check reads the file given in `APP_LOG`.

### 4. Prepare the local receiver (LGTM)

Use Grafana's official image `docker.io/grafana/otel-lgtm`.
A single container holds the OpenTelemetry Collector (the contrib distribution), Tempo (traces), Loki (logs), Prometheus (metrics) and Grafana.
The bundled collector sends the telemetry it receives over OTLP to each backend, so all three signals can be viewed in Grafana.
The image is described as intended for development and testing; do not use it as a production receiver.
Pin the image tag, and record it in the prerequisites of `02-test/test-procedures.md`.
The bundled collector's version is decided by the image tag, so read it from the `Running OpenTelemetry Collector v<version>` line in the startup log and record it in the same place (it was v0.164.0 in `0.40.0`).

The gate decides only on the file written by the `fileexporter` added to the bundled collector.
Viewing in Grafana is not a condition of the verdict.
To add the `fileexporter`, layer the following overlay on the bundled collector's default configuration (passed with `--otelcol-config=<file>`, it is loaded together with the default configuration).

```yaml
# 02-test/observability/otelcol-file.yaml (an overlay on the default configuration of LGTM's bundled collector)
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

A pipeline's exporter list is replaced, not merged, when layered.
That is why the default exporters that send to each backend (`otlp_http/traces` and so on) are copied in as well.
These names come from LGTM's default configuration (`docker/otelcol-config.yaml` in the LGTM repository), and they can change when the LGTM version moves.
After moving the version, compare against the default configuration, and rerun the check and the negative tests.

The metrics receiver is narrowed to `otlp` because, by default, the collector scrapes its own metrics every second.
Left as is, the file grows, and it is not empty even when the instrumentation is missing, so the negative test (step 8) cannot be judged.

The output is newline-delimited OTLP JSON with one batch per line (not one span per line).
The `fileexporter` is alpha for traces, metrics and logs alike, so rerun the check when the bundled collector's version changes.
The container may not run as root, so confirm the output directory is writable.

Do not use LGTM's bundled launch script (`run-lgtm.sh`).
It publishes ports in the `-p 3000:3000` form, which makes Grafana and the OTLP receiver reachable from every address of the host.
The check script publishes port 4318 (OTLP) and port 3000 (Grafana) on `127.0.0.1` only.

#### Container runtime

The check script takes the command that runs containers from `CONTAINER_CLI`.
Write read-only mounts as `--mount type=bind,source=...,target=...,readonly`.
Whether the `-v <src>:<dst>:ro` form works is documented differently for each runtime.

| Runtime | `CONTAINER_CLI` | Verified |
|---------|----------------|------|
| Apple `container` (macOS 26, Apple silicon) | `container` | Confirmed on macOS 26.7.3. The default memory (1G) is not enough, so add `-m 4g` |
| Finch | `finch` | Confirmed with Finch 1.14.1 on macOS 26.7.3, Apple M4 (LGTM 0.41.2) |
| Docker | `docker` | Confirmed with Docker 25.0.18 on Amazon Linux 2023 (x86_64) (LGTM 0.40.0), using a test app that sends OTLP, both on the host and in a container |

Windows hosts are not verified.
Finch does not accept `run -d` together with `--rm` (`flags -d and --rm cannot be specified together`).
The check script therefore does not use `--rm`, and removes the container with `"$CLI" rm -f aimf-lgtm` before starting it and after the verdict.

#### Network address range

When the container network's addresses are not in a private range, Pyroscope inside LGTM exits with the error `no private IP address found, and explicit IP not provided`, and the LGTM container stops with it.
This was observed where Docker's `daemon.json` assigned `240.10.0.0/24`.
In that case, create a network with a private range (`docker network create --subnet 192.168.250.0/24 <name>`) and pass its name to the check script in `LGTM_NETWORK`.
When the app runs on the host, also pass `OTLP_ENDPOINT=http://127.0.0.1:4318`.
Passing `LGTM_NETWORK` changes the default destination to the LGTM container, which an app on the host cannot reach.
The Pyroscope error appears in the log when the LGTM container is given the environment variable `ENABLE_LOGS_PYROSCOPE=true`.

#### Disk space

The LGTM image is about 2.5 to 2.7 GB once unpacked (about 2.5 GB for 0.40.0 and about 2.7 GB for 0.41.2).
Before pulling LGTM, check the free space on the container runtime's disk.
The guide is 5 GB or more.
This is an estimate from observations: the LGTM image (about 2.7 GB) plus the golden path's browser image (about 2.6 GB in one project).

With Finch and Apple `container`, the container runtime's own disk can run out independently of the host's free space (the Finch VM disk defaults to 50GB).
When it runs out, LGTM still starts, and a container created afterwards (the golden path's browser, for example) fails with `no space left on device`.
The symptom therefore shows up as a golden-path failure.

| Runtime | How to check free space or usage | Operations that remove what can be removed |
|---------|-------------------|------------------|
| Finch | `LIMA_HOME=/Applications/Finch/lima/data /Applications/Finch/lima/bin/limactl shell finch df -H` (Finch documentation, "Disk Management") | `finch image prune`, `finch image prune --all`, `finch system prune` |
| Apple `container` | `container system df` (usage and reclaimable amount; it does not show the free space itself) | `container image prune`, `container image rm <image>` |
| Docker | Not verified | Not verified |

When the space is short, the agent stops without removing images or anything else (HOLD-6).
It shows a list of what can be removed (images not in use and the like) with the size of each, and has a person decide whether to remove them.
The user performs the removal.
Removing the images the project uses (the golden path's browser, the app, LGTM and so on) means pulling them again takes time, so the list shows those separately.

#### When the app runs in a container

The check script defaults to running the app on the host and sending to `http://127.0.0.1:4318`.
When the app runs in a container, `127.0.0.1` inside the container points to the app itself, so the telemetry does not reach LGTM.
In that case, put the app and LGTM on the same container network, and point the app at the LGTM container.

- Create a network (`"$CLI" network create <name>`) and pass its name to the check script in `LGTM_NETWORK`. The check script attaches LGTM to that network. The publish on `127.0.0.1` for the host stays as it is
- The check script puts the destination in `OTEL_EXPORTER_OTLP_ENDPOINT` and passes it to the path scripts. The path scripts pass that value to the app container as an environment variable
- The default destination depends on the runtime. With Finch and Docker, the container name (`http://aimf-lgtm:4318`) was confirmed to work (Finch 1.14.1 on macOS, Docker 25.0.18 on Amazon Linux 2023). With Apple `container` (1.6.1), the container name does not resolve (`NXDOMAIN`), so the check script uses the IP address obtained with `container inspect`. If `OTLP_ENDPOINT` is given, that value is used
- The check script waits for LGTM first until the LGTM log shows `are up and running`, and then checks whether the receiver is reachable from the host. In an environment where the host cannot reach LGTM, the latter times out and the script moves on, so it still waits
- If the RUM check cannot reach the app's port from the host, fetch the page from an HTTP client container on the same network
- When the app logs to stdout, capture only the stdout of `"$CLI" logs <app container>` into `APP_LOG`, and capture stderr into a separate file. The JVM and others print startup lines to stderr, so mixing them makes OBS-6 fail

How to attach the agent for each language (attaching it only to the JVM inside the container, and so on) is in the Playbook's `verify-snippets.md`.

### 5. Check visually in Grafana (optional)

OpenTelemetry itself has no storage or visualization; it leaves those to other tools.
To check visually on the local host, run the check script with `KEEP_RUNNING=1`.
The script leaves the LGTM container running after the verdict, so open Grafana at `http://127.0.0.1:3000`.
The first login is `admin` / `admin`, and Grafana asks you to change the password.
The UI port is published on `127.0.0.1` only, so other hosts cannot reach it.
When you are done, remove it with `"$CONTAINER_CLI" rm -f aimf-lgtm`.
Removing it also discards the received data.
Viewing is not a condition of the acceptance check; it is an aid to investigation.

In the Explore view, choose the data source for each signal.

- Traces: Tempo. Open a trace by its trace ID (`trace_id` from `telemetry.jsonl` or the app's log). Searching by service name (`{resource.service.name="<service.name>"}`) takes about 20 to 30 seconds after receipt before the trace appears in the results (observed with LGTM 0.40.0)
- Logs: Loki. Filter with `{service_name="<service.name>"}`
- Metrics: Prometheus. Metric names can change to the Prometheus form (`aimf_spike_requests`, sent as a test, became `aimf_spike_requests_total`)

When you open a span, the root span's name is the route pattern (`http.route`), and the actual URL is in the `url.path` attribute.

### 6. Prepare the error path (OBS-5)

The golden path is a normal path, so it cannot confirm how exceptions are logged.
Prepare a path that raises an exception as a separate `02-test/integration/e2e-error-path.sh`, and pass it in `ERROR_PATH`.
Like the golden path, this script is self-contained from starting the app to stopping it.

Look for the error path in this order.
Record the chosen path and its rationale under `02-test/test-results/`.

1. Find code in the app that logs an exception at ERROR (`log.error(..., e)` and the like), and pick one reachable by an external request
2. Send malformed input (a nonexistent ID, a broken parameter, and so on) and observe whether an exception is logged at ERROR
3. If no external input raises one, stop a dependency (such as the DB) and then request a page that uses it

Whichever method you use, do not change the app's code to raise the exception.
The point is to confirm it with a failure that can happen in production.

When OBS-5 fails, the gap is usually on the app's side.
The app writes the exception only into the message string and does not pass the exception object to the logging library, or it swallows the error and returns a normal response.
In that state, the deployment target cannot search by exception type either, and the failure does not show in the error rate.

### 7. Put the check script in place

Make `02-test/integration/otel-check.sh` self-contained from startup to verdict (rc=0 is PASS).
It drives the golden path and then the error path with the instrumentation environment variables set, and judges the written telemetry and the app's log with OBS-1 to OBS-8.
With `CHECK_ONLY=1` it skips the paths and only judges the files passed in `TELEMETRY` and `APP_LOG` (for negative tests).

The telemetry output directory (`OUT_DIR`) defaults to a temporary directory outside the records repository.
The output rewrites several MB on every run, so putting it inside the records repository makes the repo-sync gate fail.
For a run that serves as evidence of completion, save the verdict output (the PASS and FAIL lines) and which commit it ran against under `02-test/test-results/`, and commit it.

```bash
#!/bin/bash
# 02-test/integration/otel-check.sh — instrumentation acceptance check OBS-1..OBS-8 (skills/migration-observability)
set -uo pipefail
CLI="${CONTAINER_CLI:-docker}"
OUT_DIR="${OUT_DIR:-${TMPDIR:-/tmp}/aimf-otel}"
CONF_DIR="${CONF_DIR:-$PWD/02-test/observability}"
LGTM_IMAGE="${LGTM_IMAGE:-docker.io/grafana/otel-lgtm:<pinned version>}"
# The network to attach LGTM to when the app runs in a container (step 4, "When the app runs in a container")
LGTM_NETWORK="${LGTM_NETWORK:-}"
SERVICE_NAME="${SERVICE_NAME:-<service.name>}"
GOLDEN_PATH="${GOLDEN_PATH:-02-test/integration/e2e-golden-path.sh}"
ERROR_PATH="${ERROR_PATH:-02-test/integration/e2e-error-path.sh}"
APP_LOG="${APP_LOG:-<path to the app JSON Lines log>}"
TELEMETRY="${TELEMETRY:-$OUT_DIR/telemetry.jsonl}"
DECISIONS_FILE="${DECISIONS_FILE:-docs/decisions/decisions.md}"
# Expected span names. Pick the ones that represent each golden-path step from the first observation, and keep the rationale in test-results
EXPECTED_SPANS=(
  # "<span name>"
)
command -v jq >/dev/null 2>&1 || { echo "jq not found"; exit 1; }
[ "${#EXPECTED_SPANS[@]}" -gt 0 ] || { echo "EXPECTED_SPANS is empty (no check)"; exit 1; }

# Is the LGTM container running? Docker and Finch list running containers with ps, Apple container with list
lgtm_running() { { "$CLI" ps 2>/dev/null || "$CLI" list 2>/dev/null; } | grep -qw aimf-lgtm; }

run_paths() {
  "$CLI" rm -f aimf-lgtm >/dev/null 2>&1 || true   # Finch does not accept run -d together with --rm, so remove it ourselves
  rm -rf "$OUT_DIR"; mkdir -p "$OUT_DIR"; chmod 777 "$OUT_DIR"
  rm -f "$APP_LOG"   # judge only the lines written by this run
  local net=(); [ -n "$LGTM_NETWORK" ] && net=(--network "$LGTM_NETWORK")
  "$CLI" run -d --name aimf-lgtm ${net[@]+"${net[@]}"} -m 4g -p 127.0.0.1:4318:4318 -p 127.0.0.1:3000:3000 \
    --mount "type=bind,source=$CONF_DIR,target=/etc/aimf,readonly" -v "$OUT_DIR:/out" \
    "$LGTM_IMAGE" --otelcol-config=/etc/aimf/otelcol-file.yaml >/dev/null || exit 1
  trap '"$CLI" rm -f aimf-lgtm >/dev/null 2>&1' EXIT
  # Wait for startup on the LGTM log, which works even where the host cannot reach LGTM
  for _ in $(seq 1 120); do
    "$CLI" logs aimf-lgtm 2>&1 | grep -q 'are up and running' && break
    lgtm_running || { echo "LGTM exited during startup. Last lines of its log:"; "$CLI" logs aimf-lgtm 2>&1 | tail -n 20; exit 1; }
    sleep 1
  done
  # If the host can reach the receiver, also wait until it accepts (where it cannot, move on after the timeout)
  for _ in $(seq 1 15); do curl -s -o /dev/null http://127.0.0.1:4318/ && break; sleep 1; done
  local endpoint="${OTLP_ENDPOINT:-http://127.0.0.1:4318}"
  if [ -z "${OTLP_ENDPOINT:-}" ] && [ -n "$LGTM_NETWORK" ]; then
    endpoint="http://aimf-lgtm:4318"
    if [ "$CLI" = container ]; then   # container names do not resolve on Apple container networks, so use the IP address
      endpoint="http://$("$CLI" inspect aimf-lgtm | jq -r '.[0].status.networks[0].ipv4Address' | cut -d/ -f1):4318"
    fi
  fi
  echo "  OTLP endpoint for the app: $endpoint"
  export OTEL_SERVICE_NAME="$SERVICE_NAME" OTEL_EXPORTER_OTLP_ENDPOINT="$endpoint"
  export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf" OTEL_METRIC_EXPORT_INTERVAL="${OTEL_METRIC_EXPORT_INTERVAL:-5000}"
  # Enable the instrumentation here (the Playbook's verify-snippets.md, "Instrumentation (Phase 5)"). Do not enable it when NO_AGENT=1
  if [ "${NO_AGENT:-0}" != "1" ]; then
    : # e.g. export <variable passed only to the app's JVM>="-javaagent:$OTEL_JAVAAGENT"
  fi
  bash "$GOLDEN_PATH" || { echo "golden-path failed"; exit 1; }
  bash "$ERROR_PATH" || { echo "error-path failed"; exit 1; }
  # Copy the app log that the verdict uses, so it survives even if a later app restart rotates the log
  cp "$APP_LOG" "$OUT_DIR/app-log.jsonl" 2>/dev/null && APP_LOG="$OUT_DIR/app-log.jsonl"
  echo "  app log judged: $APP_LOG"
  if [ "${KEEP_RUNNING:-0}" = 1 ]; then
    trap - EXIT
    sleep 5   # wait, without stopping, for the remaining buffer to be written to the file
    echo "  LGTM is kept running: http://127.0.0.1:3000 (remove: $CLI rm -f aimf-lgtm)"
  else
    # Before stopping, wait for the remaining buffer to be written to the file. Relying only on the write at stop can lose the last logs
    sleep 5
    "$CLI" stop aimf-lgtm >/dev/null 2>&1   # removing it is left to the trap after the verdict
  fi
}

svc='select(.resource.attributes | any(.key == "service.name" and .value.stringValue == $svc))'
spans()  { jq -c --arg svc "$SERVICE_NAME" "select(.resourceSpans) | .resourceSpans[] | $svc | .scopeSpans[]?.spans[]?" "$TELEMETRY"; }
logs()   { jq -c --arg svc "$SERVICE_NAME" "select(.resourceLogs) | .resourceLogs[] | $svc | .scopeLogs[]?.logRecords[]?" "$TELEMETRY"; }
points() { jq -c --arg svc "$SERVICE_NAME" "select(.resourceMetrics) | .resourceMetrics[] | $svc | .scopeMetrics[]?.metrics[]? | {name, p: (.histogram.dataPoints // .sum.dataPoints // .gauge.dataPoints // [])[]}" "$TELEMETRY"; }

rc=0
# Return the ADR number from the waiver record (<!-- OBS-WAIVED: OBS-N — ADR-M -->). Print nothing if there is none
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
  # OBS-1 spans for each step of the path
  missing=""; for s in "${EXPECTED_SPANS[@]}"; do printf '%s\n' "$names" | grep -qFx "$s" || missing="$missing [$s]"; done
  result OBS-1 "$([ -z "$missing" ]; echo $?)" "missing$missing"
  # OBS-2 the parents of expected spans exist
  orphan="$(spans | jq -r --argjson want "$(printf '%s\n' "${EXPECTED_SPANS[@]}" | jq -R . | jq -s .)" \
    'select(.name as $n | $want | index($n)) | select((.parentSpanId // "") != "") | .parentSpanId' | sort -u | comm -23 - <(printf '%s\n' "$ids"))"
  result OBS-2 "$([ -z "$orphan" ] && [ -z "$missing" ]; echo $?)" "parent span not found: ${orphan:-(depends on OBS-1)}"
  # OBS-3 logs arrive over OTLP
  n_logs="$(logs | wc -l | tr -d ' ')"
  result OBS-3 "$([ "$n_logs" -gt 0 ]; echo $?)" "no log records for service.name=$SERVICE_NAME"
  # OBS-4 logs correlate with spans
  linked="$(logs | jq -r 'select((.spanId // "") != "") | .spanId' | sort -u)"
  bad_ref="$(printf '%s\n' "$linked" | sed '/^$/d' | comm -23 - <(printf '%s\n' "$ids"))"
  result OBS-4 "$([ -n "$linked" ] && [ -z "$bad_ref" ]; echo $?)" "linked=$(printf '%s' "$linked" | grep -c .) unresolved=$(printf '%s' "$bad_ref" | grep -c .)"
  # OBS-5 an ERROR log with exception attributes and an ERROR span in the same trace
  err_logs="$(logs | jq -c 'select((.severityNumber // 0) >= 17 and (.spanId // "") != "" and any(.attributes[]?; .key == "exception.type"))')"
  err_traces="$(spans | jq -r 'select(.status.code == 2) | .traceId' | sort -u)"
  err_ok="$(printf '%s\n' "$err_logs" | sed '/^$/d' | jq -r .traceId | sort -u | comm -12 - <(printf '%s\n' "$err_traces"))"
  result OBS-5 "$([ -n "$err_ok" ]; echo $?)" "error logs with exception.type=$(printf '%s' "$err_logs" | grep -c .), error traces=$(printf '%s' "$err_traces" | grep -c .), both in the same trace=0"
  # OBS-6 the app's log is JSON Lines with trace_id and span_id
  if [ ! -s "$APP_LOG" ]; then result OBS-6 1 "app log missing or empty: $APP_LOG"
  else
    bad_json="$(awk 'NF' "$APP_LOG" | while IFS= read -r l; do printf '%s' "$l" | jq -e . >/dev/null 2>&1 || echo x; done | wc -l | tr -d ' ')"
    corr="$(jq -r 'select((.trace_id // "") != "" and (.span_id // "") != "") | 1' "$APP_LOG" 2>/dev/null | wc -l | tr -d ' ')"
    result OBS-6 "$([ "$bad_json" -eq 0 ] && [ "$corr" -gt 0 ]; echo $?)" "non-JSON lines=$bad_json, lines with trace_id+span_id=$corr"
  fi
  # OBS-7 http.server.request.duration has the golden-path routes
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
  # OBS-8 metric attributes stay low-cardinality
  bad_keys="$(points | jq -r '.p.attributes[]?.key' | grep -E '^(url\.(path|full|query)|user\.|session\.|enduser\.)' | sort -u | tr '\n' ' ')"
  result OBS-8 "$([ -z "$bad_keys" ] && points | jq -e -s 'length > 0' >/dev/null; echo $?)" "no metric data points, or high-cardinality attribute keys: ${bad_keys:-none}"
}

[ "${CHECK_ONLY:-0}" = 1 ] || run_paths
check_all
exit $rc
```

An empty `EXPECTED_SPANS` is a FAIL.
An empty expected list does not mean "no violations"; it means "no check".
For the same reason, OBS-8 also fails when there are no metric data points at all.

#### How to pick the expected spans

For the first run, run a copy with a single nonexistent name all the way through, and collect the spans that actually appeared in `telemetry.jsonl` (do not write names you have not observed).
Then, for each golden-path step, pick from these two kinds:

- The server-side span that receives that step's operation (usually a POST route)
- If the step writes data, the matching DB write span (such as `INSERT <table>`)

Fetching static files is often collapsed into a route pattern such as `GET /<context>/*` and does not identify a step on the path, so do not pick it.
Picking per step shows where on the path the instrumentation is missing when the check fails.
The span names of HTTP steps (`<method> <route>`) are also used by OBS-7 to match metrics.
Record the chosen spans and the rationale (which step each corresponds to) under `02-test/test-results/`.

When RUM applies, add the snippet check to the same script.
Start the app with a placeholder App monitor ID and confirm with `curl` and `grep -F` that the target page's HTML contains that ID.
The snippet check restarts the app, so with a configuration that rotates the log on every start (log4j2's `OnStartupTriggeringPolicy`, for example), `APP_LOG` changes.
The script copies `APP_LOG` into `OUT_DIR` before the verdict and judges the copy, so the verdict is not affected.
The location of the log used for the verdict is printed on the `app log judged:` line of the run's output.

### 8. Record the negative tests (CP-13)

Show that the check really detects gaps.
Run the two kinds below, and record how each was broken and the observed result under `02-test/test-results/`.

| Negative test | How to break it | Expected result |
|----------|-------|------------|
| Missing instrumentation | Run the same script with `NO_AGENT=1` | The paths themselves pass, and the check fails with `no telemetry written` (with no telemetry, it does not proceed to the per-item verdicts) |
| The verdict alone | With `CHECK_ONLY=1`, pass synthetic files in `TELEMETRY` and `APP_LOG` | Mixing in a non-JSON line makes OBS-6 fail, and adding a `url.path` attribute makes OBS-8 fail |

When OBS-5 fails on the real app, also pass a synthetic file with `CHECK_ONLY=1` that has an ERROR log with exception attributes and an ERROR span in the same trace, and confirm it PASSes.
This shows the check does not always fail.

`OTEL_SDK_DISABLED=true` can also disable the instrumentation, but confirm for each implementation that it supports this variable.
Confirm in the same way that the RUM check fails when its configuration is removed.

### 9. Register it in verify.sh

```bash
REQUIRE_OBSERVABILITY=1
OBSERVABILITY_TESTS=(
  "02-test/integration/otel-check.sh"
)
```

With `REQUIRE_OBSERVABILITY=1`, the integration gate fails when no check is registered.
Removing the check after instrumentation is in lets missing instrumentation pass silently, so treat removing it as HOLD-3 (a change to the expected list).

When the migration is complete and `OBSERVABILITY_TESTS` is still empty, `./verify.sh` prints observability setup as a remaining task right after all-PASS.
The notice is not a FAIL and does not change the exit code.
It disappears once a check is registered.
A project that chose "no instrumentation" in step 1 keeps seeing it.
There is no marker that turns it off.
The reason for not instrumenting is in the ADR, so the notice needs no action.

## Tiers

| Work | Tier |
|------|------|
| Deciding the instrumentation approach, deciding not to instrument | Tier 2 (HOLD-7, with an ADR draft) |
| Changes to the app's code (SDK initialization, the RUM snippet, the logging library's configuration and dependencies) | Tier 2 (show the diff and get approval) |
| Collector configuration, writing and adjusting the check script | Tier 0 |
| Choosing the error path | Tier 1 (keep the rationale) |
| Registering `EXPECTED_SPANS` for the first time, and changing it later | First registration is Tier 1 (keep the rationale). Changes are HOLD-3 |
| Classifying the cause of a FAIL, opening the ledger row, fixing an instrumentation configuration gap | Tier 0 |
| Fixing an emission gap (a change to the app's code or configuration) | Tier 2 (show the diff and the evidence, and get approval) |
| Deciding whether to fix or waive an app behavior problem (such as swallowed errors) | Tier 2 (HOLD-2, with an ADR draft) |
| Waiving an item (`OBS-WAIVED`) | Tier 2 (a person decides, and the ADR states the reason) |
| Removing the whole check, setting `REQUIRE_OBSERVABILITY` back to 0 | Tier 2 (ADR, HOLD-3) |

## Reading a failure

| Symptom | Suspect first |
|------|-------------|
| `no telemetry written` | The destination environment variables do not reach the app's process. If the golden path starts the app as a child process, confirm the variables are inherited |
| OBS-1 `missing` | The path of that operation uses a library outside the automatic instrumentation's coverage, or the golden path does not exercise that operation. With a test-host setup (the app runs inside the test process), service.name may be that of the test process |
| OBS-3 or OBS-4 fails | The logging library is outside the automatic instrumentation's coverage, or the log exporter is disabled |
| OBS-5 fails | The app writes the exception only into the message string (it does not pass the exception object to the logging library), or it swallows the error and returns a normal response. Also confirm in the app's log that the error path actually raises an exception |
| OBS-6 fails | The JSON layout is not applied, or the MDC `trace_id` and `span_id` are not emitted as fields |
| OBS-7 fails | The metric export interval is long and nothing was exported before the path ended (`OTEL_METRIC_EXPORT_INTERVAL`), or the HTTP route names differ from `EXPECTED_SPANS` |
| OBS-8 fails | SDK instrumentation attaches concrete URLs or IDs to metrics as attributes |
| LGTM fails to start | A conflict on port 4318 or 3000, not enough memory (`-m`), write permission on the output directory, or a different mount syntax for the runtime. Or an `aimf-lgtm` from a previous run remains (remove it with `"$CLI" rm -f aimf-lgtm`) |
| The run stops with `LGTM exited during startup` | One of the components inside LGTM exited while starting. Find which one in the log lines printed after the message. If it is Pyroscope, the container network's addresses may not be in a private range ("Network address range" in step 4) |
| The golden path fails with `no space left on device` | The container runtime's disk has run out. LGTM still starts, so the failure first appears in a container created later. Check with "Disk space" in step 4, show a person what can be removed, and stop (HOLD-6) |
| With the app in a container, the check reports `no telemetry written` | The destination is still `127.0.0.1`. Check that `LGTM_NETWORK` is passed and that `OTEL_EXPORTER_OTLP_ENDPOINT` reaches the app container. With Apple `container`, send to the IP address rather than the container name |
| It starts but no file is written | The exporter names in the overlay do not match that LGTM version's default configuration. Check the startup log for collector errors |
| In the file but not in Grafana | The check ran without `KEEP_RUNNING=1` (the container is stopped after the verdict, so the data is gone), or the backends have not finished starting (wait until the container log shows `are up and running`) |

Record the investigation in the hypothesis log of skills/migration-troubleshooting.
