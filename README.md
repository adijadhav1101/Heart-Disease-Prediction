# Heart Disease Prediction

## Project Overview

This project uses machine learning algorithms to predict the potential presence of heart disease based on patient medical attributes. It demonstrates an end-to-end machine learning workflow, including exploratory data analysis, preprocessing, model comparison, hyperparameter tuning, and evaluation.

**Project ID:** PRCP-1016  
**Domain:** Healthcare / Machine Learning  
**Task:** Binary Classification

## Dataset

The project uses two datasets:
- `values.csv` – Patient features
- `labels.csv` – Target labels

The datasets are merged using `patient_id`.

The target variable:
- `0` – Heart disease not present
- `1` – Heart disease present

The input features include age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, ECG results, maximum heart rate, exercise-induced angina, ST depression, slope, number of major vessels, and thalassemia category.

## Project Workflow

1. Data loading and merging
2. Exploratory Data Analysis (EDA)
3. Data preprocessing
4. Train-test split
5. Baseline model comparison
6. Hyperparameter tuning using GridSearchCV
7. Model evaluation
8. Final model selection
9. Feature importance analysis
10. Model saving
11. Model comparison report
12. Challenges faced report
13. Hospital recommendations
14. Final conclusion

## Machine Learning Algorithms

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- Macro F1 Score
- ROC-AUC
- Confusion Matrix

## Files Included

- `Heart_Disease_Prediction.ipynb` – Complete Jupyter Notebook
- `final_heart_disease_model.pkl` – Saved trained model
- `README.md` – Project documentation
- `README.txt` – Plain-text project documentation
- `requirements.txt` – Required Python libraries
- `Heart_Disease_Prediction.pdf` – Final project report
- `values.csv` – Patient feature dataset
- `labels.csv` – Target label dataset

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## How to Run

### Step 1: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 2: Open the Notebook

```bash
jupyter notebook Heart_Disease_Prediction.ipynb
```

### Step 3: Execute

Run all notebook cells sequentially.

## Conclusion

The project demonstrates how machine learning models can analyze patient data to identify potential heart disease patterns. Multiple classifiers were compared, and the best model was selected using cross-validation and test-set evaluation.

## Disclaimer

This project is intended for educational and research purposes only. It is not a clinically validated diagnostic tool and must not replace professional medical advice or diagnosis.