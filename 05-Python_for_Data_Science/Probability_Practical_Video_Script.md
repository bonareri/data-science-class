# Hands-On: Solving Probability Problems in Python

**Recording duration:** Approximately 15 minutes  
**Format:** Jupyter Notebook demonstration  
**Preparation:** Have all code cells ready before recording. Run each cell in order, pause on the results, and use the cursor to indicate the expressions being explained. Narration marked **Talking script** is what to say in the video; code blocks and expected outputs are on-screen reference material.

## Recording plan

| Time | Topic |
| --- | --- |
| 0:00–1:00 | Introduction and imports |
| 1:00–3:15 | Contingency table, marginal and joint probability, independence |
| 3:15–5:45 | Conditional probability and visualisation |
| 5:45–9:00 | Law of total probability and Bayes' theorem |
| 9:00–11:30 | Normal distribution |
| 11:30–13:25 | Poisson distribution |
| 13:25–14:35 | Uniform distribution |
| 14:35–15:00 | Conclusion |

---

## 1. Importing the libraries (0:00–1:00)

**Talking script — before running the cell:**

Hello everyone, and welcome to our practical lesson on solving probability problems in Python. In our previous lessons, we explored marginal, joint and conditional probability, the law of total probability, Bayes' theorem and common probability distributions. Today, we will take the mathematical concepts we learned and implement them in Python.

We will start with probabilities calculated from a contingency table, then work through a medical testing example, and finally use SciPy to calculate probabilities from the normal, Poisson and uniform distributions.

Let's begin by importing the libraries we need.

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from scipy import stats

sns.set(style="whitegrid")
np.random.seed(42)
```

**Talking script — as you run it:**

NumPy will help with numerical calculations and generating evenly spaced values. Pandas will help us work with contingency tables. Matplotlib and Seaborn will create our visualisations, while SciPy's `stats` module gives us access to probability distributions. The Seaborn setting controls the plot style. The random seed makes random operations reproducible if we use them later; the calculations in this notebook are deterministic.

---

## 2. Marginal and joint probability (1:00–3:15)

### 2.1 Creating the contingency table

A contingency table displays counts for combinations of categorical variables. Here, we have examination results and attendance status for 200 students.

**Talking script — 1:00–1:40:**

Let's return to our student attendance example. We have two variables: whether a student attended extra learning sessions and whether they passed the examination. We have stored the counts in a dictionary and will convert it into a Pandas DataFrame. Notice that the dictionary keys become column names, while the index identifies our two attendance groups.

```python
data = {
    'Passed': [90, 40],
    'Failed': [30, 40]
}

df = pd.DataFrame(
    data,
    index=['Attended', 'Did_not_attend']
)

print(df)
```

**Expected output:**

```text
                Passed  Failed
Attended            90      30
Did_not_attend      40      40
```

**Talking script:**

Looking at the first row, 90 students attended and passed, while 30 attended and failed. Before calculating probabilities, let's find the total number of students.

```python
total = df.values.sum()
total
```

**Expected output:** `200`

`df.values` accesses the values in the table, and `.sum()` adds all four counts together.

### 2.2 Marginal probability

Marginal probability measures the probability of a single event.

$$
P(A) = \frac{\text{Frequency of A}}{\text{Total observations}}
$$

**Talking script — 1:40–2:20:**

Now let's calculate the marginal probability of passing. We select the Passed column and sum it to obtain 130. We then divide by the total of 200. To calculate the probability of attendance, we use `.loc` to select the Attended row and sum its two values before dividing by the same total.

```python
# Marginal probabilities
p_passed = df['Passed'].sum() / total
p_attended = df.loc['Attended'].sum() / total

