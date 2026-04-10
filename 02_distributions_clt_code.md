# Normal Distribution and CLT - Code

This file contains executable Python examples for normal distribution, Z-scores, and the Central Limit Theorem.

## Example 1: Simulate normal data and inspect summary values
```python
import numpy as np

data = np.random.normal(loc=70, scale=10, size=1000)

print('Sample mean:', np.mean(data))
print('Sample std:', np.std(data))
```

### Line-by-line explanation
1. Import NumPy.
2. Generate 1,000 values around mean 70 with standard deviation 10.
3. Print the sample mean.
4. Print the sample standard deviation.

## Example 2: Compute Z-scores
```python
import numpy as np

data = np.array([55, 60, 70, 80, 90])
z_scores = (data - np.mean(data)) / np.std(data)

print('Data:', data)
print('Z-scores:', z_scores)
```

### Line-by-line explanation
1. Import NumPy.
2. Create a small dataset.
3. Standardize each value using the Z-score formula.
4. Print the raw data.
5. Print the standardized values.

## Example 3: CLT simulation from a skewed population
```python
import numpy as np
import matplotlib.pyplot as plt

population = np.random.exponential(scale=2, size=10000)
sample_means = [np.mean(np.random.choice(population, 30)) for _ in range(1000)]

plt.hist(sample_means, bins=30, edgecolor='black')
plt.title('Sampling Distribution of Means (n=30)')
plt.xlabel('Sample Mean')
plt.ylabel('Frequency')
plt.show()
```

### Line-by-line explanation
1. Import NumPy.
2. Import Matplotlib for plotting.
3. Create a skewed population using an exponential distribution.
4. Draw repeated samples of size 30 and compute each sample mean.
5. Plot the distribution of the sample means.
6. Add the title.
7. Label the x-axis.
8. Label the y-axis.
9. Show the chart.

## Example 4: Standard normal transformation check
```python
import numpy as np

mu = 50
sigma = 8
x = np.array([42, 50, 58])

z = (x - mu) / sigma
print('Z-scores:', z)
```

### Line-by-line explanation
1. Import NumPy.
2. Set the mean.
3. Set the standard deviation.
4. Create a small set of values.
5. Convert each value to a Z-score.
6. Print the result.

## Quick practice tasks
- Change the mean and standard deviation in the normal simulation.
- Increase the sample size in CLT from 30 to 50 and compare the histogram.
- Replace the exponential population with another skewed population and observe the sample means.

## Output Interpretation Guide
- Sample mean and sample standard deviation should be close to the chosen simulation parameters.
- Z-scores near 0 are near the mean.
- The CLT histogram should look more bell-shaped than the original skewed population.
