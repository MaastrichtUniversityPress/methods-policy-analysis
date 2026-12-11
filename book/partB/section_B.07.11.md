# Preview: from sampling distributions to inference

We have spent this chapter building a theoretical foundation: understanding how sample means vary, why they follow predictable patterns (the Law of Large Numbers and Central Limit Theorem), and what the sampling distribution tells us about the behavior of our estimates. This might seem abstract, but it leads to something profoundly practical -- the ability to make honest, quantified statements about populations based on a single sample.

This final section previews how sampling distributions enable statistical inference. In Chapters B.6 and B.7, we will explore confidence intervals and hypothesis testing in depth. Here, we simply connect the conceptual framework we have built to the tools you will use in policy research.

## The logical "flip"

Throughout this chapter, we have emphasized a key insight: if we were to draw many random samples of size $n$ from a population, the sample means would follow a predictable distribution. Specifically, approximately 95% of these sample means would fall within 1.96 standard errors of the true population mean $\mu$.

This is a statement about the behavior of many samples. But in practice, we only ever have one sample. How does knowledge about many hypothetical samples help us with the one sample we actually collected?

The answer lies in a subtle logical reversal. If 95% of sample means fall within 1.96 standard errors of $\mu$, then our particular sample mean is very likely (with 95% probability) to be one of those samples that landed within 1.96 standard errors of $\mu$. We can "flip" this statement: if our sample mean is within 1.96 SE of $\mu$, then $\mu$ must be within 1.96 SE of our sample mean {cite:p}`smith2015essential`.

:::{container} placeholder
**Figure**
:::

{cite:t}`smith2015essential` uses the analogy of horseshoe pitching: the population mean is like a fixed stake in the ground, and our confidence interval is like the horseshoe we toss. We don't know exactly where the stake is, but if our horseshoe lands close enough (within 1.96 SE), it's a "ringer" -- we've captured the true value. With 95% probability, our horseshoe encircles the stake.

This logical flip is the foundation of **confidence intervals**, which we explore in Chapter B.6. Instead of making a single point estimate ("the average household size is 5.2 people"), we acknowledge uncertainty and report an interval ("we are 95% confident the average household size is between 4.9 and 5.5 people").

## Confidence interval preview

A **confidence interval** provides a range of plausible values for a population parameter, constructed so that we can state a specific level of confidence that the interval contains the true parameter. The most common choice is a 95% confidence interval.

The formula for a 95% confidence interval for the population mean, based on what we learned in this chapter, is:

$$
\text{95% CI: } \bar{x} \pm t^* \times \frac{s}{\sqrt{n}}
$$

where:
- $\bar{x}$ is the sample mean (our point estimate)
- $t^*$ is the critical value from the t-distribution for 95% confidence
- $s$ is the sample standard deviation
- $n$ is the sample size
- $s/\sqrt{n}$ is the standard error of the mean

Notice how this formula brings together everything we have learned:
- The sample mean $\bar{x}$ is our best estimate of $\mu$ (unbiased estimator)
- The standard error $s/\sqrt{n}$ quantifies sampling variation (from the sampling distribution)
- The t-distribution accounts for uncertainty from estimating $\sigma$ with $s$
- The critical value $t^*$ determines how many standard errors we extend in each direction to achieve 95% confidence

### A simple example: household consumption in Tanzania

Consider a policy analyst examining household consumption expenditure using LSMS data from Tanzania. They draw a random sample of 45 rural households and calculate:

