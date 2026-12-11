# Checking assumptions

Statistical inference is built on a foundation of assumptions. When those assumptions hold, confidence intervals have the coverage we claim, *p*-values have the meaning we assign them, and our conclusions are trustworthy. When assumptions fail, our statistical tools can give misleading results -- sometimes dramatically so {cite:p}`diez2019openintro`. This section examines the key assumptions underlying *t*-tests and related methods, shows how to check them in practice, and explains what to do when they are violated.

## Understanding the three key assumptions

The *t*-test -- and by extension, confidence intervals based on the t-distribution -- relies on three primary assumptions {cite:p}`caffo2015statistical`. These assumptions vary in their importance and in the consequences of violation.

### Independence: the critical assumption

**Independence** is the most critical assumption. Observations must be independent of one another, meaning that knowing the value for one observation provides no information about the value for another. This requirement is typically met through one of two study designs:

- **Random sampling** from the population, where the sample represents less than 10% of the population size
- **Randomized experiments** where subjects are randomly assigned to treatment and control groups

Independence violations are particularly serious because they invalidate the entire inferential framework. Standard errors become incorrect, confidence intervals have wrong coverage rates, and *p*-values are meaningless. As {cite:t}`diez2019openintro` emphasize, "when conditions not met, tools unreliable and drawing conclusions treacherous" (p. 238).

**Common independence violations in policy research:**

1. **Clustered sampling:** Students nested within schools, households within villages, patients within health facilities
2. **Time series data:** Repeated measurements on the same units over time (e.g., monthly unemployment rates, annual GDP)
3. **Geographic clustering:** Neighboring regions may have correlated outcomes due to spillover effects
4. **Matched or paired designs:** When observations are intentionally linked (which requires paired analysis, not independent)

Consider a vaccination coverage survey in rural Tanzania. If researchers sample 30 villages and interview 20 households in each village, they have 600 observations -- but these are not 600 independent observations. Households within the same village likely have correlated vaccination rates due to shared health facilities, similar access barriers, and local health worker quality. Treating these as 600 independent observations would underestimate the true standard error, leading to artificially narrow confidence intervals and inflated Type I error rates.

### Normality: robust but not invincible

The second assumption is that the population distribution is **normally distributed** (or that the sampling distribution of the mean is approximately normal). Fortunately, this assumption is less critical than independence for two reasons:

1. **The Central Limit Theorem** (see Chapter B.5) ensures that the sampling distribution of the mean approaches normality as sample size increases, even when the population distribution is non-normal
2. The *t*-test is **robust** to moderate departures from normality, especially when the distribution is "roughly symmetric and mound shaped" {cite:p}`caffo2015statistical`

**When normality matters most:**
- Small sample sizes $(n < 30)$ where the CLT has not yet taken effect
- Highly skewed distributions, particularly with long tails in one direction
- Extreme outliers that dominate the calculation of the mean and standard deviation

**When the *t*-test may fail:**
- Heavily skewed data where the mean is not a meaningful measure of central tendency
- Distributions with extreme outliers that violate the assumption of bounded variance
- Highly discrete data with few possible values (e.g., survey responses on a 1-3 scale)

As {cite:t}`caffo2015statistical` note, "it works well whenever distribution is roughly symmetric and mound shaped" (p. 76), but for skewed distributions, "it doesn't make sense to center interval at mean" (p. 76).

### Equal variances: easily addressed

The third assumption applies only when using the **pooled *t*-test** for comparing two groups: the two populations should have equal variances $(\sigma_1^2 = \sigma_2^2)$. However, this assumption is easily addressed by using **Welch's *t*-test**, which does not assume equal variances. As {cite:t}`caffo2015statistical` recommend, "when in doubt, just assume unequal variances" (p. 75). The Welch approach is more robust, has minimal power cost when variances are actually equal, and provides substantial protection when they differ.

In practice, **always use the unequal variance option** unless you have strong theoretical reasons to assume equal variances. In STATA, this means including the `unequal` option in your `ttest` command.

## Checking assumptions in STATA: a practical workflow

Before running any hypothesis test, you should systematically verify that the assumptions hold for your data. This section demonstrates a comprehensive diagnostic workflow using LSMS household consumption data from Nigeria.

### Example: household food expenditure in Nigeria

Suppose we want to estimate mean monthly food expenditure for rural households in Nigeria using LSMS data, and test whether it differs from an hypothesized policy benchmark of 25,000 Naira. Before proceeding with the *t*-test, we must check our assumptions.

