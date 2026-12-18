# Employee Performance Classification using Decision Tree

A machine learning project that classifies employees into one of three performance categories (**Excellent**, **Good**, **Needs Improvement**) using a Decision Tree classifier built with scikit-learn.

## Dataset

File: `souvik_decision_tree.xlsx` (2,000 records, 7 columns)

| Column | Description |
|---|---|
| `emp_id` | Employee ID (identifier only, not used for training) |
| `team` | Sales, Operations or Support |
| `targets_achieved_pct` | Percentage of targets achieved |
| `customer_rating` | Customer rating (valid range 1 to 5) |
| `attendance_pct` | Attendance percentage (valid range 0 to 100) |
| `training_hours` | Hours of training completed |
| `performance_category` | **Target:** Excellent / Good / Needs Improvement |

The data is imbalanced: about 56% Needs Improvement, 33% Good and 10% Excellent.

### Data quality issues handled
- 21 duplicate rows removed
- Team names written inconsistently (`SALES`, ` sales`, `Sales `) standardised
- Impossible values (customer ratings below 1 or above 5, attendance below 0% or above 100%) treated as missing
- Missing values in `team`, `customer_rating` and `training_hours` handled: `team` becomes "Unknown", numeric blanks are filled with training-set medians

## Workflow
1. Load and inspect the data
2. Clean the data
3. Explore it with charts (class counts, box plots by category)
4. Encode `team` with one-hot encoding
5. Split into 80% train and 20% test (stratified)
6. Train a baseline Decision Tree
7. Tune `max_depth`, `min_samples_leaf` and `criterion` with 5-fold GridSearchCV
8. Evaluate with accuracy, a classification report and a confusion matrix
9. Visualise the tree, the probability curve and feature importance
10. Predict the category for new employees

## Results
- **Test accuracy: about 98%** on 396 unseen employees
- The untuned tree scored 100% on training data (overfitting). Tuning reduced its depth from 12 to 4 with no meaningful loss in test accuracy
- **Feature importance:** targets achieved (0.46), customer rating (0.29), attendance (0.25). Training hours and team have almost no influence

## Tech stack
Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter Notebook

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
jupyter notebook Employee_Performance_Decision_Tree.ipynb
```
Keep `souvik_decision_tree.xlsx` in the same folder as the notebook. In Google Colab, upload it to the session first.

## Files
- `Employee_Performance_Decision_Tree.ipynb`: full analysis and model
- `souvik_decision_tree.xlsx`: dataset

## Author
Souvik
