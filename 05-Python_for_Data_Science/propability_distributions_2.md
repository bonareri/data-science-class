# Exploring Real-World Distributions with Python

**Duration:** 15 minutes  
**Format:** Hands-on practical demonstration using Jupyter Notebook  
**Prerequisites:** Simulating Probability Distributions with Python  
**Dataset:** Seaborn Diamonds Dataset

---

## Learning Objectives

By the end of this lesson, students should be able to:

- Load and explore the Diamonds dataset.
- Visualise and interpret numerical distributions.
- Identify symmetric and skewed distributions in real-world data.
- Interpret skewness and kurtosis.
- Apply log transformations to right-skewed data.
- Investigate count data and understand overdispersion.
- Visualise and interpret categorical distributions.

---

## 1. Introduction (0:00–1:00)

### Script

Hello everyone, and welcome to today's practical lesson on Exploring Real-World Distributions with Python.

In our previous practical lesson, we simulated Uniform, Poisson and Normal distributions using NumPy.

Because we generated the data ourselves, we already knew the underlying probability distributions and their parameters.

However, when working with real-world data, we rarely have this information.

Real-world data can be skewed, contain extreme observations or exhibit patterns that do not perfectly match theoretical probability distributions.

As data analysts, we need to investigate these patterns and understand what they tell us about our data.

Today, we will use the Diamonds dataset to explore numerical and categorical distributions, investigate skewness and kurtosis, apply a log transformation and examine count data.

Let's get started.

---

## 2. Setting Up Our Environment and Loading the Dataset (1:00–3:00)

### 2.1 Importing Libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

sns.set(style="whitegrid")
```

### Script

Let's begin by importing the libraries we will be using throughout this practical session.

We will use NumPy for numerical computations and transformations, Pandas for data manipulation and analysis, and Matplotlib and Seaborn for visualisations.

These are the same libraries we have been working with throughout our practical lessons.

### 2.2 Loading the Diamonds Dataset

```python
diamonds = sns.load_dataset("diamonds")

print(f"Shape: {diamonds.shape}")
print(f"\nColumns: {list(diamonds.columns)}")

diamonds.head()
```

### Script

For today's practical session, we will use the Diamonds dataset, which is available through Seaborn.

Looking at the shape of our dataset, we can see that it contains 53,940 observations and 10 features.

Each row represents an individual diamond, while the columns describe different characteristics of that diamond.

Some of these characteristics include:

| Feature | Description |
|---|---|
| carat | Weight of the diamond |
| cut | Quality of the diamond's cut |
| color | Colour grade of the diamond |
| clarity | Clarity grade of the diamond |
| depth | Total depth percentage |
| table | Width of the top facet relative to the diamond's width |
| price | Price in US dollars |
| x | Length in millimetres |
| y | Width in millimetres |
| z | Depth in millimetres |

This dataset is particularly useful because it contains both numerical and categorical variables, allowing us to explore different types of distributions.

### 2.3 Exploring Descriptive Statistics

```python
diamonds.describe().round(2)
```

### Script

Before visualising our distributions, let's generate a quick descriptive summary of our numerical variables.

Using the `describe()` function, we can examine statistics such as the mean, standard deviation, minimum, maximum and quartiles.

Looking at the price column, we can see that diamond prices range from 326 dollars to 18,823 dollars.

We can also observe that the mean price is approximately 3,933 dollars, while the median price is approximately 2,401 dollars.

Notice that the mean is considerably higher than the median.

This gives us an initial indication that the price distribution may be right-skewed, with expensive diamonds pulling the mean upwards.

However, descriptive statistics alone do not give us the complete picture.

Let's investigate these distributions visually.

---

## 3. Exploring Real-World Numerical Distributions (3:00–6:00)

### Code

```python
fig, axes = plt.subplots(2, 2, figsize=(13, 8))

# Carat distribution
sns.histplot(
    diamonds['carat'],
    bins=80,
    kde=True,
    ax=axes[0, 0],
    color="steelblue"
)

axes[0, 0].set_title(
    f"Carat (skewness = {diamonds['carat'].skew():.2f})"
)

axes[0, 0].set_xlim(0, 3)

# Price distribution
sns.histplot(
    diamonds['price'],
    bins=80,
    kde=True,
    ax=axes[0, 1],
    color="tomato"
)

axes[0, 1].set_title(
    f"Price, $ (skewness = {diamonds['price'].skew():.2f})"
)

