# Revenue & Demand Intelligence — ML Forecasting

## What's here

| File | What it is |
|---|---|
| `forecasting_pipeline.py` | Standalone script — run it, get both CSVs out |
| `Revenue_Demand_Forecasting.ipynb` | Same pipeline as a notebook, cell-by-cell, with a chart — this is the one to put on GitHub |
| `olist_raw/` | The 5 raw Olist CSVs the pipeline needs as input |
| `requirements.txt` | Python packages needed |

## Run it

```bash
pip install -r requirements.txt
python forecasting_pipeline.py
```

or open `Revenue_Demand_Forecasting.ipynb` in Jupyter / VS Code and run all cells.

Both produce the same two output files:
- `olist_daily_demand.csv` — daily units sold + revenue per category
- `olist_forecast_results.csv` — actual vs. predicted for the 8-week test window (this is what feeds the Power BI dashboard — see the separate PowerBI zip)

## What the pipeline actually does

1. Loads and merges the raw Olist order/item/product files
2. Aggregates to a daily, gap-free demand time series for the 8 top-volume categories
3. Engineers features: day-of-week, month, linear trend, holiday-season flag, Black Friday window flag, 7/14-day lags, 7/28-day rolling means
4. Trains Linear Regression, Random Forest, and Gradient Boosting regressors
5. Evaluates all three against a naive seasonal baseline (last week, same weekday) on an 8-week holdout
6. Exports actual-vs-predicted results for the winning model (by MAE)

## Result

Random Forest beat the naive baseline by **26.5%** on MAE. Full model comparison table and findings are in the case study docx.
