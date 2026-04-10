# Other Distributions - Code

This file contains executable Python examples for the standard distributions commonly grouped under "other distributions": uniform, Poisson, geometric, and exponential.

## Example 1: Uniform simulation
```python
import numpy as np
import matplotlib.pyplot as plt

values = np.random.uniform(low=0, high=10, size=1000)

print('Sample mean:', np.mean(values))
print('Sample min:', np.min(values))
print('Sample max:', np.max(values))

plt.hist(values, bins=20, edgecolor='black')
plt.title('Uniform Simulation')
plt.xlabel('Value')
plt.ylabel('Frequency')
plt.show()
```

### Line-by-line explanation
1. Import NumPy.
2. Import Matplotlib.
3. Generate 1,000 uniformly distributed values.
4. Print the sample mean.
5. Print the minimum value.
6. Print the maximum value.
7. Plot the histogram.
8. Add the title.
9. Label the x-axis.
10. Label the y-axis.
11. Show the plot.

## Example 2: Poisson simulation
```python
import numpy as np
from scipy.stats import poisson

counts = np.random.poisson(lam=3, size=1000)

print('Sample mean:', np.mean(counts))
print('P(X=2) with lambda=3:', poisson.pmf(2, mu=3))
```

### Line-by-line explanation
1. Import NumPy.
2. Import Poisson tools from SciPy.
3. Simulate 1,000 Poisson counts.
4. Print the sample mean.
5. Print one exact Poisson probability.

## Example 3: Geometric simulation
```python
import numpy as np
from scipy.stats import geom

trials = np.random.geometric(p=0.2, size=1000)

print('Sample mean trials:', np.mean(trials))
print('P(X=3) with p=0.2:', geom.pmf(3, 0.2))
```

### Line-by-line explanation
1. Import NumPy.
2. Import geometric tools from SciPy.
3. Simulate the number of trials until first success.
4. Print the average number of trials.
5. Print a probability for first success on the third trial.

## Example 4: Exponential simulation
```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import expon

waiting_times = np.random.exponential(scale=2, size=1000)

print('Sample mean waiting time:', np.mean(waiting_times))
print('PDF at x=1, scale=2:', expon.pdf(1, scale=2))

plt.hist(waiting_times, bins=30, edgecolor='black')
plt.title('Exponential Waiting Times')
plt.xlabel('Waiting time')
plt.ylabel('Frequency')
plt.show()
```

### Line-by-line explanation
1. Import NumPy.
2. Import Matplotlib.
3. Import exponential tools from SciPy.
4. Simulate 1,000 waiting times.
5. Print the average waiting time.
6. Print one density value.
7. Plot the histogram.
8. Add the title.
9. Label the x-axis.
10. Label the y-axis.
11. Show the plot.

## Quick practice tasks
- Change the uniform range and observe the histogram.
- Increase the Poisson rate and see how the counts shift.
- Change the geometric success probability and compare the average number of trials.
- Change the exponential scale and inspect the waiting-time spread.

## Output Interpretation Guide
- Uniform simulation should look roughly flat across the range.
- Poisson output is for event counts in a fixed interval.
- Geometric output measures trials until first success.
- Exponential output measures continuous waiting time.
