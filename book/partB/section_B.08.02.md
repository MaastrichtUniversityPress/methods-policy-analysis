# Why point estimates are insufficient

## The setup: life satisfaction in Europe

Imagine you are advising the European Commission on well-being policy. The commission wants to understand the average life satisfaction across Europe to benchmark progress and identify where interventions might be needed. You have access to the Eurobarometer 2019 survey, which asked thousands of Europeans to rate their life satisfaction on a three-point scale {cite:p}`eurobarometer2019`.

Using STATA, you calculate the sample mean:

```stata
use eurobarometer2019, clear
summarize d70
ci means d70
```

The output shows:

```
Variable |  Obs      Mean   Std. err.    [95% conf. interval]
---------+----------------------------------------------------
    d70  | 27,480  1.931077  .0043067     1.922636   1.939518
```

The sample mean is $\bar{x} = 1.931$. This is your **point estimate** -- a single number that represents your best guess of the true population mean based on the available data. It is precise, easy to communicate, and appears authoritative.

But here is the problem: this number came from a sample of 27,480 Europeans, not from the entire European population. If you had drawn a different random sample of 27,480 people, you would have gotten a different sample mean. Perhaps 1.925, or 1.938, or 1.945. The true population mean $\mu$ -- the value you actually care about -- remains unknown. Your sample mean is almost certainly close to $\mu$, but it is very unlikely to be exactly equal to $\mu$.

**Table 2.1: Descriptive statistics for life satisfaction in Europe**

| Variable | Observations | Mean | Std. dev. | Min | Max |
|----------|--------------|------|-----------|-----|-----|
| d70 | 27,480 | 1.931077 | 0.7138754 | 1 | 3 |

*Source: Eurobarometer 2019*

The question becomes: how uncertain is this estimate? Is the true mean somewhere between 1.90 and 1.96? Or could it plausibly be as low as 1.85 or as high as 2.00? Without quantifying this uncertainty, the point estimate of 1.931 tells an incomplete story. It gives the illusion of precision without acknowledging the inevitable sampling variability.

This is not a problem unique to life satisfaction surveys. Every time we use sample data to estimate a population parameter, we face the same challenge: **a point estimate alone is insufficient because it does not convey how confident we should be in that estimate**.

## Policy examples requiring uncertainty quantification

Point estimates appear everywhere in policy analysis, and in nearly every case, decisions depend not just on the estimate itself but on how certain we are about it. Consider the following examples, all drawn from contexts where Living Standards Measurement Study (LSMS) data or similar household surveys inform policy decisions:

### Poverty rates and social protection

A government in Sub-Saharan Africa implements a new conditional cash transfer program and wants to know whether it reduced the poverty headcount rate. Using household consumption data from before and after the program, analysts calculate that the poverty rate declined from 42.3% to 39.7% -- a drop of 2.6 percentage points {cite:p}`worldbank2023lsms`.

But is this difference meaningful, or could it be due to sampling variability? If the true change is actually somewhere between -0.5% and +5.7%, the policy implications are dramatically different. A change near zero suggests the program failed; a change near 6% suggests substantial impact. The point estimate of 2.6% does not tell you which interpretation is correct.

### School enrollment and education policy

An education ministry in South Asia wants to expand primary school enrollment. Current survey data suggest that 87% of children aged 6-11 are enrolled in school {cite:p}`worldbank2023lsms`. The ministry sets a policy target of 95% enrollment.

But how confident should they be in that 87% figure? If the true enrollment rate could plausibly be anywhere from 84% to 90%, that affects how large the gap is and how much investment is needed to close it. A point estimate alone does not provide this information.

### Agricultural productivity and food security

A ministry of agriculture evaluates whether improved seed varieties increased maize yields. Farmers using the new seeds report an average yield of 2,350 kilograms per hectare, while those using traditional seeds report 2,120 kilograms per hectare -- a difference of 230 kg/ha.

Should the government invest in scaling up distribution of the improved seeds? The answer depends on whether that 230 kg/ha difference is real or could be explained by chance variation in the sample. If the true difference could plausibly be as low as 50 kg/ha or as high as 410 kg/ha, the cost-effectiveness of the intervention changes substantially.

### Vaccination coverage and public health

A health ministry uses household survey data to estimate that 68% of children aged 12-23 months have received all recommended vaccinations. Public health officials want to know whether this meets the World Health Organization benchmark of 70% coverage for herd immunity {cite:p}`who2023immunization`.

A point estimate of 68% appears to fall short of the 70% target. But if the true coverage rate could plausibly be anywhere from 65% to 71%, the policy conclusion changes. Are they close enough to the target that modest efforts will succeed, or is there a meaningful gap requiring substantial intervention?

### Household consumption and economic monitoring

A national statistical office reports that average monthly household consumption is 45,200 local currency units, based on a nationally representative survey of 8,000 households. The government uses this figure to index social benefits and adjust minimum wage policies.

But consumption is highly variable across households. How confident should policymakers be that the true population mean is close to 45,200? If it could plausibly range from 43,500 to 46,900, that uncertainty matters for fiscal planning and benefit adequacy.

## The common thread

In each of these cases, a point estimate provides useful information but is insufficient for decision-making. Policymakers need to know not just what the estimate is, but **how much uncertainty surrounds it**. They need to distinguish between:

- A precise estimate based on a large sample (high confidence, narrow range of plausibility)
- An imprecise estimate based on a small sample (low confidence, wide range of plausibility)
- A moderately precise estimate that still leaves key policy questions unresolved

This is where **confidence intervals** become essential. Rather than reporting only "the poverty rate is 39.7%," we can report "we are 95% confident that the poverty rate is between 37.2% and 42.2%." This more complete statement acknowledges uncertainty honestly and gives policymakers the information they need to assess risk and make informed decisions.

In the remainder of this chapter, we develop the logic and mechanics of confidence intervals, showing how to construct them, interpret them correctly, and use them to support policy decisions under uncertainty.

:::{figure} /_static/figures/B.08.02.1.png
---
align: center
---
:::