print(f"\nP(Passed): {p_passed:.2f}")
print(f"P(Attended): {p_attended:.2f}")
```

**Expected output:**

```text
P(Passed): 0.65
P(Attended): 0.60
```

**Talking script:**

Our results tell us that 65 percent of all students passed and 60 percent attended. In both cases, we consider one event across the entire dataset.

### 2.3 Joint probability

Joint probability is the probability that two events occur together.

**Talking script — 2:20–2:45:**

Suppose we want to know the probability that a randomly selected student attended **and** passed. Using `.loc`, we select the cell at the intersection of the Attended row and the Passed column. That cell contains 90. We divide by the grand total of 200 because we are still selecting from all students.

```python
# Joint probability
p_passed_and_attended = df.loc['Attended', 'Passed'] / total

print(f"\nP(Passed and Attended): {p_passed_and_attended:.2f}")
```

**Expected output:**

```text
P(Passed and Attended): 0.45
```

**Talking script:**

This means 45 percent of all students both attended and passed.

### 2.4 Checking independence

For independent events, $P(A \cap B)=P(A)P(B)$.

**Talking script — 2:45–3:15:**

We can check whether this equality holds in our observed data by multiplying the two marginal probabilities and comparing the result with the joint probability we just calculated.

```python
# Independence check
expected_under_indep = p_passed * p_attended

print(f"P(Passed) x P(Attended) under independence: {expected_under_indep:.4f}")
print(f"Actual P(Passed AND Attended):              {p_passed_and_attended:.4f}")
print("The two values differ, so passing and attending are not independent in this observed dataset.")
```

**Expected output:**

```text
P(Passed) x P(Attended) under independence: 0.3900
Actual P(Passed AND Attended):              0.4500
The two values differ, so passing and attending are not independent in this observed dataset.
```

**Talking script:**

The product is 0.39, but the observed joint probability is 0.45. The events are therefore associated in this dataset. This alone does not prove population-level dependence or causation; formal inference would require an appropriate statistical test.

---

## 3. Conditional probability (3:15–5:45)

Conditional probability measures the probability of an event given that another event has occurred.

$$
P(A \mid B) = \frac{P(A \cap B)}{P(B)}, \qquad P(B)>0
$$

### 3.1 Probability of passing given attendance

**Talking script — 3:15–4:00:**

Let's move to conditional probability. This time we already know that the student attended. We are interested in the probability that they passed. Our numerator is still the same 90 students who attended and passed, but notice how our denominator changes. Rather than dividing by 200, we sum the Attended row, because we are only considering the 120 students who attended.

```python
# P(Passed | Attended)
p_passed_given_attended = df.loc['Attended', 'Passed'] / df.loc['Attended'].sum()

print(f"P(Passed | Attended): {p_passed_given_attended:.2f}")
```

**Expected output:**

```text
P(Passed | Attended): 0.75
```

**Talking script:**

The probability is 0.75, or 75 percent. Let's calculate the same probability among students who did not attend.

```python
# P(Passed | Did not attend)
p_passed_given_not = df.loc['Did_not_attend', 'Passed'] / df.loc['Did_not_attend'].sum()

print(f"P(Passed | Did not attend): {p_passed_given_not:.2f}")
```

**Expected output:**

```text
P(Passed | Did not attend): 0.50
```

**Talking script:**

Here, 40 of the 80 non-attending students passed, giving us a probability of 50 percent.

### 3.2 Visualising the difference

**Talking script — 4:00–5:05:**

Let's compare our results visually. We create one list containing the attendance labels and another containing the conditional probabilities. The Seaborn bar plot uses these as the horizontal categories and bar heights. We've also added a dashed red reference line using `plt.axhline`, positioned at the overall probability of passing.

```python
# Visualise the difference
labels = ['Attended', 'Did not attend']
probs = [p_passed_given_attended, p_passed_given_not]

plt.figure(figsize=(7, 4))
sns.barplot(x=labels, y=probs, color='steelblue')
plt.axhline(p_passed, color='red', linestyle='--',
            label=f'Overall P(Passed) = {p_passed:.2f}')
