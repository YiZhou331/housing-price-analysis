# U.S. Housing Price Drivers
Exploratory Data Analysis and Regression Modeling

This project investigates how macroeconomic indicators influence housing prices in the United States.  
Using economic variables such as GDP, interest rates, and housing subsidies, the analysis explores relationships between economic conditions and housing price trends.

The project includes exploratory data analysis (EDA) and a machine learning regression model to evaluate whether macroeconomic indicators can help predict housing price movements.


## Project Structure

  housing-price-analysis：
  - housing_price_analysis.ipynb  # Main analysis notebook  
  - US_House_Price.csv            # Dataset used for analysis  
  - README.md                     # Project description  


## Dataset

The dataset contains multiple macroeconomic indicators related to the U.S. housing market, including:
- GDP
- Interest rate
- Housing subsidies

These variables are used to explore relationships between economic conditions and housing price dynamics.


## Methods

The project follows a typical data science workflow:

1. **Data Cleaning**
   - Inspect dataset structure
   - Check for missing values and inconsistencies

2. **Exploratory Data Analysis**
   - Visualize relationships between housing prices and economic indicators
   - Examine trends and correlations

3. **Machine Learning Model**
   - Train regression models to predict the housing price index
   - Models used:
     - Linear Regression
     - Ridge Regression

4. **Model Evaluation**
   - Evaluate predictions using:
     - MAE
     - RMSE
     - R²

5. **Model Interpretation**
   - Analyze feature coefficients
   - Visualize feature importance


## Key Findings

- GDP shows the strongest positive relationship with housing prices.
- Interest rates also demonstrate a measurable association with housing price movements.
- Housing subsidies show a weaker and negative relationship in this dataset.
- The regression model captures general price trends but underestimates rapid price growth in later periods.


## Limitations

This project uses a simple linear regression framework and a limited set of macroeconomic variables.  
Housing prices are influenced by many additional factors such as supply constraints, regional demand differences, and policy changes.

Future work could include:

- Adding lagged economic variables
- Using time-series forecasting models
- Testing more advanced machine learning models


## Tools

Python  
Pandas  
Matplotlib  
Seaborn  
Scikit-learn


## Author

Yi Zhou  
