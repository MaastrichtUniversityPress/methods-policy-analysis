# Intervals and tests: two sides of the same coin

We have now explored two distinct approaches to statistical inference: confidence intervals quantify the range of plausible values for a population parameter, while hypothesis tests evaluate whether specific claims about that parameter are compatible with our data. These may appear to be separate techniques serving different purposes -- one focused on estimation, the other on decision-making. In reality, they are not separate at all. They are two perspectives on the same underlying statistical logic, both rooted in the same sampling distribution, using the same standard errors, and relying on the same critical values from the t-distribution.

This connection is not merely conceptual. It is mathematical and precise. A 95% confidence interval and a hypothesis test at $\alpha = 0.05$ will always lead to the same conclusion about whether a hypothesized value is plausible. If a 95% confidence interval for the difference between two means excludes zero, a hypothesis test at $\alpha = 0.05$ will reject the null hypothesis of no difference. If the confidence interval includes zero, the hypothesis test will fail to reject. This equivalence holds because both procedures use the identical critical value from the t-distribution -- the boundary that separates statistically significant results from non-significant ones {cite:p}`caffo2015statistical,diez2019openintro`.

Understanding this connection serves several purposes. First, it reinforces that statistical inference is not a collection of unrelated procedures but a coherent framework built on consistent principles. Second, it allows us to use either approach to answer our research questions, choosing based on which perspective better serves our communication needs. Third, it reveals that we can check our work: if a confidence interval and hypothesis test lead to contradictory conclusions, we have made an error somewhere. Finally, it suggests best practice: whenever possible, report both a confidence interval and a hypothesis test result, providing readers with both the magnitude of the effect and a formal decision about statistical significance.

## The mathematical equivalence

Consider testing the null hypothesis $H_0: \mu_1 - \mu_2 = 0$ (no difference between two population means) against the two-tailed alternative $H_a: \mu_1 - \mu_2 \neq 0$ at significance level $\alpha = 0.05$. The hypothesis test will reject $H_0$ if the absolute value of the test statistic exceeds the critical t-value:

$$|t| > t^*_{\text{df}}$$

where $t^*_{\text{df}}$ is the critical value from the t-distribution that leaves 2.5% probability in each tail (for a two-tailed test at $\alpha = 0.05$).

Now consider constructing a 95% confidence interval for the difference $\mu_1 - \mu_2$:

$$(\bar{x}_1 - \bar{x}_2) \pm t^*_{\text{df}} \times \text{SE}$$

This confidence interval uses the exact same critical value $t^*_{\text{df}}$. The interval excludes zero when:

$$(\bar{x}_1 - \bar{x}_2) - t^*_{\text{df}} \times \text{SE} > 0 \quad \text{or} \quad (\bar{x}_1 - \bar{x}_2) + t^*_{\text{df}} \times \text{SE} < 0$$

This condition simplifies to:

$$|\bar{x}_1 - \bar{x}_2| > t^*_{\text{df}} \times \text{SE}$$

Dividing both sides by SE:

$$|\bar{x}_1 - \bar{x}_2| / \text{SE} > t^*_{\text{df}}$$

But the left side of this inequality is precisely the absolute value of the test statistic $|t|$. Therefore, the confidence interval excludes zero if and only if the hypothesis test rejects $H_0$. The two procedures are mathematically equivalent because they use the same critical value to define the boundary between "plausible" and "implausible" values.

This equivalence extends beyond two-sample comparisons. For any parameter, a $(1-\alpha)\times100\%$ confidence interval contains exactly those null hypothesis values that would not be rejected by a hypothesis test at significance level $\alpha$. The confidence interval can be viewed as the set of all null hypothesis values that are consistent with the data at the chosen significance level.

## Demonstration: comparing living standards in Nigeria and Tanzania

