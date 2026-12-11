# Avoiding common pitfalls

Statistical inference is powerful but easily misused. Even researchers who understand the mathematics can fall into interpretive traps that undermine their conclusions. This section catalogs the most common pitfalls in confidence interval construction and hypothesis testing, explains why they occur, and provides concrete guidance for avoiding them {cite:p}`goodman2008dirty,diez2019openintro`.

The stakes are high: misinterpreting statistical results can lead to flawed policy decisions, wasted resources, or incorrect program evaluations. A misunderstood *p*-value might lead a ministry to scale an ineffective intervention; a misinterpreted confidence interval could result in abandoning a promising program. Building statistical literacy requires not only knowing how to calculate correctly, but also understanding where interpretation commonly goes wrong.

## Pitfalls in interpreting confidence intervals

Confidence intervals are frequently misunderstood, even by experienced researchers {cite:p}`goodman2008dirty`. The correct frequentist interpretation -- "95% of such intervals would contain the true parameter" -- is conceptually subtle and easily confused with more intuitive (but incorrect) probability statements.

### Probability about the interval, not the parameter

**The error:** "There is a 95% probability that the population mean falls between 23.4 and 26.8."

**Why it's wrong:** The population mean is a fixed (though unknown) value, not a random variable. It either is or is not in the interval \[23.4, 26.8\] -- there is no probability involved. The interval is what varies across repeated samples, not the parameter.

**The correct interpretation:** "We are 95% confident that the population mean falls between 23.4 and 26.8, meaning that if we repeated this sampling procedure many times, approximately 95% of the resulting intervals would contain the true mean."

This distinction matters for policy. A health official who believes "there is a 95% probability the vaccination rate is between 82% and 88%" may make different decisions than one who understands this as "our procedure captures the true rate in 95% of applications, and this interval is one such application."

### The interval is not a range for individual observations

**The error:** "95% of households have food expenditure between 18,000 and 22,000 naira because that is the 95% confidence interval."

**Why it's wrong:** The confidence interval describes our uncertainty about the **population mean**, not the distribution of individual values. In a typical LSMS survey, household expenditure varies far more widely than the confidence interval for the mean suggests.

**The correct understanding:** With 2,000 observations, we might have $\bar{x} = 20{,}000$ naira with $\text{SE} = 500$, giving a 95% CI of [19,020, 20,980]. But individual household expenditure might range from 5,000 to 80,000 naira. The narrow confidence interval reflects precision in estimating the average, not the range of individual experiences.

This matters when communicating findings to policymakers. Saying "average expenditure is $20{,}000 \pm 1{,}000$ naira" correctly describes our uncertainty about the mean. It does not imply that most households spend close to 20,000 naira.

### Width and confidence are distinct

**The error:** "This confidence interval is wider, so we are less confident in the result."

**Why it's wrong:** The confidence level (e.g., 95%) is chosen by the researcher and remains constant. A wider interval reflects greater **uncertainty about the parameter value**, not less confidence in the procedure. We are still 95% confident; we simply have a less precise estimate.

**The correct understanding:** Interval width depends on sample size, variability, and chosen confidence level. Comparing a 95% CI [18, 22] with a 99% CI [17, 23] from the same data, the wider interval is not "less confident" -- it reflects the trade-off between precision and confidence level. Similarly, a small sample yields wider intervals than a large sample at the same confidence level.

For policy planning, this distinction clarifies that uncertainty has multiple dimensions: our confidence in the procedure (controlled by confidence level) and our precision about the quantity of interest (reflected in interval width).

### Non-overlapping intervals as an informal test

**The error:** "The confidence intervals don't overlap, which definitively proves the means are different."

**Why it's wrong:** Non-overlapping 95% confidence intervals provide strong but informal evidence of difference. The formal test is more powerful because it uses pooled information differently. Conversely, overlapping intervals do not rule out a significant difference.

**The correct understanding:** Non-overlapping intervals suggest $p < 0.05$ in most cases, but this is a rough guideline, not a formal equivalence. For a definitive answer, conduct a proper hypothesis test or construct a confidence interval for the **difference** in means.

