# Project 2: Credit Default — Who Do You Lend To?

**Data:** 150,000 past borrowers (120,000 labeled and 30,000 unlabeled). Each has ten facts known at application, and the outcome is whether the borrower went 90+ days delinquent within two years.

## What I did

- **Cleaning:** I imputed 23,860 missing incomes with KNN, since they are missing at random given other features. I imputed 3,144 missing dependent counts with the median, since those are missing completely at random. Delinquency codes of 96 and 98 were treated as placeholders rather than real counts, and extreme revolving utilization was capped at 2.0.
- **Models:** logistic regression as the baseline and a random forest. All preprocessing was fit on the training split only.
- **Decision rule:** A missed default costs $1,000 and turning away a good customer costs $100, so I chose the approval threshold that minimizes total cost instead of using 0.5.

## Results

| Model | Validation ROC-AUC | Cost-minimizing threshold | Validation cost |
|-------|--------------------|---------------------------|-----------------|
| Logistic regression | 0.823 | 0.616 | $925,800 |
| Random forest | **0.851** | 0.528 | **$824,100** |

The random forest policy saves **$101,700 (11%)** and approves about 80% of the 30,000 new applicants.

![Cost vs threshold](figures/cost_vs_threshold.png)

## Files

- `project2.ipynb`: full analysis with outputs; writes `predictions.csv` (id, approve)
