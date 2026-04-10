# AeroFit Case Study - Code

This file contains executable Python examples for the AeroFit exploratory-analysis workflow.

## Example 1: Build a small AeroFit-style DataFrame
```python
import pandas as pd

df = pd.DataFrame({
    'Product': ['KP281', 'KP281', 'KP481', 'KP781', 'KP781', 'KP281'],
    'Age': [25, 31, 29, 35, 42, 28],
    'Gender': ['M', 'F', 'M', 'M', 'F', 'M'],
    'MaritalStatus': ['Single', 'Partnered', 'Partnered', 'Partnered', 'Single', 'Partnered'],
    'Income': [45000, 52000, 60000, 85000, 92000, 48000],
    'Fitness': [2, 3, 3, 5, 4, 2],
    'Miles': [60, 75, 90, 140, 135, 70]
})

print(df.head())
```

### Line-by-line explanation
1. Import Pandas.
2. Create an AeroFit-like DataFrame.
3. Add treadmill product labels.
4. Add customer age.
5. Add gender values.
6. Add marital-status values.
7. Add income values.
8. Add fitness scores.
9. Add miles values.
10. Print the first rows.

## Example 2: Non-graphical analysis
```python
print('Product counts:\n', df['Product'].value_counts())
print('\nMean income by product:\n', df.groupby('Product')['Income'].mean())
print('\nSummary stats:\n', df[['Age', 'Income', 'Miles']].describe())
```

### Line-by-line explanation
1. Count how often each product appears.
2. Compute average income by product.
3. Print numeric summary statistics.

## Example 3: Crosstabs for segmentation
```python
gender_product = pd.crosstab(df['Gender'], df['Product'])
marital_product = pd.crosstab(df['MaritalStatus'], df['Product'])

print('Gender vs Product:\n', gender_product)
print('\nMarital Status vs Product:\n', marital_product)
```

### Line-by-line explanation
1. Create a gender-by-product table.
2. Create a marital-status-by-product table.
3. Print the gender table.
4. Print the marital-status table.

## Example 4: Correlation matrix for numeric fields
```python
print(df[['Age', 'Income', 'Fitness', 'Miles']].corr())
```

### Line-by-line explanation
1. Select numeric columns.
2. Compute pairwise correlations.

## Example 5: Simple visualization
```python
import matplotlib.pyplot as plt

df['Product'].value_counts().plot(kind='bar', title='Product Demand')
plt.xlabel('Product')
plt.ylabel('Count')
plt.show()
```

### Line-by-line explanation
1. Import Matplotlib.
2. Plot product counts as a bar chart.
3. Label the x-axis.
4. Label the y-axis.
5. Display the chart.

## Quick practice tasks
- Replace the sample rows with the real AeroFit dataset.
- Add a boxplot for income by product.
- Compare male and female product counts.
- Write three business recommendations from the tables.

## Output Interpretation Guide
- Product counts show which treadmill is most popular.
- Grouped income helps identify the income profile of each product.
- Crosstabs help compare categorical demographics.
- Correlation helps inspect numeric relationships, but it does not prove causation.
