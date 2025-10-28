# Data Description
This is the diabetes prediction dataset among a demographic of patients, Electronic Health Records (EHRs) are the primary source of the data for the Diabetes prediction dataset. EHRs are digital versions of patients health records that contain information about their medical history.

The columns of the file insurance.csv are:

- gender: Gender of the patient

- age: Age of the patient

- hypertension: High blood pressure is a common condition that affects the body's arteries. It's also called hypertension. Weather or not our patient has hypertension.

- heart_disease: If the patient has a heart disease or not.

- smoking_history: If the patient is smoking at the moment, ever smoked, is smoking, never smoked or with no info.

- bmi: Body Mass Index, measure of beneficiaries height and weight to estimate body fat and assess health risks. To categorize individuals into weight groups such as underweight, normal weight and overweight

- HbA1c_level: The HbA1c blood test measures how much blood glucose (sugar) is attached to your hemoglobin. A1C stands for glycated hemoglobin, a crucial marker in diabetes management. The higher the sugar levels are in your bloodstream, the more red blood cells are covered with sugar molecules. The HbA1c test measures the percentage of the hemoglobin in your red blood cells covered in sugar. So the higher your average blood sugar level for the past three months, the higher the number of “sugary” red blood cells, and the higher your hemoglobin A1c test result.

- blood_glucose_level: Blood glucose level, or blood sugar level, refers to the amount of glucose present in your blood, which is essential for providing energy to your body's cells.

- diabetes: Weather or not the patient has diabetes
These are probably used as feature variables.

Task of the system: Predict if a patient is likely to get diabetes.

For this, the diabetes variable may be used. It will be the target variable

Pandas output for more details:

```python
Original DataFrame head:
   gender   age  hypertension  heart_disease smoking_history    bmi  HbA1c_level  blood_glucose_level  diabetes
0  Female  80.0             0              1           never  25.19          6.6                  140         0
1  Female  54.0             0              0         No Info  27.32          6.6                   80         0
2    Male  28.0             0              0           never  27.32          5.7                  158         0
3  Female  36.0             0              0         current  23.45          5.0                  155         0
4    Male  76.0             1              1         current  20.14          4.8                  155         0
DataFrame Info:
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 100000 entries, 0 to 99999
Data columns (total 9 columns):
 #   Column               Non-Null Count   Dtype  
---  ------               --------------   -----  
 0   gender               100000 non-null  object 
 1   age                  100000 non-null  float64
 2   hypertension         100000 non-null  int64  
 3   heart_disease        100000 non-null  int64  
 4   smoking_history      100000 non-null  object 
 5   bmi                  100000 non-null  float64
 6   HbA1c_level          100000 non-null  float64
 7   blood_glucose_level  100000 non-null  int64  
 8   diabetes             100000 non-null  int64  
dtypes: float64(3), int64(4), object(2)
memory usage: 6.9+ MB
None
DataFrame Description:
                 age  hypertension  heart_disease            bmi    HbA1c_level  blood_glucose_level       diabetes
count  100000.000000  100000.00000  100000.000000  100000.000000  100000.000000        100000.000000  100000.000000
mean       41.885856       0.07485       0.039420      27.320767       5.527507           138.058060       0.085000
std        22.516840       0.26315       0.194593       6.636783       1.070672            40.708136       0.278883
min         0.080000       0.00000       0.000000      10.010000       3.500000            80.000000       0.000000
25%        24.000000       0.00000       0.000000      23.630000       4.800000           100.000000       0.000000
50%        43.000000       0.00000       0.000000      27.320000       5.800000           140.000000       0.000000
75%        60.000000       0.00000       0.000000      29.580000       6.200000           159.000000       0.000000
max        80.000000       1.00000       1.000000      95.690000       9.000000           300.000000       1.000000
```
## Feature variables

Further details about the features of the dataset.

### Gender

There are 58552 Female, 41430 Male and 18 Others.

