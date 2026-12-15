# Breast Cancer Clustering – Unsupervised Learning

## About the Project
In this project, I explored unsupervised learning algorithms using the Breast Cancer Wisconsin dataset.

Unlike supervised learning, the models were trained without target labels. The goal was to discover patterns and group similar samples based on their features.

## Dataset
- 569 samples
- 30 numerical features
- 2 original classes: Malignant and Benign

The target labels were not used during clustering and were only used for final evaluation.

## Algorithms
- K-Means
- Hierarchical Clustering
- DBSCAN
- PCA for dimensionality reduction and visualization

## What I Did
- Explored and prepared the dataset.
- Scaled numerical features.
- Applied PCA to visualize the data in 2D.
- Implemented and compared three clustering algorithms.
- Evaluated clustering results using Silhouette Score, Davies-Bouldin Index, ARI, and NMI.

## Technologies
Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, SciPy, Jupyter Notebook.

## How to Run
```bash
pip install -r requirements.txt
```
Open `unsupervised_learning.ipynb` in Jupyter Notebook and run the cells.

## Results
See the notebook for clustering visualizations, evaluation metrics, and algorithm comparisons.
