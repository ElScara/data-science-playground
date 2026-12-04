# Employee Turnover Prediction and Retention Decision Support

An end-to-end Python machine learning project combining exploratory data analysis, unsupervised segmentation, supervised classification, hyperparameter optimisation, model selection and employee retention prioritisation. The project illustrates how predictive analytics can inform workforce planning and decision-making in an Industrial Engineering context.

## Repository Contents

- [Employee_Turnover_Prediction.ipynb](Employee_Turnover_Prediction.ipynb): Complete analytical workflow in a Jupyter/Colab notebook. Execution outputs have been cleared in the GitHub copy; code and explanatory Markdown are retained.
- [HR_comma_sep.csv](HR_comma_sep.csv): Original anonymised HR dataset (14999 observations).
- [requirements.txt](requirements.txt): Dependency versions from the completed Colab run.

The consolidated trained model bundle, full notebook with saved visualisations, and employee-level risk assessments are retained separately in a private project archive rather than published here.

## Project Objectives

1. Examine associations between employee attributes and historical turnover.
2. Identify common profiles among employees who left using K-Means clustering.
3. Train and compare Logistic Regression, Random Forest and Gradient Boosting classifiers.
4. Examine class imbalance and evaluate SMOTE within cross-validation pipelines.
5. Optimise and select a model using predictive performance, probability quality and computational efficiency.
6. Translate predicted turnover probabilities into operational risk categories and proposed retention actions.

## Data and Preprocessing

The original dataset contains 14999 records and 10 columns, including satisfaction, performance evaluation, project count, monthly hours, tenure, work accidents, promotions, department, salary and a binary departure target (`left`).

The project identifies 3008 exact duplicate rows and removes them, leaving 11991 observations. This is a documented analytical assumption because the dataset has no unique employee identifier. A stratified 80/20 train/test split is used, with `random_state=123`; the independent test set is reserved until final model evaluation.

Categorical variables are one-hot encoded. The supervised modelling experiments compare with- and without-SMOTE approaches. Where SMOTE is used in cross-validation, preprocessing and oversampling are applied within each training fold.

## Methodology

### Exploratory analysis

The study evaluates turnover across project workload, tenure, salary, department and promotion status, alongside correlations and the distributions of satisfaction, performance evaluations and working hours. Observational associations are not interpreted as causal relationships.

### Employee segmentation

K-Means clustering is fitted to historical leavers using `satisfaction_level` and `last_evaluation`. Elbow and silhouette analysis support **3 clusters**, subsequently profiled using working hours, projects, tenure and promotion history.

### Predictive modelling

The three candidate algorithms are:

- Logistic Regression
- Random Forest
- Gradient Boosting

Fivefold stratified cross-validation evaluates accuracy, precision, recall, F1, ROC AUC and average precision. Random Forest and Gradient Boosting are further optimised using `RandomizedSearchCV`, with average precision as the tuning objective.

The final model is selected using a weighted multi-criteria decision matrix incorporating recall, average precision, accuracy, Brier score and mean fit time, followed by sensitivity analysis. The selected binary classification threshold is **0.65**.

## Independent Test Results

**Selected classifier:** Optimised Gradient Boosting

| Metric | Test result |
| --- | ---: |
| Accuracy | 0.9804 |
| Precision | 0.9655 |
| Recall | 0.9146 |
| F1 score | 0.9394 |
| ROC AUC | 0.9805 |
| Average precision | 0.9577 |
| Brier score | 0.0185 |
| Log loss | 0.0841 |

At the chosen threshold, the test confusion matrix records **1988 true negatives, 13 false positives, 34 false negatives and 364 true positives**.

These results are based on a held-out subset of the same historical dataset, not on an external or prospective deployment sample.

## Retention Risk Framework

Predicted departure probabilities are grouped into four categories:

| Risk zone | Probability |
| --- | --- |
| Safe | Below 20% |
| Low Risk | 20% to below 60% |
| Medium Risk | 60% to 90%, inclusive |
| High Risk | Above 90% |

On the independent test set, the Medium and High Risk groups collectively contain **379 of 2399 employees**, including **365 of the 398 observed departures**. This provides a retrospective illustration of prioritisation, not evidence that retention interventions will prevent turnover.

Cluster profiles inform proposed actions such as workload assessment, career development conversations and role-alignment reviews. Strategies are hypotheses for investigation and should be evaluated through employee consultation and appropriately controlled interventions.

## Technologies

Python, pandas, NumPy, SciPy, scikit-learn, imbalanced-learn, matplotlib, seaborn, joblib and Google Colab.

## Running the Notebook

1. Open [the notebook](Employee_Turnover_Prediction.ipynb) in Jupyter or Google Colab.
2. Install dependencies: `pip install -r requirements.txt`.
3. Place `HR_comma_sep.csv` at `/content/HR_comma_sep.csv` in Colab, or update the initial `pd.read_csv` path when running locally.
4. Execute the analysis cells sequentially.
5. The final persistence section mounts Google Drive and exports private artefacts. This optional section requires a Google Colab session with Drive access and can be skipped for reproducing the analysis itself.

Hyperparameter search can be computationally expensive. Timing-dependent model-selection scores can vary across machines and executions.

## Limitations

- Exact-duplicate removal may exclude distinct employees with identical recorded characteristics.
- The dataset contains no stable employee identifier or reliable prediction timestamp, limiting real-world deployment assumptions.
- Model selection and threshold analyses reuse training-fold predictions, so some internal evaluation is subject to selection effects.
- K-Means segmentation is exploratory and was developed using historical departures, including records later used in the classifier's test split. It does not establish independently validated employee archetypes.
- The results require prospective or external validation, calibration and fairness monitoring before operational use.
- The retention recommendations are observational and should not be used as the sole basis for employment decisions.

## Intended Use

Educational and portfolio demonstration of machine learning and Industrial Engineering decision-support methods. Not a production HR decision system. Employee-level risk outputs and private model archives are intentionally excluded from this public repository.
