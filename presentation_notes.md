# Presentation Notes: Determinants of Housing Prices
## Quick Reference Guide for Q&A

---

## 1. Variable Examples: What Does 1.2 Represent?

### CRIM (Crime Rate)
- **Definition**: Per capita crime rate by town
- **What 1.2 means**: 1.2 crimes per person (or per 1,000 people, depending on scale) in that census tract
- **Example from dataset**: Row 22 has CRIM = 1.25179, MEDV = 13.6 (high crime, low value)
- **Interpretation**: A CRIM value of 1.2 indicates a high-crime area. With coefficient -0.1014, this predicts about $121 less in median home value compared to an area with CRIM = 0

### ZN (Residential Zoning)
- **Definition**: Proportion of residential land zoned for lots over 25,000 sq.ft.
- **What 1.2 means**: This variable is a proportion (0-100%), so 1.2 would mean 1.2% of land zoned for large lots
- **Example from dataset**: Most values are 0 or 18, 75, etc. (percentages)
- **Interpretation**: Higher ZN means more large-lot zoning, typically associated with higher property values

### INDUS (Non-retail Business)
- **Definition**: Proportion of non-retail business acres per town
- **What 1.2 means**: 1.2% of the town's acreage is non-retail business (industrial/commercial)
- **Example from dataset**: Values range from ~2% to 27%
- **Interpretation**: Higher industrial concentration often correlates with lower housing values due to pollution, noise, and aesthetics

### CHAS (Charles River)
- **Definition**: Dummy variable = 1 if tract bounds river, 0 otherwise
- **What 1.2 means**: This is binary (0 or 1), so 1.2 is not possible. Value of 1 means the tract borders the Charles River
- **Example from dataset**: Only 0 or 1 values
- **Interpretation**: CHAS = 1 means proximity to Charles River, which becomes significant (p=0.033) after removing outliers

### NOX (Nitric Oxide Concentration)
- **Definition**: Nitric oxides concentration in parts per 10 million
- **What 1.2 means**: 1.2 parts per 10 million of nitric oxide pollution
- **Example from dataset**: Values range from ~0.38 to 0.87 parts per 10 million
- **Interpretation**: Higher NOX indicates more pollution, negatively affecting housing prices (coefficient: -13.53)

### RM (Average Rooms)
- **Definition**: Average number of rooms per dwelling
- **What 1.2 means**: This would be unrealistic (too low). Realistic values are 3-9 rooms. A value of 6.2 means average of 6.2 rooms per dwelling
- **Example from dataset**: Values range from ~3.5 to 8.8 rooms
- **Interpretation**: More rooms = higher prices. Coefficient of 4.37 means each additional room increases median value by $4,370

### AGE (Pre-1940 Construction)
- **Definition**: Proportion of owner-occupied units built prior to 1940
- **What 1.2 means**: This is a proportion (0-100%), so 1.2% of units built before 1940
- **Example from dataset**: Values range from 2.9% to 100%
- **Interpretation**: Higher AGE means older housing stock, which may have lower values (coefficient: -0.03)

### DIS (Distance to Employment)
- **Definition**: Weighted distances to five Boston employment centers
- **What 1.2 means**: 1.2 weighted distance units to employment centers (closer = lower value)
- **Example from dataset**: Values range from ~1.1 to 12.1
- **Interpretation**: Closer to employment centers = higher prices (coefficient: -1.24, so negative means closer is better)

### RAD (Highway Accessibility)
- **Definition**: Index of accessibility to radial highways
- **What 1.2 means**: Index value of 1.2 (lower values indicate better highway access)
- **Example from dataset**: Values are integers: 1, 2, 3, 4, 5, 8, 24
- **Interpretation**: Better highway access (lower RAD) generally associated with higher values

### TAX (Property Tax Rate)
- **Definition**: Full-value property-tax rate per $10,000
- **What 1.2 means**: $1.20 tax per $10,000 of property value (very low). Realistic values are 187-711
- **Example from dataset**: Values range from 187 to 711
- **Interpretation**: Higher taxes reduce housing values (coefficient: -0.0146)

### PTRATIO (Pupil-Teacher Ratio)
- **Definition**: Pupil-teacher ratio by town
- **What 1.2 means**: 1.2 students per teacher (unrealistically low). Realistic values are 12-22
- **Example from dataset**: Values range from 12.6 to 22.0
- **Interpretation**: Lower ratios (better schools) = higher prices (coefficient: -0.77)

