# Shape-from-Template 3D Reconstruction (Hulk Dataset)

## Description
This project implements a shape-from-template (SfT) method for non-rigid 3D reconstruction on the Hulk dataset. The pipeline leverages a known 3D template and enforces inextensibility constraints to recover time-varying 3D shapes from 2D keypoints.  
We use convex optimization (second-order cone programming) to estimate per-point depths along sightlines. Quantitative evaluation with RMSE shows sub-centimeter accuracy in most frames (min 3.00 mm, max 22.10 mm), and visualizations confirm that the reconstructed shapes closely follow ground-truth deformations.

## Folder Structure
- `resource/Assignment5.ipynb`: Jupyter notebook with the full SfT implementation and experiments
- `report/project5_report.pdf`: Final project report with results, visualizations, and discussion
- `README.md`: This file

## How to Run
1. Open `Assignment5.ipynb` in Jupyter or Google Colab.
2. Place the Hulk dataset files (2D keypoints, camera intrinsics, and template frame) in the working directory as required by the notebook.
3. Run the notebook cells to reproduce the reconstruction, RMSE evaluation, and visualizations.

## Authors
- Sajjad Khawari  
- Ekaterina Blinova  
- Raghavan Poothathan