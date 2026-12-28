# 🏠 House Price Prediction using Machine Learning

A Machine Learning Regression project that predicts house prices based on property features such as area, number of bedrooms, bathrooms, stories, parking, and other facilities.

This project covers the complete Machine Learning workflow, including data cleaning, exploratory data analysis (EDA), feature engineering, model training, evaluation, hyperparameter tuning, and saving the best-performing model.

## 📌 Project Overview

The objective of this project is to build a Machine Learning model that can estimate house prices using various property characteristics.

Multiple regression algorithms are trained and evaluated to identify the best-performing model.

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the housing dataset.
- Handle missing values and duplicate records.
- Perform categorical feature encoding.
- Split data into training and testing sets.
- Train multiple regression models.
- Evaluate models using regression metrics.
- Perform hyperparameter tuning using GridSearchCV.
- Identify and save the best-performing model.
- Generate house price predictions for new property data.

## 📂 Project Structure

```text
3.House-Price-Prediction/
│
├── Dataset/
│   ├── Housing.csv
│   └── Housing_Cleaned.csv
│
├── Notebook/
│   └── House_Price_Prediction.ipynb
│
├── Visualizations/
│   ├── final_model_performance.png
│   ├── feature_importance.png
│   ├── actual_vs_predicted.png
│   └── prediction_error_distribution.png
│
├── best_house_price_model.pkl
├── house_price_scaler.pkl
├── house_price_features.pkl
│
├── model_performance_report.csv
├── prediction_comparison_report.csv
├── multiple_house_predictions.csv
├── new_house_prediction_report.csv
│
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## 📊 Dataset Information

**Dataset:** Housing Prices Dataset

The dataset contains property-related information used to predict house prices.

### Features

| Feature          | Description                    |
| ---------------- | ------------------------------ |
| price            | House selling price (Target)   |
| area             | Area of the house              |
| bedrooms         | Number of bedrooms             |
| bathrooms        | Number of bathrooms            |
| stories          | Number of floors               |
| mainroad         | Main road accessibility        |
| guestroom        | Guest room availability        |
| basement         | Basement availability          |
| hotwaterheating  | Hot water heating availability |
| airconditioning  | Air conditioning availability  |
| parking          | Number of parking spaces       |
| prefarea         | Preferred area                 |
| furnishingstatus | Furnishing status              |

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## 🔍 Project Workflow

### 1. Data Loading

- Load the housing dataset using Pandas.
- Inspect dataset shape, columns, and data types.
- Understand numerical and categorical features.

### 2. Exploratory Data Analysis (EDA)

- Statistical summary of the dataset.
- Missing values and duplicate analysis.
- Distribution analysis of house prices and area.
- Histograms and boxplots.
- Correlation heatmap.
- Relationship between house prices and property features.

### 3. Data Cleaning & Preprocessing

- Remove duplicate records.
- Handle missing values.
- Encode binary categorical features.
- Apply One-Hot Encoding to furnishing status.
- Separate independent variables (X) and target variable (Y).
- Split the dataset into training and testing sets.
- Apply StandardScaler for Linear Regression.

### 4. Model Building

The following regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regression
3. Random Forest Regression
4. Optimized Random Forest Regression

### 5. Model Evaluation

Models were evaluated using:

- **MAE (Mean Absolute Error):** Measures average absolute prediction error.
- **MSE (Mean Squared Error):** Measures average squared prediction error.
- **RMSE (Root Mean Squared Error):** Measures prediction error in the target variable's scale.
- **R² Score:** Measures how well the model explains variation in house prices.

### 6. Hyperparameter Tuning

GridSearchCV was used to optimize the Random Forest Regressor.

Parameters tuned:

- n_estimators
- max_depth
- min_samples_split
- min_samples_leaf

Cross-validation was performed to identify suitable hyperparameters.

### 7. Final Model Selection

All trained models were compared using their evaluation metrics.

The best-performing model was selected based on the highest R² score on the test set.

### 8. Model Saving & Prediction

The following artifacts were saved using Joblib:

- `best_house_price_model.pkl`
- `house_price_scaler.pkl`
- `house_price_features.pkl`

A reusable prediction function was developed to predict house prices for new property inputs.

## 📈 Visualizations

The project includes the following visualizations:

- House Price Distribution
- Area Distribution
- Numerical Feature Histograms
- Numerical Feature Boxplots
- Correlation Heatmap
- Area vs Price Scatter Plot
- Actual vs Predicted Prices
- Prediction Error Distribution
- Model Performance Comparison
- Random Forest Feature Importance

## 📁 Reports & Outputs

| File                             | Description                       |
| -------------------------------- | --------------------------------- |
| model_performance_report.csv     | Model evaluation results          |
| prediction_comparison_report.csv | Actual vs predicted comparison    |
| multiple_house_predictions.csv   | Predictions for multiple houses   |
| new_house_prediction_report.csv  | Prediction report for a new house |

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/MalviyaSanjay/3.House-Price-Prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd 3.House-Price-Prediction
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Notebook/House_Price_Prediction.ipynb
```

Run the notebook cells to explore the data, train models, evaluate performance, and generate predictions.

## 💡 Key Learnings

- Complete Machine Learning regression workflow.
- Exploratory Data Analysis and data visualization.
- Data cleaning and feature engineering.
- Categorical variable encoding.
- Feature scaling and train-test splitting.
- Regression model implementation and comparison.
- Model evaluation using regression metrics.
- Hyperparameter tuning with GridSearchCV.
- Feature importance analysis.
- Saving and loading trained ML models.
- Making predictions using new input data.

## 🚀 Future Improvements

- Build an interactive house price prediction web application.
- Deploy the trained model using Flask or FastAPI.
- Create an interactive dashboard using Streamlit.
- Experiment with additional regression algorithms.
- Improve model performance through advanced feature engineering.

## 👨‍💻 Author

**Sanjay Malviya**

- GitHub: [Sanjay Malviya]\([https://github.com/MalviyaSanjay](https://github.com/MalviyaSanjay))
- LinkedIn: [Sanjay Malviya]\([https://www.linkedin.com/in/malviyasanjay](https://www.linkedin.com/in/malviyasanjay))

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.