```stata
* Load LSMS Nigeria household data
use "nigeria_lsms_household.dta", clear

* Keep only rural households for this analysis
keep if rural == 1

* Focus on monthly food expenditure variable
describe food_exp
summarize food_exp
```

### Step 1: Check independence

Independence must be verified through study design, not statistical tests. Ask yourself:

1. **Was this a random sample?** Check survey documentation for sampling methodology
2. **Is the sample size less than 10% of the population?** For most national surveys, yes
3. **Are there clustering or matching structures?** The LSMS uses multi-stage cluster sampling (enumeration areas within states), which **violates simple independence**

```stata
* Check the sampling structure
tab state                      // How many states?
tab ea                         // How many enumeration areas (clusters)?
bysort ea: gen hh_per_ea = _N // Households per enumeration area
summarize hh_per_ea

* If clustered sampling structure exists, you need survey-adjusted methods
* Standard *t*-test assumes simple random sampling
```

**Critical insight:** If your data come from cluster sampling (as most LSMS surveys do), standard *t*-tests will give **incorrect standard errors**. You have three options:

1. Use survey-adjusted commands (`svy:` prefix in STATA) that account for clustering
2. Aggregate to the cluster level and analyze cluster means
3. Use multilevel/hierarchical models that explicitly model the clustering structure

For this pedagogical example, we'll proceed as if we had a simple random sample, but in practice, LSMS data requires survey-adjusted methods.

### Step 2: Check normality visually

Start with visual inspection, which is often more informative than formal tests.

```stata
* Histogram with normal overlay
histogram food_exp, normal ///
    title("Distribution of Monthly Food Expenditure") ///
    xtitle("Food Expenditure (Naira)") ///
    ytitle("Density") ///
    note("Rural households, Nigeria LSMS")

* Save for report
graph export "hist_food_exp.png", replace

* Kernel density plot
kdensity food_exp, normal ///
    title("Kernel Density: Food Expenditure") ///
    legend(label(1 "Observed") label(2 "Normal"))
graph export "kde_food_exp.png", replace

* Normal probability plot (Q-Q plot)
qnorm food_exp, ///
    title("Normal Q-Q Plot: Food Expenditure") ///
    ylabel(, angle(horizontal))
graph export "qqplot_food_exp.png", replace
```

**Interpreting the visual checks:**

- **Histogram:** Should be roughly bell-shaped and symmetric. Strong skewness (long right tail common for expenditure data) suggests departure from normality
- **Q-Q plot:** Points should fall close to the 45-degree reference line. Systematic departures indicate non-normality:
  - S-shaped curve → heavy tails
  - Points above line on right → right skew
  - Points below line on left → left skew

[**FIGURE PLACEHOLDER:** Three-panel figure showing (A) histogram of food expenditure with normal overlay showing right skew, (B) kernel density plot comparing observed distribution to normal, (C) Q-Q plot showing departure from normality in the right tail]

### Step 3: Check normality with formal tests

While visual inspection is primary, formal tests can quantify departures from normality. STATA offers several options:

```stata
* Shapiro-Wilk test (best for n < 2000)
swilk food_exp

* Shapiro-Francia test (better for large samples)
sfrancia food_exp

* Skewness and kurtosis test
sktest food_exp
```

**Interpreting normality tests:**

- **Null hypothesis ($H_0$):** Data come from normal distribution
- ***p*-value $< 0.05$:** Reject $H_0$, evidence of non-normality
- ***p*-value $\geq 0.05$:** Fail to reject $H_0$, consistent with normality

**Important caveat:** With large samples, even trivial departures from normality will be "statistically significant." The Shapiro-Wilk test becomes overly sensitive with $n > 1000$ {cite:p}`shapiro1965analysis`. Therefore, **prioritize visual inspection and theoretical considerations** over mechanical reliance on *p*-values.

Example output interpretation:
```
. swilk food_exp

Shapiro-Wilk W test for normal data

    Variable |    Obs       W           V         z       Prob>z
-------------+--------------------------------------------------
    food_exp |   1247    0.89432     78.456    10.234   0.0000

* Interpretation: p < 0.0001 indicates strong evidence against normality.
* BUT check visual plots: if roughly symmetric with some skewness and
* n > 30, *t*-test may still be robust. Consider transformation.
```

### Step 4: Check for extreme outliers

Outliers can distort means and standard deviations, violating the assumption that the variance is finite and bounded.