- Sample size: $n = 45$
- Sample mean monthly consumption: $\bar{x} = 385\text{'}000$ TZS
- Sample standard deviation: $s = 92\text{'}000$ TZS

To construct a 95% confidence interval, the analyst needs the $t$ critical value for $\text{df} = 45 - 1 = 44$ degrees of freedom, which is approximately $t^* = 2.02$.

First, calculate the standard error:

$$
SE = \frac{s}{\sqrt{n}} = \frac{92{,}000}{\sqrt{45}} = \frac{92{,}000}{6.71} \approx 13{,}710 \text{ TZS}
$$

Then construct the interval:

$$
385{,}000 \pm 2.02 \times 13{,}710 = 385{,}000 \pm 27{,}695
$$

The 95% confidence interval is approximately 357'000 to 413'000 TZS.

**Interpretation** (informal): "Based on this sample, we are 95% confident that the true average monthly consumption expenditure for rural Tanzanian households is between 357'000 and 413'000 Tanzanian shillings."

What does "95% confident" mean? It does not mean there is a 95% probability that $\mu$ is in this specific interval -- $\mu$ is either in the interval or it is not (we just don't know which). Rather, it means that if we repeated this sampling process many times, constructing a confidence interval from each sample using the same method, approximately 95% of those intervals would contain the true population mean. Our single interval is very likely to be one of the successful ones.

Chapter B.6 will explore confidence intervals in depth, including how to interpret them correctly, how to choose confidence levels, and how to construct intervals for different parameters and situations.

## Hypothesis testing preview

Another major application of sampling distributions is **hypothesis testing** -- a formal procedure for deciding whether sample data provide sufficient evidence to reject a claim about a population parameter.

The basic logic is this: suppose a policymaker claims that average household size in a region is 6.0 people. You collect sample data and find a sample mean of 5.2 people. Is this difference due to ordinary sampling variation, or is it evidence that the policymaker's claim is wrong?

Hypothesis testing uses the sampling distribution to answer this question. If the claim were true $(\mu = 6.0)$, the sampling distribution tells us how much sample means typically vary. We can calculate: if $\mu$ really were 6.0, how likely would we be to observe a sample mean as far from 6.0 as the 5.2 we actually got?

- If our sample mean is well within the expected range of sampling variation, we lack evidence to doubt the claim
- If our sample mean is far outside the expected range (say, more than 2 standard errors away), this is unlikely to happen by chance alone, and we have evidence against the claim

The key phrase is "unlikely to happen by chance alone." The sampling distribution provides the benchmark for "unlikely" -- if something would happen less than 5% of the time under the claimed parameter value, we might consider that sufficient evidence to reject the claim.

Chapters B.7 and beyond will develop hypothesis testing systematically, including the formal framework of null and alternative hypotheses, *p*-values, test statistics, and the logic of statistical significance. For now, the essential point is that hypothesis testing relies fundamentally on sampling distributions to assess whether observed data are consistent with a claimed parameter value.

## Why this matters for policy

Statistical inference is not an academic exercise. Nearly every policy decision relies on estimates derived from samples, and honest policymaking requires acknowledging the uncertainty in those estimates.

### Policy estimates always have uncertainty

Consider these examples from different policy domains and regions:

**Labor market policy in South Africa**: The Quarterly Labour Force Survey estimates that youth unemployment (ages 15–24) was 32.6% in the first quarter of 2023 {cite:p}`statssa2023qlfs`. This is a point estimate from a sample survey. The actual report includes: "95% confidence interval: 31.9% to 33.3%." This interval acknowledges sampling variation -- the true rate could plausibly be anywhere in this range. A youth employment program designed for a 32.6% unemployment rate should be robust to the possibility that the true rate is 33.3% or 31.9%.

**Education policy in Vietnam**: Researchers evaluating a school feeding program measured student attendance rates before and after the intervention. Their report stated: "Attendance increased by 4.2 percentage points (95% CI: 2.1 to 6.3)" {cite:p}`worldbank2018vietnam`. <!-- citation needed --> The confidence interval tells policymakers that the true impact is very likely positive (the entire interval is above zero) but could be as small as 2.1 points or as large as 6.3 points. This range matters for cost-benefit analysis.

**Health policy in Kenya**: LSMS data were used to estimate the percentage of households with access to improved sanitation facilities. Instead of reporting just "67% have access," the analysis reported: "67% (95% CI: 64%–70%)" {cite:p}`worldbank2016kenya`. This tells policymakers that if the national target is 75% coverage, the country is definitely not there yet, but it also means we cannot say with certainty whether current coverage is 64% or 70% -- both are plausible given the sample.

**Agricultural policy in Bangladesh**: An impact evaluation of an agricultural extension program found: "Rice yields increased by an average of 340 kg/hectare (95% CI: 180 to 500 kg/hectare)". <!-- citation needed, could be Anderson & Feder 2004 "Agricultural extension: Good intentions and hard realities", World Bank Research Observer 19(1):41-60 --> The wide confidence interval reflects both sampling variation and genuine variation across farmers. Policymakers scaling up the program should plan for the possibility that average gains might be closer to 180 kg/hectare rather than 340.

In each case, the confidence interval provides an honest assessment of what the data do and do not tell us. Reporting only the point estimate (32.6%, 4.2 percentage points, 67%, 340 kg/hectare) without acknowledging uncertainty would give policymakers false precision.

### Sampling distributions enable honest uncertainty quantification

The sampling distribution framework we built in this chapter is what makes these confidence intervals possible. Without the Law of Large Numbers, we could not know that larger samples reduce uncertainty. Without the Central Limit Theorem, we could not use the t-distribution to quantify uncertainty for non-normal data. Without the concept of standard error, we would have no principled way to measure sampling variation.

When you see a confidence interval in a policy report, poverty estimate, program evaluation, or labor market statistic, you are seeing the direct application of sampling distribution theory. The interval width reflects:
- Sample size (larger $n$ → narrower interval)
- Variability in the population (larger $s$ → wider interval)
- Confidence level (higher confidence → wider interval)

All of these relationships follow directly from the sampling distribution properties we explored in sections 9 and 10.

:::{admonition} Policy maker's perspective: interpreting estimates with confidence intervals
:class: tip

When reading policy research that reports confidence intervals, keep these principles in mind:

1. **The point estimate is not the whole story**: A report stating "poverty declined from 45% to 38%" sounds definitive, but if the confidence intervals are [43%–47%] and [36%–40%], there is uncertainty in both estimates.

2. **Overlapping intervals suggest uncertainty about differences**: If Program A shows 60% success (95% CI: 55%–65%) and Program B shows 58% success (95% CI: 53%–63%), the intervals overlap substantially. We cannot confidently say Program A is better, despite the higher point estimate.

3. **Wide intervals indicate high uncertainty**: An interval of [20–80] is not very informative, even though it may be statistically valid. It tells us the data are consistent with a wide range of values -- perhaps we need more data or a better research design.

4. **Narrow intervals reflect precision, not accuracy**: A very narrow interval (say, [49.8%–50.2%]) indicates low sampling variation, but this says nothing about bias. If the sample is not representative, even a precise estimate can be completely wrong.

5. **"Statistically significant" is not the same as "large enough to matter"**: If a program increases incomes by \$2 per month (95% CI: \$1–\$3), this effect is statistically significant (the interval excludes zero) but may be too small to justify the program cost.

:::

### Building toward Chapters B.8 and B.9

This chapter has laid the conceptual groundwork. You now understand:
- Why samples can inform us about populations (representativity, Law of Large Numbers)
- Why sample statistics vary from sample to sample (sampling variation)
- What the sampling distribution is and what properties it has (CLT, standard error)
- How the t-distribution refines inference for real-world situations (unknown $\sigma$)

In Chapter B.8, we will use these concepts to construct and interpret confidence intervals systematically. We will explore different confidence levels, intervals for proportions and other parameters, and how to communicate uncertainty clearly in policy writing.

In Chapter B.8 and beyond, we will develop hypothesis testing, learning how to evaluate claims about policy impacts, compare groups, and make decisions under uncertainty. The sampling distribution will remain central to all of these methods -- it is the thread connecting the entire inferential framework.

The transition from "we have one sample" to "we can make confident statements about the population" is not magic. It is mathematics, built on the elegant results we have explored in this chapter. With these tools, policy analysts can be both honest about uncertainty and confident in their conclusions.

