Energy Consumption Time Series Forecasting


Objective:


Forecast short-term household energy usage using historical time-based patterns and compare the performance of multiple models.

Dataset:


Household Power Consumption Dataset – contains household electricity usage data with columns such as:


Date, Time


Global_active_power, Global_reactive_power


Voltage, Global_intensity


Sub_metering_1, Sub_metering_2, Sub_metering_3


Steps:


Data Loading & Preprocessing


Load CSV using latin1 encoding.


Combine Date and Time into a single datetime column.


Set datetime as index and convert energy usage column (Global_active_power) to numeric.


Resample to hourly frequency and interpolate missing values.


Feature Engineering


Extract time-based features: hour, day of week, month, and weekend flag.


Create lag features for previous 1 hour and 24 hours.


Train/Test Split


Use 80% of data for training and 20% for testing.


Model Training:


Prophet: Forecast energy usage with daily and yearly seasonality.

XGBoost: Use time-based and lag features for supervised learning.

Prediction:


Generate forecasts for test set from Prophet and XGBoost models.

Evaluation:


Evaluate models using Mean Squared Error (MSE) and Mean Absolute Error (MAE).


Visualization:


Plot actual vs forecasted energy consumption for comparison.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e3bd97f9-7ab3-4d4c-bf5e-4e8acff5441e" />


Notes

ARIMA model can be included but is optional.

Prophet’s hourly frequency uses lowercase 'h' to avoid warnings.

Ensure proper datetime index for all time series models.
