# Medical Insurance Charges Prediction — Multiple Linear Regression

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
| MAE | 4181.19 |
| MSE | 33,596,915.85 |
| R² Score | 0.7836 |

**Observations:**
- The model explains about 78% of the variance in insurance charges
  (R² ≈ 0.78), indicating a reasonably strong fit for a linear model.
- `smoker` status has by far the largest effect on charges (coefficient ≈
  +23,651), confirming it is the dominant driver of cost.
- The actual vs. predicted scatter plot shows the model fits non-smokers
  fairly well but tends to underpredict charges for smokers with high BMI,
  suggesting a nonlinear relationship the linear model can't fully capture.

![Actual vs Predicted Charges](actual_vs_predicted.png)

## Conclusion
This project used Multiple Linear Regression to predict medical insurance
charges from customer attributes. The model achieved an R² score of about
0.78, meaning it captures most of the variance in charges but leaves some
unexplained. Smoking status emerged as the single strongest predictor, with
smokers incurring dramatically higher charges than non-smokers, followed by
BMI, age, and number of children. Sex and region had comparatively minor
effects. A key limitation of Linear Regression here is its assumption of a
linear, additive relationship between features and charges; in reality, the
interaction between smoking and BMI produces a sharp, non-linear jump in
cost that a linear model tends to underpredict. Non-linear models (e.g.,
polynomial regression, random forests, or gradient boosting) could likely
capture these interactions better and improve predictive accuracy.
