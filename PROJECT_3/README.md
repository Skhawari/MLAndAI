# Machine Learning for Cancer Detection Using Tumor-Educated Platelets

## Description

This project explores the potential of tumor-educated platelet (TEP) transcriptome profiles for detecting cancer presence and classifying cancer types. Using the dataset from Best et al. (2015), we trained and evaluated logistic regression and random forest models on both binary and multiclass classification tasks.

Performance was assessed using accuracy, confusion matrices, and AUC scores. We also conducted feature importance analyses and compared our top-ranked genes to those published in the original paper. All code was implemented in Python using scikit-learn and pandas.

## Folder Structure

- `/source/` – Jupyter notebook with the full pipeline and experiments  
- `/data/` – Original dataset (`GSE68086_TEP_data_matrix.txt`, `mmc3.xlsx`)  
- `/report/` – Final project report in PDF format  
- `README.md` – This file

## How to Run

1. Open the notebook in `/source/` using Google Colab or Jupyter.  
2. Place `GSE68086_TEP_data_matrix.txt` and `mmc3.xlsx` in the `/data/` directory.  
3. Run all cells to reproduce results for all four models.  
4. Evaluation metrics and plots will be shown in the notebook and saved to `/figures/`.

## Authors

- Ekaterina Blinova
- Raghavan Poothathan
- Sajjad Khawari