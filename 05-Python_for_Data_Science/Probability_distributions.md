# Simulating Probability Distributions with Python

**Duration:** 15 minutes  
**Format:** Hands-on practical demonstration using Jupyter Notebook  
**Prerequisites:** Distribution Fundamentals and Common Probability Distributions

---

## Learning Objectives

By the end of this lesson, students should be able to:

- Generate simulated data from Uniform, Poisson and Normal distributions using NumPy.
- Visualise probability distributions using Matplotlib and Seaborn.
- Compare simulated statistical properties with theoretical expectations.
- Investigate how changing lambda affects the shape of a Poisson distribution.
- Verify the 68–95–99.7 rule using Python.
- Compare the characteristic shapes of different probability distributions.

---

## 1. Introduction (0:00–1:00)

### Script

Hello everyone, and welcome to today's practical lesson on Simulating Probability Distributions with Python.

In our previous lessons, we introduced distribution fundamentals, explored the difference between discrete and continuous distributions, and discussed three common probability distributions: the Uniform, Poisson and Normal distributions.

So far, our focus has been on understanding their theoretical properties.

Today, we are going to put that knowledge into practice using Python.

We will generate random observations from each of these distributions, visualise their shapes using histograms and investigate whether their statistical properties match what we learned in theory.

Working with simulated data allows us to control the parameters of a distribution and observe how these parameters influence its shape and statistical properties.

Let's get started.

---

## 2. Setting Up Our Environment (1:00–2:00)

### Code

```python
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

sns.set(style="whitegrid")
np.random.seed(42)
```

### Script

Let's begin by importing the libraries we will be using throughout this practical session.

NumPy will help us generate random observations from different probability distributions and perform numerical calculations.

Matplotlib and Seaborn will help us create visualisations and interpret the shapes of our distributions.

We are also setting our Seaborn visualisation style to whitegrid to make our charts easier to read.

Next, we set a random seed of 42.

Normally, when we generate random numbers, we may obtain different results each time we execute our code.

Setting a random seed allows us to reproduce the same results, provided we execute the same code in the same order.

The number 42 does not have any special statistical significance. We could use any valid seed value.

Now that our environment is ready, let's begin with our first probability distribution.

---

## 3. Simulating the Uniform Distribution (2:00–5:00)

### 3.1 Generating the Data

```python
uniform_data = np.random.uniform(
    low=0,
    high=100,
    size=5000
)

uniform_data[:10]
```

### Script

We will begin with the continuous Uniform distribution.

Recall that a continuous Uniform distribution has a constant probability density across a specified interval. This means that intervals of equal width have equal probabilities.

To generate a Uniform distribution in Python, we use NumPy's `random.uniform()` function.

In this example, the function takes three parameters:

- `low`: The lower boundary of our distribution, which is zero.
- `high`: The upper boundary of our distribution, which is 100.
- `size`: The number of random observations we want to generate.

We are therefore generating 5,000 random observations between zero and 100.

These observations are stored in a NumPy array called `uniform_data`.

Looking at the first ten observations, we can see that the values contain decimal numbers. This is consistent with the continuous nature of our distribution.

However, looking at individual observations does not tell us much about the overall distribution.

To understand how these values are distributed, we need to visualise them.

### 3.2 Visualising the Distribution

```python
plt.figure(figsize=(8, 4))

sns.histplot(
    uniform_data,
    bins=30,
    kde=True,
    color="steelblue"
)

plt.title("Simulated Uniform Distribution, n = 5,000")
plt.xlabel("Value")
plt.ylabel("Frequency")
plt.show()
```

### Script

To visualise our distribution, we use Seaborn's `histplot()` function.

We begin by defining the size of our figure using Matplotlib.

Inside our histogram function, we pass in our simulated data and specify 30 bins.

Bins divide our data range into intervals, and the height of each bar represents the number of observations falling within that interval.

We have also set `kde=True`.

KDE stands for Kernel Density Estimation. It provides a smooth estimate of the underlying probability density, helping us recognise the overall shape of a distribution.

Finally, we add a title, label our axes and display the visualisation.

> Execute the cell and display the histogram.

Looking at our histogram, we can observe that the bars have approximately the same height across the range.

