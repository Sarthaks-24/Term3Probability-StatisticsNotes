# Distributions and CLT (Merged)

This file merges:
- Binomial Distribution
- Normal Distribution
- Central Limit Theorem
- Other Important Distributions

## 1. Binomial Distribution
- Use when:
  - fixed number of trials `n`
  - two outcomes per trial
  - independent trials
  - constant success probability `p`
- Formula:

$$P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}$$

- Mean:

$$E(X)=np$$

- Variance:

$$Var(X)=np(1-p)$$

## 2. Normal Distribution
- Bell-shaped and symmetric about mean `\mu`.
- Spread controlled by standard deviation `\sigma`.
- Empirical rule:
  - 68% within 1 SD
  - 95% within 2 SD
  - 99.7% within 3 SD
- Standard normal has mean 0 and SD 1.
- Z-score:

$$Z=\frac{X-\mu}{\sigma}$$

- Common applications retained from notes: height, IQ, and exam scores are often modeled using normal distribution.

## 3. Central Limit Theorem (CLT)
- Distribution of sample means approaches normal as sample size increases.
- In basic exam settings, `n >= 30` is a common rule of thumb.
- CLT is about sample means, not raw population values.

## 4. Other Important Distributions
From your existing merged notes (with earlier source-gap caution), these were retained:
- Uniform distribution: outcomes equally likely over a range/set.
- Poisson distribution: count events in fixed interval.
- Geometric distribution: trials until first success.
- Exponential distribution: waiting time between events.

Note: exact class-specific handwritten coverage may vary; this may vary depending on what was in `other.pdf`.

## 5. Common Misconceptions
- Binomial is not for more than two outcomes per trial.
- Normal distribution is not guaranteed for every real dataset.
- CLT does not make original data normal; it normalizes the sampling distribution of means.
- Z-score is standardized position, not raw score.

## 6. Python Quick Block
```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import binom, poisson

# Binomial probability
print('P(X=4) for Bin(10,0.3):', binom.pmf(4, 10, 0.3))

# Normal simulation
normal_data = np.random.normal(50, 10, 1000)

# CLT simulation from skewed population
population = np.random.exponential(scale=2, size=10000)
sample_means = [np.mean(np.random.choice(population, 30)) for _ in range(1000)]

plt.hist(sample_means, bins=30, edgecolor='black')
plt.title('CLT: Sample Means')
plt.show()

print('Poisson P(X=3), mu=2.5:', poisson.pmf(3, mu=2.5))
```

## 7. Exam Pattern Checklist
- Identify whether a scenario is binomial.
- Compute exact binomial probabilities.
- Use empirical rule and Z-score interpretation.
- Explain CLT in words and by simulation idea.
- Match scenario to distribution type (uniform/Poisson/geometric/exponential).

## 8. Anime Intuition
- Frieren: most moments cluster near center with rare extremes, like normal distribution.
- Demon Slayer: repeated trials reveal stable patterns, like CLT through repeated sampling.

## 9. Last-Day Revision
- Binomial conditions must all hold.
- Normal: center + spread + symmetry.
- CLT: sample means become approximately normal for large `n`.
- Know one real use-case for each major distribution.

## 10. Detailed Walkthrough
### A. Binomial question flow
Before using the formula, verify all four conditions:
1. fixed `n`
2. two outcomes per trial
3. independence
4. constant `p`

Then identify what is asked:
- exactly `k`
- at least / at most (sum relevant terms)

### B. Normal distribution and Z-score interpretation
Z-score standardizes values from different scales. If two students are from different classes with different means and standard deviations, Z-score comparison is usually fairer than raw score comparison.

### C. CLT practical meaning
CLT justifies many inferential methods because sample means become approximately normal even if raw data are not normal. This may vary for very small samples or highly skewed populations.

CLT applications retained from notes: quality control, hypothesis testing, and machine learning workflows that rely on normal-approximation reasoning.

### D. Other distributions context
Uniform, Poisson, geometric, and exponential are retained as general exam-relevant models because the handwritten `other.pdf` content was unavailable as machine-readable text.

## 11. Notes Coverage Check
Included from your notes:
- Binomial PMF, mean, variance: included.
- Normal distribution characteristics and empirical rule: included.
- Z-score and standard normal concepts: included.
- CLT definition, sample-size rule of thumb, and use-cases: included.
- Normal distribution application examples (height/IQ/exam scores): explicitly included.
- Other important distributions: included at general level with source-gap caution.

Known source limitation:
- Exact handwritten points from `other.pdf` cannot be fully verified without OCR/text extraction.
