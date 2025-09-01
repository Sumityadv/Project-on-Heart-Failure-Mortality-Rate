Project Title: Heart Failure Mortality Rate Prediction

This project focuses on predicting the likelihood of mortality in patients suffering from heart failure using clinical data and machine learning techniques. The dataset consists of 1,025 patient records with 15 medical features, including age, resting blood pressure, cholesterol, maximum heart rate, serum creatinine, and exercise-induced angina.

Objectives

To preprocess and clean clinical data for reliable model training.

To identify key medical predictors influencing heart failure outcomes.

To build a machine learning model capable of predicting mortality risk with reasonable accuracy.

Workflow

Data Preprocessing

Handled 650+ missing values across variables like thalassemia, blood pressure, and fluoroscopy using median imputation.

Encoded 6 categorical medical features (sex, chest-pain type, fasting blood sugar, resting ECG, exercise-induced angina, thalassemia).

Standardized numerical values for consistency.

Exploratory Data Analysis (EDA)

Used 10+ visualizations (correlation heatmaps, swarm plots, boxen plots) to study relationships among features.

Identified strong predictors such as age, cholesterol, ST-depression, and maximum heart rate.

Model Development

Built baseline machine learning models using Support Vector Classifier.

Achieved ~80% accuracy on a 60/40 train–test split.

Ensured interpretability by mapping risk scores into 0–100% labels.

Results & Insights

The model effectively differentiates between high-risk and low-risk patients.

Visual analysis provided clinically interpretable insights that align with medical literature.

Documentation

Presented findings in a well-commented Jupyter Notebook with clean code, visuals, and explanations for reproducibility.
