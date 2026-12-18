# Heart_Disease_Classification
This project uses machine learning to predict heart disease from clinical data. It compares different classification algorithms, examines key predictive features, and explores how classification thresholds affect model performance, particularly the trade-off between precision and recall.

## Project Overview

This project uses machine learning to predict the presence of heart disease based on clinical and diagnostic information.

The main objective was to explore how different classification algorithms perform on the same dataset, identify the variables that contribute most to prediction, and understand how changing the classification threshold affects model performance.

The analysis was conducted using the **UCI Heart Disease dataset**, which contains information on 303 patients.

## Dataset

- **Source:** UCI Machine Learning Repository
- **Number of observations:** 303
- **Target variable:** Presence or absence of heart disease.

The dataset contains features such as age, sex, chest pain type, resting blood pressure, cholesterol, maximum heart rate, exercise-induced angina, ST depression, number of major vessels, and thallium scan results.

## Analysis

The project involved the following steps:

### 1. Data Inspection and Preprocessing
- Inspected the dataset and checked the different variable types.
- Examined missing values and handled them through imputation.
- Used descriptive statistics to understand the data.
- Prepared the dataset for machine learning.

Only six missing values were identified and imputed.

### 2. Exploratory Data Analysis

Explored the distributions of different variables and their relationships with the target variable. This helped identify patterns in the clinical indicators and understand which variables could be useful for predicting heart disease.

### 3. Model Development

Implemented and compared several classification algorithms:

- K-Nearest Neighbours (KNN)
- Logistic Regression
- Support Vector Machine (SVM)
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost

Model performance was evaluated using accuracy, precision, recall, F1-score, and confusion matrices. Hyperparameter tuning was also performed to improve model performance.

### 4. Model Comparison

One interesting finding was that simpler models performed just as well as, and in some cases better than, more complex tree-based models.

KNN, Logistic Regression, and SVM achieved F1-scores of approximately 0.81, while tuned XGBoost achieved approximately 0.83 in the full-data evaluation.

Overall, the models achieved accuracy levels of around 80–85%.

### 5. Feature Importance

Some of the strongest predictive variables included:

- Number of major vessels affected.
- Thallium scan results.
- Chest pain type.
- Exercise test results.

These variables provided useful information for distinguishing between patients with and without heart disease.

### 6. Classification Threshold

I also explored how changing the classification threshold affects the model's predictions.

With the conventional threshold of 0.5, the model achieved approximately 82% recall and 82% precision.

When the threshold was lowered to approximately 0.2:
- Recall increased to 90%.
- Precision decreased to 68%.

This means the model identified more patients with heart disease, but also flagged more patients who did not have the condition.

For a screening application, this trade-off may be reasonable where the cost of further testing is relatively low compared to the consequences of missing a potential case.

## Key Takeaways

- The dataset was relatively small, with 303 observations.
- Only six missing values required imputation.
- Simpler machine learning algorithms performed competitively against ensemble models.
- The number of major vessels, thallium scan results, chest pain type, and exercise test results were among the strongest predictive indicators.
- Accuracy alone is not enough when evaluating a classification model. Precision and recall are also important, particularly when considering the consequences of false positives and false negatives.
- Changing the classification threshold can significantly influence the model's screening performance.

## Limitations and Future Work

The main limitation of this analysis is the small sample size. With only 303 observations, cross-validation results can vary considerably depending on how the data is divided.

The next step would be to test the models on a larger dataset or independent data from another hospital. This would help establish whether the observed performance generalises beyond the dataset used in this project.

## Tools

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Scikit-learn**
- **XGBoost**
- **Jupyter Notebook**

## Disclaimer

This project is for learning and research purposes. The models are not clinically validated and should not be used as a substitute for professional medical diagnosis.
