# Logic and construction of confidence intervals

## Building from the normal distribution

Now that we understand why point estimates alone are insufficient, we need to develop a method for quantifying uncertainty. The key insight comes from what we learned in Chapter B.5 about sampling distributions: if we could hypothetically draw many random samples from a population, calculate the mean of each sample, and plot all those sample means, they would form a normal distribution centered at the true population mean $\mu$.

Let us work with a concrete example from Nigeria's General Household Survey, part of the LSMS initiative. Suppose we want to estimate mean annual household consumption in Nigeria's rural areas to inform social protection policy. We have a sample of 4,800 rural households with a sample mean consumption of 1,850,000 Naira and a sample standard deviation of 920,000 Naira {cite:p}`worldbank2019nigeria`.

We know from the Central Limit Theorem that if we drew many samples of this size, about 95% of those sample means would fall within 1.96 standard errors of the true population mean $\mu$. Mathematically, this means:

**95% of sample means fall in the range: $\mu \pm 1.96 \times \text{SE}$**

where the standard error $\text{SE} = \sigma/\sqrt{n}$ measures the typical distance between a sample mean and the population mean.

This fact about sampling distributions is useful, but it seems to require knowing $\mu$, which is precisely what we do not know. This is where the logical "flip" occurs -- one of the most conceptually challenging ideas in statistics, but also one of the most powerful.

**The flip:** If 95% of sample means fall within $\pm1.96$ standard errors of the true mean $\mu$, then we can reverse the perspective: 95% of intervals constructed as [$\bar{x} - 1.96 \times \text{SE}$, $\bar{x} + 1.96 \times \text{SE}$] will contain $\mu$.

Think of it this way: imagine we could draw 100 random samples from Nigeria's rural population, each with 4,800 households. For each sample, we calculate $\bar{x}$ and construct an interval extending 1.96 standard errors in each direction. Some intervals would be shifted higher, some lower, because different samples give different sample means. But about 95 of these 100 intervals would successfully capture the true population mean $\mu$, even though we never directly observe $\mu$.

**[PLACEHOLDER FOR FIGURE 3.1: Visualization of the sampling distribution showing the middle 95% region. The figure shows a normal curve centered at $\mu$ with the region between $\mu - 1.96 \times \text{SE}$ and $\mu + 1.96 \times \text{SE}$ shaded, representing where 95% of sample means fall. Vertical lines mark the boundaries at $\pm1.96$ standard errors from $\mu$.]**

This is not a mathematical trick -- it is a direct consequence of how sampling distributions work. The 95% refers to our method's long-run success rate, not to the probability that any particular interval contains $\mu$. Once we have calculated a specific interval from our data, that interval either contains $\mu$ or it does not. We simply do not know which. But we can be confident in our method because if we used it repeatedly, it would succeed about 95% of the time.

For our Nigerian consumption example, if the standard error is 13,280 Naira (calculated as $920{,}000/\sqrt{4{,}800}$), then the 95% confidence interval is:

$$1{,}850{,}000 \pm 1.96 \times 13{,}280 = 1{,}850{,}000 \pm 26{,}029 = [1{,}823{,}971, 1{,}876{,}029]$$

This interval represents the range of population mean values that are plausible given our sample data. Values outside this range are implausible (though not impossible) in light of the evidence.

## Correct interpretation

The confidence interval we just constructed -- [1,823,971, 1,876,029] Naira -- requires careful interpretation. Statistical language is precise, and small differences in wording correspond to major differences in meaning. Let us distinguish between correct and incorrect interpretations.

### What we can say (correct interpretations)

**Frequentist interpretation:** "We are 95% confident that the true mean annual household consumption in rural Nigeria lies between 1,823,971 and 1,876,029 Naira."

This statement is correct. The "95% confident" refers to the reliability of our method, not to a probability statement about $\mu$. If we repeated this procedure many times with different samples, about 95% of the intervals we constructed would contain the true population mean.

