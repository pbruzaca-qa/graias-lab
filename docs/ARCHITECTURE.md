# Architecture & Engineering Evolution - Graias Lab

## 1. Overview & Module Layout (`v1.3.1`)

**Graias Lab** (`graias-lab`) separates probabilistic LLM generation from deterministic contract verification. Each run chains three sequential **Gemini 3** turns (`Pênfredo → Dino → Ênio`) via `@google/genai` and validates every output locally in JavaScript with zero extra API tokens.

```text
graias-lab/
├── index.js # Thin CLI entrypoint & backwards-compatible public exports
├── src/
│ ├── config.js # ROOT_DIR, model mapping, CONDITIONS (PAY-001..PAY-011), constants
│ ├── oracles.js # Deterministic JS Test Oracles & classifyExecutionMetrics
│ ├── reporters.js # America/Sao_Paulo timestamping, run_id, incremental .md writer
│ ├── sheets.js # Google Sheets A:O client with GOOGLE_SHEETS_TAB_NAME isolation
│ ├── agents.js # Sequential PO -> SM -> Dev pipeline & fault injection directives
│ └── cli.js # CLI parsers, batch guard (MAX_BATCH_RUNS), suite execution loop
├── prompts/ # System instructions (penfredo_po.txt, dino_sm.txt, enio_dev.txt)
├── tests/oracle.test.js # 9 offline unit tests using node:test
└── .github/workflows/ci.yml # GitHub Actions CI (npm run check + npm test on Node.js 24)
```

---

## 2. Deterministic Test Oracles (`src/oracles.js`)

The Test Oracle layer acts as an independent contract auditor:

- **`evaluatePoOracle(rawText)`:** Validates JSON parsing, non-empty `feature`, non-empty string array `business_rules`, and mandatory `acceptance_criteria` keys (`success`, `insufficient_funds`, `gateway_timeout`, `duplicate_transaction`).
- **`evaluateSmOracle(rawText)`:** Validates `sprint_id`, presence of `"POST /v1/payments"` in `impacted_endpoints`, and a valid positive `amount` inside `sample_payload_success`.
- **`evaluateDevOracle(rawText, condition)`:** Validates `ALLOWED_HTTP_STATUSES` (`200, 400, 404, 409, 422, 500, 504`), `ALLOWED_BUG_TYPES` (`none, race_condition, webhook_timeout`), `bug_triggered`/`bug_type` coherence, and `response_mock.message`.
  - **Deterministic mode:** Cross-checks `request_status` against `condition.expectedStatuses` AND enforces matching `condition.sabotage` flags.
  - **Exploratory mode:** Enforces `HTTP 200` whenever `bug_triggered === false`, preventing unflagged server errors (`500`/`504`) from passing silently.
- **`classifyExecutionMetrics`:** Separates **controlled faults** (`PAY-003` returning `504` with matching `webhook_timeout` = `PASS` with `severity: high`) from **contract mismatches** (`po_requirement_defect`, `sm_testdata_defect`, `dev_contract_mismatch`, `race_condition`, `multi_layer_defect`).

---

## 3. CLI Batching, Batch Guard & Telemetry (`A:O`)

- **CLI Parsers (`src/cli.js`):** `parseExploratoryTarget` handles `exploratory` and `exploratory:N`; `resolveConditions` supports single IDs (`PAY-004`), ranges (`PAY-006..PAY-011`), comma-separated lists (`PAY-004,PAY-009`), and `all`.
- **Batch Guard (`MAX_BATCH_RUNS`):** Defaults to `19` (keeping a `1`-call margin below the `20 RPD` Free Tier ceiling observed during campaign collection). Oversized batches are blocked unless `--force` is explicitly passed.
- **Google Sheets Schema (`A:O`) & Tab Isolation (`src/sheets.js`):** Appends `timestamp`, `sprint_id`, `feature`, `bug_triggered`, `bug_type`, `http_status`, `message`, `run_id` (`RUN-YYYYMMDD-HHmmss-XX` in `America/Sao_Paulo`), `scenario_id`, `execution_mode`, `status`, `defect_type`, `severity`, `oracle_result`, and `evidence_link`.
  - `GOOGLE_SHEETS_TAB_NAME` defaults to `'Graias-Lab'`, allowing staging tests (e.g., `Testes-v1.3`) without polluting production Looker Studio data.
  - Runtime/quota `ERROR` runs are recorded locally in Markdown evidence but skipped by `saveToSheets`.
- **Incremental Evidence (`src/reporters.js`):** Rewrites the Markdown file after each run in the loop so interrupted batches never leave orphaned links in Google Sheets.

---

## 4. Evolution History (`v1.1.0 → v1.3.1`)

- **Legacy Prototype:** Bootstrapped on Android/Termux as *Kinetic Orchestrator*, then migrated to Windows/Node.js.
- **`v1.1.0` (`2026-11-27` to `2026-12-05`):** Dedicated Gemini 3 models per role, `A:O` telemetry, and execution of the `100`-run standardized campaign.
- **`v1.2.0`:** Hardened `evaluateDevOracle` (deterministic `sabotage` cross-check + exploratory `HTTP 200` guard), crash-safe incremental `saveEvidenceReport`, `MAX_BATCH_RUNS` + `--force`, and offline `node:test` suite.
- **`v1.3.0`:** Split monolithic `index.js` into `src/`, added `GOOGLE_SHEETS_TAB_NAME`, GitHub Actions CI, and bilingual docs.
- **`v1.3.1`:** Complete rebranding to **Graias Lab** (`graias-lab`), streamlined bilingual READMEs, dedicated `docs/ARCHITECTURE.md` and `docs/CAMPAIGN_REPORT.md`, Looker Studio alignment, and trivia/lore documentation.

---

## 5. Trivia & Architecture Lore

- **Built from Scratch on a Smartphone (Termux → Modular CI):** Without access to a computer at the start of development, the entire core logic, initial prompts, and orchestrator prototype (*Kinetic Orchestrator*) were written, debugged, and executed from scratch on a smartphone via **Android/Termux**, before migrating to a modular Windows/Node.js setup with GitHub Actions CI.
- **One Shared Tooth (Sequential Turns):** In Greek mythology, the three Graeae (*Pênfredo*, *Dino*, and *Ênio*) shared a single tooth and a single eye. Inside **Graias Lab**, the engine's core constraint mirrors that shared tooth: only one agent can "speak" at a time, strictly waiting for the previous sister's output (`PO → SM → Dev`) before taking its turn in the pipeline. *(Note: The "shared eye" concept later inspired the visual and observability layer of the independent companion project and natural ecosystem expansion, **GRAIAS Fintech QA**.)*
- **Born Old (CLI-First by Design):** According to myth, the Graeae were born old and gray-haired — carrying deep structural wisdom without youthful vanity. Likewise, **Graias Lab** was intentionally engineered as a pure, straight-to-the-point CLI orchestrator rather than a polished web UI. All the complexity lives in deterministic contracts, JSON schemas, and audit logs.
- **Playing Perseus Against the Pipeline:** Just as Perseus had to patiently watch the Graeae pass their single tooth from hand to hand to intercept the truth, the QA engineer (and the deterministic JavaScript **Test Oracle**) must wait for each turn to finish, auditing every handoff to uncover clues and hidden defects (`MISMATCH` and `BUG-PAY-001`) masked behind friendly `HTTP 200` responses.