# Depth distribution
sns.histplot(
    diamonds['depth'],
    bins=60,
    kde=True,
    ax=axes[1, 0],
    color="seagreen"
)

axes[1, 0].set_title(
    f"Depth, % (skewness = {diamonds['depth'].skew():.2f})"
)

axes[1, 0].set_xlim(55, 70)

# Table distribution
sns.histplot(
    diamonds['table'],
    bins=60,
    kde=True,
    ax=axes[1, 1],
    color="darkorchid"
)

axes[1, 1].set_title(
    f"Table, % (skewness = {diamonds['table'].skew():.2f})"
)

axes[1, 1].set_xlim(50, 70)

plt.tight_layout()
plt.show()
```

### Script

Let's now visualise the distributions of four numerical features: carat, price, depth and table.

We begin by using Matplotlib's `subplots()` function to create a figure containing two rows and two columns.

This allows us to display four histograms within the same figure and compare their shapes.

For each histogram, we specify the number of bins, enable KDE and assign the visualisation to its corresponding subplot.

Notice that we are also using Pandas' `skew()` function to calculate the skewness of each variable and display it in the chart title.

For some variables, we use `set_xlim()` to focus on the main concentration of observations.

This changes the displayed range of the horizontal axis without removing observations from our dataset. However, some extreme values may not be visible in these plots.

> Execute the cell and display the four histograms.

Let's interpret what these visualisations are telling us.

### 3.1 Carat Distribution

Looking at the first histogram, we can observe that the carat distribution is strongly right-skewed.

Most diamonds have relatively small carat values, while fewer diamonds have very large carat values.

These larger values create a long tail extending towards the right.

We can also observe several peaks, which reflect the concentration of diamonds around popular carat weights.

Unlike our simulated distributions, this real-world distribution is not perfectly smooth.

### 3.2 Price Distribution

Looking at the price distribution, we can observe another strongly right-skewed distribution.

Most diamonds are concentrated within the lower price ranges, while relatively few diamonds are extremely expensive.

These expensive diamonds pull the mean towards the right.

This explains why the mean price was considerably higher than the median price in our descriptive statistics.

For a variable like price, the median may therefore provide a more representative measure of a typical observation.

### 3.3 Depth Distribution

The depth distribution looks quite different from carat and price.

Most observations are concentrated around a central value, and the central region of the histogram resembles a bell-shaped curve.

However, the distribution is not perfectly symmetric, and extreme observations may exist outside our displayed range.

This is an important distinction: a distribution may look approximately Normal in its central region without actually following a Normal distribution.

### 3.4 Table Distribution

Finally, let's look at the table distribution.

We can observe that its central region is approximately bell-shaped, but there are several visible spikes in the histogram.

These spikes occur because measurements tend to cluster around particular percentage values.

This demonstrates how measurement practices and rounding can influence the appearance of real-world distributions.

### Summary of Observed Distributions

| Variable | Observed Shape | Interpretation |
|---|---|---|
| Carat | Right-skewed | Smaller diamonds are more common |
| Price | Right-skewed | Lower-priced diamonds are more common |
| Depth | Approximately bell-shaped in the central region | Measurements cluster around a central value |
| Table | Bell-shaped central region with visible spikes | Measurements cluster around particular percentages |

The key takeaway is that real-world distributions rarely match theoretical distributions perfectly.

---

## 4. Understanding Skewness and Kurtosis (6:00–8:00)

### Code

```python
numeric_cols = [
    'carat',
    'depth',
    'table',
    'price',
    'x',
    'y',
    'z'
]

summary = pd.DataFrame({
    'mean': diamonds[numeric_cols].mean(),
    'median': diamonds[numeric_cols].median(),
    'skewness': diamonds[numeric_cols].skew(),
    'kurtosis': diamonds[numeric_cols].kurt()
})

