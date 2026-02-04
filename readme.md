# Regression and K-Means Clustering Project

## Overview

This project contains two main tasks:

1. **K-Means Clustering**: Performs unsupervised clustering on a dataset to identify patterns and group similar data points.
2. **Linear Regression**: Analyzes portfolio data to identify trends between risk factors and returns, using statistical modeling and visualization.

The project is implemented in Python using Jupyter Notebooks for interactive analysis.

## Prerequisites

- Python 3.7 or higher
- Jupyter Notebook or JupyterLab
- Required Python libraries:
  - pandas
  - numpy
  - matplotlib
  - scikit-learn
  - statsmodels

## Installation

1. Ensure Python is installed on your system.
2. Install the required libraries using pip:

   ```
   pip install pandas numpy matplotlib scikit-learn statsmodels
   ```

3. Install Jupyter if not already installed:

   ```
   pip install jupyter
   ```

## Usage

1. Clone or download this repository to your local machine.
2. Navigate to the project directory.
3. Launch Jupyter Notebook:

   ```
   jupyter notebook
   ```

4. Open the desired notebook:
   - `K-means_clustering.ipynb` for the clustering analysis.
   - `regression_task.ipynb` for the regression analysis.

5. Run the cells in order to execute the code and view the results.

## Files Description

- `K-means_clustering.ipynb`: Jupyter notebook containing the K-means clustering implementation. It loads data from `Task2_Data_Clustering.txt`, standardizes features, applies K-means with 3 clusters, reduces dimensionality using PCA, and visualizes the clusters in a 2D plot.
- `regression_task.ipynb`: Jupyter notebook for linear regression analysis. It loads portfolio data from `Task3_Data_Process.csv`, trains a linear regression model, evaluates performance, and visualizes actual vs. predicted values with the trend line.
- `readme.md`: This file, providing project documentation.

## Data

The notebooks reference external data files:
- `Task2_Data_Clustering.txt`: Dataset for clustering (not included in this repository).
- `Task3_Data_Process.csv`: Portfolio data for regression (not included in this repository).

Ensure these files are available in the same directory as the notebooks for the code to run successfully.

## Results

- **Clustering**: The notebook generates a scatter plot (`clusters_plot.png`) showing the clustered data points in 2D space after PCA.
- **Regression**: The notebook outputs statistical summaries, evaluation metrics (R-squared, beta), and a visualization comparing actual and predicted portfolio returns.

## Contributing

This is an assessment project. For any questions or improvements, please refer to the code comments within the notebooks.

## License

[Specify license if applicable, e.g., MIT]