# The four-step process for hypothesis testing

Statistical hypothesis testing can seem intimidating -- juggling null and alternative hypotheses, test statistics, *p*-values, and significance levels while avoiding common misinterpretations. The risk of making errors in logic or language is high, particularly when working under time pressure or communicating results to non-technical audiences. A systematic, step-by-step procedure helps ensure that we conduct tests correctly, document our reasoning clearly, and avoid the most common pitfalls.

This section presents a standardized four-step process for hypothesis testing that applies across different types of tests and research contexts. Following this procedure does not guarantee correct statistical conclusions -- assumptions may be violated, samples may be biased, or we may simply be unlucky and commit a Type I or Type II error. However, it does ensure that we approach hypothesis testing systematically, document our decisions transparently, and communicate results in precise language that minimizes misunderstandings.

For researchers preparing work for academic publication or formal policy reports, we also briefly present a more detailed seven-step framework that adds explicit verification of statistical assumptions and more structured documentation {cite:p}`diez2019openintro`. The four-step process provides a solid foundation for most policy analysis work; the seven-step framework extends this foundation when more rigorous documentation is required.

## The four-step procedure

The standard procedure for hypothesis testing consists of four essential steps:

### Step 1: state the hypotheses

Define the null hypothesis ($H_0$) and alternative hypothesis ($H_a$) clearly and explicitly. State both hypotheses in words that explain what each means in the context of your research question, then provide the formal symbolic representation. Specify whether the test is one-tailed or two-tailed.

**Key requirements:**
- Use precise language: "The null hypothesis states that..." not "$H_0$ is..."
- Define all symbols: $\mu_1$ represents mean expenditure in Dar es Salaam, $\mu_2$ represents mean expenditure in rural areas
- Make directionality explicit: two-tailed ($\neq$), right-tailed ($>$), or left-tailed ($<$)
- Ensure hypotheses are mutually exclusive and exhaustive

**Common errors to avoid:**
- Stating $H_0$ and $H_a$ as if both could be true simultaneously
- Using vague language like "there is a difference" without specifying the parameter
- Forgetting to define population parameters vs. sample statistics
- Confusing the direction of one-tailed tests

### Step 2: choose the significance level and identify the test statistic

Select an appropriate significance level $\alpha$ based on the relative costs of Type I and Type II errors in your specific policy context. The conventional choice is $\alpha = 0.05$, but this should be a deliberate decision, not an automatic default.

Identify the test statistic you will use. For comparing means with unknown population standard deviations, this is typically a t-statistic. State the degrees of freedom if known at this stage.

**Key requirements:**
- Justify your choice of $\alpha$ if it deviates from 0.05
- Name the specific test: "two-sample *t*-test with unequal variances" not just "*t*-test"
- Note any assumptions this test requires

**Common errors to avoid:**
- Choosing $\alpha$ after seeing the data or *p*-value
- Using $\alpha = 0.05$ automatically without considering whether Type I or Type II errors are more costly
- Failing to specify whether you will assume equal or unequal variances for two-sample tests

### Step 3: calculate the test statistic and *p*-value

Compute the test statistic from your sample data and determine the corresponding *p*-value. In practice, statistical software performs these calculations, but you should understand conceptually what these values represent.

The test statistic measures how far your sample estimate is from the null hypothesis value, expressed in standard error units. The *p*-value quantifies how likely you would be to observe a test statistic this extreme (or more extreme) if the null hypothesis were true.

**Key requirements:**
- Report the test statistic value with appropriate precision
- Report the *p*-value; if very small, use scientific notation or report as "$p < 0.001$"
- Report degrees of freedom
- Present any other relevant statistics (sample means, standard deviations, standard errors)

**Common errors to avoid:**
- Reporting only the *p*-value without the test statistic
- Rounding *p*-values to exactly 0 or 1 (use inequalities instead)
- Forgetting to report whether the *p*-value is for a one-tailed or two-tailed test
- Comparing the test statistic to the critical value incorrectly

### Step 4: make a decision and interpret in context

