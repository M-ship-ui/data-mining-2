# UCI Heart Disease Prediction

Classification and model comparison on the UCI Cleveland Heart Disease dataset (303 patients, 13 clinical features, target `num`: `0` = no disease, `1-4` = disease).

## Files

- `UCI_Heart_Disease_Colab.ipynb` — Structured Google Colab notebook with step-by-step preprocessing, repeated stratified cross-validation, hyperparameter tuning, and evaluation.
- `heart_disease_data_set.ipynb` — Executed notebook containing generated plots and outputs.
- `uci_model_comparison_results.csv` — Hold-out test metrics comparing Decision Tree, Naive Bayes, KNN, and ANN (MLP).
- `requirements.txt` — Python dependencies.

## Models Compared

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC | Specificity |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Decision Tree | 0.8689 | 0.8571 | 0.8571 | 0.8571 | 0.8712 | 0.8788 |
| Naive Bayes | 0.6885 | 0.6098 | 0.8929 | 0.7246 | 0.8474 | 0.5152 |
| KNN | 0.8689 | 0.8125 | 0.9286 | 0.8667 | 0.9324 | 0.8182 |
| ANN (MLP) | 0.8197 | 0.7576 | 0.8929 | 0.8197 | 0.9026 | 0.7576 |

## Setup & Usage

1. Install dependencies (or open either `.ipynb` file in Google Colab):
   ```bash
   pip install -r requirements.txt
   ```
2. Run the cells from top to bottom. You can upload `heartdisease.zip` / `processed.cleveland.data`, or cancel the upload prompt to download automatically from the UCI repository.
