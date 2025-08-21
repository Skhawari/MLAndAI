# Non-Rigid 3D Reconstruction from 2D Trajectories (ForestJump)

## Description
This project implements and evaluates a geometric method for non-rigid structure-from-motion (NRSfM), following the approach of Sengupta and Bartoli (2024). The algorithm reconstructs time-varying 3D point clouds from 2D point trajectories using geodesic distances and alternating optimization.  
We applied the method to three datasets (Hulk, Seq_23, Seq_27). For the Hulk sequence with ground truth, the reconstruction achieved an RMSE of 385.65. The resulting 3D shapes are temporally coherent and reflect realistic object deformations.

## Folder Structure
- `resource/ForestJump_Code.ipynb`: Jupyter notebook with the full implementation and experiments
- `report/ForestJump_Report.pdf`: Final project report including results and discussion
- `README.md`: This file

## How to Run
1. Open `ForestJump_Code.ipynb` in Jupyter or Google Colab.
2. Ensure the dataset files (`Points2D_#.txt`, `K.txt` and ground truth if available) are placed in the correct working directory as required by the notebook.
3. Run all cells to reproduce the reconstruction results and visualizations.

## Authors
- Sajjad Khawari  
- Ekaterina Blinova  
- Raghavan Poothathan