**Repeated sampling interpretation:** "If we drew 100 different random samples of 4,800 households and constructed a 95% confidence interval from each sample, we would expect about 95 of those intervals to contain the true population mean."

This is also correct and makes the frequentist logic explicit. Some intervals would be shifted higher (because those samples happened to have higher means), some lower (because those samples happened to have lower means), but about 95 out of 100 would successfully capture $\mu$.

**[PLACEHOLDER FOR FIGURE 3.2: Simulation showing 20 confidence intervals constructed from 20 different samples from the same population. The figure shows 20 horizontal intervals, each centered at a different sample mean. A vertical line marks the true population mean $\mu$. Approximately 19 of the 20 intervals cross this vertical line (capturing $\mu$), while 1 or 2 intervals miss it entirely. This visualizes the 95% success rate.]**

### What we cannot say (common misinterpretations)

**Not a probability about $\mu$:** "There is a 95% probability that the true mean lies between 1,823,971 and 1,876,029 Naira."

This is incorrect. The true population mean $\mu$ is a fixed number -- it does not change. It is either inside our interval or outside our interval. The randomness is in our interval (which changes from sample to sample), not in $\mu$. The 95% describes the long-run success rate of our method, not the probability that any particular interval succeeded.

**Not about individual observations:** "95% of Nigerian rural households have consumption between 1,823,971 and 1,876,029 Naira."

This is incorrect. The confidence interval is about the population mean, not about individual households. Individual households show far more variability than sample means do. To describe where individual observations fall, we would use the standard deviation (920,000 Naira), not the standard error (13,280 Naira).

**Not about the sample mean:** "We are 95% confident that the sample mean is between 1,823,971 and 1,876,029 Naira."

This is incorrect and backwards. We already know the sample mean exactly -- it is 1,850,000 Naira. We are not uncertain about the sample; we are uncertain about the population. The confidence interval is our attempt to use sample information to say something about the unknown population parameter.

:::{admonition} Common pitfall: The population mean is fixed but unknown
:class: warning

Many people instinctively want to think "there is a 95% probability $\mu$ is in this interval." This feels natural but confuses what is random with what is fixed.

**What is fixed:** The population mean $\mu$ exists as a specific number, even though we do not observe it. It is not a random variable.

**What is random:** Our interval changes from sample to sample. If we drew a different sample, we would get a different sample mean and therefore a different interval.

**The correct interpretation:** We are 95% confident our random interval successfully captured the fixed mean. The confidence refers to our method's reliability, not to $\mu$'s probability of being in any particular location.
:::

### Policy implications of correct interpretation

Why does this careful interpretation matter for policy work? Because it affects how we communicate uncertainty to decision-makers and how we use confidence intervals in policy analysis.

When we report to Nigerian policymakers that "we are 95% confident mean rural consumption is between 1.82 million and 1.88 million Naira," we are making a statement about the reliability of our estimation method, not a probability claim about where the true mean "probably" is. This distinction matters when policymakers ask questions like "How confident are you in this estimate?" or "What is the chance you are wrong?"

The honest answer is: our method would produce intervals that contain the true mean about 95% of the time if used repeatedly. In any single application, we do not know whether our particular interval succeeded or failed. But we can be confident in the method because of its long-run track record.

This may seem like splitting hairs, but professional credibility depends on using statistical language precisely. Confidence intervals are powerful tools for quantifying uncertainty, but only when we interpret them correctly.

## z-scores and critical values

To construct confidence intervals, we need to understand the relationship between confidence levels, probabilities, and the critical values from the standard normal distribution. Let us develop this connection systematically.

### From probabilities to z-scores

Recall that a **z-score** tells us how many standard deviations a value is from the mean. For the standard normal distribution (mean 0, standard deviation 1), z-scores let us look up probabilities and vice versa.

For a 95% confidence interval, we want to capture the middle 95% of the sampling distribution. This means we need to find the z-scores that leave 2.5% in each tail of the distribution. Visually, we are shading the middle 95% and leaving 5% total in the two tails (2.5% on the left, 2.5% on the right).

