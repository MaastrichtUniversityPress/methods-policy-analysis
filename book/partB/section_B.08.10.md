# Visual understanding

In the previous section, we formulated hypotheses for the Remdesivir trial: the null hypothesis ($H_0$) claimed that the drug and placebo have equal recovery rates, while the alternative hypothesis ($H_a$) suggested that Remdesivir produces higher recovery rates. But how do we actually evaluate these competing claims when we only have sample data? Before diving into the formal mathematics of *p*-values, we need to build visual intuition for what hypothesis testing does.

## Comparing distributions

Think back to the Remdesivir trial {cite:p}`beigel2020remdesivir`. Researchers randomly assigned COVID-19 patients to either receive Remdesivir (treatment group) or a placebo (control group). After treatment, they measured recovery times for both groups. The treatment group showed a mean recovery time of 10 days, while the control group averaged 15 days -- a difference of five days.

The fundamental question is: **if the null hypothesis were true and Remdesivir actually has no effect, how likely is it that we would observe a difference this large (or larger) just due to random chance?**

We can visualize this question by thinking about the distributions of recovery times in both groups. If we were to plot these distributions, we might see two bell-shaped curves -- one for the treatment group and one for the control group. The key insight is this: **if $H_0$ is true and there is genuinely no difference between Remdesivir and placebo, then the distribution of the control group should also apply to the treatment group.** Any observed difference between the groups would be purely due to sampling variability.

==PLACEHOLDER: FIGURE B.8.10.1 OVERLAPING DISTRIBUTIONS==
Placeholder for figure showing two overlapping normal distributions (treatment and control groups). The treatment distribution should be centered at a different location than the control distribution, with shaded regions showing the overlap and separation between distributions. The figure should visually convey the question: "How likely is this separation if the distributions are actually the same?"

Looking at Figure B.8.10.1, we can see the core visual logic of hypothesis testing. The two curves represent the distribution of outcomes we might expect in each group. The more separated these distributions are, the stronger the evidence that a real difference exists. As one researcher put it: "The further apart they are, the bigger the evidence for $H_a$".

But here's the critical thinking step: even if the null hypothesis is true and the populations are identical, we would rarely get exactly the same sample means due to sampling error. Some difference is expected. The question is whether the difference we observe is **large enough** to make us doubt the null hypothesis.

The shaded region in the figure represents something important that we'll formalize in the next section: it shows the likelihood of obtaining a treatment mean as extreme as observed (or more extreme) if there is truly no difference between treatment and control. This shaded area -- which quantifies how "surprising" our observed difference would be under $H_0$ -- will become what we call the ***p*-value**.

## Interpreting test statistics

To make the visual comparison more precise, researchers convert the observed difference into a standardized measure called a **test statistic**. Think of the test statistic as answering the question: "How many standard errors away from zero is our observed difference?"

Recall from Chapter B.5 that the standard error (SE) measures how much we expect sample means to vary from sample to sample due to random chance. By expressing our observed difference in units of standard errors, we create a common scale for comparison.

**Test statistic = $\frac{\text{observed difference} - \text{expected difference under H}_0}{\text{standard error}}$**

For the Remdesivir trial, this becomes:

**Test statistic = $\frac{(\bar{x}_{\text{treatment}} - \bar{x}_{\text{control}}) - 0}{\text{SE of difference}}$**

The "expected difference under $H_0$" is zero because the null hypothesis claims no effect. So we're measuring how far our observed difference is from zero, measured in standard error units.

Here's the intuitive interpretation:

- **Test statistic close to 0**: The observed difference is about what we'd expect from random sampling variation alone. This is **weak evidence against $H_0$**. We would fail to reject the null hypothesis.

- **Large test statistic** (far from 0): The observed difference is much larger than we'd expect from sampling variation alone. This is **strong evidence against $H_0$**. We would reject the null hypothesis.

:::{figure} /_static/figures/B.08.10.2.png
---
align: center
---
:::

But how large is "large enough"? The visual representation in Figure B.8.10.2 helps us see that test statistics follow a known distribution when the null hypothesis is true. Values close to zero are common; extreme values are rare. The question becomes: is our observed test statistic in the common region (suggesting $H_0$ might be true) or in the rare, extreme region (suggesting $H_0$ is unlikely to be true)?

This visual framework works whether we have a two-tailed or one-tailed test. Recall from section 9 that:

- **Two-tailed test**: We care about differences in either direction. We would reject $H_0$ for both very large positive and very large negative test statistics.
- **One-tailed test**: We care about difference in only one direction. We would reject $H_0$ only for large test statistics in the hypothesized direction.

==PLACEHOLDER: FIGURE B.8.10.3 REJECTION REGIONS==
Placeholder for multi-panel figure showing rejection regions for (a) two-tailed test with rejection regions in both tails, (b) one-tailed test (right tail) with rejection region only in right tail, and (c) one-tailed test (left tail) with rejection region only in left tail. Each panel should show the distribution of the test statistic under $H_0$ with shaded rejection regions.

Figure B.8.10.3 illustrates these different scenarios. The shaded regions represent values of the test statistic that are so extreme -- so unlikely under $H_0$ -- that we would reject the null hypothesis if our calculated test statistic falls in those regions. Notice that for a one-tailed test, we place the entire rejection region in one tail, making it "easier" to reject $H_0$ in the hypothesized direction but impossible to detect effects in the opposite direction.

For the Remdesivir trial, researchers hypothesized that the drug would improve outcomes (one-tailed right test). The calculated test statistic was very large and fell clearly in the rejection region, providing strong evidence against the null hypothesis. The visual representation makes this conclusion intuitive: the observed treatment effect was so far from what we'd expect by chance that it's implausible to attribute it to random sampling variation alone.

In the next section, we'll formalize this visual intuition by introducing the *p*-value -- a precise numerical measure of how extreme our observed result is under the null hypothesis. The shaded regions we've been discussing visually will become the *p*-value: the probability of obtaining a test statistic as extreme as (or more extreme than) what we observed, if $H_0$ were actually true.

:::{tip} Key concepts
**Visual intuition for hypothesis testing**:
- Hypothesis testing compares observed differences to what we'd expect by random chance
- Overlapping distributions show the logic: if $H_0$ true, how likely is our observed difference?
- Test statistics standardize differences in units of standard errors
- Test statistics close to 0 suggest results consistent with $H_0$ (weak evidence against)
- Large test statistics (far from 0) suggest results inconsistent with $H_0$ (strong evidence against)
- Rejection regions depend on whether we use one-tailed or two-tailed tests
- The shaded region representing "extreme" outcomes becomes the *p*-value in formal testing
:::

