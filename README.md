Good addition. For a project README, that dataset provenance is important. I'd revise the **Dataset Description** section to explicitly mention it.

---

# Sunscreen & Shampoo Formulation Analysis

## Overview

This project focuses on the analysis of Sunscreen and Shampoo formulations using machine learning techniques to predict product performance, sensory characteristics, and final product quality.

The study investigates relationships between ingredient compositions, instrumental testing measurements, sensory evaluations, and final formulation labels. Multiple regression and classification models were developed and compared to identify the most effective approaches for cosmetic product quality prediction.

The project was completed as part of an industrial machine learning internship focused on applying data science techniques to real-world formulation datasets. Results achieved in this project are summarized in the internship project outcomes. 

---

## Dataset Information

### Original Dataset

The original dataset provided for the internship was:

**SampleData_Instrumental_Sensory_Analysis.xlsx**

This dataset contained formulation compositions, instrumental testing measurements, sensory evaluation results, and final product quality labels for both Sunscreen and Shampoo products.

### Dataset Used in the Notebook

For model development and experimentation, the notebook uses:

**analysis.csv**

which was generated from the original Excel dataset and used as the primary working dataset throughout the project.

### Synthetic Data Notice

The dataset supplied during the internship was a **synthetic dataset generated from real-world formulation data**.

This approach allowed realistic industrial analysis while protecting proprietary product formulations and confidential business information. Although synthetic, the dataset preserved the statistical patterns, relationships, and structure of the original real-world data, making it suitable for machine learning experimentation and model development.

---

## Project Objectives

The primary objectives were:

1. Predict instrumental laboratory measurements from ingredient compositions.
2. Predict sensory evaluation outcomes.
3. Classify sensory characteristics into quality categories.
4. Predict final product quality labels (Fail, Average, Good).
5. Compare traditional machine learning algorithms with ensemble learning methods.

---

## Features Available

### Ingredient Composition Features

* Formulation ingredient percentages
* Product-specific ingredient variables
* Sunscreen-specific ingredients
* Shampoo-specific ingredients

### Instrumental Testing Features

* pH
* Viscosity
* Spreadability Index
* Absorption Time
* Drying Time
* Temperature Stability Score

### Sensory Evaluation Features

* Scent Pleasantness
* Scent Intensity
* Texture Feel
* Skin Feel Post-Use
* Color Uniformity
* Irritation Index
* Overall Sensory Score

### Product Quality Labels

* Fail
* Average
* Good

---

## Data Preprocessing

The following preprocessing pipeline was implemented:

* Product-wise dataset separation
* Missing value analysis
* KNN Imputation
* Feature scaling using StandardScaler
* Train-Test splitting
* Class imbalance handling using SMOTE
* Feature selection and exploratory data analysis

---

## Machine Learning Models

### Regression Models

* Linear Regression
* Ridge Regression
* ElasticNet Regression
* Random Forest Regressor
* XGBoost Regressor

### Classification Models

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Random Forest Classifier
* XGBoost Classifier

---

## Shampoo Formulation Analysis

### Instrumental Property Prediction

Best Result:

| Property  | Best Performance |
| --------- | ---------------- |
| Viscosity | R² = 0.10        |

**Finding:** Ingredient composition alone demonstrated limited predictive capability for most instrumental measurements. Linear models generally provided better generalization performance than ensemble methods. 

### Sensory Attribute Classification

Best Model: Random Forest

| Attribute          | Accuracy |
| ------------------ | -------- |
| Texture Feel       | 96.7%    |
| Skin Feel Post-Use | 96.3%    |
| Scent Intensity    | 95.2%    |
| Scent Pleasantness | 73.5%    |

### Final Product Classification

Overall Accuracy: ~95.5%

Class-wise Recall:

| Class   | Recall |
| ------- | ------ |
| Fail    | 97.7%  |
| Average | 95.1%  |
| Good    | 0%     |

The model achieved strong overall accuracy but struggled with the Good class due to severe class imbalance within the dataset. 

---

## Sunscreen Formulation Analysis

### Instrumental Property Prediction

Ingredient composition showed weak predictive relationships with instrumental measurements, similar to the shampoo dataset. 

### Sensory Classification

Best Results:

| Attribute          | Accuracy |
| ------------------ | -------- |
| Skin Feel Post-Use | 96.2%    |
| Texture Feel       | 95.5%    |
| Scent Pleasantness | 60.5%    |

### Final Product Quality Prediction

Best Model: XGBoost

| Metric              | Value |
| ------------------- | ----- |
| Test Accuracy       | 97.0% |
| Balanced Accuracy   | 94.4% |
| Good Product Recall | 88.9% |

Class-wise Recall:

| Class   | Recall |
| ------- | ------ |
| Fail    | 87.4%  |
| Average | 83.9%  |
| Good    | 88.9%  |

Unlike the shampoo dataset, the sunscreen dataset demonstrated stronger class separation and significantly better minority-class recognition. 

---

## Key Findings

* Ensemble methods consistently outperformed traditional machine learning models.
* Random Forest delivered excellent performance for sensory attribute prediction.
* XGBoost achieved the strongest final product quality classification results.
* Ingredient compositions alone were insufficient for accurately predicting most instrumental laboratory measurements.
* Sensory attributes showed stronger predictive relationships than instrumental measurements.
* Sunscreen quality prediction produced the strongest classification results of the entire formulation analysis project, achieving 97.0% accuracy and 94.4% balanced accuracy. 

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* XGBoost
* Imbalanced-Learn (SMOTE)
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Conclusion

This project demonstrates the application of machine learning in cosmetic formulation analysis. While instrumental properties were difficult to predict directly from ingredient compositions, sensory characteristics and final product quality labels were predicted with high accuracy. The results highlight the potential of machine learning as a decision-support tool for formulation scientists during product development and quality optimization.
