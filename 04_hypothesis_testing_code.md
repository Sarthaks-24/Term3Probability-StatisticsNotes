# Hypothesis Testing - Code

This file contains executable Python examples for one-sample tests, two-sample tests, proportion tests, and chi-square tests.

## Example 1: One-sample t-test
```python
from scipy import stats

sample_marks = [72, 68, 75, 70, 71, 69, 73, 74, 67, 72]
claimed_mean = 70

t_stat, p_value = stats.ttest_1samp(sample_marks, popmean=claimed_mean)
print('t-statistic:', t_stat)
print('p-value:', p_value)
```

### Line-by-line explanation
1. Import SciPy stats.
2. Create a sample of marks.
3. Set the claimed mean.
4. Run a one-sample t-test.
5. Print the t-statistic.
6. Print the p-value.

## Example 2: One-sample proportion z-test
```python
from statsmodels.stats.proportion import proportions_ztest

count = 52
nobs = 100
claimed_prop = 0.60

z_stat, p_value = proportions_ztest(count=count, nobs=nobs, value=claimed_prop)
print('z-statistic:', z_stat)
print('p-value:', p_value)
```

### Line-by-line explanation
1. Import the proportion z-test function.
2. Set the number of successes.
3. Set the total number of observations.
4. Set the claimed proportion.
5. Run the one-proportion z-test.
6. Print the z-statistic.
7. Print the p-value.

## Example 3: Two-sample t-test
```python
from scipy import stats

group_a = [70, 72, 68, 75, 71]
group_b = [65, 66, 64, 67, 63]

stat, p_value = stats.ttest_ind(group_a, group_b, equal_var=False)
print('t-statistic:', stat)
print('p-value:', p_value)
```

### Line-by-line explanation
1. Import SciPy stats.
2. Define group A values.
3. Define group B values.
4. Run Welch’s two-sample t-test.
5. Print the t-statistic.
6. Print the p-value.

## Example 4: Two-proportion z-test
```python
from statsmodels.stats.proportion import proportions_ztest

count = [52, 45]
nobs = [100, 100]

z_stat, p_value = proportions_ztest(count, nobs)
print('z-statistic:', z_stat)
print('p-value:', p_value)
```

### Line-by-line explanation
1. Import the proportion test function.
2. Set the success counts for both groups.
3. Set the sample sizes for both groups.
4. Run the two-proportion z-test.
5. Print the z-statistic.
6. Print the p-value.

## Example 5: Chi-square goodness-of-fit and independence
```python
import numpy as np
from scipy import stats
from scipy.stats import chi2_contingency

observed = [30, 25, 20, 25]
expected = [25, 25, 25, 25]
chi_stat, p_value = stats.chisquare(observed, expected)
print('GOF chi-square:', chi_stat, 'p-value:', p_value)

table = np.array([[50, 30], [20, 40]])
chi2, p, dof, exp = chi2_contingency(table)
print('Independence chi-square:', chi2, 'p-value:', p, 'dof:', dof)
```

### Line-by-line explanation
1. Import NumPy.
2. Import SciPy stats.
3. Import chi-square contingency helper.
4. Set observed frequencies.
5. Set expected frequencies.
6. Run chi-square goodness-of-fit.
7. Print the GOF result.
8. Create a contingency table.
9. Run chi-square independence testing.
10. Print the statistic, p-value, and degrees of freedom.

## Quick practice tasks
- Re-run the tests with alpha values `0.01`, `0.05`, and `0.10`.
- Change the sample size and observe how the p-value behaves.
- Modify the contingency table and see how chi-square changes.

## Output Interpretation Guide
- If `p-value <= alpha`, reject `H0`.
- If `p-value > alpha`, fail to reject `H0`.
- A small chi-square p-value suggests the observed counts differ from expectation.
- In independence testing, a small p-value suggests the variables may be associated.
