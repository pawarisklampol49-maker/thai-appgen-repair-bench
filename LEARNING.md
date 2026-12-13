# Learning path: Thai AppGen Repair Bench

**Target roles**
- **Prompify, Machine Learning Engineer (rank 1):** AI for automated code generation and debugging, integrating and testing multiple LLMs, prompt strategies for code-generation accuracy, backend API and database architecture, JavaScript.
- **Oxygen AI, AI Pipeline Engineer (rank 5):** design, deploy, monitor and troubleshoot ML pipelines, pipelines and databases feeding dashboards, IaC templates, security and compliance. Covered by Module 8.

**Time:** about 65 hours in total (rough estimate). The **interview slice is Modules 0–5 (about 38 hours)** and is useful on its own.

**Every module runs the same loop** (details in [CLAUDE.md](CLAUDE.md)): brief → predict → I build → prove → explain back → quiz → commit.
Tick a box only when its "Done when" evidence exists.

---

## Module 0 · Setup and safety (≈3 h)

**Goal:** a repo you can't leak secrets from, and a machine ready for Docker and Node.

**Learn:** Node.js 26 LTS and npm; TypeScript basics (types, `tsconfig`, ES modules); Docker basics (image, container, volume, network); `.gitignore` and `.env` hygiene.

**Build**
- [ ] Install Node.js 26 LTS, Docker Engine and Playwright's browsers.
- [ ] `git status --ignored` shows `.env` as ignored. Add a pre-commit check that refuses any `.env*` file except `.env.example`.
- [ ] A hello-world TypeScript CLI in `harness/` that reads `OPENROUTER_API_KEY` and prints it masked.

**Done when:** you can explain the difference between an image and a container, and why `.env.example` exists.

**Docs:** https://docs.docker.com/reference/cli/docker/container/run/ · https://nodejs.org/api/sqlite.html

---

## Module 1 · Template app and reference features (≈8 h)

**Goal:** the starter app every model will modify, plus correct reference implementations that you write.

