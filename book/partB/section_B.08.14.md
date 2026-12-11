# Type I and type II errors

Hypothesis testing requires making decisions under uncertainty. Because we work with sample data rather than complete population information, we can never be completely certain whether our decision to reject or fail to reject the null hypothesis is correct. This uncertainty creates the possibility of two types of errors: rejecting a true null hypothesis (Type I error) or failing to reject a false null hypothesis (Type II error).

Understanding these errors is essential for policy research. Every statistical test involves a trade-off between these two types of mistakes, and the consequences of each error type vary dramatically across policy contexts. A regulatory agency approving an ineffective drug faces different consequences than a court convicting an innocent person, even though both involve Type I errors. The appropriate balance between error types depends on the specific policy question and the relative costs of different kinds of mistakes.

## The error matrix

Every hypothesis test produces one of four possible outcomes, depending on the true state of nature (which we never know with certainty) and the decision we make based on our sample data. Table B.8.14.1 organizes these four possibilities.

===PLACEHOLDER: TABLE B.8.14.1 FOUR POSSIBLE OUTCOMES==
*Table caption: The four possible outcomes when conducting a hypothesis test, organized by the true state of nature and the decision made*
*Table content description: A $2\times2$ table with row headers "Reject $H_0$" and "Fail to reject $H_0$" and column headers "$H_0$ is true (reality)" and "$H_a$ is true (reality)". Cell contents:*
- *Row 1, Column 1: Type I error ❌ | False positive | Probability = $\alpha$*
- *Row 1, Column 2: Correct decision ✓ | True positive | Probability = $1 - \beta$ (Power)*
- *Row 2, Column 1: Correct decision ✓ | True negative | Probability = $1 - \alpha$*
- *Row 2, Column 2: Type II error ❌ | False negative | Probability = $\beta$*

This matrix reveals an important insight: we can make two types of correct decisions and two types of errors {cite:p}`diez2019openintro`. When the null hypothesis is true, correctly failing to reject it is the right decision. When the alternative hypothesis is true, correctly rejecting the null is the right decision. The two types of errors occur when our decision contradicts reality -- either rejecting a true null hypothesis or failing to reject a false one.

The critical point is that we never know with certainty which cell of this table applies to any particular test. The true state of nature is unknown -- that is precisely why we are conducting the test. Statistical inference gives us tools to control the probabilities of different types of errors, but it cannot eliminate the possibility of error entirely.

## Type I error: false positives

A **Type I error** occurs when we reject the null hypothesis even though it is actually true. This is also called a **false positive** because we incorrectly detect an effect that does not really exist {cite:p}`caffo2015statistical`.

Consider a policy evaluation using Nigeria LSMS data to test whether a conditional cash transfer program reduced child malnutrition. The null hypothesis states that the program had no effect ($H_0: \mu_{\text{treatment}} = \mu_{\text{control}}$). A Type I error would occur if we conclude the program reduced malnutrition when in reality it had no effect. This could happen simply due to random chance -- perhaps our treatment group happened to include healthier children or experienced better weather conditions during the study period.

The probability of making a Type I error is denoted by the Greek letter **$\alpha$** (alpha), which is identical to the significance level we choose for our test. If we set $\alpha = 0.05$, we are accepting a 5% chance of making a Type I error. This is the probability that, if the null hypothesis is true, we will nevertheless reject it based on our sample data.

Importantly, the researcher controls the Type I error rate by choosing the significance level. Setting $\alpha = 0.01$ instead of $\alpha = 0.05$ reduces the probability of a Type I error from 5% to 1%. However, as we will see, this comes at a cost.

### Consequences of Type I errors in policy contexts

The consequences of Type I errors vary widely across policy domains:

**Drug approval**: A pharmaceutical regulatory agency commits a Type I error when it approves a drug that is actually ineffective. Resources are wasted on an ineffective treatment, patients may forgo effective alternatives, and the drug may cause side effects with no compensating benefits.

**Environmental regulation**: Environmental agencies commit Type I errors when they implement costly regulations to address a pollution source that is not actually harmful. Industries bear compliance costs, consumers face higher prices, and regulatory resources are diverted from genuine environmental threats.

**Agricultural extension**: An agricultural ministry commits a Type I error when it promotes a new farming technique based on a trial that showed yield improvements due to chance rather than the technique's effectiveness. Farmers invest time and resources in a practice that does not actually improve yields, potentially reducing their income.

