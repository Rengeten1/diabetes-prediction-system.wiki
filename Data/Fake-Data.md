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

# Generate 20 fake patients
fake_patients = [generate_fake_patient() for _ in range(20)]

# Create DataFrame
fake_df = pd.DataFrame(fake_patients)

# Save to CSV
fake_df.to_csv('diabetes_patients_fake.csv', index=False)

print("Generated 20 fake patient records:")
print(fake_df)
```

The output of the above code:

```
Generated 20 fake patient records:
    gender   age  hypertension  ...  HbA1c_level blood_glucose_level  diabetes
0     Male  53.1             0  ...          6.2                 199         0
1     Male  36.6             0  ...          7.2                 169         0
2   Female  31.3             0  ...          5.0                 119         0
3   Female  47.3             0  ...          3.7                 115         0
4     Male  19.1             0  ...          4.6                  80         1
5   Female  74.9             0  ...          5.6                  80         0
6     Male  29.7             0  ...          4.3                 153         0
7   Female  28.4             0  ...          4.9                 213         0
8     Male  41.6             0  ...          6.4                  88         0
9   Female  46.6             0  ...          4.1                 146         0
10  Female  58.5             0  ...          5.4                 125         0
11    Male   8.6             0  ...          5.0                 181         0
12    Male  49.6             0  ...          5.9                 122         0
13    Male  26.7             0  ...          6.6                 175         0
14  Female  23.0             1  ...          5.9                 177         0
15  Female  31.1             0  ...          4.3                  89         0
16  Female  60.2             0  ...          5.5                 178         0
17  Female  50.0             1  ...          5.9                 200         0
18  Female  41.1             0  ...          3.5                 171         0
19  Female  43.9             1  ...          5.6                  80         0

[20 rows x 9 columns]
```

All distributions are based on the original dataset (100,000 records). The `np.clip()` function ensures generated values stay within the observed min/max ranges. Weights for categorical variables reflect the actual proportions in the original data. Setting random seeds (`Faker.seed()`, `np.random.seed()`, `random.seed()`) ensures reproducibility.