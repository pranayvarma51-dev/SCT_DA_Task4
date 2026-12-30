# Task 04 — Business Insights Report (EDA)

## Project objective
Perform exploratory data analysis (EDA) on a marketing campaign dataset, clean the data, visualize the marketing funnel, compare channel performance using ROI, and recommend how budget should be allocated. This project intentionally does **not** build a machine-learning model.

## Dataset
- `data/marketing_campaigns_raw.csv` — raw practice dataset.
- `data/marketing_campaigns_cleaned.csv` — cleaned dataset with derived metrics.
- **Important:** This is a synthetic dataset created for this portfolio task, not real company data. Data-quality issues (duplicate campaign IDs, inconsistent channel labels, and missing values) are intentionally included to demonstrate cleaning.

## Tools
- Python
- pandas, NumPy
- Matplotlib
- Jupyter Notebook

## Repository structure
```text
Task_04_Business_Insights_Report_EDA/
├── data/
│   ├── marketing_campaigns_raw.csv
│   └── marketing_campaigns_cleaned.csv
├── outputs/
│   ├── business_insights_report.md
│   ├── channel_performance_summary.csv
│   ├── marketing_funnel.png
│   ├── monthly_spend_revenue.png
│   ├── roi_by_channel.png
│   └── spend_vs_revenue.png
├── Task_04_Business_Insights_EDA.ipynb
├── requirements.txt
└── README.md
```

## How to run
1. Clone/download this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `Task_04_Business_Insights_EDA.ipynb` in Jupyter Notebook or VS Code.
4. Run all cells from top to bottom.

## Analysis workflow
1. Load and inspect the raw data.
2. Identify missing values, duplicates and inconsistent labels.
3. Standardize data types and channel labels; remove duplicate IDs and rows missing essential fields.
4. Validate funnel metrics and calculate ROI, ROAS, CTR, conversion rate, CPC and CPA.
5. Compare channel-level performance and visualize the funnel, ROI and monthly trends.
6. Write recommendations based on measured channel performance.

## Metric definitions
- **ROI:** `(Revenue - Spend) / Spend`
- **ROAS:** `Revenue / Spend`
- **CTR:** `Clicks / Impressions`
- **Conversion rate:** `Conversions / Clicks`
- **CPC:** `Spend / Clicks`
- **CPA:** `Spend / Conversions`

## Key deliverables
- Executable Jupyter notebook
- Raw and cleaned datasets
- Channel-level performance summary
- Visualizations
- One-page business insights report

## Note
All results are illustrative because the dataset is synthetic. Do not present the numbers as actual business results.
