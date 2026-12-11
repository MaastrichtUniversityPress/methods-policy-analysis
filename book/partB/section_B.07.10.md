# The t-distribution: real-world refinement

In section 9, we learned that the sampling distribution of the mean follows a normal distribution with mean $\mu$ and standard deviation $\sigma/\sqrt{n}$. This allows us to make probabilistic statements about where our sample mean is likely to fall. But there is a significant problem with this formulation: in practice, we almost never know the population standard deviation $\sigma$.

Consider a policy analyst using LSMS data to estimate average household size in Tanzania. They know the sample mean and can calculate the sample standard deviation, but the true population standard deviation is unknown -- that's precisely what we're trying to learn about through sampling. If we simply substitute the sample standard deviation $s$ for the unknown $\sigma$, we introduce additional uncertainty. The **Student's t-distribution** provides the mathematical solution to this real-world problem.

## The problem: unknown population variability

The sampling distribution formula from section 9 assumes we know $\sigma$:

$$
\bar{X} \sim N(\mu, \sigma/\sqrt{n})
$$

In reality, when we draw a sample, we face two sources of uncertainty:

1. **Which observations were selected**: Different samples produce different sample means, even if we knew $\sigma$. This is the sampling variation we explored in sections 5 and 9.
2. **Estimating $\sigma$ from the sample**: We must use the sample standard deviation $s$ to estimate the unknown $\sigma$. But $s$ itself varies from sample to sample.

Sometimes our sample happens to include observations that are unusually close to the mean, producing a sample standard deviation that underestimates the true $\sigma$. Other times, our sample includes more extreme values, and $s$ overestimates $\sigma$. This variability in $s$ adds uncertainty beyond the sampling variation in the mean itself {cite:p}`smith2015essential`.

When we use $s$ instead of $\sigma$, we are, in effect, "faking" knowledge we don't have. To maintain honest uncertainty quantification, we need to acknowledge this added source of variation. The solution is to widen our confidence intervals to compensate for the fact that our estimate of the standard deviation might be too low {cite:p}`smith2015essential`.

## Student's t-distribution: accounting for uncertainty

The mathematical solution to this problem was discovered by William Sealy Gosset, a statistician working at the Guinness Brewery in Dublin in the early 1900s. Guinness, focused on improving barley cultivation and brewing processes, needed to make inferences from small samples. Gosset worked out the correct probability distribution for these situations and published his findings in 1908 under the pseudonym "Student" -- the brewery's policy prohibited employees from publishing under their own names {cite:p}`student1908probable,smith2015essential`.

The distribution Gosset derived became known as **Student's t-distribution**, or simply the t-distribution. It has the following properties:

- Bell-shaped and symmetric, like the normal distribution
- Centered at zero (for standardized values)
- **Thicker tails than the normal distribution** -- extreme values are more likely
- The exact shape depends on the sample size, specifically the **degrees of freedom**

[PLACEHOLDER: Figure 10.1 -- Comparison of standard normal distribution (black curve) and t-distribution with $\text{df}=5$ (red curve). Overlay the two distributions with the same center. Use shading or highlighting to emphasize the thicker tails of the t-distribution. Include annotation: "Extreme values more likely with t-distribution".]

The thicker tails capture the added uncertainty from estimating $\sigma$. When we use the sample standard deviation $s$, there's a greater chance that our confidence interval might miss the true population mean because $s$ happened to be unusually small in our particular sample. The t-distribution compensates for this by assigning higher probability to values farther from the mean.

## Degrees of freedom: the sample size connection

The t-distribution is not a single distribution but a family of distributions, each identified by its **degrees of freedom** (df). For a single sample mean, the degrees of freedom equal:

$$
df = n - 1
$$

where $n$ is the sample size.

Why $n-1$ rather than $n$? There are two ways to understand this {cite:p}`smith2015essential`:

1. **Parameters estimated**: We use $n$ observations to calculate the sample standard deviation $s$. But before calculating $s$, we first had to estimate the sample mean $\bar{x}$. We have "used up" one degree of freedom estimating $\bar{x}$, leaving $n-1$ degrees of freedom for estimating variability around that mean.

2. **Mathematical constraint**: The deviations from the mean must sum to zero: $\sum(x_i - \bar{x}) = 0$. This means if we know $n-1$ of the deviations, the last one is automatically determined -- it's not free to vary. We have $n-1$ independent pieces of information about variability.

The practical importance of degrees of freedom is that they determine the shape of the t-distribution we use for inference. With fewer degrees of freedom (smaller samples), we face more uncertainty and the distribution has thicker tails.

## How the t-distribution approaches normal

As sample size increases, the t-distribution gradually approaches the normal distribution. This makes intuitive sense: with more observations, our sample standard deviation $s$ becomes a more reliable estimate of the true $\sigma$, so the added uncertainty from using $s$ instead of $\sigma$ diminishes.

