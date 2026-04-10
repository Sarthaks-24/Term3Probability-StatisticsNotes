# Verification Report: Notes + Syllabus

This report verifies coverage of your syllabus topics against:
- Original class notes in [plan.md](plan.md)
- Current merged study files

## Syllabus Coverage Matrix

1. Intro to Probability
- Status: Covered
- File: [01_probability_basics.md](01_probability_basics.md)
- Notes alignment: probability basics, sample-space style foundation, complement rule.

2. Conditional Probability
- Status: Covered
- File: [01_probability_basics.md](01_probability_basics.md)
- Notes alignment: conditional formula and interpretation included.

3. Bayes Theorem
- Status: Covered
- File: [01_probability_basics.md](01_probability_basics.md)
- Notes alignment: direct Bayes formula and partition form included.

4. Intro to Statistics
- Status: Covered
- File: [03_statistics_and_relationships.md](03_statistics_and_relationships.md)
- Notes alignment: descriptive vs inferential, population vs sample.

5. Probability Distribution
- Status: Covered
- File: [01_probability_basics.md](01_probability_basics.md)
- Notes alignment: discrete vs continuous, valid distribution rules, pizza analogy, demand-day setup (0.55/0.30/0.15), e-commerce application.

6. Binomial Distribution
- Status: Covered
- File: [02_distributions_and_clt.md](02_distributions_and_clt.md)
- Notes alignment: PMF, conditions, expected value `np`, variance `np(1-p)`.

7. Normal Distribution
- Status: Covered
- File: [02_distributions_and_clt.md](02_distributions_and_clt.md)
- Notes alignment: bell curve, symmetry, mean/SD, empirical rule, Z-score, standard normal, applications (height/IQ/exam scores).

8. Central Limit Theorem
- Status: Covered
- File: [02_distributions_and_clt.md](02_distributions_and_clt.md)
- Notes alignment: sample means become normal, `n >= 30` rule-of-thumb, inference use-cases.

9. Other Important Distributions
- Status: Covered with source limitation
- File: [02_distributions_and_clt.md](02_distributions_and_clt.md)
- Notes alignment: included as uniform/Poisson/geometric/exponential.
- Limitation: exact handwritten `other.pdf` content was not text-extracted, so wording is generalized.

10. Intro to Hypothesis Testing
- Status: Covered
- File: [04_hypothesis_testing_suite.md](04_hypothesis_testing_suite.md)
- Notes alignment: H0/Ha, p-value, alpha, decision rule, tail types.

11. One Sample tests
- Status: Covered
- File: [04_hypothesis_testing_suite.md](04_hypothesis_testing_suite.md)
- Notes alignment: one-sample mean and one-sample proportion, z/t usage rule.

12. Two sample tests
- Status: Covered
- File: [04_hypothesis_testing_suite.md](04_hypothesis_testing_suite.md)
- Notes alignment: two-sample mean and two-proportion frameworks.

13. Chisquared Test
- Status: Covered
- File: [04_hypothesis_testing_suite.md](04_hypothesis_testing_suite.md)
- Notes alignment: goodness-of-fit, independence, formula, assumptions/limitations.

14. Covariance and Correlation
- Status: Covered
- File: [03_statistics_and_relationships.md](03_statistics_and_relationships.md)
- Notes alignment: interpretation, range of correlation, causation warning.

## Notes-Specific Mismatch Audit (from provided source)
- Binomial-topic notes in [plan.md](plan.md) actually contained normal + CLT material.
- One-sample and two-sample source blocks in [plan.md](plan.md) had software-engineering contamination in places.
- Yulu source block in [plan.md](plan.md) was software-engineering content, not a statistics case study.

These were preserved as caveats while building syllabus-aligned chapters.

## Final Verification Summary
- Syllabus topic coverage: Complete (14/14)
- Notes alignment: Complete for available text notes
- Known unavoidable limitation: handwritten `other.pdf` was not OCR-extracted, so that subtopic is generalized and flagged explicitly.
