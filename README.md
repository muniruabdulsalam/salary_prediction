# Salary Estimation using Linear Regression
This repository contains a simple machine learning project designed to predict a professional's salary based on their years of experience. The analysis and implementation are executed within a Jupyter notebook.

# Table of Contents
- Project Overview
- Dataset Description
- Methodology
- Results and Evaluation
- How to Run
## Project Overview
The goal of this project is to model the linear relationship between the number of years of work experience and an individual's salary using a Simple Linear Regression model. This model can serve as a baseline for HR departments or job-seeking individuals to estimate competitive salary bands.

### Dataset Description
The dataset used is named exp_salary.xlsx. It consists of two main features:

### YearsExperience: Numerical variable representing the years of experience of an individual.
### Salary: Numerical target variable representing the corresponding annual salary.
## Methodology
### Data Loading & Preprocessing: Loading data from an Excel spreadsheet using pandas.
### Exploratory Data Analysis (EDA):
- Visualizing data distribution using scatter plots.
- Analyzing attribute distributions using histograms.
### Model Training:
- Splitting the dataset into Training (80%) and Testing (20%) subsets using train_test_split.
- Initializing and training a Scikit-Learn LinearRegression model.
### Visualization:
- Plotting the regression line against the training data to evaluate model alignment.
- Evaluation: Assessing predictions on test data using standard regression metrics: Mean Squared Error (MSE), Mean Absolute Error (MAE), and Coefficient of Determination (R2 score).

# Results and Evaluation
The regression line equation determined by the model is:

- Salary=4686.87×YearsExperience+32846.93

## Model Performance Metrics on Test Set:
- Mean Squared Error (MSE): 17,948,864.57
- Mean Absolute Error (MAE): 3,017.17
- R2 Score: 0.96 (The model explains approximately 96% of the variance in the testing set).
