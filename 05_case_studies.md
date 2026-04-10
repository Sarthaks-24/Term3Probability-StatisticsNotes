# Case Studies and Applied Notes (Merged)

This file merges:
- AeroFit Case Study
- Yulu Case Study file content preserved (legacy mismatch content)

## 1. AeroFit Case Study (Primary)
### Goal
- Identify customer profiles for treadmill models KP281, KP481, KP781.
- Use insights for recommendation and marketing strategy.

### Dataset Variables
- Product Purchased
- Age
- Gender
- Education
- Marital Status
- Usage
- Income
- Fitness
- Miles

### Analysis Methods
- Non-graphical:
  - value counts
  - mean, median, min, max
- Graphical:
  - countplot
  - boxplot
  - heatmap
  - pairplot

### Key Observations retained
- KP281: most popular entry-level model, more lower-income preference.
- KP481: mid-income segment.
- KP781: high-income and high-fitness segment, often higher miles.
- Male customers showed stronger purchase trend in given notes.
- Partnered customers showed higher tendency in given notes.

### Business Recommendations retained
- Target by income, fitness, and usage profile.
- Align campaigns by demographic patterns.
- Use profile-specific product recommendations.

## 2. Legacy Preserved: Yulu File Concepts
The existing Yulu file previously contained software-engineering-style notes rather than a mobility data analysis chapter. Per your request, concepts are preserved here and not removed.

Retained legacy concepts:
- SDLC phases: requirement, design, implementation, testing, deployment, maintenance.
- Agile and Scrum roles/artifacts/events.
- Design pattern categories: creational, structural, behavioral.
- Version control: centralized vs distributed, collaboration and tracking benefits.

## 3. Common Misconceptions
- Profiling patterns in case studies are descriptive, not guaranteed causal laws.
- Correlation and segmentation insight do not prove causation.
- Legacy Yulu content was structurally mismatched with stats syllabus but is preserved by request.

## 4. Python Quick Block (AeroFit style)
```python
import pandas as pd

# df = pd.read_csv('aerofit.csv')
# print(df['Product Purchased'].value_counts())
# print(df.groupby('Product Purchased')['Income'].mean())
```

## 5. Exam Pattern Checklist
- Identify variable types and suitable plots.
- Interpret category counts and profile differences.
- Convert insights into business recommendations.
- Explain why findings are observational.

## 6. Anime Intuition
- My Hero Academia analogy: different training levels need different equipment; similarly, different customer segments fit different products.

## 7. Last-Day Revision
- AeroFit = descriptive analytics + segmentation.
- Use counts, summaries, and plots together.
- Preserve caution: observation != causation.
- Yulu legacy concepts retained in appendix form for completeness.

## 8. Detailed Walkthrough
### A. AeroFit analysis interpretation flow
1. Check product purchase counts.
2. Profile each product by income, fitness, usage, and miles.
3. Validate profile patterns through grouped summaries and plots.
4. Convert insights into recommendation strategy.

### B. Why multiple plots are needed
- Countplot gives category frequency.
- Boxplot reveals spread/outliers by category.
- Heatmap/pairplot helps inspect variable relationships.

Using only one plot can hide important details.

### C. Business decision framing
Observed pattern -> profile hypothesis -> targeted marketing recommendation.
Do not present these patterns as proven causal laws.

## 9. Notes Coverage Check
Included from your notes:
- AeroFit dataset columns: included.
- Non-graphical methods (value counts and descriptive stats): included.
- Graphical methods (countplot, boxplot, heatmap, pairplot): included.
- Product-level insights (KP281/KP481/KP781): included.
- Demographic observations (gender/marital pattern): included.
- Business recommendations: included.

Legacy preservation included:
- Earlier Yulu-file software-engineering concepts are retained as requested.

Known source limitation:
- Yulu topic notes were structurally mismatched in provided material; preserved without deletion to avoid concept loss.
