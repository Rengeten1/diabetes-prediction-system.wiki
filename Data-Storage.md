# Data Storage

## Introduction

Data storage is critical for machine learning projects. We need to store our datasets, machine learning models, and plots of metrics in an easily retrievable and fast way. This document outlines the organization and usage of all data assets in this project.

## Datasets

Our datasets are stored in the [data](https://mygit.th-deg.de/rk17196/ai-assistant-project-rownak-deb-kabya/-/tree/main/data) directory.  All datasets are stored in CSV format for easy loading and compatibility with pandas and other data processing libraries.

### Directory Structure

```
data
├── 01-fake
│   └── diabetes_patients_fake.csv
├── 01-original
│   └── diabetes_prediction_dataset.csv
├── 02-preprocessed
│   └── df_outlier_removed.csv
└── 03-transformed
    ├── df_augmented_orginal_transformed.csv
    ├── df_fake_transformed.csv
    ├── df_original_transformed. csv
    └── df_preproccesed_transformed.csv
```

### Dataset Descriptions

| Directory | File | Description |
|-----------|------|-------------|
| `01-fake` | `diabetes_patients_fake.csv` | Synthetic data generated from the original dataset |
| `01-original` | `diabetes_prediction_dataset.csv` | Raw original diabetes prediction dataset |
| `02-preprocessed` | `df_outlier_removed.csv` | Original data with outliers removed |
| `03-transformed` | `df_augmented_orginal_transformed.csv` | Fake + original data combined and transformed |
| `03-transformed` | `df_fake_transformed.csv` | Fake data with feature transformations applied |
| `03-transformed` | `df_original_transformed.csv` | Original data with feature transformations applied |
| `03-transformed` | `df_preproccesed_transformed. csv` | Preprocessed data with transformations applied |

---

## Model Files

Trained models are stored in the [models](https://mygit.th-deg.de/rk17196/ai-assistant-project-rownak-deb-kabya/-/tree/main/models) directory as `.joblib` files. This format is efficient for serializing scikit-learn models and preserves the full model state.

### Directory Structure

```
models
├── augmented_linearregressor. joblib
├── augmented_randomforestclassifier.joblib
├── real_linearregressor.joblib
├── real_randomforestclassifier.joblib
└── voice_assistant_model.joblib
```

### Model Descriptions

| Model File | Algorithm | Training Data | Use Case |
|------------|-----------|---------------|----------|
| `augmented_linearregressor.joblib` | Linear Regression | Augmented (fake + original) | Baseline regression with more data |
| `augmented_randomforestclassifier.joblib` | Random Forest Classifier | Augmented (fake + original) | Classification with augmented dataset |
| `real_linearregressor.joblib` | Linear Regression | Original only | Baseline regression model |
| `real_randomforestclassifier.joblib` | Random Forest Classifier | Original only | Primary classification model |
| `voice_assistant_model.joblib` | Naive Bayes Classifier | Custom intent training data | Voice assistant intent classification |

## Voice Assistant Model

The voice assistant uses a **Naive Bayes Classifier** from NLTK to classify user intents. It tokenizes user input and matches it against trained intent categories to provide relevant responses about diabetes. 