# Graias Lab — Orquestrador Multiagente de Simulação de QA

🌐 **Idioma:** [English](./README.md) | **Português (Brasil)**

[![CI](https://github.com/pbruzaca-qa/graias-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-lab/actions/workflows/ci.yml)

> **Aviso de Simulação:** Todas as personas, fluxos de pagamento, payloads e simulações de defeitos são 100% fictícios.

Orquestrador CLI em Node.js (`v1.3.1`) que simula um ciclo de entrega fintech com três agentes de IA (**Pênfredo**, **Dino**, **Ênio**), **Test Oracles** determinísticos em JS, injeção de falhas Shift-Left, telemetria no Google Sheets (`A:O`), evidências em Markdown, `node:test` e dashboard ao vivo no **Looker Studio**.

**Dashboard de Telemetria ao Vivo:** [Graias Lab — Multi-Agent QA & Test Oracle (Looker Studio)](https://datastudio.google.com/s/tE15i_iLrFY)

[![Graias Lab - Dashboard Multi-Agent QA & Test Oracle](docs/assets/looker-studio-dashboard.png)](https://datastudio.google.com/s/tE15i_iLrFY)

---

<details>
<summary>Prévia — Trailer de 30s (em inglês)</summary>

https://github.com/user-attachments/assets/c08df1c8-c9d6-4664-b55d-5be8b4c4ce55

</details>

---

## Ecossistema de Portfólio (Graias Lab ↔ Graias Fintech)

1. **Fase 1 — `graias-lab` (Este Repositório):** Modelagem SDLC, injeção Shift-Left, Test Oracles JSON/HTTP, telemetria e triagem de QA (`BUG-PAY-001`).
2. **Fase 2 — [`graias-fintech`](https://github.com/pbruzaca-qa/graias-fintech) ([App ao Vivo](https://graias-fintech.vercel.app)):** Banco digital simulado *full-stack* (Next.js, 13 rotas REST, Chaos Monkey e CI com Newman/Playwright/k6).

---

## Pipeline Multiagente e KPIs da Campanha

| Agente | Papel | Prompt de Sistema | Modelo Padrão | Falha Exploratória (`15%`) |
| --- | --- | --- | --- | --- |
| **Pênfredo** | Product Owner (PO) | `prompts/penfredo_po.txt` | `gemini-3.1-flash-lite` | Omite regras de negócio ou critérios de aceite |
| **Dino** | Scrum Master & Massa (SM) | `prompts/dino_sm.txt` | `gemini-3.5-flash-lite` | Endpoint errado ou payload de sucesso inválido |
| **Ênio** | Desenvolvedor Backend | `prompts/enio_dev.txt` | `gemini-3.6-flash` | Injeta `race_condition` ou `webhook_timeout` |

**Campanha `GRAIAS-LAB-S01` (`v1.1.0`, `2026-11-27`–`2026-12-05`):** `100` execuções verificadas (`55` determinísticas + `45` exploratórias) · **59% Oracle Pass** (`59 PASS` / `41 MISMATCH`) · `23` falhas injetadas · `10` defeitos críticos (`BUG-PAY-001`). *100% compatível com a `v1.3.1`.*

---

## Portões de Qualidade Automatizados

| Suíte | Ferramenta | Cobertura | Workflow & Alvo |
| --- | --- | --- | --- |
| **Verificação Estática e Sintaxe** | `Node.js 24` (`node --check`) | Validação de sintaxe em `index.js`, todos os `6` módulos `src/*.js` e `tests/oracle.test.js` (`0` cota de API gasta) | [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) (`npm run check`) |
| **Suíte Unitária do Test Oracle** | Nativo `node:test` | **9 testes unitários offline** validando Oracles de PO/SM/Dev, divergências e classificação de falhas | [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) (`tests/oracle.test.js`) |

---

## Início Rápido

```bash
git clone https://github.com/pbruzaca-qa/graias-lab.git && cd graias-lab && npm install
npm run check && npm test # Verificação offline (0 gasto de cota)
node index.js # Execução exploratória Shift-Left única
node index.js PAY-004 # Cenário determinístico único (PAY-001..PAY-011)
node index.js all 65 # Suíte determinística completa (intervalo de 65s)
```

*Requer `GEMINI_API_KEY` no `.env` para execuções ao vivo (`GOOGLE_SHEETS_SPREADSHEET_ID` opcional). No Windows PowerShell, use `npm.cmd`.*

---

## Documentação

> A documentação técnica detalhada do repositório é mantida em inglês.

- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) — Arquitetura em `src/`, Test Oracles, Batch Guard, histórico `v1.1.0 → v1.3.1` e lore (EN)
- [`docs/CAMPAIGN_REPORT.md`](./docs/CAMPAIGN_REPORT.md) — Achados da campanha `GRAIAS-LAB-S01` (`100` runs), distribuição e auditoria de evidências (EN)
- [`docs/test-cases/test-cases-catalog.md`](./docs/test-cases/test-cases-catalog.md) — Matriz rastreável (`PAY-001`–`PAY-011`) e regras exploratórias (EN)
- [`docs/bugs/bugs-log.md`](./docs/bugs/bugs-log.md) & [`docs/bugs/BUG-PAY-001.md`](./docs/bugs/BUG-PAY-001.md) — Log de triagem e relatório do defeito `race_condition` (EN)
- [`docs/evidence/`](./docs/evidence) · [`tests/oracle.test.js`](./tests/oracle.test.js) — `32` relatórios de evidência em Markdown e suíte offline `node:test`
- [`README.md`](./README.md) — English version of this documentation
- [`LICENSE`](./LICENSE) — GNU General Public License v3.0 (`GPLv3`)
