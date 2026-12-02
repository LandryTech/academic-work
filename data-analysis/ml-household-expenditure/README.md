# Predicting Household Expenditure

**Course:** Machine Learning · Wentworth Institute of Technology · Spring 2026
**Tools:** R (ranger, e1071, LiblineaR, caret, tree, class, doParallel)

A head-to-head comparison of five machine learning models on two problems from the same 8,000-household survey dataset:

1. **Regression:** predict a household's annual healthcare spending.
2. **Classification:** predict whether a household owns a car.

Every model is measured against a null baseline, tuned with cross-validation, and scored on a held-out 25% test set.

**Report:** [report.pdf](report.pdf) · **Source:** [report.Rmd](report.Rmd)

---

## Results

### Question 1: Healthcare Spending (Regression)

| Model | Test RMSE | Error Reduction vs. Null |
|---|---|---|
| Null (predict the mean) | $240.00 | n/a |
| **Random Forest** (500 trees, mtry = 20) | **$61.65** | **74%** |
| Radial SVM (on 7 PCA components) | $69.40 | 71% |
| Linear Regression (R² = 0.91) | $73.54 | 69% |
| Linear SVM (on 7 PCA components) | $96.67 | 60% |
| Decision Tree (10 leaves) | $119.13 | 50% |

### Question 2: Car Ownership (Classification)

| Model | Test Error Rate | Accuracy |
|---|---|---|
| Null (predict "No") | 23.8% | 76.2% |
| **Radial SVM** | **0.10%** | **99.9%** |
| Logistic Regression | 0.50% | 99.5% |
| Random Forest | 0.55% | 99.45% |
| Decision Tree | 1.50% | 98.5% |
| KNN (k = 3) | 2.70% | 97.3% |

---

## Key Takeaways

- **More complex isn't always better.** Linear Regression came within $12 of Random Forest. The data has strong linear structure, and the linear model could use the categorical features that the PCA-based SVMs could not.
- **Tuning beat defaults.** The default `mtry` rule suggested 6 predictors per split. An out-of-bag search from 2 to 20 found 20 worked best.
- **Validation held up.** Linear Regression's 10-fold CV RMSE ($73.15) nearly matched its test RMSE ($73.54), so it isn't overfitting.
- **Built for speed.** I swapped `randomForest` for `ranger` (multi-threaded C++), cutting training from over 2 minutes to about 15 seconds. I used `LiblineaR` for the linear SVM and PCA to shrink the inputs before the SVMs.
- **Near-perfect classification is a red flag, not a win.** Logistic regression hit perfect separation, which is a sign the dataset was generated with clean rules. Real-world data would not separate this cleanly.

---

## Data

`data/projectData.csv` is a course-provided, **fictional** household survey with 8,000 rows: housing details (rooms, floor, walls, roof, fuel), assets (car, fridge, phone, TV), and 12 spending categories (`exp_01` to `exp_12`). The healthcare target is `exp_06`.

## Running It

```r
install.packages(c("ranger", "e1071", "LiblineaR", "caret", "car", "tree", "class", "doParallel"))
rmarkdown::render("report.Rmd")
```
