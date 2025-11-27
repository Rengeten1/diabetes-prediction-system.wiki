# Introduction

Here we describe the model we choose and the results we obtained by training the dataset on the selected model.

# Model Selection

In our case, we tested the two Datasets on  scikit-learn models and choose the one with the best metric values. 

The models that were tested on the our data are:

- Classification models:

   - [RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
   
- Regression models:

   - [LinearRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html#sklearn.linear_model.LinearRegression)

### Test results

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

## Conclusion

This project developed a diabetes prediction system comparing Linear Regression and Random Forest Classifier on original and outlier-removed datasets.  The analysis revealed that while outlier removal improved regression metrics (MAE decreased by 30%), it significantly reduced classifier recall by 28%, increasing the risk of missing diabetes cases.  In healthcare applications, false negatives are more costly than false positives, making the original dataset more suitable for deployment.  The Random Forest Classifier achieved 97% accuracy with 69% recall on the original data, providing a reliable balance for clinical decision-making.  This model is ready for further validation and deployment.  🏥