The bars are not perfectly equal because we are working with a finite random sample.

However, the overall shape is relatively flat, which is characteristic of a Uniform distribution.

Our KDE curve is also approximately horizontal across most of the range, although it may curve near the boundaries because of the smoothing process.

This indicates that intervals of equal width have approximately equal frequencies in our simulated data.

### 3.3 Calculating the Mean and Variance

```python
print(f"Mean: {uniform_data.mean():.2f}")
print(f"Variance: {uniform_data.var():.2f}")
```

### Script

Let's now calculate the mean and variance of our simulated distribution.

From our previous lesson, we learned that the theoretical mean of a continuous Uniform distribution is calculated using the following formula:

$$
\mu = \frac{a+b}{2}
$$

Where `a` represents the lower boundary and `b` represents the upper boundary.

Substituting our values gives us:

$$
\mu = \frac{0+100}{2} = 50
$$

The theoretical variance is calculated using:

$$
\sigma^2 = \frac{(b-a)^2}{12}
$$

Substituting our values gives us:

$$
\sigma^2 = \frac{(100-0)^2}{12} = 833.33
$$

> Execute the cell and display the results.

Looking at our Python output, we should observe a mean close to 50 and a variance close to 833.33.

The values may differ slightly from our theoretical calculations because we are working with simulated sample data.

This demonstrates how the statistical properties of our simulated distribution reflect what we learned in theory.

---

## 4. Simulating the Poisson Distribution (5:00–8:00)

### 4.1 Generating the Data

```python
lam = 4

poisson_data = np.random.poisson(
    lam=lam,
    size=5000
)

poisson_data[:10]
```

### Script

Next, let's explore the Poisson distribution.

Unlike the continuous Uniform distribution we have just generated, the Poisson distribution is a discrete probability distribution.

It is commonly used to model the number of events occurring within a fixed interval of time or space, assuming events occur independently at a constant average rate.

For example, we could use a Poisson distribution to model the number of customers arriving at a shop every hour or the number of calls received by a customer service centre every minute.

The Poisson distribution is defined by a parameter known as lambda.

Lambda represents the expected number of events occurring within a given interval.

In our example, we are setting lambda to four.

This means that we expect an average of four events per interval.

We then use NumPy's `random.poisson()` function to generate 5,000 observations.

Looking at the first ten observations, notice that all our values are non-negative integers.

Unlike the Uniform distribution, we do not have decimal values because our observations represent counts.

### 4.2 Visualising the Distribution

```python
plt.figure(figsize=(8, 4))

sns.histplot(
    poisson_data,
    kde=False,
    color="darkorchid",
    discrete=True
)

plt.axvline(
    lam,
    color='red',
    linestyle='--',
    label=f'λ = {lam}'
)

plt.title("Simulated Poisson Distribution, λ = 4, n = 5,000")
plt.xlabel("Number of Events")
plt.ylabel("Frequency")
plt.legend()
plt.show()
```

### Script

Let's visualise our simulated Poisson distribution.

Notice that we are using the same `histplot()` function as before, but this time we have set `discrete=True`.

This ensures that our histogram bins are centred around individual integer values.

We have also disabled KDE to emphasise the discrete nature of the distribution.

Using Matplotlib's `axvline()` function, we are adding a vertical red dashed line at lambda, which represents our theoretical mean.

> Execute the cell and display the histogram.

Looking at our histogram, we can observe that most observations are concentrated around three and four events.

We can also see that the distribution has a longer tail extending towards the right.

This gives our distribution a right-skewed shape.

Although our expected number of events is four, individual observations can be smaller or larger than four.

Lambda represents the average rate rather than the exact number of events that must occur in every interval.

### 4.3 Comparing the Mean and Variance

```python
print(f"Mean: {poisson_data.mean():.2f}")
print(f"Variance: {poisson_data.var():.2f}")
```

### Script

One of the most important characteristics of the Poisson distribution is that its theoretical mean and variance are both equal to lambda.

$$
\mu = \sigma^2 = \lambda
$$

Since we set lambda to four, we expect both our mean and variance to be approximately four.

> Execute the cell and display the results.

Looking at our output, we can see how closely our simulated values match this theoretical property.

