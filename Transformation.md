# Introduction

In this section we will discuss processing the features in our dataset to make it prepared for a machine learning model. The development and documentation is found here.

## Categorical Data

In the dataset there are two categorical features: 
- smoking_history
- gender 

There are three ways to proceed with these categorical features:

- Drop the features, easiest way to deal with categorical data (Can lead to high information loss)

- Label Encoding, replace each categorical value with a number

- One Hot Encoding, replace the original feature with each category as a feature

### Smoking history

In smoking history we have 6 different categories, to avoid many new columns (“curse of dimensionality”),
we use label encoding.

The 6 categories are changed given the following values:

| Categorical values | Encoded value |
| ------ | ------ |
|  'never'      |     4   |
|   'No info'     |    0    |
|    'current'    |     1   |
|    'former'    |     3   |
|    'ever'    |     2   |
|   'not current'     |     5   |

### Gender 

In gender we have 3 different categories and hence we use One Hot Encoder. To avoid misleading the models due to implying arbitrary order/rank.

There are three new columns generated, which are:

| gender_Female| gender_Male| gender_Other |
| ------ | ------ | ------ |
|     0   |   0    |   1    |

only 1 column give 1 between the three gender columns.

They give binary output (1 or 0) based on if the row has that category in the base database column.

## Result

Ouput of pandas head:

```python 
age  hypertension  heart_disease  smoking_history    bmi  HbA1c_level  \
0  80.0             0              1                4  25.19          6.6   
1  54.0             0              0                0  27.32          6.6   
2  28.0             0              0                4  27.32          5.7   
3  36.0             0              0                1  23.45          5.0   
4  76.0             1              1                1  20.14          4.8   

   blood_glucose_level  diabetes  gender_Female  gender_Male  gender_Other  
0                  140         0              1            0             0  
1                   80         0              1            0             0  
2                  158         0              0            1             0  
3                  155         0              1            0             0  
4                  155         0              0            1             0
```

Output of pandas describe:

```python
age  hypertension  heart_disease  smoking_history  \
count  100000.000000  100000.00000  100000.000000    100000.000000   
mean       41.885856       0.07485       0.039420         2.179650   
std        22.516840       0.26315       0.194593         1.889659   
min         0.080000       0.00000       0.000000         0.000000   
25%        24.000000       0.00000       0.000000         0.000000   
50%        43.000000       0.00000       0.000000         3.000000   
75%        60.000000       0.00000       0.000000         4.000000   
max        80.000000       1.00000       1.000000         5.000000   

                 bmi    HbA1c_level  blood_glucose_level       diabetes  \
count  100000.000000  100000.000000        100000.000000  100000.000000   
mean       27.320767       5.527507           138.058060       0.085000   
std         6.636783       1.070672            40.708136       0.278883   
min        10.010000       3.500000            80.000000       0.000000   
25%        23.630000       4.800000           100.000000       0.000000   
50%        27.320000       5.800000           140.000000       0.000000   
75%        29.580000       6.200000           159.000000       0.000000   
max        95.690000       9.000000           300.000000       1.000000   

       gender_Female    gender_Male   gender_Other  
count  100000.000000  100000.000000  100000.000000  
mean        0.585520       0.414300       0.000180  
std         0.492635       0.492603       0.013415  
min         0.000000       0.000000       0.000000  
25%         0.000000       0.000000       0.000000  
50%         1.000000       0.000000       0.000000  
75%         1.000000       1.000000       0.000000  
max         1.000000       1.000000       1.000000
```

Output of pandas describe:

```python
<bound method DataFrame.info of         age  hypertension  heart_disease  smoking_history    bmi  HbA1c_level  \
0      80.0             0              1                4  25.19          6.6   
1      54.0             0              0                0  27.32          6.6   
2      28.0             0              0                4  27.32          5.7   
3      36.0             0              0                1  23.45          5.0   
4      76.0             1              1                1  20.14          4.8   
...     ...           ...            ...              ...    ...          ...   
99995  80.0             0              0                0  27.32          6.2   
99996   2.0             0              0                0  17.37          6.5   
99997  66.0             0              0                3  27.83          5.7   
99998  24.0             0              0                4  35.42          4.0   
99999  57.0             0              0                1  22.43          6.6   

       blood_glucose_level  diabetes  gender_Female  gender_Male  gender_Other  
0                      140         0              1            0             0  
1                       80         0              1            0             0  
2                      158         0              0            1             0  
3                      155         0              1            0             0  
4                      155         0              0            1             0  
...                    ...       ...            ...          ...           ...  
99995                   90         0              1            0             0  
99996                  100         0              1            0             0  
99997                  155         0              0            1             0  
99998                  100         0              1            0             0  
99999                   90         0              1            0             0  

[100000 rows x 11 columns]>
```

**Transformed Datasets**:
- *data/03-transformed/df_original_transformed.csv* : 

   - Transformed version of the original dataset.

- *data/03-transformed/df_fake_transformed.csv* : 

   - Transformed version of the synthetic dataset.

- *data/03-transformed/df_augmented_orginal_transformed.csv* : 

   - The combined and transformed dataset used for training augmented models.

Here is only given the process of transforming the original datasets but all other datasets were transformed in the same way.