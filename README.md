# Iris-stats-significance-lab
PySpark analysis of Iris dataset for Lab 5 – t-tests, Cohen's d, p-values, and visualizations. Explores sepal length differences between species with hypothesis testing and exploratory stats.

### What’s Inside
- `Lab_5.ipynb` – Complete Jupyter notebook
- Implements:
  - Data loading + exploration (Iris dataset from UCI)
  - Hypothesis formulation (Setosa vs Versicolor, Versicolor vs Virginica)
  - Independent t-tests with p-values
  - Cohen's d for effect size
  - Visualizations: Scatter plots + species distributions
- Dataset: Built-in Iris (150 samples, 3 species, 50 each)

### Key Results
- Setosa vs Versicolor: t = -10.521, p < 0.0001, d = -2.104 (very large effect)
- Versicolor vs Virginica: t = -5.629, p < 0.0001, d = -1.126 (large effect)
- Clear evidence: Sepal lengths differ significantly between species
