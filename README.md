# E-commerce Delivery Delay Prediction

## Project Overview

This project explores the use of machine learning to predict late e-commerce deliveries at the time of purchase. Early identification of at-risk orders can help logistics teams and sellers improve delivery planning and customer satisfaction.

## Project Objectives

- Identify factors associated with delivery delays.
- Develop machine learning models to predict late deliveries.
- Compare classification models and evaluate their performance.
- Support early identification of at-risk orders.

## Dataset

The project uses the Brazilian E-Commerce Public Dataset by Olist, covering orders placed between 2016 and 2018.

- **Eligible orders:** 96,470
- **Number of predictors:** 18
- **Target variable:** Late or On Time
- **Late orders:** 6.77%

[Dataset Source - Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

**Dataset License:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## Methodology

### 1. Data Preparation

- Merging five datasets into an order-level dataset.
- Checking missing values, duplicates, and inconsistencies.
- Handling missing values using median imputation and an Unknown category.
- Applying IQR-based outlier removal to training data only.
- Performing feature engineering, one-hot encoding, and standardization.
- Preventing data leakage by excluding unavailable delivery information and identifiers.

### 2. Exploratory Data Analysis

The data was explored to understand variable distributions, relationships between predictors, and factors associated with late deliveries.

### 3. Machine Learning

Three classification models were developed and compared:

- Decision Tree
- Random Forest
- AdaBoost

An 80/20 train-test split and three-fold stratified cross-validation were used. F1-score was selected as the main model selection metric due to class imbalance.

---

## Model Performance

| Model | Validation Recall | Validation F1-score |
| --- | ---: | ---: |
| **Random Forest** | **57.80%** | **0.2563** |
| Decision Tree | 49.55% | 0.2404 |
| AdaBoost | 21.75% | 0.1766 |
| Baseline | 0.00% | 0.0000 |

Random Forest was selected based on its highest validation F1-score.

### Final Test Results

| Metric | Result |
| --- | ---: |
| Accuracy | 76.51% |
| Recall | 59.98% |
| Precision | 16.36% |
| F1-score | 0.2570 |
| Late orders correctly identified | 784 |

---

## Key Findings

- Promised delivery lead time was the most important individual predictor.
- Accuracy alone was misleading due to class imbalance.
- Random Forest identified approximately 60% of late orders in the test dataset.
- The relatively low precision indicates a considerable number of false alerts.

## Limitations and Future Improvements

- The dataset contains a small proportion of late deliveries.
- IQR-based outlier screening removed 25.33% of training orders.
- Additional logistics-related features may improve prediction performance.
- Further validation using more recent orders is recommended.

## Conclusion

Machine learning can support the early identification of potentially delayed e-commerce orders. Random Forest achieved the highest validation F1-score among the evaluated models. However, due to the high number of false alerts, the model is more suitable for human-reviewed screening than automated decision-making.

---

## Repository Contents

- `Ecommerce_Delivery_Delay_Prediction.ipynb` - Project implementation and analysis.
- `data/` - Five CSV datasets and source documentation.
- `README.md` - Project overview, methodology, and findings.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

## Academic Information

- **Course:** ISE 291 - Data Science
- **University:** King Fahd University of Petroleum and Minerals (KFUPM)
- **Team:** 1

This repository presents an academic team project as part of my individual GitHub portfolio.

**Portfolio Author: Wasayf Alhadhari**
