# The sampling distribution

The Law of Large Numbers tells us that larger samples produce means closer to the population mean. The Central Limit Theorem tells us that the distribution of sample means becomes normal as sample size increases. But how do these powerful results help us make inferences from the one sample we actually have?

The answer lies in a concept that may seem paradoxical at first: the **sampling distribution**. This is the theoretical probability distribution of a sample statistic -- such as the sample mean -- across all possible samples of size $n$ from a population {cite:p}`smith2015essential`. We never actually draw all possible samples. In fact, we only ever have one sample. Yet by understanding the properties of this theoretical distribution, we can make remarkably precise statements about population parameters from our single sample.

## The sampling distribution as a thought experiment

Consider a policy researcher estimating the average household income in Malawi using data from the Living Standards Measurement Study (LSMS). The researcher draws a random sample of 500 households and calculates a sample mean. If a different researcher drew another random sample of 500 households, they would almost certainly get a different mean -- perhaps slightly higher or lower. If we imagine repeating this process thousands of times, each sample of 500 households would produce its own sample mean.

The **sampling distribution** is the probability distribution of all these possible sample means. It shows which sample means are likely and which are unlikely when we draw random samples of a given size from a population.

:::{figure} /_static/figures/B.07.09.1.png
---
align: center
---
:::

This may seem like a purely theoretical exercise -- after all, we don't actually draw thousands of samples. But the remarkable power of probability theory is that we can determine the exact properties of this distribution mathematically, without needing to draw all those samples. Thanks to the Law of Large Numbers and Central Limit Theorem, we know three critical properties of the sampling distribution of the mean.

## Properties of the sampling distribution

The sampling distribution of the sample mean has three defining characteristics that make statistical inference possible.

### Shape: approximately normal

From the Central Limit Theorem (section 8), we know that the sampling distribution is approximately normal for sufficiently large samples, regardless of the shape of the population distribution. This is true even if the underlying variable is highly skewed, as income typically is.

How large is "sufficiently large"? As we saw in section 8, it depends on the population distribution {cite:p}`smith2015essential`:

- If the population distribution is approximately normal: samples as small as $n=10$ are sufficient
- If the population distribution is roughly symmetric: $n=20$ to 30 is generally adequate
- If the population distribution is highly skewed: $n=50$ to 100 may be needed

For most practical policy research with samples of several hundred or thousand observations, the sampling distribution is effectively normal. This means we can use all the powerful tools of the normal distribution to make inferences about the population mean.

### Center: equal to the population mean

The second property addresses where the sampling distribution is centered. If we were to calculate the mean of all possible sample means (remember, this is a thought experiment), it would equal the population mean $\mu$. This makes the sample mean what statisticians call an **unbiased estimator** of the population mean {cite:p}`smith2015essential`.

An estimator is unbiased if the mean of its sampling distribution equals the parameter it is trying to estimate. For the sample mean:

- Some samples will overestimate $\mu$ (sample mean higher than population mean)
- Some samples will underestimate $\mu$ (sample mean lower than population mean)
- But on average, across all possible samples, the sample means equal $\mu$ exactly

This property is crucial. It means that sampling error -- the difference between a particular sample mean and the population mean -- is not systematic. It doesn't consistently push our estimates too high or too low. Over many studies using proper random sampling, our estimates will, on average, be correct.

As {cite:t}`smith2015essential` puts it: "A statistician who uses unbiased estimators can anticipate sampling errors that, over a lifetime, average close to 0."

But unbiasedness alone is not enough. An estimator could be unbiased on average while still varying wildly from sample to sample. This brings us to the third property: spread.

:::{admonition} Why unbiasedness matters for policy
:class: tip

Consider a government statistical office estimating the national poverty rate. If their sampling method systematically excludes certain groups -- say, mobile pastoralists or urban informal settlements -- their sample mean will be biased. Even with a large sample, the estimate will consistently miss the true poverty rate in a particular direction.

