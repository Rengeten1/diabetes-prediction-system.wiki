# Introduction

Here we describe the model we choose and the results we obtained by training the dataset on the selected model.

# Model Selection

In our case, we tested the Dataset on multiple scikit-learn models and choose the one with the best accuracy value. We also test on the models accuracy on different sizes of data. 

The models that were tested on the our data are:

- Classification models:

   - [LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)

   - [RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
   
   - [DecisionTreeClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html)

- Regression models:

   - [LinearRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html#sklearn.linear_model.LinearRegression)
  
   - [DecisionTreeRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeRegressor.html)

   - [RandomForestRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html)

### Test results

The model was trained on the data from the dataset in [Feature Engineering](https://mygit.th-deg.de/rk17196/ai-assistant-project-rownak-deb-kabya/-/wikis/Data/Feature-Engineering). Which was the full dataset feature engineered to run on the machine learning model.

Testing the models on the data it is found:

![lineplot-mae](uploads/68c297acca274f7a3faf8cdebeed54de/lineplot-mae.png)

The classification model with least Mean Absolute Error is **RandomForestClassifier** model and the Regression model with the least Mean Absolute Error is **DecisionTreeRegressor** model. On the other hand worst performing model was the **LinearRegression** model.

## Conclusion

Based on the outcome of the test, the best two models for classification and regression was chosen which were **RandomForestClassfier** and **DecisionTreeRegressor**. These models will be used in the main application to predict our target feature.