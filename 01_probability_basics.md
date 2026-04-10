# Probability Basics (Merged)

This file merges:
- Intro to Probability
- Conditional Probability
- Bayes Theorem
- Probability Distribution fundamentals

## 1. Core Concepts
- Probability measures uncertainty.
- Sample space: all possible outcomes.
- Event: subset of sample space.
- Probability range: 0 to 1.
- Total probability across complete outcomes = 1.
- Complement rule:

$$P(A^c)=1-P(A)$$

- Random variable: a variable whose value depends on a random experiment.

## 2. Conditional Probability
- Conditional probability means probability of `A` given `B` happened:

$$P(A|B)=\frac{P(A\cap B)}{P(B)}, \; P(B)>0$$

- Multiplication rule:

$$P(A\cap B)=P(A|B)P(B)$$

- If independent:

$$P(A|B)=P(A)$$

## 3. Bayes Theorem
- Bayes updates beliefs using evidence:

$$P(A|B)=\frac{P(B|A)P(A)}{P(B)}$$

- General partition form:

$$P(A_i|B)=\frac{P(B|A_i)P(A_i)}{\sum_j P(B|A_j)P(A_j)}$$

- Terms:
  - Prior: `P(A)`
  - Likelihood: `P(B|A)`
  - Posterior: `P(A|B)`

## 4. Probability Distribution Basics
- Distribution: map of possible random variable values and their likelihoods.
- Discrete distribution: countable values.
- Continuous distribution: values over intervals.
- Valid distribution conditions:
  - all probabilities non-negative
  - total probability = 1
- A distribution can be expressed via table, graph, or formula.
- Class analogy retained: pizza slices explain distribution weighting (equal slices -> equal probabilities, unequal slices -> skewed probabilities).
- Class experiment retained: demand-day probability setup used `0.55`, `0.30`, and `0.15` probabilities.
- Class application retained: e-commerce demand prediction using historical probabilities.

## 5. Descriptive Statistics linked from this chapter
- Mean, median, mode
- Variance, standard deviation
- IQR and percentiles

## 6. Common Misconceptions
- `P(A|B)` is not `P(B|A)`.
- Mutually exclusive is not the same as independent.
- High probability is not certainty.
- Correlation-style intuition should not replace probability rules.
- Distribution is not a single probability value.

## 7. Python Quick Block
```python
import numpy as np

# Simple probability simulation
outcomes = np.array(['H', 'T'])
p = np.array([0.5, 0.5])
sim = np.random.choice(outcomes, size=1000, p=p)
print('P(H) approx:', np.mean(sim == 'H'))

# Bayes direct computation example
prior = 0.4
likelihood = 0.7
evidence = 0.5
posterior = (likelihood * prior) / evidence
print('Posterior:', posterior)
```

## 8. Exam Pattern Checklist
- Define sample space, event, probability.
- Solve complement and conditional probability questions.
- Apply Bayes theorem in reverse probability questions.
- Distinguish discrete vs continuous distributions.
- Check if a given probability table is valid.

## 9. Anime Intuition
- Death Note: decisions change after new evidence; this matches conditional probability and Bayes updating.
- Spy x Family: not all outcomes are equally likely, like weighted probabilities.

## 10. Last-Day Revision
- Probability in [0,1], total = 1.
- Use complement to simplify.
- Conditional probability shrinks sample space.
- Bayes flips condition direction using evidence.
- Discrete vs continuous distinction is crucial.

## 11. Detailed Walkthrough
### A. From basic probability to distribution thinking
In many exam questions, students jump directly to formulas. A safer approach is:
1. Identify experiment and sample space.
2. Define event clearly.
3. Check if outcomes are equally likely.
4. Choose rule: direct ratio, complement, conditional, or Bayes.

If the question asks about many possible values of a random variable, move from single-event probability to probability distribution.

### B. Conditional probability as restricted sample space
When you see "given that", always rewrite mentally as "now only consider outcomes where condition is true". That is why denominator is `P(B)` in:

$$P(A|B)=\frac{P(A\cap B)}{P(B)}$$

### C. Bayes theorem exam pattern
Most Bayes problems hide three pieces:
- prior
- likelihood
- evidence

If evidence is not given directly, compute it via total probability.

## 12. Notes Coverage Check
This merged file includes all concepts that were present in your earlier notes set for these chapters:
- Intro probability basics: included.
- Conditional probability: included formula and interpretation.
- Bayes theorem: included direct and partition form.
- Probability distribution basics: included.
- Descriptive statistics linkage (mean/median/mode, variance/SD, IQR, percentile): included as bridge content.
- Demand-day simulation probabilities and e-commerce application: explicitly included.
- Fair vs unfair distribution intuition (equal/unequal weighting): explicitly included.

No concept intentionally removed.
