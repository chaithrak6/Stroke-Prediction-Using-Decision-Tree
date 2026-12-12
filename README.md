# Stroke Prediction Using Machine Learning

## Project Overview

This project aims to predict the likelihood of stroke based on patient health records, demographic information, and lifestyle factors using Machine Learning.

A **Decision Tree Classifier** was implemented using Python and Scikit-learn to classify whether a person is likely to have a stroke.

## Objective

To develop a machine learning model that predicts the likelihood of stroke using patient-related health and demographic features.

## Tech Stack

- **Programming Language:** Python
- **NumPy:** Numerical computations
- **Pandas:** Data manipulation and analysis
- **Matplotlib:** Data visualization
- **Seaborn:** Statistical data visualization
- **Scikit-learn:** Machine learning model building and evaluation
- **Graphviz:** Decision tree visualization

## Dataset

The project uses a stroke prediction dataset containing patient health, demographic, and lifestyle-related information.

**Dataset Features:**
- Gender
- Age
- Hypertension
- Heart Disease
- Ever Married
- Work Type
- Residence Type
- Average Glucose Level
- BMI
- Smoking Status

**Target Variable:** `stroke`

## Project Workflow

1. **Data Importing:** Loaded the dataset using Pandas.
2. **Exploratory Data Analysis (EDA):** Analyzed the dataset and explored feature distributions and relationships.
3. **Data Preprocessing:** Cleaned the data and handled missing values.
4. **Feature Engineering:** Separated categorical and numerical features and applied One-Hot Encoding using `pd.get_dummies()`.
5. **Feature Selection:** Removed unnecessary columns and defined independent variables (X) and the target variable (y).
6. **Data Splitting:** Split the dataset into training and testing sets using a 70:30 ratio.
7. **Model Building:** Implemented and trained a Decision Tree Classifier.
8. **Model Evaluation:** Evaluated the model using training and testing accuracy.
9. **Visualization:** Visualized the decision tree using Scikit-learn and explored Graphviz.

## Machine Learning Model

**Algorithm:** Decision Tree Classifier

**Model Parameters:**
- Criterion: Gini
- Maximum Depth: 3

## Model Performance

The model achieved the following accuracy:

| Evaluation Metric | Accuracy |
|---|---:|
| Training Accuracy | 95.22% |
| Testing Accuracy | **94.98%** |

The model achieved **94.98% accuracy on the test dataset**.

## Key Learnings

- Data preprocessing and exploratory data analysis.
- Handling missing values and encoding categorical variables.
- Feature engineering and dataset preparation.
- Implementing machine learning classification algorithms.
- Model training and performance evaluation.
- Decision tree visualization.

## Future Improvements

- Evaluate the model using a confusion matrix and classification report.
- Improve stroke detection using precision, recall, and F1-score.
- Experiment with other machine learning algorithms.
- Perform hyperparameter tuning to improve model performance.

  ## Disclaimer
This project is developed for educational purposes only. It is not intended for actual medical diagnosis or to replace professional medical advice.
