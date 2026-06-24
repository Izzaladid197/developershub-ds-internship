# Task 1: Exploring and Visualizing the Iris Dataset

## Objective
Practise core EDA: load a dataset, inspect its structure, summarize it, and visualize
relationships and distributions. No prediction — exploration only.

## Approach
- Loaded the Iris dataset via seaborn (150 rows, 4 numeric features, 3 species).
- Inspected structure with `.shape`, `.columns`, `.head()`, `.info()`, `.describe()`.
- Confirmed no missing values or duplicates.
- Built scatter plots, a pairplot, histograms, box plots, and a correlation heatmap
  using matplotlib and seaborn.

## Results & Insights
- The dataset is clean and balanced (50 samples per species).
- **Petal length and petal width** are strongly correlated and separate the species
  almost perfectly; *setosa* is fully distinct while *versicolor* and *virginica* overlap.
- **Sepal width** is the least discriminative feature.

## Files
`Task1_Iris_EDA.ipynb`
