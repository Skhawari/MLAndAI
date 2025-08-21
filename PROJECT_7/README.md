# Graph Convolutional Networks for Molecular Property Prediction

## Description

This project applies Geometric Deep Learning to predict molecular dipole moments using graph representations of molecules. We implemented a custom Graph Convolutional Network (GCN) using JAX, Flax, and Jraph, and trained it on a subset of the QM9 dataset.

Each molecule is modeled as a graph where atoms are nodes and chemical bonds are edges. Our model uses message-passing with learned \(\psi\) and \(\phi\) functions, followed by mean pooling and a regression head.  
We tested the model for equivariance and permutation invariance and evaluated its performance on dipole moment prediction.

Training and evaluation were performed on 1,000 molecules each for train/validation/test. Target normalization was essential for stable convergence.  
The final model was assessed using MSE, MAE, RMSE, and R².

## Folder Structure

/source/ – Jupyter notebook with full pipeline (data loading, model, training)

/data/ – QM9 subset (loaded using PyTorch Geometric)

/report/ – Final PDF report (written in LaTeX)

README.md – This file


## How to Run

1. Open the notebook `/source/GeometricDeepLearning.ipynb` using Jupyter or Google Colab.  
2. Ensure PyTorch Geometric, JAX, Flax, and Jraph are installed.  
3. The QM9 dataset will be automatically downloaded using PyG.  
4. Run all cells to train the GCN and evaluate predictions.  
5. The results and evaluation plots will be displayed and saved to `/figures/`.

## Authors

- Ekaterina Blinova  
- Raghavan Poothathan  
- Sajjad Khawari