**Education policy**: Education authorities commit a Type I error when they scale up a teaching method that appeared effective in a pilot study but actually had no real effect. Resources are invested in professional development, curriculum changes, and new materials for a method that does not improve student learning.

## Type II error: false negatives

A **Type II error** occurs when we fail to reject the null hypothesis even though the alternative hypothesis is actually true. This is also called a **false negative** because we fail to detect an effect that really exists {cite:p}`caffo2015statistical`.

Returning to the Nigeria cash transfer example, a Type II error would occur if the program actually did reduce child malnutrition, but our statistical test failed to detect this effect. This could happen if the sample size was too small, the measurement tools were imprecise, or the natural variation in child nutrition was large relative to the program's effect.

The probability of making a Type II error is denoted by the Greek letter **$\beta$** (beta). Unlike the Type I error rate, researchers do not directly control $\beta$ by setting a threshold. Instead, the Type II error rate depends on several factors: the true effect size (how different the groups actually are), the sample size, the significance level $\alpha$, and the variability in the population.

The complement of $\beta$ is called **statistical power**:

Power = $1 - \beta$

Power represents the probability of correctly rejecting the null hypothesis when it is false -- that is, the probability of detecting a real effect. If $\beta = 0.20$ (a 20% chance of Type II error), then the power is 0.80 or 80% (an 80% chance of detecting a true effect). By convention, researchers typically aim for power of at least 80%, with 90% power preferred for particularly important studies {cite:p}`cohen1988statistical`.

### Consequences of Type II errors in policy contexts

Type II errors also have serious policy consequences:

**Drug approval**: A regulatory agency commits a Type II error when it fails to approve a drug that is actually effective. Patients are denied access to beneficial treatments, potentially leading to unnecessary suffering or death. The pharmaceutical company loses revenue from a viable product, potentially reducing incentives for future drug development.

**Environmental regulation**: Environmental agencies commit Type II errors when they fail to regulate a genuinely harmful pollution source because studies did not detect statistically significant health effects. Communities continue to be exposed to harmful pollutants, with resulting health consequences that could have been prevented.

**Agricultural extension**: An agricultural ministry commits a Type II error when it dismisses a farming technique that could genuinely improve yields because initial trials failed to show statistically significant improvements. Farmers miss opportunities to increase productivity and income. This is particularly costly in food-insecure regions where yield improvements directly affect nutrition and poverty.

**Education policy**: Education authorities commit a Type II error when they abandon an effective teaching method because evaluation studies failed to detect significant effects. Students are denied the benefits of effective instruction, potentially affecting their long-term educational and economic outcomes.

## The inescapable trade-off

A fundamental principle of hypothesis testing is that we cannot simultaneously minimize both Type I and Type II error rates. As we make one type of error less likely, we inevitably make the other type more likely, assuming the sample size and other factors remain constant.

Figure B.6.X illustrates this trade-off visually.

**[PLACEHOLDER: Figure B.6.X -- The Type I and Type II error trade-off]**

*Figure caption: Visual representation of the trade-off between Type I and Type II errors, showing two overlapping normal distributions representing the null and alternative hypotheses*

*Figure content description: A graph showing two overlapping normal distributions. The left distribution (centered at $\mu_0$) represents the null hypothesis $H_0$. The right distribution (centered at $\mu_a$) represents the alternative hypothesis $H_a$. A vertical line indicates the critical value for rejecting $H_0$. The area to the right of this line under the null distribution (shaded in red) represents $\alpha$ (Type I error). The area to the left of this line under the alternative distribution (shaded in blue) represents $\beta$ (Type II error). The unshaded area under the alternative distribution to the right of the critical value represents statistical power $(1 - \beta)$.*

*Include three panels showing what happens when the critical value moves:*
- *Panel A: Critical value at standard position $(\alpha = 0.05)$*
- *Panel B: Critical value moved right ($\alpha = 0.01$, smaller Type I error, larger Type II error)*
- *Panel C: Critical value moved left ($\alpha = 0.10$, larger Type I error, smaller Type II error)*

The trade-off exists because both error types are defined relative to the same decision threshold (the critical value). Moving this threshold to the right makes Type I errors less likely -- we require stronger evidence to reject the null hypothesis. But this simultaneously makes Type II errors more likely -- we need a larger true effect to exceed the more stringent threshold {cite:p}`caffo2015statistical`.