summary.round(3)
```

### Script

Although visualisations help us recognise distribution shapes, we can also use numerical measures to support our observations.

Here, we are selecting all the numerical features in our dataset and creating a summary table containing their mean, median, skewness and kurtosis.

Pandas allows us to calculate these statistics directly using the `mean()`, `median()`, `skew()` and `kurt()` functions.

### 4.1 Interpreting Skewness

Skewness measures the asymmetry of a distribution.

It helps us understand whether a distribution has a longer or more extreme tail on one side.

| Skewness Value | Interpretation |
|---|---|
| Positive | Right-skewed distribution |
| Negative | Left-skewed distribution |
| Approximately zero | Little measured asymmetry |

Looking at our summary table, we can see that carat and price have positive skewness values.

This confirms what we observed in our histograms.

Notice that their means are also greater than their medians, which is a common characteristic of right-skewed distributions.

Depth, on the other hand, has negative skewness, indicating that extreme observations on the lower side influence its overall asymmetry.

Remember that skewness close to zero does not necessarily mean that a distribution is Normal.

### 4.2 Interpreting Kurtosis

Kurtosis measures tail extremity and is particularly sensitive to extreme observations.

Pandas calculates excess kurtosis, where the theoretical Normal distribution has a value of zero.

| Excess Kurtosis | Interpretation |
|---|---|
| Positive | Greater tail extremity relative to a Normal distribution |
| Negative | Lower tail extremity relative to a Normal distribution |
| Approximately zero | Similar kurtosis to a Normal distribution |

Looking at our results, notice that some physical dimensions, particularly `y` and `z`, have extremely high kurtosis values.

This suggests that extreme observations may be present in these variables.

As data analysts, this would be a reason to investigate potential outliers, measurement errors or unusual observations before proceeding with further analysis.

The important takeaway is that we should use numerical statistics alongside visualisations rather than relying on either one independently.

---

## 5. A Classic Trick: The Log Transformation (8:00–11:00)

### 5.1 Understanding Log Transformation

### Script

Now that we have identified a strongly right-skewed variable, let's explore a common technique used in data preprocessing: the log transformation.

Right-skewed distributions are common when analysing variables such as prices, incomes, revenue and population.

These variables often contain many relatively small values and a few extremely large values.

A log transformation compresses larger values more than smaller values, which can help reduce right skewness.

Let's demonstrate this using the price column in our Diamonds dataset.

### 5.2 Applying the Log Transformation

```python
log_price = np.log(diamonds['price'])

print(f"Original skewness: {diamonds['price'].skew():.3f}")
print(f"Transformed skewness: {log_price.skew():.3f}")
```

### Script

To apply a log transformation, we use NumPy's `log()` function.

This calculates the natural logarithm of each diamond price.

Because all the prices in our dataset are positive, we can apply this transformation directly.

Notice that we are storing the transformed values in a separate variable called `log_price`.

This allows us to preserve the original price values and compare the two distributions.

We then calculate the skewness before and after the transformation.

> Execute the cell and display the results.

Notice that the skewness value has moved considerably closer to zero.

This indicates that the transformation has reduced the asymmetry of our price distribution.

### 5.3 Comparing the Original and Transformed Distributions

```python
fig, axes = plt.subplots(1, 2, figsize=(13, 4))

# Original price distribution
sns.histplot(
    diamonds['price'],
    bins=80,
    kde=True,
    ax=axes[0],
    color="tomato"
)

axes[0].set_title(
    f"Price (skewness = {diamonds['price'].skew():.2f})"
)

axes[0].set_xlabel("Price ($)")

# Log-transformed price distribution
sns.histplot(
    log_price,
    bins=80,
    kde=True,
    ax=axes[1],
    color="seagreen"
)

axes[1].set_title(
    f"log(Price) (skewness = {log_price.skew():.2f})"
)

axes[1].set_xlabel("Log Price")

plt.tight_layout()
plt.show()
```

### Script

Let's now visualise the original and transformed price distributions side by side.

On the left, we have our original price distribution, which is strongly right-skewed.

On the right, we have our log-transformed price distribution.

> Execute the cell and display the histograms.

Notice how the long right tail has been compressed after applying the transformation.

We can also compare the skewness values displayed in the chart titles.

The original price distribution has a skewness of approximately 1.62, while the transformed distribution has a skewness of approximately 0.12.

This represents a substantial reduction in skewness.

However, notice that the transformed distribution still has multiple peaks and does not perfectly resemble a Normal distribution.

This is an important point: reducing skewness does not necessarily make a distribution Normal.

Log transformations are commonly used in data preprocessing and statistical modelling because they can reduce skewness, compress extreme values and, in some situations, stabilise variability.

### 5.4 Important Considerations

The natural logarithm is defined only for positive real numbers.

If a variable contains zeros, we may consider using:

```python
np.log1p(diamonds['price'])
```

The `log1p()` function calculates:

$$
\log(1+x)
$$

This allows us to transform non-negative values, including zero.

However, the decision to transform a variable should depend on the characteristics of the data and the objectives of our analysis.

A right-skewed distribution does not automatically require transformation.

---

## 6. Real Counts: Searching for a Poisson Shape (11:00–13:00)

### 6.1 Creating Count Data

```python
# Create $100 price intervals
price_bins = np.arange(
    diamonds['price'].min(),
    diamonds['price'].max() + 100,
    100
)