### B (African American Proportion)
- **Definition**: $1000(Bk - 0.63)^2$, where Bk is proportion of African Americans by town
- **What 1.2 means**: This is a transformed variable. B = 1.2 means $1,200 × (proportion - 0.63)^2
- **Example from dataset**: Values range from ~0.32 to 396.9
- **Interpretation**: Higher B values (when proportion differs from 63%) associated with higher prices (coefficient: +0.009)

### LSTAT (Lower Status Population)
- **Definition**: Percentage of lower status population
- **What 1.2 means**: 1.2% of population is lower status (very low). Realistic values are 1.9% to 37.9%
- **Example from dataset**: Values range from 1.98% to 37.97%
- **Interpretation**: Strongest negative predictor (standardized β = -0.54). Higher LSTAT = much lower prices

---

## 2. Breusch-Pagan Test: Why Error Variance, Not Residual Variance?

### The Key Distinction

**Errors (ε)**: The true, unobservable random disturbances in the population model:
$$Y_i = \beta_0 + \beta_1 X_{1i} + ... + \beta_k X_{ki} + \varepsilon_i$$

**Residuals (e)**: The observed differences between actual and predicted values:
$$e_i = Y_i - \hat{Y}_i = Y_i - (\hat{\beta}_0 + \hat{\beta}_1 X_{1i} + ... + \hat{\beta}_k X_{ki})$$

### Why Test Error Variance?

1. **Theoretical Foundation**: OLS assumes homoscedasticity of the **error terms** (ε), not residuals. The assumption is:
   $$Var(\varepsilon_i | X_i) = \sigma^2 \text{ (constant for all i)}$$

2. **Residuals are Estimates**: Residuals are sample estimates of errors. They have properties that differ from errors:
   - Residuals sum to zero: $\sum e_i = 0$
   - Residuals are correlated with each other
   - Residuals have smaller variance than errors

3. **What We're Testing**: The Breusch-Pagan test checks whether the **underlying error variance** depends on explanatory variables. We use residuals as proxies, but the test is designed to detect heteroscedasticity in the error process.

### Mathematical Explanation

The Breusch-Pagan test:
1. Regresses squared residuals on explanatory variables: $e_i^2 = \alpha_0 + \alpha_1 X_{1i} + ... + \alpha_k X_{ki} + u_i$
2. Tests $H_0: \alpha_1 = \alpha_2 = ... = \alpha_k = 0$ (homoscedasticity)
3. If we reject, it means error variance depends on X, violating OLS assumptions

**Why residuals?** Because we can't observe errors, but under the null hypothesis, residuals are good proxies for errors.

---

## 3. Key Definitions

### Autocorrelation

**Definition**: Correlation between error terms (or residuals) at different time periods or spatial locations.

**In this study**: We use Durbin-Watson test as a proxy for spatial autocorrelation by sorting data by DIS (distance to employment centers).

**Durbin-Watson Statistic**:
$$DW = \frac{\sum_{t=2}^{n}(e_t - e_{t-1})^2}{\sum_{t=1}^{n}e_t^2}$$

- **Range**: 0 to 4
- **DW ≈ 2**: No autocorrelation
- **DW < 1.5**: Positive autocorrelation (similar residuals cluster together)
- **DW > 2.5**: Negative autocorrelation (opposite-signed residuals cluster)

**Interpretation**: In our data sorted by DIS, DW = 1.402 suggests positive spatial autocorrelation - census tracts with similar distances to employment centers have similar prediction errors.

### Heteroskedasticity vs. Homoscedasticity

**Homoscedasticity** (assumed under OLS):
- Constant error variance: $Var(\varepsilon_i | X_i) = \sigma^2$ for all i
- Errors have same spread regardless of X values
- Required for efficient OLS estimates

**Heteroskedasticity** (violation):
- Non-constant error variance: $Var(\varepsilon_i | X_i) = \sigma_i^2$ (varies with i)
- Error spread changes with X values
- Example: Variance of housing prices might be larger for expensive areas

**Consequences**:
- OLS estimates remain unbiased but inefficient
- Standard errors are incorrect
- t-tests and confidence intervals are invalid

**Our Results**: Breusch-Pagan test suggests homoscedasticity (residuals scatter evenly around zero line).

### Multicollinearity

**Definition**: High correlation between two or more explanatory variables.

**Perfect Multicollinearity**:
- One variable is exact linear combination of others
- Example: $X_1 = 2X_2 + 3X_3$
- OLS cannot estimate coefficients (singular matrix)

