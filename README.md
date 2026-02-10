# task-1
AI & ML Internship – Task 1
Data Cleaning & Missing Value Handling
1. Introduction

Real-world datasets often contain missing, incomplete, or inconsistent data.
Data cleaning is a crucial preprocessing step that improves data quality and ensures accurate machine learning results.

This task focuses on identifying missing values, handling them appropriately, and validating the cleaned dataset.

2. Tools Used

Python

Pandas

NumPy

3. Dataset

House Prices Dataset

Medical Appointment No Shows Dataset

Both datasets contain missing values that must be handled before modeling.

4. Why Missing Data Is a Problem

Missing data can:

Reduce model accuracy

Bias predictions

Cause errors during training

Hence, it must be handled carefully.

5. Identifying Missing Values

Missing values are identified using:

isnull()

isnull().sum()

This helps understand:

Which columns have missing values

How many values are missing

6. Visualizing Missing Data

Simple bar charts are used to visualize missing data patterns.

Purpose:

Quickly identify columns with high missing values

Decide appropriate handling strategy

7. Handling Missing Values

Different strategies are used based on data type:

a) Numerical Columns

Mean Imputation → when data is normally distributed

Median Imputation → when data has outliers

b) Categorical Columns

Mode Imputation → replaces missing values with the most frequent category

8. Removing Columns

Columns with extremely high missing values are removed

Reason: Too much missing data reduces usefulness of the column

9. Dataset Validation

After cleaning:

Missing values are rechecked

Dataset shape is verified

Data consistency is ensured

10. Before vs After Comparison

Dataset size before cleaning

Dataset size after cleaning

Improvement in data quality is discussed

11. Deliverables

Cleaned dataset file

Notebook showing all cleaning steps

12. Final Outcome

Learned practical data preprocessing

Understood different imputation techniques

Improved dataset quality for ML models
