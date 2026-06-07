# Heart Disease Prediction using Machine Learning
## Overview
A supervised machine learning project that predicts the presence of heart disease using clinical data. Three classification algorithms were trained, tuned, and compared to find the best performing model.
## Problem Statement
Heart disease is one of the leading causes of death globally. Early prediction using patient data can significantly improve outcomes. This project builds and compares ML models to classify whether a patient has heart disease based on 13 medical features.
## Dataset
UCI Heart Disease Dataset — 303 patients, 14 features including age, cholesterol, chest pain type, resting blood pressure, and maximum heart rate.
## Technologies Used
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Jupyter Notebook
## Models Built

Logistic Regression (Baseline + Tuned)
K-Nearest Neighbors (Baseline + Tuned)
Support Vector Machine (Baseline + Tuned)

## Process

Data loading and exploration
Missing value handling and data cleaning
Categorical feature encoding (One-Hot Encoding)
Feature scaling (StandardScaler)
Data visualization (distributions, correlation heatmap)
Model training, evaluation and manual hyperparameter tuning

## Results
Models were evaluated using Accuracy, Precision, Recall and F1-Score. Tuned models showed improved recall for the positive class — critical in medical diagnosis where missing a case is costly.
## How to Run

Clone the repository
Install dependencies: pip install pandas numpy scikit-learn matplotlib seaborn
Open the Jupyter notebook and run all cells

## Author
Shafaq Noor 
