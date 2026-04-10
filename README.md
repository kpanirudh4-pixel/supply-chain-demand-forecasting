# Supply Chain Demand Forecasting

# Project Overview
This project focuses on forecasting retail demand using historical Walmart sales data. The goal is to analyze sales patterns and predict future demand to support inventory planning and business decision-making.

# Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib
- Statsmodels
- pmdarima

# Key Steps
- Data preprocessing and merging multiple datasets
- Exploratory Data Analysis (EDA)
- Time series modeling using ARIMA & SARIMA
- Model evaluation using MAE
- Future demand forecasting (2013)

# Results
- Initial model error: ~20%
- Improved model error: ~3%
- Achieved ~85% improvement using parameter tuning and seasonality modeling

# Key Insights
- Sales show strong seasonal patterns
- Demand increases significantly during holidays
- Store type impacts sales performance
- Forecasting helps in inventory and supply chain optimization

# Future Scope
- Incorporate external features (holidays, temperature)
- Use advanced models (Prophet, LSTM)
- Deploy as a dashboard for business use

# Dataset
Walmart Sales Dataset (Kaggle)
 Link: https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting/data
Note: Due to size limitations, the dataset is not included in this repository. Please download it from the above link and place the CSV files in the project directory before running the code.

# Conclusion
Developed a robust demand forecasting model that captures trend and seasonality, providing actionable insights for business decision-making.