```stata
* Identify potential outliers
summarize food_exp, detail

* Calculate outlier thresholds (1.5 × IQR rule)
quietly summarize food_exp, detail
scalar q1 = r(p25)
scalar q3 = r(p75)
scalar iqr = q3 - q1
scalar lower_fence = q1 - 1.5*iqr
scalar upper_fence = q3 + 1.5*iqr

display "Lower fence: " lower_fence
display "Upper fence: " upper_fence

* Count outliers
count if food_exp < lower_fence
count if food_exp > upper_fence

* Identify extreme outliers (3 × IQR)
scalar lower_extreme = q1 - 3*iqr
scalar upper_extreme = q3 + 3*iqr
count if food_exp < lower_extreme
count if food_exp > upper_extreme

* Boxplot visualization
graph box food_exp, ///
    title("Boxplot: Food Expenditure") ///
    note("Outliers shown as dots beyond whiskers")
graph export "boxplot_food_exp.png", replace
```

**What to do about outliers:**

1. **Investigate:** Are these data entry errors, or genuine extreme values? Check source documentation
2. **If errors:** Correct or exclude with justification
3. **If genuine:** Consider robust methods (median-based tests, trimmed means) or transformations
4. **Report:** Always report the number and treatment of outliers

### Step 5: For two-sample tests, check both groups

When comparing two groups, check assumptions **separately for each group**.

```stata
* Example: Compare food expenditure between male- and female-headed households

* Check normality in each group
histogram food_exp if female_head == 0, normal ///
    name(hist_male, replace) ///
    title("Male-Headed Households")

histogram food_exp if female_head == 1, normal ///
    name(hist_female, replace) ///
    title("Female-Headed Households")

graph combine hist_male hist_female, ///
    title("Food Expenditure by Household Head Gender")
graph export "comparison_histograms.png", replace

* Formal tests by group
bysort female_head: swilk food_exp
bysort female_head: summarize food_exp, detail
```

### Step 6: Check equal variances (for pooled *t*-test)

If you plan to use a pooled *t*-test, verify that the variances are similar across groups.

```stata
* Visual comparison: side-by-side boxplots
graph box food_exp, over(female_head) ///
    title("Food Expenditure by Household Head Gender") ///
    ytitle("Food Expenditure (Naira)") ///
    legend(label(1 "Male-Headed") label(2 "Female-Headed"))
graph export "boxplot_by_gender.png", replace

* Formal test: Levene's test for equality of variances
robvar food_exp, by(female_head)

* Variance ratio heuristic
quietly summarize food_exp if female_head == 0
scalar var_male = r(Var)
quietly summarize food_exp if female_head == 1
scalar var_female = r(Var)
scalar var_ratio = var_male / var_female
display "Variance ratio (male/female): " var_ratio
```

**Interpreting equal variance tests:**

- **Levene's test $H_0$:** Variances are equal
- ***p*-value $< 0.05$:** Reject $H_0$, evidence of unequal variances → use Welch's *t*-test
- **Variance ratio:** If ratio > 2 or < 0.5, consider using unequal variance approach
- **Best practice:** Default to `unequal` option unless strong evidence for equal variances

## What to do when assumptions fail

{cite:t}`diez2019openintro` state the problem clearly: "Statistical tools rely on conditions. When conditions not met, tools unreliable and drawing conclusions treacherous" (p. 238). When assumption checks reveal violations, you have three principled options -- never simply ignore the problem.

### Option 1: Learn and apply appropriate alternative methods

This is the best approach when feasible. Different violations require different solutions.

#### When independence fails

**Problem:** Clustered data (households within villages, students within schools, repeated measures over time)

**Solutions:**
- **Survey-adjusted methods:** Use `svy:` commands in STATA that account for clustering and sampling weights
- **Cluster-level analysis:** Aggregate to cluster level and analyze cluster means
- **Multilevel models:** Explicitly model hierarchical structure (requires additional training)
- **Time series methods:** For temporal dependence, use appropriate time series techniques

Example with clustered LSMS data:
```stata
* Declare survey design
svyset ea [pweight=hh_weight], strata(state)

* Survey-adjusted mean and confidence interval
svy: mean food_exp

* Survey-adjusted *t*-test (comparison)
svy: mean food_exp, over(female_head)
test _b[female_head:0] = _b[female_head:1]
```

#### When normality fails

**Problem:** Highly skewed data, extreme outliers, small sample with non-normal distribution

**Solutions ranked by preference:**

