# Introduction to hypothesis testing

The confidence intervals we constructed in previous sections help us quantify uncertainty around our estimates. They answer the question: "What is the plausible range of values for this parameter?" But policymakers often face a different kind of question -- one that requires a decision rather than an estimate. Does a new drug work better than existing treatments? Has a policy intervention improved outcomes? Do two countries differ meaningfully in their poverty rates? These questions demand not just a range of plausible values, but a formal framework for choosing between competing claims when the answer is uncertain.

Hypothesis testing provides this framework. Rather than asking "what is plausible," hypothesis testing asks "is this specific claim believable, or should we reject it based on the evidence?" Both approaches rely on the same statistical foundations -- the sampling distribution, standard errors and the t-distribution we studied earlier. In fact, as we will see in later sections, confidence intervals and hypothesis tests are mathematically equivalent, two sides of the same coin. For now, we turn our attention to the logic and application of hypothesis testing.

## The high stakes of statistical decisions

In November 2020, the United States Food and Drug Administration faced one of the most consequential regulatory decisions of the COVID-19 pandemic. Gilead Sciences had submitted data from a large clinical trial testing remdesivir, an antiviral drug, as a treatment for hospitalized COVID-19 patients {cite:p}`beigel2020remdesivir`. The trial enrolled 1'063 patients across multiple countries and randomly assigned them to receive either remdesivir or a placebo. The primary outcome was simple but critical: time to recovery.

The results showed a clear difference. Patients who received remdesivir recovered in a median of 10 days, compared to 15 days for those receiving the placebo. The question facing the FDA was not whether a difference existed in this particular sample -- it clearly did. The question was whether this difference reflected a real therapeutic effect or could be explained by chance variation in how patients were assigned to treatment groups.

This is the fundamental question that hypothesis testing addresses: **Is the observed difference real, or is it due to sampling variation?**

:::{admonition} Placeholder for Figure 8.1
:class: note
**Recovery curves: remdesivir vs placebo**

A line graph showing cumulative recovery rates over time (days 1-29) for two groups: remdesivir-treated patients (faster recovery, reaching ~70% by day 15) and placebo patients (slower recovery, reaching ~70% by day 22). The vertical separation between curves represents the treatment effect. The figure should show the median recovery times (10 days vs 15 days) with annotations, and indicate statistical significance $(p < 0.001)$.

*Source: Adapted from Beigel et al. (2020), New England Journal of Medicine*
:::

The statistical analysis of the trial data yielded a *p*-value less than 0.001. Based on this evidence, the FDA granted emergency use authorization for remdesivir {cite:p}`fda2020remdesivir`. The agency judged that the observed benefit was extremely unlikely to be due to chance alone and that the potential benefits outweighed the risks. This single statistical test influenced treatment decisions for millions of COVID-19 patients worldwide and drove billions of dollars in drug procurement.

The remdesivir decision illustrates why hypothesis testing matters in policy. The stakes were enormous: approving an ineffective drug would waste scarce resources and potentially expose patients to side effects without benefit (what statisticians call a Type I error). Conversely, failing to approve an effective treatment would deny patients a potentially life-saving therapy (a Type II error). The hypothesis testing framework provides a systematic way to navigate this uncertainty and make defensible decisions even when we cannot eliminate all doubt.

## What is hypothesis testing?

**Hypothesis testing** is a formal statistical procedure for choosing between two competing claims about a population parameter when we have only sample data and inevitable uncertainty. The procedure acknowledges from the outset that we can never be 100% certain of our conclusions -- sampling error is always present, and our sample might simply be unusual. Rather than seeking absolute proof, hypothesis testing quantifies the strength of evidence and provides a structured decision-making framework.

Several features distinguish hypothesis testing from the confidence interval approach:

1. **Binary decision structure**: Hypothesis testing forces us to choose between two mutually exclusive claims. Either we reject the "business as usual" claim (called the null hypothesis), or we fail to reject it. There is no middle ground in the formal decision, though as we will see, the strength of evidence varies continuously.

2. **Explicit error framework**: Hypothesis testing requires us to specify, in advance, what probability of error we are willing to tolerate. This makes the trade-offs explicit. We control the probability of one type of error (falsely rejecting a true null hypothesis) by setting a significance level, typically 5%.

3. **Focus on falsification**: Following the philosopher Karl Popper's logic of scientific inquiry, hypothesis testing is fundamentally about falsification rather than confirmation {cite:p}`popper1959logic`. We cannot prove that a policy intervention "works" in some absolute sense, but we can accumulate evidence against the claim that it has no effect.