[PLACEHOLDER: Figure 10.2 -- Four-panel comparison showing t-distributions with different degrees of freedom approaching normal. Panel A: $\text{df}=5 (n=6)$ -- noticeably different from normal, much thicker tails. Panel B: $\text{df}=10 (n=11)$ -- still distinguishable but closer. Panel C: $\text{df}=20 (n=21)$ -- very close to normal. Panel D: $\text{df}=50 (n=51)$ -- virtually indistinguishable from normal. Overlay standard normal (black line) on all panels for comparison.]

Consider these critical values for a 95% confidence interval:

[PLACEHOLDER: Table 10.1 -- Critical values for t-distribution versus standard normal. Columns: Sample size ($n$), Degrees of freedom (df), $t$ critical value (two-tailed, 95%), $z$ critical value. Rows: $n=2 (\text{df}=1$, $t=12.71$), $n=6 (\text{df}=5$, $t=2.57$), $n=11 (\text{df}=10$, $t=2.23$), $n=21 (\text{df}=20$, $t=2.09$), $n=31 (\text{df}=30$, $t=2.04$), $n=51 (\text{df}=50$, $t=2.01$), $n=101 (\text{df}=100$, $t=1.98$), $n=\infty (\text{df}=\infty$, $z=1.96$). Note below table: "As sample size increases, $t$ critical values approach $z$ critical value of 1.96."]

Notice how dramatically the critical value changes with very small samples. With only two observations $(\text{df}=1)$, we would need to go 12.71 standard errors from the mean to capture 95% probability -- more than six times farther than with the normal distribution! This reflects the enormous uncertainty when trying to estimate a population mean and standard deviation from just two observations.

By $n=30$, however, the $t$ critical value (2.04) is very close to the normal critical value (1.96). With samples of 100 or more, the difference becomes negligible. As the degrees of freedom approach infinity, the t-distribution becomes identical to the standard normal distribution.

## z-score versus t-score: choosing the right tool

Both the z-score and t-score standardize values to allow probability calculations, but they use different information and apply in different situations.

The **z-score** for the normal distribution is:

$$
z = \frac{x - \mu}{\sigma}
$$

This uses population parameters $\mu$ (population mean) and $\sigma$ (population standard deviation). We use z-scores when:
- We know the population standard deviation $\sigma$ (rare in practice), OR
- We have a very large sample $(n > 100)$, where $s$ is very close to $\sigma$

The **t-score** for the t-distribution is:

$$
t = \frac{x - \bar{x}}{s/\sqrt{n}}
$$

This uses sample statistics: $\bar{x}$ (sample mean), $s$ (sample standard deviation), and $n$ (sample size). We use t-scores when:
- Population standard deviation $\sigma$ is unknown (the usual case), AND
- We're working with small to moderate sample sizes

[PLACEHOLDER: Figure 10.3 -- Side-by-side comparison of z-score and t-score formulas. Left panel shows $z = (x - \mu)/\sigma$ with labels "Uses population parameters" and "Assumes $\sigma$ is known". Right panel shows $t = (x - \bar{x})/(s/\sqrt{n})$ with labels "Uses sample statistics" and "Accounts for estimating $\sigma$". Use color coding to distinguish population parameters (blue) from sample statistics (green).]

In practice, researchers default to the t-distribution because population standard deviations are almost never known. Even with large samples where $t$ and $z$ give nearly identical results, using $t$ is the conservative choice -- it never understates our uncertainty.

### Policy example: agricultural extension impact in Uganda

Consider an evaluation of an agricultural extension program in Uganda using LSMS data. Researchers measure maize yields (kg per hectare) for 35 farmers who participated in the program. The data show:

- Sample size: $n = 35$
- Sample mean yield: $\bar{x} = 2\text{'}150$ kg/hectare
- Sample standard deviation: $s = 420$ kg/hectare

The population standard deviation of maize yields across all Ugandan farmers is unknown. To calculate a confidence interval for the mean yield among program participants, the researchers must use the t-distribution with $\text{df} = 35 - 1 = 34$ degrees of freedom, not the normal distribution.

If they incorrectly used the normal distribution $(z = 1.96)$, they would understate their uncertainty. The correct $t$ critical value for 95% confidence with 34 degrees of freedom is approximately 2.03 -- slightly more conservative, reflecting the additional uncertainty from using $s$ to estimate $\sigma$.

## Standard error in practice

When working with real data, we estimate the standard error using sample statistics:

$$
SE(\bar{X}) = \frac{s}{\sqrt{n}}
$$

This replaces the unknown $\sigma$ with the sample standard deviation $s$. Different statistical software packages may use different notation:
- Some report "Std. Err." or "SE"
- Some use $s_{\bar{x}}$ to denote standard error of the mean
- STATA output shows "Std. Err." in regression tables and summary statistics

### A common and costly mistake

One of the most frequent errors in applied research is forgetting the $\sqrt{n}$ in the denominator when calculating standard errors {cite:p}`smith2015essential`. Researchers sometimes use $s$ (the standard deviation of individual observations) when they should use $s/\sqrt{n}$ (the standard error of the mean). This can lead to dramatically wrong conclusions.

{cite:t}`smith2015essential` provides a pharmaceutical industry example: A company tested a new enzyme designed to increase manufacturing yield. They measured yield as a ratio of new process to old process, where 100 indicates no effect and higher values indicate improvement. Testing 41 batches, they found:

- Sample size: $n = 41$
- Sample mean ratio: $\bar{x} = 125.2$
- Sample standard deviation: $s = 20.1$

A researcher concluded: "The standard deviation is 20.1, which represents a large fraction of the difference between 125.2 and 100. There is no real evidence that the enzyme increases yield."

**This conclusion is wrong.** The researcher compared $s = 20.1$ to the mean difference, but should have used the standard error:

$$
SE = \frac{s}{\sqrt{n}} = \frac{20.1}{\sqrt{41}} = 3.14
$$

The correct 95% confidence interval (using $t = 2.02$ for $\text{df} = 40$) is:

$$
125.2 \pm 2.02(3.14) = 125.2 \pm 6.3
$$

This interval ranges from 118.9 to 131.5 -- nowhere close to 100. There is strong evidence the enzyme increases yield. By using $s$ instead of $s/\sqrt{n}$, the researcher radically overstated the uncertainty and reached the opposite conclusion {cite:p}`smith2015essential`.

:::{admonition} Remember: $\text{SD} \neq \text{SE}$
:class: warning

The standard deviation ($s$) measures variability in individual observations.
The standard error $(s/\sqrt{n})$ measures precision of the sample mean.

Always divide by $\sqrt{n}$ when quantifying uncertainty in a mean.
:::

## Robustness: the t-distribution works in practice

A practical question for policy researchers: what if the population distribution is not normal? Does the t-distribution still work?

The good news is that t-based inference is remarkably robust {cite:p}`smith2015essential`. Thanks to the Central Limit Theorem, the t-distribution provides accurate confidence intervals even when the underlying population is not normally distributed, provided the sample is large enough and the distribution is not extremely skewed.

Practical guidelines {cite:p}`smith2015essential`:
- **At least 15 observations from a roughly symmetrical distribution**: t-based inference works well
- **At least 30 observations from a clearly skewed distribution**: t-based inference works well
- **Very small samples from highly skewed distributions**: Exercise caution; consider alternative methods or collect more data

For most household surveys, labor force surveys, and other policy-relevant data sources with samples of several hundred to several thousand observations, the t-distribution is entirely appropriate even though variables like income, wealth, and agricultural yields are often right-skewed.

### When to be cautious

The t-distribution assumes random sampling. If the sample is not representative -- for example, if certain groups are systematically excluded or if nonresponse is very high among particular subgroups -- no amount of mathematical sophistication will produce valid inferences. As we emphasized in section 3, representative sampling is the foundation of statistical inference. The t-distribution is a refinement that accounts for uncertainty in estimating $\sigma$, but it cannot fix problems with sample representativeness.

## From sampling distributions to confidence intervals

We now have all the pieces needed for practical statistical inference:

1. The sample mean is an unbiased estimator of the population mean (section 9)
2. The sampling distribution is approximately normal for reasonably large samples (section 8)
3. The standard error quantifies the precision of our estimate (section 9)
4. The t-distribution accounts for using $s$ instead of $\sigma$ (this section)

In the next chapter (B.6), we will put these concepts to work, constructing confidence intervals that honestly quantify our uncertainty about population parameters. We will also implement these calculations in STATA, moving from theory to practice. Every reported estimate -- every poverty rate, unemployment rate, average test score, or program impact -- should be accompanied by a measure of uncertainty. The sampling distribution concepts from this chapter, refined by the t-distribution, make this possible.

:::{tip} Key takeaways
**The t-distribution in policy research:**
- Use $t$ (not $z$) when population standard deviation is unknown -- which is almost always
- Degrees of freedom = $n - 1$ for a single sample mean
- Smaller samples require larger critical values (thicker tails)
- With samples of 30 or more, $t$ critical values are very close to normal critical values
- The t-distribution is robust to departures from normality for reasonably large samples
- Always use standard error $(s/\sqrt{n})$, not standard deviation ($s$), when quantifying uncertainty in a mean
:::

## Looking ahead

The t-distribution may seem like a technical refinement, but it revolutionized statistical practice. Before Gosset's work, researchers either assumed $\sigma$ was known (unrealistic) or had no principled way to account for small sample uncertainty. The t-distribution made honest statistical inference possible with real-world data.

For policy researchers, the lesson is clear: uncertainty is not something to hide or minimize, but to quantify honestly. When you report that a job training program increased earnings by 8%, you should also report the confidence interval -- perhaps $8\% \pm 3$ percentage points. The width of that interval depends on sample size, variability in outcomes, and the appropriate critical value from the t-distribution. Policymakers can then assess whether the evidence is strong enough to justify scaling up the program, or whether more evaluation is needed.

In Chapter B.8, we will see how to construct and interpret confidence intervals in practice, and we will use the t-distribution for hypothesis testing. The theoretical foundation we have built in this chapter -- from representativity through the Law of Large Numbers and Central Limit Theorem to the sampling distribution and t-distribution -- provides the basis for all of quantitative statistical inference.

