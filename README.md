Medical Insurance Charges Prediction — Multiple Linear Regression

Objective:
An insurance company wants to estimate medical insurance charges for customers based on personal and health-related information. This project builds a Multiple Linear Regression model to predict insurance charges using customer attributes such as age, sex, BMI, number of children, smoking status, and region.

Dataset Information:
Source: Kaggle - Medical Cost Personal Datasets
Samples: 1,338 records
Features: 7 columns
Target Variable: charges (Individual medical costs billed by health insurance)

Libraries Used:
pandas
numpy
matplotlib
scikit-learn (train_test_split, LinearRegression, evaluation metrics)

Results:
Feature     Coefficient
age         256.8564
sex         -131.3145
bmi         339.1935
children    475.5005
smoker     23848.5345
region      -353.6249
Intercept   -11938.5394

Metric	                    Value
Mean Absolute Error (MAE)  	$4,182.09
Mean Squared Error (MSE)	  $33,580,951.15
Root Mean Squared Error     (RMSE)	$5,794.04
R² Score	                  0.7835

observations:
1.The R² score of 0.7835 indicates the model explains approximately 78.35% of the variance in insurance charges, demonstrating good predictive capability.
2.BMI (coef: 339.19): Higher BMI leads to increased charges and Age (coef: 256.86): Older individuals tend to have higher medical costs
3.Children (coef: 475.50): More dependents slightly increase charges
4.smoker has the highest coefficient (23,848.53), indicating smoking status is the most significant predictor of insurance costs. Smokers pay substantially higher premiums compared to non-smokers.
5.Linear Regression assumes linearity, which may not capture complex interactions (e.g., smoking × age, BMI × age)

Conclusion:
This Multiple Linear Regression model successfully predicts medical insurance charges with an R² score of 0.7835, explaining 78.35% of the variance in the data. The analysis reveals that the 'smoker' feature has the most significant positive coefficient, confirming that smokers pay substantially higher insurance premiums. Age and BMI also show positive correlations with charges, indicating that older individuals and those with higher body mass indices tend to incur higher medical costs. The number of children and region have comparatively smaller effects.



