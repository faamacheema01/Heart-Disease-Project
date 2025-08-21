# Heart Disease Prediction using Machine Learning

## Project Overview
This project predicts whether a patient has heart disease using medical features such as Age, Cholesterol, Resting Blood Pressure (RestingBP), Maximum Heart Rate (MaxHR), Chest Pain Type, Exercise-Induced Angina (ExerciseAngina), ST_Slope, and Oldpeak. We use **Decision Tree** and **Random Forest** classifiers for prediction and evaluate their performance using accuracy, classification report, and confusion matrix.

## Dataset
The dataset used is `heart.csv`, containing medical and demographic information of patients. Each row represents a patient and columns represent relevant health parameters.

## Features
- **Age**
- **Sex**
- **Resting Blood Pressure (RestingBP)**
- **Cholesterol**
- **Maximum Heart Rate (MaxHR)**
- **Chest Pain Type**
- **Exercise-Induced Angina (ExerciseAngina)**
- **ST_Slope**
- **Oldpeak**

## Approach
1. **Exploratory Data Analysis (EDA)**: Understand dataset structure, detect missing values, and visualize relationships between features and heart disease.
2. **Preprocessing**: Encode categorical variables, handle missing data, and split the dataset into training and testing sets.
3. **Modeling**: Train **Decision Tree** and **Random Forest** classifiers on selected features.
4. **Evaluation**: Assess model performance using:
   - Accuracy
   - Precision, Recall, F1-score (classification report)
   - Confusion Matrix (visualized using Matplotlib)

## Results
Both models effectively classify patients with or without heart disease. Random Forest generally provides higher accuracy. Feature importance analysis highlights which factors contribute most to prediction, helping identify key risk indicators.

