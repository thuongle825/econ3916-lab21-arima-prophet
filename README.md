# econ3916-lab21-arima-prophet
# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective
I forecast monthly U.S. CPI with ARIMA and Prophet and compared how accurate each model was, both 24 months ahead and one month ahead.

## Methodology
- I pulled monthly U.S. CPI (CPIAUCSL, seasonally adjusted) from FRED, from January 1990 to July 2026, put it on a monthly grid, filled the one missing month (October 2025) by interpolation, and took logs.
- I plotted the ACF and PACF of the differenced log CPI to make my own guess of the ARIMA order before automatic selection.
- I held out the last 24 months as a test period and used auto_arima on the rest to choose the order with the lowest AIC.
- I checked the ARIMA residuals with the Ljung-Box test at lags 6, 12, 18 and 24.
- I fitted Prophet on the same training months and forecast the same 24 test months with both models.
- I scored both 24-month forecasts with the Mean Absolute Scaled Error (MASE), whose denominator is the one-month naive error on the training months.
- I wrote a function, expanding_mae(), that refits ARIMA before each of the 24 test months on all the months before it and forecasts one month ahead, and I compared its MAE with the naive forecast (last month's value) on the same months.

## Key Findings
- auto_arima chose ARIMA(0,1,2) with an intercept, with an AIC of -3821.21.
- The Ljung-Box p-values were 0.5803 at lag 6, 0.0034 at lag 12, 0.0013 at lag 18 and 0.0022 at lag 24. The model passes at lag 6 but fails from lag 12 on, so some autocorrelation is left in the residuals, mainly at lags 11 and 12. A next step would be to rerun auto_arima with a seasonal term.
- Over the 24-month test period, ARIMA had a MASE of 1.2564 and Prophet 1.9529, so ARIMA was more accurate. Both are above 1, but that is because a forecast 1 to 24 months ahead is being compared with a one-month naive error, not because the models lose to a random walk.
- In the expanding-window test, ARIMA refitted every month had an MAE of 0.00140 against 0.00283 for the naive forecast on the same months. When both forecast one month ahead, ARIMA's errors were about half the naive forecast's.
