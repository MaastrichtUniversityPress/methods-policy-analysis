# Chapter summary and connections

This chapter introduced the two fundamental approaches to statistical inference: confidence intervals and hypothesis testing. Together, these tools enable you to quantify uncertainty, make evidence-based decisions, and communicate statistical findings credibly in policy contexts. The chapter emphasized honest acknowledgment of uncertainty, precise use of statistical language, and the critical distinction between statistical significance and practical importance.

## Core concepts: what you should take away

### Confidence intervals: quantifying uncertainty

Point estimates alone are insufficient for policy decisions. When you report that average household expenditure is 45,200 local currency units, this single number hides the inevitable sampling variability. **Confidence intervals** provide the essential context: "We are 95% confident that mean expenditure lies between 43,500 and 46,900 units."

Three key insights about confidence intervals:

**First, interpret them correctly.** A 95% confidence interval does not mean "there is a 95% probability the true value is in this range." The population parameter is fixed (though unknown); the interval varies across samples. The correct interpretation: "If we repeated this procedure many times, 95% of the intervals we construct would contain the true parameter." This subtle distinction matters when communicating to policymakers who may misunderstand probability statements.

**Second, understand what determines interval width.** Three factors control precision: sample size (larger $n$ yields narrower intervals, but the relationship is $\sqrt{n}$, so quadrupling the sample halves the margin of error), population variability (more heterogeneous populations produce wider intervals, generally beyond your control), and confidence level (higher confidence requires wider intervals). These trade-offs are inescapable -- you cannot have high confidence and narrow intervals with small samples from variable populations.

**Third, use the t-distribution when $\sigma$ is unknown** -- which means nearly always in policy research. When we estimate both the population mean and the population standard deviation from sample data, the normal distribution understates our uncertainty. The t-distribution has thicker tails that properly account for this additional uncertainty, particularly with small samples. Modern statistical software uses t-distributions by default, and you should too.

### Hypothesis testing: making decisions under uncertainty

Where confidence intervals answer "what is plausible?", hypothesis tests answer "is this specific claim believable, or should we reject it?" The hypothesis testing framework formalizes decision-making when uncertainty is unavoidable and stakes are high -- from drug approvals to program evaluations.

Five essential principles of hypothesis testing:

**First, the null hypothesis gets the benefit of the doubt.** Following the logic of falsification, we assume "no effect" ($H_0$) until strong evidence contradicts this assumption. The burden of proof falls on those claiming an effect exists. This conservative approach protects against accepting weak evidence and wasting resources on ineffective interventions.

**Second, *p*-values measure surprise, not importance.** The *p*-value answers: "If $H_0$ were true, how often would we observe data this extreme (or more extreme) due to random chance alone?" Small *p*-values $(p < 0.05)$ indicate data that would be surprising under $H_0$, providing evidence against the null hypothesis. But *p*-values do not tell you whether $H_0$ is true, whether an effect is large, or whether findings matter for policy. They measure only the strength of evidence against $H_0$.

**Third, Type I and Type II errors are inevitable.** Type I errors (rejecting a true $H_0$) occur when we conclude an effect exists when it does not. Type II errors (failing to reject a false $H_0$) occur when we miss a real effect. You control Type I error rates by setting $\alpha$ (typically 0.05), but you cannot simultaneously minimize both error types -- moving the decision threshold in one direction increases one error while decreasing the other. The appropriate balance depends on the relative costs of these errors in your specific policy context.

**Fourth, directionality matters.** Two-tailed tests detect differences in either direction and are more conservative (default for most policy questions). One-tailed tests focus on effects in a specified direction and have more power to detect such effects, but cannot detect effects in the opposite direction. Choose based on your research question, not on which test makes *p*-values smaller.

**Fifth, precise language is non-negotiable.** Never say "accept $H_0$" (you only "fail to reject" it), never claim results "prove" anything (you have "evidence" that is more or less strong), and never confuse statistical significance with practical importance. Small differences can be "highly significant" with large samples; important differences may not reach significance with underpowered studies.

### The mathematical equivalence

