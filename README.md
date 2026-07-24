# 🏠 House Price Prediction – Task 2: Feature Engineering, Model Optimization & Performance Comparison

## 📌 Project Overview

This project was completed as part of the **Artificial Intelligence & Machine Learning Internship** at **MainCrafts Technology**.

The primary objective of this task is to improve the performance of a house price prediction model through **feature engineering**, **feature scaling**, and **performance comparison** of multiple machine learning regression algorithms using the California Housing dataset.

---

## 🎯 Objectives

* Load and explore the California Housing dataset.
* Perform feature engineering by creating meaningful new features.
* Apply feature scaling using StandardScaler.
* Train multiple regression models.
* Evaluate model performance using RMSE and R² Score.
* Compare the performance of different models.
* Visualize model predictions and feature importance.

---

## 📂 Dataset

**Dataset:** California Housing Dataset (Scikit-learn)

### Features

* MedInc (Median Income)
* HouseAge
* AveRooms
* AveBedrms
* Population
* AveOccup
* Latitude
* Longitude

### Target Variable

* House Price

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook (VS Code)

---

## 🛠️ Feature Engineering

The following new features were created to improve model performance:

* **RoomsPerPerson**
* **BedroomsPerRoom**
* **IncomePerHouseAge**

These engineered features provide additional information that may help machine learning models better understand relationships within the dataset.

---

## 📈 Feature Scaling

Feature scaling was performed using **StandardScaler** to standardize the numerical features before training the Linear Regression and Ridge Regression models.

---

## 🤖 Machine Learning Models Used

The following regression algorithms were implemented and compared:

1. Linear Regression
2. Ridge Regression
3. Decision Tree Regressor

---

## 📊 Model Performance

| Model                   |       RMSE |   R² Score |
| ----------------------- | ---------: | ---------: |
| Linear Regression       | **0.6753** | **0.6520** |
| Ridge Regression        | **0.6753** | **0.6520** |
| Decision Tree Regressor | **0.7149** | **0.6100** |

### Best Performing Model

Based on the evaluation metrics:

* **Linear Regression** and **Ridge Regression** achieved the **lowest RMSE (0.6753)** and the **highest R² Score (0.6520)**.
* **Decision Tree Regressor** achieved an RMSE of **0.7149** and an R² Score of **0.6100**.

For this dataset and feature set, **Linear Regression** and **Ridge Regression** provided the best predictive performance.

---

## 📉 Visualizations Included

The project includes the following visualizations:

* Actual vs Predicted (Linear Regression)
* Actual vs Predicted (Ridge Regression)
* Actual vs Predicted (Decision Tree Regressor)
* RMSE Comparison Bar Chart
* R² Score Comparison Bar Chart
* Decision Tree Feature Importance Chart

---

## 📁 Project Structure

```text
AI_ML_Task2/
│
├── AI_ML_Task2.ipynb
├── README.md
├── requirements.txt
└── report.pdf
```

---



## 📌 Results

* Successfully explored and analyzed the California Housing dataset.
* Created additional engineered features.
* Applied feature scaling using StandardScaler.
* Trained and evaluated three regression models.
* Compared model performance using RMSE and R² Score.
* Visualized predictions and feature importance.
* Identified the best-performing regression model.

---

## 🔮 Future Improvements

* Perform hyperparameter tuning using GridSearchCV.
* Apply cross-validation for more robust evaluation.
* Experiment with ensemble models such as Random Forest and XGBoost.
* Explore additional feature engineering techniques.
* Deploy the trained model as a web application.


