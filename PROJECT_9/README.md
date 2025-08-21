# Equivariant Graph Neural Networks for Molecular Property Prediction

## Description
This project implements an **Equivariant Graph Neural Network (EGNN)** to predict molecular dipole moments using the QM9 dataset.  
Unlike standard GCNs, our model incorporates 3D atom positions and enforces rotational and translational equivariance, which is essential for learning from spatial molecular data.  

Our model combines two equivariant layers and one invariant readout layer. Trained on a subset of QM9, it achieved:  
- **Test R²:** 0.5633  
- **MAE:** 0.7200  
- **MSE:** 0.8787  

These results outperform baseline GCN models and demonstrate the benefits of incorporating geometric inductive biases.

## Folder Structure
- `resource/week13.ipynb`: Jupyter notebook with the full EGNN implementation, training, and evaluation
- `report/Project9_Report.pdf`: Final project report with results and discussion
- `README.md`: This file

## How to Run
1. Open `week13.ipynb` in Jupyter or Google Colab.  
2. Ensure the QM9 dataset is available or downloaded via the PyTorch Geometric dataset utilities.  
3. Run all cells to preprocess the data, train the EGNN, and reproduce the reported results.

## Authors
- Sajjad Khawari  
- Raghavan Poothathan  
- Ekaterina Blinova