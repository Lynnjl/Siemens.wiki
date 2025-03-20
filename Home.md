# TASK 1:Customer Churn Prediction Model
Build a model to predict whether bank customers will churn

1. Dataset includes the following features:
   - Customer ID
   - Demographic features (age, gender, income, etc.)
   - Behavioral features (account balance, transaction frequency, etc.)
   - Customer service interaction records
   - Whether they churned (target variable)

2. Requirements:
   - Perform exploratory data analysis to identify potential churn indicators
   - Implement feature engineering, handling missing values and outliers
   - Build and compare at least 3 different models
   - Evaluate model performance and explain which features are most important for prediction
   - Propose recommendations on how to apply the model to business decisions
   - You can mock some data for testing

#### Sample code framework:
import pandas as pd

import numpy as np

from sklearn.model_selection import train_test_split

from sklearn.preprocessing import StandardScaler

from sklearn.ensemble import RandomForestClassifier

from sklearn.metrics import classification_report, roc_auc_score

#### Load and explore data
df = pd.read_csv('customer_data.csv')
#### TODO: Complete data exploration and preprocessing

#### Feature engineering
#### TODO: Implement feature selection and engineering

#### Model building and evaluation
#### TODO: Implement multiple models and compare performance
#### Feature importance analysis
#### TODO: Analyze and visualize the most important predictors


# Task2 Anomaly Detection System
Develop an anomaly detection system for industrial sensor data

1. Dataset contains:
   - Timestamps
   - Readings from 20 different sensors
   - Environmental conditions (temperature, humidity, etc.)
   - Historically labeled anomaly events (very few)

2. Requirements:
   - Implement unsupervised and semi-supervised anomaly detection methods
   - Consider temporal correlations in sensor data
   - Handle complex relationships between features
   - Design a method to explain why an event was flagged as anomalous
   - Optimize detection thresholds to balance precision and recall

#### Sample code framework:
import pandas as pd

import numpy as np

from sklearn.ensemble import IsolationForest

from sklearn.neighbors import LocalOutlierFactor

from sklearn.decomposition import PCA

from pyod.models.auto_encoder import AutoEncoder

#### Load data
data = pd.read_csv('sensor_readings.csv')

#### TODO: Implement data preprocessing and feature engineering

#### TODO: Implement and compare at least 3 different anomaly detection algorithms

#### TODO: Design and implement anomaly explanation functionality

#### TODO: Optimize detection thresholds

# Task 3 Build a Retrieval-Augmented Generation (RAG) system for customer support

1. Data:
   - Technical documentation library
   - Product manuals and FAQs
   - Historical customer queries and solutions
   
2. Requirements:
   - Implement efficient document indexing and retrieval mechanisms
   - Design optimal document chunking strategies
   - Implement vector embedding generation and storage
   - Generate coherent and accurate responses through an LLM
   - Add source citations and confidence assessments 
   - Use Streamlit or Gradio as the frontend, and implement streaming output

# Task 4 Multimodal Sentiment Analysis System
Build a multimodal sentiment analysis system integrating text, audio, and images

1. Data:
   - Customer feedback (text reviews)
   - Customer service call recordings
   - Images of product usage/experience
   
2. Requirements:
   a) Implement separate sentiment analysis modules for each modality
   b) Design and implement modality fusion strategies
   c) Handle inconsistencies between modalities (e.g., positive text but negative voice)
   d) Construct explainable output results
   e) Optimize the system to support batch processing
   