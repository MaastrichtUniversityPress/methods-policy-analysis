# Probability distributions

In the previous sections, we established that the sample mean varies from one sample to another, and we explored why sample size matters for reducing this variation. But to make the leap from describing sampling variation to actually quantifying uncertainty and making inferences, we need to understand probability distributions more formally.

A **probability distribution** describes the set of possible values a random variable can take and how probability is distributed across those values {cite:p}`smith2015essential`. Understanding probability distributions is essential because the sample mean -- being a random variable -- has its own probability distribution, which we call the sampling distribution. Before we can study sampling distributions in section 9, we need to establish what probability distributions are and introduce the normal distribution, which plays a central role in statistical inference.

This section provides a focused introduction to probability distributions, emphasizing concepts that directly support our goal of understanding sampling distributions and inference. Students who have completed Chapter B.3 will have encountered some of these ideas before; here we revisit them with specific attention to their role in sampling theory.

## Discrete versus continuous distributions

Random variables come in two fundamental types, and the distinction matters for how we describe and visualize their probability distributions.

### Discrete random variables

A **discrete random variable** takes on countable values, typically integers. Examples from policy research include:

- Number of children in a household (0, 1, 2, 3...)
- Number of years of formal schooling completed (0, 1, 2...15, 16...)
- Number of meals consumed yesterday (0, 1, 2, 3, 4)
- Educational attainment category (no schooling, primary, secondary, tertiary)
- Self-rated health status (poor, fair, good, excellent)

For discrete variables, we can list all possible values and assign a probability to each value. The probability distribution can be displayed as a table or a bar chart.

Consider a concrete example from Tanzania's Living Standards Measurement Study (LSMS). Researchers asked households to report the number of meals consumed per day by household members during the past week. This is a discrete variable -- you cannot eat 2.7 meals. The distribution might look like this:

| Number of meals per day | Proportion of respondents |
|:-----------------------:|:-------------------------:|
| 0                       | 0.01                      |
| 1                       | 0.12                      |
| 2                       | 0.45                      |
| 3                       | 0.38                      |
| 4                       | 0.04                      |

**[Placeholder for Figure 6.1: Bar chart showing discrete distribution of number of meals per day from Tanzania LSMS data. X-axis shows number of meals (0, 1, 2, 3, 4), Y-axis shows proportion of respondents. Bars show clear discrete jumps between categories, with mode at 2 meals per day. Source: Tanzania LSMS, World Bank.]**

This distribution tells us that 45% of respondents report consuming two meals per day, 38% report three meals, and so forth. The probabilities must sum to 1.00 (or 100%), since every respondent must fall into exactly one category. We can see at a glance that food insecurity is a concern -- 13% of respondents report one or zero meals per day.

Notice the visual characteristic of discrete distributions: they appear as separate bars with gaps between them. You cannot have 2.5 meals per day, so there is no bar between 2 and 3.

### Continuous random variables

A **continuous random variable** can take any value within a range, including fractions and decimals. Examples from policy research include:

- Household monthly expenditure (measured in currency units)
- Age (measured in years and fractions of years)
- Weight (measured in kilograms)
- Distance to nearest health clinic (measured in kilometers)
- Income (measured in currency units)

For continuous variables, there are infinitely many possible values within any range. We cannot list all possible values or assign probabilities to individual points. Instead, we describe the probability that the variable falls within an interval.

Consider household total monthly expenditure from Nigeria's LSMS data. Expenditure can be any positive value -- 15,000 naira, 15,234.50 naira, 15,234.5178 naira. The distribution is visualized as a smooth curve rather than separate bars.

**[Placeholder for Figure 6.2: Smooth probability density curve showing distribution of monthly household expenditure from Nigeria LSMS data. X-axis shows expenditure in thousands of naira (0 to 200), Y-axis shows density. Curve is right-skewed with mode around 30,000 naira, long right tail extending to high expenditures, illustrating that most households have moderate expenditure while some have very high expenditure. Source: Nigeria LSMS, World Bank.]**

The curve represents the **probability density**. The height of the curve at any point indicates the relative likelihood of values near that point. The total area under the curve equals 1, representing 100% probability. To find the probability that expenditure falls within a range -- say, between 20,000 and 40,000 naira -- we calculate the area under the curve between those two values.

Notice several features of this distribution. First, it is **right-skewed**: most households have relatively modest expenditures, but a small number of wealthy households have very high expenditures, creating a long right tail. Second, the distribution is **continuous**: expenditure can take any positive value, so the curve is smooth with no gaps. Third, unlike the discrete case, the probability that expenditure equals exactly 30,000.00 naira (or any other specific value) is essentially zero. For continuous variables, we talk about probabilities for ranges, not individual points.

### Why the distinction matters

The distinction between discrete and continuous variables affects:

- **How we display distributions**: Bar charts for discrete variables (with gaps), smooth curves for continuous variables.
- **How we calculate probabilities**: Summing individual probabilities for discrete variables, calculating areas under curves for continuous variables.
- **What statistical methods we use**: Some methods are designed specifically for discrete data (like count regression models), others for continuous data (like ordinary regression).

For our purposes in understanding sampling distributions, the most important point is this: even if the underlying variable we are studying is discrete or highly skewed (like household expenditure), the **sampling distribution of the sample mean** tends toward a continuous, symmetric, bell-shaped distribution as sample size increases. This remarkable fact -- the Central Limit Theorem, which we explore in section 8 -- is what makes statistical inference possible. But first we need to understand that bell-shaped distribution: the normal distribution.

## The normal distribution

The **normal distribution** (also called the Gaussian distribution or the bell curve) is the most important probability distribution in statistics. Not because all variables follow it -- many do not -- but because sampling distributions of sample means tend to be approximately normal, regardless of the shape of the underlying population distribution.

### Properties of the normal distribution

The normal distribution has several defining characteristics {cite:p}`smith2015essential`:

1. **Bell-shaped and symmetric**: The distribution rises to a peak at the center and falls off symmetrically on both sides.
2. **Defined by two parameters**: The shape and location are completely determined by the mean $\mu$ and the standard deviation $\sigma$.
3. **The mean, median, and mode coincide**: All three measures of central tendency occur at the center of the distribution.
4. **The tails extend infinitely**: In principle, any value is possible, though values far from the mean are increasingly unlikely.
5. **Probabilities follow a predictable pattern**: Known as the **empirical rule** or the **68-95-99.7 rule**.

**[Placeholder for Figure 6.3: Normal distribution curve with mean $\mu$ at center and standard deviations marked at $\mu-3\sigma$, $\mu-2\sigma$, $\mu-\sigma$, $\mu$, $\mu+\sigma$, $\mu+2\sigma$, $\mu+3\sigma$ on the x-axis. Shaded regions show: 68% of area within $\pm1\sigma$ of mean, 95% within $\pm1.96\sigma$, 99.7% within $\pm3\sigma$. Curve is perfectly symmetric and bell-shaped.]**

### The empirical rule

For any normal distribution, the empirical rule tells us how probability is distributed relative to the mean:

- **68% of values** fall within one standard deviation of the mean $(\mu \pm \sigma)$
- **95% of values** fall within 1.96 standard deviations of the mean $(\mu \pm 1.96\sigma)$
- **99.7% of values** fall within three standard deviations of the mean $(\mu \pm 3\sigma)$

This rule is invaluable for quick intuition. If you know a variable is approximately normally distributed with mean 50 and standard deviation 10, you immediately know that about 95% of observations fall between 30 and 70.

### Why the normal distribution matters for policy research

The normal distribution appears frequently in policy research and practice:

**Direct applications**: Some variables are approximately normally distributed. Adult height in a population, measurement errors in scientific instruments, and standardized test scores (by design) all tend to follow normal distributions.

**Indirect applications**: Many variables in policy research are decidedly *not* normally distributed. Income is right-skewed. Counts (like number of doctor visits) are discrete and bounded at zero. Binary variables (employed/unemployed) only take two values. Despite this, the normal distribution remains central to statistical inference. Here is why: even when the variable we are studying does not follow a normal distribution, the **sampling distribution of the sample mean** becomes approximately normal as sample size increases. This is the Central Limit Theorem.

Consider our earlier example of household expenditure in Nigeria. The distribution of expenditure is highly right-skewed -- most households spend modestly, a few spend extravagantly. If we measured expenditure for every household in the population and plotted the distribution, it would not look normal at all.

But now imagine we repeatedly draw random samples of 100 households, calculate the mean expenditure in each sample, and plot the distribution of those sample means. That distribution would look approximately normal, even though the underlying expenditure distribution is skewed. With larger samples (say, 500 households), the sampling distribution would be even closer to normal.

**This is why the normal distribution is so important**: Not because all variables are normal, but because sampling distributions tend to be normal. And since statistical inference is built on sampling distributions -- confidence intervals ask "where might the population mean be given our sample mean?" and hypothesis tests ask "how likely is our sample mean if the null hypothesis is true?" -- we rely heavily on the properties of the normal distribution.

### Parameters and shapes

The normal distribution is completely characterized by two parameters:

- **The mean $\mu$** determines the center -- where the peak occurs.
- **The standard deviation $\sigma$** determines the spread -- how wide or narrow the curve is.

All normal distributions have the same bell shape, but they differ in location ($\mu$) and spread ($\sigma$). A distribution with $\mu = 100$ and $\sigma = 15$ is centered at 100 and more spread out than a distribution with $\mu = 100$ and $\sigma = 5$, which is centered at the same place but more tightly concentrated.

