# Hypothesis Testing - Code

This file contains executable Python examples for one-sample tests, two-sample tests, proportion tests, and chi-square tests.

## Example 1: One-sample mean test (simulation-based p-value)
```python
import numpy as np

sample_marks = [72, 68, 75, 70, 71, 69, 73, 74, 67, 72]
claimed_mean = 70
arr = np.array(sample_marks, dtype=float)

observed_stat = abs(arr.mean() - claimed_mean)

# Bootstrap-style null simulation around claimed mean
rng = np.random.default_rng(42)
centered = arr - arr.mean()
sim_stats = []
for _ in range(5000):
	sim = rng.choice(centered, size=arr.size, replace=True) + claimed_mean
	sim_stats.append(abs(sim.mean() - claimed_mean))

p_value = np.mean(np.array(sim_stats) >= observed_stat)
print('Observed |mean-claimed_mean|:', observed_stat)
print('p-value:', p_value)
```

### Line-by-line explanation
1. Import NumPy.
2. Create a sample of marks.
3. Set the claimed mean.
4. Convert data into a numeric array.
5. Compute observed distance from the claim.
6. Generate null-style simulated samples around the claim.
7. Compute simulated distances for each run.
8. Approximate p-value as the proportion of simulated distances at least as extreme.
9. Print the observed statistic and p-value.

## Example 2: One-sample proportion test (binomial simulation)
```python
import numpy as np

count = 52
nobs = 100
claimed_prop = 0.60

observed_prop = count / nobs
observed_stat = abs(observed_prop - claimed_prop)

rng = np.random.default_rng(42)
sim_counts = rng.binomial(n=nobs, p=claimed_prop, size=10000)
sim_props = sim_counts / nobs
p_value = np.mean(np.abs(sim_props - claimed_prop) >= observed_stat)

print('Observed proportion:', observed_prop)
print('p-value:', p_value)
```

### Line-by-line explanation
1. Import NumPy.
2. Set the number of successes.
3. Set the total number of observations.
4. Set the claimed proportion.
5. Compute observed sample proportion and its distance from claim.
6. Simulate many samples under the null claim.
7. Approximate p-value from simulation extremeness.
8. Print observed proportion and p-value.

## Example 3: Two-sample mean test (permutation)
```python
import numpy as np

group_a = [70, 72, 68, 75, 71]
group_b = [65, 66, 64, 67, 63]
a = np.array(group_a, dtype=float)
b = np.array(group_b, dtype=float)

observed_stat = abs(a.mean() - b.mean())

rng = np.random.default_rng(42)
combined = np.concatenate([a, b])
n_a = a.size
perm_stats = []
for _ in range(10000):
	shuffled = rng.permutation(combined)
	perm_a = shuffled[:n_a]
	perm_b = shuffled[n_a:]
	perm_stats.append(abs(perm_a.mean() - perm_b.mean()))

p_value = np.mean(np.array(perm_stats) >= observed_stat)

print('Observed |mean_a-mean_b|:', observed_stat)
print('p-value:', p_value)
```

### Line-by-line explanation
1. Import NumPy.
2. Define group A values.
3. Define group B values.
4. Convert groups to numeric arrays.
5. Compute observed mean difference.
6. Shuffle pooled data repeatedly under null of no group effect.
7. Build permutation distribution of mean differences.
8. Approximate p-value and print results.

## Example 4: Two-proportion test (permutation)
```python
import numpy as np

count = [52, 45]
nobs = [100, 100]

successes_a, successes_b = count
size_a, size_b = nobs

data = np.array([1] * successes_a + [0] * (size_a - successes_a) +
				[1] * successes_b + [0] * (size_b - successes_b))
labels = np.array([0] * size_a + [1] * size_b)

prop_a = successes_a / size_a
prop_b = successes_b / size_b
observed_stat = abs(prop_a - prop_b)

rng = np.random.default_rng(42)
perm_stats = []
for _ in range(10000):
	shuffled_labels = rng.permutation(labels)
	pa = data[shuffled_labels == 0].mean()
	pb = data[shuffled_labels == 1].mean()
	perm_stats.append(abs(pa - pb))

p_value = np.mean(np.array(perm_stats) >= observed_stat)

print('Observed |p_a-p_b|:', observed_stat)
print('p-value:', p_value)
```

### Line-by-line explanation
1. Import NumPy.
2. Set the success counts for both groups.
3. Set the sample sizes for both groups.
4. Build binary outcome data and group labels.
5. Compute observed difference in proportions.
6. Shuffle group labels repeatedly under null.
7. Approximate p-value from permutation distribution.
8. Print observed statistic and p-value.

## Example 5: Chi-square goodness-of-fit and independence (Monte Carlo)
```python
import numpy as np

observed = [30, 25, 20, 25]
expected = [25, 25, 25, 25]
observed = np.array(observed, dtype=float)
expected = np.array(expected, dtype=float)

chi_stat = np.sum((observed - expected) ** 2 / expected)

rng = np.random.default_rng(42)
probs = expected / expected.sum()
sim_stats = []
for _ in range(10000):
	sim = rng.multinomial(int(observed.sum()), probs)
	sim_stats.append(np.sum((sim - expected) ** 2 / expected))

p_value = np.mean(np.array(sim_stats) >= chi_stat)
print('GOF chi-square:', chi_stat, 'p-value:', p_value)

table = np.array([[50, 30], [20, 40]])
row_tot = table.sum(axis=1, keepdims=True)
col_tot = table.sum(axis=0, keepdims=True)
grand_tot = table.sum()
expected_ind = (row_tot @ col_tot) / grand_tot

chi2 = np.sum((table - expected_ind) ** 2 / expected_ind)

# Permutation p-value for independence
flat = np.repeat(np.arange(table.shape[1]), table.sum(axis=0))
labels = np.repeat(np.arange(table.shape[0]), table.sum(axis=1))
perm_stats = []
for _ in range(5000):
	shuffled = rng.permutation(flat)
	sim_table = np.zeros_like(table)
	for r in range(table.shape[0]):
		cols = shuffled[labels == r]
		for c in range(table.shape[1]):
			sim_table[r, c] = np.sum(cols == c)
	exp_sim = (sim_table.sum(axis=1, keepdims=True) @ sim_table.sum(axis=0, keepdims=True)) / sim_table.sum()
	perm_stats.append(np.sum((sim_table - exp_sim) ** 2 / exp_sim))

p = np.mean(np.array(perm_stats) >= chi2)
dof = (table.shape[0] - 1) * (table.shape[1] - 1)
print('Independence chi-square:', chi2, 'p-value:', p, 'dof:', dof)
```

### Line-by-line explanation
1. Import NumPy.
2. Set observed and expected frequencies for goodness-of-fit.
3. Compute chi-square statistic directly from the formula.
4. Approximate p-value using multinomial simulation under expected probabilities.
5. Print the GOF result.
6. Create a contingency table for independence.
7. Compute expected counts and chi-square statistic for independence.
8. Approximate independence p-value via permutation.
9. Print statistic, p-value, and degrees of freedom.

## Quick practice tasks
- Re-run the tests with alpha values `0.01`, `0.05`, and `0.10`.
- Change the sample size and observe how the p-value behaves.
- Modify the contingency table and see how chi-square changes.

## Output Interpretation Guide
- If `p-value <= alpha`, reject `H0`.
- If `p-value > alpha`, fail to reject `H0`.
- A small chi-square p-value suggests the observed counts differ from expectation.
- In independence testing, a small p-value suggests the variables may be associated.