Consider comparing malnutrition rates between two regions using LSMS data from Malawi. Region A has a 95% CI of [22%, 28%] for stunting prevalence; Region B has [29%, 35%]. The intervals barely overlap at their edges. A formal two-sample test accounts for the correlation between estimates and provides a precise *p*-value, which may differ from what the overlapping intervals suggest.

**PLACEHOLDER: Figure showing two confidence intervals with slight overlap at edges, and a third panel showing the confidence interval for the difference clearly excluding zero. Caption: "Non-overlapping confidence intervals provide informal evidence of difference, but the formal test on the difference provides the definitive answer."**

## Pitfalls in hypothesis testing

Hypothesis testing involves formal decision-making under uncertainty, which creates opportunities for misinterpretation. Language precision is particularly critical: small changes in wording can reverse the meaning.

### The *p*-value is not the probability that $H_0$ is true

**The error:** "$p = 0.03$ means there is a 3% probability that the null hypothesis is true."

**Why it's wrong:** This is perhaps the most common and consequential misinterpretation of *p*-values {cite:p}`goodman2008dirty`. The *p*-value is $P(\text{data or more extreme} \mid H_0 \text{ is true})$, not $P(H_0 \text{ is true} \mid \text{data})$. The null hypothesis is not a random variable with a probability; it is either true or false.

**The correct interpretation:** "If the null hypothesis were true, we would observe data this extreme (or more extreme) in about 3% of samples due to random variation. Because this is unlikely, we have evidence against $H_0$."

This matters when advising policymakers. Telling a minister "there is only a 3% chance the program had no effect" drastically overstates our certainty compared to the correct statement: "if the program truly had no effect, we would rarely see a difference this large -- so we have evidence it did have an effect, though we cannot be certain."

### Failing to reject is not accepting the null

**The error:** "$p = 0.12$ proves there is no difference between the groups."

**Why it's wrong:** Absence of evidence is not evidence of absence. Failing to reject $H_0$ means only that we lack sufficient evidence to conclude a difference exists -- not that we have proven no difference exists. This could reflect a true null effect, an underpowered study, or measurement noise.

**The correct interpretation:** "We do not have sufficient evidence to conclude the means differ $(p = 0.12)$. This could mean there is genuinely no difference, or that our sample size was too small to detect a real but modest difference."

Consider a program evaluation in Tanzania comparing school attendance between treatment and control villages ($n = 40$ villages total). Finding $p = 0.15$ does not prove the program was ineffective. With only 40 villages, the study may lack power to detect a meaningful but modest improvement. The proper conclusion is "evidence is insufficient," not "program failed."

### The arbitrary nature of $\alpha = 0.05$

**The error:** "$p = 0.049$ is significant and important; $p = 0.051$ is not significant and unimportant."

**Why it's wrong:** *p*-values are continuous measures of evidence, not binary significant/not-significant indicators. The threshold $\alpha = 0.05$ is conventional but arbitrary -- Ronald Fisher himself emphasized it as a rough guideline, not a bright line {cite:p}`goodman2008dirty`.

**The correct understanding:** Report the actual *p*-value and acknowledge that evidence exists on a continuum. A result with $p = 0.06$ provides nearly as much evidence against $H_0$ as $p = 0.04$, and context should determine whether this evidence is sufficient to act.

For policy decisions, this is liberating: a borderline *p*-value (e.g., $p = 0.08$) should not automatically kill a promising intervention. Consider the strength of evidence in combination with effect size, prior knowledge, implementation costs, and decision stakes.

### Statistical significance is not the same as importance

**The error:** "The result was highly significant $(p < 0.001)$, proving the intervention had a major impact."

**Why it's wrong:** As discussed in the previous section, *p*-values reflect both effect size and sample size. With very large samples, trivially small effects achieve "high" statistical significance. Conversely, with small samples, important effects may not reach significance.

