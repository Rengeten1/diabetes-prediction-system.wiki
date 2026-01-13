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

![metrics](uploads/787ab8a5f619e3ab5b6c68d834511d47/metrics.png)

The dataset 0 is the original dataset and the dataset 1 is the outlier removed dataset.

```python
Training Dataset 0

Linear Regressor - MAE: 0.153, MSE: 0.050, R²: 0.345
Random Forest - Acc: 0.970, Prec: 0.940, Rec: 0.690, F1: 0.796

Training Dataset 1

Linear Regressor - MAE: 0.107, MSE: 0.039, R²: 0.168
Random Forest - Acc: 0.972, Prec: 0.897, Rec: 0.496, F1: 0.639
```

# Discussion

Outlier removal dataset led to improved regression metrics, with a notable reduction in MAE. However, for the Random Forest Classifier, outlier removal significantly reduced recall, indicating a higher number of false negatives. This trade-off is particularly problematic in medical screening scenarios, where failing to identify patients with diabetes carries substantial risk.

Although accuracy slightly increased after outlier removal, the decline in recall and F1-score suggests that the classifier became less effective at detecting true diabetes cases.

# Conclusion

This study compared Linear Regression and Random Forest Classifier models for diabetes prediction using both original and outlier-removed datasets. While outlier removal improved regression performance, it adversely affected classification recall. Given the clinical importance of minimizing false negatives, the Random Forest Classifier trained on the original dataset provides the most appropriate balance between performance and patient safety.

With an accuracy of 97% and a recall of 69% on the original dataset, the model demonstrates strong predictive capability and is suitable for further validation and potential deployment in a healthcare decision-support setting.