By contrast, proper random sampling ensures unbiasedness. Some survey rounds may slightly overestimate poverty, others may underestimate it, but over time the estimates will center on the truth. This is why representative sampling is fundamental to evidence-based policy.
:::

### Spread: the standard error

The third property tells us about the variability of the sampling distribution. Not all sample means are equally likely -- some cluster near the population mean, while more extreme values are less common. The standard deviation of the sampling distribution quantifies this spread.

This standard deviation has a special name: the **standard error**. For the sample mean, the standard error is:

$$
SE(\bar{X}) = \frac{\sigma}{\sqrt{n}}
$$

where $\sigma$ is the population standard deviation and $n$ is the sample size {cite:p}`smith2015essential`.

This formula reveals something profound about sampling. The standard error depends on:

1. **The population variability ($\sigma$)**: If individual values vary greatly, sample means will also vary more
2. **The sample size ($n$)**: Larger samples produce less variable means

The square root relationship is particularly important. To cut the standard error in half, we need to quadruple the sample size. To reduce it by a factor of 10, we need 100 times as many observations.

[PLACEHOLDER: Table 9.1 -- Relationship between sample size and standard error. Show for a fixed $\sigma$ (say, $\sigma=100$), how SE changes with $n$. Include rows for $n=25$, 100, 400, 1'600, 6'400. This illustrates the square root relationship concretely.]

 Standard error versus standard deviation

Students frequently confuse standard deviation and standard error. These are fundamentally different concepts:

- **Standard deviation ($\sigma$ or $s$)**: Measures the spread of individual observations around their mean. Describes variability in the data itself.
- **Standard error (SE)**: Measures the spread of sample means around the population mean. Describes the precision of our estimate.

Consider a study of household expenditure in Nigeria using LSMS data. Suppose individual households have expenditures with a standard deviation of 50'000 naira -- some households spend much more than average, others much less. This describes the diversity of expenditure in the population.

Now suppose we sample 400 households. The standard error of the sample mean is $50\text{'}000/\sqrt{400} = 2\text{'}500$ naira. This tells us how much we expect our sample mean to vary from the true population mean due to sampling variation. The standard error is much smaller than the standard deviation because averaging 400 observations smooths out much of the individual variation.

:::{admonition} Common mistake: confusing SD and SE
:class: warning

A researcher studying agricultural yields in Ethiopia calculates:
- Sample size: $n = 64$ farms
- Sample mean: 2'400 kg per hectare
- Sample standard deviation: $s = 800$ kg per hectare

The researcher reports: "There is substantial uncertainty in our estimate. The standard deviation is 800 kg, representing a large fraction of the mean."

**Error**: The researcher used the standard deviation when they should have used the standard error.

**Correct analysis**: The standard error is $800/\sqrt{64} = 100$ kg per hectare. This is much smaller and indicates the sample mean is actually quite precise. The large standard deviation reflects real diversity among farms (some have high yields, others low), but the mean of 64 farms gives us a reliable estimate of the population average.

This mistake is surprisingly common {cite:p}`smith2015essential` and can lead to wrong conclusions about the precision of research findings.
:::

## Putting it together: the sampling distribution formula

We can now summarize the properties of the sampling distribution in a single, compact expression:

$$
\bar{X} \sim N\left(\mu, \frac{\sigma}{\sqrt{n}}\right)
$$

In words: "The sample mean has a sampling distribution that is approximately normal with mean equal to the population mean and standard deviation equal to the population standard deviation divided by the square root of the sample size" {cite:p}`smith2015essential`.

This simple formula is one of the most powerful results in statistics. It tells us exactly how sample means behave. Even though we only observe one sample mean, we know the probability distribution that governs all possible sample means.

### Example: estimating average age at first birth

Suppose we are studying age at first birth among women in Tanzania using LSMS data. Previous research suggests that in the population:
- Population mean: $\mu = 19.5$ years
- Population standard deviation: $\sigma = 4.0$ years

We plan to survey a random sample of $n = 400$ women. Even before collecting any data, we can describe the sampling distribution of our sample mean:

$$
\bar{X} \sim N\left(19.5, \frac{4.0}{\sqrt{400}}\right) = N(19.5, 0.2)
$$

