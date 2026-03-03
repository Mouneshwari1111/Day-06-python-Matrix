## This program performs **Exploratory Data Analysis (EDA)** on the California Housing dataset by analyzing relationships between features using correlation and visualization techniques.

### 🔹 1️⃣ Import Required Libraries

* **Pandas** → for handling data
* **Seaborn** → for advanced statistical plots
* **Matplotlib** → for plotting graphs
* **Scikit-learn** → to load the dataset
* 
### 🔹 2️⃣ Load the Dataset

The program loads the **California Housing dataset** using:

```python
fetch_california_housing(as_frame=True)
```

The dataset is stored as a Pandas DataFrame containing:

* Housing features (income, house age, rooms, etc.)
* Target variable (median house value)


### 🔹 3️⃣ Compute Correlation Matrix

```python
correlation_matrix = data.corr()
```

* Calculates Pearson correlation between all numerical features.
* Helps identify how strongly variables are related.
* Values range from -1 to +1.

Purpose:

* Detect strong relationships
* Identify multicollinearity
* Understand important features for prediction

### 🔹 4️⃣ Visualize Correlation with Heatmap

```python
sns.heatmap(...)
```
* Displays correlation values in a color-coded grid.
* Red → strong positive correlation
* Blue → strong negative correlation
* Numbers shown inside cells (formatted to 2 decimals)

This makes it easy to visually interpret feature relationships.

### 🔹 5️⃣ Create Pair Plot

```python
sns.pairplot(data, ...)
```

* Shows scatterplots for every pair of features.
* Diagonal plots show distribution using KDE.
* Helps observe:

  * Trends
  * Patterns
  * Outliers
  * Linear/non-linear relationships

## 🎯 Overall Purpose of the Program

The program performs **data exploration and visualization** to:

✔ Understand relationships between housing features
✔ Identify strongly correlated variables
✔ Prepare for feature selection before machine learning
✔ Detect patterns useful for building predictive models

> This program loads the California Housing dataset, computes feature correlations, and visualizes relationships using a heatmap and pair plot to perform exploratory data analysis before machine learning models.
