# # TASK 1:Customer Churn Prediction Model
Build a model to predict whether bank customers will churn

1. Dataset includes the following features:
   - Customer ID
   - Demographic features (age, gender, income, etc.)
   - Behavioral features (account balance, transaction frequency, etc.)
   - Customer service interaction records
   - Whether they churned (target variable)

2. Requirements:
   a) Perform exploratory data analysis to identify potential churn indicators
   b) Implement feature engineering, handling missing values and outliers
   c) Build and compare at least 3 different models
   d) Evaluate model performance and explain which features are most important for prediction
   e) Propose recommendations on how to apply the model to business decisions
   f) You can mock some data for testing

## ## Sample code framework:
import pandas as pd

import numpy as np

from sklearn.model_selection import train_test_split

from sklearn.preprocessing import StandardScaler

from sklearn.ensemble import RandomForestClassifier

from sklearn.metrics import classification_report, roc_auc_score

### ### Load and explore data
df = pd.read_csv('customer_data.csv')
### ### TODO: Complete data exploration and preprocessing

### ### Feature engineering
### ### TODO: Implement feature selection and engineering

### ### Model building and evaluation
### ### TODO: Implement multiple models and compare performance



### Feature importance analysis
### TODO: Analyze and visualize the most important predictors

