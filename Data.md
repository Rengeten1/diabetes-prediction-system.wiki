# Data Description
This is the diabetes prediction dataset among a demographic of patients, Electronic Health Records (EHRs) are the primary source of the data for the Diabetes prediction dataset. EHRs are digital versions of patients health records that contain information about their medical history.

The columns of the file insurance.csv are:

['gender', 'age', 'hypertension', 'heart_disease', 'smoking_history','bmi', 'HbA1c_level', 'blood_glucose_level', 'diabetes']


_gender_: Gender of the patient

_age_: Age of the patient

_hypertension_: High blood pressure is a common condition that affects the body's arteries. It's also called hypertension. weather or not our patient has hypertension.

_heart_disease_: Weather the patient has a heart disease or not.

_smoking_history_: Weather the patient smokes or smoked previously

_bmi_: Body Mass Index, measure of beneficiaries height and weight to estimate body fat and assess health
risks. To categorize individuals into weight groups such as underweight, normal weight and overweight

_HbA1c_level_: The HbA1c blood test measures how much blood glucose (sugar) is attached to your hemoglobin. A1C stands for glycated hemoglobin, a crucial marker in diabetes management. The higher the sugar levels are in your bloodstream, the more red blood cells are covered with sugar molecules. The HbA1c test measures the percentage of the hemoglobin in your red blood cells covered in sugar. So the higher your average blood sugar level for the past three months, the higher the number of “sugary” red blood cells, and the higher your hemoglobin A1c test result.

_blood_glucose_level_: Blood glucose level, or blood sugar level, refers to the amount of glucose present in your blood, which is essential for providing energy to your body's cells.

_diabetes_: Weather or not the patient has diabetes

These are probably used as feature variables.

Task of the system: Predict if a patient is likely to get diabetes. 

For this, the _diabetes_ variable may be used. It will be the target variable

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

Description of the results of Pandas describe.

### Gender

There are 58552 Female, 41430 Male and 18 Others. 

### Age
The mean is about 42 years, with Standard deviation 22.52

Youngest person is 0.08 years (about a month old)

The oldest person is 80 years 

We have no outliers in the values of age so far.

Visual boxplot of age

![boxplot_age](uploads/3ebae096f7de4017c84f3320df8ed395/boxplot_age.png)

### bmi
The mean is around 31, with Standard deviation 1.2

The lowest is 15.96

The highest is 53.13