1. **Transformation:** Log, square root, or Box-Cox transformation to achieve approximate normality
2. **Non-parametric tests:** Mann-Whitney U (Wilcoxon rank-sum) for two groups, sign test or Wilcoxon signed-rank for paired data
3. **Median-based inference:** Bootstrap confidence intervals for the median
4. **Robust regression:** Methods less sensitive to outliers (see advanced texts)

Example with right-skewed expenditure data:
```stata
* Check original distribution
histogram food_exp, normal name(original, replace)

* Natural log transformation
gen ln_food_exp = ln(food_exp)
histogram ln_food_exp, normal name(transformed, replace)

* Compare
graph combine original transformed, ///
    title("Original vs Log-Transformed Distribution")

* Check normality of transformed variable
swilk ln_food_exp

* If acceptable, proceed with *t*-test on transformed scale
ci means ln_food_exp
ttest ln_food_exp == ln(25000)

* Non-parametric alternative: sign test for median
signtest food_exp = 25000

* Non-parametric alternative for two groups
ranksum food_exp, by(female_head)
```

**Important:** When you transform data, remember that your inference applies to the **transformed scale**. A confidence interval for mean log(expenditure) is not the same as an interval for mean expenditure. You can exponentiate the interval bounds, but the interpretation changes (geometric mean rather than arithmetic mean).

#### When variances are unequal

**Problem:** Two groups have substantially different variances (variance ratio > 2)

**Solution:** Use Welch's *t*-test, which adjusts the degrees of freedom

```stata
* Always include the 'unequal' option
ttest food_exp, by(female_head) unequal
```

This is the easiest assumption violation to address, and {cite:t}`caffo2015statistical` recommend making Welch's test the default approach.

### Option 2: Consult a statistician

This is a practical and appropriate response when:
- The violation is complex (e.g., both clustering and heavy skewness)
- You lack training in the necessary alternative methods
- The stakes are high (major policy decision, publication in top journal)
- You have access to statistical consulting services

Many universities offer free or subsidized statistical consulting for students and researchers. International organizations (World Bank, UN agencies) typically have in-house methodologists. Private statistical consultants are also available.

**What to bring to a consultation:**
1. Clear research question and hypotheses
2. Description of data source and sampling design
3. Results from assumption checking (diagnostic plots, test results)
4. Draft analysis code
5. Deadlines and constraints

### Option 3: Accept limitations and report transparently

Sometimes, the ideal method is not feasible -- you lack the data, time, or expertise to implement complex alternatives. In such cases:

1. **Acknowledge the violation explicitly:** "Visual inspection suggests right-skewed distribution (see Figure X), which may affect the accuracy of confidence intervals"
2. **Report what you did:** "Given the sample size $(n = 847)$ and moderate skewness, we proceeded with *t*-tests while acknowledging this limitation"
3. **Interpret cautiously:** "Results should be interpreted with caution given potential violations of normality"
4. **Conduct sensitivity analysis:** Check if conclusions change with alternative approaches (e.g., compare parametric and non-parametric results)

Example:
```stata
* Report both parametric and non-parametric results
display "Parametric *t*-test:"
ttest food_exp, by(female_head) unequal

display "Non-parametric alternative (Mann-Whitney U):"
ranksum food_exp, by(female_head)

* If conclusions agree, more confidence in results
* If conclusions differ, the assumption violation matters
```

**What you must NEVER do:** Ignore assumption violations without acknowledgment. As {cite:t}`diez2019openintro` warn, this "effectively invalidates analysis and may discredit findings" (p. 239).

## Special case: when no method can help

{cite:t}`diez2019openintro` issue a stark warning: "May be no inference tools helpful for data with unknown biases, such as convenience samples" (p. 239). Some data problems cannot be fixed with statistical techniques:

### Systematic bias from non-random sampling

If your sample is systematically unrepresentative (convenience sample, self-selection, non-response bias), **no statistical method can rescue valid inference**. Common examples in policy research:

- **Vaccination coverage from clinic records only:** Misses children who never visit clinics (likely the least vaccinated)
- **Agricultural yields from farmers who voluntarily report:** Self-selection bias -- successful farmers more likely to participate
- **Program evaluation with non-random assignment and systematic differences:** No amount of statistical adjustment fully corrects for unmeasured confounders

