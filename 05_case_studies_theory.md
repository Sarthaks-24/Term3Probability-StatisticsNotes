# AeroFit Case Study - Theory

## Scope
This file follows the AeroFit notes only. The unrelated software-engineering text that appeared in the source bundle is treated as contamination and ignored.

## 1. Concept Explanation
The AeroFit case study uses customer data to understand who buys which treadmill model. The goal is not just to describe the data, but to turn the patterns into marketing and recommendation decisions.

The three treadmill models are:
- KP281
- KP481
- KP781

## 2. Core Theory
### Objective from the notes
Identify the characteristics of the target audience for each treadmill model so the company can improve recommendations and marketing strategy.

### Dataset fields from the notes
- Product Purchased
- Age
- Gender
- Education
- Marital Status
- Usage
- Income
- Fitness
- Miles

### Analysis methods from the notes
#### Non-graphical analysis
- Value counts
- Mean, median, minimum, and maximum for numeric fields

#### Graphical analysis
- Countplot for categorical comparisons
- Boxplot for spread and outliers
- Heatmap for correlation strength
- Pairplot for visual relationships

### Key observations from the notes
- KP281: most popular entry-level treadmill, favored by lower-income customers.
- KP481: attracts mid-income buyers with a balance of features and price.
- KP781: preferred by high-income and high-fitness customers, often with higher weekly miles.
- Males tend to buy more treadmills overall, especially high-end models.
- Partnered individuals show a higher tendency to purchase treadmills than singles.

### Business recommendations from the notes
- Focus marketing on demographic groups that show higher purchase trends.
- Align product recommendations with income and fitness profiles.
- Design campaigns for age groups that match observed buying behavior.

### How to get the values in exam questions
- All core values come from the case dataset columns (Product, Age, Gender, Education, Marital Status, Usage, Income, Fitness, Miles).
- Product popularity is obtained from counts (`value_counts` or frequency tables).
- Segment summaries (for example, mean income by product) are obtained from grouped statistics.
- Relationship hints come from crosstabs, boxplots, heatmaps, and pairplots built from the provided data.
- Any recommendation should be based on the observed summaries/plots, not assumed without evidence.

## 3. Common Misconceptions
- A case study pattern is not a universal law.
- Correlation in the data does not prove causation.
- A visual trend should be confirmed with a summary table or grouped statistic.
- One product being popular does not mean every customer in the dataset fits that profile.

## 4. Python Integration
The companion code file shows how to build an AeroFit-style DataFrame, compute value counts, grouped summaries, crosstabs, correlations, and simple plots.

Typical tools used:
- Pandas for grouped summaries and tabulation
- NumPy for numeric arrays
- Matplotlib for charts

## 5. Question Patterns
### Theory questions
- What is the goal of the AeroFit case study and why is it useful for the business?
- List the dataset columns and classify them as categorical or numerical.
- Explain why countplots, boxplots, heatmaps, and pairplots are useful in this case study.
- State the main findings for KP281, KP481, and KP781.
- Explain why the results are descriptive rather than causal.
- Describe how the male and partnered customer patterns were interpreted in the notes.

### Numerical questions
- Compare average income across treadmill models.
- Identify which model is associated with higher fitness or miles.
- Interpret grouped statistics from the dataset.
- Use a table or summary to justify why KP281 looks like the entry-level model.
- Use income and fitness summaries to support why KP781 looks like the premium model.

### Python-based questions
- Create a DataFrame with AeroFit-like columns.
- Use `value_counts()` to compare product popularity.
- Build a crosstab of gender vs product.
- Plot a bar chart of product counts.
- Use `groupby()` to compare average income or fitness by product.
- Generate a small plot and explain which product segment appears strongest.

## 6. Solved Examples
### Example 1: Product profiling
If a group buying KP781 has higher income and higher fitness ratings on average, that supports the note that KP781 is the premium segment.

### Example 2: Recommendation logic
If the KP281 group has the lowest income profile, the practical recommendation is to keep KP281 positioned as the entry-level model.

### Example 3: Descriptive insight
If partnered customers appear more frequently in the purchase table than singles, the case study can mention that as a descriptive market pattern.

## 7. Anime-Based Intuition
- My Hero Academia: different students need different training support; similarly, different customer segments fit different treadmill models.
- Spy x Family: understanding the hidden profile behind a behavior helps you make better decisions, just like profiling customers before recommending a product.

## 8. Quick Revision Notes
- AeroFit is a descriptive analytics case study.
- The goal is customer profiling for KP281, KP481, and KP781.
- Use counts, grouped summaries, and plots together.
- KP281: entry-level, lower-income tilt.
- KP481: mid-income balance.
- KP781: premium, high-income, high-fitness tilt.
- Male and partnered customers show higher purchase tendency in the notes.
- Do not claim causation from descriptive patterns.

## 9. Extra (Good to Know for Exams)
- Added for clarity: boxplots are useful because they show median, spread, and outliers in one view.
- Added for clarity: heatmaps and pairplots help inspect relationships among numeric variables.
- Added for clarity: business recommendations should always be written in a cautious, observational tone.
