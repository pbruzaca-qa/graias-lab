# Graias Lab - Orquestrador Multiagente de Simulação de QA

🌐 **Idioma:** [English](./README.md) | Português (Brasil)

[![CI](https://github.com/pbruzaca-qa/graias-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-lab/actions/workflows/ci.yml)

> Laboratório educacional de QA. Todas as personas, fluxos de pagamento, payloads e simulações de defeitos são 100% fictícios.

Orquestrador CLI em Node.js (`v1.3.0`) que simula um ciclo completo de entrega de software fintech com três agentes de IA (**Pênfredo**, **Dino** e **Ênio**), **Test Oracle** determinístico em JavaScript, injeção de falhas Shift-Left, telemetria no Google Sheets (`A:O`), evidências incrementais em Markdown, testes unitários (`node:test`), CI no GitHub Actions e dashboard ao vivo no **Looker Studio**.

**Dashboard de Telemetria ao Vivo:** [Graias Lab - Multi-Agent QA & Test Oracle (Looker Studio)](https://datastudio.google.com/s/tE15i_iLrFY)

[![Graias Lab - Dashboard Multi-Agent QA & Test Oracle](docs/assets/looker-studio-dashboard.png)](https://datastudio.google.com/s/tE15i_iLrFY)

*Clique na prévia acima para abrir o relatório interativo no Looker Studio (com filtros, cross-filtering e links clicáveis para as evidências no GitHub).*

---

## Contexto de Portfólio (Graias Lab ↔ GRAIAS Fintech)

1. **Fase 1 - `graias-lab` (Este Repositório):** Modelagem de processo SDLC, validação de requisitos e massa de dados, injeção Shift-Left, asserções de contrato JSON/HTTP (Test Oracle), telemetria e triagem rigorosa de QA (`BUG-PAY-001`).
2. **Fase 2 - [GRAIAS Fintech QA](https://github.com/pbruzaca-qa/graias-fintech-qa) ([App ao Vivo](https://graias-fintech-qa.vercel.app)):** SUT fintech full-stack independente (Next.js, 13 endpoints REST, ledger em centavos inteiros, Chaos Monkey e CI com Newman, Playwright e k6).

---

## KPIs da Campanha (`GRAIAS-LAB-S01`, Executada na `v1.1.0`, `2026-11-27` a `2026-12-05`)

> **Nota de Transparência entre Versões:** O conjunto oficial de `100` execuções abaixo foi gerado na `v1.1.0`. O motor atual está na **`v1.3.0`** (módulos em `src/`, aba configurável por ambiente, CI/CD e documentação bilíngue) com **100% de compatibilidade** com o esquema `A:O` e o Looker Studio.

| Métrica | Valor | Observações |
| --- | --- | --- |
| **Total de Execuções Verificadas** | `100` | `55` determinísticas (`5` × `11` cenários) + `45` exploratórias |
| **Taxa de Aprovação do Oracle** | `59%` | `59 PASS` (`43` determinísticas + `16` exploratórias) |
| **Divergências do Oracle (`MISMATCH`)** | `41` | `12` determinísticas + `29` exploratórias |
| **Falhas Injetadas (`Bug Triggered? = Yes`)** | `23` | `PAY-003`/`PAY-004` controlados + injeções exploratórias |
| **Defeitos Críticos** | `10` | Falhas de concorrência sem lock / multicamadas (`race_condition`) |

Veja a análise completa (`HTTP 200 ≠ Comportamento Válido`, `100` runs vs. `32` arquivos `.md` e distribuição de defeitos) em [`docs/CAMPAIGN_REPORT.md`](./docs/CAMPAIGN_REPORT.md).

---

## Arquitetura Multiagente (`v1.3.0`)

| Agente | Papel | Prompt de Sistema | Modelo Padrão | Margem de Falha Exploratória |
| --- | --- | --- | --- | --- |
| **Pênfredo** | Product Owner (PO) | `prompts/penfredo_po.txt` | `gemini-3.1-flash-lite` | `15%` (omite regras de negócio ou critérios) |
| **Dino** | Scrum Master & Massa de Dados (SM) | `prompts/dino_sm.txt` | `gemini-3.5-flash-lite` | `15%` (endpoint errado ou payload inválido) |
| **Ênio** | Desenvolvedor Backend Simulado | `prompts/enio_dev.txt` | `gemini-3.6-flash` | `15%` (`race_condition` ou `webhook_timeout`) |

Detalhes dos módulos em `src/`, Test Oracles, Batch Guard e evolução `v1.1.0 → v1.3.0` em [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md).

---

## Início Rápido e CLI Essencial

**Pré-requisitos:** Node.js (`v24.21.0` LTS), `GEMINI_API_KEY` e, opcionalmente, `credentials.json` + `GOOGLE_SHEETS_SPREADSHEET_ID` para gravação no Sheets.

```bash
git clone https://github.com/pbruzaca-qa/graias-lab.git
cd graias-lab
npm install
```

Crie o arquivo `.env` na raiz:
```env
GEMINI_API_KEY=sua_chave_gemini_aqui
GOOGLE_SHEETS_SPREADSHEET_ID=id_da_sua_planilha_aqui
# GOOGLE_SHEETS_TAB_NAME=Graias-Lab
# EVIDENCE_BASE_URL=https://github.com/pbruzaca-qa/graias-lab/blob/main/docs/evidence
```

Valide sintaxe e rode os testes unitários offline (zero gasto de cota):
```bash
npm run check
npm test
```

Comandos essenciais da CLI *(no Windows PowerShell, use `npm.cmd`)*:
```bash
node index.js # Execução exploratória única
node index.js PAY-004 # Cenário determinístico único (PAY-001 a PAY-011)
node index.js exploratory:8 65 # Lote exploratório (intervalo de 65s)
node index.js all 65 # Suíte determinística completa (PAY-001 a PAY-011)
```

---

## Índice de Documentação e Artefatos de QA

- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) - Arquitetura modular em `src/`, Test Oracles, Batch Guard, histórico `v1.1.0 → v1.3.0` e curiosidades
- [`docs/CAMPAIGN_REPORT.md`](./docs/CAMPAIGN_REPORT.md) - Relatório completo da campanha `GRAIAS-LAB-S01` (`100` runs), achados e auditoria de evidências
- [`docs/test-cases/test-cases-catalog.md`](./docs/test-cases/test-cases-catalog.md) - Matriz rastreável (`PAY-001`–`PAY-011`) e regras exploratórias
- [`docs/bugs/bugs-log.md`](./docs/bugs/bugs-log.md) - Log central de triagem separando falhas controladas de defeitos reais
- [`docs/bugs/BUG-PAY-001.md`](./docs/bugs/BUG-PAY-001.md) - Relatório detalhado do defeito de concorrência (`PAY-004`)
- [`docs/evidence/`](./docs/evidence) - Relatórios Markdown de execução e Test Oracle (`32` arquivos `.md`)
- [`docs/assets/looker-studio-dashboard.png`](./docs/assets/looker-studio-dashboard.png) - Prévia do dashboard no Looker Studio
- [`tests/oracle.test.js`](./tests/oracle.test.js) · [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) - Suíte offline (`node:test`, `9` testes) e CI no GitHub Actions

---

## Licença

Licenciado sob a **GNU General Public License v3.0 (GPLv3)** - consulte [`LICENSE`](./LICENSE).