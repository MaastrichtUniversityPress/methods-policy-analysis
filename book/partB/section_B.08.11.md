# The *p*-value concept

In the previous section, we developed visual intuition for hypothesis testing by examining how observed differences compare to what we would expect under the null hypothesis. We saw that the test statistic measures how far our observed result is from the null expectation, measured in standard error units. We also saw shaded regions representing "extreme" outcomes that would lead us to reject $H_0$. Now we need to formalize this intuition with a precise numerical measure: the ***p*-value**.

The *p*-value is perhaps the most widely reported -- and most widely misunderstood -- concept in statistical inference. Understanding what *p*-values mean and what they do not mean is essential for anyone conducting or interpreting quantitative policy analysis.

## Definition

Let's return to the Remdesivir trial {cite:p}`beigel2020remdesivir`. The researchers observed that patients receiving Remdesivir recovered in an average of 10 days, compared to 15 days for the placebo group. The study reported $p < 0.001$. What does this mean?

The ***p*-value** answers a specific question: **If the null hypothesis were true, what is the probability of observing data this extreme (or more extreme) purely by chance?**

More formally, the *p*-value is the probability of obtaining a test statistic as extreme as (or more extreme than) what we actually observed, assuming $H_0$ is true {cite:p}`caffo2015statistical`.

For the Remdesivir trial:
- $H_0$: The drug has no effect (recovery rates are equal)
- Observed: Five-day difference in recovery times
- $p < 0.001$ means: If Remdesivir truly had no effect, there is less than a 0.1% chance of observing a difference this large (or larger) just due to random sampling variation

We can think about this more concretely. Imagine we could run the Remdesivir trial 1,000 times in a hypothetical world where the drug actually has zero effect. The *p*-value tells us that in fewer than one of those 1,000 trials would we see a difference as large as five days purely by chance. This is strong evidence against $H_0$.

Compare this to a different scenario. Suppose researchers tested whether a new teaching method improved test scores, and they found a mean difference of two points with $p = 0.16$. This means: if the teaching method truly had no effect, we would expect to see a difference of two points or larger in about 16 out of 100 studies just due to random sampling variation. This is weak evidence against $H_0$.


:::{container} placeholder
**Figure** showing the distribution of a test statistic under $H_0$
:::


The figure above illustrates the *p*-value graphically. The entire curve represents all possible test statistics we might observe if $H_0$ were true. The shaded area represents the proportion of those possibilities that are as extreme as (or more extreme than) what we actually observed. A small *p*-value means our observed result falls in the tail of this distribution -- an unlikely outcome if $H_0$ is true.

## The three-step process for calculating *p*-values

{cite:t}`caffo2015statistical` outlines a systematic three-step process for determining *p*-values that clarifies what we're actually calculating:

**Step 1: Decide on a statistic that evaluates support for $H_0$ versus $H_a$**

We need a single number that summarizes the evidence in our data. For comparing means, this is typically the t-statistic:

**t = $\frac{\text{observed difference} - \text{null value}}{\text{standard error}}$**

For example, testing whether a poverty program reduces child malnutrition rates, we might use the t-statistic comparing mean malnutrition rates between treatment and control groups.

**Step 2: Determine the distribution of that statistic when $H_0$ is true**

This is called the **null distribution** -- the distribution of our test statistic in a hypothetical world where $H_0$ is actually true. For most means-based tests, this is the t-distribution with appropriate degrees of freedom.

Recall from Chapter B.5 that the t-distribution accounts for the additional uncertainty created by estimating the population standard deviation from our sample. The exact shape depends on the degrees of freedom ($\text{df} = n - 1$ for a single sample, or related formulas for comparing groups).

**Step 3: Calculate the probability of obtaining a statistic as extreme as (or more extreme than) what we observed**

This probability is the *p*-value. "As extreme or more extreme" means:
- For a **two-tailed test**: more extreme in either direction (larger positive or larger negative values)
- For a **one-tailed test**: more extreme only in the hypothesized direction

Statistical software performs this calculation automatically, but it's essentially asking: "What proportion of the null distribution lies beyond our observed test statistic?"

## A concrete example: education expenditure and learning outcomes

To make this process concrete, consider a policy example using data from the Living Standards Measurement Study (LSMS) in Nigeria. Suppose a researcher wants to test whether rural schools that receive additional government funding show higher student test scores than schools receiving standard funding.

**The data**: A sample of 85 rural schools, with 42 receiving supplemental funding and 43 receiving standard funding. Mean test scores are 64.3 (supplemental) versus 61.8 (standard), with a pooled standard deviation of 12.4.

**Step 1: Choose the test statistic**

We use the two-sample t-statistic for comparing independent groups:

**t = $\frac{(64.3 - 61.8) - 0}{\text{SE}_{\text{difference}}}$**

The standard error for the difference between two means is:

