# Model Training

## Introduction

Here we describe the models we chose and the results we obtained by training them on the dataset.

---

## Model Selection

The task is a binary classification problem, where the target variable `diabetes` indicates the presence (1) or absence (0) of diabetes. 

Two machine learning models from scikit-learn were evaluated:

- [RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
- [LinearRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html)

---

## Evaluation Metrics

Due to the two models being fundamentally different we used different sets of metrics for the models. 

**Linear Regression** was evaluated using regression metrics:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Coefficient of Determination (R²)

These metrics assess how well the model approximates the target variable in a continuous space and serve only as a baseline performance reference.

**Random Forest Classifier** was evaluated using classification metrics:
- Accuracy
- Precision
- Recall
- F1-score

The dataset is highly imbalanced, with diabetes cases representing a small fraction of the population.  Consequently, accuracy alone is insufficient.  Greater emphasis was placed on recall, as false negatives (undiagnosed diabetes cases) pose a higher risk in healthcare contexts.

---

## Test Results

The models were trained on multiple dataset configurations.  Both were transformed to be compatible with the machine learning models.  The transformation process is explained in [Transformation](https://mygit.th-deg.de/rk17196/ai-assistant-project-rownak-deb-kabya/-/wikis/Transformation).

Four datasets were evaluated: 

| Dataset | Description |
|---------|-------------|
| Dataset 0 | Original dataset |
| Dataset 1 | Outlier-removed dataset |
| Dataset 2 | Synthetic (fake) rows only |
| Dataset 3 | Augmented dataset (Dataset 0 + Dataset 2 combined) |

### Results

![metrics](uploads/d69e4f63791242e6412c37c816ca0ce3/metrics.png){width=900 height=321}

**Linear Regression**

| Dataset | MAE | MSE | R² |
|---------|-----|-----|-----|
| Dataset 0 | 0.154 | 0.052 | 0.358 |
| Dataset 1 | 0.108 | 0.039 | 0.164 |
| Dataset 2 | 0.162 | 0.081 | -0.000 |
| Dataset 3 | 0.154 | 0.058 | 0.255 |

**Random Forest Classifier**

| Dataset | Accuracy | Precision | Recall | F1-score |
|---------|----------|-----------|--------|----------|
| Dataset 0 | 0.969 | 0.952 | 0.685 | 0.797 |
| Dataset 1 | 0.972 | 0.883 | 0.510 | 0.647 |
| Dataset 2 | 0.912 | 0.000 | 0.000 | 0.000 |
| Dataset 3 | 0.961 | 0.956 | 0.557 | 0.704 |

---

## Discussion

Outlier removal led to improved regression metrics, with a notable reduction in MAE.  However, for the Random Forest Classifier, outlier removal significantly reduced recall, indicating a higher number of false negatives. This trade-off is particularly problematic in medical screening scenarios, where failing to identify patients with diabetes carries substantial risk.

Although accuracy slightly increased after outlier removal, the decline in recall and F1-score suggests that the classifier became less effective at detecting true diabetes cases.

The synthetic dataset (Dataset 2) performed extremely poorly, with the Random Forest Classifier achieving 0% precision, recall, and F1-score. This indicates that the synthetic data alone lacks the statistical patterns present in real data and is unsuitable for training. 

The augmented dataset (Dataset 3) did not improve classification performance compared to the original dataset. Recall decreased from 68.5% to 55.7%, suggesting that adding synthetic data diluted the predictive signal rather than enhancing it.

---

## Conclusion

This study compared Linear Regression and Random Forest Classifier models for diabetes prediction using both original and outlier-removed datasets.  While outlier removal improved regression performance, it adversely affected classification recall. Given the clinical importance of minimizing false negatives, the Random Forest Classifier trained on the original dataset provides the most appropriate balance between performance and patient safety. 

With an accuracy of 97% and a recall of 69% on the original dataset, the model demonstrates strong predictive capability and is suitable for further validation and potential deployment in a healthcare decision-support setting.

---

## Deployed Models

For the final application, Dataset 1 (outlier-removed) and Dataset 3 (augmented) were used.  Four models are deployed across four pages:

| Model File | Training Data |
|------------|---------------|
| `real_linearregressor.joblib` | Outlier-removed |
| `real_randomforestclassifier.joblib` | Outlier-removed |
| `augmented_linearregressor.joblib` | Augmented |
| `augmented_randomforestclassifier.joblib` | Augmented |