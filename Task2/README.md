# Bean Co – Time Series Analysis

**Codveda Technologies – Data Analytics Internship | Level 2 (Intermediate) – Task 2**

Analysis of Bean Co's **daily revenue**: plotting the series, identifying patterns, checking whether it can be decomposed, and smoothing it with a moving average.

**Tools:** Python, pandas, numpy, matplotlib (statsmodels is used only when there is enough data)

---

## Objectives

- Plot the time series data and identify patterns
- Decompose the series into trend, seasonality and residuals using statsmodels
- Perform moving average smoothing and plot the results

---

## Dataset

| Item | Details |
|---|---|
| File | `data/Bean_Co_Practice_.xlsx` |
| Sheet used | `Orders Data As a Table` |
| Rows | 40 orders, aggregated into **7 daily observations** |
| Period | 5 – 11 October 2026 (Monday to Sunday) |
| Series analyzed | Daily revenue (sum of Order Value, EGP) |

No missing days in the period.

---

## Approach

1. **Build the daily series:** group the orders by date (orders, items sold, revenue) and set a continuous daily index.
2. **Plot** the daily revenue with its average line and identify patterns.
3. **Decomposition check:** `seasonal_decompose` needs at least 2 full cycles. For daily data with a weekly cycle (`period = 7`) this means **14+ days**. The code checks this first and runs the decomposition only if the data is long enough.
4. **Moving average:** 3-day rolling mean (`rolling(window=3).mean()`) and a comparison plot.

---

## Results

### Daily revenue

| Date | Day | Revenue (EGP) | 3-day MA |
|---|---|---|---|
| 5 Oct | Monday | 1,735 | – |
| 6 Oct | Tuesday | 1,015 | – |
| 7 Oct | Wednesday | 1,125 | 1,291.7 |
| 8 Oct | Thursday | 970 | 1,036.7 |
| 9 Oct | Friday | 1,280 | 1,125.0 |
| 10 Oct | Saturday | 1,190 | 1,146.7 |
| 11 Oct | Sunday | 1,000 | 1,156.7 |

| Finding | Value |
|---|---|
| Average daily revenue | 1,188 EGP |
| Total revenue | 8,315 EGP |
| Highest day | Monday 5 Oct – 1,735 EGP |
| Lowest day | Thursday 8 Oct – 970 EGP |

![Daily revenue vs 3-day moving average](03_moving_average.png)

### Observations

- **Monday 5 Oct** is clearly the highest day, well above the others. It is the first day in the data, so it may be an opening-week effect, but one week is not enough to know.
- After day 1, revenue stays in a narrow band (970 – 1,280 EGP) with no clear direction.
- **The trend depends on one data point:** the slope is about **−61 EGP/day** with day 1 and about **+12 EGP/day** without it. This shows how unreliable a trend is with 7 points.
- The 3-day moving average settles around **1,100 – 1,150 EGP**, which suggests Bean Co's "normal" daily revenue, with Monday 5 Oct as an exceptional day.
- The first two moving-average values are empty because a 3-day window needs 3 days of history.

### Decomposition (trend / seasonality / residuals)

**Skipped by design.** The dataset has 7 observations, which is one weekly cycle, but statsmodels needs at least 2 (14 observations). Forcing it would create a "seasonal" component that is just a copy of this single week, which would be misleading. On a longer series, the same code runs unchanged and saves `02_decomposition.png`.

---

## Limitations

- **Only 7 days of data**, so trend and seasonality cannot be separated and no weekly pattern (for example weekends vs weekdays) can be confirmed.
- The decomposition step has not been run on this dataset for the reason above.

---

## Project structure

```
Task2/
├── README.md
├── Level2_Task2_Time_Series_Analysis.ipynb
├── 01_daily_revenue.png        # created when you run the notebook
├── 03_moving_average.png       # created when you run the notebook
└── data/
    └── Bean_Co_Practice_.xlsx
```

---

## How to run

1. Install the requirements:

   ```bash
   pip install pandas numpy matplotlib openpyxl jupyter
   # only needed if you run the decomposition on a series with 14+ days
   pip install statsmodels
   ```

2. Open the notebook and **update the file path** in the first cell so it points to the Excel file, for example:

   ```python
   df = pd.read_excel("data/Bean_Co_Practice_.xlsx", sheet_name="Orders Data As a Table")
   ```

3. Run all cells in order. The charts are saved next to the notebook, which is what the README image above uses.

---

## Next steps

- Collect several weeks of data, then run the decomposition with `period = 7`.
- Compare the three branches (Cairo, Giza, Alexandria) and weekdays vs weekends.

---

## Author

**Ziad Khalil** – Data Analysis Intern @ Codveda Technologies

#CodvedaJourney #CodvedaExperience #FutureWithCodveda #CodvedaProjects
