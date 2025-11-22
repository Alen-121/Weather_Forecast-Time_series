# Time Series Weather Forecasting 🌤️

A comprehensive time series analysis and forecasting project using NOAA Global Surface Summary dataset to predict temperature patterns in Kerala, India.

## 📋 Project Overview

This project implements and compares five different forecasting models to predict temperature using 77 years of historical weather data. The LSTM model achieved superior performance with **0.79°C RMSE** and **89% R² score**.

## 🎯 Objectives

- Extract and preprocess Kerala-specific weather data from large-scale NOAA dataset
- Perform exploratory data analysis on tropical climate patterns
- Implement multiple time series forecasting models
- Compare model performances and identify best approach
- Handle challenges specific to tropical weather forecasting

## 📊 Dataset

- **Source**: [NOAA Global Surface Summary of the Day](https://www.kaggle.com/datasets/noaa/noaa-global-surface-summary-of-the-day)
- **Size**: 6.6 GB (compressed), extracted ~1.2 lakh records for Kerala
- **Time Span**: 77 years of historical data
- **Features**: Temperature, Dew Point, Sea Level Pressure, Station Pressure, Visibility, Wind Speed

## 🛠️ Technologies Used

- **Python 3.x**
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Statistical Models**: statsmodels (ARIMA, Exponential Smoothing)
- **Machine Learning**: scikit-learn
- **Deep Learning**: TensorFlow, Keras
- **Time Series**: Prophet, SARIMAX

## 🚀 Models Implemented

1. **ARIMA** - AutoRegressive Integrated Moving Average
2. **RNN** - Recurrent Neural Network
3. **LSTM** - Long Short-Term Memory (Best Performance)
4. **Prophet** - Facebook's forecasting tool
5. **Exponential Smoothing** - Holt-Winters method

## 📈 Results

| Model | RMSE (°C) | MAE (°C) | MAPE (%) | R² Score |
|-------|-----------|----------|----------|----------|
| **LSTM** | **0.790** | **0.611** | **2.261** | **0.890** |
| RNN | 1.364 | 1.016 | 3.767 | 0.673 |
| Prophet | 2.683 | 2.114 | 8.012 | -0.264 |
| ARIMA | 3.842 | 3.300 | 11.983 | -6.051 |
| Exp. Smoothing | 4.972 | 4.445 | 16.599 | -10.808 |

## 🔍 Key Insights

- **Deep learning superiority**: LSTM outperformed classical methods by 79.4%
- **Tropical climate challenges**: Weak seasonality (3°C amplitude) made classical methods struggle
- **Long-term trends**: Identified gradual warming pattern over 77 years
- **Feature importance**: Sea Level Pressure showed highest correlation (0.249) with temperature
- **Noise handling**: LSTM's architecture effectively managed high noise in tropical data






. Download dataset from [Kaggle](https://www.kaggle.com/datasets/noaa/noaa-global-surface-summary-of-the-day)

## 💻 Usage

```python
# Import necessary functions
from src.models import arima_model, deep_learning_models, prophet_model
from src.preprocessing import preprocess_data

# Load and preprocess data
df = preprocess_data('data/raw/kerala_weather.csv')

# Train LSTM model
lstm_results = deep_learning_models(df, model_type='LSTM')

# View predictions
print(lstm_results['metrics'])
```

## 🎓 Key Challenges Overcome

1. **Data extraction**: Successfully filtered Kerala data from 6.6GB dataset using metadata
2. **Mixed data types**: Handled object types, special characters, and format inconsistencies
3. **Missing values**: Applied backward fill to preserve time series continuity
4. **Weak seasonality**: Developed approach for tropical climate's subtle patterns
5. **Outlier handling**: Preserved extreme values representing real weather events

## 📊 Visualizations

The project includes:
- Rolling mean and standard deviation plots
- Seasonal decomposition
- ACF/PACF plots for stationarity analysis
- Monthly and yearly temperature trends
- Model prediction comparisons
- Performance metric dashboards

## 🔮 Future Enhancements

- [ ] Implement ensemble methods combining LSTM and Prophet
- [ ] Add transformer-based attention mechanisms
- [ ] Extend to multi-step forecasting
- [ ] Include spatial modeling with neighboring regions
- [ ] Deploy as real-time prediction API
- [ ] Add extreme weather event detection

