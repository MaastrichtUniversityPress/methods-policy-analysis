# Statistical inference for regression

We have learned how to estimate regression coefficients and make predictions using the regression line. But how confident should we be in these estimates? When we find that the slope is 0.25, does this reflect a real relationship in the population, or could it simply be the result of random variation in our particular sample?

These questions bring us to statistical inference for regression. Just as we used confidence intervals and hypothesis tests to make inferences about population means in Chapter B.6, we now use the same logic to make inferences about regression parameters. The sampling distribution of the slope coefficient, like the sampling distribution of the mean, provides the foundation for testing hypotheses and constructing confidence intervals.

Statistical inference is essential for policy analysis because policies are rarely implemented based on a single study or dataset. Policy makers need to know: Is this relationship strong enough that we would likely see it again in different samples? Is the evidence compelling enough to base decisions on? How much uncertainty surrounds our estimates? Answering these questions requires moving beyond point estimates to formal statistical inference.

## The question: is $\beta_1$ really different from zero?

When we estimate a regression slope from sample data, we obtain a specific number -- in our Nepal example, $b_1 = 0.25$. This is our best estimate of the true population parameter $\beta_1$, but it is still just an estimate based on one particular sample of 7,987 women.

Imagine for a moment that the true population relationship between age at marriage and education is exactly zero -- that is, $\beta_1 = 0$. Even in this scenario, when we draw a random sample and estimate the slope, we would almost never get exactly $b_1 = 0$. Due to random variation in which women happen to be included in our sample, we might estimate $b_1 = 0.12$, or $-0.08$, or 0.25, or any number of values, even though the true population slope is zero.

This is the problem of **sampling variability**. Different random samples from the same population yield different slope estimates, just as different samples yield different sample means. The slope coefficient $b_1$ has a sampling distribution, just like the sample mean $\bar{x}$ has a sampling distribution.

The key question becomes: Given the slope we estimated $(b_1 = 0.25)$, is it plausible that the true population slope is actually zero? Or is our estimate so far from zero that we can confidently rule out the possibility that $\beta_1 = 0$?

This question should feel familiar. It is exactly the logic we applied in Chapter B.6 when testing whether a population mean differs from a hypothesized value. We used the t-distribution, test statistics, *p*-values and confidence intervals to make that determination. We will use exactly the same framework here, simply applied to regression slopes instead of means {cite:p}`smith2015essential`.

## Hypothesis testing for slope

Hypothesis testing for regression slopes follows the standard five-step process you learned in Chapter B.6. The only difference is that we are now testing a claim about a slope rather than a mean.

### Setting up the hypotheses

We begin by stating our null and alternative hypotheses. In most regression applications, the null hypothesis claims there is no relationship between $X$ and $Y$:

**$H_0: \beta_1 = 0$** (there is no relationship between $X$ and $Y$ in the population)

**$H_a: \beta_1 \neq 0$** (there is a relationship between $X$ and $Y$ in the population)

If $\beta_1 = 0$, then changes in $X$ have no association with changes in $Y$. The regression line is flat (horizontal), meaning that knowing $X$ tells us nothing about $Y$. Rejecting this null hypothesis means concluding that $X$ and $Y$ are related in the population.

Note that we typically use a two-sided alternative hypothesis $(\beta_1 \neq 0)$ because we want to detect relationships in either direction -- either positive or negative. Occasionally, theory might lead us to test a one-sided alternative ($\beta_1 > 0$ or $\beta_1 < 0$), but two-sided tests are more common and more conservative.

### The test statistic

To test $H_0: \beta_1 = 0$, we construct a t-statistic using the same logic as before: we compare how far our estimate is from the hypothesized value (in standard error units).

The t-statistic for testing the slope is:

$$t = b_1 / \text{SE}(b_1)$$

where $b_1$ is our estimated slope and $\text{SE}(b_1)$ is its standard error. This formula should look familiar -- it has the same structure as the t-statistic for a mean, except we are using the slope estimate and its standard error instead of the sample mean and its standard error.

The standard error $\text{SE}(b_1)$ measures the typical amount by which slope estimates vary from sample to sample due to random sampling variation. Larger standard errors indicate more uncertainty; smaller standard errors indicate more precision. STATA calculates $\text{SE}(b_1)$ for us and reports it in the regression output {cite:p}`acock2018gentle`.

### Degrees of freedom

The t-statistic follows a t-distribution with degrees of freedom equal to **$n - 2$**, where $n$ is the sample size. We lose two degrees of freedom because we estimate two parameters from the data: the intercept ($\beta_0$) and the slope ($\beta_1$).

This is different from the single-sample *t*-test where we used $n - 1$ degrees of freedom (because we estimated only one parameter, the mean). The logic is the same: we subtract one degree of freedom for each parameter we estimate.