# Assign diamonds to price intervals
diamonds['price_bin'] = pd.cut(
    diamonds['price'],
    bins=price_bins,
    include_lowest=True
)

# Count diamonds within each interval
counts_per_bin = diamonds.groupby(
    'price_bin',
    observed=False
).size().values

counts_per_bin[:10]
```

### Script

In our previous practical lesson, we simulated a Poisson distribution and learned that it is commonly used to model count data.

The Diamonds dataset primarily contains numerical measurements and categorical variables.

To explore count data, we can group diamonds into price intervals and count how many diamonds fall within each interval.

First, we use NumPy's `arange()` function to generate price boundaries at intervals of 100 dollars.

Next, we use Pandas' `cut()` function to assign each diamond to its corresponding price interval.

Setting `include_lowest=True` ensures that the minimum diamond price is included.

Finally, we use `groupby()` and `size()` to count the number of diamonds within each interval.

Setting `observed=False` ensures that intervals containing zero diamonds are also included.

We now have a collection of count values that we can investigate.

### 6.2 Visualising the Count Distribution

```python
plt.figure(figsize=(9, 4))

sns.histplot(
    counts_per_bin,
    bins=40,
    color="darkorchid"
)

plt.title("Distribution of Diamond Counts per $100 Price Bin")
plt.xlabel("Number of Diamonds in Bin")
plt.ylabel("Number of Bins")
plt.show()
```

### Script

Let's visualise the distribution of these counts.

Notice that our horizontal axis represents the number of diamonds within a price interval.

The vertical axis represents how many price intervals contain that number of diamonds.

> Execute the cell and display the histogram.

Looking at our histogram, we can observe that many price intervals contain relatively few diamonds, while some intervals contain a very large number of diamonds.

This creates a strongly right-skewed distribution.

### 6.3 Comparing the Mean and Variance

```python
print(f"Mean of counts:     {counts_per_bin.mean():.2f}")
print(f"Variance of counts: {counts_per_bin.var():.2f}")

print(
    f"Variance-to-mean ratio: "
    f"{counts_per_bin.var() / counts_per_bin.mean():.2f}"
)
```

### Script

Recall that one of the defining properties of a theoretical Poisson distribution is that its mean and variance are equal.

$$
\mu = \sigma^2 = \lambda
$$

Let's calculate the mean and variance of our diamond counts.

> Execute the cell and display the results.

Notice that the variance is considerably larger than the mean.

We can also calculate the variance-to-mean ratio to understand how different these two values are.

When count data exhibits greater variability than expected under a Poisson model, we refer to this as overdispersion.

| Relationship | Interpretation |
|---|---|
| Variance approximately equals mean | Equidispersion |
| Variance greater than mean | Overdispersion relative to a Poisson model |
| Variance less than mean | Underdispersion relative to a Poisson model |

Our diamond counts illustrate this type of variability.

However, these counts are not strictly Poisson-distributed because different price intervals have different expected numbers of diamonds.

Therefore, the comparison illustrates variability in count data rather than formally establishing overdispersion in a fitted Poisson model.

In practice, distributions such as the Negative Binomial distribution are sometimes used to model overdispersed count data.

The key takeaway is that not all count data follows a Poisson distribution.

---

## 7. Cut Quality: Exploring Categorical Distributions (13:00–14:00)

### 7.1 Visualising Cut Quality

```python
plt.figure(figsize=(9, 4))

sns.countplot(
    data=diamonds,
    x='cut',
    order=[
        'Fair',
        'Good',
        'Very Good',
        'Premium',
        'Ideal'
    ]
)