plt.title("P(Passed | Attendance Status)")
plt.ylabel("Probability of Passing")
plt.ylim(0, 1)
plt.legend()
plt.show()
```

**Expected visualisation:** Two bars with heights 0.75 and 0.50, with a dashed red line at 0.65. The vertical axis ranges from 0 to 1.

**Talking script — point to the chart:**

The first bar is at 0.75 and the second is at 0.50. The dashed line is our marginal probability of passing, which is 0.65. Students who attended have a higher observed passing rate than students who did not. This visualisation makes the conditional probability difference much easier to see.

### 3.3 Reversing conditional probabilities

**Talking script — 5:05–5:45:**

One important thing to remember is that reversing a conditional probability can change its value. Let's now ask a different question: among students who passed, what proportion attended? We divide the same 90 students by the total number of students who passed, which is 130.

```python
# P(A | B) and P(B | A) generally answer different questions
p_attended_given_passed = df.loc['Attended', 'Passed'] / df['Passed'].sum()

print(f"P(Passed | Attended): {p_passed_given_attended:.2f}")
print(f"P(Attended | Passed): {p_attended_given_passed:.2f}")
print("These are different conditional probabilities and answer different questions.")
```

**Expected output:**

```text
P(Passed | Attended): 0.75
P(Attended | Passed): 0.69
These are different conditional probabilities and answer different questions.
```

**Talking script:**

Passing given attendance is 75 percent, while attending given passing is approximately 69.2 percent. The denominators differ. That distinction leads directly to Bayes' theorem.

---

## 4. Bayes' theorem: the medical testing example (5:45–9:00)

Suppose a hypothetical disease affects 1% of the population. A test returns positive for 95% of people with the disease and 5% of people without it.

### 4.1 Applying the law of total probability and Bayes' theorem

**Talking script — 5:45–7:20:**

Let's revisit the medical testing example. We want to calculate the probability of having the disease given a positive result. We start by defining our three known probabilities. The prevalence of 1 percent is our prior. The 95 percent true positive rate is the probability of a positive test given disease. Finally, the false positive rate of 5 percent is the probability of a positive test given no disease.

Next, we use the complement rule to calculate the probability of not having the disease, which is 99 percent. We need the overall probability of a positive test. We multiply the positive rate in each group by the size of that group, and add the results. That's the law of total probability.

$$
P(+) = P(+ \mid D)P(D) + P(+ \mid D^c)P(D^c)
$$

For Bayes' theorem, we divide the probability of having the disease and testing positive by the overall probability of a positive test.

$$
P(D \mid +) = \frac{P(+ \mid D)P(D)}{P(+)}
$$

```python
# Known probabilities
p_disease = 0.01               # Prior: 1% prevalence
p_pos_given_disease = 0.95    # True positive rate (sensitivity)
p_pos_given_no_disease = 0.05 # False positive rate

# Law of total probability for P(Positive)
p_no_disease = 1 - p_disease
p_positive = (p_pos_given_disease * p_disease) + (p_pos_given_no_disease * p_no_disease)

# Bayes: P(Disease | Positive)
p_disease_given_positive = (p_pos_given_disease * p_disease) / p_positive

