# COE305 Machine Learning Project

Practical project for Machine Learning (COE305), November 2026. The notebook runs five experiments on two UCI datasets.

| Task | Dataset | Topic |
|---|---|---|
| 1 | Spambase | Train/test split vs. K-fold cross-validation for a decision tree |
| 2 | Spambase | Feature selection |
| 3 | Spambase | PCA and its effect on different models |
| 4 | Wholesale Customers | K-Means clustering (with log transform) |
| 5 | Spambase | Decision tree vs. Random Forest, AdaBoost, Gradient Boosting and XGBoost |

## Results in short

- A single decision tree reaches about 91% accuracy but is not stable; K=5 or K=10 gives a more reliable estimate than K=3.
- Feature selection and PCA mostly did not improve accuracy on Spambase, and PCA hurt the tree models.
- On Wholesale Customers, K-Means with k=2 found two groups close to the real Horeca and Retail channels.
- XGBoost was the best model with **95.0% test accuracy and 0.937 F1**.

The full write-up is in `ml_project_report.pdf`.

## Run

Download `spambase.data` and `Wholesale customers data.csv` from the UCI Machine Learning Repository, put them next to the notebook, then:

```bash
pip install numpy pandas matplotlib scikit-learn xgboost jupyter
jupyter notebook ml_project.ipynb
```
