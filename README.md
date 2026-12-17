# 🩺 Diabetes Risk Prediction

An end-to-end project covering **data analysis, data science and machine learning**: from raw data to a model that estimates diabetes risk.

## Pipeline
| Stage | What happens |
|---|---|
| Data quality | Detects impossible zero values and treats them as missing |
| Data analysis | Class balance, distributions, group medians, correlations |
| Data science | Stratified split, leakage-free preprocessing, permutation importance |
| Machine learning | 5 models compared with 5-fold cross-validation |
| Prediction | Risk estimate for a new patient |

## Dataset
[Pima Indians Diabetes](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database): 768 female patients (21+), 8 health measurements and 1 target (`Outcome`).

## Results
Best model by cross-validation: **Logistic Regression**

| Metric | Score |
|---|---|
| Cross-validation ROC AUC | 0.846 |
| Test ROC AUC | 0.814 |
| Test accuracy | 0.740 |
| Test recall (diabetes) | 0.48 |

## Key findings
- Glucose is the strongest signal (median 140 with diabetes, 107 without).
- Insulin is missing for 49% of patients and skin thickness for 30%.
- Simple models perform as well as more complex ones on this data.

## How to run
1. Clone or download this repository.
2. Install the requirements:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```
3. Download `diabetes.csv` from the dataset link and put it next to the notebook.
4. Run `jupyter notebook diabetes_prediction.ipynb`.

## Limitations
The low recall means many diabetes cases are missed, and the data covers one specific population. This is an educational project, **not a medical tool**.

## Author
**Youssef Atteya** · [GitHub](https://github.com/yusfmohamed) · [LinkedIn](https://linkedin.com/in/yusfatteya)
