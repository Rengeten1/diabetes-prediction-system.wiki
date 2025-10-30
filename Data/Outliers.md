# Removing Outliers

The features that included outliers in our dataset were:

- bmi

- HbA1c_level

- blood_glucose_level

The outliers can be remove the outliers using interquartile method

```python 
outliers = ['bmi', 'HbA1c_level', 'blood_glucose_level']

data_outliers = data.copy() 

Q1 = [data[n].quantile(0.25) for n in outliers]
Q3 = [data[n].quantile(0.75) for n in outliers]

print(f'Q1: {Q1}')
print(f'Q3: {Q3}')

IQR = [Q3[n] - Q1[n] for n in range(3)]
lower_bound = [Q1[n] - 1.5 * IQR[n] for n in range(3)]
upper_bound = [Q3[n] + 1.5 * IQR[n] for n in range(3)]


for i, outlier_col in enumerate(outliers):
    mask = (data_outliers[outlier_col] > lower_bound[i]) & (data_outliers[outlier_col] < upper_bound[i])
    data_outliers = data_outliers[mask]
    print(f'Removed outliers for {outliers[i]}')

print(f'New Shape: {data_outliers.shape}')
```
The python output:

```python
Q1: [np.float64(23.63), np.float64(4.8), np.float64(100.0)]
Q3: [np.float64(29.58), np.float64(6.2), np.float64(159.0)]
Removed outliers for bmi
Removed outliers for HbA1c_level
Removed outliers for blood_glucose_level
New Shape: (90387, 9)
```

We removed 9613 rows of outliers.

Our new (outliers removed) dataset contains 90387 rows instead of the previous 100000 rows.

## Cleaned Data

After removing the outliers pandas output:

```python 
Original DataFrame head:
   gender   age  hypertension  heart_disease smoking_history    bmi  \
0  Female  80.0             0              1           never  25.19   
1  Female  54.0             0              0         No Info  27.32   
2    Male  28.0             0              0           never  27.32   
3  Female  36.0             0              0         current  23.45   
4    Male  76.0             1              1         current  20.14   

   HbA1c_level  blood_glucose_level  diabetes  
0          6.6                  140         0  
1          6.6                   80         0  
2          5.7                  158         0  
3          5.0                  155         0  
4          4.8                  155         0  
DataFrame Info:
<class 'pandas.core.frame.DataFrame'>
Index: 90387 entries, 0 to 99999
Data columns (total 9 columns):
 #   Column               Non-Null Count  Dtype  
---  ------               --------------  -----  
 0   gender               90387 non-null  object 
 1   age                  90387 non-null  float64
 2   hypertension         90387 non-null  int64  
 3   heart_disease        90387 non-null  int64  
 4   smoking_history      90387 non-null  object 
 5   bmi                  90387 non-null  float64
 6   HbA1c_level          90387 non-null  float64
 7   blood_glucose_level  90387 non-null  int64  
 8   diabetes             90387 non-null  int64  
dtypes: float64(3), int64(4), object(2)
memory usage: 6.9+ MB
None
DataFrame Description:
                age  hypertension  heart_disease           bmi   HbA1c_level  \
count  90387.000000  90387.000000   90387.000000  90387.000000  90387.000000   
mean      41.407823      0.065651       0.035625     26.317686      5.456326   
std       22.558809      0.247672       0.185353      4.878880      0.994868   
min        0.080000      0.000000       0.000000     14.710000      3.500000   
25%       23.000000      0.000000       0.000000     23.370000      4.800000   
50%       42.000000      0.000000       0.000000     27.320000      5.800000   
75%       59.000000      0.000000       0.000000     28.280000      6.200000   
max       80.000000      1.000000       1.000000     38.500000      8.200000   

       blood_glucose_level      diabetes  
count         90387.000000  90387.000000  
mean            134.572571      0.049731  
std              35.197882      0.217389  
min              80.000000      0.000000  
25%             100.000000      0.000000  
50%             140.000000      0.000000  
75%             158.000000      0.000000  
max             240.000000      1.000000
```