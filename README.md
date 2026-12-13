# Graias Lab - Multi-Agent QA Simulation Orchestrator

🌐 **Language:** English | [Português (Brasil)](./README.pt-BR.md)

[![CI](https://github.com/pbruzaca-qa/graias-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-lab/actions/workflows/ci.yml)

> Educational QA laboratory. All personas, payment flows, payloads, and defect simulations are 100% fictional.

A Node.js CLI orchestrator (`v1.3.1`) that simulates a multi-role fintech delivery loop using three AI agents (**Pênfredo**, **Dino**, and **Ênio**), a deterministic JavaScript **Test Oracle**, Shift-Left fault injection, Google Sheets telemetry (`A:O`), incremental Markdown evidence, native `node:test` unit tests, GitHub Actions CI, and a live **Looker Studio** dashboard.

**Live Telemetry Dashboard:** [Graias Lab - Multi-Agent QA & Test Oracle (Looker Studio)](https://datastudio.google.com/s/tE15i_iLrFY)

[![Graias Lab - Multi-Agent QA & Test Oracle Dashboard](docs/assets/looker-studio-dashboard.png)](https://datastudio.google.com/s/tE15i_iLrFY)

*Click the preview above to open the interactive Looker Studio report (filters, cross-filtering, and clickable GitHub evidence links).*

---

## Portfolio Context (Graias Lab ↔ GRAIAS Fintech)

1. **Phase 1 - `graias-lab` (This Repository):** SDLC process modeling, requirement and test-data validation, Shift-Left defect injection, automated JSON/HTTP contract assertions (Test Oracle), telemetry, and QA triage (`BUG-PAY-001`).
2. **Phase 2 - [GRAIAS Fintech QA](https://github.com/pbruzaca-qa/graias-fintech-qa) ([Live App](https://graias-fintech-qa.vercel.app)):** Independent full-stack digital bank SUT (Next.js, 13 REST endpoints, integer-cents ledger, Chaos Monkey, and Newman/Playwright/k6 CI).

---

## Campaign KPIs (`GRAIAS-LAB-S01`, Executed on `v1.1.0`, `2026-11-27` to `2026-12-05`)

> **Version Transparency Note:** The `100`-run dataset below was executed on `v1.1.0`. The orchestrator engine is now on **`v1.3.1`** (modular `src/`, env-configured Sheets tab, CI/CD, and bilingual docs) with **100% compatibility** with the `A:O` schema and Looker Studio dashboard.

| Metric | Value | Notes |
| --- | --- | --- |
| **Total Verified Runs** | `100` | `55` deterministic (`5` × `11` scenarios) + `45` exploratory |
| **Oracle Pass Rate** | `59%` | `59 PASS` (`43` deterministic + `16` exploratory) |
| **Oracle Mismatches** | `41` | `12` deterministic + `29` exploratory |
| **Injected Faults (`Bug Triggered? = Yes`)** | `23` | `PAY-003`/`PAY-004` + exploratory fault injections |
| **Critical Defects** | `10` | Unhandled concurrency / multi-layer failures (`race_condition`) |

See the full breakdown (`HTTP 200 ≠ Valid Behavior`, `100` runs vs. `32` `.md` files, and defect distribution) in [`docs/CAMPAIGN_REPORT.md`](./docs/CAMPAIGN_REPORT.md).

---

## Multi-Agent Pipeline (`v1.3.1`)

| Agent | Role | System Prompt | Default Model | Exploratory Fault Margin |
| --- | --- | --- | --- | --- |
| **Pênfredo** | Product Owner (PO) | `prompts/penfredo_po.txt` | `gemini-3.1-flash-lite` | `15%` (omits business rules or acceptance criteria) |
| **Dino** | Scrum Master & Test Data (SM) | `prompts/dino_sm.txt` | `gemini-3.5-flash-lite` | `15%` (wrong endpoint or invalid success payload) |
| **Ênio** | Simulated Backend Developer | `prompts/enio_dev.txt` | `gemini-3.6-flash` | `15%` (`race_condition` or `webhook_timeout` injection) |

Deep dive into `src/` modules, Test Oracles, Batch Guard, and `v1.1.0 → v1.3.1` evolution: [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md).

---

## Quick Start & Essential CLI

**Prerequisites:** Node.js (`v24.21.0` LTS), `GEMINI_API_KEY`, and optionally `credentials.json` + `GOOGLE_SHEETS_SPREADSHEET_ID` for Sheets logging.

```bash
git clone https://github.com/pbruzaca-qa/graias-lab.git
cd graias-lab
npm install
```

Create `.env` in the project root:
```env
GEMINI_API_KEY=your_gemini_api_key_here
GOOGLE_SHEETS_SPREADSHEET_ID=your_google_sheet_id_here
# GOOGLE_SHEETS_TAB_NAME=Graias-Lab
# EVIDENCE_BASE_URL=https://github.com/pbruzaca-qa/graias-lab/blob/main/docs/evidence
```

Run offline verification (zero API quota spent):
```bash
npm run check
npm test
```

Essential CLI runs *(on Windows PowerShell, use `npm.cmd`)*:
```bash
node index.js # Single exploratory Shift-Left run
node index.js PAY-004 # Single deterministic scenario (PAY-001 to PAY-011)
node index.js exploratory:8 65 # Batch exploratory runs (65s pacing)
node index.js all 65 # Full deterministic suite (PAY-001 to PAY-011)
```

---

## Documentation & QA Artifacts Index

- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) - Modular `src/` architecture, Test Oracles, Batch Guard, `v1.1.0 → v1.3.1` evolution, and trivia
- [`docs/CAMPAIGN_REPORT.md`](./docs/CAMPAIGN_REPORT.md) - Full `GRAIAS-LAB-S01` (`100`-run) QA analysis, defect distribution, and evidence audit notes
- [`docs/test-cases/test-cases-catalog.md`](./docs/test-cases/test-cases-catalog.md) - Traceable test matrix (`PAY-001`–`PAY-011`) and exploratory rules
- [`docs/bugs/bugs-log.md`](./docs/bugs/bugs-log.md) - Central QA triage log separating controlled faults from real defects
- [`docs/bugs/BUG-PAY-001.md`](./docs/bugs/BUG-PAY-001.md) - Detailed defect report for `race_condition` (`PAY-004`)
- [`docs/evidence/`](./docs/evidence) - Execution & Test Oracle Markdown reports (`32` `.md` files)
- [`docs/assets/looker-studio-dashboard.png`](./docs/assets/looker-studio-dashboard.png) - Looker Studio dashboard preview
- [`tests/oracle.test.js`](./tests/oracle.test.js) · [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) - Offline `node:test` suite (`9` tests) and GitHub Actions CI

---

## License

Licensed under the **GNU General Public License v3.0 (GPLv3)** - see [`LICENSE`](./LICENSE).
