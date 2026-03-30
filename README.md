# 🛒 Big Mart Sales Prediction using XGBoost

⭐ Star this repo if you found it useful!

---

## 🎯 Problem Statement

Retail businesses need to predict product sales across different outlets to optimize inventory, pricing strategies, and maximize revenue.

This project builds a machine learning model to predict **Item_Outlet_Sales** using product and outlet features.

---

## 📊 Dataset

* 📁 8523 rows, 12 features
* Includes product details, outlet information, and sales data

### Key Features:

* Item_Weight, Item_MRP, Item_Type
* Outlet_Type, Outlet_Size, Outlet_Location_Type
* Item_Outlet_Sales (Target Variable)

---

## ⚙️ Project Workflow

1. **Data Collection & Exploration**
2. **Handling Missing Values**
3. **Data Cleaning**
4. **Feature Engineering**
5. **Encoding Categorical Features**
6. **Model Training (XGBoost)**
7. **Evaluation & Validation**
8. **Feature Importance Analysis**

---

## 🔥 Key Feature Engineering

* Filled missing `Item_Weight` using mean
* Filled `Outlet_Size` using **Outlet_Type-based mode mapping**
* Standardized inconsistent values (`LF`, `low fat` → `Low Fat`)
* Replaced zero `Item_Visibility` using group mean
* Created new feature: **Item_Age**

---

## 🤖 Model Used

### XGBoost Regressor

Why XGBoost?

* Handles non-linear relationships efficiently
* Built-in regularization reduces overfitting
* Works very well on structured/tabular data

---

## 📈 Model Performance

* ✅ R² Score (Training): **0.64**
* ✅ R² Score (Testing): **0.58**
* 🔁 Cross Validation R²: **0.59**

### Error Metrics:

* 📉 MAE: **791**
* 📉 RMSE: **1131**

---

## 📊 Feature Importance

![Feature Importance](images/feature_importance.png)

### 🔍 Key Observations

* 🏪 **Outlet_Type (Grocery Store)** has the highest impact on sales
* 🛒 Supermarket Type outlets significantly influence revenue
* 💰 **Item_MRP** is a major pricing-driven factor
* 📅 Item_Age and Outlet establishment year affect demand patterns

👉 This shows that **store-level factors influence sales more than product-level features**

---

## 📌 Key Insights

* 💰 Higher Item_MRP leads to higher sales
* 🏬 Outlet_Type plays a major role in revenue generation
* 👁️ Item_Visibility has weak influence on sales
* 🧠 Feature engineering significantly improved model performance

---

## 🛠️ Tech Stack

* Python
* NumPy, Pandas
* Matplotlib, Seaborn
* Scikit-learn
* XGBoost

---

## 📁 Project Structure

```
bigmart-sales-prediction/
│── data/
│── notebook/
│── images/
│── README.md
│── requirements.txt
```

---

## 🚀 Future Improvements

* Build a **Streamlit web app** for predictions
* Compare multiple models (Linear Regression, Random Forest)
* Perform hyperparameter tuning
* Deploy model on cloud

---

## 💡 Conclusion

This project demonstrates how **domain-driven feature engineering + XGBoost** can significantly improve prediction performance in retail analytics.

---

## 👤 Author

**Anmol Sharma**
B.Tech AI/ML Student | Aspiring Data Analyst / ML Engineer

---
