# Codveda Data Analytics Internship – Level 2 (Intermediate)

Two Level 2 tasks completed during the **Codveda Technologies Data Analytics Internship**, both using the same business dataset: **Bean Co**, a cafe with branches in Cairo, Giza and Alexandria.

| Task | Topic | Main tools | Folder |
|---|---|---|---|
| Task 1 | Regression Analysis | pandas, scikit-learn 
| Task 2 | Time Series Analysis | pandas, matplotlib  

---

## Dataset

| Item | Details |
|---|---|
| File | `Bean_Co_Practice_.xlsx` (inside each task's `data/` folder) |
| Sheet used | `Orders Data As a Table` |
| Rows | 40 orders |
| Period | 5 – 11 October 2026 (7 days) |
| Columns | Order ID, Date, Month, Branch, Item, Category, Quantity, Unit Price (EGP), Order Value |

Data quality: no missing values, no duplicate rows, no duplicate Order IDs.

---

## Task 1 – Regression Analysis

**Question:** Can we predict the **Order Value (EGP)** from the **Quantity** of items in an order?

**Steps:** load and check the data → split into train (80%) and test (20%) → fit `LinearRegression` → interpret coefficients → evaluate with R² and MSE.

```
Order Value = 54.89 × Quantity − 25.63
```

| Metric | Value |
|---|---|
| Coefficient (slope) | 54.89 |
| Intercept | −25.63 |
| R² (train / test) | 0.835 / 0.840 |
| MSE (test) | 1,873.5 |
| RMSE (test) | 43.3 EGP |
| MAE (test) | 36.9 EGP |

- Each extra item adds about **55 EGP** to the order value.
- Quantity explains about **84%** of the variation in order value, with no sign of overfitting (train R² ≈ test R²).
- **Extra:** adding `unit_price` as a second feature raises test R² to **0.878** (MSE 1,434).

**Limitations:** only 40 orders (the test set has 8 rows), and `Order Value` is calculated as Quantity × Unit Price, so this mainly demonstrates the regression workflow.


---

## Task 2 – Time Series Analysis

**Question:** How does Bean Co's daily revenue behave over the week?

**Steps:** aggregate orders into daily revenue → plot and identify patterns → check whether decomposition is possible → smooth with a 3-day moving average.

| Finding | Value |
|---|---|
| Average daily revenue | 1,188 EGP |
| Highest day | Monday 5 Oct – 1,735 EGP |
| Lowest day | Thursday 8 Oct – 970 EGP |
| 3-day moving average (stabilizes around) | 1,100 – 1,150 EGP |

![Daily revenue vs 3-day moving average](Task2/03_moving_average.png)

- After the exceptional first day, revenue is fairly stable.
- The apparent trend depends on one data point: the slope is about **−61 EGP/day** with day 1 and about **+12 EGP/day** without it.
- **Decomposition (trend / seasonality / residuals)** with `statsmodels` needs at least 2 full cycles. With daily data and a weekly cycle that means **14+ days**, and this dataset has 7. The code checks this and skips the decomposition instead of producing misleading components. On a longer series, the same code runs unchanged.

**Limitations:** only one week of data, so no weekly pattern (for example weekends vs weekdays) can be confirmed.

Details: [`Task2/README.md`](Task2/README.md)

---

## Project structure

```
level2/
├── README.md
├── Task1/
│   ├── README.md
│   ├── Level2_Task1_Regression_Analysis.ipynb
│   └── data/Bean_Co_Practice_.xlsx
└── Task2/
    ├── README.md
    ├── Level2_Task2_Time_Series_Analysis.ipynb
    ├── 01_daily_revenue.png
    ├── 03_moving_average.png
    └── data/Bean_Co_Practice_.xlsx
```


## Author

**Ziad Khalil** – Data Analysis Intern @ Codveda Technologies

#CodvedaJourney #CodvedaExperience #FutureWithCodveda #CodvedaProjects