**[Placeholder for Figure 6.4: Three overlapping normal distribution curves showing effect of changing parameters. (1) Normal with $\mu=50$, $\sigma=10$ in black. (2) Normal with $\mu=70$, $\sigma=10$ in blue, showing shift to the right (same spread, different center). (3) Normal with $\mu=50$, $\sigma=5$ in red, showing narrower spread (same center, less variability). Demonstrates how $\mu$ affects location and $\sigma$ affects spread.]**

This flexibility is useful. Many different phenomena can be modeled with normal distributions simply by choosing appropriate values for $\mu$ and $\sigma$. More importantly for our purposes, the sampling distribution of a sample mean is normal with mean equal to the population mean $\mu$ and standard deviation equal to $\sigma/\sqrt{n}$ (where $n$ is sample size). We explore this in detail in section 9.

## Standardization and z-scores

Different normal distributions have different means and standard deviations. This creates a practical challenge: How do we compare values across distributions? How do we calculate probabilities for normal distributions without having a different probability table for every possible combination of $\mu$ and $\sigma$?

The solution is **standardization** -- transforming any normal distribution to a **standard normal distribution** with mean 0 and standard deviation 1.

### The z-score transformation

For any value $x$ from a normal distribution with mean $\mu$ and standard deviation $\sigma$, we can calculate the **z-score** (also called the **standard score**) {cite:p}`smith2015essential`:

$$z = \frac{x - \mu}{\sigma}$$

The z-score tells us how many standard deviations above or below the mean a particular value falls. For example:

- If $x = \mu$, then $z = 0$ (the value equals the mean)
- If $x = \mu + \sigma$, then $z = 1$ (the value is one standard deviation above the mean)
- If $x = \mu - 2\sigma$, then $z = -2$ (the value is two standard deviations below the mean)

Consider an example. Suppose children's weight-for-age in a population is normally distributed with mean $\mu = 15$ kg and standard deviation $\sigma = 3$ kg. A child weighing 18 kg has a z-score of:

$$z = \frac{18 - 15}{3} = \frac{3}{3} = 1$$

This child's weight is one standard deviation above the mean. A child weighing 12 kg has a z-score of:

$$z = \frac{12 - 15}{3} = \frac{-3}{3} = -1$$

This child's weight is one standard deviation below the mean, which might trigger nutritional intervention protocols in a health program.

### The standard normal distribution

When we transform all values in a normal distribution to z-scores, the resulting distribution is called the **standard normal distribution**:

- $\text{Mean} = 0$
- Standard deviation = 1
- Denoted as N(0,1) or sometimes just $Z$

**[Placeholder for Figure 6.5: Standard normal distribution with mean 0 and standard deviation 1. X-axis labeled with z-scores from -3 to +3. Annotations showing that $z = \pm1$ corresponds to 68% of area, $z = \pm1.96$ corresponds to 95% of area, $z = \pm3$ corresponds to 99.7% of area.]**

The advantage of standardization is that probabilities for *any* normal distribution can be found using a single table -- the standard normal table (also called the z-table) -- which gives probabilities for the N(0,1) distribution. Statistical software like STATA performs these calculations automatically, but the logic is the same: convert to z-score, find probability in standard normal distribution.

### Application: Finding probabilities

Suppose we want to know what proportion of children have weight-for-age below 12 kg in the population where $\mu = 15$ kg and $\sigma = 3$ kg.

**Step 1**: Convert to z-score: $z = (12 - 15)/3 = -1$

**Step 2**: Look up the probability that $Z < -1$ in the standard normal table (or use software).

**Step 3**: The result is approximately 0.16, or 16%.

About 16% of children in this population have weight-for-age below 12 kg. This type of calculation is fundamental to setting policy thresholds (for example, defining "underweight" as below a certain z-score) and monitoring outcomes (tracking what proportion of children fall below the threshold).

### Preview: z-scores in sampling distributions

While z-scores are useful for working with individual observations from a normal distribution, they also play a crucial role in statistical inference. When we have a sample mean $\bar{x}$ from a population with mean $\mu$ and we know the population standard deviation $\sigma$, we can calculate a z-score for the sample mean:

$$z = \frac{\bar{x} - \mu}{\sigma / \sqrt{n}}$$

Notice the denominator: it is not $\sigma$ but $\sigma/\sqrt{n}$ -- the **standard error** of the mean. This z-score tells us how many standard errors the sample mean is from the population mean. This is the foundation of hypothesis testing.

In practice, we rarely know the population standard deviation $\sigma$. When we estimate it using the sample standard deviation $s$, we must account for the additional uncertainty this introduces. This leads to the **t-distribution**, which we explore in section 10. For now, the key point is that standardization -- converting to a scale where we know the probability distribution -- is central to statistical inference.

