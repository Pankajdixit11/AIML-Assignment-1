# Medical Insurance Cost Prediction using-Multiple Linear Regression

## Objective
An insurance company wants to estimate medical insurance charges for customers
based on personal and health-related information. This project builds a
Multiple Linear Regression model to predict insurance `charges` using
customer attributes such as age, sex, BMI, number of children, smoking status,
and region.

## Dataset Link
[Medical Cost Personal Datasets — Kaggle](https://www.kaggle.com/datasets/mirichoi0218/insurance)


## Libraries Used
- pandas
- numpy
- matplotlib
- scikit-learn (`train_test_split`, `LinearRegression`, evaluation metrics)

## Methodology
1. **Data Understanding** — Loaded the dataset with pandas, inspected the
   first five records, and identified numerical features (`age`, `bmi`,
   `children`), categorical features (`sex`, `smoker`, `region`), and the
   target variable (`charges`).
2. **Data Preprocessing** — Checked for missing values (none found), encoded
   categorical variables (`sex`, `smoker`, `region`) using one-hot encoding
   (`pd.get_dummies`, dropping the first category to avoid multicollinearity),
   and split the data into 80% training and 20% testing sets.
3. **Model Development** — Trained a Multiple Linear Regression model on the
   training set using age, sex, BMI, children, smoker, and region as
   predictors, and generated predictions on the test set.
4. **Model Evaluation** — Evaluated predictions using MAE, MSE, and R², and
   plotted actual vs. predicted charges to visualize model fit.

## Results
| Metric | Value |
|---|---|
| MAE | $4,182.09|
| MSE | 	$33,580,951.15 |
| R² Score | 0.7835 |

**Observations:**
- The model explains about 78% of the variance in insurance charges
  (R² ≈ 0.78), indicating a reasonably strong fit for a linear model.
- `smoker` status has by far the largest effect on charges (coefficient ≈
  +23,651), confirming it is the dominant driver of cost.
- The actual vs. predicted scatter plot shows the model fits non-smokers
  fairly well but tends to underpredict charges for smokers with high BMI,
  suggesting a nonlinear relationship the linear model can't fully capture.

![Actual vs Predicted Charges]([actual_vs_predicted.png](https://github.com/Pankajdixit11/AIML-Assignment-1/blob/114140c61d053062a05d81150f4f26356332fd30/Actual_vs_Predicted.png))

![Residual Plot]([actual_vs_predicted.png](https://github.com/Pankajdixit11/AIML-Assignment-1/blob/0ea156e88a346ac9defee6843d8beec2f1b05ffd/Residual%20Plot.png))

## Conclusion
This Multiple Linear Regression model successfully predicts medical insurance charges with an R² score of 0.7835, explaining 78.35% of the variance in the data. The analysis reveals that the 'smoker' feature has the most significant positive coefficient, confirming that smokers pay substantially higher insurance premiums. Age and BMI also show positive correlations with charges, indicating that older individuals and those with higher body mass indices tend to incur higher medical costs. The number of children and region have comparatively smaller effects.