plt.title("Distribution of Cut Quality across 53,940 Diamonds")
plt.xlabel("Cut Quality")
plt.ylabel("Frequency")
plt.show()
```

### Script

So far, we have mainly focused on numerical distributions.

However, distributions are not limited to numerical variables.

We can also investigate how observations are distributed across categorical variables.

Let's explore the cut quality of diamonds.

Cut quality is an ordinal categorical variable because its categories have a meaningful order, ranging from Fair to Ideal.

Instead of using a histogram, we use Seaborn's `countplot()` function.

A countplot displays the number of observations belonging to each category.

We also specify the order in which our categories should appear.

> Execute the cell and display the countplot.

Looking at our visualisation, we can see that Ideal is the most frequently occurring cut quality, followed by Premium and Very Good.

Fair is the least frequently occurring category.

### 7.2 Calculating Frequencies and Proportions

```python
cut_summary = pd.DataFrame({
    'frequency': diamonds['cut'].value_counts(),
    'percentage': diamonds['cut'].value_counts(
        normalize=True
    ) * 100
})

cut_summary.round(2)
```

### Script

We can also calculate the exact frequency and percentage of diamonds belonging to each category.

The `value_counts()` function returns the number of observations in each category.

Setting `normalize=True` returns the proportion of observations belonging to each category.

Multiplying these proportions by 100 converts them into percentages.

Looking at our results, we can see that approximately 40 percent of diamonds have an Ideal cut, while approximately 3 percent have a Fair cut.

This demonstrates how categorical distributions can be investigated using frequencies, proportions and visualisations.

---

## 8. Lesson Summary and Conclusion (14:00–15:00)

### Script

That brings us to the end of today's practical lesson.

We began by loading and exploring the Diamonds dataset and examining its descriptive statistics.

We then visualised several numerical distributions and observed that real-world data does not always follow theoretical probability distributions perfectly.

We used skewness and kurtosis to investigate distribution characteristics and identify variables that may require further investigation.

We also demonstrated how a log transformation can reduce right skewness in positive numerical data.

Next, we explored count data and introduced the concept of overdispersion.

Finally, we investigated categorical distributions using countplots, frequencies and proportions.

The most important takeaway from this lesson is that understanding the distribution of your data is a fundamental part of exploratory data analysis.

Before applying statistical techniques or building models, it is important to understand the shape, centre, spread, asymmetry and potential extreme observations within your data.

These characteristics help us make informed decisions about data preprocessing, statistical analysis and modelling.

In your daily challenge, you will apply the concepts covered in both practical lessons to reinforce your understanding of probability distributions.

Thank you for following along, and I will see you in the next lesson.

---

## Video Time Allocation

| Section | Duration |
|---|---|
| Introduction | 1 minute |
| Environment Setup and Dataset Exploration | 2 minutes |
| Real-World Numerical Distributions | 3 minutes |
| Skewness and Kurtosis | 2 minutes |
| Log Transformation | 3 minutes |
| Count Data and Overdispersion | 2 minutes |
| Categorical Distributions | 1 minute |
| Conclusion | 1 minute |
| **Total** | **15 minutes** |

---

## Instructor Recording Notes

- Prepare all code cells before recording.
- Load the Diamonds dataset beforehand to avoid unnecessary delays.
- Use the actual numerical outputs generated by the notebook.
- Avoid repeating histogram and KDE explanations from Video 1.
- Focus on interpreting the visualisations rather than explaining repetitive plotting syntax.
- Spend sufficient time explaining skewness and log transformation.
- Keep the introduction to overdispersion and the Negative Binomial distribution brief.
- Explain that bell-shaped distributions are not necessarily Normal.
- Keep the daily challenge separate from the video recording.

The time allocations are approximate. To maintain the 15-minute duration, the code should be prepared beforehand and the interpretation of results should take priority over detailed syntax explanations.

---

## Technical Adjustments

The following adjustments have been made to the original practical lesson:

- Corrected the price-bin boundaries to include all diamond prices.
- Included empty price intervals when calculating counts.
- Clarified the interpretation of skewness and kurtosis.
- Clarified that log transformation reduces skewness but does not guarantee Normality.
- Removed the incorrect implication that Ordinary Least Squares regression requires normally distributed input variables.
- Clarified that diamond price-bin counts illustrate variability rather than establish a Poisson model.
- Added categorical proportions alongside frequencies.
- Included only the libraries directly used in the practical demonstration.

---

## Next Lesson

**Probability Theory**

In the next lesson, we will explore:

- Fundamental probability concepts.
- Joint probability.
- Marginal probability.
- Conditional probability.
- Independent and dependent events.
- Bayes' theorem.