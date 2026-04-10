# Hypothesis Testing Suite (Merged)

This file merges:
- Intro to Hypothesis Testing
- One Sample Tests
- Two Sample Tests
- Chi-Squared Tests

## 1. Hypothesis Testing Foundations
- Null hypothesis `H0`: default/no-effect claim.
- Alternative `H1`/`Ha`: effect/difference claim.
- p-value: probability of obtaining result as extreme (or more) under `H0`.
- Significance level `\alpha`: Type I error tolerance.
- Decision:
  - if p-value <= alpha: reject `H0`
  - else: fail to reject `H0`
- Common alpha values retained from notes: `0.01`, `0.05`, `0.10`.

## 2. Error Types
- Type I error (`\alpha`): reject true `H0` (false positive).
- Type II error (`\beta`): fail to reject false `H0` (false negative).
- Power = `1 - \beta`.

## 3. Tail Types
- Two-tailed: checks any difference.
- Right-tailed: checks increase.
- Left-tailed: checks decrease.

## 4. One-Sample Tests
- One-sample mean test (often t-test): compare sample mean with claimed population mean.
- One-sample proportion test (z-test): compare sample proportion with claimed proportion.
- Practical rule retained from notes:
  - z-test is commonly used when sample size is large (`n >= 30`) and population variance is known.
  - t-test is commonly used when sample size is smaller (`n < 30`) or population variance is unknown.

## 5. Two-Sample Tests
- Two-sample mean comparison (independent t-test).
- Two-sample proportion comparison (two-proportion z-test).
- Paired-data scenario is different from independent-sample scenario.

## 6. Chi-Squared Tests
- For categorical counts.
- Goodness-of-fit: observed vs expected category frequencies.
- Independence test: association between two categorical variables in contingency table.
- Formula:

$$\chi^2 = \sum \frac{(O_i-E_i)^2}{E_i}$$

- Importance retained from notes: tests distribution fit and association in categorical data.
- Limitation retained from notes: large-sample assumptions; very small expected counts can weaken approximation quality.

## 7. Common Misconceptions
- Fail to reject is not proof that `H0` is true.
- p-value is not the probability that `H0` is true.
- Choice of test depends on data type and design.
- Chi-square is for counts, not continuous raw values.

## 8. Python Quick Block
```python
from scipy import stats
from scipy.stats import chi2_contingency
from statsmodels.stats.proportion import proportions_ztest
import numpy as np

# One-sample mean
sample = [72, 68, 75, 70, 71, 69, 73, 74, 67, 72]
print('one-sample t:', stats.ttest_1samp(sample, popmean=70))

# Two-sample mean
g1 = [70, 72, 68, 75, 71]
g2 = [65, 66, 64, 67, 63]
print('two-sample t:', stats.ttest_ind(g1, g2, equal_var=False))

# One-sample proportion
print('one-proportion z:', proportions_ztest(count=52, nobs=100, value=0.60))

# Two-proportion z
print('two-proportion z:', proportions_ztest(count=[52, 45], nobs=[100, 100]))

# Chi-square independence
table = np.array([[50, 30], [20, 40]])
print('chi-square:', chi2_contingency(table))
```

## 9. Exam Pattern Checklist
- Write `H0` and `H1` correctly.
- Identify tails correctly.
- Choose the correct test (t, z, chi-square).
- Interpret p-value with alpha.
- Explain Type I, Type II, and power.

## 10. Anime Intuition
- Code Geass and Death Note both fit this chapter: strategic decisions are made only after evidence is evaluated against a baseline assumption.

## 11. Last-Day Revision
- Hypothesis testing is evidence-based decision making.
- Always match test to variable type and sample design.
- Use p-value vs alpha rule consistently.
- Remember error trade-offs and power.

## 12. Detailed Walkthrough
### A. Step-by-step hypothesis testing template
1. State `H0` and `H1` using population parameter.
2. Choose alpha and test direction (left/right/two-tailed).
3. Select test by data type and design.
4. Compute test statistic and p-value.
5. Compare p-value with alpha.
6. Write statistical conclusion and practical interpretation.

### B. Test selection map
- One numeric sample mean -> one-sample t-test (common).
- One sample proportion -> one-proportion z-test.
- Two independent numeric groups -> two-sample t-test.
- Two independent proportions -> two-proportion z-test.
- Categorical counts in table -> chi-square test.

### C. Chi-square practical conditions
Chi-square methods assume count data and reasonable expected frequencies. For very small expected frequencies, approximation quality may vary.

### D. Error trade-off
Lower alpha reduces false positives (Type I) but can increase false negatives (Type II), so power discussion is important in interpretation.

## 13. Notes Coverage Check
Included from your notes:
- Null and alternative hypotheses: included.
- Tail types (two/right/left): included.
- Type I, Type II, alpha, and power: included.
- p-value decision rule: included.
- One-sample mean/proportion tests: included.
- Two-sample tests (mean/proportion): included.
- Chi-square goodness-of-fit and independence: included.
- Python tools (`scipy`, `statsmodels`) aligned with earlier notes: included.
- Alpha value conventions (`0.01`, `0.05`, `0.10`) and one-sample z/t rule-of-thumb: explicitly included.

No concept intentionally removed.
