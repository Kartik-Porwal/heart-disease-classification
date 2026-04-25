# Heart Disease Classification

This project is a beginner machine learning classification project where I used the Heart Disease dataset to predict whether a patient has heart disease (`target = 1`) or not (`target = 0`).

The project is built in a Jupyter Notebook and covers the full basic ML workflow:

- data loading
- exploratory data analysis
- model training
- model comparison
- hyperparameter tuning
- model evaluation
- feature importance interpretation

## Project Files

- `end-to-end-heart-disease-classification.ipynb` - main notebook containing the complete workflow
- `heart-disease.csv` - dataset used for training and evaluation

## Dataset Summary

- Rows: `303`
- Columns: `14`
- Target classes:
  - `0` = No heart disease
  - `1` = Heart disease
- Class distribution:
  - `0`: `138`
  - `1`: `165`
- Missing values: `0` in all columns

## Libraries Used

- Python
- NumPy
- pandas
- matplotlib
- seaborn
- scikit-learn

## Workflow

The notebook follows these steps:

1. Load and inspect the dataset
2. Perform exploratory data analysis using plots, crosstabs, and correlation analysis
3. Split the data into training and testing sets
4. Train multiple classification models
5. Compare baseline model scores
6. Tune models using `RandomizedSearchCV` and `GridSearchCV`
7. Evaluate the best model using classification metrics
8. Interpret logistic regression coefficients as feature importance

## Models Used

The following models were trained and compared:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Random Forest Classifier
- Linear SVC
- SVC

## Baseline Model Scores

Initial test-set accuracy scores from the notebook:

| Model | Score |
| --- | --- |
| Logistic Regression | `0.8852` |
| KNN | `0.6885` |
| Random Forest Classifier | `0.8361` |
| Linear SVC | `0.8689` |
| SVC | `0.7049` |

## KNN Tuning

KNN was tested across different values of `n_neighbors`.

- Maximum KNN test score: `75.41%`

## Hyperparameter Tuning

### Logistic Regression with RandomizedSearchCV

Best parameters:

- `solver = liblinear`
- `C = 0.23357214690901212`

Test score after randomized search:

- `0.8852`

### Random Forest with RandomizedSearchCV

Best parameters:

- `n_estimators = 210`
- `min_samples_split = 4`
- `min_samples_leaf = 19`
- `max_depth = 3`

Test score after randomized search:

- `0.8689`

### Logistic Regression with GridSearchCV

Best parameters:

- `solver = liblinear`
- `C = 0.20433597178569418`

Final tuned test score:

- `0.8852`

## Final Evaluation of Best Model

The best-performing model in this notebook is tuned Logistic Regression.

### Confusion Matrix

```text
[[25  4]
 [ 3 29]]
```

### Classification Report

```text
              precision    recall  f1-score   support

           0       0.89      0.86      0.88        29
           1       0.88      0.91      0.89        32

    accuracy                           0.89        61
   macro avg       0.89      0.88      0.88        61
weighted avg       0.89      0.89      0.89        61
```

### Cross-Validated Scores

Cross-validation was also used to evaluate Logistic Regression:

- Accuracy: `0.8447`
- Precision: `0.8208`
- Recall: `0.9212`
- F1-score: `0.8673`

## What I Learned From This Project

This project shows that I learned how to:

- work with a real tabular classification dataset using pandas
- perform basic exploratory data analysis before training models
- visualize class distribution and feature relationships
- separate features and target variables
- split data into training and test sets
- train multiple machine learning models using scikit-learn
- compare baseline model performance
- tune hyperparameters using `RandomizedSearchCV` and `GridSearchCV`
- evaluate a classification model using accuracy, precision, recall, F1-score, ROC-related metrics, confusion matrix, and classification report
- interpret logistic regression coefficients to understand feature impact
- build a complete end-to-end beginner ML notebook workflow

## How to Run

1. Open Jupyter Notebook in this project folder
2. Open `end-to-end-heart-disease-classification.ipynb`
3. Run the cells from top to bottom

## Author

Student machine learning project created to practice and demonstrate core ML workflow skills.
