# Cardiovascular Disease Prediction

**Course:** STAT 432 | University of Illinois Urbana-Champaign | Summer 2026

## Project Overview

This project explores whether baseline health characteristics can help predict future cardiovascular disease (CVD) using data from the Framingham Heart Study.

The analysis combines exploratory data analysis, unsupervised learning, and supervised machine learning to identify risk patterns and compare predictive modeling approaches.

## Dataset

- **Source:** Framingham Heart Study
- **Original Dataset:** 11,627 observations and 39 variables
- **Final Dataset:** 4,434 baseline observations
- **Predictors:** 12 demographic, behavioral, and health-related variables
- **Outcome:** Whether a participant experienced CVD during follow-up
- **CVD Prevalence:** 26.1%

Predictors include age, sex, blood pressure, cholesterol, BMI, smoking behavior, diabetes, medication use, heart rate, and glucose.

## Methodology

### Data Preprocessing

- Filtered the dataset to include only baseline examinations
- Selected 12 predictors available at baseline
- Used a stratified 70/15/15 training, validation, and test split
- Handled missing values using training-set median imputation
- Standardized predictors for clustering and logistic regression
- Prevented preprocessing-related data leakage by fitting transformations on training data

### Unsupervised Learning

Applied K-means clustering to identify different baseline health profiles and examine whether these groups differed in future CVD rates.

### Supervised Learning

Developed and compared two classification models:

- Logistic Regression
- Gradient Boosting

Models were evaluated using accuracy, precision, recall, F1 score, ROC AUC, and log loss.

## Model Performance

### Validation Set Comparison

| Metric | Logistic Regression | Gradient Boosting |
|---|---:|---:|
| Accuracy | 0.738 | 0.738 |
| Precision | 0.493 | 0.494 |
| Recall | 0.214 | 0.249 |
| F1 Score | 0.298 | 0.331 |
| ROC AUC | 0.713 | 0.693 |
| Log Loss | 0.527 | 0.545 |

Logistic regression was selected as the final model based on its higher validation ROC AUC and lower log loss.

### Final Test Set Results

| Metric | Logistic Regression |
|---|---:|
| Accuracy | 0.743 |
| Precision | 0.518 |
| Recall | 0.253 |
| F1 Score | 0.340 |
| ROC AUC | 0.753 |
| Log Loss | 0.496 |

## Key Findings

- K-means clustering identified different baseline health profiles, but the two clusters had similar CVD rates of 25.8% and 26.4%.
- Logistic regression achieved better validation ROC AUC and log loss than gradient boosting.
- Age, sex, systolic blood pressure, and smoking status were among the predictors with the largest coefficient magnitudes.
- The final model demonstrated moderate discrimination but relatively low recall.
- Accuracy alone was insufficient for evaluating model performance due to class imbalance.

## Technologies Used

- Python
- Pandas
- Matplotlib
- scikit-learn
- Jupyter Notebook

## Repository Structure

- `final_project.ipynb` — Complete analysis, source code, and results
- `final_project.html` — Rendered notebook
- `final_project.pdf` — PDF version of the analysis
- `README.md` — Project documentation

## How to Run

Install the required Python libraries:

    pip install pandas matplotlib scikit-learn notebook

Obtain the Framingham Heart Study dataset and place `frmgham.csv` in the same directory as the notebook.

Launch Jupyter Notebook:

    jupyter notebook

Open `final_project.ipynb` and run all cells.

## Limitations and Future Work

The analysis uses baseline health characteristics and does not account for changes in participants' health over time.

Although the final model achieved a ROC AUC of 0.753, its low recall limits its suitability as a standalone screening tool.

Future improvements could include:

- Classification threshold optimization
- Class imbalance handling
- Hyperparameter tuning
- Additional health and behavioral predictors
- External model validation

This project is intended for educational and analytical purposes, not clinical use.

## Author

Zhiyou Liu

University of Illinois Urbana-Champaign

B.S. in Statistics, Minor in Computer Science

## Acknowledgments

ChatGPT was used to assist with debugging, organization, and writing refinement.
