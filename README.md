# Thai AppGen Repair Bench

Do AI-generated business apps actually work when the request is written in Thai?
This benchmark runs LLM-generated web apps in a locked sandbox, scores them with hidden API and browser checks, and measures how much a validate → repair loop helps.

> **Status:** in progress. The design and learning path are done; the build starts mid-December 2026. The results table stays empty until real runs fill it.

## Why this exists

- Prompt-to-app builders turn a plain-language request into a running web app. Generating code is the easy part. Knowing whether the app works, and fixing it automatically when it doesn't, is the hard part.
- Public benchmarks for this are almost all English. Thai users write Thai, English, or a mix ("เพิ่มหน้า returns ให้ validate จำนวนที่คืน"). Does the language of the request change the pass rate?
- Generated code is untrusted code. Running it safely is an engineering problem of its own.

## What it measures

| Question | Metric |
|---|---|
| Does the app boot? | boot rate |
| Does it do what was asked? | hidden API contract tests + Playwright user flows |
| How reliable is a model? | pass@1, pass@k (unbiased estimator from Chen et al., 2021) with 95% confidence intervals |
| Does feedback help? | repair lift: pass rate after up to 3 repair rounds vs first try |
| What does a working app cost? | requests, tokens, latency and cost per passing app |
| Does Thai hurt? | paired comparison of the same feature written in Thai, English and mixed |
| Why do apps fail? | failure taxonomy: dependency, syntax, boot, port, schema, contract, UI, timeout |

## Architecture

```
specs/ (feature × language)              checks/ (hidden, never shown to a model)
        │                                              │
        ▼                                              │
  generator ── OpenAI-compatible API ──► candidate app (files)
  (OpenRouter :free, Typhoon, Ollama)                  │
        ▲                                              ▼
        │                          runner: job queue → workers
        │                                    │
        │        ┌───────────────────────────┴────────────────────────────┐
        │        │ internal Docker network (no internet)                  │
        │        │   app container            ◄──   checker container     │
        │        │   read-only rootfs, caps dropped,  API contract tests  │
        │        │   CPU / memory / PID limits,       + Playwright flows  │
        │        │   wall-clock timeout                                   │
        │        └───────────────────────────┬────────────────────────────┘
        │                                    ▼
  repair loop ◄──── structured failure (stage, error class, trimmed logs)
                                             │
                                             ▼
                    results DB → report (pass@k, repair lift, cost)
                    + pipeline metrics (Prometheus → Grafana)
```

## Layout (planned)

```
template/     warehouse-inventory starter app (Node.js 26 LTS, Express, node:sqlite, server-rendered HTML)
specs/        one YAML file per feature × language
checks/       hidden tests per feature: api.test.js, ui.spec.ts,
              reference/ (must pass), mutant/ (must fail)
harness/      TypeScript: generator, runner, repair loop, metrics
sandbox/      Dockerfiles for the app and checker images, network setup
infra/        OpenTofu (Docker provider): dev and staging environments
dashboards/   Grafana dashboards as JSON
results/      aggregated results (raw runs stay local in runs/)
notes/        explain-back notes per module (learn-along)
```

## Results

| Model | Requests | pass@1 | pass@3 | + repair (≤3 rounds) | Cost per passing app | Thai vs English gap |
|---|---|---|---|---|---|---|
| _not run yet_ | | | | | | |

## Design decisions

Filled in as they are made, each with the evidence behind it.

- **Checks are tested before models are.** Every feature has a reference implementation that must pass its hidden checks and a deliberately broken "mutant" that must fail them. A check that fails a working app is a bug in the benchmark, not in the model.
- **No internet in the sandbox.** Dependencies are baked into the image. An app that imports a package outside the allowlist fails with a `dependency` error instead of downloading it.
- **Hidden checks never enter a prompt.** The repair loop gets the failing stage, the error class and trimmed logs, never the test code.

## Safety

- Generated code never runs on the host, only inside the sandbox container.
- API keys come from environment variables (`.env`, never committed). See `.env.example`.

## How this is built

Learn-along: I write the core logic myself. An AI tutor explains, asks, reviews and quizzes, but does not write the core modules for me.
Rules: [CLAUDE.md](CLAUDE.md). Path: [LEARNING.md](LEARNING.md).

## Run it

Instructions are added module by module as the code lands.
