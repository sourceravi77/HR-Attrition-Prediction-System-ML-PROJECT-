# HR Attrition Prediction System

## Overview

The HR Attrition Prediction System is a Machine Learning project that predicts whether an employee is likely to leave an organization based on various workplace and personal factors. The project helps HR departments identify employees at risk of attrition and take proactive measures to improve retention.

## Features

* Employee Attrition Prediction using XGBoost
* Data Preprocessing and Feature Engineering
* Feature Selection using Correlation Analysis
* Interactive Tkinter-based GUI
* Real-time Prediction Results
* Model Evaluation using Accuracy, Precision, Recall, F1-Score, and ROC-AUC

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Tkinter
* Matplotlib
* Seaborn
* Joblib

## Project Structure

HR-Attrition-Prediction-System/

├── allmodels.ipynb

├── frontend.py

├── HR_Employee_Attritionn.csv

├── xgboost_model.pkl

├── xgb_scaler.pkl

├── requirements.txt

└── README.md

## Machine Learning Workflow

1. Load HR Employee Attrition Dataset
2. Perform Data Preprocessing
3. Apply Feature Engineering and One-Hot Encoding
4. Select Important Features
5. Split Dataset into Training and Testing Sets
6. Scale Features using StandardScaler
7. Train XGBoost Classifier
8. Evaluate Model Performance
9. Save Trained Model and Scaler
10. Deploy Prediction Interface using Tkinter GUI

## GUI Features

* User-friendly employee data input form
* Real-time attrition prediction
* Displays Attrition Risk Score
* Supports multiple employee attributes

## Future Improvements

* Web-based deployment using Flask or Streamlit
* Integration with HR databases
* Advanced visualization dashboards
* Cloud deployment

## Author

Akasam Ravi