print(f"P(Positive): {p_positive:.4f}")
print(f"P(Disease | Positive test): {p_disease_given_positive:.4f} ({p_disease_given_positive*100:.1f}%)")
```

**Expected output:**

```text
P(Positive): 0.0590
P(Disease | Positive test): 0.1610 (16.1%)
```

**Talking script:**

Our overall positive probability is 5.9 percent, and our posterior probability is 16.1 percent. Remember that the 95 percent true positive rate answers a different question. When disease is rare, false positives from the larger disease-free group can outnumber true positives. These are illustrative rates, not results for a specific diagnostic test.

### 4.2 Changing the prior

**Talking script — 7:20–7:55:**

Now let's see what happens if the disease is more common. I'll change the prior from 0.01 to 0.10 and rerun the complete calculation cell so every dependent variable is updated. The true positive and false positive rates remain the same.

**On-screen action:** Change `p_disease = 0.01` to `p_disease = 0.10` in the preceding cell, then execute that entire cell.

**Expected output:**

```text
P(Positive): 0.1400
P(Disease | Positive test): 0.6786 (67.9%)
```

**Talking script:**

Our posterior increases from 16.1 percent to 67.9 percent. The test hasn't changed. Only the prior probability has changed.

**On-screen action:** Restore `p_disease = 0.01` and rerun the cell if you want the notebook to retain its original example before moving on. The sweep below calculates its own prior values independently.

### 4.3 Exploring the effect of different prior probabilities

**Talking script — 7:55–9:00:**

Instead of manually changing the prior, we can explore a whole range of values. `np.linspace` creates 100 evenly spaced prior probabilities from 0.001 to 0.5, or 0.1 percent to 50 percent. For every prior value, we calculate the overall positive probability, apply Bayes' theorem and append the result to a list. We then plot the relationship between the prior and posterior probabilities.

```python
# Sensitivity sweep: how does the posterior depend on the prior?
priors = np.linspace(0.001, 0.5, 100)
posteriors = []

for p in priors:
    denom = p_pos_given_disease * p + p_pos_given_no_disease * (1 - p)
    posteriors.append((p_pos_given_disease * p) / denom)

plt.figure(figsize=(9, 4))
plt.plot(priors, posteriors, color='steelblue', lw=2)
plt.axhline(0.5, color='gray', linestyle=':', label='Posterior = 50%')
plt.xlabel("Prior probability of disease, P(Disease)")
plt.ylabel("Posterior P(Disease | Positive)")
plt.title("How Prior Prevalence Affects the Meaning of a Positive Test")
plt.legend()
plt.show()
```

**Expected visualisation:** A steeply rising curve that gradually levels out. The horizontal dotted reference line marks a posterior probability of 0.5. The curve reaches 0.5 at a prior of 0.05.

**Talking script — point to the graph:**

Notice how rapidly the posterior rises at low prevalence levels. The same evidence has a different meaning depending on our starting probability. This is useful in probability-based classification problems, especially those involving rare events. Now let's move from probabilities calculated using tables and given rates to probabilities calculated using statistical distributions.

---

## 5. Probability from a normal distribution (9:00–11:30)

Assume examination scores follow a normal model with mean $\mu=70$ and standard deviation $\sigma=10$.

### 5.1 Calculating probabilities using the CDF

**Talking script — 9:00–10:35:**

Previously, we looked at probability distributions mathematically. Now let's use SciPy. We begin with a hypothetical normal distribution of exam scores with a mean of 70 and standard deviation of 10. `stats.norm` creates a distribution object using these two parameters.

To calculate probabilities, we use the cumulative distribution function, or CDF. The CDF tells us the probability of observing a value less than or equal to a specified value. To find the probability between 60 and 80, we subtract the CDF at 60 from the CDF at 80. To find the probability that a score exceeds 90, we subtract the cumulative probability at 90 from 1. To find the probability of scoring below 50, we use the CDF directly. For a continuous distribution, including or excluding a single endpoint makes no difference to the probability.

```python
# Exam scores: N(mean=70, std=10)
mu, sigma = 70, 10
dist = stats.norm(mu, sigma)

# Probability of scoring between 60 and 80
p_60_to_80 = dist.cdf(80) - dist.cdf(60)
print(f"P(60 < score < 80): {p_60_to_80:.4f} ({p_60_to_80*100:.1f}%)")

# Probability of scoring above 90
p_above_90 = 1 - dist.cdf(90)
print(f"P(score > 90): {p_above_90:.4f} ({p_above_90*100:.1f}%)")

