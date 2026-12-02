# Customer Lifetime Value with BG/NBD and Gamma-Gamma

Estimating how much each customer is worth over the next 1, 6 and 12 months,
using probabilistic models rather than a historical average.

**Data.** Online Retail II (UCI), the 2010-2011 sheet: transaction level sales
for a UK online retailer.

**Approach.**
1. Build a customer level summary: recency, frequency, tenure (T) and monetary
   value, with recency and tenure expressed in weeks as BG/NBD expects.
2. **BG/NBD** to model how many purchases each customer will make and how
   likely they are to still be active.
3. **Gamma-Gamma** to model the expected average spend per transaction,
   fitted only on customers with a positive monetary value.
4. Combine the two into expected value over 1, 6 and 12 month horizons.

**Why two models.** Purchase frequency and basket size behave differently, so
they are modelled separately and multiplied, instead of projecting past revenue
forward. The output ranks customers by expected future value, which is what a
CRM team needs to decide where to spend.

**Run it.** Put `online_retail_II.xlsx` in `data/` and open
`cltv_bgnbd_gamma_gamma.ipynb`. Requires pandas, numpy and lifetimes.
