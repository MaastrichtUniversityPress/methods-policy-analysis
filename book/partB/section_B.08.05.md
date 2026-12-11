# Factors affecting CI width

## Understanding what makes confidence intervals wider or narrower

You have learned how to construct confidence intervals and interpret them correctly. But when you report to a policymaker that average household expenditure is between \$1,200 and \$1,800 per year, an inevitable question follows: "Can't you be more precise than that?"

This section explores what determines the width of confidence intervals -- the factors you can control and those you cannot. Understanding these factors is essential for designing effective policy research and managing expectations about what surveys can deliver.

Recall the formula for a confidence interval around a mean:

$$\text{CI} = \bar{x} \pm t^* \times (s/\sqrt{n})$$

This formula reveals three factors that affect how wide the interval becomes: sample size ($n$), sample variability ($s$), and confidence level (which determines $t^*$). Let's examine each factor and its practical implications for policy research.

## Sample size: the factor you can control

### The square root relationship

Sample size has the most direct effect on confidence interval width, but the relationship is not linear. The standard error -- and therefore the width of the confidence interval -- is inversely proportional to the square root of $n$. This means:

**Doubling the precision of your estimate requires quadrupling your sample size.**

Let's see this concretely with a worked example from household survey data.

### Worked example: household expenditure in Tanzania

Suppose you are planning a survey to estimate average monthly household expenditure in rural Tanzania. From previous LSMS data, you know the standard deviation is approximately 150,000 Tanzanian shillings (TZS). You want to construct a 95% confidence interval.

**Scenario 1: Small pilot survey $(n = 100)$**

- Sample size: $n = 100$
- Standard deviation: $s = 150{,}000$ TZS
- For 95% CI with $\text{df} = 99$, $t^* \approx 1.98$
- Standard error: $\text{SE} = 150{,}000/\sqrt{100} = 150{,}000/10 = 15{,}000$ TZS
- Margin of error: $1.98 \times 15{,}000 = 29{,}700$ TZS

Your confidence interval would span about **59,400 TZS** ($\pm29{,}700$ TZS).

**Scenario 2: Full survey $(n = 400)$**

Now suppose you quadruple the sample size to $n = 400$:

- Sample size: $n = 400$
- Standard deviation: $s = 150{,}000$ TZS (same population)
- For 95% CI with $\text{df} = 399$, $t^* \approx 1.97$ (very close to 1.96)
- Standard error: $\text{SE} = 150{,}000/\sqrt{400} = 150{,}000/20 = 7{,}500$ TZS
- Margin of error: $1.97 \times 7{,}500 = 14{,}775$ TZS

Your confidence interval now spans about **29,550 TZS** ($\pm14{,}775$ TZS) -- exactly half the width of the $n = 100$ scenario.

This illustrates the $\sqrt{n}$ relationship: increasing sample size from 100 to 400 (4× larger) reduced the margin of error from 29,700 to 14,775 (2× smaller, since $\sqrt{4} = 2$).

### Policy trade-offs: precision versus cost

Sample size is the factor researchers can control most directly, but it comes with trade-offs. In policy research, larger samples mean:

**Benefits:**
- More precise estimates
- Narrower confidence intervals
- Greater ability to detect smaller differences
- More credible findings

**Costs:**
- Higher survey expenses (enumerators, transport, data entry)
- Longer fieldwork duration
- Greater logistical complexity
- Increased burden on respondents

Consider a vaccination coverage survey in northern Nigeria. A sample of 500 households might produce a confidence interval of [72%, 78%], while a sample of 2,000 households might narrow this to [74%, 76%]. Is the additional precision worth the fourfold increase in cost? The answer depends on how the estimate will be used {cite:p}`cochran1977sampling`.

If the policy decision is simply whether coverage exceeds 70% (a critical threshold for herd immunity), the smaller sample suffices. If the government must allocate limited vaccine supplies across districts based on precise coverage estimates, the larger sample may be essential despite its cost.

### Diminishing returns

The $\sqrt{n}$ relationship also means you face diminishing returns. Going from 100 to 400 observations halves your margin of error. But going from 400 to 1,600 observations -- a fourfold increase requiring much more time and money -- only halves the margin of error again. At some point, the cost of additional precision exceeds its value.

[Placeholder: Figure 5.1a -- Graph showing margin of error versus sample size, with diminishing returns curve. X-axis: $n$ from 50 to 2,000; Y-axis: margin of error. Shows steep decline initially, then flattening.]

## Sample variability: the factor you usually cannot control

### Population heterogeneity drives width

The second factor affecting confidence interval width is sample variability, measured by the standard deviation $s$. More heterogeneous populations produce wider confidence intervals, even with identical sample sizes.

