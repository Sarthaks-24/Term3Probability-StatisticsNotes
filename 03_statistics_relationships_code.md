# Statistics and Relationships - Code

This file contains executable Python examples for descriptive statistics, dispersion, and basic relationship measures.

## Example 1: Summary statistics with Pandas
```python
import pandas as pd

scores = pd.Series([40, 50, 55, 60, 65, 70, 80, 95])

print('Mean:', scores.mean())
print('Median:', scores.median())
print('Mode:', scores.mode().tolist())
print('Variance:', scores.var())
print('Std Dev:', scores.std())
print('Q1:', scores.quantile(0.25))
print('Q3:', scores.quantile(0.75))
print('IQR:', scores.quantile(0.75) - scores.quantile(0.25))
```

### Line-by-line explanation
1. Import Pandas.
2. Create a series of scores.
3. Print the mean.
4. Print the median.
5. Print the mode as a list.
6. Print the variance.
7. Print the standard deviation.
8. Print the first quartile.
9. Print the third quartile.
10. Print the IQR.

## Example 2: Percentiles and outlier comparison
```python
import numpy as np

data = np.array([10, 11, 12, 13, 14, 15, 16, 100])

print('25th percentile:', np.percentile(data, 25))
print('50th percentile:', np.percentile(data, 50))
print('75th percentile:', np.percentile(data, 75))
print('Mean:', np.mean(data))
print('Median:', np.median(data))
```

### Line-by-line explanation
1. Import NumPy.
2. Create a dataset with an outlier.
3. Print the 25th percentile.
4. Print the 50th percentile.
5. Print the 75th percentile.
6. Print the mean.
7. Print the median.

## Example 3: Covariance and correlation
```python
import numpy as np

income = np.array([30, 40, 50, 60, 70])
fitness = np.array([2, 3, 3, 4, 5])

cov_matrix = np.cov(income, fitness)
corr_matrix = np.corrcoef(income, fitness)

print('Covariance matrix:\n', cov_matrix)
print('Correlation matrix:\n', corr_matrix)
```

### Line-by-line explanation
1. Import NumPy.
2. Create one variable array.
3. Create a second variable array.
4. Compute the covariance matrix.
5. Compute the correlation matrix.
6. Print the covariance matrix.
7. Print the correlation matrix.

## Example 4: Outlier effect on mean vs median
```python
import numpy as np

data_without_outlier = np.array([10, 11, 12, 13, 14])
data_with_outlier = np.array([10, 11, 12, 13, 100])

print('Mean no outlier:', np.mean(data_without_outlier))
print('Median no outlier:', np.median(data_without_outlier))
print('Mean with outlier:', np.mean(data_with_outlier))
print('Median with outlier:', np.median(data_with_outlier))
```

### Line-by-line explanation
1. Import NumPy.
2. Define a stable dataset.
3. Define a dataset with an extreme outlier.
4. Compute the mean without outlier.
5. Compute the median without outlier.
6. Compute the mean with outlier.
7. Compute the median with outlier.

## Quick practice tasks
- Replace the score values and compare mean and median.
- Change the fitness values and observe how correlation changes.
- Add a second outlier and check how much the mean moves.
- Compare IQR with standard deviation for the same dataset.

## Output Interpretation Guide
- Mean and median can be close for symmetric data.
- Outliers pull the mean more than the median.
- Positive covariance and positive correlation both suggest variables move together.
- Correlation close to 1 means a strong positive linear relationship.