**To find the lower critical value:** We need the z-score where 2.5% of the distribution falls below it. Using Excel, we can calculate:

```
=NORMSINV(0.025)
```

This returns $z = -1.96$. This means that in a standard normal distribution, 2.5% of values fall below -1.96 standard deviations from the mean.

**To find the upper critical value:** By symmetry of the normal distribution, if -1.96 cuts off the bottom 2.5%, then +1.96 cuts off the top 2.5%. We can verify this in Excel:

```
=NORMSINV(0.975)
```

This returns $z = 1.96$, confirming our symmetry reasoning.

Therefore, the middle 95% of a normal distribution falls between -1.96 and +1.96 standard deviations from the mean. This is why our confidence interval formula uses the multiplier 1.96:

**95% $\text{CI} = \bar{x} \pm 1.96 \times \text{SE}$**

**[PLACEHOLDER FOR FIGURE 3.3: Standard normal distribution with shaded middle 95% region. The curve shows a normal distribution centered at 0. The region between -1.96 and +1.96 is shaded, representing 95% of the distribution. The left tail (below -1.96) and right tail (above +1.96) are labeled as 2.5% each. Vertical lines mark -1.96 and +1.96.]**

### Critical values for other confidence levels

The choice of 95% confidence is conventional but not required. Sometimes we want to be more or less confident, and this changes our critical value.

For a **90% confidence interval**, we want the middle 90%, leaving 5% in each tail. The critical z-score is:

```
=NORMSINV(0.05)
```

This returns $z = -1.645$ (and +1.645 for the upper bound).

For a **99% confidence interval**, we want the middle 99%, leaving 0.5% in each tail:

```
=NORMSINV(0.005)
```

This returns $z = -2.576$ (and +2.576 for the upper bound).

**Table 3.1: Common confidence levels and critical values**

| Confidence level | $\alpha$ (significance level) | Tail probability | Critical value ($z^*$) |
|------------------|------------------------|------------------|---------------------|
| 90% | 0.10 | 0.05 | $\pm1.645$ |
| 95% | 0.05 | 0.025 | $\pm1.960$ |
| 99% | 0.01 | 0.005 | $\pm2.576$ |

Notice the relationship: higher confidence requires wider intervals (larger critical values). This reflects an unavoidable trade-off between confidence and precision. If we want to be more confident our interval captures $\mu$, we must accept a wider interval.

### Using critical values in practice

For our Nigerian consumption example with $\bar{x} = 1{,}850{,}000$ and $\text{SE} = 13{,}280$, we can construct intervals at different confidence levels:

**90% CI:** $1{,}850{,}000 \pm 1.645 \times 13{,}280 = [1{,}828{,}155, 1{,}871{,}845]$

**95% CI:** $1{,}850{,}000 \pm 1.960 \times 13{,}280 = [1{,}823{,}971, 1{,}876{,}029]$

**99% CI:** $1{,}850{,}000 \pm 2.576 \times 13{,}280 = [1{,}815{,}787, 1{,}884{,}213]$

All three intervals are centered at the same sample mean, but the 99% interval is widest (reflecting higher confidence) and the 90% interval is narrowest (reflecting lower confidence).

Which should we use? The answer depends on context. In policy work, 95% has become conventional, representing a reasonable balance between confidence and precision. But for high-stakes decisions where being wrong carries severe consequences, we might prefer 99%. For exploratory analysis where we are comfortable with more uncertainty, 90% might suffice.

The important point is that the confidence level is a choice that reflects how much we want to protect against the risk that our interval fails to capture the true parameter. There is no universally "correct" confidence level -- only levels that are more or less appropriate for particular decision contexts.

---

## The problem: unknown population standard deviation

The confidence interval formula we have developed so far has an apparently fatal flaw. Recall that to calculate the standard error, we need:

$$\text{SE} = \sigma / \sqrt{n}$$

where $\sigma$ is the population standard deviation and $n$ is the sample size.

