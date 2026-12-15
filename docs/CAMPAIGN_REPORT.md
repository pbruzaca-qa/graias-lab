# Graias Lab — Standardized Campaign Report (`GRAIAS-LAB-S01`)

> **Audit & Rebranding Transparency Note:** The `100`-run dataset below was executed on engine **`v1.1.0`** between **`2026-11-27` and `2026-12-05`**. Following the repository standardization to **`graias-lab`** (**Graias Lab**), project identifiers (`Graias-Lab` tab, `GRAIAS-LAB-S01`, and `graias-lab` evidence links) were unified across documentation and telemetry while preserving 100% of original timestamps, `run_id` values, HTTP statuses, and Oracle verdicts.

**Live Telemetry Dashboard:** [Graias Lab — Multi-Agent QA & Test Oracle (Looker Studio)](https://datastudio.google.com/s/tE15i_iLrFY)

---

## 1. Executive Summary (`100` Verified Runs)

| Metric | Result | Breakdown |
| --- | --- | --- |
| **Total Verified Runs** | `100` | `55` deterministic (`5` × `PAY-001`–`PAY-011`) + `45` exploratory Shift-Left |
| **Oracle `PASS`** | `59` (`59%`) | `43` deterministic + `16` exploratory |
| **Oracle `MISMATCH`** | `41` (`41%`) | `12` deterministic + `29` exploratory |
| **Injected Faults (`Bug Triggered? = Yes`)** | `23` | `10` deterministic (`5` `PAY-003` + `5` `PAY-004`) + `13` exploratory |
| **Critical Defects (`severity = critical`)** | `10` | `5` deterministic (`PAY-004`) + `5` exploratory concurrency/multi-layer failures |

---

## 2. Key QA Findings

1. **`HTTP 200 ≠ Valid Behavior`:** Nearly half of all `HTTP 200` responses in the campaign were flagged as `MISMATCH` by the Test Oracle. Relying solely on status codes would have missed both false-positive concurrency approvals (`PAY-004`) and upstream PO/SM contract omissions that still resulted in a simulated `200 OK`.
2. **Controlled Fault vs. Real Defect (`PAY-003` vs. `PAY-004`):**
   - **`PAY-003` (`webhook_timeout`):** Returned `HTTP 504` with `Bug Triggered? = Yes` and scored **`5/5 PASS`** (`severity: high`), because the failure matched the fault-tolerance contract.
   - **`PAY-004` (`race_condition`):** Returned `HTTP 200` (expected `409` or `422`) and failed **`5/5 MISMATCH`** (`severity: critical`), logged as open defect [`BUG-PAY-001`](./bugs/BUG-PAY-001.md).
3. **Shift-Left Upstream Catches:** Even in deterministic runs where Ênio returned the expected HTTP status (`PAY-001`, `PAY-006`, `PAY-008`, `PAY-011`), `evaluatePoOracle` caught missing rules/acceptance criteria from Pênfredo (`po_requirement_defect`, `medium`).

### Defect Type Distribution (`46` Defect-Classified Runs: `41` `MISMATCH` + `5` Handled `PAY-003` Timeouts)
- **`po_requirement_defect`:** `41.3%`
- **`webhook_timeout`:** `21.7%`
- **`multi_layer_defect`:** `17.4%`
- **`race_condition`:** `10.9%`
- **`sm_testdata_defect`:** `8.7%`

---

## 3. Evidence Audit Notes (`100` Runs vs. `32` Markdown Files)

- **CLI Batch Grouping:** `saveEvidenceReport` writes one `.md` file per CLI invocation (`run-<timestamp>_<target>.md`). Batch commands (`all`, `PAY-006..PAY-011`, `exploratory_x16`, `exploratory_x17`) group multiple `run_id` entries inside a single report.
- **Sheets vs. `docs/evidence/`:** The `100` rows in Google Sheets and Looker Studio link directly to `23` campaign `.md` files (including `run-2026-11-30T22-57-49_exploratory_x9.md`, transparently reconstructed from Sheets telemetry after a batch interruption before final disk flush — which motivated moving `saveEvidenceReport` inside the execution loop in `v1.2.0`).
- **Supplementary & Error Files:** Across the `32` total `.md` files in [`docs/evidence/`](./evidence), the repository also preserves pre-`v1.1` / supplementary checks and runtime/quota `ERROR` logs intentionally excluded from `saveToSheets`.

---

## Trivia & Campaign Context

- **From Termux to an Auditable Dataset:** The earliest flow and exploratory runs were authored and executed on an Android smartphone via **Termux**, establishing the initial telemetry structure before migrating to the standardized `100`-run dataset and the modular `v1.3.1` engine.
- **Observing the Handoff (Sequential Turns in `GRAIAS-LAB-S01`):** In Greek mythology, Perseus waits for the exact moment one Graea passes control to the next to intercept the information he needs. In `GRAIAS-LAB-S01`, running sequential turns (`PO → SM → Dev`) and validating every intermediate payload exposed upstream requirement omissions (`po_requirement_defect`) and concurrency failures (`PAY-004`) that final-status checks alone would have missed.
- **Why `19` Runs Became the Batch Limit:** Each of the three agents runs on a distinct Gemini model (`gemini-3.1-flash-lite`, `gemini-3.5-flash-lite`, and `gemini-3.6-flash`), and the Free Tier ceiling observed during campaign collection caps each model at `20` requests per day (RPD) — any call from the `21st` request onward triggers a quota error (`HTTP 429`). Setting `MAX_BATCH_RUNS = 19` with `65s` pacing provides a `1`-request operational margin per model for ad-hoc runs or diagnostic checks.
- **Phase 2 Ecosystem Expansion:** Auditing these sequential agent handoffs led directly to the Phase 2 companion project in the ecosystem, [**Graias Fintech**](https://github.com/pbruzaca-qa/graias-fintech), an independent full-stack simulated digital bank built for live REST contract, browser E2E, session-isolation, and k6 load testing.