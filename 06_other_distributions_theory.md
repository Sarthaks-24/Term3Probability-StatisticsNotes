# Other Distributions - Theory

## Scope
The source note said to read `other.pdf`, but the PDF content was not available as clean text in the workspace. So this file keeps only safe, standard, exam-relevant distribution summaries and marks them as added for clarity where needed.

## 1. Concept Explanation
Other distributions are standard probability models used when the binomial or normal model is not the best fit. In exams, the most common ones are uniform, Poisson, geometric, and exponential.

These models help you describe different real-world situations:
- equally likely outcomes
- counts of events
- waiting time until success
- waiting time between events

## 2. Core Theory
### Uniform distribution
- All outcomes have equal likelihood.
- Useful when every value in a range or set is equally likely.

Added for clarity:
- In many intro courses, uniform distribution is introduced as the simplest "all outcomes equally likely" model.

### Poisson distribution
- Models the number of events in a fixed interval.
- Often used for arrivals, calls, or defects.
- Key idea: counts of rare events over time or space.

Added for clarity:
- The parameter is usually written as `lambda`, which represents the average rate.

### Geometric distribution
- Models the number of trials until the first success.
- Useful when repeated trials continue until one success occurs.

Added for clarity:
- A very common property is memorylessness in the standard model.

### Exponential distribution
- Models waiting time between events.
- Often connected to Poisson-type arrival processes.

Added for clarity:
- This is the continuous counterpart often used for time-between-events questions.

### How to get the values in exam questions
- Uniform: range bounds are usually provided in the question.
- Poisson: rate parameter (often written as `lambda`) is usually given as average events per interval; in data questions it may be estimated from average count.
- Geometric: success probability `p` is usually provided per trial; sometimes inferred from context if explicitly stated.
- Exponential: scale/rate is usually given, or estimated from average waiting time in data-driven questions.
- First decide the scenario type (equal-likelihood, count, trials-until-first-success, or waiting-time), then plug in the given/estimated parameter.

## 3. Common Misconceptions
- Uniform does not mean "random without pattern"; it means equal likelihood.
- Poisson is for counts, not direct waiting time.
- Geometric is for trials until first success, not total number of successes.
- Exponential is continuous, so it is not used like a discrete count model.
- These distributions are often confused because they are all used in time/event questions.

## 4. Python Integration
The companion code file shows how to simulate and visualize these models using only NumPy and Matplotlib.

Typical tools used:
- NumPy for simulation
- Matplotlib for plots
- NumPy formulas for probability/density calculations

## 5. Question Patterns
### Theory questions
- Define each of the four distributions: uniform, Poisson, geometric, and exponential.
- State one practical use case for each distribution.
- Distinguish between count models and waiting-time models.
- Explain which of these distributions are discrete and which are continuous.
- Explain why Poisson and exponential are often discussed together.

### Numerical questions
- Compute a simple Poisson probability for a fixed interval.
- Find a geometric probability for first success on a given trial.
- Interpret exponential waiting-time probabilities.
- Decide whether a scenario is better modeled by uniform, Poisson, geometric, or exponential.
- Explain what the parameter means in a Poisson or exponential setting.

### Python-based questions
- Simulate uniform outcomes and plot a bar chart.
- Simulate Poisson counts and compare with the mean.
- Simulate geometric trials and compute the average waiting trial.
- Plot exponential waiting times as a histogram.
- Compare two different parameter values and describe how the shape changes.

## 6. Solved Examples
### Example 1: Uniform idea
If each outcome is equally likely, no single outcome is favored over the others. That is the core idea of a uniform model.

### Example 2: Poisson idea
If a store sees an average of 3 arrivals per hour, Poisson can model the number of arrivals in one hour.

### Example 3: Geometric idea
If the chance of success in each trial is constant, geometric distribution can model how many trials are needed until the first success.

### Example 4: Exponential idea
If events arrive randomly over time, exponential distribution can model the waiting time until the next event.

## 7. Anime-Based Intuition
- Spy x Family: events happening at random times is similar to arrival and waiting-time models.
- Hunter x Hunter: repeated attempts until success fit the geometric idea.

## 8. Quick Revision Notes
- Uniform: all outcomes equally likely.
- Poisson: count of events in a fixed interval.
- Geometric: trials until first success.
- Exponential: waiting time between events.
- Use counts for Poisson and geometric, waiting time for exponential.

## 9. Extra (Good to Know for Exams)
- Added for clarity: Poisson and exponential often appear together in event-arrival questions.
- Added for clarity: uniform is often the simplest baseline distribution.
- Added for clarity: exact handwritten details may differ from the unreadable `other.pdf`, so this file intentionally stays conservative.
