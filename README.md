# Graias Lab — Multi-Agent QA Simulation Orchestrator

🌐 **Language:** **English** | [Português (Brasil)](./README.pt-BR.md)

[![CI](https://github.com/pbruzaca-qa/graias-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-lab/actions/workflows/ci.yml)

> **Simulation Notice:** All personas, payment flows, payloads, and defect simulations are 100% fictional.

Node.js CLI orchestrator (`v1.3.1`) simulating a multi-role fintech delivery loop with three AI agents (**Pênfredo**, **Dino**, **Ênio**), deterministic JS **Test Oracles**, Shift-Left fault injection, Google Sheets telemetry (`A:O`), incremental Markdown evidence, `node:test`, and a live **Looker Studio** dashboard.

**Live Telemetry Dashboard:** [Graias Lab — Multi-Agent QA & Test Oracle (Looker Studio)](https://datastudio.google.com/s/tE15i_iLrFY)

[![Graias Lab - Multi-Agent QA & Test Oracle Dashboard](docs/assets/looker-studio-dashboard.png)](https://datastudio.google.com/s/tE15i_iLrFY)

---

<details>
<summary>Preview — 30s Trailer</summary>

https://github.com/user-attachments/assets/271239dd-f8b4-4727-bde4-62fad22f05ed

</details>

---

## Portfolio Ecosystem (Graias Lab ↔ Graias Fintech)

1. **Phase 1 — `graias-lab` (This Repository):** SDLC modeling, Shift-Left fault injection, JSON/HTTP Test Oracles, telemetry, and QA triage (`BUG-PAY-001`).
2. **Phase 2 — [`graias-fintech`](https://github.com/pbruzaca-qa/graias-fintech) ([Live App](https://graias-fintech.vercel.app)):** Full-stack simulated digital bank SUT (Next.js, 13 REST routes, Chaos Monkey, Newman/Playwright/k6 CI).

---

## Multi-Agent Pipeline & Campaign KPIs

| Agent | Role | System Prompt | Default Model | Exploratory Fault (`15%`) |
| --- | --- | --- | --- | --- |
| **Pênfredo** | Product Owner (PO) | `prompts/penfredo_po.txt` | `gemini-3.1-flash-lite` | Omits business rules or acceptance criteria |
| **Dino** | Scrum Master & Test Data (SM) | `prompts/dino_sm.txt` | `gemini-3.5-flash-lite` | Wrong endpoint or invalid success payload |
| **Ênio** | Simulated Backend Dev | `prompts/enio_dev.txt` | `gemini-3.6-flash` | `race_condition` or `webhook_timeout` injection |

**Campaign `GRAIAS-LAB-S01` (`v1.1.0`, `2026-11-27`–`2026-12-05`):** `100` verified runs (`55` deterministic + `45` exploratory) · **59% Oracle Pass** (`59 PASS` / `41 MISMATCH`) · `23` injected faults · `10` critical defects (`BUG-PAY-001`). *100% schema-compatible with `v1.3.1`.*

---

## Automated Quality Gates

| Suite | Tooling | Coverage | Workflow & Target |
| --- | --- | --- | --- |
| **Syntax & Static Check** | `Node.js 24` (`node --check`) | Syntax check across `index.js`, all `6` `src/*.js` modules, and `tests/oracle.test.js` (`0` API quota spent) | [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) (`npm run check`) |
| **Test Oracle Unit Suite** | Native `node:test` | **9 offline unit tests** validating PO/SM/Dev Oracles, contract mismatches, and fault classification | [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) (`tests/oracle.test.js`) |

---

## Quick Start

```bash
git clone https://github.com/pbruzaca-qa/graias-lab.git && cd graias-lab && npm install
npm run check && npm test # Offline verification (0 API quota spent)
node index.js # Single exploratory Shift-Left run
node index.js PAY-004 # Single deterministic scenario (PAY-001..PAY-011)
node index.js all 65 # Full deterministic suite (65s pacing)
```

*Requires `GEMINI_API_KEY` in `.env` for live runs (`GOOGLE_SHEETS_SPREADSHEET_ID` optional). On Windows PowerShell, use `npm.cmd`.*

---

## Documentation

- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) — Modular `src/` layout, Test Oracles, Batch Guard, `v1.1.0 → v1.3.1` evolution, and lore
- [`docs/CAMPAIGN_REPORT.md`](./docs/CAMPAIGN_REPORT.md) — `GRAIAS-LAB-S01` (`100`-run) QA findings, defect distribution, and evidence audit
- [`docs/test-cases/test-cases-catalog.md`](./docs/test-cases/test-cases-catalog.md) — Traceable test matrix (`PAY-001`–`PAY-011`) and exploratory rules
- [`docs/bugs/bugs-log.md`](./docs/bugs/bugs-log.md) & [`docs/bugs/BUG-PAY-001.md`](./docs/bugs/BUG-PAY-001.md) — QA triage log and `race_condition` defect report
- [`docs/evidence/`](./docs/evidence) · [`tests/oracle.test.js`](./tests/oracle.test.js) — `32` Markdown evidence reports and offline `node:test` suite
- [`README.pt-BR.md`](./README.pt-BR.md) — Versão em Português (Brasil)
- [`LICENSE`](./LICENSE) — GNU General Public License v3.0 (`GPLv3`)