$$\text{SE} = 12.4 \times \sqrt{\frac{1}{42} + \frac{1}{43}} = 2.69$$

Therefore: **t = $\frac{2.5}{2.69}$ = 0.93**

**Step 2: Determine the null distribution**

Under $H_0$ (no funding effect), this t-statistic follows a t-distribution with $\text{df} = 42 + 43 - 2 = 83$ degrees of freedom.

**Step 3: Calculate the *p*-value**

For a two-tailed test (we care about differences in either direction), we need to find the probability of getting $t \geq 0.93$ or $t \leq -0.93$. Using statistical software or a t-table, we find $p \approx 0.36$.

**Interpretation**: If supplemental funding truly had no effect on test scores, there is about a 36% chance of observing a difference of 2.5 points (or larger) just due to random sampling variation. This is relatively high, suggesting our observed difference is reasonably consistent with the null hypothesis. We have weak evidence against $H_0$.

## What a *p*-value IS

It's crucial to understand exactly what information a *p*-value provides. A *p*-value is:

**A measure of compatibility between the observed data and the null hypothesis**. Small *p*-values indicate that the observed data would be unlikely if $H_0$ were true, suggesting the data and $H_0$ are incompatible. Large *p*-values indicate that the observed data are reasonably likely under $H_0$.

**A continuous measure of evidence against $H_0$**. We should not think of *p*-values as binary (significant/not significant) but as a continuum:
- $p = 0.001$: Very strong evidence against $H_0$
- $p = 0.01$: Strong evidence against $H_0$
- $p = 0.05$: Moderate evidence against $H_0$
- $p = 0.10$: Weak evidence against $H_0$
- $p = 0.30$: Very weak or no evidence against $H_0$
- $p = 0.70$: Data highly consistent with $H_0$

**The probability of obtaining data this extreme IF $H_0$ is true**. The *p*-value is calculated under the assumption that the null hypothesis is true. It tells us how "surprising" our data would be in that scenario.

Consider the Remdesivir example again. The reported $p < 0.001$ means: "In a world where Remdesivir has no effect, observing a difference in recovery times this large would be extraordinarily rare -- happening less than one time in a thousand trials." This is strong evidence that we are not, in fact, in such a world.

## What a *p*-value is NOT

The *p*-value is among the most misinterpreted concepts in statistics. Here are critical misconceptions to avoid:

**A *p*-value is NOT the probability that the null hypothesis is true**. This is perhaps the most common misinterpretation. The *p*-value is calculated *assuming* $H_0$ is true -- it cannot tell us the probability that $H_0$ is true. These are fundamentally different questions:
- What the *p*-value tells us: $P(\text{observing these data} \mid H_0 \text{ is true})$
- What people often think: $P(H_0 \text{ is true} \mid \text{observing these data})$

These are not the same, just as "the probability of rain given clouds" differs from "the probability of clouds given rain."

**A *p*-value is NOT the probability that the results are due to chance**. All results have some element of chance -- sampling variation always exists. The *p*-value specifically measures how likely our *particular* result would be under the null hypothesis, not the general role of chance.

**A *p*-value is NOT a measure of the size or importance of an effect**. A very small *p*-value does not necessarily mean a large or important effect. With a sufficiently large sample size, even tiny, trivial differences can produce very small *p*-values. For example:
- Study with $n = 100{,}000$ might find a 0.5-point difference in test scores with $p < 0.001$
- This is statistically significant (strong evidence the difference exists)
- But 0.5 points may be educationally meaningless

Conversely, an important effect might have a large *p*-value if the sample size is too small to detect it reliably.

**A *p*-value is NOT the probability of making a mistake by rejecting $H_0$**. The probability of falsely rejecting a true null hypothesis is $\alpha$ (the significance level we choose), not the *p*-value. The *p*-value helps us decide whether to reject, but $\alpha$ determines our error rate. We will explore this distinction more in the next section.

:::{admonition} Common misinterpretations to avoid
:class: warning

**Incorrect**: "The *p*-value of 0.03 means there is a 3% chance the null hypothesis is true."
**Correct**: "If the null hypothesis were true, there would be a 3% chance of observing data this extreme."

**Incorrect**: "The *p*-value of 0.04 means there is a 4% probability our results are just due to chance."
**Correct**: "If there were truly no effect, random sampling variation would produce results this extreme or more about 4% of the time."

**Incorrect**: "A *p*-value of 0.001 shows a large effect."
**Correct**: "A *p*-value of 0.001 shows strong evidence that some effect exists, but we must examine the effect size separately to determine if it is large or practically important."

**Incorrect**: "With $p = 0.06$, we have proven that the intervention doesn't work."
**Correct**: "With $p = 0.06$, we lack sufficient evidence to conclude the intervention works, but absence of evidence is not evidence of absence."
:::

## Interpreting small *p*-values

