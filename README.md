# Customer Churn Analysis

## Project Overview

This project uses Machine Learning to predict whether a customer is likely to churn or continue using a company's services.

The project analyzes customer information such as tenure, monthly charges, total charges, contract type, internet service, payment method, and other customer attributes.

## Dataset

The project uses the Telco Customer Churn dataset.

The dataset contains customer information and a target variable called `Churn`.

* `0` = Customer did not churn
* `1` = Customer churned

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Logistic Regression
* Random Forest

## Machine Learning Workflow

1. Loaded the customer churn dataset.
2. Checked the dataset for missing values.
3. Converted `TotalCharges` into numeric format.
4. Removed missing records.
5. Converted the `Churn` target into numerical values.
6. Performed exploratory data analysis.
7. Encoded categorical variables using one-hot encoding.
8. Split the dataset into training and testing sets.
9. Scaled features for Logistic Regression.
10. Trained Logistic Regression and Random Forest models.
11. Evaluated the models using accuracy, precision, recall, and F1-score.
12. Created a confusion matrix.
13. Analyzed important features using Random Forest feature importance.

## Models Used

### Logistic Regression

Logistic Regression was used as a baseline classification model.

Results:

* Accuracy: approximately 75%
* Precision: approximately 64%
* Recall: approximately 55%
* F1 Score: approximately 59%

### Random Forest

Random Forest was used to capture more complex relationships between customer characteristics.

Results:

* Accuracy: 77.90%
* Precision: 60.13%
* Recall: 50.00%
* F1 Score: 54.60%

## Confusion Matrix

The Random Forest confusion matrix showed:

* True Negatives: 909
* False Positives: 124
* False Negatives: 187
* True Positives: 187

The model correctly identified many customers who did not churn, while some churned customers were incorrectly classified as non-churned.

## Important Features

The Random Forest model identified the following as important features:

1. TotalCharges
2. MonthlyCharges
3. tenure
4. InternetService_Fiber optic
5. Contract_Two year
6. PaymentMethod_Electronic check
7. Contract_One year
8. Partner_Yes
9. InternetService_No
10. SeniorCitizen

## Business Insights

* Customers with higher monthly charges may have a higher risk of churn.
* Customer tenure is an important factor in predicting churn.
* Contract type has an influence on customer retention.
* Internet service type can help identify customers who are more likely to churn.
* Businesses can use these predictions to identify customers who may need retention offers.

## Conclusion

The project successfully demonstrates how Machine Learning can be used for customer churn prediction.

The Random Forest model achieved approximately 77.90% accuracy, while Logistic Regression achieved approximately 75% accuracy.

The analysis can help businesses identify potentially at-risk customers and develop targeted retention strategies.

## How to Run

Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python customer_churn.py
```
