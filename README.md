# Activity 5.01: Clustering Sales Data Using K-Means

This repository contains the solution notebook for **Activity 5.01: Clustering Sales Data Using K-Means** from *The Applied Artificial Intelligence Workshop*.

## Overview

The notebook uses the [Sales Transactions Dataset Weekly](https://archive.ics.uci.edu/ml/datasets/Sales_Transactions_Dataset_Weekly) (weekly sales of 811 products over one year) to group products with similar sales trends using the K-Means clustering algorithm.

## Contents

- `activity_5_01_kmeans_sales_clustering.ipynb` — fully executed Jupyter Notebook containing:
  1. Loading and inspecting the dataset
  2. Cleaning the DataFrame down to the normalized weekly sales columns
  3. Fitting a K-Means model with `k=8` clusters
  4. Retrieving cluster labels and merging them back with raw weekly sales data
  5. Aggregating sales by cluster to compute yearly average sales per cluster
  6. Elbow-method experiment across a range of `k` values to explore the optimal number of clusters

## How to run

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
jupyter notebook activity_5_01_kmeans_sales_clustering.ipynb
```
