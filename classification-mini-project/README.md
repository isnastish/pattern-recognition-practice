# Порівняння класичних моделей класифікації

## Постановка задачі
За клінічними характеристиками пацієнта визначити, чи належить він до класу з наявністю ознак
серцевого захворювання. Бінарна класифікація з навчанням за розміченими даними.
Позитивний клас: 1 – ознаки захворювання наявні. Основна метрика: F1 позитивного класу,
додаткова – recall.

> Результати навчального мініпроєкту не є медичним діагнозом.

## Набір даних
Heart Disease (UCI Machine Learning Repository), файл `data/heart_disease.csv`:
303 пацієнти, 13 ознак (5 числових, 8 категоріальних), цільова змінна `target`
(164 – клас 0, 139 – клас 1), 6 пропущених значень (`ca`, `thal`).

## Методика експерименту
- фіксований train/test split (80/20, stratify, random_state=42);
- підбір лише на train;
- StratifiedKFold (5 фолдів, shuffle, random_state=42);
- одноразове фінальне оцінювання на test.

## Підготовка даних
- SimpleImputer;
- StandardScaler;
- OneHotEncoder;
- ColumnTransformer;
- Pipeline.

## Досліджені моделі
- Logistic Regression;
- k-NN;
- Gaussian Naive Bayes;
- LDA;
- QDA;
- SVM.

## Порівняння за крос-валідацією
| Модель | Найкращі параметри | CV F1 | CV ROC AUC |
|---|---|---:|---:|
| Logistic Regression | L2, C=10 | 0.836 | 0.900 |
| SVM | RBF, C=10, gamma=0.01 | 0.827 | 0.897 |
| k-NN | k=3, manhattan | 0.818 | 0.877 |
| LDA | – | 0.813 | 0.899 |
| QDA | reg_param=0.1 | 0.796 | 0.868 |
| GaussianNB | – | 0.750 | 0.877 |

## Фінальна модель і test-результат
Фінальна модель – логістична регресія (L2, C=10), обрана до відкриття test за найвищим
CV F1 (0.836), вищим recall і найменшим розкидом між фолдами.
Одноразове оцінювання на test: Accuracy = 0.869, Precision = 0.833, Recall = 0.893,
F1 = 0.862, ROC AUC = 0.962.
Збережений Pipeline: `models/best_classifier.joblib`.

## Запуск
Відкрити Notebook `notebooks/PR04_Yevtushenko_O.ipynb` у Google Colab і послідовно виконати всі комірки.
