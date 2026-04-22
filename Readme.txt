## Task 2: Predict Future Stock Prices (Short-Term)

### Objective

The objective of this task was to build a predictive model using historical stock market data to estimate the next day’s closing price. This task focuses on applying regression techniques to real-world financial data.

### Dataset

Historical stock market data was retrieved using the "yfinance" Python library. The dataset included key financial attributes such as Open, High, Low, Close prices, and Volume for a selected stock.

### Approach

1. "Data Collection"

   * Stock data was fetched dynamically using the "yfinance" API.
   * A specific stock (e.g., Apple or Tesla) was selected for analysis.

2. "Data Preparation"

   * Relevant features including Open, High, Low, and Volume were selected as input variables.
   * The target variable was defined as the next day’s Close price.
   * Data was structured appropriately for supervised learning.

3. "Model Development"

   * Regression models such as "Linear Regression" and "Random Forest" were applied.
   * The dataset was split into training and testing sets to evaluate performance.

4. "Model Evaluation and Visualization"

   * Predictions were generated on the test dataset.
   * A comparison between actual and predicted closing prices was visualized using line plots.

5. "Tools and Libraries"

   * "pandas" for data manipulation
   * "yfinance" for data retrieval
   * "scikit-learn" for model building
   * "matplotlib" and "seaborn" for visualization

### Key Outcomes

* Successfully built a regression model to predict short-term stock prices
* Understood how financial time series data behaves
* Compared model predictions with actual values to evaluate performance
* Gained practical experience in working with real-world financial datasets

### Skills Developed

* Time series data handling
* Regression modeling techniques
* API-based data collection using yfinance
* Visualization of predicted vs actual values

---
