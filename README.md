# sonar-rock-mine-classifier
A machine learning project that classifies sonar signals as either a Rock (R) or a Mine (M) using Logistic Regression, built on the classic UCI Sonar dataset.

Overview
Sonar signals bounce differently off rocks and metal mines. This project trains a binary classifier on 60 numerical features (energy readings at different frequencies) extracted from sonar signals to predict whether the object is a rock or a mine.

Dataset
File: sonar_data.csv
Samples: 208
Features: 60 (continuous values between 0.0 and 1.0)
Label: Last column — R (Rock) or M (Mine)

Approach
Load and explore the dataset with pandas
Split data into features (X) and labels (Y)
Train/test split (stratified) using scikit-learn
Train a Logistic Regression model
Evaluate accuracy on training and test sets
Build a simple predictive system that takes 60 comma-separated sonar readings and predicts Rock or Mine

Results
Metric Accuracy: Training data~83.4%Testing data~76.2%

Tech Stack
Python
Pandas / NumPy
scikit-learn (Logistic Regression)
Jupyter Notebook

Future Improvements
Try other models (SVM, Random Forest, KNN) and compare performance
Add cross-validation for a more robust accuracy estimate
Add feature scaling/normalization
Build a simple web app (Streamlit/Flask) around the model
