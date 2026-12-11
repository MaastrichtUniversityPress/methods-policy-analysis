# Sampling variation and sampling error

We now arrive at a fundamental challenge in survey research and policy analysis. If you were to design a household survey to estimate poverty rates in Malawi, you might select a random sample of 5,000 households from a population of 4 million households. Your colleague, using the same sampling method, selects a different random sample of the same size. Will you get the same poverty rate? Almost certainly not. Each of you will get a different answer -- perhaps one estimates 45.2% and the other 46.8%. This variation is not a mistake. It is an inherent feature of random sampling.

This section examines why different samples produce different results, what we call this variation, and how it differs from the errors we should worry about in research design.

## The reality: different samples give different results

Imagine you are conducting a labor force survey in Tanzania to estimate the average number of years of education among working-age adults. You draw a random sample of 1,000 individuals and calculate the sample mean. If you were to repeat the process -- drawing a completely new random sample of 1,000 people using the same method -- would you get exactly the same mean? No. The second sample would include different people, some with more education and some with less. Your sample mean would be different.

This is the nature of random sampling. **Each random sample produces a different sample mean.** This variation from sample to sample is called **sampling variation** or **sampling error**.

The term "sampling error" can be misleading. It does not mean that someone made a mistake. There is nothing wrong with your sampling procedure. Rather, it describes the natural, inevitable variation that occurs because we are looking at only a subset of the population. In one sample, we might randomly include more educated individuals; in another sample, we might randomly include fewer. Both samples were drawn correctly, but chance affects their composition {cite:p}`smith2015essential`.

:::{admonition} Important distinction
:class: warning
**Sampling variation** (or **sampling error**) refers to the random differences between sample statistics from one sample to another. It is NOT a mistake that needs to be corrected. It is the natural consequence of random selection.
:::

Consider a concrete illustration. Suppose the true average years of education in Tanzania's working-age population is 7.5 years, but we do not know this. We conduct five different surveys, each with a random sample of 1,000 people:

- Sample 1: $\text{mean} = 7.3$ years
- Sample 2: $\text{mean} = 7.7$ years
- Sample 3: $\text{mean} = 7.4$ years
- Sample 4: $\text{mean} = 7.6$ years
- Sample 5: $\text{mean} = 7.2$ years

Each sample gives a different result. Some are above the true value, some are below. But notice that they cluster around 7.5 years. None is wildly far from the truth. This is sampling variation in action: the sample means vary randomly around the population mean.

:::{figure} /_static/figures/B.07.05.1.png
---
align: center
---
:::

Two critical insights emerge from this example. First, we only ever observe *one* sample in practice -- we cannot go back in time and re-run our survey five times. So we face uncertainty: our one sample mean might be above or below the true population mean. Second, even though individual samples vary, there is structure to this variation. The samples do not produce wildly different results. They vary within a predictable range. This predictability -- which we will formalize through the Central Limit Theorem and the concept of the sampling distribution -- is what makes statistical inference possible.

## The "spot the axe murderer" thought experiment

To understand sampling variation more deeply, we turn to a thought experiment that makes the mathematics concrete. Imagine a town with exactly 100 residents, and one of them -- let us call him Axel -- happens to be an axe murderer. The true proportion of axe murderers in this population is therefore 1%.

Now suppose we do not know who the axe murderer is, but we want to estimate the proportion. We decide to survey a random sample of residents.

### What happens with a very small sample $(n = 2)$?

If we randomly select 2 people from the 100, there are 4,950 possible unique samples we could draw. Let us consider what proportion of axe murderers each sample would reveal:

- In 4,851 samples (98%), we select 0 axe murderers. Our estimate: 0%.
- In 99 samples (2%), we select 1 axe murderer (Axel). Our estimate: 50%.

If we average across all possible samples, we get exactly 1% -- the true value. But here is the problem: **we only draw one sample.** If we happen to draw one of the 4,851 samples without Axel, we conclude there are no axe murderers (0%). If we draw one of the 99 samples with Axel, we conclude that 50% of the population are axe murderers. Either way, our estimate is far from the truth.

