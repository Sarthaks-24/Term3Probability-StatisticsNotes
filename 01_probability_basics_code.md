# Probability Distribution - Code

This file contains executable Python examples for the probability-distribution notes: validating a distribution, simulating demand-day categories, checking a fair vs biased coin, and calculating a binomial probability.

## Example 1: Validate the class demand distribution
```python
import numpy as np

labels = np.array(['High', 'Medium', 'Low'])
probs = np.array([0.55, 0.30, 0.15])

is_valid = np.all(probs >= 0) and np.isclose(probs.sum(), 1.0)
print('Valid distribution:', is_valid)
print('Sum of probabilities:', probs.sum())
```

### Line-by-line explanation
1. Import NumPy for array math.
2. Store the demand categories from the notes.
3. Store the class probabilities.
4. Check that no probability is negative and the total is 1.
5. Print the validity result.
6. Print the probability sum for confirmation.

## Example 2: Simulate 10,000 demand days
```python
import numpy as np
import pandas as pd

labels = np.array(['High', 'Medium', 'Low'])
probs = np.array([0.55, 0.30, 0.15])

days = np.random.choice(labels, size=10000, p=probs)
counts = pd.Series(days).value_counts().sort_index()

print(counts)
print('\nEstimated proportions:\n', counts / len(days))
```

### Line-by-line explanation
1. Import NumPy.
2. Import Pandas for neat counting.
3. Define labels and probabilities.
4. Simulate 10,000 days using the distribution.
5. Count the outcomes.
6. Print raw counts.
7. Print estimated proportions.

## Example 3: Fair coin vs biased coin
```python
import numpy as np

coin = np.array(['H', 'T'])
fair_probs = np.array([0.5, 0.5])
biased_probs = np.array([0.7, 0.3])

fair_sample = np.random.choice(coin, size=1000, p=fair_probs)
biased_sample = np.random.choice(coin, size=1000, p=biased_probs)

print('Fair coin heads proportion:', np.mean(fair_sample == 'H'))
print('Biased coin heads proportion:', np.mean(biased_sample == 'H'))
```

### Line-by-line explanation
1. Import NumPy.
2. Define coin outcomes.
3. Define fair probabilities.
4. Define biased probabilities.
5. Simulate fair coin tosses.
6. Simulate biased coin tosses.
7. Estimate the heads proportion for the fair coin.
8. Estimate the heads proportion for the biased coin.

## Example 4: Binomial probability and moments
```python
import numpy as np

n = 5
p = 0.4
k = 2

# Compute nCk without external modules
numerator = np.prod(np.arange(n - k + 1, n + 1))
denominator = np.prod(np.arange(1, k + 1))
nck = numerator / denominator

probability = nck * (p ** k) * ((1 - p) ** (n - k))
expected_value = n * p
variance = n * p * (1 - p)

print('P(X=2):', probability)
print('E(X):', expected_value)
print('Var(X):', variance)
```

### Line-by-line explanation
1. Import NumPy.
2. Set number of trials.
3. Set success probability.
4. Set the success count to calculate.
5. Compute `nCk` using products of integer ranges.
6. Compute the exact binomial probability.
7. Compute the expected value.
8. Compute the variance.
9. Print the results.

## Quick practice tasks
- Change the demand probabilities and see how the simulated proportions move.
- Increase the number of simulated days from 10,000 to 50,000 and observe stability.
- Modify `n`, `p`, and `k` in the binomial example and check how the probability changes.

## Output Interpretation Guide
- A valid distribution must have non-negative probabilities and total 1.
- Simulation counts should get closer to the given probabilities as sample size increases.
- A biased coin should produce a noticeably uneven heads proportion.
- The binomial output gives the probability of exactly `k` successes.
