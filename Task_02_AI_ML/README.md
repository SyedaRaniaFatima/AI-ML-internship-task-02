# Loan Approval Prediction Using Machine Learning

## 1. Project Title
**Loan Approval Prediction Using Machine Learning Algorithms**

## 2. Project Objective
The objective of this project is to develop and compare multiple machine learning classification models to predict whether a loan application will be Approved or Rejected.

The project focuses on data preprocessing, model development, performance evaluation, and hyperparameter tuning to identify the most effective classification algorithm for loan approval prediction.

## 3. Dataset Description
The project uses the **Loan Approval Prediction** dataset.

- **Total Records:** 4,269
- **Total Columns:** 13
- **Problem Type:** Binary Classification
- **Target Variable:** `loan_status`
- **Target Classes:** Approved and Rejected

The dataset contains financial and personal information about loan applicants.

### Main Features
- `no_of_dependents` – Number of dependents.
- `education` – Applicant's education status.
- `self_employed` – Whether the applicant is self-employed.
- `income_annum` – Annual income.
- `loan_amount` – Requested loan amount.
- `loan_term` – Loan repayment period.
- `cibil_score` – Applicant's credit score.
- `residential_assets_value` – Value of residential assets.
- `commercial_assets_value` – Value of commercial assets.
- `luxury_assets_value` – Value of luxury assets.
- `bank_asset_value` – Value of bank assets.
- `loan_status` – Loan approval decision.

## 4. Dataset Source
**Source:** Kaggle – Loan Approval Prediction Dataset.

The dataset was downloaded from Kaggle and used for training and evaluating the machine learning models.

*Note: Add the original Kaggle dataset URL here.*

## 5. Technologies Used
- Python 3.12
- Jupyter Notebook
- Machine Learning
- Data Analysis and Visualization
- Scikit-learn
- XGBoost

## 6. Libraries Used
The following Python libraries were used:

| Library | Purpose |
|---|---|
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Preprocessing, model training, evaluation, and tuning |
| XGBoost | Gradient boosting classification |
| Time | Measuring model training time |

## 7. Project Workflow

The project follows these steps:

1. **Data Loading:** Import the dataset using Pandas.
2. **Data Exploration:** Examine dataset dimensions, column names, data types, and target distribution.
3. **Data Cleaning:** Remove unnecessary spaces and check for missing values and duplicate records.
4. **Data Preprocessing:**
   - Encode categorical variables using One-Hot Encoding.
   - Scale numerical features using StandardScaler.
5. **Train-Test Split:** Divide the dataset into 80% training data and 20% testing data.
6. **Model Training:** Train six classification algorithms:
   - Logistic Regression
   - K-Nearest Neighbors (KNN)
   - Support Vector Machine (SVM)
   - Decision Tree
   - Random Forest
   - XGBoost
7. **Model Evaluation:** Evaluate models using accuracy, precision, recall, F1-score, and confusion matrices.
8. **Hyperparameter Tuning:** Apply RandomizedSearchCV with five-fold cross-validation to search for improved model parameters.
9. **Model Comparison:** Compare original and tuned model performance.
10. **Final Recommendation:** Identify the best-performing model based on evaluation results.

## 8. Major Findings

After training and evaluating six machine learning algorithms, XGBoost achieved the best results in the current experiment.

### Best Model: Tuned XGBoost

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 98.48% |
| Precision | 98.50% |
| Recall | 99.06% |
| F1-Score | 98.78% |

### Key Findings
- XGBoost achieved the highest test accuracy and F1-score among the evaluated models.
- Decision Tree and Random Forest also demonstrated strong classification performance.
- Hyperparameter tuning improved the F1-score of all six models.
- RandomizedSearchCV helped identify better parameter combinations through cross-validation.
- XGBoost was selected as the recommended model based on its overall predictive performance.

**Important:** These results are from the current notebook, which includes `loan_id` among the input features. This identifier should be removed and the models retrained before treating the results as final.

## 9. How to Run the Project

### Step 1: Clone or Download the Project
Download the project files and place them in one folder.

### Step 2: Install Python Dependencies

Open a terminal and run:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

### Step 3: Open Jupyter Notebook

Run:

```bash
jupyter notebook
```

### Step 4: Open the Notebook

Open:

`Task_02_Data_Analysis.ipynb`

### Step 5: Add the Dataset

Make sure `loan_approval_dataset.csv` is available in the location specified in the notebook. Update the dataset path if necessary.

### Step 6: Execute the Notebook

Run all notebook cells in sequence to:
- Load and preprocess the dataset.
- Train the six classification models.
- Evaluate model performance.
- Perform hyperparameter tuning.
- Compare the results and identify the best model.

## 10. Student/Author Name

** Name:** Syeda Rania Fatima

**Organization:** Devixo Solutions

**Task:** Task 02 – Machine Learning Model Building and Comparison

**Dataset** Loan Approval Prediction 
https://www.kaggle.com/datasets/architsharma01/loan-approval-prediction-dataset/data
