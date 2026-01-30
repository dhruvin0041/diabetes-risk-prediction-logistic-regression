🩺 Diabetes Risk Prediction using Logistic Regression
📌 Project Overview

This project focuses on predicting the likelihood of diabetes in patients using machine learning techniques. By leveraging health-related attributes such as age, BMI, glucose levels, blood pressure, and cholesterol, the model helps identify individuals who may be at risk.

The project demonstrates the complete data science workflow — from data preprocessing and visualization to model building and evaluation.

🚀 Features

Data cleaning and preprocessing

Exploratory Data Analysis (EDA) with visualizations

Handling missing values using mean imputation

Feature scaling with StandardScaler

Logistic Regression model training

Performance evaluation using accuracy and classification report

📂 Dataset

The dataset used in this project is the Framingham Heart Study dataset, containing medical and demographic attributes of patients.

Dataset Highlights:

Rows: 4240

Columns: 16

Includes features like:

Age

Education

Smoking habits

Blood pressure

BMI

Glucose

Cholesterol

Heart rate

The target variable is diabetes, indicating whether a patient has diabetes or not. 

Diabetes_risk_prediction

🛠️ Tech Stack

Python

Pandas & NumPy — Data manipulation

Seaborn & Matplotlib — Data visualization

Scikit-learn — Machine learning

📊 Project Workflow

Load and inspect the dataset

Perform exploratory data analysis

Handle missing values

Separate features and target variable

Scale numerical features

Split data into training and testing sets

Train Logistic Regression model

Evaluate model performance

✅ Model Performance

Accuracy: 99%

High precision for non-diabetic predictions

Moderate recall for diabetic cases due to class imbalance

💡 Key Learnings

Importance of preprocessing before training models

Feature scaling improves model convergence

Handling imbalanced datasets is critical for healthcare predictions

Logistic Regression is a strong baseline model for classification problems
📌 Future Improvements

Apply SMOTE or other balancing techniques

Try advanced models like Random Forest or XGBoost

Perform hyperparameter tuning

Deploy the model using Flask or Streamlit

🤝 Contributing

Contributions are welcome! Feel free to fork this repository and submit a pull request.

📜 License

This project is open-source and available under the MIT License.
