# Data Storage

## Introduction
Data storage is critical for machine learning projects, we need to store our datasets, machine learning models and plots of metrics in a easy retrievable and fast way.

## Datasets
Our datasets are stored in the [data](https://mygit.th-deg.de/rk17196/ai-assistant-project-rownak-deb-kabya/-/tree/main/data) directory. All the Datasets are stored in csv file for being able to load the easily and fast.

```
 data
  ├── 01.1-outliers
  │   └── df_outlier_removed.csv
  ├── 01.2-fake
  │   └── diabetes_patients_fake.csv
  ├── 01-original
  │   └── diabetes_prediction_dataset.csv
  └── 02-transformed
      ├── df_augmented_transformed.csv
      ├── df_fake_transformed.csv
      ├── df_outlier_transformed.csv
      └── df_transformed.csv
```

## Model Files

The models are stored in [models](https://mygit.th-deg.de/rk17196/ai-assistant-project-rownak-deb-kabya/-/tree/main/models) directory as a joblib files.

```
models
├── augmented_linearregressor.joblib
├── augmented_randomforestclassifier.joblib
├── fake_linearregressor.joblib
├── fake_randomforestclassifier.joblib
├── original_linearregressor.joblib
├── original_randomforestclassifier.joblib
├── outlier_removed_linearregressor.joblib
├── outlier_removed_randomforestclassifier.joblib
└── voice_assistant_model.joblib
```
