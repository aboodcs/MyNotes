# 🔢 OneHotEncoder — Complete Guide

## Table of Contents
- [What is OneHotEncoder?](#what-is-onehotencoder)
- [Why Do We Need It?](#why-do-we-need-it)
- [Which Data Do We Use It On?](#which-data-do-we-use-it-on)
- [Why Not Just Use Numbers (Label Encoding)?](#why-not-just-use-numbers-label-encoding)
- [How OneHotEncoder Works](#how-onehotencoder-works)
- [Step-by-Step Example](#step-by-step-example)
- [Python Code](#python-code)
- [Key Parameters](#key-parameters)
- [Handling Multiple Columns](#handling-multiple-columns)
- [With Pandas — get_dummies()](#with-pandas--get_dummies)
- [The Dummy Variable Trap](#the-dummy-variable-trap)
- [When to Use It — and When NOT To](#when-to-use-it--and-when-not-to)
- [Quick Summary](#quick-summary)

---

## What is OneHotEncoder?

`OneHotEncoder` is a **preprocessing tool** from `scikit-learn` that converts **categorical (text) data** into a numerical format that machine learning models can understand.

It works by creating **one new binary column** for each unique category.

---

## Why Do We Need It?

Machine learning models work with **numbers only** — they cannot process raw text like `"Red"`, `"Male"`, or `"London"`.

So we need to convert those text categories into numbers before feeding them into a model.

---

## Which Data Do We Use It On?

| Data Type | Use OneHotEncoder? | Examples |
|-----------|-------------------|---------|
| ✅ Nominal categories | Yes | Color, City, Country, Brand |
| ✅ Binary categories | Yes | Gender (Male/Female), Yes/No |
| ✅ Unordered labels | Yes | Department, Product Type |
| ❌ Ordered categories | No | Size (S < M < L) → use `OrdinalEncoder` |
| ❌ Numerical data | No | Age, Salary, Height → use `StandardScaler` |
| ❌ High cardinality | Careful | 1000s of unique ZIP codes → use Target Encoding |

> **Rule of thumb:** If the column contains text labels with **no natural order** — use `OneHotEncoder`.

---

## Why Not Just Use Numbers (Label Encoding)?

A naive approach might be to simply assign a number to each category:

| Color | Encoded |
|-------|---------|
| Red   | 1       |
| Blue  | 2       |
| Green | 3       |

**This is problematic.** The model will interpret these numbers as having an order:

```
Green (3) > Blue (2) > Red (1)
```

But colors have **no natural order** — Green is not "greater than" Red. This false ordering will mislead the model and hurt performance.

> ✅ `OneHotEncoder` solves this by using binary columns — no ordering implied.

---

## How OneHotEncoder Works

Instead of assigning a number, it creates **one column per category**, and marks each row with `1` (yes) or `0` (no).

### Before Encoding

| Color |
|-------|
| Red   |
| Blue  |
| Green |

### After Encoding

| Color_Red | Color_Blue | Color_Green |
|-----------|------------|-------------|
| 1         | 0          | 0           |
| 0         | 1          | 0           |
| 0         | 0          | 1           |

Each row has exactly **one `1`** — that's why it's called "one-hot."

---

## Step-by-Step Example

### Dataset

| Person | City     | Gender |
|--------|----------|--------|
| A      | Paris    | Male   |
| B      | London   | Female |
| C      | Paris    | Female |
| D      | Tokyo    | Male   |

### After OneHotEncoding `City` and `Gender`

| City_London | City_Paris | City_Tokyo | Gender_Female | Gender_Male |
|-------------|------------|------------|---------------|-------------|
| 0           | 1          | 0          | 0             | 1           |
| 1           | 0          | 0          | 1             | 0           |
| 0           | 1          | 0          | 1             | 0           |
| 0           | 0          | 1          | 0             | 1           |

The model can now work with this data numerically — and no false ordering is implied.

---

## Python Code

### Basic Usage

```python
from sklearn.preprocessing import OneHotEncoder
import numpy as np

# Categorical column: Color
X = np.array([
    ['Red'],
    ['Blue'],
    ['Green'],
    ['Red']
])

encoder = OneHotEncoder(sparse_output=False)  # sparse_output=False gives us a regular array

X_encoded = encoder.fit_transform(X)

print(encoder.categories_)  # See the detected categories
print(X_encoded)
```

**Output:**
```
[array(['Blue', 'Green', 'Red'], dtype=object)]

[[0. 0. 1.]
 [1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]
```

> Note: Categories are sorted alphabetically by default.

---

### Seeing the Column Names

```python
print(encoder.get_feature_names_out(['Color']))
```

**Output:**
```
['Color_Blue' 'Color_Green' 'Color_Red']
```

---

## Key Parameters

| Parameter        | Default   | Description                                          |
|------------------|-----------|------------------------------------------------------|
| `sparse_output`  | `True`    | Set to `False` to get a regular NumPy array          |
| `drop`           | `None`    | Drop one category per feature (see Dummy Variable Trap below) |
| `handle_unknown` | `'error'` | What to do if a new unseen category appears at test time |
| `categories`     | `'auto'`  | Auto-detect categories or pass them manually         |

### Handling Unknown Categories

```python
encoder = OneHotEncoder(sparse_output=False, handle_unknown='ignore')
```

With `handle_unknown='ignore'`, if the test data has a new category (e.g., `"Purple"`) that wasn't in training, it will encode it as all zeros instead of crashing.

---

## Handling Multiple Columns

In real datasets, you often have multiple categorical columns. Use `ColumnTransformer` to apply the encoder only to those columns.

```python
import pandas as pd
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.compose import ColumnTransformer

data = {
    'Age':    [25, 30, 35, 40],
    'Salary': [30000, 50000, 70000, 90000],
    'City':   ['Paris', 'London', 'Tokyo', 'Paris'],
    'Gender': ['Male', 'Female', 'Female', 'Male']
}

df = pd.DataFrame(data)

# Define which columns to encode and which to scale
categorical_cols = ['City', 'Gender']
numerical_cols   = ['Age', 'Salary']

preprocessor = ColumnTransformer(transformers=[
    ('num', StandardScaler(), numerical_cols),
    ('cat', OneHotEncoder(sparse_output=False), categorical_cols)
])

X_transformed = preprocessor.fit_transform(df)
print(X_transformed)
```

This is the **recommended real-world workflow** — combining `StandardScaler` for numbers and `OneHotEncoder` for categories in one pipeline.

---

## With Pandas — `get_dummies()`

Pandas has a built-in shortcut for one-hot encoding: `pd.get_dummies()`.

```python
import pandas as pd

df = pd.DataFrame({
    'Color': ['Red', 'Blue', 'Green', 'Red'],
    'Size':  ['S', 'M', 'L', 'M']
})

df_encoded = pd.get_dummies(df, columns=['Color', 'Size'])
print(df_encoded)
```

**Output:**
```
   Color_Blue  Color_Green  Color_Red  Size_L  Size_M  Size_S
0       False        False       True   False   False    True
1        True        False      False   False    True   False
2       False         True      False    True   False   False
3       False        False       True   False    True   False
```

> Use `dtype=int` if you want `0`/`1` instead of `True`/`False`:
> ```python
> pd.get_dummies(df, columns=['Color', 'Size'], dtype=int)
> ```

---

## The Dummy Variable Trap

When you one-hot encode a feature with `n` categories, you get `n` columns. But actually, you only need `n - 1` columns — because if a row is not any of the first `n-1` categories, it must be the last one.

For example, with `Gender` (Male / Female):

| Gender_Male | Gender_Female |
|-------------|---------------|
| 1           | 0             |
| 0           | 1             |

The `Gender_Female` column is **completely redundant** — it's always the opposite of `Gender_Male`. Keeping both can cause issues in some models (like linear regression) due to **multicollinearity**.

### Solution: Drop one column

```python
encoder = OneHotEncoder(sparse_output=False, drop='first')
```

This drops the **first category** from each feature, giving you `n-1` columns.

> Note: Tree-based models (Random Forest, XGBoost) are not affected by the dummy variable trap, so you can skip `drop='first'` for those.

---

## When to Use It — and When NOT To

### ✅ Use OneHotEncoder for:

| Data Type          | Examples                           |
|--------------------|------------------------------------|
| Nominal categories | Color, City, Country, Brand        |
| Binary categories  | Gender (Male/Female), Yes/No       |
| Unordered labels   | Department, Product Type           |

---

### ❌ Do NOT use OneHotEncoder for:

| Situation                    | Better Tool                         |
|------------------------------|-------------------------------------|
| **Ordered categories** (like T-shirt sizes S < M < L < XL) | `OrdinalEncoder` |
| **Numerical data** (Age, Salary, Height) | `StandardScaler` |
| **High-cardinality columns** (e.g., thousands of unique ZIP codes) | Target Encoding or Embedding |

---

### High Cardinality Warning ⚠️

If a column has 500 unique cities, one-hot encoding creates **500 new columns** — this bloats your dataset and can slow down training significantly. For such cases, consider:

- **Target Encoding** — Replace category with mean of target variable
- **Frequency Encoding** — Replace category with how often it appears
- **Embeddings** — Used in deep learning

---

## Quick Summary

| Question                    | Answer                                              |
|-----------------------------|-----------------------------------------------------|
| What does it do?            | Converts categorical text into binary columns       |
| What data does it work on?  | Categorical / text columns                          |
| Why not just use numbers?   | Numbers imply ordering — categories have no order   |
| How many new columns?       | One per unique category (or n-1 with `drop='first'`)|
| Main method                 | `fit_transform()`                                   |
| Pandas shortcut             | `pd.get_dummies()`                                  |
| Handle new categories       | Use `handle_unknown='ignore'`                       |