4. **Standardized communication**: The language of hypothesis testing -- *p*-values, significance levels, null hypotheses -- provides a common vocabulary that allows researchers to communicate the strength of evidence in a standardized way. A *p*-value of 0.001 means the same thing whether we are testing a drug in Boston or evaluating a cash transfer program in Malawi.

Hypothesis testing does not, however, provide certainty. Even a highly significant result $(p < 0.001)$ does not prove that our research hypothesis is true. It tells us only that if the null hypothesis were true, we would very rarely observe data as extreme as what we actually observed. Three interpretations remain possible: the null hypothesis is false (our usual interpretation), or the null hypothesis is true and we observed a rare event, or our statistical model is wrong (assumptions violated). The hypothesis testing framework guides us toward the first interpretation but cannot eliminate the alternatives entirely.

## The fundamental question

At its core, every hypothesis test addresses the same basic question in different guises:

**If there were truly no effect (or no difference, or no relationship), what is the probability of observing a result as extreme as (or more extreme than) what we actually observed in our data?**

For the remdesivir trial, this translates to: "If the drug truly had no therapeutic effect, what is the probability that random assignment alone would produce a five-day difference in median recovery time?" The statistical analysis concluded: very small $(p < 0.001)$. Out of 1'000 hypothetical trials where remdesivir had no real effect, fewer than one would show a difference this large purely by chance.

This formulation is subtle and often misunderstood. We are not calculating the probability that the null hypothesis is true. We are calculating the probability of our data (or more extreme data) assuming the null hypothesis is true. The distinction matters enormously for correct interpretation, as we will explore in detail in the next section.

The question applies equally to diverse policy contexts:

- **Program evaluation**: A conditional cash transfer program in Kenya shows that school enrollment increased by 12 percentage points in treated villages. If the program truly had no effect, how likely would random variation produce a 12-point difference between treatment and control groups?

- **Economic policy**: Unemployment rates in Rwanda appear 2 percentage points lower after a job training initiative. If the initiative truly had no impact, how likely would we observe a two-point difference due to sampling variation and other random factors?

- **Public health**: Child malnutrition rates measured through the LSMS survey differ between regions receiving a nutrition intervention and comparison regions. If the intervention truly made no difference, how often would random sampling produce regional differences this large?

In each case, hypothesis testing provides a probability -- the *p*-value -- that quantifies how surprising our observed data would be under the "no effect" scenario. Small *p*-values indicate surprising data that cast doubt on the no-effect claim. Large *p*-values indicate unsurprising data that are compatible with no effect.

## Looking ahead: hypothesis testing in practice

In the sections that follow, we will formalize this intuitive logic. We will learn to:

- **Formulate hypotheses precisely** (Section 9): defining the null and alternative hypotheses, understanding why the null gets the benefit of the doubt and what this means for the burden of proof.

- **Understand *p*-values correctly** (Section 10): interpreting what *p*-values mean, what they do not mean and why they are both ubiquitous and controversial in scientific research.

- **Make formal decisions** (Section 11): choosing significance levels, applying decision rules and using precise statistical language to communicate results.

- **Navigate error trade-offs** (Section 12): understanding Type I and Type II errors, recognizing that we control one but not the other and thinking about which error is worse in different policy contexts.

- **Implement tests in STATA** (Section 13): conducting *t*-tests, interpreting output correctly and avoiding common pitfalls like selecting the wrong *p*-value from STATA's three-column output.

Throughout, we will use diverse examples from international policy contexts. The remdesivir trial provides our opening case, but we will also examine life satisfaction differences between European countries, program evaluations from developing economies and applications to household survey data from the Living Standards Measurement Study (LSMS). The LSMS dataset, collected by the World Bank in countries such as Ethiopia, Malawi, Nigeria, Tanzania and Uganda, will serve as our primary applied example. These nationally representative household surveys include rich information on poverty, education, health and livelihoods -- exactly the domains where policy analysts need to test hypotheses and make evidence-based decisions.

The connection to confidence intervals will become explicit when we demonstrate (Section 14) that the two approaches are mathematically equivalent. A 95% confidence interval that excludes zero leads to the same conclusion as a hypothesis test with $\alpha = 0.05$ that rejects the null hypothesis of no difference. They are not competing methods but complementary perspectives on the same underlying question: What can we conclude from uncertain data?