To see this equivalence in practice, we examine whether mean household expenditure differs between Nigeria and Tanzania using Living Standards Measurement Study (LSMS) data. This comparison is relevant for regional policy coordination in East Africa, resource allocation decisions by international development organizations, and contextualizing country-specific poverty assessments.

### Research context

Both Nigeria and Tanzania are lower-middle-income countries in sub-Saharan Africa with large rural populations and significant poverty challenges. However, they differ in economic structure, governance systems, and development trajectories. Understanding whether typical household living standards (as measured by per capita expenditure) differ between these countries provides context for comparative policy analysis.

We use household per capita expenditure as our measure -- a comprehensive indicator that captures households' actual consumption of goods and services. The LSMS surveys in both countries collect detailed consumption data using comparable methodologies, though data collection years differ slightly.

**Data sources:**
- Nigeria: General Household Survey Panel 2015-2016 (LSMS)
- Tanzania: National Panel Survey 2014-2015 (LSMS)
- Variable: Real per capita household expenditure in local currency units, adjusted for regional price differences

### The hypothesis test approach

We begin with the hypothesis testing framework from the previous section.

**Hypotheses:**
- $H_0: \mu_{\text{Nigeria}} = \mu_{\text{Tanzania}}$ (mean expenditure is equal)
- $H_a: \mu_{\text{Nigeria}} \neq \mu_{\text{Tanzania}}$ (mean expenditure differs)
- Test: Two-tailed at $\alpha = 0.05$

**STATA implementation:**

```stata
* Assuming combined dataset with country indicator variable
* country == 1 for Nigeria, country == 2 for Tanzania

* Two-sample *t*-test with unequal variances
ttest expenditure_pc, by(country) unequal
```

**Hypothetical output:**

```
Two-sample t test with unequal variances

Group        Obs        Mean    Std. err.   Std. dev.   [95% conf. interval]
Nigeria    3,247    187,450      3,240      184,720     181,099    193,801
Tanzania   3,891    164,280      2,890      180,340     158,615    169,945

Combined   7,138    174,562      2,156      182,130     170,336    178,788
Difference           23,170      4,340                   14,663     31,677

H₀: difference = 0                               Degrees of freedom = 6,847
Ha: difference != 0
t = 5.339                                        *p*-value = 0.0000
```

**Interpretation using hypothesis test:**

The test statistic $t = 5.339$ with $p < 0.0001$ leads us to reject $H_0$ at $\alpha = 0.05$. We conclude that the data provide very strong evidence that mean per capita expenditure differs between Nigeria and Tanzania. Specifically, mean expenditure in Nigeria appears substantially higher than in Tanzania, with a difference of approximately 23,170 local currency units.

### The confidence interval approach

Now we examine the same data using the confidence interval framework. STATA's `ttest` command conveniently provides the 95% confidence interval for the difference in means:

**95% CI for difference:** [14,663, 31,677]

**Interpretation using confidence interval:**

We are 95% confident that the true difference in mean per capita expenditure between Nigeria and Tanzania falls between 14,663 and 31,677 local currency units, with Nigeria having higher expenditure. This interval excludes zero, indicating that no difference (zero) is not among the plausible values for the true difference.

### Comparing the two conclusions

Both approaches lead to the same substantive conclusion:

**Hypothesis test says:** Reject $H_0$: difference = 0 because $p < 0.0001$

**Confidence interval says:** The value 0 is excluded from the 95% CI [14,663, 31,677]

These are two ways of expressing the identical finding. The confidence interval excludes zero precisely because the hypothesis test rejects the null hypothesis of zero difference. We could not have one approach reject while the other fails to reject -- the mathematics guarantees consistency.

However, notice what additional information the confidence interval provides. The hypothesis test tells us only that a difference exists (with high statistical significance). The confidence interval tells us not only that a difference exists but also quantifies its plausible magnitude: somewhere between roughly 15,000 and 32,000 local currency units higher in Nigeria than Tanzania. For policy purposes, this magnitude is often more useful than the binary significant/not significant decision.

