# COE305 Machine Learning Projects

The two practical projects I did for Machine Learning (COE305) in the Fall 2026 semester at İstinye University. Each folder has the notebook and the report.

## Project 1: Validation, feature selection, PCA, clustering and ensembles

`project-1/` (November 2026). Five experiments on two UCI datasets.

| Task | Dataset | Topic |
|---|---|---|
| 1 | Spambase | Train/test split vs. K-fold cross-validation for a decision tree |
| 2 | Spambase | Feature selection |
| 3 | Spambase | PCA and its effect on different models |
| 4 | Wholesale Customers | K-Means clustering (with log transform) |
| 5 | Spambase | Decision tree vs. Random Forest, AdaBoost, Gradient Boosting and XGBoost |

- A single decision tree reaches about 91% accuracy but is not stable; K=5 or K=10 gives a more reliable estimate than K=3.
- Feature selection and PCA mostly did not improve accuracy on Spambase, and PCA hurt the tree models.
- K-Means with k=2 found two groups close to the real Horeca and Retail channels.
- XGBoost was the best model with **95.0% test accuracy and 0.937 F1**.

To run it, download `spambase.data` and `Wholesale customers data.csv` from UCI and put them next to the notebook.

## Project 2: ANN, SVM and CNN experiments

`project-2/` (December 2026). Controlled experiments where I changed one setting at a time (depth, width, activation, dropout, C and γ, feature selection vs. PCA, CNN filters and receptive field) and explained why the result changed.

| Task | Dataset | Final model | Test result |
|---|---|---|---|
| ANN classification | Dry Bean (7 classes) | 128-128, ReLU | acc 0.926, macro F1 0.937 |
| ANN regression | Concrete Compressive Strength | 64-64, tanh | RMSE 5.84 MPa, R² 0.869 |
| SVM | Ionosphere | RBF SVM, C = 10, 7 mutual-information features | acc 0.943, macro F1 0.935 |
| CNN | MNIST | Frozen CNN features + RBF SVM | acc 0.972 |

Some things I learned: extra depth did not help on small tabular data, sigmoid needed many more epochs than ReLU or tanh, dropout helped classification but caused underfitting in the small regression network, and removing weak features helped the RBF kernel more than PCA. The notebook downloads all datasets itself.

## Run

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost tensorflow openpyxl xlrd jupyter
jupyter notebook
```