For large samples, the distinction between $n - 1$ and $n - 2$ makes little practical difference, as the t-distribution approaches the normal distribution. In our Nepal example with $n = 7{,}987$, the degrees of freedom are 7,985, which is large enough that the t-distribution is virtually identical to the standard normal distribution.

### Decision rule

We follow the same decision rule as in Chapter B.6. If the *p*-value is less than our chosen significance level $\alpha$ (typically 0.05), we reject the null hypothesis and conclude that there is statistically significant evidence of a relationship between $X$ and $Y$. If the *p*-value is greater than $\alpha$, we fail to reject the null hypothesis -- we do not have sufficient evidence to conclude that a relationship exists.

STATA calculates the *p*-value for us and reports it in the column labeled "P>|t|" in the regression output. This *p*-value represents the probability of observing a t-statistic as extreme as the one we calculated (or more extreme) if the null hypothesis were true.

## Confidence intervals for slope

Confidence intervals provide more information than hypothesis tests because they give us a range of plausible values for the population parameter, not just a yes-or-no decision about whether $\beta_1$ equals zero.

The 95% confidence interval for the slope is constructed using the familiar formula:

$b_1 \pm t^* \times \text{SE}(b_1)$

where $t^*$ is the critical value from the t-distribution with $n - 2$ degrees of freedom. For a 95% confidence interval with large samples, $t^*$ is approximately 1.96 (the same critical value we used for confidence intervals around means).

### Interpretation

The confidence interval tells us: "We are 95% confident that the true population slope $\beta_1$ falls between the lower bound and the upper bound."

More precisely, if we were to repeat our study many times with different random samples from the same population, about 95% of the confidence intervals we constructed would contain the true population slope $\beta_1$.

Let us return to our Nepal example. Our estimated slope is $b_1 = 0.25$ with a standard error of 0.011. The 95% confidence interval runs from 0.226 to 0.270. We interpret this as follows:

"We are 95% confident that the true relationship between age at first marriage and education attainment in the population of Nepali women is such that each additional year of delayed marriage is associated with between 0.23 and 0.27 additional years of education."

Notice several features of this interpretation. First, we express our uncertainty -- this is a range, not a single number. Second, we specify the units clearly (years of marriage age and years of education). Third, we use language that reflects association, not causation. Fourth, we refer to the population, not just our sample.

### Why confidence intervals are informative for policy

Confidence intervals are particularly valuable for policy analysis because they help us assess not just whether a relationship exists, but how large it might plausibly be. Consider two scenarios:

**Scenario A**: A job training program is estimated to increase monthly earnings by \$200, with a 95% CI of [\$150, \$250].

**Scenario B**: A job training program is estimated to increase monthly earnings by \$200, with a 95% CI of [\$10, \$390].

In both scenarios, the point estimate is \$200 and we would reject $H_0: \beta_1 = 0$ because both intervals exclude zero. But Scenario A provides much more precise information. We are confident the effect is between \$150 and \$250 -- a narrow range that helps us predict program impacts and conduct cost-benefit analysis. In Scenario B, the effect could be as small as \$10 (likely not cost-effective) or as large as \$390 (highly cost-effective). The wide interval reveals substantial uncertainty, making policy decisions more difficult.

When evaluating research for policy purposes, always examine the confidence interval, not just the point estimate or the *p*-value. Wide confidence intervals signal that more research may be needed before making firm policy commitments.

## Three equivalent approaches to testing

STATA regression output provides three different ways to reach the same conclusion about statistical significance. Understanding their equivalence helps you read and interpret regression results more flexibly.

### Approach 1: Confidence interval

**Decision rule**: If the 95% confidence interval excludes zero, reject $H_0: \beta_1 = 0$ at the 5% significance level.

This approach is the most informative because it tells us not just whether $\beta_1$ differs from zero, but also provides a range of plausible values. Look at the confidence interval columns in STATA output. If both the lower and upper bounds are positive (or both negative), the interval excludes zero and we reject $H_0$. If the interval contains zero (one bound is positive and the other is negative), we fail to reject $H_0$.

**Nepal example**: The 95% CI is [0.226, 0.270]. Both bounds are positive, so the interval excludes zero. We reject $H_0$.

### Approach 2: Test statistic

**Decision rule**: If the absolute value of the t-statistic is greater than the critical value (approximately 2 for large samples and a 95% confidence level), reject $H_0$.

The t-statistic tells us how many standard errors the slope estimate is away from zero. If $|t| > 2$, the estimate is more than two standard errors from zero, which is unlikely to occur by chance if the true slope is zero.

**Nepal example**: $t = 22.07$. Since 22.07 > 2, we reject $H_0$.

This approach is quick -- you can often make a judgment just by glancing at whether $|t|$ exceeds 2. However, it provides less information than the confidence interval approach.

### Approach 3: *p*-value

