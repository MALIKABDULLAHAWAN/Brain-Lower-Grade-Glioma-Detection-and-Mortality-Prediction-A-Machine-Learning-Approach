# Lower grade glioma: mortality prediction from clinical data

A notebook that predicts overall survival status (alive or deceased) from clinical records in a CPTAC 2020 brain tumour dataset, using random forests with scikit-learn.

## What the notebook does

1. Cleans the clinical table: replaces placeholder values, imputes gaps, one-hot encodes categories and scales numbers.
2. Trains a random forest, with and without class weighting.
3. Tries feature selection and engineered features, SMOTE for the class imbalance, and grid and randomised search.
4. Checks the model with 5-fold cross-validation and ROC and precision-recall curves.

## Read the results with care

The notebook reports accuracy between about 92% (cross-validation) and 100% (test split). These numbers do **not** show that the model can predict mortality:

- The features include overall survival months, which is only known after the outcome and leaks it.
- The dataset is small. The test split has 28 patients, only 3 of them deceased, so predicting "alive" for everyone already scores 89%.

A fair version would drop the survival-time columns, keep preprocessing inside the cross-validation folds and report recall on the deceased class.

## Run it

Open `MAIN.ipynb` in Jupyter or Colab. The data file (`brain_cptac_2020_clinical_data.csv`) is not included, so place your own copy beside the notebook.

Libraries: pandas, NumPy, scikit-learn, imbalanced-learn, matplotlib, seaborn.
