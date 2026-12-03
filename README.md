# Customer Churn Prediction

Predicting which telecom customers are likely to leave, so the company can contact them before they go.

![What shifts churn risk](churn_drivers.png)

## Problem
Which customers are likely to churn, and what do they have in common?

## Data
- Source:[Telco Customer Churn on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (public sample data)
- Size: 7,043 customers, 21 columns
- Target:`Churn` (Yes/No). About 26.5% of customers churned.
- The data file isn't included in this repository. Download it from the link above and place it in a `data/` folder.

## Approach
1. **Cleaning:** 11 blank `TotalCharges` values all belonged to customers with zero tenure (not yet billed), so I set them to 0. I merged "No internet service" and "No phone service" into "No", because they repeated information already held in other columns.
2. **Exploration:** compared churn rates across contract, internet service, payment method and tenure.
3. **Split:** 80% training and 20% testing, stratified to keep the churn rate equal in both.
4. **Baseline:** predicting that nobody churns.
5. **Models:** logistic regression, decision tree and random forest, each tried with and without class balancing.
6. **Validation:** 5-fold cross-validation on the two strongest candidates.

## Results

*Why not accuracy alone?* 
About 73% of customers stay, so a model that predicts "nobody churns" scores about 73% accuracy and catches 0 churners. I therefore focused on recall (how many real churners we catch) and precision (how many flagged customers really leave).

| Model (test set) | Accuracy | Precision | Recall |
| Baseline (nobody churns) | 0.735 | n/a | 0.000 |
| Logistic regression | 0.807 | 0.659 | 0.564 |
| Logistic regression (balanced) | 0.739 | 0.505 | 0.781 |
| Decision tree (balanced) | 0.735 | 0.500 | 0.807 |
| Random forest (balanced) | 0.755 | 0.526 | 0.791 |

*Cross-validation (5 folds):*

| Model | Recall | Precision | Accuracy |
| Logistic regression (balanced) | **0.803 ± 0.017** | 0.513 ± 0.008 | 0.745 ± 0.006 |
| Random forest (balanced) | 0.785 ± 0.022 | 0.531 ± 0.012 | 0.759 ± 0.010 |

Chosen model: balanced logistic regression. It catches about 80% of churners, its scores vary less between folds, and its coefficients are easy to explain. The trade-off is precision of about 0.51, so roughly half of the customers it flags will not actually leave.

## Insight

Customers on month-to-month contracts are the highest churn risk. About 43% of them left, compared with about 3% of customers on two-year contracts, and tenure and contract length were the strongest signals in the model. Churn was also highest in the first year (about 47%), so early customers are the most exposed.

Customers on one- or two-year contracts and those with long tenure are the safest, with churn of about 11% and 3% on those contracts. Customers without internet service also churned least, at about 7%.

The company could offer new month-to-month customers an incentive to move to a one-year contract during their first year, and investigate why fiber optic customers leave more often than DSL customers.

## Limitations
- This is a single snapshot of 7,043 customers from a sample dataset. The results show associations, not causes, and the data doesn't say why customers left.
- `MonthlyCharges`, `TotalCharges` and `tenure` are tightly linked, so I didn't interpret their coefficients individually and focused on the overall pattern.
- The balanced model trades precision for recall. The right balance depends on the cost of a retention offer compared with the value of a lost customer, and I don't have those figures.

## Tools
Python, pandas, scikit-learn, matplotlib