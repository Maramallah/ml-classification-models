# Machine Learning Classification Models

Three supervised classification notebooks built with scikit-learn.

| Notebook | Data | Model | Result in the notebook |
|---|---|---|---|
| `KNN.ipynb` | Breast cancer (569 rows, 30 features) | SVM (RBF kernel, grid search) | 0.974 mean cross-validation accuracy |
| `LogisticRegression.ipynb` | Social Network Ads | Logistic Regression | 0.925 test accuracy, 0.857 F1 |
| `SVM and Neural network.ipynb` | Social Network Ads | K-Nearest Neighbors, K chosen by cross-validation | about 0.90 accuracy (best K = 5) |

Note: the files `KNN.ipynb` and `SVM and Neural network.ipynb` hold each other's model; the table follows what each file contains.

Each notebook covers loading, checking for missing values and duplicates, scaling, training, tuning and evaluation (confusion matrix and classification report).

## Tech

Python, pandas, NumPy, scikit-learn, Matplotlib.