**The correct understanding:** Statistical significance indicates we have reliable evidence an effect exists; effect size and confidence intervals indicate whether that effect is large enough to matter.

A large-scale survey in Kenya $(n = 15{,}000)$ might find that a hygiene promotion campaign reduced diarrhea incidence from 18.2% to 17.9% $(p = 0.002)$. Highly significant, yes -- but a 0.3 percentage point reduction may not justify the program cost or effort compared to alternative interventions.

## Pitfalls specific to *p*-values

Given their ubiquity and their propensity for misinterpretation, *p*-values deserve special attention {cite:p}`goodman2008dirty`.

### Smaller *p*-values do not mean larger effects

**The error:** "Study A found $p = 0.001$ while Study B found $p = 0.04$, so Study A's effect must be much larger."

**Why it's wrong:** The *p*-value conflates effect size with sample size (and other factors like variability). A small *p*-value can result from a tiny effect in a huge sample, while a larger *p*-value can result from a substantial effect in a small sample.

**The correct understanding:** Compare effect sizes directly (means, differences, standardized effects), not *p*-values. Use confidence intervals to assess magnitude.

Imagine two evaluations of cash transfer programs in different countries. Study A ($n = 8{,}000$ households, Indonesia) finds income increased by 120,000 rupiah per month $(p < 0.001)$. Study B ($n = 400$ households, Philippines) finds income increased by 2,400 pesos per month $(p = 0.03)$. Which program had a larger impact? You cannot tell from *p*-values alone -- you need to compare the actual economic magnitudes and account for different currencies and living costs.

### The *p*-value is not the probability of making a mistake

**The error:** "$p = 0.05$ means we have a 5% chance of being wrong if we reject $H_0$."

**Why it's wrong:** The *p*-value is the probability of observing data this extreme **if $H_0$ is true**. The probability of making a Type I error (rejecting a true $H_0$) is $\alpha$, which we control by choosing a significance level. The probability that our conclusion is wrong given the data (posterior probability) cannot be determined from the *p*-value alone.

**The correct understanding:** "We set $\alpha = 0.05$ to control Type I errors at 5%. Our *p*-value of 0.03 is less than this threshold, so we reject $H_0$, accepting a maximum 5% chance of Type I error."

This distinction becomes crucial when communicating with policymakers who want to know "how sure are you?" The honest answer involves both Type I error rates (controlled by $\alpha$) and the study's power (related to Type II errors), not just the *p*-value.

### Multiple comparisons inflate error rates

**The error:** "We tested 20 different outcomes and found one significant at $p = 0.04$, so that outcome definitely changed."

**Why it's wrong:** If you conduct 20 independent tests at $\alpha = 0.05$, you expect one false positive purely by chance even if all null hypotheses are true. Finding one "significant" result among many tests is therefore not surprising and may well be a false positive.

**The correct understanding:** When testing multiple hypotheses, adjust for multiple comparisons using methods like Bonferroni correction, or focus on pre-specified primary outcomes to avoid cherry-picking.

Consider an evaluation of a rural development program in Ethiopia examining 15 different outcome variables (income, assets, education, health, etc.). Finding that "participation significantly increased ownership of radios $(p = 0.03)$" out of 15 tests should be treated skeptically -- this could easily be a chance finding. Pre-registering a primary outcome (e.g., household income) or adjusting significance levels for multiple tests provides protection against false discoveries.

## Technical pitfalls in STATA

Beyond conceptual misunderstandings, practical analysis in STATA presents its own set of common errors that can invalidate results.

### Selecting the wrong *p*-value from STATA output

STATA's `ttest` command provides **three *p*-values**: one for a left-tailed test, one for a two-tailed test, and one for a right-tailed test. Using the wrong *p*-value is a common and serious error.

```stata
* Comparing food expenditure between rural and urban households
ttest food_exp, by(urban)
```