In these situations:
1. **Acknowledge the limitation prominently:** Make clear that results may not generalize to the population of interest
2. **Describe the sample you actually have:** "Results apply to farmers who participated in the survey, who may differ from non-participants"
3. **Consider whether inference is appropriate at all:** Sometimes, descriptive statistics for the specific sample are all you can honestly claim
4. **Design better data collection:** If possible, invest in proper random sampling for future work

### Sample size cannot compensate

A crucial insight: **Increasing sample size does not fix systematic bias**. A convenience sample of 10,000 is no more representative than one of 100 -- both fail the independence assumption in the same way. Larger $n$ will give you narrower confidence intervals, but those intervals are narrower around the **wrong target** (biased estimate rather than true population parameter).

## Verification checklist

Before conducting any *t*-test or constructing confidence intervals, verify each of the following:

**Independence:**
- [ ] Random sampling from population OR randomized experiment
- [ ] Sample size < 10% of population (if sampling without replacement)
- [ ] No clustering structure (or accounted for with appropriate methods)
- [ ] No repeated measures on same subjects (or analyzed as paired data)
- [ ] No geographic or temporal dependence (or addressed with spatial/time series methods)

**Normality:**
- [ ] Visual inspection (histogram, Q-Q plot) shows roughly symmetric, mound-shaped distribution
- [ ] If $n \geq 30$: *t*-test likely robust even if some skewness
- [ ] If $n < 30$: Check normality carefully; consider non-parametric alternatives if violated
- [ ] Extreme outliers identified and addressed
- [ ] Formal tests (if used) interpreted in context of sample size and visual checks

