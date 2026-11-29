# Bean Co – Regression Analysis (Codveda Level 2, Task 1)

Simple Linear Regression project built during the **Codveda Technologies Data Analytics Internship** (Level 2 – Intermediate).

**Business question:** Can we predict the **Order Value (EGP)** of a cafe order from the **Quantity** of items ordered?

---

## Objectives (from the task)

- Split the dataset into training and testing sets
- Fit a linear regression model using scikit-learn
- Interpret the coefficients and evaluate the model using R-squared and mean squared error

**Tools:** Python, pandas, scikit-learn

---

## Dataset

| Item | Details |
|---|---|
| File | `Bean_Co_Practice_.xlsx` |
| Sheet used | `Orders Data As a Table` |
| Rows | 40 orders |
| Period | 5 – 11 October 2026 |
| Branches | Cairo, Giza, Alexandria |
| Columns | Order ID, Date, Month, Branch, Item, Category, Quantity, Unit Price (EGP), Order Value |

**Data quality:** no missing values, no duplicate rows, no duplicate Order IDs.

---

## Project structure

```
├── Bean_Co_Practice_.xlsx                  # source data
├── Level2_Task1_Regression_Analysis.ipynb  # notebook (code + outputs)
├── Level2_Task1_Regression_Analysis.py     # same analysis as a Python script
└── README.md
```

---

## Approach

1. **Load** the orders table with pandas and rename the columns to snake_case.
2. **Check data quality** (missing values, duplicates) and confirm that `Order Value = Quantity × Unit Price`.
3. **Explore** the relationship: correlation between Quantity and Order Value = **0.917**.
4. **Split** the data: 80% training (32 rows) and 20% testing (8 rows), `random_state=42`.
5. **Fit** `LinearRegression` with `quantity` as the feature and `order_value` as the target.
6. **Evaluate** on the test set with R², MSE, RMSE and MAE.
7. **Extra:** add `unit_price` as a second feature to see how much the model improves.

---

## Results

**Model equation:**

```
Order Value = 54.89 × Quantity − 25.63
```

| Metric | Value |
|---|---|
| Coefficient (slope) | 54.89 |
| Intercept | −25.63 |
| R² (train) | 0.835 |
| R² (test) | 0.840 |
| MSE (test) | 1,873.5 |
| RMSE (test) | 43.3 EGP |
| MAE (test) | 36.9 EGP |
| Average order value | 207.9 EGP |

### Interpretation

- **Coefficient ≈ 54.89:** each extra item in an order increases the order value by about **55 EGP**. This is close to the average unit price (about 48 EGP), which makes business sense.
- **Intercept ≈ −25.63:** the model's starting point when Quantity = 0. It has no real business meaning because an order cannot contain zero items.
- **R² (test) = 0.84:** Quantity explains about **84%** of the variation in order value.
- **RMSE ≈ 43 EGP:** the typical prediction error, about 21% of the average order value.
- **Train R² (0.835) ≈ Test R² (0.840):** no sign of overfitting.

### Extra: adding Unit Price

| Model | Features | R² (test) | MSE (test) |
|---|---|---|---|
| Simple regression | quantity | 0.840 | 1,873.5 |
| Multiple regression | quantity + unit_price | 0.878 | 1,434.0 |

The result improves but is not perfect, because the true relationship is a **multiplication** (Quantity × Price) while linear regression can only **add** features.

---

## Limitations

- **Small dataset:** 40 orders over 7 days, so the test set has only 8 rows. Metrics can change noticeably with a different `random_state`, so treat them as indicative.
- **Calculated target:** `Order Value` is computed as Quantity × Unit Price, so this project mainly demonstrates the regression workflow rather than discovering a hidden business insight.
- **Single split:** cross-validation would give more reliable estimates with more data.

---

## How to run

1. Install the requirements:

   ```bash
   pip install pandas scikit-learn openpyxl jupyter
   ```

2. Keep `Bean_Co_Practice_.xlsx` in the **same folder** as the notebook/script.

3. Run the script:

   ```bash
   python Level2_Task1_Regression_Analysis.py
   ```

   or open the notebook:

   ```bash
   jupyter notebook Level2_Task1_Regression_Analysis.ipynb
   ```

---

## Next steps

- Collect more weeks of data and model by **item**, **category** and **branch**.
- Try other models (Random Forest, Gradient Boosting) and compare using cross-validation.

---

## Author

**Ziad Khalil** – Data Analysis Intern @ Codveda Technologies

#CodvedaJourney #CodvedaExperience #FutureWithCodveda #CodvedaProjects