**Decision rule**: If the *p*-value is less than $\alpha$ (typically 0.05), reject $H_0$.

The *p*-value tells us the probability of observing a t-statistic as extreme as ours (or more extreme) if $H_0$ were true. Small *p*-values indicate that our observed result would be very unlikely under the null hypothesis.

**Nepal example**: $p < 0.001$ (STATA reports 0.000). Since $p < 0.05$, we reject $H_0$.

This is perhaps the most commonly cited approach in applied research, though as we discussed in Chapter B.6, *p*-values are often misinterpreted. Remember that $p < 0.05$ simply means we have evidence against the null hypothesis; it does not tell us about effect size or practical importance.

### Why all three approaches reach the same conclusion

These three approaches are mathematically equivalent. They are different ways of asking the same question: Is our slope estimate far enough from zero (relative to its uncertainty) that we can rule out random chance as an explanation?

The confidence interval approach asks: Does the plausible range of values include zero?
The t-statistic approach asks: Is the estimate far from zero (in standard error units)?
The *p*-value approach asks: How unlikely is an estimate this extreme if the true value is zero?

All three lead to the same decision because they are based on the same underlying t-distribution. Use whichever approach feels most intuitive to you, but report the confidence interval because it provides the most information for your readers.

:::{figure} /_static/figures/B.09.06.1.png
---
align: center
---
:::

## Worked example: Nepal regression inference

Let us work through a complete example of statistical inference for regression using the Nepal child marriage data. This example demonstrates how to move from STATA output through the full interpretation {cite:p}`unicef2019mics`.

### The research question

Is age at first marriage associated with educational attainment among women in Nepal?

### The regression model

$$\text{edu}_i = \beta_0 + \beta_1 \times \text{marriage\_age}_i + \varepsilon_i$$

where edu is years of education (highest class attended) and marriage_age is age at first marriage.

### The hypotheses

$H_0: \beta_1 = 0$ (age at marriage has no relationship with education)
$H_a: \beta_1 \neq 0$ (age at marriage is related to education)

### The STATA output (abbreviated)

```
------------------------------------------------------------------------------
         edu |      Coef.   Robust
             |               Std. Err.      t    P>|t|     [95% Conf. Interval]
-------------+----------------------------------------------------------------
marriage_age |   .2482145   .0112473    22.07   0.000     .2261607    .2702683
       _cons |   3.824591   .2145037    17.83   0.000     3.404034    4.245148
------------------------------------------------------------------------------
Number of obs = 7,987
```

### Interpretation of statistical significance

**Point estimate**: The estimated slope is $b_1 = 0.248$, meaning that each additional year of delayed marriage is associated with approximately 0.25 additional years of education (about three months of additional schooling per year of delay).

**Standard error**: $\text{SE}(b_1) = 0.011$. This relatively small standard error (compared to the coefficient) indicates precise estimation.

**Test statistic**: $t = 0.248 / 0.011 = 22.07$. This t-statistic is very large, indicating that our slope estimate is more than 22 standard errors away from zero.

***p*-value**: $p < 0.001$. If the true relationship were zero, the probability of observing a slope as extreme as 0.248 (or more extreme) would be less than 0.1%. This provides overwhelming evidence against the null hypothesis.

**Confidence interval**: The 95% CI is [0.226, 0.270]. We are 95% confident that each year of delayed marriage is associated with between 0.23 and 0.27 additional years of education. The interval excludes zero, confirming our rejection of $H_0$.

**Decision**: We reject the null hypothesis. The evidence strongly supports the conclusion that age at first marriage and educational attainment are related in the population of Nepali women.

### Substantive interpretation

Having established statistical significance, we turn to substantive interpretation. The relationship is not only statistically significant -- it is also meaningful in practical terms. A difference of one-quarter year of education per year of marriage delay means that delaying marriage from age 15 to age 20 (a five-year delay) is associated with approximately 1.25 additional years of education -- more than one additional grade level. For policy purposes, this suggests that interventions to delay child marriage could have meaningful educational benefits.

However, we must be careful about causal interpretation. This regression shows association, not causation. Several factors complicate causal inference. First, **reverse causation** is plausible: education might lead to delayed marriage rather than (or in addition to) delayed marriage leading to more education. Girls who stay in school longer may marry later. Second, **omitted confounders** could drive both outcomes: family wealth, parental education, urban vs. rural residence, and cultural factors might influence both when girls marry and how much education they receive {cite:p}`smith2015essential`.

The regression evidence tells us that age at marriage and education are strongly associated in this population. Establishing whether this relationship is causal would require additional evidence from experimental or quasi-experimental research designs (topics we cover in Part A).

## Statistical significance vs. practical importance

One of the most common mistakes in interpreting regression results is equating statistical significance with practical importance. These are distinct concepts, and both matter for policy analysis.

