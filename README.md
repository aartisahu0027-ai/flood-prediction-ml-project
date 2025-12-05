# Flood Prediction Machine Learning Project

This project applies machine learning techniques to predict flood risk using real-world environmental and hydrological indicators. The goal is to support early warning systems, decision-making, and disaster management efforts by building a reliable classification model.

## Project Overview

This project builds an end-to-end machine learning system to predict flood risk in India using real-world environmental features.
It covers the complete lifecycle: data collection, preprocessing, feature engineering, model training, evaluation, and documentation.
The final XGBoost model classifies regions into flood-risk categories with strong predictive accuracy.

---

## Project Structure

```
├── Data
│   ├── flood.csv
│   ├── flood_risk_dataset_india.csv
│
├── Notebooks
│   ├── Flood complete workflow.ipynb
│   ├── Flood_prediction.ipynb
│   ├── libraries.ipynb
│   └── .ipynb_checkpoints/
│
├── Outputs
│   ├── xgboost_flood_classifier.pkl
│   ├── model_performance_summary.csv
│   └── model_performance_summary.xls
│
├── Reports
│   ├── flood project pdf.pdf
│   └── flood project document.docx
│
└── README.md
```

---

## Objectives

1. Build a predictive model to classify flood-prone areas.
2. Use environmental and rainfall-related variables for risk estimation.
3. Provide interpretable metrics and a clean model workflow.
4. Document the entire pipeline for academic and professional use.

---

## Dataset Description

The dataset contains environmental indicators commonly associated with flood risk, including:

• Rainfall
• Temperature
• Humidity
• Soil moisture
• River water levels
• Regional identifiers

After cleaning and preprocessing, the dataset is used to train ML classifiers.

---

## Workflow Summary

1. **Data Loading & Cleaning**
   Handling missing values, encoding categorical variables, scaling numeric fields.

2. **Exploratory Data Analysis (EDA)**
   Distribution plots, correlations, feature importance exploration.

3. **Feature Engineering**
   Transformation of skewed data, removal of redundant columns, creation of derived metrics.

4. **Model Training**
   Algorithms explored include:
   – Logistic Regression
   – Random Forest
   – XGBoost (best performing)

5. **Evaluation Metrics**
   – Accuracy
   – Precision
   – Recall
   – F1 Score
   – Confusion Matrix

6. **Model Export**
   The best model is saved as `xgboost_flood_classifier.pkl`.

---

## Results

The final XGBoost classifier demonstrated:

• High predictive performance
• Strong recall for high-risk flood zones
• Stable generalization on unseen data

Full metric breakdown is available in:
`Outputs/model_performance_summary.csv`

---

## Technologies Used

• Python
• Pandas
• NumPy
• Matplotlib / Seaborn
• Scikit-Learn
• XGBoost
• Jupyter Notebook


---

## Key Files

• `Flood complete workflow.ipynb` – Full pipeline notebook
• `Flood_prediction.ipynb` – Model prediction demo
• `xgboost_flood_classifier.pkl` – Trained model
• `flood project pdf.pdf` – Formal project documentation
• `model_performance_summary.csv` – Evaluation metrics

---

## How to Use

1. Clone the repository:

```
git clone https://github.com/aartisahu0027-ai/flood-prediction-ml-project.git
```

2. Open the notebook:

```
Notebooks/Flood complete workflow.ipynb
```

3. Run all cells to reproduce preprocessing, training, and evaluation.

4. To load the model:

```
pickle.load(open("Outputs/xgboost_flood_classifier.pkl", "rb"))
```