This relationship between the mean and variance is particularly useful when investigating real-world count data.

However, having approximately equal mean and variance alone does not prove that a dataset follows a Poisson distribution.

We will revisit this concept when exploring real-world data in our next practical lesson.

### 4.4 Investigating the Effect of Lambda

```python
poisson_large = np.random.poisson(
    lam=30,
    size=5000
)

fig, axes = plt.subplots(1, 2, figsize=(12, 4))

sns.histplot(
    poisson_data,
    discrete=True,
    color="darkorchid",
    ax=axes[0]
)

axes[0].set_title("Poisson Distribution, λ = 4")
axes[0].set_xlabel("Number of Events")

sns.histplot(
    poisson_large,
    discrete=True,
    color="darkorchid",
    ax=axes[1]
)

axes[1].set_title("Poisson Distribution, λ = 30")
axes[1].set_xlabel("Number of Events")

plt.tight_layout()
plt.show()
```

### Script

Another interesting characteristic of the Poisson distribution is that its shape changes as lambda increases.

Let's generate another 5,000 observations, but this time we will set lambda to 30 instead of four.

We are storing these observations in a separate variable so that we can preserve our original simulation and compare the two distributions.

> Execute the cell and display the histograms.

Looking at these two visualisations, we can observe a noticeable difference.

With lambda equal to four, our distribution is right-skewed.

However, when lambda increases to 30, the distribution becomes more symmetric and begins to resemble a bell-shaped curve.

As lambda increases, the Poisson distribution becomes increasingly similar in shape to a Normal distribution.

However, it is important to remember that it remains a discrete probability distribution because its observations represent whole-number counts.

---

## 5. Simulating the Normal Distribution (8:00–11:00)

### 5.1 Generating the Data

```python
normal_data = np.random.normal(
    loc=70,
    scale=10,
    size=5000
)

normal_data[:10]
```

### Script

The third probability distribution we are going to simulate is the Normal distribution.

Recall that the Normal distribution is characterised by its symmetric, bell-shaped curve.

Most observations are concentrated around the mean, while fewer observations occur towards the extremes.

To generate a Normal distribution, we use NumPy's `random.normal()` function.

This function takes three parameters in our example:

- `loc`: Represents the theoretical mean of our distribution, which we have set to 70.
- `scale`: Represents the standard deviation, which we have set to 10.
- `size`: Represents the number of observations we want to generate, which is once again 5,000.

Remember that the mean determines the centre of our distribution, while the standard deviation determines how spread out the observations are.

For example, we could think of this as a simplified model of examination scores centred around an average score of 70, although actual examination scores have fixed boundaries and may not follow a Normal distribution perfectly.

### 5.2 Calculating the Mean and Standard Deviation

```python
mu = normal_data.mean()
sigma = normal_data.std()

print(f"Mean: {mu:.2f}")
print(f"Standard Deviation: {sigma:.2f}")
print(f"Variance: {normal_data.var():.2f}")
```

### Script

After generating our data, let's calculate its actual mean, standard deviation and variance.

We are storing the calculated mean and standard deviation in the variables `mu` and `sigma`, respectively.

We will use these values when visualising our distribution and verifying the empirical rule.

Looking at our results, we expect the mean to be close to 70 and the standard deviation to be close to 10.

Since variance is the square of the standard deviation, we also expect our variance to be close to 100.

Once again, our simulated values may differ slightly from the theoretical parameters because we are working with randomly generated observations.

### 5.3 Visualising the Distribution

```python
plt.figure(figsize=(8, 4))

sns.histplot(
    normal_data,
    bins=40,
    kde=True,
    color="seagreen"
)

plt.axvline(
    mu,
    color='red',
    linestyle='--',
    label='Mean'
)

plt.axvline(
    mu + sigma,
    color='orange',
    linestyle='--',
    label='+1 SD'
)

plt.axvline(
    mu - sigma,
    color='orange',
    linestyle='--',
    label='-1 SD'
)

plt.title("Simulated Normal Distribution, μ = 70, σ = 10, n = 5,000")
plt.xlabel("Value")
plt.ylabel("Frequency")
plt.legend()
plt.show()
```

### Script

Let's now visualise our Normal distribution using a histogram with 40 bins.

