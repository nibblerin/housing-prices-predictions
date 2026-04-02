Housing Price Prediction: Analysis & Modeling
Goal: Predict house prices.

Key Technical Highlights:
EDA: Analyzed target distribution with Q-Q plots and identified skewness. Used heatmaps to study multicollinearity between numerical and encoded categorical features.
Pipelines: Built Scikit-Learn Pipelines to automate scaling, encoding, and power transformations.
Target Engineering: Applied Log-Transformation to stabilize residual variance and improve linear model performance.

Statistical Testing: Performed the White's Test to statistically confirm the presence of homoscedasticity after transformations.
Model Tuning: Optimized Ridge, Lasso, and RandomForest using 5-fold cross-validation (GridSearchCV).