**Imperfect Multicollinearity** (our case):
- High but not perfect correlation
- Example: TAX and RAD have correlation of 0.90
- OLS can estimate, but:
  - Standard errors are inflated
  - Coefficients are imprecise
  - Individual t-tests may show insignificance even if variables matter jointly

**Our Results**: High VIF values (PTRATIO: 94.37, RM: 91.79, NOX: 77.59) indicate multicollinearity, but we retain variables following Wooldridge (2016) because:
- Both TAX and RAD are theoretically relevant
- Both are statistically significant
- Dropping would introduce omitted variable bias

---

## 4. Test Calculations

### Variance Inflation Factor (VIF)

**Formula**:
$$VIF_j = \frac{1}{1 - R_j^2}$$

Where $R_j^2$ is the R-squared from regressing $X_j$ on all other explanatory variables.

**Interpretation**:
- **VIF = 1**: No multicollinearity (variable is uncorrelated with others)
- **1 < VIF < 5**: Low multicollinearity (acceptable)
- **5 ≤ VIF < 10**: Moderate multicollinearity (caution)
- **VIF ≥ 10**: High multicollinearity (problematic)

**Our Results**:
- PTRATIO: VIF = 94.37 (very high)
- RM: VIF = 91.79 (very high)
- CRIM: VIF = 2.01 (low, acceptable)

**What it means**: For PTRATIO, 94% of its variance is explained by other variables, making it hard to isolate its unique effect.

### Breusch-Pagan Test

**Steps**:
1. Run OLS regression: $Y = X\beta + \varepsilon$
2. Obtain residuals: $e_i = Y_i - \hat{Y}_i$
3. Square the residuals: $e_i^2$
4. Regress squared residuals on X: $e_i^2 = \alpha_0 + \alpha_1 X_{1i} + ... + \alpha_k X_{ki} + u_i$
5. Calculate test statistic: $LM = n \times R^2$ from step 4 (where $R^2$ is from squared residuals regression)
6. Under $H_0$ (homoscedasticity): $LM \sim \chi^2(k)$

**Test Statistics**:
- **Lagrange Multiplier (LM)**: $LM = n \times R^2$
- **F-statistic**: Alternative test using F-distribution

**Interpretation**:
- **H₀**: Error variance is constant (homoscedasticity)
- **H₁**: Error variance depends on X (heteroskedasticity)
- **Reject H₀ if p-value < 0.05**: Evidence of heteroskedasticity

**Our Results**: Test suggests homoscedasticity (visual inspection of residual plot confirms).

### Cook's Distance

**Formula**:
$$D_i = \frac{(e_i^*)^2}{k \times MSE} \times \frac{h_i}{(1-h_i)^2}$$