Since the Normal distribution is continuous, we have enabled KDE to help us observe its characteristic bell shape.

We are also adding three vertical lines to our visualisation.

The first line, shown in red, represents the mean of our simulated data.

The two orange lines represent one standard deviation below and above the mean.

These lines will help us understand how observations are distributed around the centre.

> Execute the cell and display the histogram.

Looking at our histogram, we can clearly observe the characteristic bell shape of the Normal distribution.

Most observations are concentrated around 70.

As we move further away from the mean in either direction, the frequency gradually decreases.

We can also observe that the distribution is approximately symmetric, meaning that the left and right sides have similar shapes.

The two orange lines are approximately at 60 and 80, representing one standard deviation below and above the mean.

Notice that a large proportion of our observations falls between these two lines.

This brings us to another important property of the Normal distribution: the empirical rule.

---

## 6. Verifying the 68–95–99.7 Rule (11:00–13:00)

### Script

In our previous lesson, we introduced the empirical rule, also known as the 68–95–99.7 rule.

This rule states that for a Normal distribution:

- Approximately 68% of observations fall within one standard deviation of the mean.
- Approximately 95% fall within two standard deviations of the mean.
- Approximately 99.7% fall within three standard deviations of the mean.

Since we generated our distribution with a theoretical mean of 70 and a standard deviation of 10, we expect the following:

| Standard Deviations | Expected Range | Expected Percentage |
|---|---|---|
| Within 1 SD | 60–80 | 68% |
| Within 2 SD | 50–90 | 95% |
| Within 3 SD | 40–100 | 99.7% |

Let's use Python to determine whether our simulated data follows this rule.

### Code

```python
within_1sd = np.mean(
    (normal_data >= mu - sigma) &
    (normal_data <= mu + sigma)
)

within_2sd = np.mean(
    (normal_data >= mu - 2*sigma) &
    (normal_data <= mu + 2*sigma)
)

within_3sd = np.mean(
    (normal_data >= mu - 3*sigma) &
    (normal_data <= mu + 3*sigma)
)

print(f"Within 1 SD: {within_1sd:.1%} (expected ~68%)")
print(f"Within 2 SD: {within_2sd:.1%} (expected ~95%)")
print(f"Within 3 SD: {within_3sd:.1%} (expected ~99.7%)")
```

### Script

Let's break down what is happening in this code.

In our first calculation, we are checking whether each observation is greater than or equal to the mean minus one standard deviation and less than or equal to the mean plus one standard deviation.

We are using the calculated sample mean and standard deviation, so our actual interval boundaries may differ slightly from the theoretical ranges shown in the table.

The ampersand operator allows us to combine the two conditions.

This produces a Boolean array containing True and False values.

True represents observations that fall within our specified interval, while False represents observations outside that interval.

When calculating the mean, NumPy treats True as one and False as zero.

Therefore, calculating the mean of this Boolean array gives us the proportion of observations that fall within one standard deviation of the mean.

We repeat the same process for two and three standard deviations.

Finally, we format our results as percentages.

> Execute the cell and display the results.

Looking at our output, we should observe that the percentages are close to the theoretical values of 68 percent, 95 percent and 99.7 percent.

The results may not match these percentages exactly because we are working with a finite random sample.

Increasing the number of observations generally reduces sampling variability.

This is a practical demonstration of the empirical rule using Python.

---

## 7. Side-by-Side Comparison (13:00–14:00)

### Code

```python
fig, axes = plt.subplots(1, 3, figsize=(15, 4))

# Uniform distribution
sns.histplot(
    uniform_data,
    bins=30,
    kde=True,
    ax=axes[0],
    color="steelblue"
)

axes[0].set_title("Uniform")

# Poisson distribution
sns.histplot(
    poisson_data,
    discrete=True,
    ax=axes[1],
    color="darkorchid"
)

axes[1].set_title("Poisson (λ=4)")

# Normal distribution
sns.histplot(
    normal_data,
    bins=40,
    kde=True,
    ax=axes[2],
    color="seagreen"
)

axes[2].set_title("Normal (μ=70, σ=10)")

plt.suptitle(
    "The Three Shapes Side by Side",
    fontsize=14,
    y=1.02
)

plt.tight_layout()
plt.show()
```