**Example output:**
```
        Mean      |   Std. err.   [95% conf. interval]
    ---------+----------------------------------------------------
    Rural    | 24,350      423.2     23,520    25,180
    Urban    | 26,890      511.8     25,886    27,894
    ---------+----------------------------------------------------
    diff     | -2,540      662.3    -3,839    -1,241
    ---------+----------------------------------------------------
         H₀: diff = 0                    Degrees of freedom = 1,248

    Ha: diff < 0        Ha: diff ≠ 0        Ha: diff > 0
    P(T < t) = 0.0001   P(|T| > |t|) = 0.0002   P(T > t) = 0.9999
```

**The error:** Using $P(T > t) = 0.9999$ when your alternative hypothesis is that urban expenditure exceeds rural expenditure, concluding "no significant difference."

**Why it's wrong:** If your hypothesis is $H_a$: urban > rural (or equivalently, diff > 0 where diff = urban - rural), you should use the right-tailed *p*-value. But STATA calculates diff = rural - urban by default (first group minus second), so diff < 0 here. The left-tailed *p*-value (0.0001) is what matters for concluding urban > rural.

**The correct approach:** Always check which group is subtracted from which, state your alternative hypothesis clearly, and select the matching *p*-value. For most policy questions, a two-tailed test is appropriate because you care about differences in either direction.

### Using the wrong test for the design

**The error:** Analyzing paired data as if observations were independent.

Consider a before-after evaluation of a nutrition intervention in Bangladesh where the same 300 households are measured at baseline and endline:

```stata
* WRONG: treating as independent samples
ttest nutrition_score, by(time_period)

* CORRECT: paired test on the same households
ttest nutrition_baseline == nutrition_endline
```

**Why it matters:** The independent test ignores the pairing and uses between-household variability, which is much larger than within-household changes. This wastes information and loses power. As we saw in earlier sections, analyzing paired data as independent can turn a significant finding into a non-significant one, or vice versa {cite:p}`caffo2015statistical`.

The correct approach depends entirely on the study design:
- **Same units measured twice**: paired test
- **Matched pairs** (twins, siblings, matched villages): paired test
- **Different units in each group**: independent samples test
- **Random assignment to treatment/control**: independent samples test

### Ignoring assumptions without checking

**The error:** Running `ttest` without examining whether the data meet the required assumptions.

```stata
* Don't do this
ttest household_income, by(treatment)
```

**The correct workflow:**

```stata
* Step 1: Examine distributions in both groups
histogram household_income if treatment == 0, name(g1)
histogram household_income if treatment == 1, name(g2)
graph combine g1 g2

* Step 2: Check for extreme outliers
summarize household_income, detail
bysort treatment: summarize household_income, detail

* Step 3: If heavily skewed or outliers present, consider alternatives
* Option A: Transform the data
generate ln_income = ln(household_income)
ttest ln_income, by(treatment)

* Option B: Use non-parametric test
ranksum household_income, by(treatment)

* Option C: For valid inference, use robust methods or trimmed means
```

Household income data from LSMS surveys are typically heavily right-skewed with extreme outliers (some households earn 50-100 times the median). Running a standard *t*-test without acknowledging this can give misleading results, particularly with small samples. Checking the distribution takes seconds and can prevent serious errors.

### Confusing statistical significance with practical importance

**The error (in practice):** Reporting only "$p < 0.05$" without examining the magnitude of the effect.

```stata
* Insufficient reporting
ttest test_score, by(treatment)
* Result: p = 0.02 → "Treatment significantly improved scores"
```

**The correct practice:**

```stata
* Report the full picture
ttest test_score, by(treatment)

* Note all of:
* 1. Means in each group (e.g., treatment 68.2, control 67.5)
* 2. Difference (0.7 points)
* 3. 95% CI for difference [0.1, 1.3]
* 4. *p*-value (0.02)
* 5. Context: "On a 100-point test, a 0.7 point improvement is
*    statistically significant but educationally trivial"
```

With LSMS sample sizes (often thousands of observations), nearly any difference will be statistically significant. The analyst's job is to determine whether it is meaningful.

### Misinterpreting non-significant results

**The error:** "$p = 0.18$, therefore the program had no effect and should be discontinued."