This factor is usually beyond a researcher's control -- it reflects the true diversity in the population you are studying. You cannot make a population less variable simply to get narrower confidence intervals.

### Comparing populations: Ethiopia and Malawi

To see how population variability affects confidence intervals, consider measuring household food security in two countries using the LSMS Household Consumption and Expenditure Survey (HCES).

In Ethiopia, household consumption varies enormously: urban households in Addis Ababa may spend 50 times more than rural households in Tigray or Amhara regions. This reflects extreme geographic, economic, and livelihood diversity {cite:p}`beegle2012methods`.

In Malawi, while disparities certainly exist, the range of household consumption is more compressed. The economy is more uniformly agricultural, with less variation between urban and rural areas.

Suppose you draw samples of 500 households in each country:

**Ethiopia (high variability):**
- $n = 500$
- Mean monthly consumption: 3,200 birr
- Standard deviation: $s = 2{,}400$ birr
- $\text{SE} = 2{,}400/\sqrt{500} = 107.3$ birr
- 95% CI $(t^* \approx 1.96)$: $3{,}200 \pm 210$ birr $= [2{,}990, 3{,}410]$ birr
- **Width: 420 birr**

**Malawi (lower variability):**
- $n = 500$
- Mean monthly consumption: 45,000 kwacha
- Standard deviation: $s = 18{,}000$ kwacha
- $\text{SE} = 18{,}000/\sqrt{500} = 805$ kwacha
- 95% CI $(t^* \approx 1.96)$: $45{,}000 \pm 1{,}578$ kwacha $= [43{,}422, 46{,}578]$ kwacha
- **Width: 3,156 kwacha**

Both confidence intervals are based on identical sample sizes and confidence levels, yet they differ substantially in width relative to their means. Ethiopia's higher variability -- captured in the larger standard deviation -- produces proportionally wider intervals.

### When you can reduce variability: stratification

While you cannot change population variability itself, survey design choices can reduce measured variability and narrow confidence intervals. The most common technique is **stratified sampling**.

By dividing a heterogeneous population into more homogeneous subgroups (strata), then sampling within each stratum, you can reduce the effective variability. For instance, sampling separately in urban and rural areas, or across different regions, produces more precise estimates than simple random sampling from the combined population {cite:p}`lohr2021sampling`.

However, stratification requires advance knowledge of the population structure and adds complexity to survey design. It does not eliminate the fundamental constraint that variable populations produce wider confidence intervals.

[Placeholder: Figure 5.1b -- Side-by-side comparison of two distributions with different standard deviations but same mean, showing how the wider distribution produces wider confidence intervals.]

## Confidence level: the trade-off you choose

### Higher confidence means wider intervals

The third factor is the confidence level, which determines the critical value $t^*$. Wanting to be "more confident" that your interval captures the true population parameter comes at a cost: **you must accept a wider interval**.

This reflects a fundamental trade-off. If you want to be 99% confident (instead of 95% confident) that your interval contains the true mean, you must cast a wider net:

| Confidence level | Critical value (large $n$) | Interpretation |
|------------------|--------------------------|----------------|
| 90% | $t^* \approx 1.645$ | Narrower interval, less confident |
| 95% | $t^* \approx 1.960$ | Standard choice |
| 99% | $t^* \approx 2.576$ | Wider interval, more confident |

### Example: child mortality rates in Uganda

Suppose you are estimating under-five mortality rates using LSMS data from Uganda. Your sample produces:

- $n = 800$ children under five
- Mortality rate: 64 deaths per 1,000 live births
- Standard error: 4.2 deaths per 1,000

**At 90% confidence:**
- $\text{CI} = 64 \pm (1.645 \times 4.2) = 64 \pm 6.9 = [57.1, 70.9]$
- **Width: 13.8 deaths per 1,000**

**At 95% confidence:**
- $\text{CI} = 64 \pm (1.960 \times 4.2) = 64 \pm 8.2 = [55.8, 72.2]$
- **Width: 16.4 deaths per 1,000**

**At 99% confidence:**
- $\text{CI} = 64 \pm (2.576 \times 4.2) = 64 \pm 10.8 = [53.2, 74.8]$
- **Width: 21.6 deaths per 1,000**

The same data and sample size produce intervals of different widths. Moving from 90% to 99% confidence increases the interval width by 57%.

### Choosing the appropriate confidence level

Why not always use 99% confidence? Because precision matters for policy decisions. Consider how a health minister might use these estimates:

- If the policy question is "Has child mortality fallen below 70 per 1,000?" even the 90% CI provides a clear answer (yes).
- If the question is "How many additional health workers do we need?" the wider 99% CI may be too imprecise to guide resource allocation.

In practice, 95% has become conventional in most policy research -- a reasonable compromise between confidence and precision {cite:p}`diez2019openintro`. Use 99% only when the costs of being wrong are exceptionally high (for example, regulatory decisions with major safety implications). Use 90% only in exploratory research where you are willing to accept more uncertainty for the sake of precision.

[Placeholder: Figure 5.1c -- Visual showing same point estimate with three confidence intervals at 90%, 95%, and 99% levels, demonstrating increasing width.]

## Margin of error: communicating uncertainty

### Definition and interpretation

The **margin of error** is the distance from the point estimate to the confidence interval boundary. It provides a simple way to express uncertainty:

$$\text{Confidence interval} = \text{point estimate} \pm \text{margin of error}$$

Mathematically, the margin of error is:

Margin of error = $t^* \times (s/\sqrt{n})$

This quantity captures all three factors we have discussed: confidence level ($t^*$), variability ($s$), and sample size ($n$).

### How media reports use margin of error

You encounter margins of error frequently in news reports of opinion polls and surveys. When a newspaper reports "52% of voters support the policy, with a margin of error of $\pm3$ percentage points," this means:

- The point estimate is 52%
- The 95% confidence interval is [49%, 55%]
- The margin of error is 3 percentage points

This presentation is more accessible to non-technical audiences than the full confidence interval notation. However, it often leads to misinterpretation. The margin of error is not a hard boundary -- values outside this range are possible, just less likely. And the "$\pm3\%$" applies to the estimate, not to the true population value.

### Policy example: poverty rate estimation in Nigeria

Suppose Nigeria's National Bureau of Statistics conducts a survey to estimate the national poverty rate. Using LSMS data with $n = 5{,}000$ households, they find:

- Point estimate: 40.1% of population below national poverty line
- Standard error: 0.8 percentage points
- 95% CI: $40.1\% \pm (1.96 \times 0.8) = 40.1\% \pm 1.6\% = [38.5\%, 41.7\%]$
- **Margin of error: $\pm1.6$ percentage points**

This margin of error communicates the survey's precision. It tells policymakers that the true poverty rate plausibly ranges from just under 39% to just over 42% -- a span of nearly four percentage points. Given Nigeria's population of roughly 220 million people, this uncertainty translates to approximately 8.8 million people.

Understanding this helps frame realistic expectations. If a poverty reduction program aims to reduce poverty by 2 percentage points, a survey with a $\pm1.6$ percentage point margin of error may struggle to detect the change with confidence.

### Reducing the margin of error

Since margin of error = $t^* \times (s/\sqrt{n})$, you can reduce it by:

1. **Increasing sample size ($n$)** -- the most direct approach, but costs money
2. **Reducing variability through better design** -- stratified sampling, focusing on more homogeneous subpopulations
3. **Accepting lower confidence** -- using 90% instead of 95%, though this is rarely advisable for policy research

The first option is most common. If current margin of error is $\pm3\%$ and you need $\pm1.5\%$, you must quadruple your sample size -- a decision that requires balancing precision against budget constraints.

## Practical implications for policy research

### Planning surveys: the sample size decision

When designing a new survey, one of the first questions is: "How large should our sample be?" The factors affecting confidence interval width provide the answer.

Start with your precision requirements. Ask:
- What margin of error is acceptable for the decision at hand?
- What confidence level is appropriate given the stakes?
- How variable is the population we are studying?

Then work backwards to determine the required sample size. The formula is:

$$n = \left(\frac{t^* \times s}{\text{margin of error}}\right)^2$$

**Example: Agricultural productivity survey in Tanzania**

Suppose you are planning a survey to estimate average maize yields (kg per hectare) in Tanzania's Southern Highlands. From previous studies, you know:

- Standard deviation of maize yields: approximately 800 kg/ha
- You want a margin of error no larger than $\pm100$ kg/ha
- Using 95% confidence: $t^* \approx 1.96$

Required sample size:

$$n = (1.96 \times 800 / 100)^2$$
$$n = (15.68)^2$$
$$n = 246$$

You would need approximately 250 farms to achieve your target precision. If you could only afford to survey 100 farms, your margin of error would be:

Margin of error = $1.96 \times (800/\sqrt{100}) = 1.96 \times 80 = \pm157$ kg/ha

This would be 57% wider than your target -- information essential for deciding whether to proceed with a smaller sample, seek additional funding, or adjust your precision requirements.

### Interpreting existing estimates

