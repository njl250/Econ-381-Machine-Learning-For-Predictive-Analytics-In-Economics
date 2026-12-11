# Project 3: Airline Tickets — What Will This Flight Cost?

**Data:** 200,000 flight offers between 16 large US airports in spring and summer 2022. 150,000 have a known base fare, and the task is to predict the fare for the other 50,000.

## What I did

- **Missing data:** Missing travel durations were recovered exactly from departure and arrival timestamps. Missing distances were imputed with KNN. Missing seats-remaining values were handled with a Heckman selection correction, because whether that field is missing is itself informative.
- **Feature engineering:** calendar patterns, routing statistics (number of stops, layovers, total segment distance), and booking class taken from the fare basis code.
- **Validation:** 5-fold cross-validation grouped by physical itinerary, so the same flight searched on different dates never appears in both the training and test folds.
- **Models:** a median baseline, OLS, Lasso, and a tuned XGBoost model (450 trees, depth 7, learning rate 0.1).

## Results

| Model | Test MAE |
|-------|----------|
| Median baseline | $147.38 |
| **XGBoost** | **$40.20** (R² = 0.905) |

Total trip distance is the most important feature by far, followed by whether the itinerary uses more than one carrier and by booking class.

![Permutation importance](figures/permutation_importance.png)

## Files

- `project3.ipynb`: full analysis with outputs; writes `predictions.csv` (id, price)
