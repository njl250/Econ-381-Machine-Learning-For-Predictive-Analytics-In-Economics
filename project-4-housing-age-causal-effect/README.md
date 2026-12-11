# Project 4: California Housing — What Is a Year of Age Worth?

**Question:** If the homes in a neighborhood were one year older and nothing else changed, how much would the median home value change?

**Data:** 1990 Census data for 20,640 California block groups.

## What I did

- **Data:** I dropped the 5.25% of rows missing the treatment (housing age), because imputing a treatment from the controls can bias a causal estimate. Missing controls were imputed with KNN inside each cross-validation fold. Skewed variables were log-transformed, and I noted that home values are capped at $500,001.
- **Controls:** geography (longitude, latitude, ocean proximity), income, and neighborhood scale (rooms, bedrooms, households).
- **Three estimators:** OLS with linear controls, OLS with degree-3 polynomial controls, and double machine learning with cross-fitted random forests.

## Results

| Estimator | Effect per year of age | Robust SE |
|-----------|------------------------|-----------|
| Raw slope, no controls | $944 | n/a |
| Linear OLS | $1,144 | $55.61 |
| Polynomial OLS (degree 3) | $1,309 | $52.30 |
| **Double ML (random forest)** | **$234** | $51.64 |

I trust the DML estimate because its out-of-fold fit is the best (R² of 0.79 on price and 0.53 on age). The parametric models can't capture sharp geographic boundaries, so they mistake the value of a location for an age premium.

![Three estimates](figures/three_estimates.png)

## Files

- `project4.ipynb`: full analysis with outputs, including residual diagnostics and robustness checks across nuisance learners
