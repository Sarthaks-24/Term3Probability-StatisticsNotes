# Statistics and Relationships - Theory

## Scope
This file focuses on the descriptive-statistics material that appeared inside your notes, and it keeps the relationship metrics as a small added-for-clarity section.

## 1. Concept Explanation
Statistics is about turning raw data into useful information.
- Descriptive statistics summarize the data you already have.
- Inferential statistics use sample data to say something about a population.

For exam answers, you usually need both center and spread, not just one number.

## 2. Core Theory
### Population and sample
- Population: the full group you want to study.
- Sample: a smaller subset taken from the population.
- Parameter: a value describing the population.
- Statistic: a value computed from the sample.

### Measures of central tendency from the notes
- Mean: average of all data points.
- Median: middle value after sorting.
- Mode: most frequently occurring value.

### Measures of dispersion from the notes
- Variance: average of squared differences from the mean.
- Standard deviation: square root of variance.
- Interquartile range (IQR): `Q3 - Q1`.
- Percentiles: show relative standing in the data.

### Added for clarity: relationships
Because the file name includes relationships, the usual companion ideas are included here:
- Covariance: shows whether two variables move together in the same or opposite direction.
- Correlation: standardized measure of linear relationship strength, always between `-1` and `1`.

Correlation meanings:
- `+1`: perfect positive linear relationship
- `-1`: perfect negative linear relationship
- `0`: no linear relationship

### How to get the values in exam questions
- Raw observations are usually provided as a list/table; you compute mean, median, mode, variance, SD, quartiles, and percentiles from that data.
- For IQR, compute `Q1` and `Q3` from the ordered data and then use `IQR = Q3 - Q1`.
- For covariance/correlation, the question usually provides paired values `(x, y)` for the same observations.
- Correlation is interpreted from the computed value in `[-1, 1]`; it is not taken from a formula sheet unless already given.

## 3. Common Misconceptions
- Mean is not always the best summary if outliers are present.
- Median is not the same as mode.
- High spread means the data are more variable, not necessarily larger.
- Correlation does not prove causation.
- Zero correlation does not always mean no relationship; it may only mean no linear relationship.

## 4. Python Integration
The companion code file shows how to compute mean, median, mode, variance, standard deviation, IQR, covariance, and correlation using Pandas and NumPy.

Typical tools used:
- Pandas for summary statistics on series/dataframes
- NumPy for covariance/correlation calculations
- Matplotlib for simple visual checks if needed

## 5. Question Patterns
### Theory questions
- Define descriptive statistics and inferential statistics.
- Define population, sample, parameter, and statistic.
- Define mean, median, and mode, and mention when each is useful.
- Explain variance and standard deviation as measures of spread.
- Define IQR and percentile.
- Explain covariance and correlation, including what the correlation range means.
- State why correlation does not imply causation.

### Numerical questions
- Compute mean, median, and mode for a small dataset.
- Compute variance or standard deviation from values.
- Find IQR from the first and third quartiles.
- Compute or interpret a percentile from ordered data.
- Interpret a correlation coefficient such as `0.8`, `-0.6`, or `0`.
- Explain how an outlier changes the mean compared with the median.

### Python-based questions
- Use Pandas to calculate summary statistics for a score series.
- Use NumPy to compute covariance and correlation matrices.
- Show how an outlier affects mean and median.
- Compare summary statistics for two datasets with the same mean but different spread.
- Create a quick check showing whether two variables move together positively or negatively.

## 6. Solved Examples
### Example 1: Outlier effect
Data: `[10, 11, 12, 13, 100]`
- The mean is pulled upward by 100.
- The median still stays near the middle of the ordered data.

### Example 2: Spread interpretation
Two datasets can have the same mean but very different standard deviation. That means their average location is similar, but their variability is not.

### Example 3: Relationship interpretation
If income and product tier move together, that suggests association. It does not prove one causes the other.

## 7. Anime-Based Intuition
- Hunter x Hunter: two characters may grow together, which is like positive correlation, but one growth path does not prove causation.
- My Hero Academia: same training plan can produce different results across students, which is why spread matters, not just the average.

## 8. Quick Revision Notes
- Descriptive statistics summarize data.
- Inferential statistics generalize from sample to population.
- Mean, median, mode describe center.
- Variance, SD, IQR, percentiles describe spread.
- Covariance shows direction of joint movement.
- Correlation shows strength and direction of linear relation.
- Correlation range is `-1` to `1`.

## 9. Extra (Good to Know for Exams)
- Added for clarity: mean is sensitive to outliers, while median is more robust.
- Added for clarity: covariance is scale-dependent, so correlation is easier to compare across variables.
- Added for clarity: a strong visual pattern may still need numerical confirmation.