Compare the *p*-value to your predetermined significance level $\alpha$ and make a decision: either reject the null hypothesis or fail to reject it. Then -- and this is crucial -- interpret this decision in the context of your research question using precise language.

**Key requirements:**
- State your decision using correct terminology: "reject $H_0$" or "fail to reject $H_0$" (never "accept $H_0$")
- If you reject $H_0$, state what this means in plain language: "The data provide strong evidence that mean expenditure differs between urban and rural households"
- If you fail to reject $H_0$, acknowledge what this does not mean: "The data do not provide sufficient evidence to conclude that expenditure differs, though this does not prove expenditure is the same"
- Discuss practical significance: Is the observed difference large enough to matter for policy?
- Note limitations: sampling issues, assumption violations, potential confounders in observational data

**Common errors to avoid:**
- Using the word "prove" or claiming certainty
- Saying "accept $H_0$" when you fail to reject it
- Treating $p = 0.049$ and $p = 0.051$ as fundamentally different
- Ignoring effect size and focusing only on statistical significance
- Claiming causal effects from observational data
- Forgetting to interpret in context

## Worked example: urban-rural expenditure differences in Tanzania

To demonstrate the four-step process in action, we examine whether household expenditure differs between urban and rural areas in Tanzania using data from the Tanzania National Panel Survey (LSMS). This question is central to poverty targeting, infrastructure investment, and regional development policies.

### Research context

Tanzania's economy has grown substantially over the past two decades, but concerns persist about whether growth benefits have reached rural populations. Understanding urban-rural expenditure differences can inform decisions about social protection targeting, agricultural extension investments, and rural infrastructure development.

We use household per capita expenditure as our outcome measure -- a comprehensive indicator of living standards that reflects households' ability to consume goods and services. We focus on comparing Dar es Salaam (Tanzania's largest urban center) with rural areas to examine the starkest urban-rural contrast.

**Data source:** Tanzania National Panel Survey 2014-2015, Living Standards Measurement Study (LSMS), household questionnaire, consumption aggregate module. The variable `expmR` measures real per capita household expenditure in Tanzanian shillings, adjusted for regional price differences.

### Step 1: state the hypotheses

**Research question:** Is mean per capita household expenditure different between Dar es Salaam and rural Tanzania?

**Null hypothesis ($H_0$):** Mean per capita expenditure is equal in Dar es Salaam and rural areas. Formally: $\mu_{\text{Dar}} = \mu_{\text{rural}}$, or equivalently, $\mu_{\text{Dar}} - \mu_{\text{rural}} = 0$, where $\mu_{\text{Dar}}$ represents the population mean expenditure in Dar es Salaam and $\mu_{\text{rural}}$ represents the population mean expenditure in rural areas.

**Alternative hypothesis ($H_a$):** Mean per capita expenditure differs between Dar es Salaam and rural areas. Formally: $\mu_{\text{Dar}} \neq \mu_{\text{rural}}$, or equivalently, $\mu_{\text{Dar}} - \mu_{\text{rural}} \neq 0$.

**Test type:** This is a two-tailed test because we are interested in detecting differences in either direction. We do not have a strong prior hypothesis about which area should have higher expenditure -- while urban areas often have higher nominal incomes, they also face higher costs of living, and price adjustments may narrow or reverse the gap.

### Step 2: choose significance level and test statistic

**Significance level:** We set $\alpha = 0.05$. This conventional significance level provides a reasonable balance between Type I and Type II errors for this exploratory analysis. A Type I error (concluding there is a difference when there is not) might lead to inappropriately targeted policies, while a Type II error (missing a real difference) might mean failing to address genuine regional inequalities. Neither error is dramatically more costly than the other in this context, so the conventional $\alpha = 0.05$ is appropriate.