# Probability of scoring below 50
p_below_50 = dist.cdf(50)
print(f"P(score < 50): {p_below_50:.4f} ({p_below_50*100:.1f}%)")
```

**Expected output:**

```text
P(60 < score < 80): 0.6827 (68.3%)
P(score > 90): 0.0228 (2.3%)
P(score < 50): 0.0228 (2.3%)
```

**Talking script:**

About 68.3 percent of scores lie between 60 and 80 under our model. This is exactly one standard deviation on either side of the mean, which matches the empirical rule. The probabilities above 90 and below 50 are equal, approximately 2.3 percent, because the normal distribution is symmetric.

### 5.2 Visualising the normal distribution

**Talking script — 10:35–11:30:**

Let's visualise these probabilities. We generate a range of scores using `np.linspace`, then use `dist.pdf` to obtain their probability densities. The PDF produces the bell-shaped curve. Remember: density at a single point is not itself a probability; probabilities are calculated as areas under the curve.

```python
# Visualise
x = np.linspace(40, 100, 300)
y = dist.pdf(x)

plt.figure(figsize=(9, 4))
plt.plot(x, y, color='steelblue', lw=2)
plt.fill_between(x, y, where=(x >= 60) & (x <= 80),
                 alpha=0.4, color='steelblue', label='P(60 to 80)')
plt.fill_between(x, y, where=(x >= 90),
                 alpha=0.4, color='tomato', label='P(>90)')
plt.fill_between(x, y, where=(x <= 50),
                 alpha=0.4, color='orange', label='P(<50)')
plt.axvline(mu, color='black', linestyle='--', label='Mean')
plt.title("Normal Distribution: Exam Scores")
plt.xlabel("Score")
plt.ylabel("Density")
plt.legend()
plt.show()
```

**Expected visualisation:** A bell-shaped curve centred at 70, with the centre region shaded blue, the visible left tail orange and the visible right tail red. The normal model extends beyond the displayed 40–100 range; the CDF calculations include the full tails.

**Talking script — point to the shaded areas:**

The blue area represents scores between 60 and 80. The small shaded areas on either side illustrate the lower and upper tail probabilities. The dashed line marks our mean of 70. Notice that the normal model is continuous, so we describe probabilities using ranges of values rather than probabilities at a single point.

---

## 6. Probability from a Poisson distribution (11:30–13:25)

Suppose a support team receives an average of four tickets per hour. We use a Poisson model with rate parameter $\lambda=4$, assuming a suitable constant-rate, independent-event counting model.

### 6.1 Calculating probabilities using PMF and CDF

**Talking script — 11:30–12:45:**

Let's now look at a discrete distribution. Suppose a customer support team receives an average of four tickets per hour. We create a Poisson distribution with `stats.poisson`, passing in lambda, which is the average count per hour.

Since support tickets are counts, we can calculate the probability of an exact outcome. We use `pmf`, the probability mass function, for exactly six tickets. For more than seven tickets, we use one minus the CDF at seven, because the CDF gives the probability of seven or fewer tickets. This means we are finding the probability of eight or more tickets. Finally, to calculate the probability of receiving zero tickets, we use the PMF at zero.

```python
# Support team receives an average of 4 tickets per hour
lam = 4
dist_poisson = stats.poisson(lam)

# Exact probability of 6 tickets
p_exactly_6 = dist_poisson.pmf(6)
print(f"P(exactly 6 tickets): {p_exactly_6:.4f}")

# Probability of more than 7 tickets (unusually busy hour)
p_more_than_7 = 1 - dist_poisson.cdf(7)
print(f"P(more than 7 tickets): {p_more_than_7:.4f}")

# Probability of zero tickets (a totally quiet hour)
p_zero = dist_poisson.pmf(0)
print(f"P(0 tickets): {p_zero:.4f}")
```

**Expected output:**

```text
P(exactly 6 tickets): 0.1042
P(more than 7 tickets): 0.0511
P(0 tickets): 0.0183
```

**Talking script:**

There is approximately a 10.4 percent probability of exactly six tickets, a 5.1 percent probability of more than seven, and a 1.8 percent probability of receiving no tickets in an hour under our model.

### 6.2 Visualising the Poisson distribution

**Talking script — 12:45–13:25:**

We can visualise the PMF by generating integer counts from zero to fourteen using `np.arange`. We pass these counts to the probability mass function and then plot the individual probabilities as bars.

```python
# Plot the PMF
k = np.arange(0, 15)
pmf = dist_poisson.pmf(k)

