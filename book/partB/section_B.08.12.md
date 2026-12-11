# The significance level $\alpha$

In the previous section, we learned that *p*-values provide a continuous measure of evidence against the null hypothesis. A *p*-value of 0.001 indicates very strong evidence, while a *p*-value of 0.45 provides weak evidence at best. But policy decisions often cannot remain suspended in this continuous space of probability -- regulators must decide whether to approve a new medication, governments must choose whether to scale up a program, and researchers must determine which findings to highlight in their reports.

This creates a practical problem: how do we translate continuous evidence into binary decisions? When is a *p*-value "small enough" to reject the null hypothesis?

## Why we need a decision threshold

Consider the remdesivir trial we discussed earlier {cite:p}`beigel2020remdesivir`. The FDA faced a stark choice: authorize emergency use of the drug or maintain the status quo. The study reported $p < 0.001$, indicating that if remdesivir truly had no effect, we would observe results this extreme in fewer than one out of 1,000 trials. This seemed like compelling evidence -- but where exactly should we draw the line?

What if the *p*-value had been 0.01 instead? Or 0.05? Or 0.10? At what point does the evidence become too weak to justify action? This question becomes even more complex when we remember a fundamental reality of sampling: **we can never be certain**.

Even with very small *p*-values, there remains a possibility that our sample is simply unusual. Even at 1% *p*-value, about 1 in 100 times we reject $H_0$ even though it is true! Our sample might just be one of those rare cases where chance alone produced an apparent effect.

This uncertainty is not a flaw in statistical methods -- it is an inescapable consequence of using samples to make inferences about populations. **We must allow for mistakes.** The question is not whether we might be wrong, but rather how much risk of error we are willing to accept.

### The need for explicit standards

Different policy contexts demand different levels of caution. When the Nigerian National Primary Health Care Development Agency evaluated the impact of a community health worker program on infant mortality, they faced high stakes. <!-- unclear source, check Olaniran et al. 2019 BMJ Glob Health doi 10.1136/bmjgh-2019-001388 or Lassi & Bhutta 2015 Cochrane review on community-based packages --> A Type I error (falsely concluding the program works) could lead to scaling up an ineffective intervention, wasting scarce resources. A Type II error (failing to detect a real effect) could mean missing an opportunity to save lives.

In contrast, when researchers conduct exploratory analyses of Living Standards Measurement Study data to identify promising relationships for future investigation, they might tolerate more risk of false positives to avoid overlooking potentially important patterns.

Without an explicit standard for "how small is small enough," different analysts examining the same data might reach different conclusions. A researcher looking for strong evidence might reject only *p*-values below 0.01, while another might use 0.10 as their threshold. This inconsistency undermines the transparency and reproducibility that scientific research requires.

## Definition and common values

The **significance level**, denoted by the Greek letter **$\alpha$** (alpha), provides this explicit standard. It represents the critical *p*-value below which we will reject the null hypothesis -- the threshold for our "tolerable chance of mistake".

More formally, $\alpha$ is the probability of committing a Type I error: falsely rejecting a true null hypothesis. When we set $\alpha = 0.05$, we are saying: "We are willing to incorrectly reject the null hypothesis 5% of the time when it is actually true."

### The conventional values

Three values of $\alpha$ appear most commonly in practice:

**$\alpha = 0.05$ (5%)**: This is the most widely used significance level across research fields. It represents a moderate balance between the risk of false positives and the power to detect real effects. When you see a study report "statistically significant at the 5% level" or "$p < 0.05$," this threshold is being applied.

**$\alpha = 0.01$ (1%)**: This more conservative threshold is used when the costs of a Type I error are particularly high. Medical research evaluating new treatments, particularly those with potential side effects, often uses this stricter standard. It reduces the risk of falsely claiming an effect exists, but also makes it harder to detect real effects (reducing statistical power).

**$\alpha = 0.10$ (10%)**: This more liberal threshold appears primarily in exploratory research, where investigators are searching for patterns worthy of further investigation rather than making definitive claims. Development economists conducting preliminary analyses of survey data might use this threshold to identify relationships deserving of more rigorous study.

:::{admonition} The 0.05 convention
:class: note

The widespread use of $\alpha = 0.05$ traces back to Ronald Fisher's work in the 1920s. In his 1926 book *The Arrangement of Field Experiments*, Fisher suggested 0.05 as a convenient threshold, noting that it corresponded to roughly two standard deviations from the mean in a normal distribution {cite:p}`fisher1926arrangement`.