### The large sample problem

With very large samples, even tiny effects can be statistically significant. Imagine a regression with one million observations that estimates $\beta_1 = 0.001$ with $\text{SE}(b_1) = 0.0003$. The t-statistic would be 0.001 / 0.0003 = 3.33, yielding $p < 0.001$ -- highly statistically significant. The 95% CI would be approximately [0.0004, 0.0016], which excludes zero.

We would reject $H_0$ and conclude that $X$ and $Y$ are related. But is an effect size of 0.001 large enough to matter? If $X$ is "years of education" and $Y$ is "annual income in thousands of dollars", an effect of 0.001 means that each additional year of education is associated with \$1 more per year -- clearly not a meaningful difference for policy purposes, despite being statistically significant.

### The small sample problem

Conversely, with small samples, important effects might not achieve statistical significance simply due to lack of power. Suppose a pilot job training program with $n = 30$ participants finds that program participation is associated with \$500 higher monthly earnings $(\beta_1 = 500)$, but the standard error is large $(\text{SE} = 300)$ due to the small sample. The t-statistic is 500 / 300 = 1.67, which yields $p \approx 0.10$ -- not statistically significant at the conventional 5% level.

We would fail to reject $H_0$. But an effect of \$500 per month (\$6,000 per year) is potentially very important from a policy perspective. The lack of statistical significance reflects the study's limited sample size and consequent lack of precision, not the absence of a meaningful effect.

### Evaluating practical importance

When assessing whether a regression coefficient is practically important for policy, consider several factors:

**Magnitude in meaningful units**: Translate the coefficient into units that policy makers and affected populations can understand. Instead of saying "$\beta_1 = 0.025$," say "a 10-percentage-point increase in vaccination coverage is associated with 2.5 fewer child deaths per 1,000 births."

**Context and baseline levels**: A small effect might be important if baseline levels are low or if many people are affected. Reducing unemployment by 0.1 percentage points might sound trivial, but in a country of 100 million workers, this represents 100,000 additional jobs.

**Cost-benefit considerations**: An effect is practically important if its benefits exceed its costs. A job training program that increases earnings by \$50 per month might be worthwhile if it costs \$100 to implement, but probably not if it costs \$10,000.

**Comparison with alternatives**: How does the estimated effect compare to what is achieved by other interventions or policies addressing the same problem? An intervention that reduces poverty by 2 percentage points might be important if existing programs achieve reductions of only 0.5 percentage points.

**Equity and distribution**: Sometimes effects that appear small on average matter greatly for specific vulnerable groups. An intervention with a modest average effect might have large effects for those most in need.

### The bottom line

Statistical significance tells you whether the evidence supports the existence of a relationship. Practical importance tells you whether the relationship matters for policy. Both are necessary. A coefficient that is statistically significant but practically trivial should not guide policy. A coefficient that is practically important but not statistically significant might warrant further research with larger samples.

Always report and interpret both aspects. Tell your readers not only that the relationship is statistically significant $(p < 0.05)$, but also what the magnitude means in concrete terms and whether that magnitude is large enough to inform decisions.

:::{admonition} Critical thinking: When is statistical significance enough?
:class: note

Consider a regression finding that increased government spending on public health is associated with longer life expectancy. The relationship is statistically significant $(p = 0.02)$ with an estimated effect of 0.01 years of life expectancy gained per \$100 increase in per capita health spending.

Is this finding important for policy? What additional information would you need to determine whether the estimated effect is large enough to justify increased health expenditures?
:::

## Testing the intercept (brief)

Everything we have discussed about hypothesis testing and confidence intervals applies equally to the intercept $\beta_0$. STATA automatically reports the t-statistic, *p*-value and confidence interval for the intercept in the row labeled `_cons`.

The null hypothesis for the intercept is:

$$H_0: \beta_0 = 0$$

This hypothesis asks whether the expected value of $Y$ equals zero when $X = 0$. In most applied research, however, testing whether $\beta_0 = 0$ is not particularly interesting. As we discussed in section 3, the intercept often has no meaningful interpretation -- especially when $X = 0$ is impossible or outside the range of the data.

There are two situations where the intercept test might matter:

**Binary independent variables**: When $X$ is a binary variable coded 0 and 1, the intercept equals the mean of $Y$ for the reference group (the group where $X = 0$). Testing $H_0: \beta_0 = 0$ asks whether the reference group mean equals zero, which might be a meaningful question depending on the context.

**Theoretical predictions**: Occasionally, theory predicts a specific intercept value. For example, some economic models predict that a relationship should pass through the origin $(\beta_0 = 0)$. Testing this prediction requires examining the intercept.

In most policy applications, however, you can safely ignore the intercept test and focus your interpretation on the slope coefficient, which captures the relationship of interest between $X$ and $Y$.