plt.figure(figsize=(8, 4))
plt.bar(k, pmf, color='darkorchid', alpha=0.8)
plt.axvline(lam, color='red', linestyle='--', label=f'λ = {lam}')
plt.title("Poisson Distribution: Support Tickets per Hour")
plt.xlabel("Number of Tickets")
plt.ylabel("Probability")
plt.legend()
plt.show()
```

**Expected visualisation:** A bar chart with the highest bars at 3 and 4 tickets, followed by decreasing probabilities to the right. The dashed line marks the mean count of 4. The distribution also permits counts beyond 14, even though the graph stops there.

**Talking script:**

Compare this graph with the normal distribution. Each bar here represents the probability of a specific count. The most likely counts are three and four, while larger counts become less likely.

---

## 7. Probability from a uniform distribution (13:25–14:35)

Suppose the waiting time for a bus follows a continuous uniform distribution between 0 and 30 minutes. Under this hypothetical model, intervals of equal length have equal probability.

**Talking script:**

Finally, let's consider a uniform distribution. Imagine we have a waiting time that can range from zero to thirty minutes with constant density over that interval. In `stats.uniform`, `loc` is the lower bound, and `scale` is the width of the interval, so our upper bound is 30.

Because this is a continuous distribution, we can use the CDF to calculate the probability of waiting less than ten minutes. We can also subtract two CDF values to find the probability of waiting between fifteen and twenty-five minutes. Finally, `mean()` returns the expected waiting time.

```python
# Bus arrives uniformly at random within a 30-minute window
dist_uniform = stats.uniform(loc=0, scale=30)

# Probability of waiting less than 10 minutes
p_wait_under_10 = dist_uniform.cdf(10)
print(f"P(wait < 10 minutes): {p_wait_under_10:.4f}")

# Probability of waiting between 15 and 25 minutes
p_wait_15_to_25 = dist_uniform.cdf(25) - dist_uniform.cdf(15)
print(f"P(15 < wait < 25 minutes): {p_wait_15_to_25:.4f}")

# Mean wait time
print(f"Expected wait time: {dist_uniform.mean():.1f} minutes")
```

**Expected output:**

```text
P(wait < 10 minutes): 0.3333
P(15 < wait < 25 minutes): 0.3333
Expected wait time: 15.0 minutes
```

**Talking script:**

Both probabilities are one-third, or approximately 33.3 percent. The two intervals each have a width of ten minutes, so they have the same probability under our uniform model. Our expected waiting time is fifteen minutes, which is the midpoint of the interval.

---

## 8. Conclusion (14:35–15:00)

**Talking script:**

In this practical, we've used Pandas to calculate marginal, joint and conditional probabilities, applied the law of total probability and Bayes' theorem, and calculated probabilities from normal, Poisson and uniform distributions using SciPy. Remember to identify the event and the correct denominator, then choose the appropriate distribution function. Thank you for watching.

### Quick reference for the presenter

| Function | Interpretation |
| --- | --- |
| `dist.pmf(k)` | Probability of exactly `k` for a discrete distribution |
| `dist.pdf(x)` | Density at `x` for a continuous distribution |
| `dist.cdf(x)` | Probability of a value less than or equal to `x` |
| `1 - dist.cdf(x)` | Probability of a value strictly greater than `x` (the survival function `dist.sf(x)` also calculates this directly) |
| `dist.cdf(b) - dist.cdf(a)` | Probability of `a < X <= b`; endpoint inclusion does not change continuous probabilities |
| `dist.mean()` | Expected value of the distribution |

**Recording note:** The time estimates assume the code is prewritten and the plotting cells run promptly. Explain the purpose of the plotting functions and interpret the figures instead of narrating every styling parameter.