This tells us:
- The sample mean will be approximately normally distributed
- The mean of this distribution is 19.5 years (equals the population mean)
- The standard error is 0.2 years

Using the properties of the normal distribution, we can make probabilistic statements:
- There is approximately 68% probability our sample mean falls between 19.3 and 19.7 years (within one standard error)
- There is approximately 95% probability our sample mean falls between 19.1 and 19.9 years (within two standard errors)
- Sample means more than 0.6 years from 19.5 would be quite unusual

[PLACEHOLDER: Figure 9.2 -- Normal curve showing sampling distribution for Tanzania age-at-first-birth example. Mark mean at 19.5, show $\pm1\,\text{SE}$ and $\pm2\,\text{SE}$ intervals, shade 95% region. Annotate with interpretation.]

### The larger sample advantage

Now suppose we could afford to sample 1'600 women instead of 400. How would this change the sampling distribution?

$$
\bar{X} \sim N\left(19.5, \frac{4.0}{\sqrt{1600}}\right) = N(19.5, 0.1)
$$

The standard error has been cut in half (from 0.2 to 0.1 years). Our estimate would be much more precise:
- 95% probability our sample mean falls between 19.3 and 19.7 years

Quadrupling the sample size from 400 to 1'600 halved the width of the likely range for our sample mean. This is the square root relationship at work: substantial gains in precision require substantial increases in sample size.

This has direct policy implications. Survey design involves trade-offs between cost and precision. A sample of 400 may be adequate if we need to know the average age at first birth within half a year. But if policy decisions require knowing it within a tenth of a year, we would need the larger sample -- and larger budget.

## The role of population size

A surprising feature of the sampling distribution formula is what it does *not* include: the size of the population. The standard error depends on the population standard deviation ($\sigma$) and the sample size ($n$), but not on the population size ($N$).

This seems counterintuitive. Many people think a sample of 500 from a population of one million is more credible than a sample of 500 from a population of 100 million. After all, 500 out of one million represents 0.05% of the population, while 500 out of 100 million represents only 0.0005% -- one hundred times smaller as a proportion.

But this intuition is wrong. The precision of a sample mean depends on the variability in the data and the number of observations, not on what fraction of the population was sampled {cite:p}`smith2015essential`.

To understand why, recall the axe murderer example from section 5. Whether there were 100 people in the population or 100 million, what mattered for the precision of our estimate was how many people we sampled ($n=2$, $n=5$, $n=10$). Sampling 10 people gave a much more precise estimate than sampling two people, regardless of population size.

:::{admonition} Defending sample-based research to skeptical stakeholders
:class: tip

Policy researchers often encounter skepticism about sample surveys: "You only surveyed 1'200 households out of 15 million in the country. How can that possibly be representative?"

