# Determinants of Housing Prices: A Regression Analysis of Boston Real Estate

## Overview

This project provides a comprehensive econometric analysis of the factors influencing residential property values in the Boston metropolitan area. Using the classic Boston Housing Dataset (1978), the study employs Ordinary Least Squares (OLS) regression to quantify the impact of neighborhood characteristics, environmental factors, and property attributes on median home values.

The analysis focuses on robust model specification by addressing common econometric challenges such as multicollinearity, heteroscedasticity, and influential observations. The final model demonstrates how rigorous diagnostic testing and outlier management can reveal underlying relationships that are otherwise obscured in raw data.

## Key Features

*   **Econometric Modeling:** Implementation of multiple linear regression using the OLS method to estimate property value determinants.
*   **Diagnostic Testing:** Systematic evaluation of model assumptions including the Breusch-Pagan test for heteroscedasticity and the Kolmogorov-Smirnov test for residual normality.
*   **Outlier Analysis:** Identification and treatment of influential observations using Cook's Distance, leading to a more reliable and statistically significant model.
*   **Multicollinearity Management:** Assessment of Variance Inflation Factors (VIF) to ensure the stability of coefficient estimates.
*   **Automated Reporting:** Utilization of Quarto to generate a professional, publication-quality PDF report directly from the analysis code.

## Technologies Used

*   **Language:** Python 3.13+
*   **Data Analysis:** Pandas, NumPy, SciPy
*   **Statistical Modeling:** Statsmodels
*   **Visualization:** Matplotlib, Seaborn
*   **Dependency Management:** uv
*   **Reporting:** Quarto, LaTeX

## Dataset

The study utilizes the Boston Housing Dataset, originally compiled by Harrison and Rubinfeld (1978). The dataset contains 506 observations with 14 variables, including:

*   **Target Variable:** Median value of owner-occupied homes (MEDV).
*   **Neighborhood Factors:** Crime rate (CRIM), proportion of lower status population (LSTAT), and pupil-teacher ratio (PTRATIO).
*   **Property Attributes:** Average number of rooms (RM) and age of the structure (AGE).
*   **Environmental/Location Factors:** Nitric oxides concentration (NOX), proximity to the Charles River (CHAS), and distance to employment centers (DIS).

## Installation

This project uses `uv` for fast and reliable dependency management.

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/bech-project.git
   cd bech-project
   ```

2. Install dependencies using uv:
   ```bash
   uv sync
   ```

## Usage

### Running the Analysis
The core data cleaning and exploratory analysis can be found in the Jupyter notebook:
```bash
uv run jupyter notebook data_cleaning.ipynb
```

### Generating the Report
The final research paper is written in Quarto. To render the PDF report, ensure you have Quarto and a LaTeX distribution (like TeX Live or MiKTeX) installed, then run:
```bash
quarto render quarto_files/source.qmd --to pdf
```

## Results and Insights

The refined model, developed after removing 27 influential observations identified via Cook's Distance, yielded several significant findings:

*   **Primary Drivers:** The average number of rooms (RM) and the percentage of lower status population (LSTAT) are the most powerful predictors of housing prices.
*   **Location Amenities:** Proximity to the Charles River (CHAS) became a statistically significant positive determinant only after the removal of influential outliers, highlighting the importance of robust estimation.
*   **Environmental Impact:** Higher concentrations of nitric oxides (NOX) significantly decrease property values, confirming the market's sensitivity to air quality.
*   **Model Performance:** The final refined model achieved an Adjusted R-squared of 0.850, representing a substantial improvement over the initial baseline.

## Author

Georgios Karagiannidis
January 2026
