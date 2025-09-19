
# 📊 Data Analysis with Pandas & Visualization with Matplotlib

## 🎯 Objective

The goal of this project is to:

* Load and analyze a dataset using **Pandas**.
* Perform basic exploratory data analysis (EDA).
* Visualize insights using **Matplotlib** and **Seaborn**.

This project uses the **Iris dataset**, a well-known dataset in machine learning and statistics.

---

## 📂 Project Structure

```
├── data/                 # (optional) place your dataset here if using CSV
├── analysis.ipynb        # Jupyter Notebook with full analysis & visualizations
├── analysis.py           # Python script version of the notebook
├── README.md             # Project documentation
```

---

## 🛠️ Tools & Libraries

* [Python 3.12+](https://www.python.org/)
* [Pandas](https://pandas.pydata.org/)
* [Matplotlib](https://matplotlib.org/)
* [Seaborn](https://seaborn.pydata.org/)
* [scikit-learn](https://scikit-learn.org/) (for loading the Iris dataset)

Install dependencies with:

```bash
pip install pandas matplotlib seaborn scikit-learn
```

---

## 📌 Tasks Completed

### 1. Load & Explore Dataset

* Loaded the **Iris dataset** from scikit-learn.
* Inspected first rows with `.head()`.
* Checked dataset structure (`.info()`) and missing values.
* Cleaned dataset (handled missing values).

### 2. Basic Data Analysis

* Computed summary statistics (`.describe()`).
* Grouped data by **species** and calculated mean values.
* Identified interesting patterns:

  * *Setosa* has the smallest petals.
  * *Virginica* has the largest petal/sepal dimensions.
  * Petal size is a stronger differentiator than sepal size.

### 3. Data Visualization

Created the following plots:

* 📈 **Line Chart**: Sepal length & width across samples.
* 📊 **Bar Chart**: Average petal length per species.
* 📉 **Histogram**: Distribution of sepal length.
* 🔵 **Scatter Plot**: Sepal length vs. petal length (colored by species).

Each visualization includes:

* Titles
* Axis labels
* Legends

---

* **Scatter Plot: Sepal vs. Petal Length**

  ![scatter-example](https://matplotlib.org/stable/_images/sphx_glr_scatter_001.png)

---

## 🚀 How to Run

### Option 1: Jupyter Notebook

```bash
jupyter notebook analysis.ipynb
```

### Option 2: Python Script

```bash
python analysis.py
```

---

## ✅ Findings

* Petal features separate species more distinctly than sepals.
* Iris-setosa is unique with very small petals.
* Iris-virginica consistently shows the largest measurements.
* Scatter plots suggest strong potential for classification.

---
