# 🏡 Airbnb NYC Price Prediction (Lab 8)

This project is part of **Break Through Tech AI** at Cornell Tech. In this lab, I built multiple regression models to predict Airbnb listing prices in New York City using structured tabular data. The goal was to explore model performance and apply end-to-end machine learning workflows.

## 📊 Dataset

The dataset includes various features about Airbnb listings in NYC (e.g., location, host status, reviews, availability). The target variable is `price`.

## ⚙️ Preprocessing

- Dropped irrelevant or text-heavy features
- Filled missing values with mean imputation
- Winsorized numerical columns to handle outliers
- One-hot encoded categorical variables
- Scaled numeric features using `StandardScaler`

## 🧠 Models Trained

1. **Linear Regression**
2. **Random Forest Regressor**
3. **Gradient Boosted Regressor**
4. **Neural Network** (basic feedforward network using Keras)

## 📈 Evaluation Metrics

- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R² Score

## 🏆 Results

- The **Random Forest Regressor** performed best:
  - RMSE ≈ 97.98  
  - R² ≈ 0.542  
- Gradient Boosted Regressor and the Neural Network followed closely behind.
- Linear Regression had the weakest performance, as expected for a complex dataset.

## 💡 Key Takeaways

- Tree-based models handled the data well, especially given the presence of nonlinear relationships and outliers.
- Preprocessing was critical for improving model performance and interpretability.
- This was my first fully independent end-to-end regression project, and I gained hands-on experience in modeling, evaluation, and data handling.

## 🧰 Tech Stack

- Python
- Pandas, NumPy, scikit-learn
- Keras (TensorFlow backend)
- Matplotlib / Seaborn (for visualizations)

## 📁 Files

- `airbnb_lab8_model.ipynb` – Full workflow from data exploration to model evaluation
- `airbnblistingdata.csv` – Dataset 
