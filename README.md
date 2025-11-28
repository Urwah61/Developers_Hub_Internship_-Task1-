# Developers_Hub_Internship_-Task1-

# Task 1: Exploring & Visualizing the Iris Dataset

## Author
**Urwah Imran**

---

## Objective
The goal of this task is to perform **exploratory data analysis (EDA)** on the Iris dataset. The task focuses on understanding the dataset, visualizing feature distributions, and identifying patterns among the species.

---

## Dataset
- **Source:** Seaborn library (`sns.load_dataset("iris")`)
- **Features:**
  - `sepal_length`
  - `sepal_width`
  - `petal_length`
  - `petal_width`
  - `species` (target variable)
- **Samples:** 150 rows, 5 columns

---

## Data Exploration & Preprocessing
1. **Basic Inspection**
   - Checked the shape of the dataset.
   - Listed column names.
   - Viewed first 5 rows.
   - Checked dataset info and data types.
   - Calculated summary statistics (mean, min, max, quartiles).

2. **Visualization**
   - **Scatter plot**: Petal length vs petal width, colored by species to visualize separability.
   - **Histograms**: Distribution of numeric features.
   - **Box plots**: Identify outliers in each feature.

---

## Key Observations
- The Iris dataset has three species: `setosa`, `versicolor`, and `virginica`.
- Petal dimensions (`petal_length` and `petal_width`) are more discriminative between species compared to sepal dimensions.
- Some features contain outliers, which are visible in the box plots.
- Histograms and scatter plots show clear clusters that can help in classification tasks.

---

## Usage
1. Install required libraries:
```bash
pip install pandas seaborn matplotlib
