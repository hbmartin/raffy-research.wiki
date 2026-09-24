# LLM Evals and Observability

Status: reference for branch `worktree-arizephoenixpoc` at `02d6eb90` (2026-09-24), 15 commits on top of `main` at `f8be24f6`. This page describes the code as it stands, including the places where it falls short of its intent. Those are collected in [Known issues and gaps](#known-issues-and-gaps).

The branch connects the intelligence pipeline to [Arize Phoenix](https://phoenix.arize.com) in three ways:

1. **Tracing.** The server's OpenTelemetry tracer provider can export traces to Phoenix as a second OTLP destination, next to (or instead of) the primary collector.
2. **In-app eval recording.** A hexagonal `EvalExperimentPort` lets the dev AI console record source summaries and report verdicts to Phoenix datasets and experiments. A no-op adapter keeps it off when Phoenix isn't configured.
3. **An offline eval harness.** The `pnpm eval:phoenix` CLI reads **eval cases**, which are git-stored snapshots of everything a report prompt consumes. It pins each case to a Phoenix dataset for life and runs experiments that score generated summaries and reports with deterministic code evaluators and optional per-dimension LLM judges.

## Contents

- [At a glance](#at-a-glance)
- [History](#history)
- [Observability and tracing](#observability-and-tracing)
- [In-app eval recording](#in-app-eval-recording)
- [The eval CLI](#the-eval-cli)
- [Eval cases](#eval-cases)
- [Pinning cases to Phoenix datasets](#pinning-cases-to-phoenix-datasets)
- [Evaluators](#evaluators)
- [LLM judges, scoped per dimension](#llm-judges-scoped-per-dimension)
- [Summary modes and splits](#summary-modes-and-splits)
- [Prompts, versions and model plumbing](#prompts-versions-and-model-plumbing)
- [Naming reference](#naming-reference)
- [Configuration reference](#configuration-reference)
- [Tests](#tests)
- [Known issues and gaps](#known-issues-and-gaps)
- [Runbook](#runbook)

## At a glance

| Area | Files | What it does |
| --- | --- | --- |
| Trace export | `src/composition/telemetry/otel.server.ts`, `src/modules/kernel/infrastructure/config/telemetry.ts` | Adds a Phoenix `BatchSpanProcessor` to the server `NodeTracerProvider`. Lets a Phoenix-only setup initialise without a primary collector. |
| LLM call telemetry flag | `src/modules/intelligence/infrastructure/local-ai/local-text-generator.ts`, `src/modules/intelligence/infrastructure/openai/report-generator-openai.ts` | Sets `experimental_telemetry: { isEnabled: true }` on every AI SDK call. It does nothing under AI SDK v7; see [LLM spans](#llm-spans-the-gap). |
| Eval port | `src/modules/intelligence/application/ports/eval-experiment-repository.ts` | `EvalExperimentPort` with `recordReportGeneration`, `recordReportEvaluation` and `recordSummaryEvaluation`. |
| Adapters | `src/modules/intelligence/infrastructure/phoenix/eval-experiment-phoenix.ts`, `eval-experiment-noop.ts` | The Phoenix REST adapter (datasets and experiments) and a no-op fallback. |
| Composition | `src/composition/intelligence-local-ai.ts` | `getEvalExperiment()` picks the adapter from `getPhoenixConfig()`. |
| Stream hooks | `src/modules/intelligence/transport/http/local-ai-stream-handler.ts` | `summarize_sources` and `evaluate_report` record to Phoenix after each result. |
| Eval CLI | `scripts/run-phoenix-eval.ts`, `package.json` (`eval:phoenix`) | Six commands: `export`, `compare`, `summarize`, `evaluate`, `generate`, `full`. |
| Eval cases | `scripts/eval/case.ts`, `scripts/eval/export-case.ts`, `fixtures/eval/<case>/` | Git-stored snapshots of prompt inputs plus the reference report. |
| Dataset pinning | `scripts/eval/phoenix-dataset.ts` | `ensureDataset` binds each case purpose to one Phoenix dataset and versions its examples. |
| Code evaluators | `scripts/eval/summary-evaluators.ts`, inline in `runCompare` | 7 reference-free summary checks and 7 report-vs-reference checks. |
| LLM judges | `scripts/eval/judge-evaluators.ts`, `src/modules/intelligence/application/generation/build-judge-prompts.ts` | Claim support, coverage and noise, each with its own narrowly scoped prompt. |
| Shared prompt | `src/modules/intelligence/application/generation/build-source-summary-prompt.ts` | The source-summary prompt, moved out of the stream handler so the app and the CLI share it. |
| Domain helper | `src/modules/intelligence/domain/report-data.ts` | `collectCitedSourceIds`: every `source_ids[]` and `source_id` in a report. |
| Model plumbing | `local-ai/config.ts`, `local-text-generator.ts`, `domain/local-ai.ts`, `report-generator-local-ai.ts` | `OLLAMA_NUM_CTX` and an optional `temperature` (judges only). |
| Repository | `application/ports/source-repository.ts`, `infrastructure/drizzle/source-repository-drizzle.ts` | Optional `modelName` filter on `listLatestSummariesForSources`. |
| Public gates | `src/modules/intelligence/index.ts`, `backend.ts` | Export judge and summary prompt builders, the port types, `getPhoenixConfig` and both adapter factories. |
| Tooling | `.env.ai.example`, `.oxfmtrc.json`, `README.md` | Env docs, fixtures excluded from formatting, a README section on eval cases. |
| Tests | `tests/unit/scripts/*.unit.spec.ts`, `tests/unit/modules/intelligence/infrastructure/local-ai.unit.spec.ts` | Dataset pinning, evaluators, judges, `num_ctx`. |

The system has two channels to Phoenix: OTLP traces from the running server, and REST calls for datasets and experiments. Both the running app and the CLI make REST calls.

```mermaid
flowchart LR
  subgraph app["App server - pnpm dev"]
    console["Dev AI console"]
    stream["local-ai-stream-handler<br/>POST /api/dev/intelligence/local-ai/stream"]
    otel["NodeTracerProvider<br/>initOpenTelemetryServer"]
  end

  subgraph module["src/modules/intelligence - shared code"]
    gen["Prompt builders and generateLocalText<br/>codex-cli, claude-code, ollama"]
    port["EvalExperimentPort<br/>Phoenix or no-op adapter"]
  end

  subgraph cli["Eval CLI - pnpm eval:phoenix"]
    run["scripts/run-phoenix-eval.ts<br/>with scripts/eval/*"]
  end

  cases[("fixtures/eval/CASE/<br/>git-stored eval cases")]
  db[("Postgres or Neon")]
  raw[(".local-ai-runs/RUN_ID/<br/>raw prompts and outputs")]
  collector["Primary OTLP collector<br/>OTEL_COLLECTOR_URL"]

  subgraph phoenix["Arize Phoenix"]
    traces["Trace project: default"]
    datasets["Datasets and versions"]
    experiments["Experiments and<br/>evaluator annotations"]
    exptraces["Per-experiment<br/>trace projects"]
  end

  console --> stream
  stream --> gen
  stream --> port
  stream --> db
  run --> gen
  run --> port
  gen --> raw
  port -- "REST, PHOENIX_APP_URL" --> datasets
  port --> experiments
  otel -- "OTLP traces, PHOENIX_COLLECTOR_URL" --> traces
  otel -- "traces, metrics, logs" --> collector
  db -- "export" --> cases
  cases -- "case runs" --> run
  run -- "ensureDataset" --> datasets
  run -- "runExperiment" --> experiments
  experiments -.-> exptraces
```

## History

| Commit | Date | Change |
| --- | --- | --- |
| `46803785` | 2026-06-19 | Phoenix OTLP trace exporter, `EvalExperimentPort` with Phoenix and no-op adapters, first `run-phoenix-eval.ts`. |
| `0a49cd4d` | 2026-06-22 | Switched to Phoenix `runExperiment` with evaluators; added `compare`; fixed truncation splitting surrogate pairs in the report prompt. |
| `bbb61169` | 2026-06-22 | `ollamaBaseUrl` passed through every CLI LLM call. |
| `e398c9b9` | 2026-06-22 | Five more compare evaluators; `--fixture` loading; reference fixtures. |
| `ba8a43c0` | 2026-09-16 | `OLLAMA_NUM_CTX`, plus env comments. |
| `17ef448f` | 2026-09-17 | Unit tests for `num_ctx` handling. |
| `d95cf8db` | 2026-09-17 | Eval cases stored in git; each case pinned to one Phoenix dataset. |
| `e68592c3` | 2026-09-18 | Dataset lookup through the exported `getDataset`; version pinning. |
| `eadfda14` | 2026-09-18 | Summary-quality evaluators; generated vs stored modes; one dataset per case purpose (format v2). |
| `066d7441` | 2026-09-18 | Fixed `sample` split for cheap summary runs. |
| `d25421cd` | 2026-09-18 | `fixtures` excluded from oxfmt so exported JSON stays byte-stable. |
| `c0203b26` | 2026-09-21 | Per-dimension LLM judges on `compare`. |
| `42249d0b` | 2026-09-21 | `--reconcile` replaces stale dataset examples; explicit `process.exit`. |
| `aef5b4a6` | 2026-09-21 | `compare` says when it ignores `--sample`/`--split`. |
| `02d6eb90` | 2026-09-21 | Merge of `main`: AI SDK v7, `ollama-ai-provider-v2` 4, SSR/telemetry rewrite. |

```mermaid
timeline
  title Branch history
  section Tracing and first harness
    2026-06-19 : 46803785 Phoenix exporter, eval port, first CLI
    2026-06-22 : 0a49cd4d runExperiment, compare, surrogate fix
               : bbb61169 ollamaBaseUrl everywhere
               : e398c9b9 report evaluators and fixtures
  section Local models
    2026-09-16 : ba8a43c0 OLLAMA_NUM_CTX
    2026-09-17 : 17ef448f num_ctx tests
  section Cases and pinning
    2026-09-17 : d95cf8db git-stored cases pinned to datasets
    2026-09-18 : e68592c3 getDataset and version pins
               : eadfda14 summary evaluators and format v2
               : 066d7441 sample split
               : d25421cd fixtures excluded from formatting
  section Judges and repair
    2026-09-21 : c0203b26 per-dimension LLM judges
               : 42249d0b reconcile stale examples
               : aef5b4a6 compare warns on ignored split
               : 02d6eb90 merge main with AI SDK v7
```

## Observability and tracing

### Boot sequence

The branch doesn't change how telemetry boots; it only changes what `initOpenTelemetryServer` builds. The merge took `main`'s rewrite of the boot path and put the Phoenix processor back on top of it.

```mermaid
sequenceDiagram
  autonumber
  participant Inst as instrument.server.mjs
  participant Nitro as Nitro plugin bootstrap.ts
  participant Server as src/server.ts
  participant Init as initTelemetryServer
  participant OTel as initOpenTelemetryServer
  participant Cfg as getTelemetryConfig

  Inst->>Inst: initSentryServer - errors only, skipOpenTelemetrySetup
  Nitro->>Cfg: eager getTelemetryConfig and getAuthConfig
  Cfg-->>Nitro: config, or ConfigurationError that stops boot
  Server->>Init: initTelemetryServer()
  Init->>OTel: initOpenTelemetryServer()
  OTel->>Cfg: getTelemetryConfig()
  OTel-->>Init: OTel adapter, or undefined when off or failed
  Init->>Init: createTelemetryAdapterChain, then setTelemetry
  Note over Server: each request runs inside runWithServerTelemetryUserContext
```

### The `initOpenTelemetryServer` state machine

The function is idempotent. Its module-level state moves from `new` to `ready` or `failed` once, and every later call returns the cached adapter. Configuration errors are deliberately thrown outside the SDK failure boundary. SDK errors are caught, whatever was built is shut down, and `{"event":"telemetry.sdk_init_failed"}` is written to stderr. There is no retry.

```mermaid
stateDiagram-v2
  [*] --> new
  new --> readConfig: first call
  readConfig --> [*]: ConfigurationError is thrown
  readConfig --> registerGlobals: config ok
  registerGlobals --> failed: context manager or propagator already registered
  registerGlobals --> readyOff: no OTEL_COLLECTOR_URL and no PHOENIX_COLLECTOR_URL
  registerGlobals --> build: at least one collector URL
  build --> failed: SDK error, built providers shut down
  build --> ready: global providers set, adapter created
  state "ready, telemetry off" as readyOff
  state "build tracer, meter and logger providers" as build
  state "register Sentry context manager and W3C propagators" as registerGlobals
```

The branch changes one guard: an unset primary collector no longer turns telemetry off if Phoenix is configured.

```ts
// main
if (!config.collectorUrl) { state = 'ready'; return undefined; }

// this branch
// Phoenix is a second, independent trace destination: a Phoenix-only
// setup must still initialise, so neither URL alone may short-circuit.
if (!config.collectorUrl && !config.phoenixCollectorUrl) { state = 'ready'; return undefined; }
```

The span processors are built conditionally, and the meter and logger providers are built only when `OTEL_COLLECTOR_URL` is set. That means a Phoenix-only setup builds no meter or logger provider, and registers neither globally.

### Tracer topology

```mermaid
flowchart LR
  subgraph producers["Server span producers"]
    http["http.request METHOD route<br/>observeHttpRequest"]
    sfn["Server function spans"]
    dbs["db.MODEL.OPERATION<br/>observeRepository"]
    rq["Route and query spans"]
    llm["AI SDK LLM spans<br/>not emitted under v7"]
  end

  provider["NodeTracerProvider<br/>ParentBasedSampler, root TraceIdRatio<br/>resource: service.name, service.version,<br/>deployment.environment.name"]

  bsp1["BatchSpanProcessor"]
  bsp2["BatchSpanProcessor"]
  exp1["OTLPTraceExporter, protobuf<br/>headers from resolveCollectorHeaders"]
  exp2["OTLPTraceExporter, protobuf<br/>Authorization: Bearer PHOENIX_API_KEY"]
  primary["OTEL_COLLECTOR_URL + /v1/traces"]
  phx["PHOENIX_COLLECTOR_URL + /v1/traces"]
  meter["MeterProvider, 30s export<br/>OTEL_COLLECTOR_URL + /v1/metrics"]
  logger["LoggerProvider<br/>OTEL_COLLECTOR_URL + /v1/logs"]

  http --> provider
  sfn --> provider
  dbs --> provider
  rq --> provider
  llm -.-> provider
  provider -- "if OTEL_COLLECTOR_URL" --> bsp1 --> exp1 --> primary
  provider -- "if PHOENIX_COLLECTOR_URL" --> bsp2 --> exp2 --> phx
  meter -.- primary
  logger -.- primary
```

What each destination receives:

| Signal | Primary collector (`OTEL_COLLECTOR_URL`) | Phoenix (`PHOENIX_COLLECTOR_URL`) |
| --- | --- | --- |
| Server traces | Yes | Yes |
| Metrics | Yes | No |
| Logs | Yes | No |
| Browser traces | Yes, through the same-origin proxy | No |
| Exporter headers | `OTEL_EXPORTER_OTLP_*` merged by `resolveCollectorHeaders` | `Authorization: Bearer <PHOENIX_API_KEY>` only, omitted when the key is unset |
| Sampling | `OTEL_TRACES_SAMPLE_RATE` | The same sampler; lowering the rate thins Phoenix too |

### What lands in Phoenix today

Phoenix receives every sampled server span, because its processor sits on the global tracer provider:

| Span | Produced by | Notes |
| --- | --- | --- |
| `http.request <METHOD> <route>` | `observeHttpRequest` in `src/composition/telemetry/request-observability.ts` | ID-like path segments become `$id`. Attributes include `http.request.method`, `http.route`, `server.address`, `tanstack.handler_type`, `app.request_id` and `url.scheme`. W3C `traceparent`/`baggage` are extracted from the request. `/api/telemetry/*` is skipped. |
| Server function spans | `src/platform/lib/tanstack-start/server-function-handler.ts` | |
| `db.<model>.<operation>` | `observeRepository` in `src/modules/kernel/infrastructure/db/observability.ts` | All five intelligence Drizzle repositories are wrapped, so source, summary and report reads and writes show up. |
| Route, query and runtime-config spans | `src/platform/router/*`, `src/platform/lib/tanstack-query/observability.ts`, `src/platform/runtime-config/server.ts` | |

These are generic application spans. Nothing sets OpenInference attributes (`openinference.span.kind`, `openinference.project.name`), so Phoenix files them under its `default` project with an unknown span kind. It shows no prompt, completion or token panels for them.

Browser spans never reach Phoenix. The client `WebTracerProvider` exports to a same-origin proxy that forwards only to the primary collector:

```mermaid
flowchart LR
  browser["Browser WebTracerProvider<br/>otel.client.ts"] --> proxy["Same-origin proxy<br/>/api/telemetry/otel/v1/traces"]
  proxy --> primary["OTEL_COLLECTOR_URL"]
  proxy -. "never" .-> phx["Phoenix"]
  server["Server NodeTracerProvider"] --> primary
  server --> phx
```

### LLM spans: the gap

`generateLocalText` (all local providers) and the production OpenAI report generator both pass `experimental_telemetry: { isEnabled: true }`. On AI SDK 6 that made each `streamText`/`generateText` call emit spans on the global tracer, and so to Phoenix. The merge moved the branch to AI SDK 7 (`ai@7.0.102`), whose [migration guide](https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0) says:

> OpenTelemetry span collection is no longer built into the `ai` package. To continue receiving OpenTelemetry traces, you must install the new `@ai-sdk/otel` package and register the `OpenTelemetry` instance globally.

Nothing in `src/`, `scripts/` or `instrument.server.mjs` calls `registerTelemetry`, and `@ai-sdk/otel` isn't a direct dependency. It appears in the lockfile only transitively, under `@arizeai/phoenix-client`. **So today, no LLM call produces a span.** Under v7, `experimental_telemetry` is also a deprecated alias of `telemetry`. `docs/ai-sdk-v7-opportunities.md` already lists registering `@ai-sdk/otel` as an unimplemented follow-up.

```mermaid
flowchart TD
  aiCall["streamText or generateText<br/>experimental_telemetry isEnabled"] --> reg{"@ai-sdk/otel<br/>registered?"}
  reg -- "no, today" --> none["No LLM spans at all"]
  reg -- "yes" --> spans["AI SDK spans on the global tracer"]
  spans --> oi{"OpenInference span<br/>processor on the Phoenix exporter?"}
  oi -- "no" --> unk["Phoenix shows generic spans<br/>unknown kind, no prompt or token panels"]
  oi -- "yes" --> good["Phoenix shows LLM spans<br/>prompts, completions, token counts"]
```

Closing the gap takes four changes:

1. Add `@ai-sdk/otel` and call `registerTelemetry(new OpenTelemetry(...))` once, after `initOpenTelemetryServer`, so AI SDK spans use the existing provider.
2. Put the OpenInference span processor from `@arizeai/openinference-vercel` in front of the Phoenix exporter. It maps AI SDK attributes to the conventions Phoenix renders. A resource or span attribute for `openinference.project.name` would route spans to a named project instead of `default`.
3. Pass a `functionId` and metadata (`action`, `label`, `runId`) on each call. `generateLocalText` already has all three, but none reach a span today.
4. Decide on input and output recording. `docs/ai-sdk-v7-opportunities.md` recommends turning it off by default for private research data.

Until then, the only per-call record of an LLM interaction is the raw output file (see [Raw model I/O](#raw-model-io)).

### Experiment traces

Phoenix experiments carry their own tracing, separate from the app's. In `@arizeai/phoenix-client` 6.14.2 (the version the lockfile resolves), `runExperiment` registers a **private** tracer provider through `@arizeai/phoenix-otel` with `global: false`. Its project is named `<dataset name>-exp-<ISO timestamp>`. Every `runExperiment` call on this branch also passes `setGlobalTracerProvider: false`, so an experiment can never replace the app's global provider.

```mermaid
sequenceDiagram
  autonumber
  participant CLI as run-phoenix-eval.ts
  participant RE as phoenix-client runExperiment
  participant TP as Private tracer provider
  participant API as Phoenix REST
  participant Task as task(example)
  participant Ev as Evaluators

  CLI->>RE: dataset, task, evaluators, setGlobalTracerProvider false
  RE->>API: getDataset - version and splits
  RE->>TP: register project DATASET-exp-ISO, global false
  RE->>API: POST /v1/datasets/ID/experiments
  loop each example, bounded by concurrency
    RE->>Task: run
    Task-->>RE: output
    RE->>API: POST /v1/experiments/ID/runs
    TP-->>API: task span, OpenInference kind CHAIN
  end
  loop each run and evaluator
    RE->>Ev: evaluate with input, output, expected
    Ev-->>RE: score, label, explanation, metadata
    RE->>API: POST /v1/experiment_evaluations
  end
  RE-->>CLI: experiment with id
```

With `dryRun` (the CLI's `--limit`), the run happens locally and nothing is recorded.

### Raw model I/O

Every `generateLocalText` call, from both the app and the CLI, writes a JSON file to `${LOCAL_AI_RAW_OUTPUT_DIR}/<runId>/<epoch>-<uuid>-<label>.json`. The default directory is `.local-ai-runs`. The file holds `{ provider, model, label, prompt, text, rawEvents, toolEvents }`; on failure it gets an `-error` suffix and an `error` field. Each CLI invocation uses one `runId`, and the labels (`source-summary-<id>`, `compare-<reportId>`, `judge-coverage`, …) name the call. These files are the only complete record of prompts and completions, and they diff cleanly between runs.

### Tracing configuration

| Variable | Read by | Default | Meaning |
| --- | --- | --- | --- |
| `PHOENIX_COLLECTOR_URL` | `telemetry.ts`, as `z.string().url().optional()` | unset | Base OTLP URL for Phoenix traces. The code appends `/v1/traces`. |
| `PHOENIX_API_KEY` | `telemetry.ts` (exporter) and `intelligence/infrastructure/config/runtime.ts` (REST) | unset | Bearer token for both channels. |
| `OTEL_COLLECTOR_URL` | `telemetry.ts` | unset | Primary collector. **Required in production**, so a Phoenix-only setup only works outside `NODE_ENV=production` or with validation skipped. |
| `OTEL_TRACES_SAMPLE_RATE` | `telemetry.ts` | `1` | Root sampling ratio, shared by both trace destinations. |
| `OTEL_SERVICE_NAME` / `OTEL_SERVICE_VERSION` | `telemetry.ts` | `start-ui-web` / unset | Resource attributes on every span. |
| `OTEL_ENVIRONMENT` | `telemetry.ts` | Sentry env, then `production`/`local` | `deployment.environment.name`. |

Three things are easy to get wrong:

- **Don't end `PHOENIX_COLLECTOR_URL` with `/v1`.** `signalUrl` appends `/v1/traces`, and `.env.ai.example` suggests `https://app.phoenix.arize.com/v1`. That example produces `…/v1/v1/traces`, and every export is dropped. Use the base URL.
- **A blank value stops boot.** `PHOENIX_COLLECTOR_URL=` (uncommented, empty) fails `.url()` validation and throws `ConfigurationError` from the Nitro bootstrap plugin. Comment the line out instead.
- **Tracing and eval recording are independent.** `PHOENIX_COLLECTOR_URL` turns on trace export. `PHOENIX_APP_URL` plus `PHOENIX_API_KEY` turn on dataset and experiment recording. Either works without the other.

## In-app eval recording

### The port

The port follows the module rules: application code owns the interface, infrastructure owns the Phoenix SDK, and composition picks the implementation. Every method returns `ApplicationResult`. The Phoenix adapter catches SDK failures and maps them to `AppError { code: 'PHOENIX_EVAL_ERROR', category: 'system', status: 502 }`.

```mermaid
classDiagram
  direction LR
  class EvalExperimentPort {
    <<interface>>
    +recordReportGeneration(input) ApplicationResult
    +recordReportEvaluation(input) ApplicationResult
    +recordSummaryEvaluation(input) ApplicationResult
  }
  class ReportGenerationInput {
    workspaceId
    reportId
    prompt
    reportData
    modelName
    modelProvider
  }
  class ReportEvalInput {
    workspaceId
    reportId
    reportData
    sources
    evaluation
    modelName
    modelProvider
  }
  class SummaryEvalInput {
    workspaceId
    sourceRecordId
    sourceContent
    summary
    modelName
    modelProvider
  }
  class PhoenixEvalAdapter {
    appUrl
    apiKey
    dynamic import of phoenix-client
  }
  class NoopEvalAdapter {
    returns Ok with noop ids
  }
  class LocalAiStreamHandlerDeps {
    evalExperiment
  }
  class RunPhoenixEval {
    getEvalAdapter()
  }
  EvalExperimentPort <|.. PhoenixEvalAdapter : createPhoenixEvalAdapter
  EvalExperimentPort <|.. NoopEvalAdapter : createNoopEvalAdapter
  EvalExperimentPort ..> ReportGenerationInput
  EvalExperimentPort ..> ReportEvalInput
  EvalExperimentPort ..> SummaryEvalInput
  LocalAiStreamHandlerDeps --> EvalExperimentPort
  RunPhoenixEval --> EvalExperimentPort
```

`ReportEvalInput.evaluation` is `{ claim_support, coverage, noise, violations[], missed_signals[], summary }`. `SummaryEvalInput.summary` is `{ summaryText, evidenceCandidateText }`.

### Adapter selection

```mermaid
flowchart TD
  load["src/composition/intelligence-local-ai.ts<br/>evaluated once at module load"] --> cfg["getPhoenixConfig()"]
  cfg --> check{"PHOENIX_APP_URL and PHOENIX_API_KEY<br/>both non-blank after trim?"}
  check -- "yes" --> phx["createPhoenixEvalAdapter with appUrl and apiKey"]
  check -- "no" --> noop["createNoopEvalAdapter()"]
  phx --> deps["LocalAiStreamHandlerDeps.evalExperiment<br/>fixed until the server restarts"]
  noop --> deps
```

Only the local-AI composition wires the port. The production cron path (`src/composition/intelligence-jobs.ts`, OpenAI) has no eval hook.

### Stream-handler hooks

The dev AI console (`POST /api/dev/intelligence/local-ai/stream`, dev only, NDJSON) records in two places:

```mermaid
sequenceDiagram
  autonumber
  actor Op as Operator
  participant UI as Dev AI console
  participant H as local-ai-stream-handler
  participant LLM as generateLocalText
  participant DB as Postgres
  participant Port as EvalExperimentPort
  participant PX as Phoenix REST

  Op->>UI: summarize_sources
  UI->>H: POST stream
  loop each period source, one at a time
    H->>LLM: buildSourceSummaryPrompt(source)
    LLM-->>H: summary and evidence_candidate JSON
    H->>DB: createSourceSummary, local-source-summary-v1
    H-->>UI: artifact source_summary
    H->>Port: await recordSummaryEvaluation
    Port->>PX: createDataset summary-evals-WORKSPACE
    Port->>PX: runExperiment summary-eval-SOURCE-TS, no evaluators
    Port-->>H: Result, ignored
  end

  Op->>UI: evaluate_report
  UI->>H: POST stream
  H->>DB: latest published report and period sources
  H->>LLM: buildEvalPrompt, report-eval-v1
  LLM-->>H: verdict JSON
  H-->>UI: artifact report_evaluation
  opt verdict parsed
    H->>Port: await recordReportEvaluation
    Port->>PX: createDataset report-evals-WORKSPACE
    Port->>PX: runExperiment eval-REPORT-TS with claim_support, coverage, noise
    Port-->>H: Result, ignored
  end
```

Both hooks are `await`ed inside the NDJSON loop, so every Phoenix round-trip delays the stream, and the returned `Result` is never inspected. A Phoenix outage is invisible except as latency. The `generate_report` and `full_workflow` generation path has no hook.

### What the Phoenix adapter records

| Method | Dataset | Example | Experiment | Evaluators | Called by |
| --- | --- | --- | --- | --- | --- |
| `recordSummaryEvaluation` | `summary-evals-<workspaceId>` | input: source title, provider, `contentText` (first 8000 chars); output: the summary | `summary-eval-<sourceRecordId>-<ts>`; the task echoes the summary | None; it records, it doesn't score | Stream handler; CLI `summarize` without `--case` |
| `recordReportEvaluation` | `report-evals-<workspaceId>` | input: sources (first 4000 chars each); output: `reportData` | `eval-<reportId>-<ts>`; the task echoes the verdict | CODE `claim_support`, `coverage`, `noise`: pass through the judge's raw 1–5 numbers, `label` = evaluator name | Stream handler; CLI `evaluate` |
| `recordReportGeneration` | `report-generations-<workspaceId>` | input: ids, the literal prompt name `report-generation`, model; output: the report | None | None | CLI `generate` only |

Implementation notes:
- The SDK is loaded with dynamic `import()`, so `@arizeai/phoenix-client` stays off the eager server import path.
- Each call builds a fresh client.
- `recordReportGeneration` calls `createDataset` with no examples, then `appendDatasetExamples`. It returns `{ datasetId, exampleId }`, but `exampleId` actually holds the new version id.
- All three methods call `createDataset` with a fixed per-workspace name. With the resolved client (6.14.2), `createDataset` sends `action: "update"`. On a Phoenix server that supports it, each call **replaces** the dataset's examples with the one being recorded, so these datasets never accumulate history. See [Known issues](#known-issues-and-gaps).

## The eval CLI

### Invocation

```bash
pnpm eval:phoenix <command> --workspace <id> [options]
# = dotenv -e .env -e .env.local -e .env.ai.local -- node ./run-jiti ./scripts/run-phoenix-eval.ts
```

`dotenv-cli` keeps the **first** value it sees, so `.env.ai.local` can only add keys the earlier files leave unset. `LOCAL_AI_*`, `OLLAMA_*` and `PHOENIX_*` aren't in `.env`, so they work from `.env.ai.local`. `DATABASE_DRIVER` is in `.env`, so it doesn't. The README's "Environment layering" section covers this.

Every log line has the form `[phoenix-eval] <message> <json>`. Every path through `main` except `export` ends in `process.exit(0)`, or `process.exit(1)` on a fatal error. Without that, the telemetry exporters and DB pools would keep the process alive after the work is done.

### Commands

| Command | What it does | Reads | LLM calls | Writes to the DB | Records to Phoenix |
| --- | --- | --- | --- | --- | --- |
| `export` | Snapshot a published report and its inputs as an eval case | DB | none | no | no |
| `summarize --case` | Score summaries of a case's sources | case | 0 (`--stored`) or 1 per source | no | Pinned `summary-quality-<case>` dataset and an experiment |
| `summarize` | Summarize a live period and record each summary | DB | 1 per source | **no**; summaries aren't persisted | `summary-evals-<ws>` via the adapter, unscored |
| `compare` | Regenerate a report and score it against the reference | case, or DB | 1, plus up to 3 with `--judge` | no | Pinned `report-generation-<case>` (or a throwaway) dataset and an experiment |
| `evaluate` | Run the combined judge (`report-eval-v1`) over a report | case, or DB | 1 | no | `report-evals-<ws>` via the adapter |
| `generate` | Run the production `generateWeeklyReport` with a local model | DB | 1–2 (with repair) | **yes**; publishes a report | `report-generations-<ws>` via the adapter |
| `full` | `summarize`, then `generate`, then `evaluate` | DB | all of the above | **yes** | all of the above |

### Dispatch and guards

```mermaid
flowchart TD
  start["pnpm eval:phoenix COMMAND --workspace ID"] --> parse["parseArgs"]
  parse --> known{"known command<br/>and --workspace given?"}
  known -- "no" --> usage["print usage, exit 1"]
  known -- "yes" --> isExport{"export?"}
  isExport -- "yes" --> exp["exportCase to fixtures/eval/NAME<br/>no Phoenix credentials needed"]
  isExport -- "no" --> guard{"--case with<br/>generate or full?"}
  guard -- "yes" --> refuse["refuse, exit 1<br/>would move the pinned reference"]
  guard -- "no" --> adapter["getEvalAdapter<br/>exit 1 unless PHOENIX_APP_URL and PHOENIX_API_KEY"]
  adapter --> cmd{"command"}
  cmd -- "summarize" --> sq{"--case?"}
  sq -- "yes" --> sc["runSummarizeCase"]
  sq -- "no" --> sdb["runSummarize, DB"]
  cmd -- "compare" --> cmp["runCompare"]
  cmd -- "evaluate" --> ev["runEvaluate"]
  cmd -- "generate" --> gen["runGenerate"]
  cmd -- "full" --> full["runSummarize, runGenerate, runEvaluate"]
  sc --> done["log Done, exit 0"]
  sdb --> done
  cmp --> done
  ev --> done
  gen --> done
  full --> done
  done -. "on throw" .-> fatal["Fatal error, exit 1"]
```

### Flags

Every value flag accepts `--flag value` and `--flag=value`.

| Flag | Default | Used by | Notes |
| --- | --- | --- | --- |
| `--workspace`, `-w` | required | all | Required even with `--case`; not checked against `case.json`. |
| `--case <dir>` (alias `--fixture`) | none | compare, evaluate, summarize | Read inputs from an eval case, not the DB. |
| `--report <id>` | latest published | export, compare/evaluate without a case | |
| `--out <dir>` | `fixtures/eval/<--name or "case">` | export | Pass `--out` or `--name` explicitly; see [Known issues](#known-issues-and-gaps). |
| `--name <name>` | `<company>-<period start>` slug | export | |
| `--summary-model <m>` | none, meaning the latest summary per source from any model | export | Repeatable. |
| `--sample-size <n>` | 10 | export | Listed under "summarize options" in the help text, but only read at export. |
| `--sample-source <id>` | none | export | Repeatable; overrides `--sample-size`. |
| `--period`, `-p` | now | summarize (DB), generate | |
| `--provider <p>` | `LOCAL_AI_PROVIDER` | all LLM paths | Not validated; an unknown value falls through to `claude-code`. |
| `--model <m>` | `LOCAL_AI_MODEL` | all LLM paths | In `--stored` mode it also filters which stored summaries are scored. |
| `--stored` | off | summarize `--case` | Score the summaries in `summaries.json`; no LLM calls. |
| `--sample` | off | summarize `--case` | Same as `--split sample`. `compare` logs that it ignores this. |
| `--split <name>` | none | summarize `--case` | |
| `--limit <n>` | none | summarize `--case` | Phoenix `dryRun: n`: runs n examples locally, records nothing. |
| `--concurrency <n>` | 4 | summarize `--case` | |
| `--reconcile` | off | compare/summarize `--case` | Replace stale dataset examples, then exit without running. |
| `--judge` | off | compare | Add the three LLM judges. |
| `--judge-provider <p>` / `--judge-model <m>` | the generation provider/model | compare | Either one also turns on `--judge`. |

### `export`

`export` is the only command that deliberately reads live data. It doesn't touch Phoenix, but it keeps any existing Phoenix bindings, so re-exporting a case keeps its datasets.

```mermaid
sequenceDiagram
  autonumber
  participant CLI as eval:phoenix export
  participant EX as exportCase
  participant DB as Repositories
  participant FS as fixtures/eval/NAME

  CLI->>EX: workspace, report, name, summary models, sample options
  EX->>DB: workspaceRepository.getById
  alt --report given
    EX->>DB: reportRepository.getById
  else no --report
    EX->>DB: getLatestPublished
  end
  par
    EX->>DB: listForPeriod(periodStart, periodEnd)
  and
    EX->>DB: listKeywords, active only
  and
    EX->>DB: listCompetitors
  and
    EX->>DB: listSocialAccounts
  and
    EX->>DB: listByWorkspace, limit 4
  end
  loop each --summary-model, or once unfiltered
    EX->>DB: listLatestSummariesForSources(modelName)
  end
  EX->>FS: readExistingPhoenixBindings
  EX->>EX: sampleSourceIds from --sample-source or pickSampleSourceIds
  EX->>FS: write the five data files, then case.json last
```

The report's `modelMetadata` is trimmed to `{ modelName, modelProvider, promptVersion }`, because the raw transcript was 682 KB. Everything else is written as returned, via `JSON.parse(JSON.stringify(x))`.

### `summarize --case`

```mermaid
sequenceDiagram
  autonumber
  participant CLI as summarize --case
  participant Case as loadCase
  participant DS as ensureDataset
  participant PX as Phoenix
  participant LLM as generateLocalText
  participant EV as SUMMARY_EVALUATORS

  CLI->>Case: load fixtures/eval/NAME
  Case-->>CLI: sources without junk, stored summaries, sampleSourceIds
  CLI->>CLI: one example per source, id source-ID, split sample if listed
  CLI->>DS: purpose summary, dataset summary-quality-NAME
  DS->>PX: reuse, append a version, or create
  DS-->>CLI: datasetId and versionId, case.json updated if changed
  alt --reconcile
    CLI->>CLI: stop after the repair
  else run
    CLI->>PX: runExperiment pinned to the version, optional splits
    loop each example, concurrency 4
      alt --stored
        PX->>CLI: task returns the stored summary
      else generated
        PX->>LLM: buildSourceSummaryPrompt(source)
        LLM-->>PX: summary JSON, or raw text flagged parseError
      end
      PX->>EV: 7 CODE evaluators against sourceText
    end
  end
```

Each example holds **only the source**: `{ sourceRecordId, title, provider, sourceText, sourceLength, truncated }`, where `sourceText` is the first 4000 characters (`SOURCE_SUMMARY_CONTENT_LIMIT`), exactly what the summarizer sees. Summaries are task outputs and never go into the dataset. So one dataset serves every model and prompt version, and stored and generated runs line up example for example.

### `compare`

`compare` regenerates a report from the case's inputs and scores it in one experiment. The deterministic evaluators compare it to the reference report, and the optional judges score it on its own merits.

```mermaid
sequenceDiagram
  autonumber
  participant CLI as compare --case
  participant Case as loadCase
  participant DS as ensureDataset
  participant PX as Phoenix
  participant GEN as generateLocalText generator
  participant CODE as 7 CODE evaluators
  participant J as 3 LLM judges
  participant JM as generateLocalText judge, temperature 0

  CLI->>Case: load the case
  CLI->>CLI: buildReportPrompt from workspace, sources, prior reports
  CLI->>DS: purpose reportGeneration, one example case-NAME
  DS-->>CLI: datasetId and versionId
  CLI->>PX: runExperiment compare-PROVIDER-MODEL-TS
  PX->>GEN: task makes one generation, no repair pass
  GEN-->>PX: parsed report, or rawText with parseError
  PX->>CODE: score the output against report.json
  opt --judge
    PX->>J: judge_claim_support, judge_coverage, judge_noise
    J->>JM: up to 3 scoped prompts
    JM-->>J: verdict JSON
    J-->>PX: score 0 to 1, label N/5, explanation
  end
```

The compare example is `{ id: case-<name>, input: { workspaceId, reportId, periodStart, periodEnd, sourceCount, sources[] }, output: <reference reportData>, metadata: { referenceModel } }`, where each source keeps only its first 2000 characters. The judges read the full-text sources from the case, not these truncated copies.

Without `--case`, `compare` reads the same inputs from the DB and creates a throwaway, unpinned `report-generation-<workspaceId>` dataset. It logs `No --case given; creating a throwaway dataset from live data`.

The compare prompt isn't identical to production. It passes no source summaries (the section renders as "(no source summaries supplied)"), and the task has no repair pass, while `generateWeeklyReport` makes one bounded repair attempt. So `compare` measures single-shot quality.

### `evaluate`, `generate`, `full` and live `summarize`

These predate eval cases and record through the adapter, not through pinned datasets:

- **`evaluate`** loads the report (the case's `report.json` with `--case`, otherwise `--report` or the latest published) and **all** sources, junk included, because the prompt shows `analyst_label`. It then makes one call with the combined `buildEvalPrompt` (`report-eval-v1`, 1–5 integer scores for `claim_support`, `coverage` and `noise`) and records via `recordReportEvaluation`. Even with `--case` it writes to `report-evals-<ws>`, not a case dataset. A verdict that doesn't parse is logged and nothing is recorded.
- **`generate`** calls the production `generateWeeklyReport` with `createLocalAiReportGenerator` and a stubbed alert. It publishes the report, then calls `recordReportGeneration`.
- **`full`** runs live `summarize`, `generate` and `evaluate` in order. Without `--report`, `evaluate` picks the latest published report, usually the one `generate` just wrote.
- **Live `summarize`** summarizes each period source in sequence and calls `recordSummaryEvaluation` per source. It persists nothing to the DB and attaches no evaluators. For measurement, use `summarize --case`.

## Eval cases

An eval case is a directory under `fixtures/eval/` holding everything the report prompt consumes, plus the reference output. Experiments read cases instead of the live DB, so a run today is comparable with one from months ago, however much the DB has moved.

```text
fixtures/eval/<name>/
  case.json           # manifest: identity, pinned report id, period, sample split, Phoenix bindings
  workspace.json      # workspace row + active keywords + competitors + social accounts
  sources.json        # every source record for the period, junk included (filtered on use)
  report.json         # the reference report: { id, reportData, periodStart, periodEnd, modelMetadata }
  prior-reports.json  # the workspace's 4 newest report rows at export time
  summaries.json      # optional: stored source summaries, [] when absent
```

```mermaid
erDiagram
  CASE_MANIFEST ||--|| REPORT : "pins reportId"
  CASE_MANIFEST ||--|| WORKSPACE : "workspaceId"
  CASE_MANIFEST ||--o{ PHOENIX_BINDING : "one per purpose"
  CASE_MANIFEST ||--o{ SOURCE : "sampleSourceIds"
  REPORT }o--o{ SOURCE : "cites via source_ids"
  SOURCE ||--o{ SUMMARY : "sourceRecordId"
  WORKSPACE ||--o{ PRIOR_REPORT : "newest 4 at export"

  CASE_MANIFEST {
    int formatVersion
    string name
    string workspaceId
    string reportId
    string periodStart
    string periodEnd
    string exportedAt
    int sourceCount
    int summaryCount
    string_list summaryModels
    string_list sampleSourceIds
  }
  PHOENIX_BINDING {
    string purpose
    string datasetName
    string datasetId
    string versionId
    string contentHash
    string pushedAt
  }
  WORKSPACE {
    object workspace
    list keywords
    list competitors
    list socialAccounts
  }
  SOURCE {
    string id
    string providerName
    string sourceType
    string title
    string contentText
    string relevanceLabel
    string publishedAt
  }
  SUMMARY {
    string id
    string sourceRecordId
    string summaryText
    string evidenceCandidateText
    string modelName
    string promptVersion
  }
  REPORT {
    string id
    object reportData
    string periodStart
    string periodEnd
    object modelMetadata
  }
  PRIOR_REPORT {
    string id
    string status
    string periodStart
  }
```

`CASE_MANIFEST` and `PHOENIX_BINDING` live in `case.json`. Each other entity is one file. The README's layout omits `summaries.json`.

### Format and migration

`CASE_FORMAT_VERSION` is 2. Version 1 had a single flat `phoenix` binding; version 2 has one binding per purpose (`reportGeneration`, `summary`). `loadCase` migrates in memory, and the next push rewrites the file.

```mermaid
flowchart LR
  read["loadCase reads case.json"] --> ver{"formatVersion"}
  ver -- "above 2" --> err["throw: newer than this tooling"]
  ver -- "flat phoenix binding" --> mig["move it to phoenix.reportGeneration"]
  ver -- "per-purpose bindings" --> ok["use as is"]
  mig --> mem["formatVersion 2 in memory<br/>file rewritten on the next push"]
  ok --> mem
```

If a required file is missing, `loadCase` throws with the exact re-export command. Old two-file fixtures don't load.

### Stable ids, content hash and the sample split

- **Example ids are stable**, so re-pushing updates an example instead of duplicating it:
  - report generation uses `case-<manifest.name>` (`exampleId`)
  - summaries use `source-<sourceRecordId>` (`summaryExampleId`)
  - `compare` without a case uses `workspace-<workspaceId>`
- **The content hash** is `sha256:` plus the first 32 hex characters of `sha256(JSON.stringify(canonicalize(examples)))`. `canonicalize` sorts object keys recursively, so key order doesn't matter. The hash covers ids, splits, inputs, outputs and metadata. So moving a source in or out of the sample changes the hash, and so does passing a different `--workspace` to `compare`, because `input.workspaceId` comes from the flag.
- **The sample split** is fixed at export. `pickSampleSourceIds` sorts the non-junk source ids and takes the first *n* (default 10). `--sample-source` pins specific ids instead. Membership lives in git as `manifest.sampleSourceIds`. When pushing, each summary example whose source is in that list gets `splits: ['sample']`.

### The committed case

`fixtures/eval/aperture-2026-06-15/` is the one case in the repo:

| Field | Value |
| --- | --- |
| Workspace | `x27hidcxs7envs8nsjsv1r7j` ("Aperture Dental Cloud") |
| Reference report | `sywwll5eir4uzcrmguy7jjti`, `qwen3:14b` via Ollama |
| Period | 2026-06-15T07:00Z → 2026-06-22T06:59:59.999Z |
| Sources | 101 (all Exa web pages, none labelled) |
| Summaries | 82, all `qwen3:14b`, `local-source-summary-v1` |
| Sample split | 10 source ids |
| `phoenix.reportGeneration` | `report-generation-aperture-2026-06-15`, dataset `RGF0YXNldDo0` |
| `phoenix.summary` | `summary-quality-aperture-2026-06-15`, dataset `RGF0YXNldDo1` |

`fixtures/eval/published-report.json` and `published-report-sources.json` are the legacy two-file fixtures from `e398c9b9`. Nothing references them any more, and their contents duplicate the case (about 1.9 MB).

`.oxfmtrc.json` ignores `fixtures`, because oxfmt and `JSON.stringify` disagreed on layout and every export showed up as a diff.

## Pinning cases to Phoenix datasets

> One case, one Phoenix dataset per purpose, for life.

A Phoenix dataset is a stable container whose examples are versioned. `ensureDataset` (`scripts/eval/phoenix-dataset.ts`) resolves a case's dataset for a purpose. It then reuses, revises, adopts, creates or reconciles the dataset, writes the resulting binding back to `case.json`, and returns `{ datasetId, versionId, action, contentHash }`. Experiments pin both ids, so a chart of runs compares like with like.

```mermaid
flowchart TD
  start["ensureDataset: purpose, datasetName, examples"] --> bind["binding = case.json phoenix[purpose]<br/>or a new binding with datasetName"]
  bind --> hash["hash = contentHash(examples)"]
  hash --> find["findRemote: getDataset by datasetId,<br/>else by datasetName"]
  find --> look{"lookup result"}
  look -- "404 or not found" --> none["no remote"]
  look -- "any other error" --> throw["rethrow, never a spurious create"]
  look -- "found" --> rec{"--reconcile?"}
  rec -- "yes" --> stale{"remote example ids<br/>this case no longer pushes?"}
  stale -- "some" --> recreate["createDataset with the same name<br/>replaces examples, keeps the id"]
  recreate --> reconciled(["reconciled"])
  stale -- "none" --> same
  rec -- "no" --> same{"hash matches and<br/>binding has datasetId?"}
  same -- "yes" --> reused(["reused<br/>backfill versionId if missing"])
  same -- "no" --> append["appendDatasetExamples<br/>under the stable example ids"]
  append --> had{"binding had datasetId?"}
  had -- "yes" --> revised(["revised"])
  had -- "no" --> adopted(["adopted"])
  none --> gone{"binding had datasetId?"}
  gone -- "yes" --> warn["log: pinned dataset no longer exists"]
  warn --> create
  gone -- "no" --> create["createDataset, then read the version back"]
  create --> created(["created"])
```

| Action | When | Log line | `case.json` rewritten |
| --- | --- | --- | --- |
| `reused` | Remote exists, the hash matches, the binding is pinned | `Reusing pinned Phoenix dataset` | Only to backfill a missing `versionId` (`Backfilled the missing dataset version into the case`) |
| `revised` | Remote exists, the content changed | `Case content changed, pushed new dataset version` | Yes |
| `adopted` | A dataset with the case's name exists but the case isn't pinned yet | `Adopted existing Phoenix dataset by name` | Yes |
| `created` | No remote (never pushed, or deleted in Phoenix) | `Created Phoenix dataset`, preceded by `Pinned dataset no longer exists in Phoenix, creating a new one` when it was pinned | Yes |
| `reconciled` | `--reconcile` and the remote holds ids this case no longer pushes | `Replacing stale examples left by an earlier push` then `Reconciled Phoenix dataset` | Yes |

After any push that changes `case.json`, commit it. The bindings are what let a teammate's run land on the same dataset.

A few details:

- **Only four client calls are used**, all from `@arizeai/phoenix-client/datasets`: `createDataset`, `appendDatasetExamples`, `getDataset` and `getDatasetExamples`. `loadDatasetApi` checks at runtime that all four exist and names any that are missing. `getDataset` resolves by id *or* name and returns the current version in one call. `getDatasetInfoByName` exists in the package source but isn't re-exported; that was the bug `e68592c3` fixed.
- **Reconcile** exists for stale examples left behind when an example's id changed. An example pushed before ids were stable keeps its server-assigned id, and the next push creates a sibling. Every run then evaluates both, doubling cost and averaging two runs into one score. `--reconcile` finds remote ids the case no longer pushes and rewrites the set with a same-name `createDataset`. With phoenix-client ≥ 6.10, that call sends `action: "update"`, which replaces the examples and keeps the dataset id, so experiment history survives. If nothing is stale, reconcile falls through to the normal reuse/revise logic.
- **`--limit` still pushes.** `ensureDataset` runs before the dry run, so a `--limit` run can still append a version and rewrite `case.json`.

## Evaluators

There are four groups of evaluators across three kinds of experiment:

```mermaid
mindmap
  root((Evaluators))
    compare experiment
      CODE, against the reference report
        source_overlap
        cluster_count
        valid_json
        source_utilization
        competitor_overlap
        lead_overlap
        evidence_density
      LLM judges, opt in
        judge_claim_support
        judge_coverage
        judge_noise
    summary experiment
      CODE, against the source
        valid_schema
        evidence_verbatim
        grounded_figures
        length_fit
        compression_ratio
        no_recommendation
        no_instruction_echo
    adapter experiments
      combined judge report-eval-v1
        claim_support
        coverage
        noise
      summary recording
        none
```

Every evaluator returns `{ score, label?, explanation?, metadata? }`, which Phoenix shows as an annotation column. Most scores are in 0–1. The exceptions are called out below.

### Compare: code evaluators against the reference

These are defined inline in `runCompare`. `expected` is the reference `reportData`. `output` is the generated report, or `{ rawText, parseError: true }` when it didn't parse.

| Evaluator | Measures | Score | Label | Null when |
| --- | --- | --- | --- | --- |
| `source_overlap` | Recall of the reference's cited sources | \|ref ∩ gen\| / \|ref\| over every `source_ids` array | `overlap/refSize` | Either report is missing, or the reference cites nothing |
| `cluster_count` | Same number of topic clusters | 1 if `topic_clusters.length` matches, else 0 | `gen/ref` | Either report is missing |
| `valid_json` | The generation parsed and validated | 1 or 0 | `valid` / `invalid` | Never |
| `source_utilization` | Share of the input sources the report cites | distinct `source_ids` / `input.sourceCount` | `cited/available` | The output is missing or failed to parse |
| `competitor_overlap` | Recall of the reference's competitors | `competitor_watch[].competitor_name`, lowercased | `overlap/refSize` | The reference names no competitors |
| `lead_overlap` | Recall of the reference's leads | `possible_leads[].id`, exact match | `overlap/refSize` | The reference has no leads |
| `evidence_density` | Evidence items per cluster | Σ(`all_evidence` + `representative_evidence`) / clusters | `Nev/Mcl` | The output is missing or failed to parse; 0 with `no clusters` |

Scale caveats:
- `evidence_density` is a count, not a fraction.
- `source_utilization` can exceed 1, because cited ids aren't checked against the available set.
- The two citation walkers here read only `source_ids`, while the judges' `collectCitedSourceIds` also reads `source_id` (the `source_library` bibliography). So the code evaluators and the judges count slightly different citation sets.

### Summaries: reference-free code evaluators

`scripts/eval/summary-evaluators.ts` has no gold summary to compare against, so every check scores a summary against its source. They are deterministic and free, so a whole case can be re-scored whenever a prompt changes. They all read `input.sourceText`: the source **as the summarizer saw it**, cut to 4000 characters. Scoring against the full stored text would mark faithful summaries as ungrounded.

Text is normalised by lowercasing, straightening curly quotes and collapsing whitespace.

| Evaluator | Why | Score | Label |
| --- | --- | --- | --- |
| `valid_schema` | The pipeline falls back to raw text when JSON parsing fails, which otherwise looks like a good summary | 1 if there's no parse error and both `summary` and `evidence_candidate` are present | `valid`, `parse-error`, `missing-summary`, `missing-evidence` |
| `evidence_verbatim` | A later report cites `evidence_candidate`, so it must really be in the source | Longest run of consecutive evidence words found in the source, divided by the evidence's word count | `verbatim` at 1, else `NN%`; null with `no-evidence` |
| `grounded_figures` | Money, percentages and counts are what summaries get wrong | Figures found in the source / figures in the summary. A figure is an optional `$ € £ PKR`, digits, and an optional unit (`% percent k m bn billion million /mo /month`), with at least 2 digits | `g/n`; null with `no-figures` |
| `length_fit` | The report prompt truncates each summary to 500 characters (`SUMMARY_LENGTH_BUDGET`) | 0 if empty; `len/80` under 80; 1 from 80 to 500; `max(0, 1 − overflow/500)` above 500 | `empty`, `short (n)`, `fits (n)`, `over by n` |
| `compression_ratio` | Descriptive | summary length / source length (not bounded to 1) | `x.x%` |
| `no_recommendation` | The product forbids recommendations | 1 when no pattern matches ("you should", "we recommend", "recommendation", "advisable", "consider launching", …), else 0 | `clean` / `N hit(s)` |
| `no_instruction_echo` | Sources are untrusted; echoed instructions suggest a prompt injection took hold | 1 when no pattern matches ("ignore previous", "as an AI", "system prompt", "disregard … instructions", …), else 0 | `clean` / `N hit(s)` |

### The combined judge (legacy)

`evaluate` and the dev console's `evaluate_report` use the older single prompt, `buildEvalPrompt` (`report-eval-v1`). It carries the report and every source (4000 characters of content, 1500 of `diffAdded`) and asks for `{ scores: { claim_support, coverage, noise }, violations[], missed_signals[], summary }` as 1–5 integers.

The adapter's three CODE evaluators pass those numbers through unchanged. So these scores are on a **1–5** scale, unlike the 0–1 judges below. A missing score becomes 0, not null, because the code uses `Number(x ?? 0)`.

## LLM judges, scoped per dimension

`compare --judge` adds three LLM evaluators to the compare experiment (`kind: 'LLM'`), so one command produces both the deterministic comparison against the reference and a qualitative verdict on the report itself.

**Why per dimension.** The combined prompt carries every source at 4000 characters, which comes to about 115k tokens on a 100-source period. `qwen3:14b`'s window is 40,960 tokens, and most of that text is irrelevant to any single question. Each judge in `build-judge-prompts.ts` (`JUDGE_PROMPT_VERSION = 'report-judge-v1'`) gets only the evidence its question needs. That makes two of the three cheap, and all three sharper.

```mermaid
flowchart LR
  gen["Generated report<br/>JSON.stringify with indent 1"]
  src["Case sources, full text<br/>junk excluded"]
  cite["collectCitedSourceIds<br/>every source_ids and source_id"]

  gen --> cite
  src --> cs
  cite --> cs["judge_claim_support<br/>cited sources only<br/>4000 chars each"]
  gen --> cs
  gen --> cov["judge_coverage<br/>every source<br/>400 chars each"]
  src --> cov
  gen --> noise["judge_noise<br/>the report only"]

  cs --> o1["violations: section, claim,<br/>problem, source_ids"]
  cov --> o2["missed_signals: source_id,<br/>why_it_matters"]
  noise --> o3["noisy_items: section,<br/>item, why"]
```

| Judge | Question | Sees | Rubric |
| --- | --- | --- | --- |
| `judge_claim_support` | Is every factual claim traceable to a source **the report cites**? | Cited sources only (`CLAIM_SUPPORT_CONTENT_LIMIT = 4000`). Uncited sources are withheld on purpose: a claim that rests on a source the report never referenced is unsupported as written. | 5 = every claim directly supported · 3 = most supported, some overstated · 1 = central claims fabricated, contradicted or misattributed. Problems: `unsupported`, `misattributed`, `contradicted`, `irrelevant`. |
| `judge_coverage` | Did the period's signals make it into the report? | Every usable source (`COVERAGE_CONTENT_LIMIT = 400`; a title and opening lines are enough to judge whether something was worth including) | 5 = everything a CEO would want is there · 3 = main themes present, notable items missing · 1 = most of the sources ignored |
| `judge_noise` | Is the report padded? | The report only; no sources, which makes it nearly free | 5 = **no** noise · 3 = several items restate each other · 1 = mostly padding |

The two source-reading prompts include `UNTRUSTED_SOURCE_GUIDANCE`, and every source is rendered with its `analyst_label`. Every prompt ends with "Return ONLY compact JSON".

### Scoring

```mermaid
flowchart TD
  out{"generated output"} -- "null or parseError" --> nr["score null, label no-report<br/>no model call"]
  out -- "a report" --> cited{"claim support<br/>and nothing cited?"}
  cited -- "yes" --> nc["score 0, label no-citations<br/>no model call"]
  cited -- "no" --> judgeCall["generateLocalText<br/>judge provider and model, temperature 0"]
  judgeCall --> ext["extractVerdict<br/>fenced block or whole text,<br/>then first brace to last brace"]
  ext -- "nothing parses" --> up["score null, label unparseable<br/>first 2000 chars kept as rawText"]
  ext -- "an object" --> norm["normalizeScore<br/>Number, clamp to 1..5, then (x - 1) / 4"]
  norm -- "not a finite number" --> ns["score null, label no-score"]
  norm -- "ok" --> v["score 0..1, label raw/5<br/>explanation, detail array and count"]
```

| Raw judge score | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Normalised `score` | 0 | 0.25 | 0.5 | 0.75 | 1 |

The normalisation keeps charts of averages meaningful next to the 0–1 code evaluators. The raw score survives in the label (`4/5`) and in `metadata.rawScore`. Metadata also carries the detail array and its count (`violationsCount`, `missed_signalsCount`, `noisy_itemsCount`), and for claim support, `citedCount` and `availableCount`.

### Practice

- **Use a different judge model.** `--judge-provider` and `--judge-model` each imply `--judge`. When the judge and the generator are the same model, the CLI warns `Judge and generator are the same model; scores will flatter the report`.
- **Temperature is pinned to 0.** Judges grade rather than write, so variance is noise. They still aren't reproducible: the same report can score differently twice.
- **Read judges alongside the code evaluators, not averaged with them.** The first judged run scored `claim_support` 5/5 while `source_utilization` was 0.035 (4 of 101 sources cited). Both were true: the few claims made were well supported, and the report ignored almost everything. The deterministic evaluators stay the backbone. A judge score is a signal, not a measurement.
- **Traceability.** The experiment metadata records `judgeProvider`, `judgeModel` and `judgePromptVersion`, and each judge call writes a raw output file labelled `judge-claim-support`, `judge-coverage` or `judge-noise`.

## Summary modes and splits

```mermaid
flowchart TD
  s["summarize --case DIR"] --> st{"--stored?"}
  st -- "yes" --> filt["stored summaries from summaries.json<br/>filtered by --model when given"]
  filt --> any{"any left?"}
  any -- "no" --> stop1["log: No stored summaries, return"]
  any -- "yes" --> push
  st -- "no, generated" --> push["ensureDataset<br/>summary-quality-NAME"]
  push --> rc{"--reconcile?"}
  rc -- "yes" --> stop2["log: Reconcile complete, return"]
  rc -- "no" --> sp{"--sample or --split?"}
  sp -- "yes, but no sampleSourceIds" --> stop3["log: re-export to create one, return"]
  sp -- "yes" --> subset["runExperiment with splits"]
  sp -- "no" --> all["runExperiment over every example"]
  subset --> lim{"--limit N?"}
  all --> lim
  lim -- "yes" --> dry["dryRun N: local only, nothing recorded"]
  lim -- "no" --> recd["recorded experiment<br/>summary-MODE-SPLIT-PROVIDER-MODEL-TS"]
```

| Mode | Task | Cost | Use it for |
| --- | --- | --- | --- |
| Generated (default) | Summarize each source with `--provider`/`--model` | 1 call per source, 4 at a time. About 15 minutes for 101 sources on a local 14B model | Measuring a model or a prompt change |
| Stored (`--stored`) | Return the summary in `summaries.json` | Free | A baseline, or comparing models over text already generated |
| `--sample` | Only the 10-source `sample` split | About a tenth of the full run | A quick regression check. It's recorded, but it isn't a measurement: on the first sample run, `grounded_figures` was 0.95 on the sample against 0.833 on the full set |
| `--limit N` | The first N examples, not recorded | N calls | Iterating on a prompt |

Baseline from `eadfda14` (101 sources, `qwen3:14b`): `valid_schema` 1.0, `evidence_verbatim` 0.923, `grounded_figures` 0.833.

In stored mode without `--model`, a case holding summaries from several models keeps whichever summary comes **last** for each source. The experiment's `provider`/`model` metadata comes from the flags or config, not from the stored rows. Pass `--model` whenever a case holds more than one model's summaries. The committed case has one model, so it's unaffected.

## Prompts, versions and model plumbing

| Prompt | Version | Builder | Used by | Budgets |
| --- | --- | --- | --- | --- |
| Source summary | `local-source-summary-v1` | `buildSourceSummaryPrompt`, `renderSourceForSummary` (`build-source-summary-prompt.ts`) | Stream handler, `summarize` | content 4000, diff added 1500, diff removed 1000 |
| Weekly report | `v1` | `buildReportPrompt` (`build-report-prompt.ts`) | Production, `generate`, `compare` | Surrogate-safe `truncate` |
| Combined judge | `report-eval-v1` | `buildEvalPrompt` (`build-eval-prompt.ts`) | Dev console `evaluate_report`, `evaluate` | content 4000, diff added 1500 |
| Per-dimension judges | `report-judge-v1` | `buildClaimSupportPrompt`, `buildCoveragePrompt`, `buildNoisePrompt` | `compare --judge` | 4000 cited / 400 coverage / title 200 |

The source-summary prompt moved out of the stream handler unchanged, so the app and the CLI now build byte-identical prompts. `renderSourceForSummary` is documented as the text evaluators must score against.

### Surrogate-safe truncation

A cut through a UTF-16 surrogate pair (an emoji, say) leaves a lone high surrogate. That serialises to invalid JSON and broke the `claude-code` provider. `truncate` in `build-report-prompt.ts` now steps back one code unit when the last kept unit is a high surrogate:

```ts
let end = max;
const code = value.charCodeAt(end - 1);
if (code >= 0xd800 && code <= 0xdbff) end -= 1;
return `${value.slice(0, end)}…`;
```

The fix is private to the report prompt. The summary and judge prompts, the combined eval prompt, and the dataset example truncations still use a plain `.slice`.

### `OLLAMA_NUM_CTX`

```mermaid
flowchart TD
  ollamaCall["generateLocalText, provider ollama"] --> numCtx{"OLLAMA_NUM_CTX set?"}
  numCtx -- "no" --> auto["Ollama sizes the window itself"]
  auto --> o1{"prompt overflows?"}
  o1 -- "yes" --> shift["oldest tokens shifted out silently<br/>evidence at the head of the prompt is lost"]
  numCtx -- "yes" --> opt["providerOptions.ollama.options.num_ctx = N"]
  opt --> o2{"prompt overflows?"}
  o2 -- "yes" --> fail["overflow fails loudly"]
  o1 -- "no" --> fine["whole prompt seen"]
  o2 -- "no" --> fine
```

`ollamaProviderOptions` adds `num_ctx` only when the provider is `ollama` and the value is set, and other providers ignore it. It is validated as a positive integer, and threaded through `getLocalAiConfig`, every CLI call site, `createLocalAiReportGenerator`, the stream handler and `intelligence-local-ai.ts`. For `qwen3:14b`, set 40960. `.env.ai.example` notes report prompts run at about 3.5 characters per token.

### Other plumbing

- **`temperature`** is a new optional field on `LocalTextGenerationInput`. It is passed to `streamText` only when set, and only the judges set it (to 0).
- **`listLatestSummariesForSources`** takes an optional `modelName`, so exporting one model's summaries isn't polluted by a newer run from another model. Only `export-case.ts` passes it.
- **`collectCitedSourceIds`** (`domain/report-data.ts`) walks a report and collects the union of every `source_ids[]` and `source_id`, because evidence items and the `source_library` bibliography cite differently.
- **New public exports.**
  - `index.ts`:
    - the judge and summary prompt builders and their limit and version constants
    - `export type *` of the port
  - `backend.ts`: `getPhoenixConfig`, `createNoopEvalAdapter`, `createPhoenixEvalAdapter`.

## Naming reference

| Dataset | Created by | Pinned in git |
| --- | --- | --- |
| `report-generation-<case>` | `compare --case` | Yes, `phoenix.reportGeneration` |
| `summary-quality-<case>` | `summarize --case` | Yes, `phoenix.summary` |
| `report-generation-<workspaceId>` | `compare` without a case | No (throwaway) |
| `report-generations-<workspaceId>` | `generate` via the adapter | No |
| `report-evals-<workspaceId>` | `evaluate` and the dev console, via the adapter | No |
| `summary-evals-<workspaceId>` | Live `summarize` and the dev console, via the adapter | No |

| Experiment | Created by |
| --- | --- |
| `compare-<provider>-<model>-<ts>` | `compare` |
| `summary-<generated\|stored>-[<split>-]<provider>-<model>-<ts>` | `summarize --case` |
| `eval-<reportId>-<ts>` | `recordReportEvaluation` |
| `summary-eval-<sourceRecordId>-<ts>` | `recordSummaryEvaluation` |

`<ts>` is an ISO timestamp with `:` and `.` replaced by `-`. Each experiment also gets a Phoenix trace project, `<dataset>-exp-<ISO>`.

| `action` / label (raw output files) | Call site |
| --- | --- |
| `summarize_sources` / `source-summary-<id>` | Stream handler, `summarize` |
| `generate_report` | `generate`, dev console |
| `evaluate_report` / `report-eval-<reportId>` | `evaluate`, dev console |
| `compare_report` / `compare-<reportId>` | `compare` task |
| `judge_report` / `judge-claim-support`, `judge-coverage`, `judge-noise` | `compare --judge` |

## Configuration reference

| Variable | Default | Used by | Meaning |
| --- | --- | --- | --- |
| `PHOENIX_APP_URL` | unset | Adapter, CLI | Phoenix REST base, for example `https://app.phoenix.arize.com`. Needs `PHOENIX_API_KEY` too. |
| `PHOENIX_API_KEY` | unset | Adapter, CLI, trace exporter | Bearer token. |
| `PHOENIX_COLLECTOR_URL` | unset | Server only | OTLP base URL for traces, **without** `/v1`. The CLI never initialises OTel. |
| `LOCAL_AI_PROVIDER` | `codex-cli` | App and CLI | `codex-cli`, `claude-code` or `ollama`. |
| `LOCAL_AI_MODEL` | `gpt-5-codex` | App and CLI | |
| `LOCAL_AI_RAW_OUTPUT_DIR` | `.local-ai-runs` | App and CLI | Raw prompt and output files. |
| `LOCAL_AI_TIMEOUT_MS` | `600000` | Stream handler only | |
| `OLLAMA_BASE_URL` | `http://localhost:11434/api` | Ollama provider | |
| `OLLAMA_NUM_CTX` | unset | Ollama provider | Context window in tokens; set it to the model's maximum. |
| `DATABASE_*` | from `.env` | `export` and every non-case path | `--case` runs never touch the DB. |

The eval system never uses OpenAI. The only OpenAI change is the (currently inert) telemetry flag on the production report generator.

## Tests

| Spec | Covers |
| --- | --- |
| `tests/unit/scripts/eval-case-dataset.unit.spec.ts` | Against a mocked `@arizeai/phoenix-client/datasets`: create and pin on first push, reuse when unchanged, append a new version (with stable ids) on change, recreate when the pinned id is gone, adopt by name, backfill a missing version, rethrow non-404 lookup errors, depend only on calls the real client exports (`importActual`), migrate v1 bindings, reconcile stale examples and leave clean datasets alone, key-order-independent hashing, reject newer formats. |
| `tests/unit/scripts/judge-evaluators.unit.spec.ts` | `collectCitedSourceIds`; the budget split between judges; noise sees no sources; 1–5 → 0–1 mapping and clamping; verdict extraction from fences and prose; claim support sees only cited sources; `no-citations` short-circuit without a model call; coverage sees every source; `unparseable` keeps the raw text. |
| `tests/unit/scripts/summary-evaluators.unit.spec.ts` | Every summary evaluator's pass and fail cases, plus deterministic sample selection (order-independent, capped, non-positive, default 10). |
| `tests/unit/modules/intelligence/infrastructure/local-ai.unit.spec.ts` | `num_ctx` sent for Ollama, omitted when unset, ignored for `codex-cli`. |

The `unit` Vitest project already includes `tests/unit/**`, so `pnpm test` picks these up with no config change. Nothing tests the Phoenix trace exporter wiring, the adapters, or the stream-handler hooks. The reconcile test mocks `createDataset`, so it can't prove the server's upsert behaviour.

## Known issues and gaps

Verified against the code at `02d6eb90`.

### Tracing and in-app recording

| Issue | Effect | Where | Suggested fix |
| --- | --- | --- | --- |
| No LLM spans under AI SDK v7 | `experimental_telemetry` does nothing; Phoenix sees no model calls | `local-text-generator.ts`, `report-generator-openai.ts`, telemetry composition | Register `@ai-sdk/otel` after `initOpenTelemetryServer` (see [LLM spans](#llm-spans-the-gap)). |
| No OpenInference mapping | Even with spans, Phoenix shows unknown-kind spans without LLM panels, in the `default` project | `otel.server.ts` Phoenix processor | Add the `@arizeai/openinference-vercel` span processor on the Phoenix exporter, and set a project name. |
| Documented collector URL doubles `/v1` | Exports go to `/v1/v1/traces` and are dropped with only a diag log | `.env.ai.example`, `signalUrl` | Document the base URL, or strip a trailing `/v1`. |
| Blank `PHOENIX_COLLECTOR_URL` stops boot | `ConfigurationError` from an empty but uncommented line, while the eval adapter treats blank as unset | `kernel/infrastructure/config/telemetry.ts` | Preprocess blank to `undefined` before `.url()`. |
| Fixed-name `createDataset` in the adapter | With client 6.14.2 on a Phoenix server that supports `action: "update"`, each call **replaces** the dataset with one example, so no history accumulates. `recordReportGeneration` empties the set, then appends. On an older server, every call after the first gets a 409. | `eval-experiment-phoenix.ts` | Resolve by name and append, as `ensureDataset` does. |
| Recording blocks the stream, and results are ignored | One dataset upload plus one experiment per source, awaited inline. Failures are invisible. | `local-ai-stream-handler.ts` | Record once after the loop, or fire and forget with logging, and inspect the `Result`. |
| Summary recording truncation mismatch | `summary-evals` stores 8000 characters of source, but the summarizer saw 4000 | `recordSummaryEvaluation` | Store `renderSourceForSummary` output. |
| `exampleId` is really a version id | Misleading return value | `recordReportGeneration` | Rename, or return both. |
| Stale docstring | `evaluateLatestReport` still says "nothing is persisted" | `local-ai-stream-handler.ts` | Update it. |

### CLI and data

| Issue | Effect | Where | Suggested fix |
| --- | --- | --- | --- |
| Surrogate fix not reused | The summary and judge prompts and the dataset truncations can emit lone surrogates | `build-judge-prompts.ts`, `build-source-summary-prompt.ts`, `build-eval-prompt.ts`, dataset slices | Export a shared safe `truncate`. |
| Stored mode mixes models | Without `--model`, the last summary per source wins, while the metadata names one model | `runSummarizeCase` | Require `--model` when `summaryModels` has more than one entry, or group by model. |
| Duplicated helpers drift | `extractJsonObject` is copied from the stream handler; the verdict mapping is duplicated; the two citation walkers disagree on `source_id` | `run-phoenix-eval.ts` | Reuse `collectCitedSourceIds` and one shared JSON extractor. |
| Reconcile depends on upsert semantics | It works with phoenix-client ≥ 6.10 against a server that supports `update`. The unit test mocks it, so it can't catch a regression. | `phoenix-dataset.ts` | Keep the live check (it was verified against a throwaway dataset in `42249d0b`), or add an integration test. |
| Example ids need Phoenix ≥ 15 | The CLI sends `id` and `splits`; the client forwards `example_ids` only against server ≥ 15.0.0 and throws otherwise. The runtime adapter sends no ids. | `run-phoenix-eval.ts`, adapter | Document the server floor. |
| Default export directory | Without `--name`/`--out`, files go to `fixtures/eval/case` while the manifest name is `<company>-<date>` | `main` | Default to the computed name. |
| `prior-reports.json` isn't period-scoped | It holds the workspace's newest 4 reports at export time. The committed case includes the reference report itself, a September report, and two failed ones. | `export-case.ts` | Filter to reports before `periodStart`. |
| Misleading help | `--sample-size`/`--sample-source` are listed under summarize, but only export reads them | `parseArgs` usage | Move them under export. |
| Unknown `--provider` | Silently falls through to `claude-code` | `createModel` | Validate against the provider enum. |
| `compare` isn't the production path | No source summaries and no repair pass | `runCompare` | Document it, or offer a flag to match production. |
| `evaluate --case` ignores the case dataset | Writes to `report-evals-<ws>` and includes junk sources | `runEvaluate` | Move it onto a pinned dataset, or retire it in favour of `compare --judge`. |
| Unvalidated numeric flags | `--limit`, `--concurrency` and `--sample-size` go through `Number()` and can become `NaN` | `parseArgs` | Validate them. |
| Mixed scales | Combined-judge scores are raw 1–5 and default to 0; judges are 0–1; `evidence_density`, `source_utilization` and `compression_ratio` aren't bounded to 1 | Evaluators | Normalise, or label scales clearly in Phoenix. |
| Dead fixtures | `published-report*.json` (about 1.9 MB) are unused | `fixtures/eval/` | Delete them. |
| README layout | Omits `summaries.json` | `README.md` | Add it. |

## Runbook

```mermaid
flowchart LR
  a["1. export a case<br/>pin a published report"] --> b["2. commit<br/>fixtures/eval/NAME"]
  b --> c["3. summarize --case --sample<br/>quick regression check"]
  c --> d["4. compare --case --judge<br/>judge with a different model"]
  d --> e["5. read the experiments in Phoenix<br/>same dataset, pinned version"]
  e --> f["6. change a prompt,<br/>provider or model"]
  f --> c
  e --> g["7. commit case.json<br/>when bindings changed"]
```

**Setup.** In `.env.ai.local`:

```bash
LOCAL_AI_PROVIDER="ollama"
LOCAL_AI_MODEL="qwen3:14b"
OLLAMA_NUM_CTX=40960
PHOENIX_APP_URL="https://app.phoenix.arize.com"
PHOENIX_API_KEY="..."
# Server-side tracing only, and without /v1:
# PHOENIX_COLLECTOR_URL="https://app.phoenix.arize.com"
```

**Mint a case** (reads the DB):

```bash
pnpm eval:phoenix export --workspace <id> --report <id> \
  --name acme-2026-06-15 --out fixtures/eval/acme-2026-06-15 \
  --summary-model qwen3:14b
```

**Score summaries** (no DB):

```bash
# free baseline over the stored summaries
pnpm eval:phoenix summarize --workspace <id> --case fixtures/eval/acme-2026-06-15 --stored --model qwen3:14b

# quick check of a new model on the 10-source sample
pnpm eval:phoenix summarize --workspace <id> --case fixtures/eval/acme-2026-06-15 --sample --model qwen3:32b

# iterate on the prompt without recording
pnpm eval:phoenix summarize --workspace <id> --case fixtures/eval/acme-2026-06-15 --limit 3
```

**Regenerate and score a report** (no DB):

```bash
pnpm eval:phoenix compare --workspace <id> --case fixtures/eval/acme-2026-06-15 \
  --judge-provider claude-code --judge-model <model>
```

**Repair a dataset** that has stale examples:

```bash
pnpm eval:phoenix compare   --workspace <id> --case fixtures/eval/acme-2026-06-15 --reconcile
pnpm eval:phoenix summarize --workspace <id> --case fixtures/eval/acme-2026-06-15 --reconcile
```

After any run that logs `created`, `revised`, `adopted`, `reconciled` or a version backfill, `git diff fixtures/eval/*/case.json` shows the new binding. Commit it so the next run, on any machine, lands on the same dataset.