When reading published research or government statistics, always check the confidence intervals or margins of error, not just the point estimates. Two studies may report similar findings but have very different levels of precision:

**Study A:** "Literacy rate is $68\% \pm 2\%$" (based on $n = 2{,}500$)
**Study B:** "Literacy rate is $67\% \pm 8\%$" (based on $n = 150$)

Both studies found roughly 67-68% literacy, but Study A's estimate is far more useful for policy. Study B's wide margin of error means the true rate could plausibly be anywhere from 59% to 75% -- too imprecise to guide resource allocation or evaluate progress toward targets.

### Communicating to decision-makers

When presenting estimates to policymakers, emphasize both the point estimate and the uncertainty:

**Poor:** "Unemployment is 12.4%"

**Better:** "Unemployment is 12.4%, with a margin of error of $\pm1.2\%$, meaning the true rate likely falls between 11.2% and 13.6%"

**Best:** "Unemployment is 12.4% (95% CI: [11.2%, 13.6%]). We are 95% confident the true unemployment rate is between 11.2% and 13.6%. This precision is sufficient to conclude that unemployment remains above the government's 10% target, though not by a large margin."

This last version provides context, explains what the numbers mean, and connects the statistical finding to the policy question.

## STATA implementation

STATA automatically calculates confidence intervals using the t-distribution and appropriate standard errors. You can easily examine how different factors affect interval width.

### Examining confidence intervals at different levels

```stata
// 95% CI for household expenditure (default)
ci means hh_expenditure

// 90% CI (narrower)
ci means hh_expenditure, level(90)

// 99% CI (wider)
ci means hh_expenditure, level(99)
```

### Comparing subgroups with different variability

```stata
// Compare urban versus rural expenditure
// Rural areas typically have lower variability
bysort urban: ci means hh_expenditure

// The command will show different interval widths
// even if sample sizes are similar
```

### Sample size sensitivity analysis

You cannot directly change your sample size in existing data, but you can use STATA to simulate what would happen with different sample sizes:

```stata
// Draw random subsamples of different sizes
// and compare confidence intervals

// Subsample of 100 observations
preserve
sample 100, count
ci means hh_expenditure
restore

// Subsample of 400 observations
preserve
sample 400, count
ci means hh_expenditure
restore

// Full sample
ci means hh_expenditure
```

This exercise demonstrates how larger samples produce narrower intervals. Run it multiple times and you will see that the point estimate varies (different random samples), but the pattern remains: larger samples yield more precise estimates.

### Understanding STATA output

When you run `ci means` in STATA, the output shows:

```
Variable |    Obs        Mean    Std. err.       [95% conf. interval]
---------+-------------------------------------------------------
hh_expend|  1,247    847.3142    15.6201         816.6574    877.9710
```

From this you can extract:
- **Point estimate:** 847.31
- **Standard error:** 15.62 (this is $s/\sqrt{n}$)
- **Margin of error:** 877.97 - 847.31 = 30.66 (or equivalently, 847.31 - 816.66 = 30.65, the slight difference due to rounding)
- **Confidence interval:** [816.66, 877.97]

The margin of error of $\pm30.66$ reflects:
- $n = 1{,}247$ (large sample → relatively small SE)
- $s$ can be calculated backwards: $\text{SE} = s/\sqrt{n}$, so $s = \text{SE} \times \sqrt{n} = 15.62 \times \sqrt{1{,}247} = 15.62 \times 35.31 = 551.5$
- 95% confidence level ($t^* \approx 1.96$ with this sample size)

If you wanted half this margin of error $(\pm15.33)$, you would need four times the sample size $(n = 4{,}988)$.

## Summary: managing the trade-offs

Three factors determine confidence interval width, but you have different levels of control over each:

**Sample size (you control directly):**
- Larger $n$ → narrower CI
- But relationship is $\sqrt{n}$, so doubling precision requires quadrupling sample size
- Trade-off: precision versus cost

**Variability (usually beyond your control):**
- More variable populations → wider CIs
- Cannot change population characteristics
- Can sometimes reduce through stratified sampling
- Must accept this factor when interpreting results

**Confidence level (you choose):**
- Higher confidence → wider CI
- 95% is conventional
- Trade-off: confidence versus precision

Understanding these factors helps you:
- Plan surveys with appropriate sample sizes
- Set realistic expectations about precision
- Interpret published estimates critically
- Communicate uncertainty effectively to decision-makers

The goal is not always to minimize confidence interval width. Rather, the goal is to achieve **sufficient precision for the decision at hand, at reasonable cost**. A confidence interval that is "too wide" for one application may be perfectly adequate for another. Always ask: What precision do we need to inform this particular policy choice?

