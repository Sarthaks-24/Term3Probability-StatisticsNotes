# Statistics and Relationships (Merged)

This file merges:
- Intro to Statistics
- Covariance and Correlation
- Descriptive-statistics concepts embedded in your probability notes

## 1. Intro to Statistics
- Descriptive statistics: summarize observed data.
- Inferential statistics: draw population conclusions from sample data.
- Population vs sample:
  - Parameter describes population.
  - Statistic is computed from sample.

## 2. Measures of Central Tendency
- Mean: arithmetic average.
- Median: middle value after sorting.
- Mode: most frequent value.

## 3. Measures of Dispersion
- Variance: average squared distance from mean.
- Standard deviation: square root of variance.
- IQR: Q3 - Q1.
- Percentiles: relative standing in data.

## 4. Covariance and Correlation
- Covariance: direction of joint movement.
- Correlation `r`: direction + strength of linear relationship, in [-1, 1].
  - `r = +1`: perfect positive linear relation
  - `r = -1`: perfect negative linear relation
  - `r = 0`: no linear relation

## 5. Common Misconceptions
- Correlation does not imply causation.
- Zero correlation does not always mean no relationship; only no linear relationship.
- Mean can be misleading with heavy outliers.
- Graphs support analysis but do not replace numerical summary.

## 6. Python Quick Block
```python
import pandas as pd
import numpy as np

s = pd.Series([10, 12, 14, 15, 18, 20, 20, 22])
print('mean:', s.mean())
print('median:', s.median())
print('mode:', s.mode().tolist())
print('std:', s.std())

x = np.array([1, 2, 3, 4, 5])
y = np.array([2, 4, 6, 8, 10])
print('covariance matrix:\n', np.cov(x, y))
print('correlation matrix:\n', np.corrcoef(x, y))
```

## 7. Exam Pattern Checklist
- Compute and compare mean/median/mode.
- Explain when median is preferred over mean.
- Compute or interpret variance and SD.
- Interpret covariance and correlation values.
- Distinguish descriptive and inferential statistics.

## 8. Anime Intuition
- Hunter x Hunter: characters may improve together; that is positive correlation, but it does not prove one caused the other.

## 9. Last-Day Revision
- Statistics = summarize + infer.
- Center + spread both matter.
- Correlation range is -1 to +1.
- Never claim causation from correlation alone.

## 10. Detailed Walkthrough
### A. Why center and spread must be read together
Two datasets can have the same mean but very different spread. That is why exam answers should mention at least one central tendency measure and one dispersion measure.

### B. Median vs mean decision rule
If data has strong outliers, median is often more robust. If data is fairly symmetric, mean is usually informative.

### C. Covariance vs correlation
Covariance gives direction but depends on units. Correlation removes units and standardizes relationship strength into [-1, 1], making cross-comparison easier.

### D. Correlation caveat
Correlation only measures linear association. A nonlinear pattern can have low correlation but still have a real relationship.

## 11. Notes Coverage Check
Included from your notes:
- Descriptive vs inferential statistics: included.
- Mean/median/mode: included.
- Variance, standard deviation, IQR, percentile: included.
- Covariance and correlation interpretation: included.
- Causation warning: included.

No concept intentionally removed.
