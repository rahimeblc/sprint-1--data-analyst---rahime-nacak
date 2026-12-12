# Place Laurier — Due diligence · Executive summary

**For:** Marché Nordique Capital, Investment Committee · **From:** Rahime Nacak · **Date:** 5 December 2026
**Data:** Place Laurier back-end export, Jan 2024 – Dec 2025 (71 672 sales orders, 30 950 active customers, 937 active sellers), cleaned and audited.

### Headline

**Place Laurier is a real, fast-growing marketplace (+26 % GMV in 2025, not a seasonal artefact), but its value is capped by fixable operational problems — late delivery outside Greater Montréal, slow order approval and a welcome promo that does not create loyal customers. Invest, with a 100-day operations plan as a condition.**

### Three numbers to remember

1. **+25.7 %** GMV growth 2025 vs 2024 (10.1 M\$); seasonally adjusted trend **+1.9 %/month**.
2. **4.2★ vs 2.2★** — on-time vs late orders; **29.5 %** of deliveries are late (16 % in Montréal, 65–69 % in Côte-Nord / Gaspésie).
3. **8.5×** — cancellation risk when approval takes > 48 h (20.5 % vs 2.4 %); 694 k\$ of GMV canceled over two years.

### Scorecard

| Area                | Verdict           | Evidence                                                                                                                      |
| ------------------- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Growth              | ✅ Positive       | +25.7 % GMV, every month of 2025 above 2024                                                                                   |
| In-house fulfilment | ✅ Positive       | Faster in all 14 regions (−0.6 day adjusted) — looks slower overall only because it serves remote regions (Simpson's paradox) |
| Delivery & reviews  | ⚠️ Risk / fixable | 70.5 % on time; lateness is the #1 driver of 1–2★ reviews                                                                     |
| Retention & promo   | ⚠️ Risk / fixable | 27 % of customers repeat but bring 68 % of GMV; BIENVENUE10 customers return 11.5 pts less                                    |
| Cancellations       | 🔧 Fixable        | Driven by approval delay only (not region, channel or fulfilment)                                                             |
| Sellers             | ⚠️ Risk           | Base not concentrated, but #3 seller (3.8 % of GMV) ≈ 100 % late since July 2025                                              |
| Channel & payments  | ➖ Neutral        | App = web basket; credit vs debit difference negligible; BNPL "2× basket" is an eligibility artefact (≥ 150 \$)               |
| Data quality        | ⚠️ Risk           | Raw export overstated item value by 14 % (duplicates, 99 999 placeholder prices)                                              |

### Top 3 recommendations (impact ÷ effort)

1. **Approval SLA ≤ 48 h** (automated payment/fraud checks) — up to ~245 k\$ of canceled GMV recoverable; low effort.
2. **Region-specific delivery promise** (7 days Greater Montréal → 14 days Côte-Nord/Gaspésie for 90 % on time) — no capex, removes most "late" experiences; then extend Laurier fulfilment to remote regions.
3. **Move the welcome discount to the 2nd order**, tested by A/B experiment with 90-day return rate as primary metric.

### Top 3 risks

1. **Seller S1121** (#3, 3.8 % of GMV) out of control since July 2025 — remediation or delisting before closing.
2. **Retention**: only ~26 % of a cohort returns within 12 months; top 10 % of customers = 46 % of GMV.
3. **Meubles** (19 % of GMV) rated 3.5★ even when on time — a product/description problem, not only delivery.

### What we could not answer — and the data that would

Profitability (no margins or commissions) · customer acquisition cost (no marketing spend) · where remote parcels lose time (no carrier tracking) · the causal effect of the promo, BNPL or promise changes (no experiments) · returns and refunds (not in the export).

**Method note.** Raw tables audited (12 defect types logged and fixed); one-row-per-order fact table; every group comparison uses the appropriate test (Welch t on logs / Mann-Whitney / chi-square / Kruskal-Wallis / Spearman / OLS adjusted for region) **with an effect size and 95 % CI**. Results are associations unless stated; reviews cover 70 % of delivered orders.

---

#### Chiffres clés (French labels)

| Indicateur                                       | Valeur                                  |
| ------------------------------------------------ | --------------------------------------- |
| Volume d'affaires (GMV) 2025                     | 10,13 M\$ (+25,7 % vs 2024)             |
| Croissance sous-jacente désaisonnalisée          | +1,9 % par mois                         |
| Panier moyen                                     | 254 \$ (application = web)              |
| Livraisons à temps                               | 70,5 % (Montréal 84 % · Côte-Nord 31 %) |
| Note moyenne : à temps vs en retard              | 4,2★ vs 2,2★                            |
| Clients qui reviennent                           | 26,8 % des clients · 68 % du GMV        |
| Retour des clients BIENVENUE10 vs organiques     | 18,1 % vs 29,7 % (−11,5 pts)            |
| Risque d'annulation si approbation > 48 h        | ×8,5 (20,5 % vs 2,4 %)                  |
| Valeur perdue par annulations (2 ans)            | 694 k\$                                 |
| Livraison Laurier vs vendeur (ajusté par région) | −0,6 jour (plus rapide)                 |
| Part du GMV des 10 % meilleurs clients           | 46 %                                    |
| Vendeur S1121 (3,8 % du GMV) — retards S2-2025   | ≈ 100 %                                 |
