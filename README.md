# Master Decision Prediction System

A Streamlit-based machine learning tool that predicts whether a student should pursue a **Master’s degree** based on their **GATE score** and **current salary**.

This app uses a **Random Forest Classifier** to make predictions and includes data visualization and model explanation features.

---

## 📌 Features

✅ Home page with simple navigation  
✅ About Model explanation  
✅ View uploaded dataset  
✅ Interactive prediction interface  
✅ Data visualization (graphs and plots)

---

## 🧠 Model Overview

- **Algorithm:** Random Forest Classifier  
- **Input features:**  
  - GATE Score  
  - Salary (in INR)  
- **Output:** Yes / No — Should you pursue a Master’s?

The model learns from historical data and provides a suggestion based on the selected inputs.

---

## 🧾 Dataset

The dataset (located at `dataset.csv`) should contain at least the following columns:

| Column            | Description                         |
|------------------|-------------------------------------|
| `GATE_Score`     | GATE examination score (categorical) |
| `Salary`         | Current salary of student (numeric) |
| `Should_Do_Masters` | Target label (“Yes” or “No”)     |

---