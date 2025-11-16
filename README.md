# 🧠 Customer Churn Prediction using ANN  
A Streamlit web application that predicts whether a customer will churn using a trained Artificial Neural Network (ANN).

---

## 🚀 Live Demo (Streamlit App)
Click here to use the deployed app:  
👉 **[https://YOUR-APP-LINK.streamlit.app/](https://jdiyqnkazuajerbw9uozf5.streamlit.app/)**

## 📌 Project Overview
This project uses an Artificial Neural Network (ANN) to classify whether a bank customer is likely to churn based on:

- Credit Score  
- Geography  
- Gender  
- Age  
- Tenure  
- Balance  
- Number of Products  
- Credit Card Ownership  
- Active Membership  
- Estimated Salary  

The model was trained using TensorFlow/Keras, and deployed using Streamlit Cloud.

---

## 🏗️ Tech Stack
- **Python**
- **TensorFlow / Keras**
- **Pandas**
- **Scikit-learn**
- **Streamlit**
- **Pickle (for saving encoders + scaler)**

---

## 📁 Repository Structure
├──app.py # Streamlit application
├── model.h5 # Trained ANN model
├── label_encoder.pkl # LabelEncoder for Gender
├── ohe.pkl # OneHotEncoder for Geography
├── scaler.pkl # StandardScaler for numerical data
├── requirements.txt # Required packages for deployment
└── README.md # Documentation (this file)

