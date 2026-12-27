# Task 4: House Price Prediction

## Objective
To predict house SalePrice based on house features using Exploratory Data Analysis (EDA) and Machine Learning regression models.

## Dataset
- **File:** House_Price.csv
- **Rows:** 1,460
- **Columns:** 81
- **Target Column:** SalePrice
- The dataset contains house details like LotArea, OverallQual, YearBuilt, GrLivArea, GarageCars, Neighborhood, and many other features.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Data Cleaning
- Checked dataset information, data types, and columns
- Identified null values: PoolQC (1,453), MiscFeature (1,406), Alley (1,369), and Fence (1,179) had the highest missing values
- Checked SalePrice statistics:
    - Mean: 1,80,921
    - Median: 1,63,000
    - Minimum: 34,900
    - Maximum: 7,55,000
- Dropped the Id column
- Dropped columns with very high missing values: PoolQC, MiscFeature, Alley, Fence
- Dataset reduced to (1460, 76)
- Filled numerical column null values with median
- Filled categorical column null values with "None"
- Confirmed no null values remained

## Exploratory Data Analysis
- Plotted SalePrice Distribution using a Histplot
- Plotted Living Area vs SalePrice using a Scatter Plot
- Plotted Correlation Heatmap for numerical features
- Plotted Outliers in Living Area using a Box Plot

## Key Insights
- SalePrice distribution is right-skewed, most houses are priced between 1,00,000 and 2,50,000
- Bigger living area (GrLivArea) generally means higher SalePrice
- OverallQual, GrLivArea, GarageCars, and TotalBsmtSF are strongly correlated with SalePrice
- Few houses have very large living area, showing outliers in GrLivArea

## Machine Learning Models
- Converted categorical columns into numbers using One-Hot Encoding (248 columns after encoding)
- Input features (X): 247 columns, Target (y): SalePrice
- Split data into training (1,168 rows) and testing (292 rows)
- Applied feature scaling using StandardScaler
- Built and compared three regression models

| Model | MAE | RMSE | R2 Score |
| --- | --- | --- | --- |
| Linear Regression | 20,556 | 52,513 | 0.64 |
| Random Forest | 17,919 | 29,106 | 0.889 |
| Gradient Boosting | 17,782 | 28,563 | 0.894 |

## Feature Importance
- OverallQual: 0.521
- GrLivArea: 0.174
- GarageCars: 0.031
- TotalBsmtSF: 0.031
- 1stFlrSF: 0.029

- Plotted Top 10 Important Features using a Bar Plot
- Plotted Actual vs Predicted Price using a Scatter Plot

## Conclusion
- Gradient Boosting is the best model with R2 score 0.894
- Random Forest is second best with R2 score 0.889
- Linear Regression performed poorly with R2 score 0.64
- OverallQual is the most important feature for house price
- GrLivArea and TotalBsmtSF also strongly affect the price
- Better house quality and bigger living area means higher price

## Files
- `House_price.ipynb` - Complete analysis and model notebook
- `House_Price.csv` - Dataset