Where:
- $e_i^*$ = standardized residual for observation i
- $k$ = number of parameters (including intercept)
- $MSE$ = mean squared error
- $h_i$ = leverage (diagonal element of hat matrix H = X(X'X)⁻¹X')

**Threshold**:
- **Conservative**: $D_i > \frac{4}{n}$ (we used this)
- **Strict**: $D_i > 1$

**Interpretation**:
- Measures how much regression coefficients change when observation i is removed
- High Cook's D = observation has large influence on estimates
- Our threshold: $\frac{4}{382} = 0.0105$

**Our Results**: 27 observations (7.1%) had Cook's D > 0.0105, removed to improve model robustness.

**Impact of Removal**:
- R² increased: 0.801 → 0.850
- CHAS became significant: p = 0.255 → 0.033
- Sample size: 382 → 355 observations

### Kolmogorov-Smirnov Test

**What it tests**: Whether standardized residuals follow a standard normal distribution.

**Null Hypothesis (H₀)**: Residuals are normally distributed
**Alternative (H₁)**: Residuals are not normally distributed

**How it works**:
1. Standardize residuals: $e_i^* = \frac{e_i}{\sqrt{MSE}}$
2. Compare empirical CDF of standardized residuals to standard normal CDF
3. Test statistic: $D = \max|F_n(x) - \Phi(x)|$
   - $F_n(x)$ = empirical CDF of residuals
   - $\Phi(x)$ = standard normal CDF
4. Under H₀: D follows Kolmogorov distribution

**Interpretation**:
- **Small D, large p-value**: Fail to reject H₀, residuals appear normal
- **Large D, small p-value**: Reject H₀, residuals not normal

**Our Results**:
- **With outliers**: KS = 0.0631, p = 0.0026 → **Reject H₀** (not normal)
- **Without outliers**: KS = 0.0404, p = 0.2049 → **Fail to reject H₀** (normal)

**Why it matters**: Normal residuals are required for valid t-tests, F-tests, and confidence intervals in OLS inference.

---

## 5. Additional Quick Reference

### Model Specification

**Full Model**:
$$MEDV = \beta_0 + \beta_1 CRIM + \beta_2 ZN + \beta_3 INDUS + \beta_4 CHAS + \beta_5 NOX + \beta_6 RM + \beta_7 AGE + \beta_8 DIS + \beta_9 RAD + \beta_{10} TAX + \beta_{11} PTRATIO + \beta_{12} B + \beta_{13} LSTAT + \varepsilon$$

**Estimation Method**: Ordinary Least Squares (OLS)

**Final Sample**: 355 observations (after removing 27 outliers)

### Key Results Summary

**Model Fit**:
- R² = 0.850 (85% of variance explained)
- Adjusted R² = 0.840
- F-statistic: Highly significant

**Most Important Variables** (by standardized β):
1. **LSTAT** (-0.54): Strongest negative effect
2. **RM** (+0.35): Strongest positive effect
3. **DIS** (-0.22): Distance to employment
4. **PTRATIO** (-0.20): School quality
5. **NOX** (-0.16): Pollution
6. **CRIM** (-0.11): Crime rate

**Statistically Significant Variables** (p < 0.05):
- CRIM, ZN, NOX, RM, AGE, DIS, RAD, TAX, PTRATIO, LSTAT, CHAS (after outlier removal)

### Interpretation of Coefficients

**Unstandardized Coefficients** (from final model):
- **CRIM = -0.10**: Each 1-unit increase in crime rate decreases median value by $100
- **RM = 4.37**: Each additional room increases median value by $4,370
- **LSTAT = -0.50**: Each 1% increase in lower status population decreases value by $500

**Standardized Coefficients** (β):
- Allow comparison across variables with different scales
- **LSTAT β = -0.54**: One standard deviation increase in LSTAT decreases MEDV by 0.54 standard deviations
- **RM β = +0.35**: One standard deviation increase in RM increases MEDV by 0.35 standard deviations

### Common Questions About Methodology

**Q: Why did you remove outliers?**
A: 27 observations had high Cook's Distance (> 4/n), meaning they disproportionately influenced coefficient estimates. Removing them improved model fit (R²: 0.801 → 0.850) and made CHAS statistically significant.

**Q: Why keep variables with high VIF?**
A: Following Wooldridge (2016), we retain theoretically relevant and statistically significant variables (TAX, RAD) even with high multicollinearity. Dropping them would introduce omitted variable bias, which is worse than inflated standard errors.

**Q: Why use standardized coefficients?**
A: They allow comparison of relative importance across variables measured in different units (e.g., crime rate vs. number of rooms vs. percentages).

**Q: What about spatial autocorrelation?**
A: We used Durbin-Watson test as a proxy by sorting data by DIS. DW = 1.402 suggests some positive spatial autocorrelation, but without spatial identifiers, we cannot perform formal spatial tests like Moran's I.

**Q: Why is the data from 1978?**
A: This is the classic Boston Housing Dataset from Harrison & Rubinfeld (1978). While dated, it's widely used in econometrics education and allows comparison with existing literature.

**Q: What are the limitations?**
A: 
- Data from 1978 (market dynamics changed)
- No spatial identifiers for formal spatial tests
- Cross-sectional data only (no time dimension)
- Focus on relationships, not prediction

**Q: How do you interpret the residual plot?**
A: Residuals should scatter randomly around zero with constant variance. Our plot shows roughly homoscedastic residuals (no funnel shape), with some outliers beyond ±2σ bounds.

**Q: What does "lower status population" mean?**
A: LSTAT represents the percentage of population classified as lower socioeconomic status, likely based on income, education, and occupation characteristics in the 1970s census data.

---

## Quick Formula Reference

**VIF**: $VIF_j = \frac{1}{1 - R_j^2}$

**Cook's Distance**: $D_i = \frac{(e_i^*)^2}{k \times MSE} \times \frac{h_i}{(1-h_i)^2}$

**Durbin-Watson**: $DW = \frac{\sum_{t=2}^{n}(e_t - e_{t-1})^2}{\sum_{t=1}^{n}e_t^2}$

**Standardized Residual**: $e_i^* = \frac{e_i}{\sqrt{MSE}}$

**Standardized Coefficient**: $\beta_{std} = \beta \times \frac{\sigma_X}{\sigma_Y}$

---

*Last updated: January 2026*