:::{note}
**A note on comparing across currencies:** This example compares expenditure measured in different local currencies (Nigerian naira vs Tanzanian shillings), which is not directly meaningful for understanding relative living standards. A proper international comparison would require purchasing power parity (PPP) adjustments to express expenditure in comparable international dollars. The example demonstrates the statistical equivalence of CIs and hypothesis tests; interpreting the substantive magnitude requires appropriate currency conversion.
:::

## Three equivalent methods for the same question

Consider testing $H_0: \mu = 0$ (population mean equals zero) at $\alpha = 0.05$ two-tailed. Suppose we have sample data that yields:
- Sample mean: $\bar{x} = 0.19$
- Standard error: $\text{SE} = 0.016$
- Degrees of freedom: df = large (so $t^* \approx 1.96$)
- Test statistic: $t = 0.19/0.016 = 11.875$

We can reach the same conclusion using three different methods:

**Method 1: Confidence interval**
- Calculate 95% CI: $0.19 \pm 1.96(0.016) = [0.159, 0.221]$
- Decision: CI excludes 0 → Reject $H_0$

**Method 2: Test statistic comparison**
- Calculate test statistic: $t = 11.875$
- Critical value: $t^* = 1.96$
- Decision: $|t| = 11.875 > 1.96$ → Reject $H_0$

**Method 3: *p*-value**
- Calculate *p*-value: $p < 0.001$
- Significance level: $\alpha = 0.05$
- Decision: $p < \alpha$ → Reject $H_0$

All three methods lead to identical conclusions because they use the same critical value (1.96) to define the boundary between significant and non-significant results. The confidence interval asks "Does the interval contain 0?" The test statistic asks "Is $t$ farther from 0 than the critical value?" The *p*-value asks "Is the probability of this result less than $\alpha$?" These are three ways of asking whether the observed data are sufficiently incompatible with the null hypothesis to warrant rejection.

:::{figure} /_static/figures/B.08.16.1.png
---
align: center
---
:::


## When to use each approach

Given that confidence intervals and hypothesis tests are mathematically equivalent, how should we choose between them in practice? The choice depends on which perspective better serves our analytical and communication goals {cite:p}`diez2019openintro`.

**Use confidence intervals when:**

- **Magnitude matters.** Policy decisions often depend not just on whether an effect exists but on how large it is. A confidence interval immediately communicates both the point estimate and its uncertainty. For example, knowing that a training program increases wages by 5-8% is more useful than knowing only that the increase is "statistically significant."

- **Communicating uncertainty is a priority.** Confidence intervals make uncertainty visible and quantifiable. They acknowledge honestly that our estimates have ranges, not single values. This transparency builds credibility with policymakers who understand that social science rarely provides certainty.

- **Multiple comparisons are not the focus.** When comparing many groups or conducting many tests, confidence intervals become cumbersome while hypothesis tests with appropriate adjustments remain tractable.

- **Readers need to apply their own judgment.** By providing a range of plausible values, you allow readers to evaluate whether the effect size matters for their particular context, even if it differs from yours.

**Use hypothesis tests when:**

- **A binary decision is required.** Regulatory decisions often require yes/no answers: Does the drug work? Is the pollutant above safe levels? Should the program be scaled up? Hypothesis tests explicitly frame inference as a decision problem.

- **Comparing to a specific threshold.** When policy has a clear cutoff (e.g., inflation target, poverty line, safety standard), hypothesis tests directly evaluate whether the data are consistent with being above or below that threshold.

- **Field conventions expect them.** Some disciplines and journals expect hypothesis test reporting, particularly *p*-values. While conventions are changing, meeting audience expectations sometimes matters for communication effectiveness.

- **Multiple testing is involved.** When testing many hypotheses simultaneously (e.g., checking balance across dozens of covariates in an experiment), hypothesis testing frameworks with multiplicity adjustments are well-developed, while confidence interval approaches are less standard.