This demonstrates that even though the sample mean is **unbiased** on average (across all possible samples, the mean equals the population value), any single small sample can give a highly misleading result.

### What happens with a larger sample $(n = 5)$?

Now suppose we sample 5 people instead of 2. The number of possible samples increases dramatically to over 75 million. What proportion estimates do we get?

- In about 95% of samples, we select 0 axe murderers. Estimate: 0%.
- In about 5% of samples, we select 1 axe murderer. Estimate: 20%.

Notice what happened. We still get mostly 0% estimates, but when we do catch Axel in our sample, our estimate is 20% rather than 50%. This is much closer to the truth. The variation in our estimates has decreased.

### What happens with an even larger sample $(n = 10)$?

With a sample of 10 people:

- In about 90% of samples, we get 0%.
- In about 10% of samples, we get 10%.

Again, estimates are getting closer to the true value of 1%.

**[Placeholder for Figure 5.2: Bar charts showing the distribution of sample proportion estimates for $n = 2$, $n = 5$, and $n = 10$. X-axis shows possible estimates (0%, 10%, 20%, 50%, etc.), Y-axis shows frequency. Vertical line marks true population proportion of 1%. Charts show increasing concentration around the true value as sample size increases.]**

The key insight from this thought experiment is: **The bigger the sample size, the smaller the variation in estimates from one sample to another.** With larger samples, we are more likely to get results close to the true population value. With very small samples, our results can vary wildly.

This is not just a quirk of the axe murderer example. It is a general principle that applies to all sampling. Whether you are estimating poverty rates in Ethiopia, vaccination coverage in Nigeria, or average household income in Uganda, larger samples produce more precise estimates with less variation.

## Sampling error versus systematic error

We have established that sampling variation -- the fact that different samples give different results -- is inevitable. But this raises an important question: how does sampling error differ from the kinds of errors we should try to eliminate in research design?

### Sampling error: random and unavoidable

**Sampling error** (or sampling variation) has several defining characteristics {cite:p}`smith2015essential`:

- It is **random**: Some samples overestimate the population parameter, others underestimate it.
- It **averages to zero**: If we could draw many samples, the average of the sampling errors would be approximately zero.
- It is **unavoidable**: As long as we sample rather than conducting a census, we will have sampling error.
- It **cannot be "corrected"**: There is nothing wrong that needs fixing.
- It **can be quantified**: We can calculate how much variation to expect, using a measure called the **standard error**.

The last point is crucial for policy research. While we cannot eliminate sampling error, we can measure it. The **standard error** quantifies the typical amount by which sample means vary from one sample to another. Mathematically, if the population standard deviation is $\sigma$ and the sample size is $n$, the standard error of the sample mean is:

$$\text{Standard error} = \frac{\sigma}{\sqrt{n}}$$

This formula reveals two important facts. First, larger samples (larger $n$) produce smaller standard errors -- estimates vary less from sample to sample. Second, the relationship involves a square root: to halve the standard error, you need to quadruple the sample size. This square root relationship explains why very large samples, while more precise, offer diminishing returns in precision per additional observation.

In practice, we rarely know the population standard deviation $\sigma$, so we estimate the standard error using the sample standard deviation $s$:

$$\text{Standard error} = \frac{s}{\sqrt{n}}$$

We will return to the standard error in greater detail in section 9, where we formalize the concept of the sampling distribution. For now, the key insight is that sampling error can be quantified and reported alongside our estimates.

### Systematic error: non-random and correctable

**Systematic error** (or **bias**) is fundamentally different. It occurs when the sample mean consistently deviates from the population mean in one direction. Unlike sampling error, systematic error does not average to zero across many samples. It persists.

Consider an example from a household expenditure survey. Suppose researchers in Malawi want to estimate average household monthly expenditure. They decide to sample households by randomly selecting phone numbers and calling people. However, this sampling frame excludes all households without phones -- and these tend to be the poorest households.

Every sample drawn this way will systematically overestimate average household expenditure. This is not bad luck from random sampling. It is a flaw in the sampling design. The sample is not representative of the full population because the poorest households have zero probability of being selected.

