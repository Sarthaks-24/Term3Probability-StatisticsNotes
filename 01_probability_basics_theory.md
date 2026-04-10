# Probability Distribution - Theory

## Scope
This theory file follows the supplied probability-distribution notes and keeps the transcript noise out. It covers descriptive statistics, probability distribution basics, discrete vs continuous ideas, the binomial distribution, and the class examples about demand-day simulation and fair/unfair outcomes.

## 1. Concept Explanation
Probability distribution is the way we describe how likelihood is spread across possible values of a random variable. In simple words, it answers two questions:
- What values can happen?
- How likely is each value?

The class notes also connect this with descriptive statistics because before interpreting a distribution, you usually want to understand its center and spread.

## 2. Core Theory
### Descriptive statistics from the notes
- Central tendency identifies a single value that represents the data.
- Mean: average of all data points.
- Median: middle value after sorting.
- Mode: most frequent value.

### Dispersion from the notes
- Variance: average of squared distances from the mean.
- Standard deviation: square root of variance.
- Interquartile range (IQR): `Q3 - Q1`, showing the middle 50% of the data.
- Percentiles: show relative standing in a dataset.

### Probability basics
- Probability measures how likely an outcome is.
- All probabilities in a valid distribution are non-negative.
- The total probability of all possible outcomes is 1.

### Distribution types
- Discrete distribution: values are countable, such as die rolls or success counts.
- Continuous distribution: values can lie anywhere in an interval, such as heights.

Added for clarity:
- For continuous data, exam questions usually talk about probability over an interval rather than a single exact point.

### Binomial distribution from the notes
Use a binomial model when there are exactly two mutually exclusive outcomes per trial, such as success/failure.

$$P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}$$

Where:
- `n` = number of trials
- `p` = probability of success
- `k` = number of successes

Binomial moments from the notes:
- Expected value: `E(X) = np`
- Variance: `Var(X) = np(1-p)`

### How to get the values in exam questions
- `n` is usually provided as total number of trials.
- `p` is usually provided as success probability; in data-based questions it may be estimated from historical frequency.
- `k` is the requested number of successes in the question.
- For mean/median/mode/variance/SD/IQR/percentile, the dataset is usually provided and you compute these directly.
- If a probability table is given, first verify that all entries are non-negative and sum to 1.

## 3. Common Misconceptions
- A probability distribution is not a single probability number.
- Discrete and continuous are not the same thing.
- A fair-looking outcome is not guaranteed unless the probabilities support it.
- Students often forget that the binomial formula is for exactly `k` successes, not for at least `k` or at most `k`.
- Mean and median are not always close if the data are skewed.

## 4. Python Integration
The companion code file shows how to simulate demand-day outcomes, check whether a distribution is valid, and estimate binomial probabilities with NumPy.

Typical tools used:
- NumPy for simulation and random choice
- Pandas for counting outcomes in a tabular form
- Matplotlib for visualizing frequency patterns

## 5. Question Patterns
### Theory questions
- Define probability, sample space, event, and random variable.
- Distinguish between a probability distribution and a single probability value.
- Explain the difference between discrete and continuous distributions with one example each.
- State the binomial probability formula and identify the meaning of `n`, `p`, and `k`.
- Explain mean, median, mode, variance, standard deviation, IQR, and percentile in one or two lines each.
- Describe why a distribution must have probabilities that are non-negative and sum to 1.

### Numerical questions
- Compute `P(X = k)` for a given binomial setup.
- Find `P(X >= k)` or `P(X <= k)` by combining binomial terms when needed.
- Check whether a given probability table is valid.
- Find `E(X)` and `Var(X)` for a binomial variable from `n` and `p`.
- Interpret a percentile statement such as "95th percentile" in words.
- Decide whether a situation is better modeled as discrete or continuous.

### Python-based questions
- Simulate 10,000 demand days using the given `0.55`, `0.30`, `0.15` probabilities.
- Estimate the probability of a fair coin outcome using simulation and compare it with the theoretical value.
- Plot the frequency of simulated categories and comment on whether the result matches the expected distribution.
- Write a short NumPy program to validate a distribution table.
- Use Pandas to count observed outcomes from a simulated dataset.
- Change the probabilities and observe how the outcome frequencies shift.

## 6. Solved Examples
### Example 1: Notes-based distribution check
The probabilities `0.55`, `0.30`, and `0.15` form a valid distribution because they are all non-negative and their sum is `1`.

### Example 2: Binomial calculation
If `n = 5`, `p = 0.4`, and `k = 2`, then:

$$P(X=2)=\binom{5}{2}(0.4)^2(0.6)^3$$

This is the exact probability of getting 2 successes in 5 trials.

### Python-based example idea
Simulate a high/medium/low demand process for 10,000 days and compare the simulated frequencies with `0.55`, `0.30`, and `0.15`.

## 7. Anime-Based Intuition
- Solo Leveling: distribution is like power being spread across many possible outcomes; some outcomes are rare, some are common.
- Dr Stone: repeated experiments and counting outcomes help you see the pattern clearly.

## 8. Quick Revision Notes
- Probability distribution tells how likelihood is spread across values.
- Mean, median, mode describe center.
- Variance, standard deviation, IQR, percentiles describe spread.
- Discrete = countable values.
- Continuous = interval-based values.
- Binomial applies to two-outcome trials.
- Binomial mean = `np`.
- Binomial variance = `np(1-p)`.

## 9. Extra (Good to Know for Exams)
- Added for clarity: a probability table, a graph, or a formula can all represent a distribution.
- Added for clarity: if a distribution is skewed, median often gives a better center than mean.
- Added for clarity: in real applications like e-commerce, demand probabilities are often estimated from historical data.