**Best practice: report both**

The optimal approach is usually to report both confidence intervals and hypothesis test results {cite:p}`caffo2015statistical`. The confidence interval communicates magnitude and uncertainty; the hypothesis test provides a formal decision framework. Together, they give readers the complete picture:

"Mean per capita expenditure was significantly higher in Nigeria than Tanzania ($t = 5.339$, $\text{df} = 6{,}847$, $p < 0.001$, two-tailed). The estimated difference was 23,170 local currency units (95% CI: [14,663, 31,677])."

This sentence conveys: (1) direction of difference, (2) statistical significance, (3) strength of evidence (*p*-value), (4) point estimate of magnitude, and (5) uncertainty around that magnitude. A reader can evaluate both whether the effect is statistically reliable and whether it is large enough to matter.

The one exception to "report both" is when space is severely constrained (e.g., tables with many comparisons). In such cases, confidence intervals are generally preferable because they implicitly convey the hypothesis test result (whether the CI excludes the null value) while also providing magnitude information.

## Checking for consistency

The equivalence of confidence intervals and hypothesis tests provides a useful check on our work. If we conduct both analyses and reach contradictory conclusions, we have made an error somewhere. Common sources of inconsistency include:

- **Mismatched confidence levels and significance levels.** A 95% CI corresponds to $\alpha = 0.05$, a 90% CI to $\alpha = 0.10$, and a 99% CI to $\alpha = 0.01$. Using a 95% CI but comparing to $\alpha = 0.01$ will produce inconsistencies.

- **One-tailed vs two-tailed mismatches.** A one-tailed test at $\alpha = 0.05$ uses a different critical value than a two-tailed test at $\alpha = 0.05$. The corresponding confidence interval for a one-tailed test is actually a one-sided interval, not the standard two-sided interval STATA reports.

- **Wrong *p*-value from STATA output.** STATA's `ttest` command reports three *p*-values (left-tailed, two-tailed, right-tailed). Comparing the wrong one to $\alpha$ can create apparent inconsistencies.

- **Calculation errors.** Simple arithmetic mistakes in hand calculations can produce inconsistent results, which is one reason to rely on statistical software.

When a confidence interval and hypothesis test appear to contradict each other, do not proceed with interpretation until you identify and resolve the discrepancy. The mathematical equivalence guarantees they must agree when conducted correctly.

## Implications for practice

Understanding that confidence intervals and hypothesis tests are two sides of the same coin has several practical implications for policy analysis:

**1. You can move flexibly between perspectives.** Sometimes you conduct a hypothesis test and a policymaker asks "But how large is the effect?" You can immediately construct the corresponding confidence interval using the same standard error and critical value. Conversely, if you report a confidence interval and are asked "Is this statistically significant?" you can answer by checking whether the interval excludes the null value.

**2. Choice of reporting format is about communication, not statistics.** The statistical content is identical; what differs is which aspect you emphasize. Choose the format that best serves your communication goal for your particular audience.

**3. Software output often provides both.** STATA's `ttest` command automatically reports both the hypothesis test result (*p*-value) and the confidence interval for the difference. This is intentional design: good statistical software recognizes the equivalence and saves you from needing to choose.

**4. Graphical presentations can combine both perspectives.** Error bars on plots showing confidence intervals allow viewers to visually assess both magnitude (the point estimate and interval width) and statistical significance (whether intervals overlap or exclude reference values). A single well-designed graph can communicate everything that pages of hypothesis test tables convey, with greater clarity and impact.

The deep connection between confidence intervals and hypothesis tests is not merely a theoretical curiosity. It is a practical tool for conducting better statistical analysis, communicating results more effectively, and checking our work for consistency. By understanding this connection, we gain flexibility in how we frame and present our findings, choosing the perspective that best serves our analytical purpose while maintaining full statistical rigor.

