# Customer Churn Prediction: who should get the retention offer?

*Work in progress.*

## Business problem
A telecom company can offer a retention discount to a limited number of customers. Which customers should get it, and is it worth the cost?

## Data
About 7,000 customers from the IBM "Telco Customer Churn" sample dataset on Kaggle (contract, tenure, services, charges, churn). The data is not included in this repo.

- 7,043 customers; 26.5% churned. 11 new customers with a blank `TotalCharges` are set to 0 (not yet billed).
- Churn is concentrated in month-to-month contracts (42.7% vs 2.8% for two-year contracts).
- Baseline: always predicting "stays" gives 73.5% accuracy but catches 0% of churners, so evaluation focuses on recall and precision, not accuracy.

![Churn by contract](charts/churn_by_contract.png)

## Results so far
5-fold cross-validation on the training set (80% of customers), default 0.5 threshold:

| Model | ROC-AUC | Recall | Precision | Accuracy |
|---|---|---|---|---|
| Baseline (always "stays") | 0.50 | 0.00 | n/a | 0.735 |
| Logistic regression | 0.846 | 0.544 | 0.653 | 0.802 |
| Random forest | 0.845 | 0.506 | 0.673 | 0.804 |
| XGBoost | 0.847 | 0.527 | 0.668 | 0.805 |

All models are within 0.002 AUC of each other, so the simpler, more interpretable logistic regression is competitive with the tree models.
Fold-to-fold spread in ROC-AUC is about 0.01, larger than the gaps between models, so none of the three is clearly better.

![ROC and precision-recall curves](charts/roc_pr_curves.png)

**Class imbalance:** class weights raise recall from about 0.53 to 0.73-0.80 and lower precision from about 0.66 to 0.52-0.56, with no change in ROC-AUC. They only shift the operating point, so the threshold is chosen from business costs instead (next step).

## From prediction to decision
The data has no cost information, so the decision rests on stated assumptions (illustrative, in dollars): a retained customer keeps paying for 12 months, an offer retains 30% of would-be churners, and each offer costs $60.

- The best threshold is 0.28, which targets about 39% of customers and is worth about $35,200 per 1,000 customers, against $29,100 at the default 0.5 and $11,500 for offering to everyone.
- With a limited budget, targeting the top 20% of customers by risk captures 51% of churners (precision 68%).
- The value depends heavily on the offer's success rate: with a $60 offer it falls to about $1,700 per 1,000 customers at 10% success and reaches about $77,000 at 50%. The success rate should be measured in an A/B test before a full rollout.

![Net value by threshold](charts/cost_threshold.png)

## What drives churn (SHAP)
The most influential features in the XGBoost model are month-to-month contract, short tenure, higher monthly charges, no online security, fiber optic internet and no tech support. The same features lead in the logistic regression and random forest, so the picture does not depend on the model. SHAP shows what the model relies on, not what causes churn.

![SHAP summary](charts/shap_summary.png)

### Final test-set result (used once, threshold fixed beforehand)
- Test ROC-AUC 0.842 and PR-AUC 0.634, consistent with cross-validation.
- At the 0.28 threshold the model targets 40% of customers, catching 78% of churners (precision 52%), worth about $33,000 per 1,000 customers under the stated assumptions, against about $28,500 at the default 0.5 and about $9,500 for offering to everyone.
- With a limited budget, the top 20% of customers by risk captures 50% of churners (precision 66%).

**Notebook:** [churn.ipynb](churn.ipynb)

**Headline:** a logistic regression (test ROC-AUC 0.842) combined with a cost-based threshold targets 40% of customers and catches 78% of churners. Under stated assumptions this is worth about three and a half times as much as offering to everyone, but the value depends heavily on the offer's success rate, so the recommendation is to pilot it in an A/B test first.