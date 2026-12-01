# Retail Conversion Forecasting and SQL Analytics

This 2022 GIVA case study asks two questions. Where might the conversion rate finish in December, and what can a sales table tell us about repeat customers and products? The forecasting notebook and SQL exercise answer those questions independently.

## Conversion forecasting

The notebook reads a dated spreadsheet with an `Overall Conv` series, drops missing rows, and creates one-, two-, and three-day lag features. The original variable names say “month,” but the source has 112 consecutive daily observations from September 1 through December 21, 2021. After forming lags, the split contains 79 training days and 30 test days. It fits a scikit-learn random forest with 100 trees and keeps the last 30 usable rows for evaluation. The output plots predictions alongside observed conversion and calculates root mean squared error (RMSE).

The saved output and local rerun both round to **0.00520 RMSE** on the 0-to-1 conversion scale, or about **0.52 percentage points**. The print label says MSE, but the code takes the square root. The holdout uses observed lag values as they become available, so the result measures a rolling one-step prediction. A December closure forecast issued once at the start of the period needs a separate multi-step backtest with a fixed information cutoff. A last-observation baseline and rolling-origin validation would help establish whether the model adds value.

## Metrics and reporting

The forecast target is overall conversion rate. The source also tracks new, returning, net-new, and uninstall activity, uninstall rate, daily active users, unique page views, page-view conversion, add-to-cart counts and conversion, product-page adds to cart, and completed orders. The notebook uses past overall conversion as its only feature family. The Tableau storyboard shows the daily trend, moving average, and forecast charts. The Excel worksheet lists December 22 to 31 forecast values from 1.90% to 2.24% and records hypotheses about seasonality, marketing, mobile experience, and competitor activity for follow-up.

## Sales analysis in SQL

The SQL document sketches a transaction schema and queries for repeat purchases, top SKUs, purchase frequency, and customers above a spending threshold. It is a design exercise. In the draft, counting distinct phone numbers does not count repeat orders, and grouping by an entire comma-separated SKU field ranks combinations of items. A normalized order and line-item schema would let both queries count at the intended grain. The spend threshold is hard-coded in the example.

## Files and reproduction

| Artifact | What to inspect |
| --- | --- |
| [Forecast notebook](GIVA_TSF_Basanth_PR.ipynb) | Lag features, chronological holdout, fitted model, and saved output |
| [Forecasting workbook](GIVA%20Forecasting%20Solution-Basanth%20P%20R.xlsx) | Written responses and the conversion analysis worksheet |
| [SQL exercise](GIVA%20SQL%20Solution%20-Basanth%20PR.docx) | Schema and example business queries |
| [Tableau workbook](Time%20Series%20Forecasting%20of%20GIVA%20Customers.twbx) and [slides](Time%20Series%20Forecasting%20of%20GIVA%20Customers.pptx) | Charts and presentation |
| [Conversion trend](Trend%20of%20Conversion%20rate.png), [moving average](Conversion%20and%20Moving%20Avg%20Graphs.png), and [forecast chart](Forecasted%20Graph.png) | Rendered charts for quick review |

To rerun the model, use Jupyter with pandas, NumPy, openpyxl, Matplotlib, seaborn, and scikit-learn. The original `Excel_Sample_BA.xlsx` was removed from the default branch and is available in repository history. Use the original workbook if you have permission to access the data, then replace the Colab path with the local path. For a substitute dataset, use an ascending date series with `Date` and `Overall Conv` columns and enough observations for three lags, a training set, and the 30-row holdout.
