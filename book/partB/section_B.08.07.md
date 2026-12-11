# Hypothesis tests: from estimation to decision-making

## A new question emerges

In the previous section, you estimated that rural adults in Uganda have completed an average of 4.4 to 5.2 years of formal schooling. This confidence interval answered an important question: "What is the plausible range for average educational attainment in rural Uganda?"

But policy questions often require a different form of answer. Imagine that Uganda's Ministry of Education has set a target: by 2020, the average adult in rural areas should have completed at least five years of schooling, equivalent to completing primary cycle one. Your confidence interval of [4.44, 5.16] years includes the target value of five years, but it also includes values below the target.

The minister asks you directly: "Have we met our target? Can we confidently say that rural adults have completed five years of schooling on average, or should we conclude that we have fallen short?"

This question requires more than a range estimate. It requires a decision between two competing claims:
- **Claim 1:** The average is at least five years (target met)
- **Claim 2:** The average is less than five years (target not met)

This is the domain of hypothesis testing. Where confidence intervals answer "what is plausible?", hypothesis tests answer "is this specific claim plausible, or should we reject it based on our evidence?"

## When decisions carry high stakes

Policy decisions informed by statistical evidence often carry extraordinary stakes. Consider a recent example that illustrates why we need formal procedures for choosing between competing claims.

In early 2020, as the COVID-19 pandemic overwhelmed hospitals worldwide, researchers at the National Institute of Allergy and Infectious Diseases in the United States launched a large randomized trial to evaluate remdesivir, an antiviral medication {cite:p}`beigel2020remdesivir`. The trial enrolled 1'063 hospitalized patients across multiple countries, randomly assigning half to receive remdesivir and half to receive a placebo.

The primary outcome was time to recovery. Patients in the remdesivir group recovered after a median of 10 days, compared to 15 days in the placebo group. This difference appears substantial, but the researchers faced a critical question: Could this five-day difference be explained by chance variation in the two groups, or does it provide convincing evidence that remdesivir actually accelerates recovery?

The stakes could not be higher:
- If remdesivir truly works and we fail to approve it, thousands of patients will suffer longer hospitalizations and some will die who could have been saved
- If remdesivir does not actually work and we approve it anyway, healthcare systems will spend billions on an ineffective treatment, and patients will be exposed to potential side effects for no benefit

Neither error is acceptable, yet some risk of error is inevitable when we use sample data to make decisions about populations. We need a formal framework that quantifies this evidence and acknowledges our uncertainty explicitly.

The researchers conducted a hypothesis test and reported a *p*-value less than 0.001, indicating very strong evidence that the difference is real rather than due to chance {cite:p}`beigel2020remdesivir`. Based partly on this evidence, the US Food and Drug Administration granted emergency authorization for remdesivir. Similar regulatory agencies worldwide made the same decision.

This example illustrates why hypothesis testing matters in policy research. Sometimes we cannot simply report a range of plausible values and leave the decision to others. We must take a position: does the evidence support or contradict a specific claim? The hypothesis testing framework provides a principled way to make such decisions while acknowledging the inevitable risk of error.

## Two complementary approaches to inference

Confidence intervals and hypothesis tests are not separate techniques that apply to different problems. They are two perspectives on the same underlying statistical framework, both drawing on the sampling distribution and the t-distribution you have already studied.

**Confidence intervals answer:** "What is the range of plausible values for this parameter?"

This approach emphasizes estimation. When the Ministry of Education asks "How many years of schooling do rural adults have?", a confidence interval provides a direct answer: probably between 4.4 and 5.2 years. The interval quantifies both our best estimate and our uncertainty. It acknowledges that we cannot pinpoint the exact population value, but we can identify a range that likely contains it.

**Hypothesis tests answer:** "Is a specific value plausible, or should we reject it as inconsistent with our data?"

This approach emphasizes decision-making. When the Ministry asks "Have we met our target of five years?", a hypothesis test evaluates whether the data are compatible with this specific claim. If the sample mean and the claimed value are far apart -- too far to be reasonably explained by sampling variability -- we reject the claim. If they are close enough to be compatible with normal sampling variation, we cannot reject the claim.

Both approaches use exactly the same information:
- The sample mean ($\bar{x}$) as our point estimate
- The standard error $(s/\sqrt{n})$ as our measure of precision
- The t-distribution to account for uncertainty when we estimate the population standard deviation from the sample

The mathematical machinery is identical. What differs is the question we ask and how we frame the answer.

## The mathematical connection

The deep connection between confidence intervals and hypothesis tests becomes clear when we apply both approaches to the same question.

**Using a confidence interval:**

Our 95% confidence interval for mean education in rural Uganda is [4.44, 5.16] years. This interval includes 5.0 years, meaning that five years is a plausible value for the population mean. We cannot rule it out based on our sample evidence.

**Using a hypothesis test:**

We could formally test the claim that the population mean equals five years. If we conduct this test at the standard significance level of $\alpha = 0.05$ (a 5% tolerance for error), we would compare our sample mean of 4.8 years to the claimed value of 5.0 years, accounting for sampling variability.

