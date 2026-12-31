# Classification Models Compared

Three notebooks that train, tune and evaluate classic classification models on two problems: detecting malignant tumours and predicting whether a user will buy a product.

**Stack:** Python · scikit-learn · Keras · Pandas · Matplotlib · Seaborn

## Results

| Problem | Model | Test accuracy | Notebook |
|---|---|---:|---|
| Tumour diagnosis | SVM (RBF kernel, grid search) | **0.971** | `KNN.ipynb` |
| Tumour diagnosis | Neural network (Keras) | 0.965 | `KNN.ipynb` |
| Purchase prediction | Logistic Regression | **0.925** | `LogisticRegression.ipynb` |
| Purchase prediction | K-Nearest Neighbors (K = 5) | 0.900 | `SVM and Neural network.ipynb` |

> Two file names are swapped: `KNN.ipynb` holds the SVM and neural network, and `SVM and Neural network.ipynb` holds the KNN model.

## What each notebook covers

**Tumour diagnosis: SVM and neural network**
- Breast Cancer Wisconsin data: 569 samples and 30 features
- Correlation analysis to find the strongest features
- SVM tuned with a 16-combination grid search and 5-fold cross-validation (mean accuracy 0.974)
- Neural network tested with ReLU, sigmoid and tanh activations
- Side-by-side comparison using classification reports and ROC curves

**Purchase prediction: Logistic Regression**
- 400 users described by age, gender and estimated salary
- Scaling fitted on the training data only, to avoid data leakage
- Test F1 score of 0.857, with a 10-fold cross-validation accuracy of 0.825

**Purchase prediction: K-Nearest Neighbors**
- 60/20/20 split into training, validation and test sets
- K chosen by cross-validation
- Learning curve and overfitting check (0.917 training, 0.913 validation, 0.900 test)

## Getting started

```bash
pip install pandas numpy scikit-learn tensorflow matplotlib seaborn xlrd
```

The purchase data is included as `Social_Network_Ads(1).xls`, so update its path in the notebooks before running them. The tumour data is loaded from scikit-learn.
