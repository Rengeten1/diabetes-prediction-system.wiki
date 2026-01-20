# Introduction

Here we describe the model we choose and the results we obtained by training the dataset on the selected model.

# Model Selection

The task is a binary classification problem, where the target variable diabetes indicates the presence (1) or absence (0) of diabetes.

Two machine learning models from scikit-learn were evaluated:

   - [RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
  
   - [LinearRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html#sklearn.linear_model.LinearRegression)

# Evaluation Metrics

Due to the two models being fundamentally different we used different sets of metrics for the models.

Linear Regression was evaluated using regression metrics:

- Mean Absolute Error (MAE)

- Mean Squared Error (MSE)

- Coefficient of Determination (R²)

These metrics assess how well the model approximates the target variable in a continuous space and serve only as a baseline performance reference.

Random Forest Classifier was evaluated using classification metrics:

- Accuracy

- Precision

- Recall

- F1-score

The dataset is highly imbalanced, with diabetes cases representing a small fraction of the population. Consequently, accuracy alone is insufficient. Greater emphasis was placed on recall, as false negatives (undiagnosed diabetes cases) pose a higher risk in healthcare contexts.

# Test results

The model was trained on the data from the dataset original dataset and outlier removed dataset which was the full dataset transformed to run on the machine learning model, the transformation process is explain in [Transformation](https://mygit.th-deg.de/rk17196/ai-assistant-project-rownak-deb-kabya/-/wikis/Transformation) 

Testing the models on the data it is found:

![metrics](uploads/599a028972fe06ceb73484dc370b04e6/metrics.png){width=900 height=321}

The dataset 0 is the original dataset and the dataset 1 is the outlier removed dataset.
The dataset 2 is the only fake rows dataset and 3 is the augmented dataset concatenating the original dataset (dataset 0) and fake dataset (dataset 2) together.

```python
Training Dataset 0

Linear Regressor - MAE: 0.154, MSE: 0.050, R²: 0.338
Random Forest - Acc: 0.969, Prec: 0.942, Rec: 0.673, F1: 0.785

Training Dataset 1

Linear Regressor - MAE: 0.107, MSE: 0.039, R²: 0.160
Random Forest - Acc: 0.973, Prec: 0.884, Rec: 0.498, F1: 0.637

Training Dataset 2

Linear Regressor - MAE: 0.161, MSE: 0.079, R²: 0.000
Random Forest - Acc: 0.913, Prec: 0.000, Rec: 0.000, F1: 0.000

Training Dataset 3

Linear Regressor - MAE: 0.155, MSE: 0.058, R²: 0.255
Random Forest - Acc: 0.960, Prec: 0.949, Rec: 0.561, F1: 0.705
```

# Discussion

Outlier removal dataset led to improved regression metrics, with a notable reduction in MAE. However, for the Random Forest Classifier, outlier removal significantly reduced recall, indicating a higher number of false negatives. This trade-off is particularly problematic in medical screening scenarios, where failing to identify patients with diabetes carries substantial risk.

Although accuracy slightly increased after outlier removal, the decline in recall and F1-score suggests that the classifier became less effective at detecting true diabetes cases.

# Conclusion

This study compared Linear Regression and Random Forest Classifier models for diabetes prediction using both original and outlier-removed datasets. While outlier removal improved regression performance, it adversely affected classification recall. Given the clinical importance of minimizing false negatives, the Random Forest Classifier trained on the original dataset provides the most appropriate balance between performance and patient safety.

With an accuracy of 97% and a recall of 69% on the original dataset, the model demonstrates strong predictive capability and is suitable for further validation and potential deployment in a healthcare decision-support setting.