Consider testing whether a sanitation intervention in Bangladesh reduced diarrheal disease using LSMS health data. If we set $\alpha = 0.01$ (very conservative, requiring strong evidence), we reduce the chance of falsely concluding the intervention worked when it did not. However, we simultaneously increase the chance of missing a real but modest effect of the intervention. If we instead set $\alpha = 0.10$ (more liberal), we are more likely to detect modest real effects, but we also increase the chance of false positives.

We must emphasize: all you control is position of cut-off! You can move the threshold up or down, but you cannot eliminate both types of errors simultaneously. This is not a limitation of a particular statistical test -- it is a fundamental property of making decisions under uncertainty with finite sample sizes.

## Context determines which error is worse

Because we cannot minimize both error types simultaneously, we must decide which type of error is more important to avoid. This decision should be based on the relative costs and consequences of each error type in the specific policy context, not on statistical considerations alone.

Table B.6.X illustrates how the relative severity of error types varies across policy domains.

**[PLACEHOLDER: Table B.6.X -- Relative costs of Type I and Type II errors across policy contexts]**

*Table caption: Examples of Type I and Type II errors across different policy domains, showing how the relative severity of each error type varies by context*

*Table content description: Five-column table with headers "Policy context", "Type I error (false positive)", "Type II error (false negative)", "Which is typically worse?", and "Reasoning". Rows:*

- *Row 1: Medical device approval (example: testing whether a new surgical technique reduces mortality using hospital data) | Approve ineffective/harmful device; patients undergo unnecessary risks and costs | Reject effective device; patients denied beneficial treatment | Context-dependent | In emergency situations (high mortality, no alternatives), Type II may be worse. For elective procedures with existing alternatives, Type I may be worse.*