**Why it's wrong:** This commits the "absence of evidence = evidence of absence" fallacy. Non-significance could mean:
- The program truly had no effect ($H_0$ is true)
- The program had an effect, but the study was underpowered to detect it (Type II error)
- The program had heterogeneous effects that averaged to near zero
- Measurement error obscured a real effect

**The correct approach:** Report the confidence interval, discuss power, and acknowledge uncertainty:

```stata
ttest outcome, by(program)
```

Suppose we find: Control $\text{mean} = 45.2$, Treatment $\text{mean} = 47.8$, difference = 2.6, 95% CI = [-1.2, 6.4], $p = 0.18$.

**Appropriate interpretation:** "The point estimate suggests the program increased outcomes by 2.6 units, but the confidence interval includes both small negative effects and moderate positive effects. With only 120 observations, the study may have been underpowered to detect a real but modest program impact. Evidence is insufficient to draw firm conclusions."

This is far more honest and useful for policy than "$p > 0.05$, therefore program failed."

## A comprehensive pre-reporting checklist

Before reporting results from any hypothesis test or confidence interval, verify each of the following:

**Assumptions and validity:**
- [ ] Random sampling or random assignment verified (independence assumption)
- [ ] No clustering or repeated measures, OR appropriate methods used to account for them
- [ ] Sample size adequate ($n \geq 30$ for *t*-test, or distribution examined for normality with smaller $n$)
- [ ] Distributions examined visually (histograms) for severe skewness or outliers
- [ ] Appropriate test chosen for design (paired vs. independent; equal vs. unequal variances)

**Correct analysis:**
- [ ] Null and alternative hypotheses stated clearly before analysis
- [ ] Significance level ($\alpha$) chosen and justified
- [ ] Correct *p*-value selected from STATA output (matched to alternative hypothesis)
- [ ] Confidence intervals calculated and examined, not just *p*-values
- [ ] Multiple testing addressed if conducting multiple comparisons

**Interpretation and reporting:**
- [ ] Language precise: "reject $H_0$" or "fail to reject $H_0$," never "accept" or "prove"
- [ ] *p*-value interpreted correctly (probability of data given $H_0$, not probability of $H_0$)
- [ ] Effect size reported with units and context, not just significance
- [ ] Confidence intervals presented and interpreted correctly
- [ ] Practical significance discussed, not just statistical significance
- [ ] Limitations acknowledged (power, generalizability, causation)
- [ ] Alternative explanations considered (confounding, measurement error, chance)

**Communication:**
- [ ] Results explained in plain language accessible to non-statisticians
- [ ] Uncertainty communicated honestly and visibly
- [ ] Recommendations account for statistical uncertainty appropriately
- [ ] Distinction between statistical significance and policy importance made clear

This checklist serves as a final quality control before sharing results with colleagues, supervisors, or policymakers. Even experienced analysts benefit from systematic verification, particularly when working under time pressure or with unfamiliar data.

## When in doubt: three critical habits

Statistical inference is subtle, and memorizing every rule is less important than developing good habits that catch errors before they propagate.

**First, visualize everything.** Distributions, confidence intervals, group comparisons -- if you can plot it, you should. Visualization reveals outliers, skewness, assumption violations, and implausible results that summary statistics hide. A histogram takes seconds to generate and can prevent hours of wasted analysis on inappropriate methods.

**Second, interpret findings skeptically.** If a result seems too good to be true ($p = 0.0001$ from $n = 50$), too surprising (contradicts extensive prior evidence), or too convenient (exactly matches your hypothesis), investigate further. Check your code, verify the data, examine robustness to alternative specifications. Statistical packages do what you tell them to do, not what you meant to tell them to do.

**Third, focus on effect sizes and confidence intervals, not just *p*-values.** Ask "how large is the difference?" and "how precisely is it estimated?" before asking "is it significant?" This keeps attention on the substantive question and guards against the mechanical application of significance thresholds.

These habits will not prevent every error, but they create a disciplined approach to inference that makes serious mistakes less likely and easier to catch.

