# Credit Card Default Prediction

## Project Overview

For this project, I wanted to see if machine learning could be used to predict whether a credit card customer is likely to default on their payment next month.

I used the Default of Credit Card Clients dataset from the UCI Machine Learning Repository. The dataset has 30,000 customer records and includes information such as credit limit, age, repayment history, bill amounts, and previous payment amounts.

I first explored the dataset to better understand the customers and the relationship between different features and default status. After preprocessing the data, I trained and compared two machine learning models: Logistic Regression and Random Forest.

## Models Used

I used two models for this project:

- Logistic Regression
- Random Forest

I chose Logistic Regression because it provides a good baseline for a binary classification problem like default vs. no default. I also used Random Forest because it can capture more complicated relationships between the different customer features.

## Results

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.8077 | 0.6868 | 0.2396 | 0.3553 | 0.7076 |
| Random Forest | 0.8123 | 0.6310 | 0.3647 | 0.4623 | 0.7545 |

Both models had an accuracy of around 81%, but looking only at accuracy would not tell the full story. Only about 22% of the customers in the dataset actually defaulted, so I also compared precision, recall, F1 score, and ROC-AUC.

Random Forest performed better in recall, F1 score, and ROC-AUC. Its recall was 0.3647 compared with 0.2396 for Logistic Regression, meaning that it was able to identify more of the customers who actually defaulted.

I also looked at the feature importance from the Random Forest model. PAY_0, which represents the most recent repayment status, was the most important feature in the model. Age, credit limit, bill amounts, and previous payment amounts were also among the important features.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Dataset

Default of Credit Card Clients dataset from the UCI Machine Learning Repository.

## Author

Mujtaba Ali Khan
