# Coupon Acceptance Analysis

This project analyzes customer coupon acceptance behavior using the UCI in-vehicle coupon recommendation dataset. The work is contained in `coupon_analysis.ipynb` and explores which driver, passenger, timing, weather, and coupon-type factors are associated with accepting or rejecting a coupon.

## Project Goal

The notebook answers the assignment question: **Will the customer accept the coupon?**

The analysis uses summary statistics and visualizations to compare customers who accepted a coupon (`Y = 1`) with those who rejected it (`Y = 0`). It focuses especially on bar coupons and then performs an independent investigation of coffee house coupons.

## Dataset

The notebook expects the dataset at:

```text
data/coupons.csv
```

The dataset comes from the UCI Machine Learning Repository and was collected through an Amazon Mechanical Turk survey. Participants were shown driving scenarios and asked whether they would accept different coupon types.

Coupon categories include:

- Bar
- Coffee House
- Carry out & Take away
- Restaurant under $20
- Restaurant between $20 and $50

The target column is `Y`:

- `1`: coupon accepted
- `0`: coupon rejected

## Notebook Workflow

The notebook performs the following steps:

1. Imports the required Python libraries.
2. Loads the coupon dataset with pandas.
3. Checks for missing values.
4. Drops the `car` column and removes rows with missing values.
5. Calculates the overall coupon acceptance rate.
6. Visualizes coupon type counts.
7. Visualizes the temperature distribution.
8. Filters the dataset to bar coupons and compares acceptance rates across driver groups.
9. Builds hypotheses about drivers most likely to accept bar coupons.
10. Performs an independent analysis of coffee house coupon acceptance.

## Key Findings

### Overall Coupon Acceptance

The notebook calculates the overall proportion of accepted coupons by taking the mean of the `Y` column after cleaning the data.

### Bar Coupons

The bar coupon analysis suggests that acceptance is higher among drivers who:

- Visit bars more frequently.
- Are over age 25 and visit bars more than once per month.
- Do not have children as passengers.
- Are not widowed.
- Are under 30 and already visit bars more than once per month.

The strongest pattern found in the notebook is that frequent bar visitors are much more likely to accept bar coupons than drivers who rarely or never go to bars.

### Coffee House Coupons

The independent investigation explores coffee house coupons by:

- Coffee house visit frequency.
- Time of day.
- Age group.

The notebook finds that coffee house coupon acceptance is higher for customers who already visit coffee houses regularly. Acceptance also varies by time of day, with stronger rates around morning and early afternoon periods.

## Requirements

The notebook uses:

```text
matplotlib
numpy
pandas
seaborn
```

Install the dependencies with:

```bash
pip install matplotlib numpy pandas seaborn
```

## How to Run

1. Place `coupons.csv` in a `data/` folder at the project root.
2. Open `coupon_analysis.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
3. Run the notebook cells from top to bottom.

Example:

```bash
jupyter notebook coupon_analysis.ipynb
```

## Files

- `coupon_analysis.ipynb`: Main analysis notebook.
- `README.md`: Project overview and usage instructions.
- `data/coupons.csv`: Expected dataset location.

## Conclusion

The analysis indicates that coupon acceptance is strongly influenced by existing customer habits. Drivers are more likely to accept coupons for places they already visit, such as bars or coffee houses. For bar coupons, frequent bar visitors without children as passengers appear to be the most promising target group. For coffee house coupons, regular coffee house customers and certain times of day show stronger acceptance patterns.
