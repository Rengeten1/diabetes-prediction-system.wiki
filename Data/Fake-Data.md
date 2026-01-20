## Fake Data

### Creating a new row with Fake Data

New rows can be generated in the following way:

```python
from faker import Faker
import numpy as np
import random

fake = Faker()

gender = random.choices(['Female', 'Male', 'Other'], weights=[58.5, 41.4, 0.1])[0]

age = round(np.clip(np.random.normal(loc=41.9, scale=22.5), 0.08, 80), 1)

hypertension = random.choices([0, 1], weights=[92.5, 7.5])[0]

heart_disease = random. choices([0, 1], weights=[96, 4])[0]

smoking_history = random. choices(
    ['No Info', 'never', 'former', 'current', 'not current', 'ever'],
    weights=[35.8, 35.1, 9.4, 9.3, 6.4, 4.0]
)[0]

bmi = round(np.clip(np.random. normal(loc=27.32, scale=6.64), 10.01, 95.69), 2)

HbA1c_level = round(np. clip(np.random.normal(loc=5.53, scale=1.07), 3.5, 9.0), 1)

blood_glucose_level = int(np.clip(np. random.normal(loc=138, scale=40.7), 80, 300))

diabetes = random.choices([0, 1], weights=[91.5, 8.5])[0]
```

### Parameter Explanation

| Variable | Generation Method | Parameters Based On |
|----------|------------------|---------------------|
| `gender` | Weighted random choice | Distribution:  58.5% Female, 41.4% Male, 0.1% Other |
| `age` | Normal distribution, clipped | Mean: 41.9, Std: 22.5, Range: [0.08, 80] |
| `hypertension` | Weighted random choice | Distribution: 92.5% No (0), 7.5% Yes (1) |
| `heart_disease` | Weighted random choice | Distribution: 96% No (0), 4% Yes (1) |
| `smoking_history` | Weighted random choice | Based on value counts from original data |
| `bmi` | Normal distribution, clipped | Mean: 27.32, Std: 6.64, Range: [10.01, 95.69] |
| `HbA1c_level` | Normal distribution, clipped | Mean:  5.53, Std: 1.07, Range: [3.5, 9.0] |
| `blood_glucose_level` | Normal distribution, clipped | Mean: 138, Std: 40.7, Range: [80, 300] |
| `diabetes` | Weighted random choice | Distribution: 91.5% No (0), 8.5% Yes (1) |

### Generating new rows

We can generate 20 new rows using the code below:

```python
import pandas as pd
import numpy as np
import random
from faker import Faker

fake = Faker()
Faker.seed(42)
np.random.seed(42)
random.seed(42)

def generate_fake_patient():
    """Generate a single fake patient record."""
    return {
        'gender': random.choices(['Female', 'Male', 'Other'], weights=[58.5, 41.4, 0.1])[0],
        'age': round(np.clip(np.random.normal(loc=41.9, scale=22.5), 0.08, 80), 1),
        'hypertension': random.choices([0, 1], weights=[92.5, 7.5])[0],
        'heart_disease': random.choices([0, 1], weights=[96, 4])[0],
        'smoking_history': random.choices(
            ['No Info', 'never', 'former', 'current', 'not current', 'ever'],
            weights=[35.8, 35.1, 9.4, 9.3, 6.4, 4.0]
        )[0],
        'bmi':  round(np.clip(np. random.normal(loc=27.32, scale=6.64), 10.01, 95.69), 2),
        'HbA1c_level':  round(np.clip(np. random.normal(loc=5.53, scale=1.07), 3.5, 9.0), 1),
        'blood_glucose_level': int(np.clip(np.random. normal(loc=138, scale=40.7), 80, 300)),
        'diabetes': random.choices([0, 1], weights=[91.5, 8.5])[0]
    }

# Generate 20000 fake patients
fake_patients = [generate_fake_patient() for _ in range(20000)]

# Create DataFrame
fake_df = pd.DataFrame(fake_patients)

# Save to CSV
fake_df.to_csv('diabetes_patients_fake.csv', index=False)
```

Head and Describe output of the fake data:
```
gender   age  hypertension  heart_disease smoking_history    bmi  \
0    Male  53.1             0              0         No Info  26.40   
1    Male  36.6             0              0           never  25.77   
2  Female  31.3             0              0         No Info  30.92   
3  Female  47.3             0              0         current  14.62   
4    Male  19.1             0              0         No Info  29.41   

   HbA1c_level  blood_glucose_level  diabetes  
0          6.2                  199         0  
1          7.2                  169         0  
2          5.0                  119         0  
3          3.7                  115         0  
4          4.6                   80         1  
                age  hypertension  heart_disease           bmi   HbA1c_level  \
count  20000.000000  20000.000000   20000.000000  20000.000000  20000.000000   
mean      41.942775      0.075950       0.040900     27.296761      5.544425   
std       20.943866      0.264925       0.198064      6.585971      1.052124   
min        0.100000      0.000000       0.000000     10.010000      3.500000   
25%       26.900000      0.000000       0.000000     22.780000      4.800000   
50%       42.300000      0.000000       0.000000     27.300000      5.500000   
75%       57.200000      0.000000       0.000000     31.792500      6.300000   
max       80.000000      1.000000       1.000000     52.900000      9.000000   

       blood_glucose_level     diabetes  
count         20000.000000  20000.00000  
mean            138.903300      0.08875  
std              38.003872      0.28439  
min              80.000000      0.00000  
25%             110.000000      0.00000  
50%             138.000000      0.00000  
75%             165.000000      0.00000  
max             300.000000      1.00000

```
After generating the fake dataset we transformed it using the methods mentioned in the [Transformation](https://mygit.th-deg.de/rk17196/ai-assistant-project-rownak-deb-kabya/-/wikis/Transformation) wiki page the same way we did for the other datasets. 

Then we concatenate the original data with the fake data in the following way:

```
df_augmented = pd.concat([df_original_transformed, df_fake_transformed])

```

we output the dataset description.

```
Head output:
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
-------------------------------------------
Shape of Dataset:
 (120000, 11)
-------------------------------------------
Describe output:
 <bound method NDFrame.describe of         age  hypertension  heart_disease  smoking_history    bmi  HbA1c_level  \
0      80.0             0              1                4  25.19          6.6   
1      54.0             0              0                0  27.32          6.6   
2      28.0             0              0                4  27.32          5.7   
3      36.0             0              0                1  23.45          5.0   
4      76.0             1              1                1  20.14          4.8   
...     ...           ...            ...              ...    ...          ...   
19995  31.7             0              0                4  34.01          5.8   
19996   1.9             0              0                0  23.86          7.3   
19997  39.5             0              0                3  24.64          5.9   
19998   9.6             0              0                4  31.06          6.4   
19999  32.2             0              0                0  24.21          5.5   

       blood_glucose_level  diabetes  gender_Female  gender_Male  gender_Other  
0                      140         0              1            0             0  
1                       80         0              1            0             0  
2                      158         0              0            1             0  
3                      155         0              1            0             0  
4                      155         0              0            1             0  
...                    ...       ...            ...          ...           ...  
19995                  213         1              1            0             0  
19996                  157         0              1            0             0  
19997                   91         0              0            1             0  
19998                  176         0              1            0             0  
19999                   97         0              0            1             0  

[120000 rows x 11 columns]>
```

All distributions are based on the original dataset (100,000 records). The `np.clip()` function ensures generated values stay within the observed min/max ranges. Weights for categorical variables reflect the actual proportions in the original data. Setting random seeds (`Faker.seed()`, `np.random.seed()`, `random.seed()`) ensures reproducibility.