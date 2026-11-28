# Simple Linear Regression: Radio Promotion Budget vs. Sales

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Statistics](https://img.shields.io/badge/Focus-Statistical%20Analysis-6f42c1)]()

A small applied statistics project exploring whether **radio promotion spend is linearly associated with sales**. The analysis uses Python and an Ordinary Least Squares (OLS) simple linear regression model.

---

## 1. Business Question

A marketing team wants to understand how radio promotion investment relates to sales.

**Question:** Is radio promotion budget a statistically significant predictor of sales in this dataset?

The project examines the relationship between:

- **Independent variable (X):** Radio promotion budget
- **Dependent variable (Y):** Sales

Other campaign fields in the dataset include TV promotion level, social media budget, and influencer category. They are explored during EDA but are not included as predictors in this simple linear regression model.

## 2. Dataset

The dataset, `marketing_sales_data.csv`, is included in this repository.

| Item | Description |
|---|---|
| Original observations | 572 rows |
| Columns | 5 |
| Missing-data rows | 3 |
| Rows used after removing missing values | 569 |
| Predictor | Radio |
| Target | Sales |

The three rows containing missing values were removed before modelling using `dropna()`.

## 3. Tools & Libraries

- **Python** – analysis
- **Pandas** – data loading and cleaning
- **Matplotlib** and **Seaborn** – exploratory visualisation and diagnostic plots
- **Statsmodels** – OLS regression and statistical inference
- **Jupyter Notebook** – interactive analysis

## 4. Analysis Workflow

1. **Load and inspect the data**
   - Review the dataset dimensions, columns, and sample records.
   - Identify missing values and inspect affected rows.
2. **Clean the data**
   - Remove the three observations containing missing values.
3. **Explore relationships**
   - Use pair plots and a scatter plot to inspect variable relationships.
   - Focus on the relationship between Radio and Sales.
4. **Fit the regression model**
   - Specify the model as `Sales ~ Radio`.
   - Fit an Ordinary Least Squares (OLS) model using Statsmodels.
5. **Interpret and diagnose**
   - Interpret the intercept, slope, p-value, and confidence interval.
   - Inspect residual plots, a residual histogram, and a Q-Q plot.

## 5. Model Results

The fitted model reports the following estimates:

| Metric | Result |
|---|---:|
| Intercept | 41.5326 |
| Radio coefficient (slope) | 8.1733 |
| 95% confidence interval for slope | 7.791 to 8.555 |
| p-value for slope | < 0.001 |

### Regression equation

```text
Predicted Sales = 41.5326 + (8.1733 × Radio Promotion Budget)
```

### Interpretation

- **Intercept (41.5326):** The model's estimated sales when the radio promotion budget is zero.
- **Slope (8.1733):** For each one-unit increase in radio promotion budget, the model estimates an average increase of approximately 8.1733 units in sales.
- **p-value (< 0.001):** There is strong statistical evidence that the slope differs from zero in this dataset.
- **95% confidence interval (7.791 to 8.555):** The interval is entirely positive, supporting a positive linear association.

The notebook interprets the budget and sales values in millions of dollars. Under that unit convention, a $1 million increase in radio promotion budget is associated with an estimated $8.1733 million increase in sales.

> **Important:** This is an association, not proof that increasing radio spend causes sales to increase. Other campaign factors may influence sales and are not controlled for in this one-predictor model.

## 6. Regression Assumption Checks

The notebook uses visual diagnostics to assess key assumptions:

| Assumption | Diagnostic used | What is assessed |
|---|---|---|
| Linearity | Scatter plot and regression line | Whether the relationship is approximately linear |
| Normality of residuals | Residual histogram and Q-Q plot | Whether residuals are approximately normally distributed |
| Homoscedasticity | Residuals-versus-fitted plot | Whether residual variance is reasonably constant |
| Independence | Study design and residual-pattern review | Whether observations can reasonably be treated as independent |

These plots help identify potential issues; they do not prove that every assumption is satisfied. In particular, independence depends substantially on how the data was collected and cannot be established from a residual plot alone.

## 7. Repository Structure

```text
Simple-linear-regression/
├── README.md
├── Simple linear regression.ipynb
└── marketing_sales_data.csv
```

- **Notebook:** Full Python workflow, visualisations, OLS output, and interpretation.
- **CSV:** Dataset used by the notebook.
- **README:** Project question, methods, results, and instructions.

## 8. How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/ankitt994/Simple-linear-regression.git
   cd Simple-linear-regression
   ```

2. Install the required libraries:

   ```bash
   pip install pandas matplotlib seaborn statsmodels jupyter
   ```

3. Open the notebook:

   ```bash
   jupyter notebook
   ```

4. In the notebook, update the CSV loading cell to use the repository-relative path:

   ```python
   data = pd.read_csv("marketing_sales_data.csv")
   ```

5. Run the notebook cells from top to bottom.

## 9. Key Learnings

- How simple linear regression models the relationship between one predictor and one continuous target.
- How to interpret regression coefficients in a business context.
- How OLS output, p-values, and confidence intervals support statistical inference.
- Why residual diagnostics are important when evaluating a regression model.
- Why statistical association should not automatically be interpreted as causation.

## 10. Scope & Limitations

- This is a **simple** linear regression with one predictor, not a multiple regression model.
- The analysis does not control for TV promotion, social media spend, influencer category, or other possible confounding factors.
- The model's statistical relationship should not be treated as a causal estimate or a complete marketing budget recommendation.
- The project is a guided learning exercise completed as part of the **Google Advanced Data Analytics Professional Certificate** learning journey on Coursera.

---

**Author:** [Ankit Tripathi](https://github.com/ankitt994)  
**Repository:** [Simple-linear-regression](https://github.com/ankitt994/Simple-linear-regression)