Confidence intervals and hypothesis tests are not separate techniques. They are mathematically equivalent approaches to the same inferential question, both using the same t-distribution, the same standard errors, and the same critical values. If a 95% confidence interval excludes a specific value, a hypothesis test at $\alpha = 0.05$ will reject that value as implausible. If the confidence interval includes the value, the hypothesis test will fail to reject it.

This equivalence is powerful: when you construct a confidence interval, you have simultaneously conducted hypothesis tests for all possible parameter values. Values inside the interval are plausible (would not be rejected); values outside are implausible (would be rejected).

Use confidence intervals when you need to communicate both magnitude and uncertainty to policymakers. Use hypothesis tests when decisions hinge on specific thresholds or when formalizing the error framework is valuable. Best practice: report both. The confidence interval shows "how much?"; the hypothesis test provides a formal decision about a specific claim. Together they give the complete picture.

## Practical considerations for real-world inference

Statistical tools only work when their assumptions hold. Three critical assumptions underlie t-based inference:

**Independence** is the most critical assumption. Violations seriously distort results. Check that you have random sampling or randomized assignment, and verify that observations are not clustered (students within schools, households within villages) unless you use methods that account for clustering.

**Normality or adequate sample size** ensures the sampling distribution is approximately normal. With $n \geq 30$, the Central Limit Theorem typically ensures this holds even if the population distribution is not normal. With smaller samples, check the distribution visually (histograms, normal probability plots). If severely skewed or contaminated by extreme outliers, consider transformations, non-parametric alternatives, or collecting more data.

**Equal variances** (for pooled two-sample *t*-tests) is often unnecessary. Default to Welch's *t*-test (unequal variances) unless you have strong theoretical reasons to assume equal variances. The unequal variance approach is more robust and imposes minimal power cost.

When assumptions fail, statistical tools become unreliable and conclusions treacherous. Do not proceed blindly -- learn appropriate methods for the specific violation (multilevel models for clustered data, robust standard errors for heteroskedasticity, transformations for severe skewness), consult a statistician, or acknowledge that standard methods may not apply to your data.

### Statistical vs practical significance

With large samples, trivial effects achieve statistical significance. A government program might reduce poverty by 0.01 percentage points $(p < 0.001)$ -- highly significant statistically, but meaningless for policy. With small samples, important effects may not reach significance. A training program might raise wages by 15% $(p = 0.08)$ -- not "significant" at conventional levels, but potentially transformative for participants if the effect is real.

Always examine effect sizes and confidence intervals, not just *p*-values. Report the actual magnitude of differences with units and context. Discuss whether observed effects are large enough to matter for the decision at hand. Consult domain experts about the minimum detectable effect size (MDES) that would justify action. Use power analysis to ensure studies are large enough to detect meaningful effects, but not so large that they detect trivial ones.

The goal is not to maximize statistical significance but to obtain **sufficient precision for the decision at hand, at reasonable cost.** A wide confidence interval may be "too imprecise" for one application but perfectly adequate for another. Always ask: What precision do we need to inform this particular policy choice?

## Looking forward: connections to regression and causal inference

The concepts developed in this chapter form the foundation for the remainder of Part B and for applied policy analysis in Part D.

### To Chapter B.9: Regression analysis

Hypothesis tests and confidence intervals extend directly to regression analysis, where you will estimate relationships between variables rather than simply comparing group means:

- **Hypothesis tests for regression coefficients** use the same t-distribution logic to test whether a slope differs from zero (is there a relationship?) or from other values. The null hypothesis $H_0: \beta = 0$ tests whether $X$ has any relationship with $Y$. The mechanics are identical to testing whether a mean equals zero.

- **Confidence intervals for slopes** quantify uncertainty about the strength of relationships. Where this chapter asked "what is the plausible range for the mean?", regression asks "what is the plausible range for the effect of $X$ on $Y$?" The construction and interpretation are directly analogous.

- **Multiple testing considerations** become more pressing in regression. When you include five predictors in a model, you conduct five hypothesis tests simultaneously. The probability that at least one appears "significant" purely by chance increases. You will need to interpret patterns of evidence, not mechanical significance cutoffs.