Visual histogram of gender

![histplot-gender](uploads/ef63a01c16bfdb54d1b83fbe18c3d5db/histplot-gender.png)

Counting the values:

```python
print('Value Counts')
print('------------------------------')
print(data.gender.value_counts())
print('------------------------------')
```
The python output:

```python
Value Counts
------------------------------
gender
Female    58552
Male      41430
Other        18
Name: count, dtype: int64
------------------------------
```

### Age
The mean is about 42 years, with Standard deviation 22.52

Youngest person is 0.08 years (about a month old)

The oldest person is 80 years

Visual boxplot of age

![boxplot-age](uploads/26392338cd27d9fa886e7f04d5d15c4a/boxplot-age.png)

We have no outliers in the values of age so far.

### Hypertension

There are 92515 people without hypertension.

There are 7485 people with hypertension.

Pandas _value_counts_ output:

```python
hypertension
0    92515
1     7485
Name: count, dtype: int64
```

### Heart disease

Only 3942 patients with heart disease.

and 96058 without heart disease.

Pandas _value_counts_ output:

```python
heart_disease
0    96058
1     3942
Name: count, dtype: int64
```
### Smoking History
There are 4004 patient who ever smoked.

There are 6447 non-current smokers.

There are 35095 who never smoked.

There are 9352 who are former smokers.

There are 35816 with no info about smoking history.

Python output:
```python
smoking_history
No Info        35816
never          35095
former          9352
current         9286
not current     6447
ever            4004
Name: count, dtype: int64
```
Visual plot of the smoking history:

![histplot-smoking_history](uploads/78b711035f37de0c5ae239502afc0f81/histplot-smoking_history.png)

### BMI
The mean is around 31, with Standard deviation 1.2

The lowest is 15.96

The highest is 53.13

Visual boxplot of BMI

![boxplot-bmi](uploads/c95dbbb57c13e20d17de7ff298bac74b/boxplot-bmi.png)

We can notice outliers present in our data for BMI.

After removing the outliers.

![boxplot-bmi-outlier](uploads/6c1e262211459dbf6ca4c33ceff06b8a/boxplot-bmi-outlier.png)

### HbA1c Level

The mean is 5.53 with Standard deviation of 1.07

The lowest is 3.5

The highest is 9

![histplot-HbA1c_level](uploads/6bfd8d65a7a0d18203673d7c13d69510/histplot-HbA1c_level.png)

We can notice outliers present in our data for HbA1c Level.

After removing the outliers.

![boxplot-HbA1c_level-outlier](uploads/54354bec72c5036670b93d411459ad60/boxplot-HbA1c_level-outlier.png)

### Blood Glucose Level

The mean is about 138 with Standard deviation of 40.71

The lowest is 80

The highest is 300

![boxplot-blood_glucose_level](uploads/88fb7a18e824afe9725849741d59f118/boxplot-blood_glucose_level.png)

We can notice outliers present in our data for blood glucose level.

After removing the outliers.

![boxplot-blood_glucose_level-outlier](uploads/44a031e7ebfd58f2ba47174f40e7f6dd/boxplot-blood_glucose_level-outlier.png)

## Target variable

Here we look at the target variable which is diabetes. 

### Diabetes

There 8500 positives for diabetes.

There are 91500 negatives for diabetes.

Output of _value_counts()_:
```python
diabetes
0    91500
1     8500
Name: count, dtype: int64
```

## Checking For Missing data

Throughout the dataset there were no missing values.

Using the command:
```python
print('Missing Data Values')
print('-------------------------')
print(data.isnull().sum())
print('-------------------------')
```

```python
Missing Data Values
-------------------------
gender                 0
age                    0
hypertension           0
heart_disease          0
smoking_history        0
bmi                    0
HbA1c_level            0
blood_glucose_level    0
diabetes               0
dtype: int64
-------------------------
```

## Removing Outliers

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