What began as a rule of thumb hardened into an ironclad convention. Today, many journals and funding agencies treat $p < 0.05$ as a requirement for publication or support, despite Fisher's own warnings against such rigid application. As we will discuss later, this mechanical application of the 0.05 threshold has contributed to serious problems in scientific research, including p-hacking and publication bias.
:::

### Context should determine $\alpha$

The choice of significance level should depend on the specific context, not blind convention. Consider three scenarios:

**Pharmaceutical regulation in Bangladesh**: When the Directorate General of Drug Administration evaluates whether to approve a new antibiotic, a Type I error (approving an ineffective drug) wastes resources and may delay access to better treatments. However, a Type II error (rejecting an effective drug) could deprive patients of a beneficial treatment. The relative costs of these errors depend on the severity of the disease, availability of alternatives, and drug safety profile. For a treatment targeting a disease with no current cure, regulators might accept $\alpha = 0.10$, while for a drug in a crowded therapeutic class, $\alpha = 0.01$ might be more appropriate.

**Educational interventions in Uganda**: Researchers evaluating a new teacher training program face different trade-offs. <!-- citation needed, possibly Kerwin & Thornton, Teacher training and learning in {{Uganda}}: {{Evidence}} from a randomized --> Scaling up an ineffective program wastes education resources, but failing to scale up an effective one means missing an opportunity to improve learning outcomes. If the intervention is expensive, a conservative $\alpha = 0.01$ might be warranted. If it is low-cost and easily reversible, $\alpha = 0.10$ might be acceptable for an initial decision, with more rigorous evaluation to follow.

**Environmental monitoring in Indonesia**: When testing whether industrial discharge exceeds pollution limits, the costs of errors are asymmetric {cite:p}`greenstone2014environmental`. A false alarm (Type I error) imposes unnecessary costs on industry. Missing actual pollution (Type II error) harms public health and ecosystems. The precautionary principle in environmental policy often argues for erring on the side of caution, suggesting $\alpha = 0.10$ or even higher might be appropriate.

**[PLACEHOLDER: Table 12.1 -- Significance levels in different policy contexts]**

| Policy Context | Typical $\alpha$ | Justification | Example |
|----------------|-----------|---------------|---------|
| Pharmaceutical approval | 0.01 | High cost of false approval | New tuberculosis treatment in Tanzania |
| Program evaluation (high cost) | 0.05 | Balanced considerations | Cash transfer program in Malawi |
| Exploratory research | 0.10 | Generating hypotheses | LSMS data analysis |
| Environmental regulation | 0.10 | Precautionary principle | Water quality monitoring in Ghana |

## Making decisions with $\alpha$

Once we have chosen an appropriate significance level, the decision rule becomes straightforward:

- **If *p*-value $< \alpha$**: Reject $H_0$ (we say the result is "statistically significant at the $\alpha$ level")
- **If *p*-value $\geq \alpha$**: Fail to reject $H_0$ (the result is "not statistically significant at the $\alpha$ level")

This binary rule should not obscure the continuous nature of evidence. A *p*-value of 0.049 is not fundamentally different from 0.051, even though one falls on either side of the conventional $\alpha = 0.05$ threshold. We should report the actual *p*-value (or at minimum, report $p < 0.001$, $p < 0.01$, $p < 0.05$, or $p > 0.05$) rather than simply declaring results "significant" or "not significant."

### Language precision matters

The language we use when reporting hypothesis test results carries specific statistical meaning. Precision here is not pedantry -- imprecise language leads to misunderstanding and misuse of statistical results.

**Correct language**:
- "We reject the null hypothesis at the 5% significance level"
- "We fail to reject the null hypothesis"
- "The data provide evidence against the null hypothesis"
- "The results are statistically significant at $\alpha = 0.05$"

