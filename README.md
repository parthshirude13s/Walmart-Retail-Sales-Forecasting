🛒 Walmart Retail Sales Forecasting & Exploratory Data Analysis (EDA)

An end-to-end Data Science and Time-Series Forecasting project analyzing historical weekly sales across 45 Walmart retail outlets. This project uncovers key macroeconomic and seasonal sales drivers through statistical Exploratory Data Analysis (EDA) and builds a 52-week Seasonal ARIMA (SARIMAX) model to forecast future 12-week demand for proactive inventory management.

📌 Problem Statement

Retail chains with multiple regional outlets face significant challenges in aligning inventory levels with fluctuating customer demand. The objectives of this project are:
1. Perform data cleaning, outlier detection, and statistical EDA to understand how external factors (unemployment, CPI, temperature, fuel prices, and holidays) affect weekly store sales.
2. Build a predictive time-series model to forecast the next 12 weeks of weekly sales for each of the 45 stores.

🛠️ Tech Stack & Libraries

• Language: Python 3
• Data Manipulation: Pandas, NumPy
• Data Visualization: Matplotlib, Seaborn
• Time-Series Modeling: Statsmodels (SARIMAX, seasonal_decompose)
• Environment: Jupyter Notebook / Google Colab

📊 Dataset Overview (Walmart.csv)

The dataset contains 6,435 records across 8 features:
• Store: Store ID (1 to 45)
• Date: Week of sales
• Weekly_Sales: Total sales for the given store in that week
• Holiday_Flag: Binary flag indicating a holiday week (1 = Holiday, 0 = Non-Holiday)
• Temperature: Regional temperature on the day of sale (°F)
• Fuel_Price: Cost of fuel in the region
• CPI: Consumer Price Index
• Unemployment: Regional unemployment rate (%)

🔍 Key Insights from Exploratory Data Analysis (EDA)

• Strong Seasonality & Holiday Spikes: Weekly sales exhibit a clear annual seasonal cycle with major surges in November and December driven by Thanksgiving and Christmas shopping. Holiday weeks consistently outperform non-holiday weeks in average revenue.
• Store Performance Disparity: Store 20 emerged as the top-performing outlet historically, while Store 33 recorded the lowest cumulative sales, highlighting a substantial revenue gap across locations.
• Macroeconomic Impact (Unemployment & CPI): Regional unemployment rates show a negative correlation with weekly sales in specific outlets, whereas CPI variations affect stores differently based on regional purchasing power.
• Temperature Impact: Temperature showed minimal direct linear correlation with overall weekly sales across most outlets.

📈 Time-Series Forecasting (SARIMAX)

• Preprocessing: Standardized Date strings into chronological DatetimeIndex objects and verified data integrity (zero missing values and IQR outlier inspection).
• Decomposition: Separated time-series components into Trend, Seasonality (52-week cycle), and Residuals.
• Forecasting Pipeline: Trained a SARIMAX(1, 1, 1)x(1, 1, 0, 52) model to generate 12-week ahead sales forecasts for individual stores as well as an automated batch forecast across all 45 stores.

🚀 How to Run

1. Clone this repository:bash
git clone https://github.com
Use code with caution.
2. Install the required libraries:bash
pip install pandas numpy matplotlib seaborn statsmodels
Use code with caution.
3. Ensure Walmart.csv is in the root directory, then open and run walmart_updated.ipynb in Jupyter Notebook or Google Colab.

👤 Author

Parth Shirude
• LinkedIn
• GitHub
