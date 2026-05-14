# 🏠 House Price Prediction using Boston Housing Dataset

## 📌 Overview

This project predicts house prices using the Boston Housing Dataset from Keras/TensorFlow.  
A Machine Learning regression model is trained using Gradient Boosting Regressor to predict housing prices based on different property-related features.

The project also includes:
- Data preprocessing
- Feature scaling
- Model evaluation
- Data visualization
- Feature importance analysis

---

# 🚀 Features

✅ Boston Housing Dataset from Keras  
✅ Data preprocessing  
✅ Feature scaling using StandardScaler  
✅ Gradient Boosting Regressor  
✅ House price prediction  
✅ Model evaluation using:
- MAE
- RMSE
- R² Score

✅ Data visualization:
- Scatter Plot
- Line Graph
- Correlation Heatmap
- Feature Importance Chart

---

# 🛠 Technologies Used

- Python
- TensorFlow / Keras
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

# 📂 Dataset

This project uses the built-in Boston Housing Dataset available in Keras.

Dataset Source:

https://keras.io/api/datasets/boston_housing/

---

# 📊 Machine Learning Model

## Gradient Boosting Regressor

Gradient Boosting combines multiple weak models to create a strong prediction model.

It improves prediction accuracy and reduces errors.

---

# 📌 Evaluation Metrics

## Mean Absolute Error (MAE)

Measures average prediction error.

\[
MAE = \frac{1}{n}\sum |Actual - Predicted|
\]

---

## Root Mean Square Error (RMSE)

Measures squared prediction error.

\[
RMSE = \sqrt{\frac{1}{n}\sum (Actual - Predicted)^2}
\]

---

## R² Score

Measures how well the model fits the data.

\[
R^2 = 1 - \frac{SS_{res}}{SS_{tot}}
\]

---

# 📷 Visualizations

The project includes:
- Actual vs Predicted Scatter Plot
- Actual vs Predicted Line Graph
- Correlation Heatmap
- Feature Importance Graph

---

# 📁 Project Structure

```bash
House-Price-Prediction/
│
├── house_price_boosting.py
├── README.md
└── requirements.txt
```

---

# ▶ Installation

## Clone Repository

```bash
git clone https://github.com/your-username/House-Price-Prediction.git
```

## Move to Project Folder

```bash
cd House-Price-Prediction
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶ Run Project

```bash
python house_price_boosting.py
```

---

# 📌 Example Output

- Training Data Shape
- Testing Data Shape
- MAE Score
- RMSE Score
- R² Score
- House Price Predictions
- Visualization Graphs

---

# 📌 Feature Names

The dataset contains these features:

| Feature | Description |
|---|---|
| CRIM | Crime rate |
| ZN | Residential land |
| INDUS | Industrial area |
| CHAS | Charles River |
| NOX | Nitric oxide concentration |
| RM | Number of rooms |
| AGE | House age |
| DIS | Distance to employment centers |
| RAD | Highway accessibility |
| TAX | Property tax |
| PTRATIO | Student-teacher ratio |
| B | Population |
| LSTAT | Lower status population |

---

# 📌 Future Improvements

You can improve this project by adding:

- XGBoost
- Random Forest Regressor
- Hyperparameter tuning
- Deep Learning regression
- Streamlit Web App
- Flask API deployment

---


# ⭐ GitHub

If you like this project, give it a ⭐ on GitHub.