**Incorrect language to avoid**:
- "We accept the null hypothesis" -- We never "accept" $H_0$; we merely fail to find sufficient evidence against it
- "We accept the alternative hypothesis" -- We reject $H_0$ or fail to reject it; we do not "accept" $H_a$
- "The results prove the treatment works" -- Statistics provide evidence, never proof
- "The null hypothesis is true/false" -- The hypothesis is either true or false (we just don't know which); our test makes a decision, not a determination of truth

The distinction between "failing to reject $H_0$" and "accepting $H_0$" is more than semantic. As the saying goes: **"Absence of evidence is not evidence of absence."** When we fail to reject the null hypothesis, we have not demonstrated that there is no effect -- we have simply failed to find convincing evidence of an effect. This could be because no effect exists, or because our study lacked sufficient power to detect a real effect.

### Revisiting the Denmark-Netherlands comparison

Let us apply these concepts to the life satisfaction comparison between Denmark and the Netherlands that we introduced earlier. Recall that we hypothesized Denmark would have higher life satisfaction than the Netherlands, giving us:

- $H_0: \mu_{\text{Denmark}} = \mu_{\text{Netherlands}}$ (life satisfaction is the same)
- $H_a: \mu_{\text{Denmark}} > \mu_{\text{Netherlands}}$ (Denmark has higher life satisfaction, one-tailed)

The STATA output gave us three *p*-values for different alternative hypotheses:
- Left-tailed: $p = 0.0000$
- Two-tailed: $p = 0.0000$
- Right-tailed: $p = 1.0000$

For our specific alternative hypothesis (Denmark higher), we use the right-tailed *p*-value: $p = 1.0000$.

If we set $\alpha = 0.05$, our decision rule tells us: since $p = 1.0000 > 0.05$, we **fail to reject $H_0$**. We do not have sufficient evidence to conclude that life satisfaction in Denmark exceeds that in the Netherlands.

However, notice that the two-tailed test gives $p < 0.0001$. This tells us that Denmark and the Netherlands definitely differ in life satisfaction -- we just got the direction wrong! The Netherlands actually has higher life satisfaction than Denmark (mean 1.537 vs 1.277 on a scale where lower numbers indicate higher satisfaction).

This example illustrates an important lesson: **always examine the actual data, not just the *p*-value**. If we had looked only at the *p*-value without checking which country had the higher mean, we would have missed the fact that our hypothesis was directionally incorrect.

:::{admonition} Common pitfall: mechanical application of $\alpha = 0.05$
:class: warning

The conventional $\alpha = 0.05$ threshold creates a dangerous temptation to treat statistical significance as a binary property: $p = 0.049$ gets reported as an important finding, while $p = 0.051$ gets dismissed or buried. This mechanical application ignores several crucial considerations:

1. **The continuous nature of evidence**: A *p*-value of 0.049 provides essentially the same evidence as 0.051
2. **Effect size matters more than statistical significance**: With large samples, trivial effects become "significant"
3. **Context determines acceptable error rates**: $\alpha = 0.05$ is not universally appropriate
4. **Multiple testing inflates error rates**: Conducting 20 tests at $\alpha = 0.05$ gives a ~64% chance of at least one false positive

We will return to these issues when we discuss practical vs statistical significance (Section 25) and common pitfalls (Section 26).
:::

### The relationship between $\alpha$ and confidence intervals

We noted in the previous section that confidence intervals and hypothesis tests are mathematically equivalent. This equivalence extends to the significance level: **a hypothesis test at significance level $\alpha$ corresponds to a confidence interval at confidence level $(1 - \alpha)$**.

Specifically:
- A hypothesis test at $\alpha = 0.05$ (two-tailed) corresponds to a 95% confidence interval
- A hypothesis test at $\alpha = 0.01$ (two-tailed) corresponds to a 99% confidence interval
- A hypothesis test at $\alpha = 0.10$ (two-tailed) corresponds to a 90% confidence interval

This means we can perform a hypothesis test by checking whether the hypothesized value falls inside or outside the corresponding confidence interval. If a 95% confidence interval for the difference between two means excludes zero, we would reject $H_0: \mu_1 = \mu_2$ at $\alpha = 0.05$ (two-tailed).

For our Denmark-Netherlands example, the 95% confidence interval for the difference in means is [-0.308, -0.212]. This interval excludes zero, confirming that we reject the null hypothesis of equal means at $\alpha = 0.05$ (two-tailed). The interval lies entirely below zero, telling us that Denmark's mean is lower (worse life satisfaction on this scale) than the Netherlands' mean.

### What you control and what you don't

Understanding the significance level helps clarify what is within your control as a researcher and what is not:

**You control**:
- The significance level $\alpha$ (typically set before seeing the data)
- The probability of Type I error (equal to $\alpha$)
- How conservative or liberal your test will be

**You do not directly control**:
- The *p*-value (determined by your data)
- The probability of Type II error $\beta$ (determined by effect size, sample size, and $\alpha$)
- Whether the null hypothesis is actually true or false

As we will discuss in the next section on Type I and Type II errors, choosing $\alpha$ involves an inevitable trade-off. Decreasing $\alpha$ makes us less likely to falsely reject a true null hypothesis (Type I error), but simultaneously makes us more likely to fail to reject a false null hypothesis (Type II error). There is no way to minimize both error rates simultaneously without increasing sample size or accepting weaker statistical power.

