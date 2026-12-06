# TITANIC-SURVIVAL
# 🚢 Titanic Survival Prediction

## 📌 Project Overview

This project aims to predict whether a passenger survived the Titanic disaster using Machine Learning techniques.

The model analyzes passenger information such as age, gender, passenger class, ticket fare, and family details to predict survival outcomes.

This project is developed as part of a beginner-level Machine Learning internship task.

## 🎯 Project Objectives

- Understand and analyze the Titanic dataset.
- Perform data cleaning and preprocessing.
- Explore passenger survival patterns using data visualization.
- Select important features for prediction.
- Build a Machine Learning classification model.
- Evaluate the model's performance.
- Predict the survival of new passengers.

## 📂 Dataset Description

The dataset contains information about 891 Titanic passengers and 12 columns.

**Important features used:**

| Feature | Description |
|---|---|
| PassengerId | Unique passenger ID |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Passenger ticket class |
| Sex | Passenger gender |
| Age | Passenger age |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Fare | Ticket fare |
| Embarked | Port of embarkation |

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## ⚙️ Project Workflow

1. Data Collection
2. Data Loading
3. Data Understanding
4. Data Cleaning
5. Exploratory Data Analysis (EDA)
6. Data Visualization
7. Feature Selection
8. Data Preprocessing
9. Train-Test Splitting
10. Model Training
11. Model Evaluation
12. Survival Prediction

## 📊 Data Visualization

The following visualizations were performed:

- Titanic Survival Count
- Survival Based on Gender
- Survival Based on Passenger Class

These visualizations helped identify patterns and relationships between passenger characteristics and survival outcomes.

## 🤖 Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised Machine Learning algorithm used for binary classification.

In this project, it predicts two possible outcomes:

- 0 – Passenger did not survive.
- 1 – Passenger survived.

## 📈 Model Performance

The dataset was divided into:

- 80% Training Data
- 20% Testing Data

**Model Evaluation Results:**

| Metric | Result |
|---|---:|
| Model Accuracy | 80.45% |
| Precision (Class 0) | 0.81 |
| Precision (Class 1) | 0.79 |
| Recall (Class 0) | 0.89 |
| Recall (Class 1) | 0.67 |

The model was evaluated using:
- Accuracy Score
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score

## 🔮 Prediction

The trained model accepts new passenger details and predicts whether the passenger survived or did not survive.

**Sample Prediction Output:**

`Passenger Survived`

## 📁 Project Structure

```text
Titanic-Survival-Prediction/
│
├── Titanic_Survival_Prediction.ipynb
├── README.md
└── Titanic-Dataset.csv
```

## 🏁 Conclusion

This project demonstrates how Machine Learning can be applied to a real-world classification problem.

Through data cleaning, exploratory data analysis, feature selection, preprocessing, and Logistic Regression, a model was developed to predict Titanic passenger survival with an accuracy of 80.45% on the test dataset.

This project helped develop practical knowledge of Python, data analysis, data visualization, and Machine Learning.

## 👩‍💻 Author

**R Ramya**

Machine Learning | Data Analytics | Artificial Intelligence

---

⭐ Thank you for visiting my project repository!
