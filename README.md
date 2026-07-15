# Housing Price Prediction: Analysis & Modeling

## Goal
Develop a machine learning model to predict housing prices and analyze how feature transformations and different regression approaches affect predictive performance.

## Key Technical Highlights

### Exploratory Data Analysis (EDA)
- Analyzed the target variable distribution using Q-Q plots and identified significant skewness.
- Investigated relationships between numerical and encoded categorical features using correlation heatmaps.
- Examined multicollinearity to understand feature interactions and prepare data for linear models.

### Feature Engineering & Preprocessing
- Built Scikit-Learn Pipelines to automate preprocessing steps, including:
  - feature scaling,
  - categorical encoding,
  - power transformations.
- Applied log transformation and Yeo-Johnson transformation to improve feature distributions and stabilize model residuals.
- Found that Yeo-Johnson transformation provided a small but consistent improvement across all evaluated metrics:
  - R² increased by approximately 1%;
  - MSE and MAPE decreased by approximately 2%.
- Normalizing skewed features such as `area` improved the linear model fit beyond the effect of standard scaling alone.

### Model Development & Tuning
- Developed and evaluated multiple regression models:
  - Ridge Regression,
  - Lasso Regression,
  - Random Forest.
- Applied **Optuna** for hyperparameter optimization using the Tree-structured Parzen Estimator (TPE) algorithm.
- Conducted automated search over model parameters with multiple trials, selecting the configurations that maximized cross-validation performance.

### Statistical Diagnostics
- Performed White's Test and Breusch–Pagan Test to evaluate residual homoscedasticity.
- Both tests produced p-values above the 5% significance level, meaning there is insufficient statistical evidence of heteroscedasticity.
- The residual variance does not show systematic changes across different property price levels, supporting the reliability of the regression assumptions.

## Final Model Evaluation

The evaluation results showed that **Ridge Regression with Yeo-Johnson transformed features achieved the best overall performance** among all tested models.

Key findings:
- Ridge Regression with Yeo-Johnson transformed featuresn achieved the highest R² score and the lowest prediction errors.
- Standard Ridge and Lasso performed very similarly, indicating that additional sparsity introduced by Lasso did not provide a meaningful advantage for this dataset.
- Although Random Forest can capture complex nonlinear relationships, it did not outperform regularized linear models.
- The results suggest that housing prices in this dataset are largely explained by linear patterns after appropriate feature transformations.

Therefore, **Ridge Regression with Yeo-Johnson transformation was selected as the most practical final model**, providing:
- the best predictive performance,
- better interpretability,
- lower complexity compared with ensemble methods.
