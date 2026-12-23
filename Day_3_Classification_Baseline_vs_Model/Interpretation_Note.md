# Day 3 — Interpretation Note

## Target
Predict whether a shop order will contain 3 or more units, from product, city, unit price, weekend flag and week-of-month, so the business could prepare stock and offer bulk deals for likely large orders.

## Method
- Split: 80/20 stratified, seed 42 (same as Day 2). Train 153, test 39 (28 small, 11 large).
- Baseline: always predict the most common training class (small).
- Model: Logistic Regression (L2, C=1.0, lbfgs, max_iter=1000, threshold 0.5, no class weights). Encoding and scaling fitted on training data only. No tuning on the test set.

## Results
| Model | Correct | Test accuracy |
|---|---|---|
| Baseline | 28/39 | 71.79% |
| Logistic Regression | 28/39 | 71.79% |

| | Predicted small | Predicted large |
|---|---|---|
| Actual small | 28 | 0 |
| Actual large | 11 | 0 |

Read row by row: of 28 small orders, 28 were predicted small and 0 large. Of 11 large orders, 11 were predicted small and 0 large.

## What the mistakes mean
The model makes only one kind of mistake: **false negatives**. All 11 large orders were called small. No predicted probability reached 0.5 (highest 0.48), so it never predicts "large".

**Which mistake costs more?** Assuming the prediction is used to prepare stock, a missed large order (false negative) costs more: it risks a stock-out, a delayed or lost sale and an unhappy customer. A false positive would mostly mean some extra stock held or an unnecessary bulk offer. This is an assumption; the dataset has no cost figures. So the model fails on exactly the more expensive mistake.

## Honest comparison
- The model **did not beat the baseline**. The margin is 0 points.
- 71.79% looks reasonable only because about 72% of orders are small.
- On training data, 5-fold cross-validation gave 69.89% for the model and 72.56% for the baseline. Out-of-fold ROC AUC was 0.55, close to random (0.50). The current features carry very little usable information about order size.
- With 39 test rows, one order is 2.56 points, and the 95% interval around 71.79% is roughly 56% to 83%. Even a gain of one or two orders would not have been meaningful.

## Limitations and next step
- Small synthetic dataset; the threshold of 3 units is an assumption.
- I would not use this model in the business.
- Next: collect more orders and more informative features (customer history, discounts, customer type). On Day 4, study precision, recall and the decision threshold using training data only. A lower threshold would catch some large orders but add false alarms.

## My conclusion
1. The model did not beat the baseline: both got 28 of 39 test orders right (71.79%).
2. Its only mistake is calling large orders "small". This happened for all 11 large orders, so recall on large orders is 0%.
3. I would not use it in the shop, because it never finds the orders it was built to find.

The target is also weak: product, city, price and date say little about how many units a customer will buy. Once an order is placed its quantity is already known, so a real use would need customer history to predict demand before ordering.
