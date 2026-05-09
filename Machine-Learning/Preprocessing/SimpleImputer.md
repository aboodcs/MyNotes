# 🩹 SimpleImputer — Complete Guide

## Table of Contents
- [What is SimpleImputer?](#what-is-simpleimputer)
- [Why Do We Need It?](#why-do-we-need-it)
- [Which Data Do We Use It On?](#which-data-do-we-use-it-on)
- [The 4 Strategies](#the-4-strategies)
- [Step-by-Step Example](#step-by-step-example)
- [Python Code](#python-code)
- [Key Methods](#key-methods)
- [Inside a Pipeline](#inside-a-pipeline)
- [When to Use It — and When NOT To](#when-to-use-it--and-when-not-to)
- [Quick Summary](#quick-summary)

---

## What is SimpleImputer?

`SimpleImputer` is a **preprocessing tool** from `scikit-learn` that fills in
**missing values (NaN)** in your dataset so machine learning models can work
with the data.

Most ML models **cannot handle missing values** — they will crash or give wrong
results if any NaN exists in the data.

---

## Why Do We Need It?

Real-world data is almost never perfect. Columns often have missing values:

| Person | Age | Salary | City    |
|--------|-----|--------|---------|
| A      | 25  | 50000  | Paris   |
| B      | NaN | 80000  | London  |
| C      | 30  | NaN    | NaN     |
| D      | 40  | 60000  | Paris   |

If you try to train a model on this data → **it will crash.**

> `SimpleImputer` fixes this by replacing every `NaN` with a meaningful value.

---

## Which Data Do We Use It On?

| Data Type | Use SimpleImputer? | Best Strategy |
|-----------|-------------------|---------------|
| ✅ Numerical (continuous) | Yes | `mean` or `median` |
| ✅ Numerical (with outliers) | Yes | `median` |
| ✅ Categorical / Text | Yes | `most_frequent` |
| ✅ Any column with NaN | Yes | depends on type |

> **Rule of thumb:**
> - Numbers → use `mean` or `median`
> - Text / Categories → use `most_frequent`

---

## The 4 Strategies

### 1. `mean` — Average value
```python
SimpleImputer(strategy='mean')
```
Fills NaN with the **average** of the column.

| Age | → fills with |
|-----|-------------|
| 25  |             |
| NaN | → **31.67** (average of 25, 30, 40) |
| 30  |             |
| 40  |             |

✅ Use for: numerical columns with no extreme outliers

---

### 2. `median` — Middle value
```python
SimpleImputer(strategy='median')
```
Fills NaN with the **middle value** of the column.

| Salary  | → fills with |
|---------|-------------|
| 50000   |             |
| 80000   |             |
| NaN     | → **65000** (median) |
| 60000   |             |

✅ Use for: numerical columns **with outliers**
(outliers pull the mean up/down but don't affect the median)

---

### 3. `most_frequent` — Most common value
```python
SimpleImputer(strategy='most_frequent')
```
Fills NaN with the **most repeated value** in the column.

| City   | → fills with |
|--------|-------------|
| Paris  |             |
| London |             |
| NaN    | → **Paris** (appears most) |
| Paris  |             |

✅ Use for: **categorical / text columns**

---

### 4. `constant` — A fixed value you choose
```python
SimpleImputer(strategy='constant', fill_value='Unknown')
SimpleImputer(strategy='constant', fill_value=0)
```
Fills NaN with **whatever value you specify**.

| City   | → fills with |
|--------|-------------|
| Paris  |             |
| NaN    | → **"Unknown"** |
| London |             |

✅ Use for: when you want NaN to become a specific label like `"Unknown"` or `0`

---

## Step-by-Step Example

### Original Data

| Person | Age | Salary | City    |
|--------|-----|--------|---------|
| A      | 25  | 50000  | Paris   |
| B      | NaN | 80000  | London  |
| C      | 30  | NaN    | NaN     |
| D      | 40  | 60000  | Paris   |

### Step 1 — Calculate fill values

```
Age    → mean   = (25 + 30 + 40) / 3 = 31.67
Salary → median = 60000
City   → most_frequent = "Paris"
```

### Step 2 — Fill the NaN values

| Person | Age       | Salary    | City      |
|--------|-----------|-----------|-----------|
| A      | 25        | 50000     | Paris     |
| B      | **31.67** | 80000     | London    |
| C      | 30        | **60000** | **Paris** |
| D      | 40        | 60000     | Paris     |

No more missing values — the model can now work with this data.

---

## Python Code

### Basic Usage

```python
from sklearn.impute import SimpleImputer
import numpy as np

# Numerical data with missing values
X = np.array([
    [25,  50000],
    [np.nan, 80000],
    [30,  np.nan],
    [40,  60000],
])

imputer = SimpleImputer(strategy='mean')
X_filled = imputer.fit_transform(X)

print(X_filled)
```

**Output:**
```
[[25.    50000.]
 [31.67  80000.]
 [30.    63333.]
 [40.    60000.]]
```

---

### For Categorical Data

```python
from sklearn.impute import SimpleImputer
import numpy as np

X = np.array([
    ['Paris'],
    ['London'],
    [np.nan],
    ['Paris'],
])

imputer = SimpleImputer(strategy='most_frequent')
X_filled = imputer.fit_transform(X)

print(X_filled)
```

**Output:**
```
[['Paris']
 ['London']
 ['Paris']    ← was NaN
 ['Paris']]
```

---

### With Pandas DataFrame

```python
import pandas as pd
from sklearn.impute import SimpleImputer

df = pd.DataFrame({
    'Age':    [25, None, 30, 40],
    'Salary': [50000, 80000, None, 60000],
    'City':   ['Paris', 'London', None, 'Paris']
})

# Numerical imputer
num_imputer = SimpleImputer(strategy='mean')
df[['Age', 'Salary']] = num_imputer.fit_transform(df[['Age', 'Salary']])

# Categorical imputer
cat_imputer = SimpleImputer(strategy='most_frequent')
df[['City']] = cat_imputer.fit_transform(df[['City']])

print(df)
```

**Output:**
```
     Age    Salary    City
0   25.0   50000.0   Paris
1   31.67  80000.0   London
2   30.0   63333.0   Paris
3   40.0   60000.0   Paris
```

---

## Key Methods

### `fit(X)`
Calculates and **memorizes** the fill value (mean / median / most_frequent).
Does NOT change the data yet.

```python
imputer.fit(X_train)

# After fitting you can inspect:
print(imputer.statistics_)  # the fill value learned for each column
```

---

### `transform(X)`
Uses the memorized fill value to **replace NaN** in the data.

```python
X_filled = imputer.transform(X_train)
```

---

### `fit_transform(X)`
Does both together — learn AND fill in one step.
Use this on **training data**.

```python
X_filled = imputer.fit_transform(X_train)
```

---

## Inside a Pipeline

In real projects, `SimpleImputer` is almost always used **inside a Pipeline**
together with `StandardScaler` or `OneHotEncoder`:

```python
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.compose import ColumnTransformer

# Numerical pipeline
num_pipeline = Pipeline(steps=[
    ('imputer', SimpleImputer(strategy='median')),   # 1. fill NaN
    ('scaler',  StandardScaler()),                   # 2. scale values
])

# Categorical pipeline
cat_pipeline = Pipeline(steps=[
    ('imputer', SimpleImputer(strategy='most_frequent')),  # 1. fill NaN
    ('encoder', OneHotEncoder(handle_unknown='ignore')),   # 2. encode to numbers
])

# Combine both
preprocessor = ColumnTransformer(transformers=[
    ('num', num_pipeline, ['Age', 'Salary']),
    ('cat', cat_pipeline, ['City']),
])
```

**Order always matters:**
```
Numerical:   NaN → fill with median → scale with StandardScaler
Categorical: NaN → fill with most_frequent → encode with OneHotEncoder
```

---

## When to Use It — and When NOT To

### ✅ Always use SimpleImputer when:
- Your data has any `NaN` / `None` / missing values
- You are about to train any ML model

### ❌ Do NOT use it when:
- Your data has **no missing values** — check first with `df.isnull().sum()`
- Missing values are **meaningful** (e.g. "no answer" is different from "Paris") — use `strategy='constant', fill_value='No Answer'` instead

### ⚠️ Train / Test Rule:
Always `fit` only on **training data**, then `transform` both train and test:

```python
imputer.fit(X_train)           # learn from train only
X_train = imputer.transform(X_train)
X_test  = imputer.transform(X_test)   # apply same fill value to test
```

Never fit on test data — that would leak information.

---

## Quick Summary

| Question | Answer |
|----------|--------|
| What does it do? | Fills missing values (NaN) in your data |
| What data does it work on? | Any column with NaN — numerical or categorical |
| Strategy for numbers? | `mean` or `median` |
| Strategy for categories? | `most_frequent` |
| Strategy for custom value? | `constant` with `fill_value=` |
| When to fit? | Only on training data |
| Key methods | `fit()`, `transform()`, `fit_transform()` |

---

## Comparison with the Other Tools

| Tool | Used For | Purpose |
|------|----------|---------|
| `SimpleImputer` | Any column with NaN | Fill missing values |
| `StandardScaler` | Numerical columns | Scale values to mean=0, std=1 |
| `OneHotEncoder` | Categorical columns | Convert text to numbers |

> In a real pipeline, all three are used together:
> **Imputer first → then Scaler or Encoder**
