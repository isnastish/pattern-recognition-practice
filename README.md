# Pattern recognition practical assignments

This repository contains the results of practical assignments for the course
"Pattern Recognition and Classical Machine Learning".

## Author
- Student: Yevtushenko O.V.
- Group: INZ-41s
- Institution: Sumy State University

## Repository structure
- `notebooks/` – Google Colab and Jupyter Notebook files;
- `data/` – training datasets;
- `models/` – trained models;
- `reports/` – reports and additional materials;
- `README.md` – project description;
- `.gitignore` – list of files that are not added to Git.

## Practical assignments
1. Google Colab, GitHub, and a first look at the data.
2. Exploratory analysis and data preparation.
3. First model and basic quality evaluation.
4. Mini-project "Comparison of classical classification models" (practical assignments 7–10) – folder `classification-mini-project/`.
5. Cluster analysis of handwritten digits (practical assignment 11).

## Practical assignment 1
**Topic:** Google Colab, GitHub, and a first look at the data.

The Iris dataset was used. The work included:
- creating the ML project structure;
- connecting Google Drive;
- loading and saving the dataset;
- exploring the table structure;
- obtaining descriptive statistics;
- plotting feature distributions;
- formulating a multiclass classification task.

[Open Notebook](notebooks/PR01_Yevtushenko_O.ipynb)

## Practical assignment 2
**Topic:** Exploratory analysis and data preparation.

The work included:
- creating a training dataset with controlled problems;
- analyzing missing values;
- finding and removing duplicates;
- correcting data types;
- standardizing categories;
- detecting anomalous values;
- filling missing values;
- plotting distributions and a correlation matrix;
- one-hot encoding of a categorical feature;
- encoding the target variable;
- creating training and test sets;
- checking class distribution;
- saving the prepared data.

[Open Notebook](notebooks/PR02_Yevtushenko_O.ipynb)

## Practical assignment 3
**Topic:** First model and basic quality evaluation.

The work included:
- creating training and test sets;
- building a DummyClassifier;
- building a decision tree;
- obtaining predictions;
- calculating accuracy, precision, recall, and F1-score;
- comparing train and test results;
- plotting a confusion matrix;
- analyzing incorrect predictions;
- saving the trained model.

### Main results
| Model | Accuracy test | F1-macro test |
|---|---:|---:|
| DummyClassifier | 0.333 | 0.167 |
| DecisionTree | 0.933 | 0.933 |

[Open Notebook](notebooks/PR03_Yevtushenko_O.ipynb)

## Practical assignment 11
**Topic:** Cluster analysis: can a computer sort handwritten digits on its own?

The work included:
- representing images as tables of numbers and measuring similarity;
- KMeans clustering and choosing the number of clusters;
- hierarchical clustering and comparing linkage methods;
- searching for groups and unusual objects with DBSCAN on a t-SNE map;
- evaluating cluster agreement with digits (ARI) and the savings in manual labeling;
- individual task, variant 1: is standardization needed?

### Main results
| Method | ARI |
|---|---:|
| KMeans, pixels | 0.669 |
| KMeans, after StandardScaler | 0.478 |
| Ward, pixels | 0.794 |
| KMeans, t-SNE map | 0.889 |
| DBSCAN, t-SNE map (eps = 2.5) | 0.888 |

[Open Notebook](notebooks/PR11_Yevtushenko_O.ipynb)
