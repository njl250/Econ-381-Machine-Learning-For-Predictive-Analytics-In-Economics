# ECON 381: Machine Learning for Predictive Analytics in Economics

Four applied data science projects from ECON 381 at Case Western Reserve University. They go from exploratory analysis to classification and regression with business costs attached, and finish with causal inference using double machine learning.

| # | Project | Question | Methods |
|---|---------|----------|---------|
| 1 | [One Season of European Football](project-1-european-football-season) | How big is home advantage, and do rest and crowds matter? | Data auditing, missingness analysis, feature engineering, hypothesis tests |
| 2 | [Credit Default: Who Do You Lend To?](project-2-credit-default-lending) | Approve or deny a new borrower? | KNN imputation, logistic regression, random forest, cost-optimized thresholds |
| 3 | [Airline Tickets: What Will This Flight Cost?](project-3-airline-fare-prediction) | Predict the base fare of 50,000 flight offers | Feature engineering, Heckman selection, grouped CV, XGBoost, permutation importance |
| 4 | [California Housing: What Is a Year of Age Worth?](project-4-housing-age-causal-effect) | The causal effect of home age on home value | OLS, polynomial controls, double machine learning (DoubleML) |

## Headline results

- **Football:** Home teams score 0.289 more goals per match than away teams (p < 0.01). Short rest does not lower win rates. The link between crowd size and results mostly disappears once stadium size is controlled for.
- **Credit:** A random forest with a cost-minimizing threshold cuts expected losses by **$101,700 (11%)** compared with logistic regression (ROC-AUC 0.851 vs. 0.823).
- **Flights:** Tuned XGBoost brings test MAE down from **$147 to $40** (R² = 0.905).
- **Housing:** The naive slope of $944 per year falls to **$234 per year** under double machine learning. Most of the apparent age premium is really location.

## How I used AI

These projects were built with an AI coding assistant, using a workflow of **intention → prompt → code → verify**. I made the modeling decisions: how to treat each kind of missing data, how to split the data, which model to keep, and which estimate to trust. I then verified the AI's output at every step. Examples:

- **Project 1:** I checked every cleaning step against row counts and date ranges, such as confirming that exactly 54 out-of-season rows were dropped.
- **Project 2:** I caught code that was evaluating performance on the training set instead of the validation set.
- **Project 4:** I caught the AI fitting imputation and scaling on the full dataset before cross-fitting, which would have leaked data. I moved those steps inside each fold.

Each notebook ends with a **Project Journey** that covers my planning, my verification steps, and what I learned.

## Running the notebooks

Each notebook loads its data directly from the course's public GitHub data repository, so no local data files are needed.

```bash
pip install -r requirements.txt
jupyter notebook
```

The notebooks were built in Google Colab and are saved with their outputs, so they can be read directly on GitHub. Projects 2 and 3 write a `predictions.csv` for the hidden test set.

## Author

Noah Leibowitz, Case Western Reserve University
