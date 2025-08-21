# Hyperbolic GCN for Molecular Property Prediction

This project is part of the course **Machine Learning and AI in the Life Sciences (SS25)** at Freie Universität Berlin.

We implemented a Hyperbolic Graph Convolutional Network (HGCN) using the Lorentz model to predict the dipole moment of molecules from the QM9 dataset. The model is built with **JAX**, **Flax**, and **Jraph**, and it extends the Euclidean GCN approach from Project 7 to hyperbolic geometry.

## Folder Structure

/source/ – Jupyter notebook with full pipeline (data loading, model, training)

/data/ – QM9 subset (loaded using PyTorch Geometric)

/report/ – Final PDF report (written in LaTeX)

README.md – This file


## How to Run

1. Open the notebook `/source/week12.ipynb` using Jupyter or Google Colab.  
2. Ensure PyTorch JAX, Flax, and Jraph are installed.  
3. The QM9 dataset will be automatically downloaded using PyG.  
4. Run all cells to train the GCN and evaluate predictions.  
5. The results and evaluation plots will be displayed.

## Authors

- Ekaterina Blinova  
- Raghavan Poothathan  
- Sajjad Khawari