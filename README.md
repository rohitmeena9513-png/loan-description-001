# Loan Status Prediction

This project focuses on building a machine learning model to predict the approval status of a loan based on various applicant features such as income, education, credit history, and marital status.

## Table of Contents

* [About the Project](https://www.google.com/search?q=%23about-the-project)
* [Dataset Description](https://www.google.com/search?q=%23dataset-description)
* [Dependencies](https://www.google.com/search?q=%23dependencies)
* [Project Workflow](https://www.google.com/search?q=%23project-workflow)
* [Model Performance](https://www.google.com/search?q=%23model-performance)

## About the Project

The primary goal of this project is to automate the loan eligibility process based on customer details provided in real-time. By utilizing a Support Vector Machine (SVM) model, the system predicts whether a loan will be approved (**Y**) or rejected (**N**).

## Dataset Description

The dataset consists of **614 records** and **13 columns**. Key features include:

* **Loan_ID**: Unique identifier for the loan.
* **Gender**: Male/Female.
* **Married**: Applicant's marital status.
* **Dependents**: Number of dependents (0, 1, 2, 4).
* **Education**: Applicant's education level (Graduate/Undergraduate).
* **Self_Employed**: Whether the applicant is self-employed.
* **ApplicantIncome**: Income of the applicant.
* **CoapplicantIncome**: Income of the co-applicant.
* **LoanAmount**: Loan amount requested.
* **Loan_Amount_Term**: Term of the loan in months.
* **Credit_History**: Credit history meets guidelines (1.0/0.0).
* **Property_Area**: Urban/Semi-Urban/Rural.
* **Loan_Status (Target)**: Loan approval status (Y/N).

## Dependencies

The following Python libraries are required for this project:

* `numpy`
* `pandas`
* `seaborn`
* `scikit-learn`

## Project Workflow

1. **Data Collection & Processing**: Loading the data into a Pandas DataFrame and checking for missing values.
2. **Data Cleaning**: Dropping rows with missing values and performing label encoding for categorical variables (e.g., converting 'N' to 0 and 'Y' to 1 for `Loan_Status`).
3. **Exploratory Data Analysis (EDA)**: Visualizing the relationship between features (like Education) and the loan status using Seaborn.
4. **Train-Test Split**: Splitting the processed data into training and testing sets.
5. **Model Training**: Using a Support Vector Machine (SVM) classifier with a linear kernel to train on the data.
6. **Evaluation**: Calculating the accuracy score for both training and testing datasets.

## Model Performance

The model achieved the following accuracy results:

* **Accuracy on Training Data**: ~79.86%
* **Accuracy on Test Data**: ~83.33%
