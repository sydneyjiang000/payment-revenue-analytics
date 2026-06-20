# Payment & Revenue Health — Subscription Analytics

End-to-end analysis of a B2C SaaS subscription business's Stripe payment data: diagnosing failed payments, quantifying recoverable revenue, and surfacing a pricing-driven cost-leakage insight.

> **Note on data:** All figures are de-identified and shown as percentages / shares — no absolute revenue, customer counts, or PII are exposed.

## 🔑 Key findings

- **The headline 40% payment-failure rate is misleading.** Counting raw attempts inflates it because Stripe auto-retries; collapsing retries to the **invoice** level gives a **true failure rate of ~10%**.
- **~37% of at-risk revenue is recoverable** — it fails for temporary reasons (insufficient funds, etc.) that better dunning / retry timing can win back. The rest are hard declines (risk blocks, generic declines).
- **Monthly billing leaks ~8.3% to Stripe fees vs ~4.6% for annual.** Small ~$7 charges get crushed by the fixed per-transaction fee → **shifting customers to annual billing cuts fee drag and reduces involuntary-churn exposure.**

## 📊 Live dashboard

[**▶ View the interactive dashboard on Tableau Public**](https://public.tableau.com/app/profile/sydney.jiang/viz/PaymentRevenueHealthAnalysis/PaymentRevenueHealth?publish=yes)

## 🧠 Approach

1. **Profiled** the raw Stripe payments export — status mix, decline reasons, date coverage.
2. **Defined the unit of analysis** (the key move): switching from *payment attempts* to *invoices* by deduping retries, which corrects the inflated failure rate.
3. **Categorized** each uncollected invoice's decline reason into *recoverable* vs *hard* to size the recovery opportunity.
4. **Joined** payments with subscription data to break revenue and fees down by billing interval (monthly vs annual).
5. **Visualized** in Tableau and packaged the analysis reproducibly in Python.

## 💡 Recommendations

- Target the recoverable ~37% with smarter dunning (retry timing around paydays, card-update prompts) rather than more blind retries — failed invoices already average ~5 attempts.
- Investigate the large *generic decline* bucket: likely a systemic issuer / region / card-type pattern, not random noise.
- Incentivize annual billing to cut Stripe fee leakage and reduce involuntary churn.

## 🛠 Tools & contents

- **Python** (pandas, matplotlib) — `payment_failure_analysis.ipynb`, the reproducible analysis
- **Tableau Public** — interactive dashboard (linked above)
- Aggregated, de-identified data only

---
*Portfolio project. All figures de-identified and shown as percentages.*