But here is the problem: **we do not know $\sigma$**. The population standard deviation is a population parameter, just like the population mean $\mu$. If we knew $\sigma$, we would probably also know $\mu$, and we would not need to construct a confidence interval in the first place.

In our Nigerian consumption example, we said the population standard deviation was 920,000 Naira, but this was for illustration only. In reality, we do not observe the entire population of rural Nigerian households, so we cannot calculate the true $\sigma$. We only have our sample.

### The "fake it till you make it" solution

The practical solution is straightforward but introduces a complication: we use the sample standard deviation $s$ in place of the unknown population standard deviation $\sigma$. This gives us an estimated standard error:

**Estimated $\text{SE} = s / \sqrt{n}$**

For our Nigerian example: Estimated $\text{SE} = 920{,}000 / \sqrt{4{,}800} = 13{,}280$ Naira

This seems reasonable. After all, the sample standard deviation $s$ is our best estimate of the population standard deviation $\sigma$, just as the sample mean $\bar{x}$ is our best estimate of the population mean $\mu$. If we can use sample data to estimate $\mu$, why not use sample data to estimate $\sigma$?

The reason is subtle but important: using $s$ instead of $\sigma$ introduces **additional uncertainty** into our procedure. When we use the true $\sigma$, we are only uncertain about where the population mean $\mu$ is. But when we use the sample $s$, we are uncertain about both the population mean **and** the population standard deviation. We are estimating two things instead of one.

Think about what this means: not only does our sample mean $\bar{x}$ change from sample to sample, but our sample standard deviation $s$ also changes from sample to sample. Different samples will have different amounts of variability. This additional source of variation means we should be somewhat less confident than the normal distribution suggests.

### Why this matters more for small samples

This problem is most severe when sample sizes are small. With a small sample, the sample standard deviation $s$ can be quite different from the population standard deviation $\sigma$ just by chance. You might happen to draw a sample with unusually high variability or unusually low variability, and this will throw off your standard error calculation.

With a large sample, the sample standard deviation $s$ tends to be very close to $\sigma$ (by the law of large numbers), so using $s$ instead of $\sigma$ introduces minimal additional uncertainty. This is why, with samples of several thousand observations, the distinction becomes negligible.

But for moderate or small samples, we cannot ignore this additional uncertainty. Using the critical value $z^* = 1.96$ is too optimistic when we have substituted $s$ for $\sigma$. We need to adjust our critical value upward to account for the additional uncertainty.

This adjustment is accomplished by using the **t-distribution** instead of the normal distribution. The t-distribution has thicker tails than the normal distribution, reflecting the extra uncertainty from estimating $\sigma$ with $s$. We will explore the t-distribution and its critical values in the next section.

### Preview of the solution

The corrected confidence interval formula becomes:

$$\text{CI} = \bar{x} \pm t^* \times (s / \sqrt{n})$$

where $t^*$ is a critical value from the t-distribution (not the normal distribution) with degrees of freedom $\text{df} = n - 1$.

For large samples, $t^*$ is very close to $z^*$, so the distinction hardly matters. But for small samples, $t^*$ can be substantially larger than $z^*$, producing wider (and more honest) confidence intervals that properly account for the uncertainty in both our estimate of the mean and our estimate of the variability.

In the next section, we will examine the t-distribution in detail, understand why it has thicker tails than the normal distribution, and learn how to use it to construct confidence intervals that properly account for all sources of uncertainty in our estimates.

:::{admonition} Pedagogical note: Honest acknowledgment of limitations
:class: note

Notice that we did not hide the problem of unknown $\sigma$. We could have simply presented the formula with $s$ and moved on, but that would have glossed over an important conceptual issue.

In policy work, being honest about the limitations of our methods builds credibility. When we acknowledge that using $s$ instead of $\sigma$ introduces additional uncertainty and then show how we account for it (with the t-distribution), we demonstrate statistical integrity. This honesty makes our subsequent conclusions more trustworthy, not less.
:::

