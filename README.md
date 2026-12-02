# Predicting-the-electricity-Day-Ahead-Market-for-Estonia
This is a basic Machine Learning project which contains the creation of a dataset with historical prices and weather forecasts and the use of XGBoost to predict prices 24 hours into the future. 

*Data*
  Weather: Open-Meteo Previous Runs API, used to obtain historical weather forecasts. (https://open-meteo.com/en/docs/previous-runs-api)
  Electricity prices: Ember’s European wholesale electricity price data. (https://ember-energy.org/data/european-wholesale-electricity-price-data/)

Both datasets were merged and cleaned in the “Creation” notebook. The final dataset covers 2024-01-19 17:00 to 2026-10-07 23:00 and contains 23,800 observations.

In the “Forecasting” notebook, XGBoost models were trained and tested to predict prices 24 hours ahead. 
The data is kept in chronological order. The latest 20% is held out as a final test set; three-fold time-series cross-validation is used on the earlier data to compare model configurations. The final models are trained on the earlier data and evaluated on the held-out test period.

I also tried L1 and L2 regularization to reduce overfitting, but they did not improve the results.

The XGBoost models performed similarly. Compared with the 24-hour lag baseline—which predicts each price using the price from 24 hours earlier—the standard XGBoost model had the lowest errors. Its RMSE was 12.5% lower (52.07 compared with 59.50 EUR/MWhe), and its MAE was 5.2% lower (39.62 compared with 41.80 EUR/MWhe).
