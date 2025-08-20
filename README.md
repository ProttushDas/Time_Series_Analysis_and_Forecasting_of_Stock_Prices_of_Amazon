The R script `Code.R` performs a time series analysis and forecasting on **Amazon (AMZN)** stock data. It specifically analyzes the close price of AMZN stock from January 1, 2015, to January 1, 2019, by using an **ARIMA model** to forecast future returns. The script cleans the data, transforms it to achieve stationarity, and then evaluates the forecasting model's accuracy.

***

### Data Retrieval and Preparation
The script starts by pulling historical stock data for AMZN from **Yahoo Finance** using the `quantmod` package. It sets the start date to **'2015-01-01'** and the end date to **'2019-01-01'**. The script then extracts the closing price, which is in the fourth column, and removes any missing values.

***

### Data Transformation and Stationarity Testing
To stabilize the variance and mean of the time series data, the script applies two transformations: **logarithmic returns** and **square root values**. It then calculates the first difference of both transformed series. These transformations are crucial for achieving stationarity, which is a key assumption for many time series models.

The script uses the **Augmented Dickey-Fuller (ADF) test** to check for stationarity in the transformed data. The ADF test results are printed for the raw log prices, raw square root prices, differenced log prices, and differenced square root prices. Differencing the series helps to make them stationary, a condition required for the ARIMA model.

The script also generates **Autocorrelation Function (ACF)** and **Partial Autocorrelation Function (PACF)** plots for the differenced log and differenced square root data to help identify the appropriate orders for the ARIMA model.

***

### ARIMA Model and Forecasting
The script builds an **ARIMA(2, 0, 2)** model using the `arima()` function from the `forecast` package. It uses the **differenced logarithmic prices** for this model. The model is trained on a rolling window of the data.

A loop is used to iterate through the data, fitting the ARIMA model on a training subset and then forecasting the value for the next time step. The script then compares the forecasted return with the actual return for that period.

***

### Model Evaluation
The script calculates the **accuracy percentage** by comparing the sign of the forecasted returns with the sign of the actual returns. If the signs match, it indicates the model correctly predicted the direction of the price movement. The comparison and the final accuracy percentage are printed to the console.