- *Row 2: Criminal justice (example: testing whether forensic evidence links suspect to crime) | Convict innocent person; wrongful imprisonment, destroyed lives | Acquit guilty person; criminal remains free, potential repeat offenses | Type I usually worse | "Better that ten guilty persons escape than that one innocent suffer" (Blackstone's ratio). Legal systems place higher burden on prosecution.*

- *Row 3: Drought early warning (example: testing whether rainfall deficits indicate coming crop failure using Ethiopia LSMS agricultural data) | False alarm; costly emergency response, food aid mobilized unnecessarily | Missed warning; famine develops without response, mass starvation | Type II much worse | Cost of false alarm is wasted resources; cost of missed warning is widespread suffering and death. Precautionary principle applies.*

- *Row 4: Microfinance program evaluation (example: testing whether group lending reduces default rates using LSMS financial data) | Scale up ineffective program; resources wasted, opportunity cost of better interventions | Abandon effective program; poor households denied beneficial financial services | Depends on budget constraints | With limited budgets, Type I errors waste scarce resources. With ample funding, Type II errors mean missed opportunities to help.*

- *Row 5: Teacher performance evaluation (example: testing whether teachers' test score gains exceed expected levels) | Fire effective teacher; loss of good educator, potential litigation, lower student achievement | Retain ineffective teacher; continued poor instruction, lower student achievement over time | Roughly balanced | Both errors harm students. Type I affects one teacher acutely; Type II affects many students over time. Due process considerations may favor avoiding Type I.*

The table reveals no universal answer to which error type is worse. The answer depends critically on:

1. **Relative costs**: How harmful is each type of error? False drought warnings waste resources, but missed warnings cause famine.

2. **Reversibility**: Can the error be corrected? Approving a drug can be reversed by later withdrawal. Convicting an innocent person may not be reversible.

3. **Asymmetric burdens**: Who bears the cost of each error? In criminal justice, defendants bear the cost of Type I errors (innocent people imprisoned). Society bears the cost of Type II errors (criminals go free).

4. **Precautionary principles**: In some domains (environmental health, food safety), we deliberately tolerate high false positive rates to avoid catastrophic false negatives.

5. **Resource constraints**: With unlimited resources, we might tolerate false positives (fund ineffective programs). With scarce resources, false positives are costly.

### Selecting an appropriate significance level

The choice of significance level $\alpha$ should reflect these contextual considerations about error costs. The conventional $\alpha = 0.05$ is a reasonable default but is not appropriate in all situations {cite:p}`benjamin2018redefine`.

**Use more stringent significance levels ($\alpha = 0.01$ or $\alpha = 0.001$)** when:
- Type I errors are particularly costly
- Multiple hypotheses are being tested (requiring correction for multiple comparisons)
- Claims are extraordinary or contradict established knowledge
- Decisions are difficult to reverse

**Use more lenient significance levels $(\alpha = 0.10)$** when:
- Type II errors are particularly costly
- Research is exploratory or hypothesis-generating
- Sample sizes are necessarily small due to cost or ethical constraints
- The goal is to screen for potentially promising interventions for further study

In the drought early warning example, meteorological agencies might use $\alpha = 0.10$ or even higher, accepting many false alarms to minimize the chance of missing a genuine drought. In contrast, a regulatory agency evaluating a new drug with severe side effects might require $\alpha = 0.01$ or smaller.

## Statistical power

**Statistical power** is the probability of correctly rejecting a false null hypothesis -- that is, the probability of detecting an effect that truly exists. Power equals $1 - \beta$, where $\beta$ is the Type II error rate. If a study has 80% power, this means there is an 80% chance of detecting the effect (if it exists) and a 20% chance of a Type II error (failing to detect a real effect).

Power is not set directly like $\alpha$, but depends on four factors:

### Factors affecting statistical power

**1. Effect size (Cohen's d or similar measure)**

Larger effects are easier to detect. If a agricultural training program increases maize yields by 50%, this large effect will be easy to detect even with a modest sample. If the same program increases yields by only 5%, detecting this small effect requires a much larger sample.

For comparing two means, effect size is often measured as **Cohen's d**:

$$d = (\mu_1 - \mu_2) / \sigma$$

where $\mu_1 - \mu_2$ is the true difference in population means and $\sigma$ is the population standard deviation. By convention {cite:p}`cohen1988statistical`:
- Small effect: $d = 0.2$
- Medium effect: $d = 0.5$
- Large effect: $d = 0.8$

Researchers typically do not control effect size (it is a property of reality), but effect size fundamentally affects the feasibility of detecting effects.

**2. Sample size ($n$)**

Larger samples provide more precise estimates and greater power to detect effects. This is the primary factor researchers can control during study design. Doubling the sample size increases power substantially, though the relationship is not linear -- increasing $n$ from 50 to 100 has a larger impact on power than increasing from 500 to 550.

**3. Significance level ($\alpha$)**

Higher significance levels ($\alpha = 0.10$ vs $\alpha = 0.05$) increase power because they make it easier to reject the null hypothesis. However, this comes at the cost of more Type I errors. The conventional $\alpha = 0.05$ represents a compromise between power and error control.

**4. Population variability ($\sigma$)**

Less variable populations make effects easier to detect. If all farmers in a region have very similar yields, even a small intervention effect will be detectable. If yields vary enormously due to differences in soil quality, rainfall, and farming practices, detecting modest intervention effects requires larger samples. Researchers sometimes reduce variability through study design choices (stratification, blocking, controlling for covariates), but the underlying population variability is largely beyond their control.

### Power analysis and sample size planning

Before conducting a study, researchers should perform a **power analysis** to determine the required sample size for adequate power (typically 80% or 90%). This requires specifying:
1. The desired power (usually 0.80 or 0.90)
2. The significance level $\alpha$ (usually 0.05)
3. The minimum effect size of practical importance
4. An estimate of population variability (from pilot data or previous studies)

Consider planning an evaluation of a school feeding program in Malawi using LSMS education data. Suppose we want to detect a difference in test scores of at least 0.3 standard deviations (a small to medium effect size considered educationally meaningful). Previous LSMS data from Malawi shows the standard deviation of test scores is approximately $\sigma = 15$ points.

For a two-sample *t*-test with equal sample sizes in treatment and control groups, the required sample size per group can be approximated by:

$$n \approx \frac{(z_{\alpha/2} + z_\beta)^2 \times 2\sigma^2}{(\mu_1 - \mu_2)^2}$$

where:
- $z_{\alpha/2}$ is the critical value for a two-tailed test at significance level $\alpha$
- $z_\beta$ is the critical value corresponding to power $1 - \beta$
- $\sigma$ is the population standard deviation
- $\mu_1 - \mu_2$ is the minimum detectable effect size

For $\alpha = 0.05$ (two-tailed), $z_{\alpha/2} = 1.96$
For power = 0.80, $\beta = 0.20$, so $z_\beta = 0.84$

The minimum effect size we want to detect is $0.3\sigma = 0.3 \times 15 = 4.5$ points

$n \approx (1.96 + 0.84)^2 \times 2 \times (15)^2 / (4.5)^2$
$n \approx (2.80)^2 \times 2 \times 225 / 20.25$
$n \approx 7.84 \times 450 / 20.25$
$n \approx 174$ students per group

Therefore, we need approximately 175 students in the treatment group and 175 in the control group, for a total sample of 350 students, to have 80% power to detect a difference of 4.5 test score points.

We can verify this calculation shows the trade-offs involved:

- To increase power from 80% to 90%: $z_\beta$ increases from 0.84 to 1.28, requiring $n \approx 233$ per group (total 466) -- a 33% increase in sample size for a 10 percentage point increase in power.

- To detect a smaller effect ($0.2\sigma = 3$ points instead of 4.5): $n \approx (2.80)^2 \times 2 \times 225 / 9 \approx 392$ per group (total 784) -- more than double the sample size to detect a smaller effect.

- To reduce significance level to $\alpha = 0.01$: $z_{\alpha/2}$ increases from 1.96 to 2.58, requiring $n \approx 262$ per group (total 524) -- a 50% increase to reduce Type I error rate from 5% to 1%.

### Implications for policy research

Power analysis has several important implications for policy research:

**Underpowered studies waste resources**: A study with only 30% power is unlikely to detect even real effects. Such studies waste money, participant time, and potential policy learning. Donors and research ethics committees increasingly require power calculations to justify sample sizes.

**Small samples require large effects**: Studies with $n = 20$ per group can only detect very large effects ($d \approx 0.9$ or larger) with conventional power and significance levels. Claims of small effects from small samples should be viewed skeptically.

**Multiple comparisons reduce effective power**: Testing 20 different outcomes reduces the effective power for each individual test. This is why pre-specifying a single primary outcome is important in randomized trials.

**Overpowered studies have their own problems**: Very large samples ($n > 10{,}000$ per group) can detect statistically significant but practically trivial effects. A study might find that a program increases test scores by 0.1 points $(p < 0.001)$ -- statistically significant but educationally meaningless. This is why effect sizes and confidence intervals matter, not just *p*-values.

**Context affects acceptable power**: For exploratory research or pilot studies, 70% power might be acceptable if resources are limited. For definitive trials intended to guide major policy decisions (e.g., whether to scale up a program nationally), 90% power is preferable to minimize the risk of Type II errors.

**Power depends on analysis choices**: The calculation above assumes a simple two-sample *t*-test. Using paired designs, regression adjustment for covariates, or stratification can increase power for a given sample size. Conversely, accounting for clustering (students within schools) reduces effective power.

## Practical guidance for researchers

When designing policy research studies, researchers should:

1. **Conduct power analysis during study design**, not after the study is complete. Post-hoc power calculations (after seeing non-significant results) are not informative and can be misleading {cite:p}`hoenig2001abuse`.

2. **Consult subject matter experts about meaningful effect sizes**. What difference in outcomes would justify the program's cost? A 1% reduction in poverty might be statistically detectable with a huge sample but too small to justify program costs.

3. **Report both statistical significance and effect sizes**. A finding can be statistically significant but practically unimportant, or vice versa. Both pieces of information matter for policy decisions.

4. **Pre-specify primary outcomes and analyses** in study protocols or pre-analysis plans. This prevents researchers from selectively reporting only significant results or switching to one-tailed tests after seeing the data.

5. **Acknowledge statistical limitations honestly**. If a study was underpowered and failed to detect significant effects, this should be stated explicitly. "We cannot rule out modest effects" is more accurate than "We found no effect."

6. **Consider the costs of both error types** in the specific policy context when choosing significance levels and target power. The conventional $\alpha = 0.05$ and power = 0.80 are reasonable defaults but not appropriate in all situations.

Understanding Type I and Type II errors, and the trade-off between them, is essential for interpreting statistical results and making sound policy decisions. Every hypothesis test involves a choice about the balance between these error types, and the appropriate balance depends on the consequences of different types of mistakes in the specific policy context. Researchers and policymakers who understand these trade-offs can design better studies, interpret results more accurately, and make more informed decisions under uncertainty.