**Equal variances (for pooled *t*-test only):**
- [ ] Visual comparison (boxplots) suggests similar spread
- [ ] Variance ratio within acceptable range (0.5 to 2)
- [ ] If in doubt, use `unequal` option (Welch's *t*-test)

**For two-group comparisons:**
- [ ] Check all assumptions **in both groups separately**
- [ ] Verify adequate sample size in both groups
- [ ] Ensure groups defined clearly and measured consistently

**General:**
- [ ] No obvious data entry errors or impossible values
- [ ] Missing data pattern examined (missing completely at random?)
- [ ] Outliers investigated and decision made about treatment

## Example: complete diagnostic workflow

Let's walk through a complete example using LSMS data from Tanzania to compare household consumption expenditure between households with access to improved water sources versus those without.

```stata
* Load Tanzania LSMS data
use "tanzania_lsms_household.dta", clear

* Define our comparison groups
* improved_water: 1 = improved source, 0 = unimproved source
tab improved_water

* Outcome: total monthly consumption expenditure per capita
describe consumption_pc

* Research question: Does household consumption differ by water access?
* H₀: Mean consumption is equal across water access groups
* Hₐ: Mean consumption differs across water access groups (two-tailed)

*=========================
* STEP 1: Check independence
*=========================
* LSMS Tanzania uses multi-stage cluster sampling
* Clustering structure: households within enumeration areas within districts

tab district                    // 26 districts
tab ea                          // 408 enumeration areas
bysort ea: gen n_hh = _N       // Households per EA
summ n_hh
* Mean ~12 households per EA -- clustering structure present

* ISSUE: Standard *t*-test assumes simple random sample, but we have clustering
* For this example, we'll proceed with standard *t*-test for pedagogical purposes
* BUT note that survey-adjusted methods (svyset) would be appropriate

*=========================
* STEP 2: Check sample sizes
*=========================
tab improved_water
* Improved: 1,834 households
* Unimproved: 623 households
* Both n > 30, so CLT should apply unless severe non-normality

*=========================
* STEP 3: Check normality visually (both groups)
*=========================
* Histogram for improved water households
histogram consumption_pc if improved_water == 1, normal ///
    title("Households with Improved Water") ///
    xtitle("Per Capita Consumption (TZS)") ///
    name(hist_improved, replace) ///
    note("n = 1,834")

* Histogram for unimproved water households
histogram consumption_pc if improved_water == 0, normal ///
    title("Households with Unimproved Water") ///
    xtitle("Per Capita Consumption (TZS)") ///
    name(hist_unimproved, replace) ///
    note("n = 623")

graph combine hist_improved hist_unimproved, ///
    title("Distribution of Per Capita Consumption by Water Access") ///
    note("Tanzania LSMS")
graph export "consumption_by_water_histograms.png", replace

* Q-Q plots for both groups
qnorm consumption_pc if improved_water == 1, ///
    title("Q-Q Plot: Improved Water") ///
    name(qq_improved, replace)

qnorm consumption_pc if improved_water == 0, ///
    title("Q-Q Plot: Unimproved Water") ///
    name(qq_unimproved, replace)

graph combine qq_improved qq_unimproved
graph export "consumption_by_water_qqplots.png", replace

*=========================
* STEP 4: Summary statistics and outlier check
*=========================
bysort improved_water: summarize consumption_pc, detail

* Check for extreme outliers in each group
* Using 1.5 × IQR rule
by improved_water: egen q25 = pctile(consumption_pc), p(25)
by improved_water: egen q75 = pctile(consumption_pc), p(75)
gen iqr = q75 - q25
gen upper_fence = q75 + 1.5*iqr
gen lower_fence = q25 - 1.5*iqr

* Count outliers
by improved_water: count if consumption_pc > upper_fence
by improved_water: count if consumption_pc < lower_fence

* Boxplot comparison
graph box consumption_pc, over(improved_water) ///
    title("Per Capita Consumption by Water Access") ///
    ytitle("Per Capita Consumption (TZS)") ///
    legend(label(1 "Unimproved") label(2 "Improved"))
graph export "boxplot_consumption_water.png", replace

*=========================
* STEP 5: Formal normality tests
*=========================
* Shapiro-Wilk by group
by improved_water: swilk consumption_pc

* Interpretation notes:
* - With n > 600 in each group, test may be overly sensitive
* - Focus on visual inspection and degree of skewness
* - If clearly right-skewed (common for consumption data), consider log transformation

*=========================
* STEP 6: Check equal variances
*=========================
* Levene's test
robvar consumption_pc, by(improved_water)

* Calculate variance ratio
quietly summ consumption_pc if improved_water == 1
scalar var_improved = r(Var)
quietly summ consumption_pc if improved_water == 0
scalar var_unimproved = r(Var)
display "Variance ratio (improved/unimproved): " var_improved/var_unimproved

* If variance ratio far from 1, use unequal variance *t*-test

*=========================
* STEP 7: Decision based on diagnostics
*=========================
* Suppose we found:
* - Right skewness in both groups
* - Several high-end outliers (wealthy households)
* - Unequal variances (ratio ~2.3)
* - Both n > 30 (CLT provides some robustness)

* Option A: Proceed with Welch's *t*-test, acknowledging skewness
ttest consumption_pc, by(improved_water) unequal

* Option B: Log transformation to reduce skewness
gen ln_consumption_pc = ln(consumption_pc)
histogram ln_consumption_pc, by(improved_water) normal
ttest ln_consumption_pc, by(improved_water) unequal
* Note: Results now on log scale; exponentiate for interpretation

* Option C: Non-parametric alternative (no normality assumption)
ranksum consumption_pc, by(improved_water)

* Option D: Robust methods if available
* (requires additional packages or custom programming)

*=========================
* STEP 8: Report diagnostics in results
*=========================
* Example reporting:
* "Visual inspection revealed right-skewed distributions in both groups
* (see Figure X), with variance ratio of 2.3 suggesting unequal population
* variances. Given the large sample sizes (n₁ = 1,834, n₂ = 623), we
* proceeded with Welch's *t*-test (which does not assume equal variances).
* As a robustness check, we also conducted Mann-Whitney U test; results
* were substantively similar (results available upon request)."

* Clean up
drop q25 q75 iqr upper_fence lower_fence n_hh
```

:::{figure} /_static/figures/B.08.17.2.png
---
align: center
---
:::


## Principled approach to assumptions

Checking assumptions is not an optional formality -- it is an essential component of honest statistical practice. The key principles:

1. **Check systematically:** Work through independence, normality, and equal variances in that order
2. **Prioritize visual inspection:** Formal tests are supplements, not substitutes for understanding your data
3. **Use context and theory:** Sample size, skewness, and outliers should be interpreted in light of what you're measuring
4. **Have a plan for violations:** Know what to do when assumptions fail before you start your analysis
5. **Report transparently:** Acknowledge violations and limitations; describe what you did and why
6. **Never ignore problems:** {cite:t}`diez2019openintro` are unequivocal -- "effectively invalidates analysis and may discredit findings"

Statistical tools are powerful when their conditions are met. When conditions fail, the responsible analyst either learns appropriate alternatives, seeks expert guidance, or acknowledges limitations clearly. The worst choice is to proceed as if nothing is wrong, producing misleading results that can misinform policy decisions.

In the next section, we turn to the distinction between statistical significance and practical importance -- a different kind of validity check that every policy analyst must understand.

