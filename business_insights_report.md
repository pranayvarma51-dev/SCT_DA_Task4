# Business Insights Report — Marketing Campaign EDA

## Executive summary
This exploratory analysis reviews **1,760 cleaned campaign records** across five marketing channels. Total spend was **$649,362.99** and attributed revenue was **$4,624,642.32**, producing an overall ROI of **612.2%**. ROI is calculated as `(revenue - spend) / spend`; ROAS is `revenue / spend`.

## Channel performance
- **Highest ROI:** Email at **2681.8%** ROI (ROAS 27.82x).
- **Lowest ROI:** Display at **44.6%** ROI (ROAS 1.45x).
- Channels with positive ROI: Email, Affiliate, Paid Search, Social Media, Display.
- Channels with negative ROI: None.

## Funnel observations
Across the cleaned dataset, campaigns generated **24,838,580 impressions**, **575,013 clicks**, and **39,305 conversions**. The aggregate click-through rate was **2.31%** and click-to-conversion rate was **6.84%**.

## Budget recommendations
1. **Prioritize controlled budget tests in Email.** It leads the dataset on ROI; increase spend in measured increments and monitor marginal ROI rather than assuming performance will scale linearly.
2. **Review or reduce low-return spend in Display.** Audit audience targeting, creative, placement and landing-page quality before allocating additional budget.
3. **Protect funnel quality.** Compare CTR and conversion rate together: high clicks alone do not guarantee profitable conversions.
4. **Run an attribution and incrementality check.** Revenue is treated as attributed revenue in this dataset; validate attribution windows, refunds, and incremental lift before making major budget shifts.

## Data and limitations
The dataset bundled with this project is **synthetic and generated for portfolio/practice purposes**. It is not real company data. It contains deliberately introduced duplicate IDs, inconsistent channel labels and missing spend/revenue values so the cleaning workflow can be demonstrated. Results are illustrative, not evidence of actual market performance. No machine-learning model was built, in line with the task brief.
