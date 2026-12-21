# Comparison of classical classification models

## Problem statement
Using a patient's clinical characteristics, determine whether the patient belongs to the class
with signs of heart disease. Binary classification with supervised learning on labeled data.
Positive class: 1 – signs of disease are present. Primary metric: F1 of the positive class,
additional metric: recall.

> The results of this educational mini-project are not a medical diagnosis.

## Dataset
Heart Disease (UCI Machine Learning Repository), file `data/heart_disease.csv`:
303 patients, 13 features (5 numeric, 8 categorical), target variable `target`
(164 – class 0, 139 – class 1), 6 missing values (`ca`, `thal`).

## Experiment protocol
- fixed train/test split (80/20, stratify, random_state=42);
- tuning only on train;
- StratifiedKFold (5 folds, shuffle, random_state=42);
- one final evaluation on test.

## Data preparation
- SimpleImputer;
- StandardScaler;
- OneHotEncoder;
- ColumnTransformer;
- Pipeline.

## Models studied
- Logistic Regression;
- k-NN;
- Gaussian Naive Bayes;
- LDA;
- QDA;
- SVM.

## Cross-validation comparison
| Model | Best parameters | CV F1 | CV ROC AUC |
|---|---|---:|---:|
| Logistic Regression | L2, C=10 | 0.836 | 0.900 |
| SVM | RBF, C=10, gamma=0.01 | 0.827 | 0.897 |
| k-NN | k=3, manhattan | 0.818 | 0.877 |
| LDA | – | 0.813 | 0.899 |
| QDA | reg_param=0.1 | 0.796 | 0.868 |
| GaussianNB | – | 0.750 | 0.877 |

## Final model and test result
The final model is logistic regression (L2, C=10), selected before opening the test set for the highest
CV F1 (0.836), higher recall, and the smallest spread across folds.
One-time evaluation on test: Accuracy = 0.869, Precision = 0.833, Recall = 0.893,
F1 = 0.862, ROC AUC = 0.962.
Saved Pipeline: `models/best_classifier.joblib`.

## How to run
Open Notebook `notebooks/PR04_Yevtushenko_O.ipynb` and run all cells in order.
The notebook works in Google Colab and locally.