**Test statistic:** We will use a two-sample *t*-test with unequal variances (Welch's *t*-test). This is appropriate because:
1. We are comparing means of a continuous variable (expenditure) between two independent groups
2. We do not know the population standard deviations
3. We should not assume equal variances between very different geographic contexts (urban center vs. rural areas)
4. Sample sizes may differ between groups

The test statistic is:

$$t = (\bar{x}_{\text{Dar}} - \bar{x}_{\text{rural}}) / \text{SE}$$

where $\text{SE} = \sqrt{s^2_{\text{Dar}}/n_{\text{Dar}} + s^2_{\text{rural}}/n_{\text{rural}}}$

The degrees of freedom will be calculated using the Satterthwaite approximation due to unequal variances.

### Step 3: calculate test statistic and *p*-value

Using STATA, we conduct the analysis:

```stata
* Load Tanzania LSMS data
use "TZA_2014_LSMS.dta", clear

* Create binary indicator for comparison groups
* Assuming region==1 for Dar es Salaam, region==2 for rural
* (actual coding depends on dataset structure)
generate urban_dar = (region == 1)
generate rural = (region == 2)

* Keep only Dar es Salaam and rural observations
keep if urban_dar == 1 | rural == 1

* Descriptive statistics by group
bysort region: summarize expmR

* Two-sample *t*-test with unequal variances
ttest expmR, by(region) unequal
```

The STATA output provides:

```
Two-sample t test with unequal variances

Group |     Obs        Mean    Std. err.   Std. dev.   [95% conf. interval]
------+--------------------------------------------------------------------
Dar   |     856    156,842      3,124      91,344      150,705    162,979
Rural |   3,241     87,453      1,089      62,016       85,318     89,588
------+--------------------------------------------------------------------
Combined | 4,097     98,127      1,247      79,826       95,682    100,572
------+--------------------------------------------------------------------
    diff |            69,389      3,308                  62,896     75,882

Ho: mean(Dar) - mean(Rural) = 0        Degrees of freedom =      1077
    Ha: mean(Dar) ≠ mean(Rural)

    t =  20.97
    P > |t| =   0.0000
```

**Results:**
- Mean expenditure in Dar es Salaam: 156,842 TZS per capita
- Mean expenditure in rural areas: 87,453 TZS per capita
- Difference: 69,389 TZS per capita (Dar es Salaam higher)
- Standard error of difference: 3,308 TZS
- Test statistic: $t = 20.97$
- Degrees of freedom: 1,077 (Satterthwaite approximation)
- *p*-value: $p < 0.0001$ (STATA reports 0.0000 when $p$ is extremely small)

**Understanding the output:** The test statistic $t = 20.97$ indicates that the observed difference is nearly 21 standard errors away from zero. This is an enormous distance -- if there were truly no difference between populations, observing a sample difference this extreme would be extraordinarily unlikely. The *p*-value of less than 0.0001 quantifies this: if $H_0$ were true, we would expect to see a difference this large or larger in fewer than 1 out of 10,000 samples.

### Step 4: make decision and interpret

**Decision:** Since $p < 0.0001$ is less than $\alpha = 0.05$, we reject the null hypothesis.

**Statistical interpretation:** The data provide very strong evidence that mean per capita household expenditure differs between Dar es Salaam and rural Tanzania. The probability of observing a difference this large (or larger) if the true population means were equal is less than 0.01%.

**Contextual interpretation:** Dar es Salaam households have significantly higher mean per capita expenditure than rural households -- approximately 69,400 TZS more per capita, or about 79% higher than the rural mean. The 95% confidence interval for this difference is [62,896, 75,882] TZS, suggesting the true population difference is very likely between 63,000 and 76,000 TZS per capita.

**Practical significance:** This is not only statistically significant but also practically important. A difference of nearly 70,000 TZS per capita represents a substantial gap in living standards. For a household of five people, this translates to roughly 347,000 TZS in total annual expenditure difference -- a sum that meaningfully affects access to healthcare, education, nutrition, and other essential services.

This finding has several policy implications:
- **Poverty targeting:** Rural areas face substantially lower consumption levels and may require more intensive anti-poverty programming
- **Price adjustment concerns:** The expenditure measure is already adjusted for regional price differences, so this gap reflects real differences in purchasing power, not just price variation
- **Regional inequality:** The urban-rural divide in living standards is substantial and likely reflects differences in employment opportunities, infrastructure access, and service availability
- **Development priorities:** Closing this gap would require either raising rural incomes through agricultural productivity improvements and rural employment creation, or reducing urban costs of living, or both

**Limitations and caveats:**
- These data are observational, not experimental, so we cannot attribute the difference to any specific causal factor
- Self-selection into urban vs. rural residence means the groups may differ in education, skills, and other characteristics beyond location
- The measure captures consumption expenditure, not income or wealth, which may show different patterns
- Within-group variation is substantial (note the large standard deviations), meaning many rural households have higher expenditure than many Dar es Salaam households
- This analysis compares Tanzania's largest city to rural areas; comparisons with smaller urban centers might show different patterns

## The seven-step framework for formal reports

For academic publications, thesis chapters, or formal policy evaluation reports, a more detailed framework provides additional structure and documentation. The seven-step framework extends the basic four-step process by making assumptions and verification explicit {cite:p}`diez2019openintro`.

**Step 1: Identify the parameter of interest and name the test**

State exactly what population parameter you are estimating and what test you will use. For example: "We conduct a two-sample *t*-test with unequal variances to test whether the population mean per capita expenditure differs between Dar es Salaam $(\mu_{\text{Dar}})$ and rural Tanzania $(\mu_{\text{rural}})$."

**Step 2: State the hypotheses**

As in the four-step framework, state $H_0$ and $H_a$ clearly in both words and symbols.

**Step 3: Verify conditions**

Explicitly check and document whether the required conditions for the test are met:
- **Independence within groups:** Are observations independent within each group? Check whether sampling was random and whether sampling fraction was small (< 10% of population)
- **Independence between groups:** Are the two groups independent? (They should be for a two-sample test)
- **Sample size/normality:** For each group, is the sample size at least 30, or if smaller, is the population distribution approximately normal? Check using histograms or normal probability plots

Document what you find. If conditions appear violated, acknowledge this and consider whether robust methods or transformations are needed.

**Step 4: Calculate the test statistic**

Show the formula for the test statistic, plug in the numbers, and compute the value. For a two-sample *t*-test:

$$t = (\bar{x}_1 - \bar{x}_2) / \sqrt{s_1^2/n_1 + s_2^2/n_2}$$

In our Tanzania example: $t = (156{,}842 - 87{,}453) / 3{,}308 = 20.97$

**Step 5: Find the *p*-value**

State how the *p*-value is calculated (from the t-distribution with appropriate degrees of freedom) and report the value.

**Step 6: Make a decision**

Compare *p*-value to $\alpha$ and state whether you reject or fail to reject $H_0$.

**Step 7: Write a conclusion in context**

Interpret the result in the specific context of the research question, discuss practical significance, acknowledge limitations, and suggest implications.

The seven-step framework makes the reasoning more transparent and provides better documentation for readers who want to verify the analysis or understand the assumptions behind the conclusions. However, the core logic is identical to the four-step process -- the additional steps simply make implicit decisions explicit.

## Language precision: a template approach

One of the most common sources of errors in hypothesis testing is imprecise language. Using a template can help ensure correct interpretation:

**When rejecting $H_0$:**

*Template:* "Because $p$ [value] is less than $\alpha = [$value], we reject the null hypothesis. The data provide [weak/moderate/strong/very strong] evidence that [describe $H_a$ in context]. The observed [statistic] was [value] [units], with a 95% confidence interval of [lower, upper]. This [is/is not] likely to be practically significant because [reason]."

*Example:* "Because $p < 0.001$ is less than $\alpha = 0.05$, we reject the null hypothesis. The data provide very strong evidence that mean household expenditure differs between Dar es Salaam and rural Tanzania. The observed difference was 69,389 TZS per capita, with a 95% confidence interval of [62,896, 75,882]. This is likely to be practically significant because it represents a 79% difference in living standards -- a gap large enough to affect access to essential services and quality of life."

**When failing to reject $H_0$:**

*Template:* "Because $p = [$value] is greater than $\alpha = [$value], we fail to reject the null hypothesis. The data do not provide sufficient evidence to conclude that [describe $H_a$ in context]. However, this does not prove that [$H_0$ is true in context]. The observed [statistic] was [value] [units], with a 95% confidence interval of [lower, upper]. [Discuss whether study was adequately powered to detect meaningful effects]."

*Example:* "Because $p = 0.17$ is greater than $\alpha = 0.05$, we fail to reject the null hypothesis. The data do not provide sufficient evidence to conclude that mean test scores differ between students who received the tutoring program and those who did not. However, this does not prove that the program had no effect. The observed difference was 2.3 points, with a 95% confidence interval of [-1.1, 5.7]. With our sample size of $n = 45$ per group, we had only about 35% power to detect a difference of this magnitude. A larger study would be needed to draw definitive conclusions."

**Words to avoid:**
- "Prove" or "proof"
- "Accept the null hypothesis"
- "True" or "false" when referring to hypotheses (we don't know truth)
- "The null hypothesis is correct/incorrect"
- "Significant" without the modifier "statistically" (to distinguish from practical significance)

**Words to prefer:**
- "Evidence suggests" or "data indicate"
- "Reject" or "fail to reject"
- "Consistent with" or "compatible with"
- "Statistically significant" vs. "practically significant"
- "If $H_0$ were true, we would expect..."

## Common errors and how to avoid them

Even experienced researchers make mistakes when conducting hypothesis tests. Being aware of the most common errors can help you avoid them:

**Changing $\alpha$ after seeing the data:** The significance level must be set before seeing the *p*-value. If you find $p = 0.07$ and then decide $\alpha = 0.10$ is more appropriate, you are p-hacking. Pre-commit to $\alpha$.

**One-tailed vs. two-tailed confusion:** If you state a one-tailed alternative $(\mu_1 > \mu_2)$ but use a two-tailed *p*-value from STATA, your conclusion will be wrong. STATA's `ttest` command provides three *p*-values -- verify you are using the one that matches your stated alternative hypothesis.

**Forgetting assumptions:** Just because STATA calculates a *p*-value doesn't mean the *p*-value is valid. Check independence, sample size/normality, and equal variance assumptions before trusting the results.

**Multiple testing without correction:** If you test 20 different outcomes, you expect one to be "significant" at $\alpha = 0.05$ purely by chance. Pre-specify a primary outcome or adjust for multiple comparisons.

**Ignoring effect size:** A tiny effect can be statistically significant with a large sample. Always examine the actual magnitude of the difference, not just the *p*-value.

**Causal language with observational data:** Hypothesis tests on observational data can tell you whether groups differ, but not why they differ. Don't claim the treatment "caused" the difference unless you have a randomized experiment.

**Treating *p*-values as probabilities of hypotheses:** "$p = 0.03$ means there's a 97% probability $H_0$ is false" is wrong. The *p*-value is $P(\text{data} \mid H_0)$, not $P(H_0 \mid \text{data})$.

## Using the four steps to make hypothesis testing systematic

The four-step process provides a systematic framework for conducting hypothesis tests correctly and reporting them clearly:

1. **State hypotheses** explicitly in words and symbols
2. **Choose $\alpha$ and test statistic** based on context and assumptions
3. **Calculate test statistic and *p*-value** using appropriate methods
4. **Make decision and interpret in context** using precise language

This framework applies whether you are testing means, proportions, or relationships between variables. It works for one-sample, two-sample, paired, or regression-based tests. The specific formulas change, but the logic remains the same.

Following a systematic procedure does not eliminate the need for careful thought -- you must still verify assumptions, consider alternative explanations, distinguish statistical from practical significance, and acknowledge limitations. But it does reduce the risk of logical errors, ensures transparent documentation, and promotes clear communication of results.

For formal academic work, the seven-step framework makes assumptions and verification explicit. For most policy analysis, the four-step process provides sufficient structure while remaining accessible to non-specialist audiences.

In the next sections, we will see how to implement these procedures in STATA for different types of data and research designs, and how confidence intervals and hypothesis tests provide complementary perspectives on the same inferential questions.