| **Characteristic** | **Sampling error** | **Systematic error** |
|:-------------------|:-------------------|:---------------------|
| Direction | Random (sometimes positive, sometimes negative) | Consistent (always in same direction) |
| Average across many samples | Averages to zero | Does not average to zero |
| Source | Luck of random selection | Flaw in sampling design or measurement |
| Can it be eliminated? | No (unless you census the entire population) | Yes (fix the design flaw) |
| Should it be eliminated? | No (it is inherent to sampling) | Yes (it is an error we can correct) |
| Can it be quantified? | Yes (standard error) | Not easily from the sample itself |

**[Placeholder for Table 5.1: Comparison of sampling error and systematic error, with columns for characteristics, sampling error, and systematic error]**

The distinction matters for policy research. When you read that "the poverty rate in Ethiopia is 23.5% with a standard error of 0.8%," the standard error tells you about sampling variation. It says that if the survey were repeated many times with different random samples, the estimated poverty rates would typically vary by about 0.8 percentage points from sample to sample. But the standard error tells you nothing about whether the survey systematically excluded certain groups (like nomadic populations or conflict-affected areas) or whether the poverty measure itself was biased.

:::{admonition} Common pitfall
:class: warning
A large sample size does **not** guarantee the absence of systematic error. A survey of 10,000 households that systematically excludes rural areas is more biased than a representative survey of 500 households. Sample size affects sampling error (smaller with larger $n$), but it does not fix systematic errors caused by poor sampling design.
:::

Good research design aims to minimize systematic error through careful sampling design, representative sampling frames, and addressing nonresponse bias. Sampling error, by contrast, is simply acknowledged and quantified. Both are important, but they require different responses.

## Sample mean as a random variable

So far, we have treated the sample mean as a number we calculate from our data. But the thought experiment in section 5.2 revealed something deeper: the sample mean itself varies from sample to sample. This means the sample mean is not just a number -- it is a **random variable**.

Recall from section 4 that a random variable is a variable whose value depends on the outcome of a random process. When you roll a die, the number that comes up is a random variable. When you flip a coin, the number of heads is a random variable. The value varies from trial to trial according to some probability distribution.

The sample mean works the same way. The "random process" is the selection of a random sample. Different samples yield different values of the sample mean. Like any random variable, the sample mean has a **probability distribution** -- called the **sampling distribution** -- that describes which values are likely and which are unlikely.

This insight is profound for statistical inference. If the sample mean is a random variable with its own probability distribution, then we can ask probabilistic questions:

- What is the probability that our sample mean is within 2 percentage points of the population mean?
- How often would we get a sample mean at least this large if the true population mean were some specified value?
- What range of values for the population mean are consistent with the sample mean we observed?

These are precisely the questions that confidence intervals and hypothesis tests answer. But to answer them, we need to understand the properties of the sampling distribution: its shape, its center, and its spread.

The shape of the sampling distribution turns out to be approximately normal for reasonably large samples -- this is the Central Limit Theorem, which we will explore in section 8. The center of the sampling distribution equals the population mean $\mu$ -- this is what it means for the sample mean to be an unbiased estimator. And the spread of the sampling distribution is measured by the standard error $\sigma/\sqrt{n}$ -- the larger the sample, the less spread.

These properties depend on two key factors:

1. **Sample size ($n$)**: Larger samples produce sampling distributions that are more concentrated around the population mean.
2. **Population distribution**: The variability in the population (measured by $\sigma$) affects how much sample means vary. If individuals are very similar to each other (small $\sigma$), sample means will vary little. If individuals differ widely (large $\sigma$), sample means will vary more.

:::{figure} /_static/figures/B.07.05.3.png
---
align: center
---
:::

Understanding the sample mean as a random variable is essential for making the leap from describing our sample to making inferences about the population. We are not just reporting "the poverty rate in our sample is 23.5%." We are using the fact that the sample mean is a random variable with known probabilistic properties to say something like "we are 95% confident that the true population poverty rate is between 21.9% and 25.1%."

This is the power of sampling distributions, which we turn to in section 9. But first, we need to establish two foundational results that make inference possible: the Law of Large Numbers (section 7) and the Central Limit Theorem (section 8).

