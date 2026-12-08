# Energy Forecast Accuracy: Comparing Three Forecasting Methods

![Energy forecast report](energy-forecast-accuracy.png)

Full report: [energy_report.pdf](energy_report.pdf)

## The question
Which simple forecasting method predicts UK monthly energy consumption most accurately, and by how much?

## The data
Monthly UK inland energy consumption (primary fuel input basis) from the Department for Energy Security and Net Zero's Energy Trends, Table ET 1.2, from January 1995 to August 2026, in million tonnes of oil equivalent (Mtoe). I forecast the unadjusted monthly total and measured accuracy on the most recent 65 months (May 2021 to Aug 2026).

## My process
1. Loaded the data into Databricks and used the SQL editor to prepare it.
2. Generated forecasts for three methods in SQL: 3-month moving average, seasonal naive and seasonal trend.
3. Imported the results into Power BI Desktop and cleaned the data.
4. Wrote DAX measures for MAE, RMSE, MAPE and the best-method cards.
5. Built the report with KPI cards, a method comparison chart, a summary table, and small-multiple line charts of actual vs forecast and forecast error over time, controlled by a date slicer.

## What I found
- Both seasonal methods beat the 3-month moving average by a wide margin. Over the last 65 months, MAPE was 3.85% for seasonal trend and 3.97% for seasonal naive, against 12.39% for the moving average.
- Seasonal trend was best on every metric, but its lead over seasonal naive is small.
- Over the full history, seasonal trend's MAPE was 4.82% against 12.91% for the moving average.

## Why it matters
Forecast error in energy feeds into buying and pricing decisions. Handling seasonality cuts error sharply, and a simple benchmark like seasonal naive shows whether a more complex model is worth the effort.

## Tools
Databricks SQL, Power BI Desktop (data cleaning, DAX, visuals).

## Next steps
Test on more series, extend the forecast horizon, and compare against a model such as ETS or ARIMA.

## Source
Department for Energy Security and Net Zero (DESNZ), Energy Trends: UK total energy, Table ET 1.2 (Inland energy consumption: primary fuel input basis, monthly), downloaded November 2026. Contains public sector information licensed under the Open Government Licence v3.0.