- **Assumptions checking extends** from single samples to regression contexts. Instead of checking whether $Y$ is normally distributed, you will check whether regression residuals are normally distributed. Instead of checking independence of observations, you will check for autocorrelation and clustering. The principles are the same; the implementation becomes more complex.

The core logic remains unchanged: you use sample data to estimate population parameters, quantify uncertainty with standard errors and t-distributions, and make inferences while acknowledging the risk of error. What changes is the complexity of the parameter being estimated (a relationship rather than a mean) and the increased importance of assumption checking.

### To Part D: Causal inference and program evaluation

The statistical tools in this chapter enable you to detect whether differences or relationships exist. Part D addresses a harder question: does a program **cause** observed outcomes, or are other factors responsible?

- **Internal validity questions** determine whether your hypothesis test actually measures what you think it measures. Finding that treatment and control groups differ significantly $(p < 0.001)$ does not prove the treatment caused the difference if groups were not comparable at baseline. Part D examines threats to internal validity (selection bias, confounding, measurement error) and how design choices (randomization, difference-in-differences, regression discontinuity) address these threats.

- **External validity questions** ask whether findings from your sample generalize to other contexts. Your confidence interval accurately reflects uncertainty about the parameter in the population you sampled, but does the parameter estimated in rural Tanzania apply in urban Kenya? Part D examines how to assess generalizability and when local evidence can inform broader policy.

- **Effect heterogeneity** complicates the "does it work?" question. A program may significantly improve outcomes on average (reject $H_0$: mean effect = 0) while helping some groups and harming others. Part D explores subgroup analysis, heterogeneous treatment effects, and how to move beyond average effects to understand for whom and under what conditions interventions work.

The hypothesis testing framework you learned here provides the statistical foundation for causal inference, but causal inference requires additional conceptual tools (counterfactuals, potential outcomes, identification strategies) that Part D will develop. Think of this chapter as teaching you to determine whether groups differ; Part D teaches you to determine whether observed differences reflect causal effects.

### To policy practice: evidence-based decision-making

Perhaps most importantly, this chapter prepares you for the reality of policy analysis: decisions must be made under uncertainty, evidence is rarely definitive, and how you communicate statistical findings affects whether policymakers use them appropriately.

- **Communicating uncertainty honestly** builds credibility. Policymakers do not expect certainty -- they face uncertainty daily in far less structured forms. What they need is clear communication about what the evidence shows, how strong that evidence is, and what remains uncertain. Use confidence intervals to show the range of plausible impacts. Explain *p*-values in plain language: "If the program had no effect, we would rarely see a difference this large, so we have good evidence it worked." Acknowledge limitations forthrightly.

- **Distinguishing statistical evidence from policy decisions** prevents misuse of statistical tools. A hypothesis test can tell you whether employment rates differ significantly between regions $(p = 0.002)$, but it cannot tell you whether regional disparities justify redistributive policy. Statistics quantify what is; policy decisions require normative judgments about what should be. Your role is to provide the best possible statistical evidence and to explain its limitations, not to make policy decisions on statistical grounds alone.

- **Managing expectations about precision** prevents disappointment and builds realistic timelines. The square root relationship between sample size and precision (doubling precision requires quadrupling sample size) means that very narrow confidence intervals are expensive. Help policymakers understand these trade-offs early in study design: "With 500 observations, we can estimate average income within $\pm4{,}000$ shillings at 95% confidence. Achieving $\pm2{,}000$ shillings would require 2,000 observations and triple the survey cost."

## What was not covered (and where to find it)

This chapter focused on inference for means using t-based methods -- the foundation that applies most broadly in policy research. Several extensions and specialized topics were not developed here but are important for comprehensive statistical literacy:

**Tests for proportions** extend hypothesis testing to binary outcomes (vaccination coverage, program participation, poverty headcount rates). The logic is identical, but formulas differ because proportions follow binomial distributions rather than normal distributions. For single proportions, the test statistic is $Z = (\hat{p} - p_0) / \text{SE}$, where SE uses the null hypothesis value. For comparing two proportions, use a pooled proportion under $H_0$. With small samples, exact binomial tests are more appropriate than normal approximations.