Here is a crucial insight: **if a value falls inside our 95% confidence interval, a hypothesis test at $\alpha = 0.05$ will fail to reject that value as implausible**. Conversely, if a value falls outside our 95% confidence interval, a hypothesis test at $\alpha = 0.05$ will reject it.

This is not a coincidence. Both procedures use the same critical value from the t-distribution (approximately 1.96 for large samples at 95% confidence and $\alpha = 0.05$). They ask mathematically equivalent questions from different angles.

Return to the Uganda example. Suppose the Ministry's target had been 6.0 years instead of 5.0 years. Our confidence interval [4.44, 5.16] excludes 6.0. This tells us immediately that a hypothesis test would reject the claim that the population mean is 6.0 years. The sample evidence is incompatible with that claim.

This equivalence is powerful. When you construct a confidence interval, you have simultaneously conducted hypothesis tests for all possible parameter values. Values inside the interval are plausible (would not be rejected); values outside the interval are implausible (would be rejected).

## When to use each approach

Given that confidence intervals and hypothesis tests are mathematically equivalent, why do we need both? When should you emphasize one approach over the other?

**Use confidence intervals when:**

- You want to communicate both the magnitude of an effect and your uncertainty about it. Policymakers often need to know not just whether something is different from zero, but how large that difference is. A confidence interval for the effect of a training program on wages tells you whether the effect could plausibly be 5%, 10%, or 15%, which matters for cost-benefit decisions.

- You are exploring a question without a specific threshold or target in mind. When estimating unemployment rates, poverty rates, or average income, you typically want to know the plausible range rather than testing against a specific value.

- You need to communicate with non-technical audiences. Confidence intervals are often easier to explain than *p*-values and hypothesis tests. "We estimate poverty has declined by between 3% and 7%" is more accessible than "We reject the null hypothesis of no change at $p < 0.01$."

**Use hypothesis tests when:**

- A specific decision hinges on whether a value exceeds (or falls below) a critical threshold. Drug approval requires demonstrating that treatment is better than placebo. Budget rules might require showing that a program's benefits exceed its costs. Accountability frameworks might require demonstrating that a target was met.

- You need to formalize the decision process and make the risk of error explicit. Hypothesis tests force you to specify an acceptable error rate ($\alpha$) and acknowledge that some risk of incorrect decisions is inevitable. This transparency is valuable in high-stakes contexts.

- You are testing theoretical predictions. Scientific research often derives specific predictions from theory: "If theory $X$ is correct, we should observe $Y$." Hypothesis tests evaluate whether the data are compatible with these predictions.

- Your field or audience expects *p*-values. In many research communities, reporting hypothesis tests and *p*-values is standard practice. Deviating from these norms may make your work harder to publish or less credible to specialist audiences.

**Best practice: report both**

In professional policy research, you will often report both confidence intervals and hypothesis tests. The confidence interval emphasizes the magnitude and precision of your estimate. The hypothesis test provides a formal decision regarding a specific claim. Together, they give policymakers a complete picture: not just "is there an effect?" but also "how large is the effect, and how certain are we?"

Consider how you might report the Uganda education findings to the Ministry:

> Based on a sample of 384 rural adults, we estimate that average educational attainment is 4.8 years, with a 95% confidence interval of [4.44, 5.16] years. This falls slightly short of the five-year target, though the difference is small and the confidence interval includes the target value. A formal hypothesis test does not provide sufficient evidence to conclude that the target has been met $(p = 0.28)$, but neither does it provide evidence that we have fallen substantially short. The data are consistent with rural adults having completed approximately five years of schooling, give or take several months.

This presentation combines estimation (the confidence interval) with formal decision-making (the hypothesis test), and interprets both in plain language that acknowledges uncertainty honestly.

## Looking ahead: the logic of hypothesis testing

The next several sections develop the hypothesis testing framework in detail. You will learn:
- How to formulate competing hypotheses (the null and alternative)
- How to interpret *p*-values correctly (and avoid common misinterpretations)
- How to choose a significance level that reflects acceptable error risk
- How to distinguish between one-tailed and two-tailed tests
- How to understand the inevitable trade-off between Type I and Type II errors
- How to implement hypothesis tests in STATA and interpret the output

The conceptual foundation remains the same: we use the sampling distribution to determine how much variation we expect in sample means due to chance alone. When our observed sample mean is far from a claimed value -- farther than we would expect from chance variation -- we have evidence against that claim. The formalism of hypothesis testing quantifies exactly what "far enough" means and forces us to acknowledge the risk that we might be wrong.

As you work through the next sections, remember that hypothesis testing is not a separate topic from confidence intervals. Both approaches build on the same statistical theory you have already studied. Both acknowledge that samples vary and that uncertainty is inevitable. Both provide principled ways to use imperfect sample data to draw conclusions about populations.

The power of statistical inference lies not in certainty -- we will never be certain -- but in our ability to quantify uncertainty and make the best decisions possible given incomplete information. This is precisely the situation policymakers face every day. Learning to reason clearly about evidence and uncertainty in the face of high stakes is perhaps the most important skill this chapter can teach you.

