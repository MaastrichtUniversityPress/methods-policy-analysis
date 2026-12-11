# Statistical vs practical significance

A statistically significant result does not always represent a meaningful finding. This disconnect between statistical significance and real-world importance becomes increasingly problematic as sample sizes grow larger -- a particularly relevant issue in policy research, where administrative data and large-scale surveys are common {cite:p}`diez2019openintro`.

## The problem with large samples

Consider the mathematical relationship embedded in hypothesis testing. The test statistic for comparing means takes the form:

$$t = \frac{\text{difference in means}}{\text{standard error}}$$

The standard error decreases with sample size $(\text{SE} = s/\sqrt{n})$, which means that as $n$ grows larger, even tiny differences in means can produce large t-statistics and small *p*-values. As {cite:t}`diez2019openintro` explain, "when sample size large, point estimates more precise and any real difference easier to detect. Even very small difference likely detected with large enough sample" (p. 239).

The consequence is straightforward: researchers can "take such large samples that slightest difference detected. While still statistically significant, might not be practically significant" {cite:p}`diez2019openintro`. A study with 100'000 observations will detect differences that, while reliably different from zero, may be too small to matter in practice.

**Practical significance** refers to whether an effect is large enough to be meaningful in the real world, regardless of whether it achieves statistical significance. This is fundamentally a substantive question, not a statistical one, and requires domain expertise to answer.

## When statistical and practical significance diverge

The divergence between statistical and practical significance appears across policy domains:

**Education in sub-Saharan Africa**: A randomized evaluation of a teacher training program in Kenya enrolls 15'000 students across 200 schools. The intervention increases average test scores by 0.02 standard deviations $(p = 0.03)$. While statistically significant, education researchers typically consider effects below 0.1 standard deviations to be trivially small -- the program improved learning, but not enough to justify the costs of scaling it nationally.

**Public health in Southeast Asia**: A district-level immunization campaign in Indonesia surveys 50'000 households to measure coverage rates. The data show coverage increased from 87.2% to 87.6% $(p < 0.001)$. The 0.4 percentage point increase is statistically significant, but public health experts note that herd immunity thresholds and disease transmission dynamics are unlikely to change meaningfully with such a small shift.

**Microfinance in South Asia**: An impact evaluation of a microcredit program in Bangladesh follows 8'000 households over three years. Household income increases by an average of 120 taka per month (approximately 1.20 USD, $p = 0.008$). The effect is statistically significant and precisely estimated, but represents less than 1% of average household income -- too small to substantively affect poverty or wellbeing.

**Infrastructure in Latin America**: A road improvement project in rural Peru uses administrative data from 100'000 transactions to measure changes in market prices. Average prices decline by 0.3% following road completion $(p = 0.001)$. While prices definitively decreased, the magnitude is dwarfed by normal seasonal variation and unlikely to affect household purchasing decisions or vendor profits.

## An LSMS example: Household expenditure differences

The Living Standards Measurement Study (LSMS) datasets often contain thousands of households, making them susceptible to the statistical-practical significance gap. Consider a hypothetical analysis using LSMS data from Nigeria, comparing household food expenditure between two similar regions.

With a sample of 4'800 households (2'400 per region), an analyst finds that Region A spends an average of 24'350 naira per month on food, while Region B spends 24'120 naira -- a difference of 230 naira (approximately 0.50 USD). The *t*-test yields $p = 0.02$, leading to rejection of the null hypothesis of equal expenditure.

However, examining practical significance reveals a different picture:

- The difference represents less than 1% of average food expenditure
- The confidence interval is [50, 410] naira -- even the upper bound is small relative to total expenditure
- Monthly expenditure variation within each region (standard deviation ~3'500 naira) far exceeds the difference between regions
- Policy interventions targeting regional food security would need to address differences orders of magnitude larger to affect nutrition outcomes

**PLACEHOLDER: Figure showing two distributions of household food expenditure with highly overlapping histograms, annotated with means and the small difference between them. Caption: "While statistically distinguishable with $n=4\text{'}800$, the difference in mean food expenditure between regions is dwarfed by within-region variation and too small to inform policy decisions."**

The example illustrates a common pattern: large surveys provide statistical power to detect small differences, but researchers must assess whether those differences matter for the policy questions at hand.

## Implications for study design and planning

The distinction between statistical and practical significance has important implications for how we design research, particularly in resource-constrained settings where data collection is expensive.

### Defining the minimum detectable effect size

Before collecting data, researchers should consult with domain experts and policymakers to identify the **minimum detectable effect size (MDES)** -- the smallest difference that would be practically meaningful. As {cite:t}`diez2019openintro` recommend: "learn smallest meaningful difference from null" (p. 239). This threshold should be based on substantive knowledge, not statistical convenience.

For the teacher training example in Kenya, education specialists might determine that interventions are only worth scaling if they improve learning by at least 0.15 standard deviations -- a threshold informed by cost-effectiveness analyses, implementation capacity, and comparison with alternative programs. The study should then be designed with adequate power (typically 80% or 90%) to detect an effect of this magnitude.

### Avoiding unnecessarily large samples

Counterintuitively, there are situations where researchers should deliberately avoid very large samples. {cite:t}`diez2019openintro` note that a careful researcher "might advise against in some cases, especially sensitive research" (p. 239). The reasons include:

**Resource efficiency**: If a sample of 800 households provides adequate power to detect meaningful effects, collecting data from 8'000 households wastes resources that could be used for other research or programs.

**Ethical considerations**: Surveys and experiments impose burdens on participants. Collecting more data than needed violates the principle of minimizing research burden, particularly when working with vulnerable populations.

**Risk of misleading significance**: Very large samples increase the likelihood that researchers will detect trivially small effects, declare them "statistically significant," and overstate their importance. This can lead to poor policy decisions or wasted implementation resources.

The goal is adequacy, not excess: "want to focus on finding meaningful result. Don't want to spend lots of money finding results with no practical value" {cite:p}`diez2019openintro`.

## Best practices for reporting and interpretation

To avoid conflating statistical and practical significance, researchers should adopt comprehensive reporting practices:

**Report effect sizes with units and context**: Present the actual magnitude of the difference in meaningful units, not just whether it is "significant." Instead of "test scores significantly improved $(p = 0.02)$," report "test scores improved by 0.05 standard deviations (95% CI: 0.01 to 0.09), equivalent to approximately 2 additional questions correct on the 60-question exam."

**Present confidence intervals prominently**: CIs communicate both the magnitude of the effect and the uncertainty around it. A narrow confidence interval around a small effect makes the practical-statistical gap immediately visible.

**Include standardized effect sizes**: Metrics like Cohen's d (standardized mean difference) or percentage change allow comparison across studies and help readers assess magnitude. While we focus on interpretation rather than calculation, reporting these measures enables cumulative knowledge building.

**Discuss practical importance explicitly**: Address whether the observed effect, even if statistically significant, is large enough to matter. This requires engaging with domain knowledge: What do education experts say about effect sizes of this magnitude? What do economists say about income changes of this size?

**Avoid *p*-value-only reporting**: Reporting only "$p < 0.05$" or "not significant" discards most of the information in your analysis. Always report point estimates, confidence intervals, and effect sizes alongside *p*-values.

The bottom line is straightforward: **statistical significance tells us whether we have reliable evidence that an effect exists; practical significance tells us whether that effect is large enough to care about** {cite:p}`diez2019openintro`. Policy decisions require both pieces of information.

