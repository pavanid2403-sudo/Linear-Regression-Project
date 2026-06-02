# Linear Regression Project

## Objective
To implement Linear Regression using Scikit-learn.

## Tools Used
- Python
- Pandas
- Matplotlib
- Scikit-learn

## Steps
1. Import dataset
2. Split train and test data
3. Train Linear Regression model
4. Predict values
5. Evaluate model

## Evaluation Metrics
- MAE
- MSE
- R2 Score

## Output
Model predicts house prices based on area.

# Interview Questions & Answers
1. What assumptions does linear regression make?
Linear Regression assumptions:
Linear relationship
No multicollinearity
Homoscedasticity
Normal distribution of errors
Independent observations
2. How do you interpret coefficients?
Coefficient tells: Independent variable 1 unit increase ayithe dependent variable entha increase/decrease avuthundo.
Example: Coefficient = 120
Area 1 unit increase ayithe price 120 increase avuthundi.
3. What is R² score and its significance?
R² score model accuracy ni measure chestundi.
�
R² = 1 → perfect model
R² = 0 → poor model
Higher R² = better performance.
4. When would you prefer MSE over MAE?
MSE large errors ni ekkuva punish chestundi.
�
Large mistakes important ayinappudu MSE use chestam.
5. How do you detect multicollinearity?
Methods:
Correlation matrix
VIF (Variance Inflation Factor)
Variables madhya high correlation unte multicollinearity untundi.
6. Difference between simple and multiple regression?
Simple Linear Regression
One independent variable.
Multiple Linear Regression
Multiple independent variables.
�
7. Can linear regression be used for classification?
No.
Linear Regression continuous values predict chestundi.
Classification kosam Logistic Regression use chestaru.
8. What happens if regression assumptions are violated?
Predictions wrong avvachu
Accuracy thagguthundi
Model unreliable avuthundi
Coefficients incorrect avvachu