**Learn:** Express routing and middleware, input validation, HTTP status codes, `node:sqlite` (prepared statements, transactions; it ships with Node, so there's nothing native to compile), server-rendered HTML forms.

**Build**
- [ ] `template/`: a warehouse inventory app with products, stock movements and orders. One port, one database file, no native dependencies.
- [ ] Pick 8 features from real warehouse work. Examples:
  - returns that reject "more returned than sold"
  - a low-stock alert page
  - stock transfer between locations
  - cycle-count adjustment with reason codes
  - a picking list sorted by location
  - CSV export
  - an audit log of stock changes
  - search by SKU or name in Thai and English
- [ ] For each feature, write `checks/<feature>/reference/`: your own working implementation on top of the template.

**Done when:** every reference runs, and you can explain every route's status codes.

**You write:** all reference implementations. **AI may scaffold:** project boilerplate and the Express skeleton.

---

## Module 2 · Hidden checks that don't lie (≈8 h)

**Goal:** tests that pass every correct app and fail broken ones.

**Learn:** contract tests vs end-to-end tests, Playwright locators and auto-waiting, flaky tests, test oracles, the idea behind mutation testing.

**Build**
- [ ] `checks/<feature>/api.test.js` (`node:test` + `fetch`): the contract, meaning routes, status codes and database effects.
- [ ] `checks/<feature>/ui.spec.ts`: one Playwright flow per feature, only for what a user would actually see.
- [ ] `checks/<feature>/mutant/`: a copy of the reference with one realistic bug, such as an off-by-one, missing validation or wrong status code.
- [ ] `npm run validate-checks`: every reference must pass and every mutant must fail. Save the output.

**Done when:** 8/8 references pass and 8/8 mutants fail, and you can explain why a broad browser test suite can fail an app that works.

**Interview (Prompify):** "How do you know your eval isn't measuring bugs in your own tests?"

---

## Module 3 · The sandbox runner (≈8 h)

**Goal:** run untrusted code safely and get back a structured verdict.

**Learn:** Linux capabilities, read-only root filesystem with `tmpfs`, cgroup limits (memory, CPU, PIDs), `--network none` vs an internal network (`docker network create --internal`), timeouts and process cleanup, log capture.

**Build**
- [ ] `sandbox/app.Dockerfile`: Node.js 26 with the template's dependencies preinstalled, running as a non-root user.
- [ ] The runner starts the app container on an **internal** network with:
  - a read-only root filesystem plus `tmpfs /tmp`
  - `--cap-drop ALL` and `--security-opt no-new-privileges`
  - `--memory`, `--cpus` and `--pids-limit`
  - a wall-clock timeout
- [ ] A checker container (Playwright plus tests) joins the same internal network. Nothing can reach the internet.
- [ ] Verdict JSON: `{stage: boot|contract|ui, passed, error_class, duration_ms, log_tail}`.
- [ ] Red-team the sandbox with four attacks: a fork bomb, an infinite loop, `fetch("https://example.com")`, and a write to `/`. Each must fail cleanly with the right `error_class`.

**Done when:** all 4 attacks are contained and classified, and you can explain what each flag does.

**You write:** the run function and the error classifier.

**Docs:** https://docs.docker.com/reference/cli/docker/network/create/

---

## Module 4 · Generator: one client, many LLMs (≈6 h)

**Goal:** same request → several models → files on disk, with cost and latency logged.

**Learn:** the OpenAI-compatible chat API, structured output (files as JSON), temperature and sampling, rate limits and 429 backoff, prompt design for code edits (template + request + constraints), token accounting.

**Build**
- [ ] One client for any OpenAI-compatible endpoint, configured by base URL and key:
  - OpenRouter `:free` models
  - Typhoon (a Thai–English model with a free API)
  - Ollama locally, optional, only if your hardware can run `qwen3-coder:30b`
- [ ] Prompt v1: the template's file tree + the request + rules (allowed dependencies, port, database path). Output: a list of `{path, content}`.
- [ ] Log every call: model, prompt hash, tokens in and out, latency, HTTP status, cost. Free tiers cost 0, but still count the requests.
- [ ] Budget guard: stop when the day's request budget is used up.
  - OpenRouter `:free` models allow 20 requests/minute and 50/day until you've bought $10 of credits (then 1,000/day).
  - Check current limits before each run.

**Done when:** one request runs end to end on 2 providers, and the run log shows tokens and latency.

**Docs:** https://openrouter.ai/docs/api-reference/limits · https://opentyphoon.ai · https://ollama.com/library/qwen3-coder

---

## Module 5 · First results with honest statistics (≈5 h) ← interview slice ends here

**Goal:** a results table you can defend.

**Learn:** the unbiased pass@k estimator `1 − C(n−c, k) / C(n, k)`, why naive estimates are biased, confidence intervals (Wilson or bootstrap), paired comparisons.

**Build**
- [ ] 8 features × 2 languages (Thai, English) × 2 models × n = 3 samples = 96 generations.
- [ ] `harness/metrics.ts`: pass@1, pass@3, 95% bootstrap confidence intervals, failure-taxonomy counts.
- [ ] Fill the README results table from the run, and save the aggregated results in `results/` (no keys in them).

**Done when:** you can explain why pass@3 ≥ pass@1 and what your confidence interval means, and you have one resume sentence built from real numbers.

**Docs:** https://arxiv.org/abs/2107.03374

**Interview (Prompify):** "Model A beats model B by 6 points on 16 requests. Would you switch?"

---

## Module 6 · Validate → repair loop (≈8 h)

**Goal:** automatic debugging, measured.

**Learn:** error summarization (what to send back: failing stage, trimmed logs, failing test name; never the hidden test code), patching vs full rewrites, stopping rules, the cost of repair.

**Build**
- [ ] Repair prompt: failure summary + current files → patch.
- [ ] At most 3 rounds. Stop early on a pass, or when the same failure repeats.
- [ ] Metrics:
  - repair lift with a confidence interval
  - rounds-to-pass
  - extra cost per rescued app
  - which failure classes repair fixes and which it can't
- [ ] Leak guard: the logger fails the run if hidden test code ever appears in a prompt.

**Done when:** you have repair lift per model with a confidence interval, plus a failure gallery of 3 real before/after examples.

**Interview (Prompify):** "How would you add self-debugging to our platform without blowing up cost?"

---

## Module 7 · Does Thai change the result? (≈4 h)

**Goal:** a clean language experiment.

**Build**
- [ ] Write each feature in 3 phrasings with the same meaning: Thai, English, and mixed (Thai sentences with English technical terms). Check them yourself.
- [ ] Paired analysis per feature: McNemar's test or a paired bootstrap on pass/fail.
- [ ] Note Thai-specific failures: Thai UI strings, sorting and searching Thai text, Buddhist-era dates (พ.ศ.) vs Gregorian (ค.ศ.).

**Done when:** you can state the finding in one sentence, with its uncertainty.

---

## Module 8 · Production pipeline (≈12 h), for Oxygen AI

**Goal:** turn the runner into a pipeline you could hand to an ops team.

**Learn:** queues and idempotent jobs, retries with backoff, a run registry, RED metrics (rate, errors, duration), Prometheus and Grafana, IaC with OpenTofu, secrets handling, audit logs, data retention.

**Build**
- [ ] A job queue (a Postgres table claimed with `SELECT … FOR UPDATE SKIP LOCKED`) and N workers:
  - idempotent job keys
  - retries with backoff
  - a dead-letter state after 3 failures
- [ ] A run registry in Postgres: every generation, check and repair, recorded with model and prompt version.
- [ ] Worker metrics for Prometheus (queue depth, job duration, sandbox failures by class, provider 429s), plus a Grafana dashboard saved as JSON in `dashboards/`.
- [ ] `infra/`: OpenTofu with the Docker provider (`kreuzwerker/docker`) defines `dev` and `staging` (network, Postgres, Prometheus, Grafana, worker image). Bring one up with `tofu apply -var env=dev`.
- [ ] Security and compliance:
  - sandbox flags kept as code
  - secrets only from the environment
  - an audit log of who ran what
  - a retention policy (delete generated apps after N days)
  - a one-page threat model in `docs/`
- [ ] Incident drill: kill a worker mid-job, fill the disk, break a provider key. For each, write down what the dashboard showed and how you fixed it.

**Done when:**
- one command brings up `dev`
- you have a dashboard screenshot from a 100-job run
- your incident notes are written

**Docs:** https://github.com/kreuzwerker/terraform-provider-docker

**Interview (Oxygen AI):** "A model pipeline slows down every afternoon. Walk me through how you'd find out why."

---

## Module 9 · Write-up (≈4 h)

- [ ] README: final results, method, limitations (sample size, free-tier models, specs written by one person).
- [ ] A one-page summary for interviews and a 3-minute demo video or GIF.
- [ ] Update the resume bullet with real numbers.

---

## Optional · Match Prompify's runtime

Prompify runs generated apps in a WebContainer (Node.js inside the browser). If you have time after Module 6, try the WebContainer API for the boot check and compare its results with the Docker runner.
Prototyping is free; for-profit production use needs a StackBlitz license.

**Docs:** https://webcontainers.io/guides/introduction
