# Hypothesis Testing - Theory

## Scope
This file follows the hypothesis-testing notes only. It covers the null and alternative hypotheses, p-values, significance levels, one-sample tests, two-sample tests, and chi-square tests.

## 1. Concept Explanation
Hypothesis testing is a structured way to decide whether a pattern in sample data is strong enough to say something about the population.

The workflow is simple:
1. Start with a default claim.
2. Compare sample evidence against it.
3. Use a p-value and significance level to make a decision.

## 2. Core Theory
### Basic terms from the notes
- Null hypothesis (`H0`): the default assumption, usually meaning no effect or no difference.
- Alternative hypothesis (`H1` or `Ha`): the claim that there is an effect, difference, or change.
- p-value: the probability of seeing a result at least as extreme as the observed one, assuming `H0` is true.
- Significance level (`alpha`): the maximum acceptable risk of Type I error.

### Decision rule
- If `p-value <= alpha`, reject `H0`.
- If `p-value > alpha`, fail to reject `H0`.

### Common alpha values from the notes
- `0.01` for a strict test
- `0.05` for a common balanced choice
- `0.10` for a less strict test

### Error types
- Type I error (`alpha`): rejecting a true `H0`.
- Type II error (`beta`): failing to reject a false `H0`.
- Power: `1 - beta`, meaning the chance of correctly detecting a real effect.

### Tail types
- Two-tailed test: checks for a difference in either direction.
- Right-tailed test: checks for an increase.
- Left-tailed test: checks for a decrease.

### One-sample tests
- One-sample mean test: compares a sample mean to a claimed population mean.
- One-sample proportion test: compares a sample proportion to a claimed population proportion.

Added for clarity:
- The notes use a t-test for one-sample mean when the sample is small or population variance is unknown.
- The notes use a z-test for one-sample proportion.

### Two-sample tests
- Two-sample mean test: compares the means of two groups.
- Two-sample proportion test: compares two proportions.
- Independent and paired designs are not the same; the test choice depends on how the data were collected.

### Chi-square tests
- Goodness-of-fit: checks whether observed category frequencies match expected frequencies.
- Independence test: checks whether two categorical variables are associated.

Formula:

$$\chi^2 = \sum \frac{(O_i - E_i)^2}{E_i}$$

Where:
- `O_i` = observed frequency
- `E_i` = expected frequency

### How to get the values in exam questions
- `H0` and `H1` come from the claim statement in the question (for example, "mean is 70" vs "mean is not 70").
- `alpha` is usually provided; if not specified, many exam problems use `0.05` by default.
- p-value is obtained from test-statistic tables/calculators or approximated via simulation in Python.
- For one-sample mean tests, you usually get sample size `n`, sample mean, and sample standard deviation from the data or summary.
- For proportion tests, the question usually gives count of successes and total observations.
- In chi-square tests, `O_i` are observed counts from the table; `E_i` are expected counts under `H0` (either directly given or computed from row/column totals).

## 3. Common Misconceptions
- Failing to reject `H0` is not the same as proving `H0` is true.
- The p-value is not the probability that `H0` is true.
- A correct test depends on the data type and study design.
- Chi-square tests are for counts, not raw continuous values.
- A small p-value means the data are unusual under `H0`, not that the alternative is automatically practical or important.

## 4. Python Integration
The companion code file shows how to run one-sample, two-sample, proportion, and chi-square style analyses using only NumPy/Pandas and simulation-based logic.

Typical tools used:
- NumPy for calculations, randomization tests, and Monte Carlo p-value approximation
- Pandas for grouped tables and data handling
- Matplotlib for optional visualization of simulation results

## 5. Question Patterns
### Theory questions
- Define `H0`, `H1`, p-value, and significance level `alpha`.
- Explain Type I error, Type II error, and power.
- Distinguish right-tailed, left-tailed, and two-tailed tests using the wording of a claim.
- Explain when to use a one-sample mean test, a one-sample proportion test, a two-sample test, and a chi-square test.
- Distinguish chi-square goodness-of-fit from chi-square independence.
- State why "fail to reject `H0`" is not the same as "accept `H0`".

### Numerical questions
- Decide whether to reject `H0` from a given p-value and alpha.
- Interpret the result of a one-sample t-test for a mean claim.
- Interpret the result of a one-proportion z-test for a percentage claim.
- Choose the correct tail for a claim such as "greater than", "less than", or "different from".
- Use chi-square to test whether observed category counts differ from expected counts.
- Use chi-square to decide whether two categorical variables appear associated.

### Python-based questions
- Run a one-sample mean test using a simulation-based p-value and interpret it.
- Test a sample proportion against a claimed percentage with binomial simulation.
- Compare two groups using a permutation test.
- Perform chi-square goodness-of-fit on category counts with Monte Carlo approximation.
- Perform chi-square independence testing on a contingency table with permutation logic.
- Write a short script that compares the decision for `alpha = 0.01`, `0.05`, and `0.10`.

## 6. Solved Examples
### Example 1: One-sample mean
If a teacher claims the class average is 70 and your sample gives a different mean, the test checks whether that difference is likely real or just random chance.

### Example 2: One-sample proportion
If 52 out of 100 people like a product and the claimed proportion is 60%, the test checks whether 0.52 is meaningfully different from 0.60.

### Example 3: Chi-square goodness-of-fit
If the observed counts are `[30, 25, 20, 25]` and the expected counts are `[25, 25, 25, 25]`, the chi-square test checks whether the difference is more than random variation.

## 7. Anime-Based Intuition
- Code Geass: you start with a plan, gather evidence, and then decide whether the evidence supports the original assumption.
- Death Note: judgment changes only after comparing new evidence against the baseline claim.

## 8. Quick Revision Notes
- `H0` = default claim.
- `H1` = alternative claim.
- Reject if `p-value <= alpha`.
- Type I error = false positive.
- Type II error = false negative.
- Power = `1 - beta`.
- One-sample mean -> t-test in the notes.
- One-sample proportion -> z-test in the notes.
- Chi-square is for categorical counts.

## 9. Extra (Good to Know for Exams)
- Added for clarity: the exact test depends on sample size, variance knowledge, and whether the data are numeric or categorical.
- Added for clarity: chi-square tests usually need sufficiently large expected counts for approximation quality.
- Added for clarity: if the wording says "increase", "decrease", or "difference", it usually hints at the tail type.
