# Robustness of Machine Learning Models to Missing and Noisy Metabolomics Data

## Description

This project investigates how missing values and measurement noise affect machine learning performance in a binary classification task based on the MTBLS161 dataset (Armstrong et al., 2015). We simulate realistic data degradation and compare the robustness of logistic regression and random forest models. The goal is to evaluate preprocessing strategies such as mean imputation, KNN imputation, and complete-case removal across multiple data conditions.

The analysis is conducted using Python and scikit-learn. Performance is assessed using AUC scores, and the top 5 most important features are extracted and interpreted.

## Folder Structure

- `/source/` – Jupyter notebook with full pipeline and results  
- `/data/` – Original dataset (MTBLS161.xlsx)  
- `/report/` – Final PDF report  
- `/figures/` – AUC comparison plot and additional visuals  
- `README.md` – This file

## How to Run

1. Open the notebook in `/source/` using Google Colab or Jupyter.  
2. Make sure the Excel dataset `MTBLS161.xlsx` is placed in `/data/`.  
3. Run all cells to reproduce results for all 11 dataset variations.  
4. Final results and tables will be saved or printed in the notebook.

## Authors

- Ekaterina Blinova  
- Raghavan Poothathan
- Sajjad Khawari  