# Sprint 1 · Place Laurier due diligence — Data Analyst

**420-977-VA · Vanier College** · Rahime Nacak· 5 December 2026

Marché Nordique Capital is evaluating an investment in Place Laurier, a Québec online marketplace. This repository
audits the raw back-end export, builds an order fact table, answers the investment committee's 20 questions
(test + effect size + one chart each) and delivers recommendations.

## Deliverables

| File                                | Content                                                                                                                      |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `notebooks/eda_place_laurier.ipynb` | Full analysis: SQL exploration, audit & cleaning log, fact table, EDA, 20 questions, synthesis (fully executed with outputs) |
| `docs/executive_summary.pdf`        | One-page executive summary PDF (source: `docs/executive_summary.md`; English with key figures in French)                     |
| `data/cleaning_log.csv`             | Every defect found, rows affected and the action taken (written by the notebook)                                             |
| `figures/`                          | One chart per question (`q01_…png` → `q20_…png`) + EDA charts                                                                |
| `sql/eda_queries_examples.sql`      | Starter SQL; the 7 queries actually used are in notebook section 1                                                           |

## How to run (fresh clone)

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab notebooks/eda_place_laurier.ipynb           # Run All (≈ 2 min)
```

Data source: if a `.env` file with `DATABASE_URL` (Neon Postgres, schema `laurier_raw`) exists, `load_tables()` reads
Postgres and the SQL queries run on Neon; otherwise the CSV files in `data/raw/` are used and the same SQL queries
run on an in-memory SQLite copy of the raw tables.

## Key results

- GMV **+25.7 %** in 2025 (underlying +1.9 %/month after seasonality).
- **29.5 %** of deliveries late (16 % Montréal → 69 % Côte-Nord); late orders score **2.2★ vs 4.2★**.
- In-house fulfilment looks slower overall but is **faster in every region** (Simpson's paradox, −0.63 day adjusted).
- Approval > 48 h → **8.5×** cancellation risk; BIENVENUE10 customers return **11.5 pts** less.
- BNPL's "2× basket" is an eligibility artefact (offered only ≥ 150 \$); credit vs debit: significant but negligible.
- Seller #3 (S1121) ≈ 100 % late since July 2025.

## Personal data (Québec Law 25)

`customers` contains personal information (city, postal FSA, language preference, signup date). It was used only to
derive the customer's **region**; all results are aggregated (region, cohort or segment level). No customer-level
rows are printed, charted or exported, and the data stays local / in the course database.

## AI assistance

Sections 2–6 of the notebook were written with an AI coding assistant. All numbers were re-run on the cleaned tables
and cross-checked against independent SQL queries (status mix, duplicates, defects, monthly GMV, late rate by region).
