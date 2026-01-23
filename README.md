# 🥗 Nutritional Food Classification

This project implements a **machine learning–based food classification system** that categorizes food items using their nutritional values. The model learns patterns from nutrient-level data such as calories, carbohydrates, protein, fat, sugar, and fiber to accurately predict the food category.

The project demonstrates a complete supervised learning workflow using real nutritional data.

---

## 🎯 Project Objective

The objective of this project is to:
- Analyze nutritional data of food items
- Identify patterns between nutrient composition and food categories
- Train and evaluate machine learning models to classify food correctly based on nutrition values

This type of classification is useful in health, diet planning, and nutrition analytics applications.

---

## 🗂 Dataset Description

The dataset used in this project contains food items along with their nutritional attributes, including:

- Calories  
- Protein (g)  
- Carbohydrates (g)  
- Fat (g)  
- Sugar (g)  
- Fiber (g)  
- Other nutritional values  
- Food category label (target variable)

The dataset was cleaned and prepared before training the models.

📌 Due to size or licensing constraints, the dataset is not included directly in the repository.  
Place the dataset file inside the `data/` folder before running the notebook.

---

## 🛠 Tools & Technologies Used

- **Python**
- **Pandas & NumPy** – data manipulation and preprocessing  
- **Scikit-Learn** – machine learning models and evaluation  
- **Matplotlib & Seaborn** – data visualization  
- **Jupyter Notebook** – interactive development environment  

### Machine Learning Models Used
- Logistic Regression  
- Random Forest Classifier  
- Support Vector Machine (SVM)  
- K-Nearest Neighbors (KNN)  
- XGBoost (if applicable)

---

## 🔍 Project Workflow

### 1️⃣ Data Loading & Cleaning
- Loaded the nutritional dataset
- Checked for missing and inconsistent values
- Cleaned and formatted numeric features

---

### 2️⃣ Exploratory Data Analysis (EDA)
- Analyzed distributions of nutritional features
- Compared nutrient values across food categories
- Visualized correlations between features

---

### 3️⃣ Feature Engineering & Preprocessing
- Selected relevant nutritional features
- Applied feature scaling / normalization
- Prepared feature matrix and target labels

---

### 4️⃣ Model Training
- Split data into training and testing sets
- Trained multiple classification models
- Tuned model parameters where required

---

### 5️⃣ Model Evaluation
- Evaluated models using accuracy
- Generated confusion matrices
- Compared model performance to select the best classifier

---

## 📊 Key Results

- Multiple models were trained and evaluated
- The best-performing model achieved high classification accuracy
- Confusion matrix analysis showed strong prediction capability across most food categories

*(Exact accuracy and metrics are available in the notebook.)*

---

## 📁 Project Structure
nutritional-food-classification/
├── data/
│ └── nutritional_data.csv
├── notebooks/
│ └── food_classification.ipynb
├── images/
│ ├── feature_distribution.png
│ ├── confusion_matrix.png
│ └── model_comparison.png
├── requirements.txt
└── README.md

---
---

## 🚀 How to Run the Project

1. Clone the repository:
```bash
git clone https://github.com/Karthick1521/nutritional-food-classification.git

2.Install dependencies:
pip install -r requirements.txt

3.Place the dataset inside:
data/

4.Open and run the notebook:
jupyter notebook notebooks/food_classification.ipynb

Run all cells sequentially to reproduce the analysis and results.

📌 What This Project Demonstrates
Working with real-world nutritional datasets

Feature preprocessing for machine learning

Training and comparing multiple classification models

Evaluating models using standard metrics

Interpreting and visualizing classification results

These skills are directly applicable to data science and machine learning roles.

🏁 Conclusion
This project successfully demonstrates how nutritional data can be used to classify food items using supervised machine learning techniques. By applying proper preprocessing, model training, and evaluation, meaningful and accurate food classification results were achieved.

The approach used in this project can be extended to build intelligent nutrition systems, diet recommendation tools, and health analytics platforms.
