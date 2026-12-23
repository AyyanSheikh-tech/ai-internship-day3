# Day 3 — Classification I: Baseline vs First Model

**Task:** predict whether a shop order will contain 3 or more units (synthetic data).

## Result
| Model | Test accuracy (39 orders) | Recall on large orders |
|---|---|---|
| Baseline (majority class) | 71.79% | 0/11 |
| Logistic Regression | 71.79% | 0/11 |

The model did **not** beat the baseline. See `Interpretation_Note.md` for the analysis.

![Confusion matrix](confusion_matrix.png)

## Files
- `Day_3_Classification_I.ipynb` — code and outputs
- `cleaned_dataset.csv` — input data prepared on Day 2
- `results.csv`, `confusion_matrix.csv`, `confusion_matrix.png` — results
- `Interpretation_Note.md` — interpretation and conclusion

## Run
`pip install pandas scikit-learn matplotlib jupyter`, then run all cells in the notebook.
