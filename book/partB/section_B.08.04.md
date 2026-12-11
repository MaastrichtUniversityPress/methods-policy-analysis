# The t-distribution: proper solution

In section 3, we encountered a fundamental problem: the confidence interval formula requires the population standard deviation $\sigma$, which we almost never know in practice. The natural solution -- substituting the sample standard deviation $s$ in place of $\sigma$ -- introduces additional uncertainty that the normal distribution does not account for. This section presents the proper statistical solution to this problem: the t-distribution.

## When the normal approximation fails

Recall the confidence interval formula from section 3:

$$\text{CI} = \bar{x} \pm 1.96 \times (\sigma/\sqrt{n})$$

The critical value 1.96 comes from the standard normal distribution and tells us how many standard errors we must go in each direction to capture 95% of possible sample means. This formula works perfectly when we know the population standard deviation $\sigma$. But this condition is rarely met in policy research.

When we substitute the sample standard deviation $s$ for the unknown $\sigma$, we introduce a new source of uncertainty. We are now estimating *two* quantities from our sample: the population mean $\mu$ and the population standard deviation $\sigma$. The formula becomes:

$$\text{CI} = \bar{x} \pm 1.96 \times (s/\sqrt{n})$$

This substitution creates a problem that becomes especially acute under two conditions:

1. The sample size is small $(n < 30)$, **and**
2. We only know the sample standard deviation $s$, not the population $\sigma$

When both conditions hold, using the normal distribution's critical value of 1.96 is too optimistic. Our confidence intervals will be narrower than they should be, meaning we will fail to capture the true population parameter 95% of the time {cite:p}`caffo2015statistical`. The additional uncertainty from estimating $\sigma$ means we need to cast a wider net.

Consider a concrete example. Suppose a researcher surveys household income in 15 rural villages in Malawi using the Living Standards Measurement Study (LSMS) data. The sample mean monthly income is 25'000 Malawian kwacha with a sample standard deviation of 8'000 kwacha. If the researcher uses the normal approximation with $z = 1.96$, the 95% confidence interval would be:

$$\text{CI} = 25\text{'}000 \pm 1.96 \times (8\text{'}000/\sqrt{15}) = 25\text{'}000 \pm 4\text{'}047 = [20\text{'}953, 29\text{'}047]$$

But is this interval wide enough to truly capture the population mean 95% of the time? With only 15 observations and an estimated standard deviation, the answer is no. We need a distribution that accounts for the additional uncertainty.

## The t-distribution: characteristics and behavior

The **Student's t-distribution** provides the proper solution. This distribution has thicker tails than the normal distribution, reflecting the additional uncertainty when we estimate $\sigma$ from the data. The phrase "thicker tails" means that extreme values are more likely under the t-distribution than under the normal distribution.

The t-distribution has several key characteristics:

**Shape and spread:** Like the normal distribution, the t-distribution is symmetric and bell-shaped, centered at zero. However, it has more probability mass in the tails. This means that if we want to capture 95% of the distribution, we must go further from the center -- using a larger critical value than 1.96.

**Degrees of freedom:** The t-distribution is indexed by **degrees of freedom** (df), which for a single sample equals $n - 1$. The degrees of freedom represent the amount of information available to estimate variability. With fewer observations, we have less information, resulting in thicker tails and larger critical values.

**Convergence to normal:** As the sample size increases, the t-distribution converges to the standard normal distribution. With very large samples $(n \geq 100)$, the two distributions become virtually indistinguishable. This makes intuitive sense: with more data, our estimate of $\sigma$ becomes more precise, and the additional uncertainty diminishes {cite:p}`diez2019openintro`.