**Chi-square tests** evaluate relationships between categorical variables. Chi-square goodness-of-fit tests assess whether observed category frequencies match expected patterns (does jury composition match community demographics?). Chi-square tests of independence assess whether two categorical variables are related (is vaccination status independent of urban/rural residence?). These tests are omnibus tests -- they detect association but do not specify the pattern. Always examine the actual proportions alongside the test result.

**Non-parametric tests** provide alternatives when normality assumptions fail. The Wilcoxon rank-sum test (Mann-Whitney U) compares two independent groups using ranks rather than means, making it robust to outliers and skewness. The Wilcoxon signed-rank test handles paired data. The Kruskal-Wallis test extends to more than two groups. These tests sacrifice power when normality holds but gain robustness when it does not -- a useful trade-off when distributional assumptions are questionable.

**Paired vs independent comparisons** distinguish between two fundamentally different designs. Paired tests (before-after measurements, matched pairs, crossover designs) account for within-unit correlation and are more powerful than independent tests for the same data. Analyzing paired data as independent wastes information and loses power; analyzing independent data as paired violates assumptions and invalidates results. The correct test depends entirely on the study design, not on statistical preference.

**Modern challenges in big data and algorithmic decision-making** were not addressed. As administrative data, sensor data, and digital traces become increasingly available for policy analysis, new challenges emerge: multiple testing with thousands of variables, algorithmic bias when machine learning models inform resource allocation, privacy concerns when linking individual-level datasets, and the ecological fallacy when micro-level patterns do not aggregate to macro-level conclusions. These topics belong to advanced courses in computational social science and data ethics.

For most policy analysis involving household surveys, program evaluations, or monitoring and evaluation systems, the methods in this chapter -- *t*-tests, confidence intervals, and the principles of hypothesis testing -- provide the essential foundation. Extensions to proportions, categorical data, and non-parametric methods follow the same logical framework with different distributional assumptions. More specialized topics are available in advanced statistics courses and domain-specific methodological literature.

## Final reflection: inference as disciplined uncertainty

The most important lesson from this chapter may be the least technical: **statistical inference is not about achieving certainty, but about reasoning carefully under unavoidable uncertainty.**

Every confidence interval acknowledges that we do not know the true parameter value -- we can only identify a plausible range. Every hypothesis test acknowledges that we cannot prove hypotheses true or false -- we can only accumulate evidence and accept some risk of error. This honest acknowledgment of uncertainty is not a weakness of statistical methods; it is their greatest strength.

Contrast this with unquantified claims: "The program worked" (based on what evidence? how confident are we?), "poverty has declined" (by how much? with what precision?), "vaccination coverage is adequate" (compared to what benchmark? allowing for sampling error?). Statistical inference forces us to be explicit about the evidence supporting such claims, to quantify our uncertainty, and to specify the probability that we might be wrong.

This disciplined approach to uncertainty is precisely what evidence-based policy requires. Policymakers must act despite incomplete information, and they need tools that honestly communicate both what the data show and what remains unknown. The methods in this chapter provide those tools. Master them not as a collection of formulas to memorize, but as a systematic framework for reasoning about evidence, quantifying uncertainty, and communicating findings with integrity.

The t-distribution, *p*-values, and confidence intervals are merely tools. The real skills this chapter develops are conceptual: understanding the difference between statistical and practical significance, recognizing that absence of evidence is not evidence of absence, distinguishing between estimation and decision-making, and communicating statistical findings clearly to non-specialist audiences without oversimplifying or overstating conclusions.

These skills will serve you throughout your career as a policy analyst, whether you are designing household surveys in developing countries, evaluating social programs, monitoring development indicators, or translating research findings for government officials. The specific tests and formulas may fade from memory, but the habit of reasoning carefully about evidence under uncertainty -- quantifying what you know, acknowledging what you do not, and communicating both honestly -- is the foundation of credible policy analysis.