When we obtain a small *p*-value, we face an interpretive choice. {cite:t}`caffo2015statistical` outlines three possible explanations:

**Possibility 1: $H_0$ is true, and we observed a rare event**

Perhaps the null hypothesis is actually correct, but through bad luck we happened to get an unusual sample. This is like flipping a fair coin 10 times and getting nine heads -- unlikely but possible. With $\alpha = 0.05$, we accept that this will happen in about 5% of studies even when $H_0$ is true (Type I error).

**Possibility 2: $H_0$ is false**

The alternative hypothesis is true -- there really is an effect, and our data reflect that reality. This is the standard interpretation when we reject the null hypothesis.

**Possibility 3: The null model is incorrect**

Our statistical assumptions are violated, making the *p*-value unreliable. For example:
- Observations are not independent (clustered data, time series)
- The distribution is severely skewed, and sample size is small
- There are influential outliers affecting results
- The sampling method introduced bias

This third possibility is often overlooked but critical. A small *p*-value should prompt us to carefully verify our assumptions, not just automatically declare success. This is why checking assumptions (as discussed in section 24) is essential before trusting *p*-value results.

The standard practice is to interpret small *p*-values as evidence against $H_0$ (possibility 2), while acknowledging the small risk of a Type I error (possibility 1) and verifying that our statistical model is appropriate (possibility 3).

## The *p*-value controversy

Despite being nearly ubiquitous in published research, *p*-values are controversial. Statisticians and methodologists have raised serious concerns about their misuse and misinterpretation.

{cite:t}`goodman2008dirty` catalogs a "dirty dozen" of *p*-value misconceptions, many of which we've addressed in this section. He argues that widespread misunderstanding of *p*-values leads to flawed research conclusions and policy decisions.

{cite:t}`cohen1994earth` famously wrote "The Earth is Round $(p < .05)$," satirizing the practice of treating $p < 0.05$ as a magic threshold for "truth." He noted that many researchers confuse statistical significance with practical importance, mechanically applying the 0.05 cutoff without considering context or effect size.

More recently, journals and professional associations have issued statements about *p*-values. The American Statistical Association published guidance emphasizing that *p*-values do not measure the size of effects or the importance of results {cite:p}`wasserstein2016asa`. Some journals now discourage or prohibit the use of "statistically significant" language, encouraging researchers to report precise *p*-values and confidence intervals instead.

These debates are not merely academic. Misuse of *p*-values contributes to the replication crisis in science, where many published findings fail to replicate in subsequent studies. Understanding the limitations of *p*-values is part of being a responsible researcher and policy analyst.

For students interested in deeper engagement with these controversies and alternative approaches to statistical inference, see the recommended readings at the end of this chapter. We will also return to these issues in Chapter A.5 when we discuss questionable research practices like p-hacking, and in Part D when we discuss how to communicate statistical uncertainty to policymakers.

## Cross-connections

The *p*-value builds directly on concepts from earlier chapters:

**From Chapter B.7 (Sampling distributions)**: The entire logic of *p*-values depends on understanding sampling distributions. The *p*-value measures where our observed test statistic falls in the sampling distribution under $H_0$. Without the Central Limit Theorem and the concept of standard error, *p*-values would be meaningless.

**To the next section (Significance level $\alpha$)**: While the *p*-value measures evidence in our particular data, the significance level $\alpha$ represents our decision threshold chosen before seeing data. Understanding the relationship between $p$ and $\alpha$ is crucial for making principled decisions about hypothesis tests.

**To Chapter A.5 (Research ethics)**: The flexibility in data analysis -- which variables to test, which subgroups to analyze, when to stop collecting data -- creates opportunities for p-hacking, where researchers search for $p < 0.05$ by trying many analyses. Understanding what *p*-values actually measure helps us recognize and avoid these practices.

**To Part D (Policy applications)**: Communicating *p*-values to non-technical audiences is challenging. Policymakers often want yes-or-no answers, while *p*-values provide probabilistic evidence. We'll discuss strategies for translating *p*-values into policy-relevant language in chapters D.1 and D.2.

:::{tip} Key concepts
**Understanding *p*-values**:
- The *p*-value is $P(\text{observing data this extreme or more} \mid H_0 \text{ is true})$
- It is NOT $P(H_0 \text{ is true} \mid \text{observed data})$
- It measures evidence against $H_0$ on a continuous scale, not binary significance
- Small *p*-values indicate data unlikely under $H_0$; large *p*-values indicate data consistent with $H_0$
- *p*-values do not measure effect size or practical importance
- Three-step process: choose test statistic, determine null distribution, calculate tail probability
- Small *p*-values have three possible explanations: rare event, $H_0$ false, or model violations
- *p*-values are widely used but controversial; understanding limitations is essential
- Always verify assumptions before trusting *p*-value results
:::