[**Figure 4.1:** Comparison of the standard normal distribution and t-distributions with different degrees of freedom. The figure should show four overlaid probability density curves on the same axes. The x-axis ranges from approximately -4 to +4, and the y-axis shows probability density from 0 to 0.4. Panel A shows the standard normal (solid line) and t-distribution with $\text{df} = 5$ (dashed line), clearly illustrating the much thicker tails of the t-distribution. Panel B overlays $\text{df} = 20$, showing the t-distribution is closer to normal but still distinguishable. Panel C shows $\text{df} = 50$, where the two distributions are nearly identical. Each panel should shade the central 95% region to show how the critical values differ. The figure caption should note: "As degrees of freedom increase, the t-distribution converges to the standard normal distribution. With small samples $(\text{df} = 5)$, the thicker tails require larger critical values to capture 95% of the distribution."]

## Revised formula and critical values

The proper confidence interval formula when $\sigma$ is unknown is:

$$\text{CI} = \bar{x} \pm t^* \times (s/\sqrt{n})$$

where:
- $\bar{x}$ is the sample mean
- $t^*$ is the critical value from the t-distribution with $\text{df} = n - 1$
- $s$ is the sample standard deviation
- $n$ is the sample size

The critical value $t^*$ depends on both the desired confidence level and the degrees of freedom. Table 4.1 shows critical t-values for common confidence levels across different sample sizes.

**Table 4.1:** Critical t-values for confidence intervals

| df | 90% CI | 95% CI | 99% CI | Notes |
|----|--------|--------|--------|-------|
| 1 | 6.314 | 12.706 | 63.657 | Extremely wide intervals! |
| 5 | 2.015 | 2.571 | 4.032 | Still much larger than normal |
| 10 | 1.812 | 2.228 | 3.169 | Noticeably different |
| 20 | 1.725 | 2.086 | 2.845 | Getting closer |
| 30 | 1.697 | 2.042 | 2.750 | Nearly equal to $z$ |
| 50 | 1.676 | 2.009 | 2.678 | Very close to normal |
| 100 | 1.660 | 1.984 | 2.626 | Essentially normal |
| $\infty$ | 1.645 | 1.960 | 2.576 | Equals $z$ (standard normal) |

Several patterns emerge from this table:

**Small samples require larger critical values.** With $\text{df} = 5$ (a sample of 6 observations), the 95% critical value is 2.571, not 1.96. This produces a confidence interval that is 31% wider than one based on the normal distribution. For $\text{df} = 1$ (only 2 observations), the critical value reaches 12.706 -- more than six times larger than 1.96!

**The effect diminishes with sample size.** By $\text{df} = 30$, the critical value is 2.042, only 4% larger than 1.96. By $\text{df} = 100$, the difference is negligible.

**The pattern holds across confidence levels.** Notice that for any given df, the critical value increases as we demand higher confidence. This represents the fundamental trade-off between confidence and precision that we discussed in section 5.

**The bottom row shows the normal distribution.** As df approaches infinity, the t-distribution converges exactly to the standard normal, and the critical values match those we would obtain from the normal distribution.

## A worked example: comparing $z$ and $t$ approaches

Let us return to our Malawi income example and see how using the proper t-distribution changes our inference. A researcher has collected data on monthly household income from 15 rural villages using LSMS data:

- Sample size: $n = 15$
- Sample mean: $\bar{x} = 25\text{'}000$ Malawian kwacha
- Sample standard deviation: $s = 8\text{'}000$ kwacha
- Desired confidence: 95%

**Incorrect approach using the normal distribution:**

The standard error is $\text{SE} = s/\sqrt{n} = 8\text{'}000/\sqrt{15} = 2\text{'}066$ kwacha.

Using the normal critical value $z^* = 1.96$:

$$\text{CI} = 25\text{'}000 \pm 1.96 \times 2\text{'}066 = 25\text{'}000 \pm 4\text{'}049 = [20\text{'}951, 29\text{'}049]$$

**Correct approach using the t-distribution:**

The standard error remains the same: $\text{SE} = 2\text{'}066$ kwacha.

With $n = 15$, we have $\text{df} = 15 - 1 = 14$ degrees of freedom. From a t-table or statistical software, the critical value for a 95% confidence interval with $\text{df} = 14$ is $t^* = 2.145$ (not shown in Table 4.1 but easily obtained from STATA or other software).

$$\text{CI} = 25\text{'}000 \pm 2.145 \times 2\text{'}066 = 25\text{'}000 \pm 4\text{'}432 = [20\text{'}568, 29\text{'}432]$$

**Comparison:**

The t-based interval is [20'568, 29'432] kwacha, while the z-based interval is [20'951, 29'049] kwacha. The t-based interval is approximately 9% wider (margin of error of 4'432 vs 4'049). This additional width properly accounts for the uncertainty introduced by estimating $\sigma$ from only 15 observations.

In this example, both intervals lead to similar substantive conclusions about plausible values of household income. But in cases where the confidence interval is used to make decisions -- for example, determining whether average income exceeds a poverty threshold -- using the wrong distribution could lead to incorrect conclusions.

The difference becomes even more dramatic with smaller samples. If the researcher had data from only 6 villages ($n = 6$, $\text{df} = 5$), the correct critical value would be $t^* = 2.571$ instead of 1.96, producing a confidence interval 31% wider than the normal approximation suggests.

## The practical rule of thumb

In practice, researchers face a simple decision: should I use the normal distribution ($z$) or the t-distribution when constructing confidence intervals?

**The answer is straightforward: always use the t-distribution when the population standard deviation $\sigma$ is unknown.**

This recommendation holds regardless of sample size, for several reasons:

**Nearly universal applicability:** In policy research, we almost never know the true population standard deviation. Even in cases where we have census data or administrative records covering an entire population, we typically treat our data as a sample from a larger conceptual population (for example, this year's outcomes as one realization of an ongoing process).

**Automatic in modern software:** Statistical software including STATA uses the t-distribution by default for confidence intervals and hypothesis tests. You must explicitly request normal-distribution-based inference if you want it.

**Minimal cost with large samples:** When $n \geq 30$, the t-distribution is very similar to the normal distribution, so using $t$ imposes essentially no cost even when the normal approximation would be adequate. The critical values differ by less than 5% for $n \geq 30$.

**Substantial benefit with small samples:** When $n < 30$, using the normal distribution can seriously understate uncertainty, leading to confidence intervals that are too narrow and hypothesis tests that reject the null hypothesis too often.

Therefore, the modern practice is simple: use the t-distribution unless you have genuine knowledge of the population standard deviation -- which, in practice, means use the t-distribution {cite:p}`caffo2015statistical`.

## STATA implementation

STATA automatically uses the t-distribution for confidence intervals when appropriate. The `ci means` command, which we introduced in section 6, uses the t-distribution by default. Let us verify this with our Malawi income example.

Suppose we have LSMS data for Malawi stored in a dataset with a variable `hh_income` representing monthly household income in kwacha. We can compute the confidence interval:

```stata
* Compute 95% confidence interval for household income
ci means hh_income

* Compute 90% and 99% confidence intervals for comparison
ci means hh_income, level(90)
ci means hh_income, level(99)
```

STATA will report output showing the mean, standard error, and confidence interval. Importantly, if you examine STATA's internal calculations, you will find it uses the appropriate t-distribution critical value based on the degrees of freedom, not the normal distribution.

You can also verify the critical values yourself:

```stata
* Display the 95% critical value for df = 14
display invttail(14, 0.025)
```

This command asks STATA for the t-value that has 2.5% of the distribution in the upper tail with 14 degrees of freedom. STATA will return 2.145, matching our earlier calculation. The command `invttail(df, p)` gives the critical value such that the probability of exceeding it equals $p$.

For comparison, the corresponding normal critical value:

```stata
* Display the 95% critical value for the standard normal
display invnormal(0.975)
```

This returns 1.96, confirming the difference between the two approaches.

::::{note} Historical context: "Student" and the Guinness brewery

The t-distribution was developed by William Sealy Gosset, a chemist working at the Guinness brewery in Dublin, Ireland in the early 1900s. Gosset faced a common problem in quality control: he needed to make inferences about beer quality from small samples, since destructive testing meant he could only test a few bottles from each batch.

Gosset derived the mathematical form of the t-distribution and published it in 1908 under the pseudonym "Student" because Guinness prohibited employees from publishing research (competitors had previously published trade secrets). Hence, the distribution is often called "Student's t-distribution" {cite:p}`student1908probable`.

This historical context reminds us that statistical methods often emerge from practical problems. The t-distribution was not a purely theoretical exercise -- it was developed because real-world decision-makers needed better tools for working with small samples. Today, the t-distribution remains essential not only for quality control but for policy research, medical trials, environmental studies, and any field where sample sizes are limited by cost, time, or ethical constraints {cite:p}`diez2019openintro`.
::::

## When does sample size matter?

A natural question emerges from this discussion: exactly how large must $n$ be before the normal approximation becomes acceptable? While we have said that $n \geq 30$ is a common threshold, it is worth understanding the underlying reasoning.

[**Figure 4.2:** Critical t-values as a function of degrees of freedom for 90%, 95%, and 99% confidence intervals. This figure should show three curves on the same plot, with degrees of freedom (1 to 100) on the x-axis and critical values on the y-axis. The 99% CI curve should be highest, 95% in the middle, and 90% lowest. All three curves should show steep decline from $\text{df} = 1$ to $\text{df} = 30$, then gradual flattening. Horizontal dashed lines should indicate the corresponding normal critical values (1.645, 1.960, 2.576) showing where the curves converge. The figure caption should note: "Critical t-values decrease rapidly with increasing degrees of freedom, approaching the normal distribution critical values. By $\text{df} = 30$, the t-values are within 5% of the normal values for all common confidence levels."]

Figure 4.2 illustrates how quickly the t-distribution converges to the normal distribution. The steepest decline occurs between $\text{df} = 1$ and $\text{df} = 10$. By $\text{df} = 30$, the curves have flattened considerably and are approaching their asymptotic limits.

Statistically, when researchers say "$n \geq 30$" allows use of the normal approximation, they mean that the difference between $t$ and $z$ critical values becomes small enough that it rarely affects substantive conclusions. For a 95% confidence interval:

- At $\text{df} = 29 (n = 30)$: $t^* = 2.045$ vs $z^* = 1.960$, a 4.3% difference
- At $\text{df} = 49 (n = 50)$: $t^* = 2.010$ vs $z^* = 1.960$, a 2.6% difference
- At $\text{df} = 99 (n = 100)$: $t^* = 1.984$ vs $z^* = 1.960$, a 1.2% difference

However, three important caveats apply to this "$n \geq 30$" guideline:

**The t-distribution is always technically correct.** Even with $n = 1\text{'}000$, if you do not know the population standard deviation $\sigma$, the t-distribution is the theoretically appropriate choice. The fact that it yields nearly identical results to the normal distribution does not change this.

**Software uses $t$ by default.** Since modern statistical software automatically applies the t-distribution, there is no practical reason to switch to the normal distribution even with large samples. You gain nothing from doing so.

**Other assumptions may be more important.** With small samples, whether you use $t$ or $z$ may matter less than whether the data meet the normality assumption. The t-distribution is robust to moderate departures from normality when $n$ is reasonably large, but with $n < 15$, non-normality can be a serious problem regardless of which distribution you use. We return to this issue in section 24.

## Summary

This section introduced the t-distribution as the proper solution to the problem of unknown population standard deviation. When we estimate both the population mean $\mu$ and the population standard deviation $\sigma$ from sample data, using the normal distribution understates our uncertainty, particularly for small samples.

The t-distribution accounts for this additional uncertainty through thicker tails, which require larger critical values to achieve the same confidence level. These critical values depend on degrees of freedom $(\text{df} = n - 1)$, decreasing as sample size increases and converging to the normal distribution as $n$ grows large.

The practical implication is simple: always use the t-distribution when $\sigma$ is unknown -- which means nearly always in policy research. Modern software does this automatically, and the theoretical justification applies regardless of sample size.

With this foundation, we can now turn to the factors that affect confidence interval width (section 5) and how to properly interpret and report confidence intervals in policy contexts (sections 6 and 7).