The response: The precision of estimates depends on the absolute number sampled (1'200) and the variability in the data, not on the fraction of the population sampled (0.008%). A properly drawn random sample of 1'200 provides essentially the same precision whether the country has 1 million people or 100 million people.

This is why the same survey methodologies (with similar sample sizes) are used in Luxembourg (population 650'000) and India (population 1.4 billion). Both can achieve high precision with samples of a few thousand households.
:::

### The finite population correction

Technically, the formula $SE(\bar{X}) = \sigma/\sqrt{n}$ assumes an infinitely large population (or more precisely, sampling with replacement). When the sample represents a substantial fraction of a finite population, we should apply the **finite population correction**:

$$
SE(\bar{X}) = \frac{\sigma}{\sqrt{n}} \sqrt{\frac{N-n}{N-1}}
$$

where $N$ is the population size.

But this correction only matters when the sample is a large fraction of the population. The rule of thumb is that it can be ignored when $n/N < 0.10$ (sampling less than 10% of the population). In national policy surveys, we almost always sample far less than 10% of the population, so the correction is negligible.

Moreover, when the correction does matter, it makes our estimates *more* reliable than the simple formula suggests. If we sample 20% of the population, there is less chance of obtaining an unlucky, unrepresentative sample. The finite population correction narrows the confidence interval, improving precision {cite:p}`smith2015essential`.

For policy research, the key message is simple: focus on absolute sample size and sampling quality, not on the fraction of the population sampled.

## From thought experiment to practical inference

The sampling distribution may seem abstract -- after all, we never actually observe it. We conduct one study with one sample and get one sample mean. We don't draw thousands of samples to build up the distribution empirically.

But this is precisely what makes the sampling distribution so powerful. Through probability theory, we know the exact properties of this distribution without needing to observe it directly. The Law of Large Numbers tells us where it is centered. The Central Limit Theorem tells us its shape. Mathematical statistics tells us its spread.

These three properties -- shape, center, and spread -- allow us to flip the logic. Instead of asking "If I knew the population mean, what sample means would I likely observe?" we can ask "Given the sample mean I observed, what population means are plausible?"

This logical flip is the foundation of confidence intervals (Chapter B.6) and hypothesis testing (Chapter B.7). The sampling distribution is the theoretical construct that makes these inferential tools possible.

Consider again our Tanzania example. We said that if the population mean is 19.5 years, there is 95% probability our sample mean falls within 0.4 years of it (19.1 to 19.9). Now flip this: if our sample mean is 19.7 years, there is 95% probability the population mean falls within 0.4 years of it (19.3 to 20.1).

The interval is the same width, but the interpretation has reversed. In the first case, we fixed the population mean and asked where the sample mean would likely fall. In the second, we used the observed sample mean to construct a range of plausible values for the unknown population mean.

:::{figure} /_static/figures/B.07.09.3.png
---
align: center
---
:::

This is not mere wordplay. It represents a profound shift from describing sampling distributions (a theoretical construct) to making inferences about populations (the practical goal). We will explore this thoroughly in the next chapters, but the conceptual foundation is the sampling distribution we have studied here.

## The sampling distribution in STATA output

While this chapter has focused on conceptual understanding, it is worth noting how these concepts appear in practical data analysis. When you use STATA to calculate confidence intervals or conduct hypothesis tests in later chapters, the output will include:

- The sample mean ($\bar{x}$)
- The standard error $(\text{SE} = s/\sqrt{n})$
- Confidence intervals constructed using the sampling distribution
- Test statistics that assume properties of the sampling distribution

For example, the STATA command `mean` produces output like this:

```stata
. mean age_first_birth

Mean estimation                   Number of obs   =        400

--------------------------------------------------------------
             |       Mean   Std. Err.     [95% Conf. Interval]
-------------+------------------------------------------------
age_first_~h |      19.72   .1985432      19.33016    20.10984
--------------------------------------------------------------
```

Understanding what "Std. Err." represents (the standard error, $\sigma/\sqrt{n}$), why the confidence interval has the width it does, and what the interval means, all require the concepts developed in this section. The sampling distribution is not merely theoretical -- it is the foundation for interpreting every piece of inferential statistics you will encounter in policy research.

## Summary

The sampling distribution is a theoretical construct with enormous practical importance. Though we never observe it directly, we know its three key properties:

1. **Shape**: Approximately normal for sufficiently large samples (Central Limit Theorem)
2. **Center**: Equal to the population mean (sample mean is unbiased)
3. **Spread**: Standard error = $\sigma/\sqrt{n}$ (precision increases with sample size)

These properties allow us to make probability statements about where sample means are likely to fall, which we can then flip to make inferences about population parameters from observed sample statistics.

Key distinctions to remember:
- **Standard deviation vs standard error**: SD describes variability of individuals; SE describes precision of the mean
- **Sample size vs population size**: Precision depends on absolute $n$, not fraction n/N
- **Sampling error vs systematic error**: Sampling error averages to zero (unbiased); systematic error does not

In the chapters ahead, we will put the sampling distribution to work constructing confidence intervals and testing hypotheses. Every time you interpret a confidence interval, calculate a *p*-value, or evaluate statistical significance, you are using the properties of sampling distributions developed in this section.