### Script

Before we conclude this lesson, let's visualise all three probability distributions side by side.

We use Matplotlib's `subplots()` function to create a figure containing one row and three columns.

The axes variable allows us to specify where each histogram should appear.

We assign the Uniform distribution to our first subplot, the Poisson distribution to our second subplot and the Normal distribution to our third subplot.

> Execute the cell and display the three histograms.

Looking at these three visualisations, we can clearly identify their differences.

The Uniform distribution has a relatively flat shape, indicating constant probability density across its range.

The Poisson distribution represents discrete counts and, with a relatively small lambda, has a right-skewed shape.

The Normal distribution has a symmetric bell shape, with most observations concentrated around the mean.

These characteristic shapes provide useful reference points when investigating distributions in real-world datasets.

### Distribution Comparison

| Characteristic | Uniform | Poisson | Normal |
|---|---|---|---|
| Type | Continuous in our example | Discrete | Continuous |
| Shape | Relatively flat | Right-skewed for small lambda | Symmetric bell-shaped |
| NumPy Function | `np.random.uniform()` | `np.random.poisson()` | `np.random.normal()` |
| Parameters | Lower and upper boundaries | Lambda | Mean and standard deviation |
| Key Property | Equal probabilities for equal-width intervals | Mean equals variance | 68–95–99.7 rule |

---

## 8. Lesson Summary and Conclusion (14:00–15:00)

### Script

That brings us to the end of today's practical lesson.

In this lesson, we learned how to generate simulated data from Uniform, Poisson and Normal distributions using NumPy.

We visualised these distributions using Seaborn and Matplotlib and compared their characteristic shapes.

We also examined the relationship between the mean and variance of a Poisson distribution and observed how increasing lambda makes the distribution more symmetric.

Finally, we used simulated Normal data to verify the 68–95–99.7 rule.

One important thing to remember is that throughout this lesson, we have been working with simulated data.

Because we generated the data ourselves, we already knew the underlying probability distributions and their parameters.

However, when working with real-world datasets, we rarely have this information.

Real-world data may be skewed, contain extreme observations or exhibit patterns that do not perfectly match theoretical probability distributions.

As data analysts, we need to investigate the data, examine its distribution and interpret its statistical properties.

In our next practical lesson, we will use the Diamonds dataset, which contains over 53,000 observations, to explore how distributions appear in real-world data.

We will investigate skewness and kurtosis, explore numerical and categorical distributions, introduce overdispersion and learn how log transformation can help reduce right skewness.

Thank you for following along, and I will see you in the next lesson.

---

## Video Time Allocation

| Section | Duration |
|---|---|
| Introduction | 1 minute |
| Environment Setup | 1 minute |
| Uniform Distribution | 3 minutes |
| Poisson Distribution | 3 minutes |
| Normal Distribution | 3 minutes |
| Empirical Rule | 2 minutes |
| Side-by-Side Comparison | 1 minute |
| Conclusion | 1 minute |
| **Total** | **15 minutes** |

---

## Instructor Recording Notes

- Prepare all code cells in Jupyter Notebook before recording.
- Execute each cell as you explain its purpose.
- Use the actual numerical outputs generated by the notebook.
- Explain common plotting parameters only when introducing the first histogram.
- Avoid repeating detailed theoretical explanations from the previous lessons.
- Focus on interpreting the visualisations and connecting them to theoretical properties.
- Preserve the original Poisson simulation when demonstrating lambda equal to 30.
- Reserve the Diamonds dataset, skewness, kurtosis, log transformation, overdispersion and categorical distributions for the next practical video.
- Keep the daily challenge separate from the recording.

The time allocations are approximate and assume that the code is prepared beforehand. Some narration may need to be shortened to accommodate code execution and transitions.

Only the libraries required for this practical demonstration have been included. Pandas and the Diamonds dataset will be introduced in the next practical video.

---

## Next Lesson

**Exploring Real-World Distributions with Python**

- Loading and exploring the Diamonds dataset.
- Visualising numerical distributions.
- Interpreting skewness and kurtosis.
- Applying log transformations.
- Investigating count data and overdispersion.
- Visualising categorical distributions.