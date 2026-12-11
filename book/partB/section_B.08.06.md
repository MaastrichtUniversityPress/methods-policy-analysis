# The six-step process for confidence intervals 

## Why we need a standardized procedure

You now understand the logic of confidence intervals, how to construct them using the t-distribution, and what factors affect their width. When you conduct policy research, you will often need to report your findings formally -- in research reports, policy briefs, academic papers, or presentations to government officials. Different audiences expect different levels of detail, but all expect rigor and clarity.

A standardized procedure ensures that you consistently verify assumptions, perform calculations correctly, and interpret results appropriately. Following a systematic approach also makes your work reproducible: another analyst should be able to review your steps and arrive at the same conclusion.

This section presents a six-step framework for constructing and reporting confidence intervals, adapted from {cite:t}`diez2019openintro`. This framework has become standard practice in statistics and is widely used in policy research, public health, and economics. Master this procedure, and you will have a template you can apply to virtually any estimation problem you encounter.

## The six-step framework

### Step 1: State the confidence interval being constructed

Begin by explicitly naming the parameter you are estimating and the confidence level you will use. This tells your reader what question you are answering and how confident you will be in the result.

**Examples of clear statements:**
- "95% confidence interval for a single population mean"
- "90% confidence interval for mean household income"
- "99% confidence interval for average years of schooling"

Be specific about both the parameter (mean, proportion, difference) and the confidence level (typically 90%, 95%, or 99%).

### Step 2: Verify that conditions are met

Confidence intervals rely on assumptions. If these conditions fail, your interval may be unreliable or completely invalid. You must check three key conditions:

**Condition 1: Random sampling**

The data must come from a random sample or a randomized experiment. This ensures that your sample is representative of the population you want to understand. Non-random samples (convenience samples, voluntary response) cannot support valid inference.

**Condition 2: Independence**

Observations must be independent of one another. This condition is met when:
- You have a random sample that represents less than 10% of the population, OR
- You have a randomized experiment with proper assignment procedures, OR
- You account for dependence through appropriate statistical methods (such as clustered sampling adjustments)

Independence violations are serious. If observations are related -- such as repeated measurements on the same person, students clustered within schools, or households within villages -- standard confidence intervals will be too narrow and overstate your precision.

**Condition 3: Nearly normal distribution or large sample**

The confidence interval formula assumes that the sampling distribution of the mean is approximately normal. This condition is met when:
- The population distribution is approximately normal (check with a histogram or normal probability plot), OR
- The sample size is large enough ($n \geq 30$ is a common guideline, though larger samples are better if the population is heavily skewed)

If you have a small sample $(n < 30)$ from a highly skewed distribution, standard methods may not work well. Consider transformations, non-parametric methods, or collecting more data.

### Step 3: Plug values into the formula

Once you have verified that conditions are met, insert your sample statistics into the confidence interval formula:

$$\text{CI} = \bar{x} \pm t^* \times (s/\sqrt{n})$$

Where:
- $\bar{x}$ = sample mean (your point estimate)
- $t^*$ = critical value from t-distribution with $\text{df} = n - 1$
- $s$ = sample standard deviation
- $n$ = sample size

You can find $t^*$ from statistical tables, or more commonly, from statistical software. For 95% confidence intervals with moderate to large samples, $t^*$ will be close to 1.96, but always use the exact value appropriate for your degrees of freedom.

### Step 4: Evaluate the interval

Calculate the margin of error and the lower and upper bounds of the confidence interval. Show your arithmetic explicitly -- this allows others to verify your work and helps you catch calculation errors.

**Margin of error = $t^* \times (s/\sqrt{n})$**

$$\text{Lower bound} = \bar{x} - \text{margin of error}$$

$$\text{Upper bound} = \bar{x} + \text{margin of error}$$

Report the interval with appropriate precision (typically 2-3 significant figures) and always include units.

### Step 5: Interpret the confidence interval

State what the interval means in plain language, in the context of your research question. Your interpretation should:
- Begin with "We are [confidence level]% confident that..."
- Specify the population parameter you are estimating
- Include the numerical bounds and units
- Provide context relevant to policy decisions

Avoid common errors: Do not say "There is a 95% probability that the true mean is between..." The population mean is fixed (though unknown); our interval is what varies from sample to sample.

### Step 6: State your conclusion

Answer the original research question or policy concern that motivated your analysis. Connect the statistical result to its practical implications. What should policymakers know? What decisions does this evidence support or challenge?

If your analysis reveals important limitations -- such as a wide confidence interval indicating high uncertainty, or assumptions that are questionable -- acknowledge these honestly. Intellectual integrity strengthens rather than weakens your credibility.

## Worked example: education access in rural Uganda

Let's work through a complete example following all six steps. This demonstrates how the framework applies to real policy research.

### Research context

The Ministry of Education in Uganda wants to estimate average years of schooling among adults (age 25-64) in rural areas to inform education policy and track progress toward development goals. You have been asked to provide an estimate with a measure of uncertainty.

You draw on data from the Uganda National Panel Survey (UNPS), which is part of the LSMS program. Your analysis focuses on a random sample of 384 adults from rural enumeration areas.

### Step 1: State the confidence interval being constructed

We will construct a **95% confidence interval for the mean years of schooling** among adults aged 25-64 in rural Uganda.

### Step 2: Verify conditions

**Random sampling:** The UNPS uses a stratified, multi-stage cluster design with random selection at each stage. The sample is designed to be nationally representative {cite:p}`worldbank2024lsms`. ✓

**Independence:** The survey uses cluster sampling (enumeration areas), which means households within the same area are not fully independent. However, the UNPS sample represents far less than 10% of the rural population, and the sampling design includes weights and adjustments for clustering. For this introductory example, we proceed with the standard approach, noting that more advanced methods (cluster-robust standard errors) would be appropriate for publication-quality estimates. ~✓

**Nearly normal distribution or large sample:** With $n = 384$, we have a large sample that satisfies the guideline of $n \geq 30$. The Central Limit Theorem ensures that the sampling distribution of the mean is approximately normal, even if the population distribution of years of schooling is somewhat skewed. ✓

All conditions are reasonably satisfied. We can proceed with confidence.

### Step 3: Plug values into the formula

From our sample of 384 rural adults, we have:
- Sample mean: $\bar{x} = 4.8$ years
- Sample standard deviation: $s = 3.6$ years
- Sample size: $n = 384$
- Degrees of freedom: $\text{df} = 384 - 1 = 383$

For a 95% confidence interval with $\text{df} = 383$, the critical value $t^* \approx 1.966$ (from statistical software or t-tables; with large df, this is very close to 1.96).

Our formula is:

$$\text{CI} = \bar{x} \pm t^* \times (s/\sqrt{n})$$

$$\text{CI} = 4.8 \pm 1.966 \times (3.6/\sqrt{384})$$

### Step 4: Evaluate the interval

Let's calculate step by step:

**Standard error:**
$\text{SE} = s/\sqrt{n} = 3.6/\sqrt{384} = 3.6/19.60 = 0.184$ years

**Margin of error:**
ME = $t^* \times \text{SE} = 1.966 \times 0.184 = 0.362$ years

**Lower bound:**
4.8 - 0.362 = 4.438 years

**Upper bound:**
4.8 + 0.362 = 5.162 years

**95% confidence interval: [4.44 years, 5.16 years]**

(Rounded to two decimal places for reporting)

### Step 5: Interpret the confidence interval

We are 95% confident that the true mean years of schooling among adults aged 25-64 in rural Uganda is between 4.44 and 5.16 years.

This means that if we were to repeat this survey 100 times using the same sampling method, approximately 95 of the resulting confidence intervals would contain the true population mean. Our specific interval is one realization from this process, and we are highly confident -- though not certain -- that it captures the true average educational attainment in rural areas.

### Step 6: State conclusion

Rural adults in Uganda have completed an average of approximately 4.4 to 5.2 years of formal schooling, equivalent to incomplete primary education. This falls well short of universal primary completion and indicates substantial educational deficits in rural areas.

This estimate can inform several policy decisions. First, adult literacy programs may be needed to address the large population with limited formal education. Second, the low average suggests that many current adults did not benefit from Uganda's Universal Primary Education policy introduced in 1997, indicating that gains in access have been recent {cite:p}`deininger2003does`. Third, education planners should recognize that many parents in rural areas have limited formal schooling themselves, which may affect their ability to support their children's education.

The relatively narrow confidence interval (spanning about 0.7 years) provides reasonably precise information for planning purposes. However, this estimate represents an average that obscures important variation: some districts and communities have much higher or lower educational attainment than this national rural average.

## Implementing the six-step process in STATA

STATA automates the calculations, but you must still work through each conceptual step. The software handles Step 3 (calculations) and Step 4 (evaluation), but you are responsible for Steps 1-2 (setup and verification) and Steps 5-6 (interpretation and conclusions).

### STATA commands for the Uganda example

```stata
* Construct 95% confidence interval for years of schooling
* (assuming variable 'education_years' exists in the dataset)

ci means education_years

* For a different confidence level (e.g., 90%)
ci means education_years, level(90)

* For multiple variables simultaneously
ci means education_years age household_size
```

### Interpreting STATA output

When you run `ci means education_years`, STATA produces output similar to this:

```
Variable |     Obs        Mean    Std. err.   [95% conf. interval]
---------+--------------------------------------------------------
educ_yrs |     384      4.8000    .1836734     4.438629   5.161371
```

Reading across the columns:
- **Obs:** Sample size $(n = 384)$ -- verify this matches your expectation
- **Mean:** Sample mean ($\bar{x} = 4.8$ years) -- this is your point estimate
- **Std. err.:** Standard error of the mean ($\text{SE} = 0.184$ years) -- this is $s/\sqrt{n}$
- **[95% conf. interval]:** Lower and upper bounds -- STATA has done Step 4 for you

STATA automatically:
- Uses the t-distribution (appropriate when $\sigma$ is unknown)
- Selects the correct critical value $t^*$ based on $\text{df} = n - 1$
- Calculates the margin of error as $t^* \times \text{SE}$
- Reports bounds to many decimal places (you should round appropriately when reporting)

**What STATA cannot do:** STATA cannot verify that your sampling was random, that observations are independent, or that the distribution is appropriate. STATA cannot interpret results in policy context. These critical tasks remain your responsibility.

### Checking the normality condition

Before constructing your confidence interval, examine the distribution:

```stata
* Create a histogram to check distribution shape
histogram education_years, normal

* More detailed check with summary statistics
summarize education_years, detail

* Check for extreme outliers
graph box education_years
```

If the histogram reveals severe skewness or the box plot shows extreme outliers, and your sample size is small $(n < 30)$, you may need to reconsider whether the t-based confidence interval is appropriate.

## Template for your own analyses

Use this template when constructing confidence intervals in your own policy research:

---

**Step 1: State the CI**
I am constructing a [XX]% confidence interval for [parameter in context].

**Step 2: Verify conditions**
- Random sampling: [How was the sample obtained? Is it representative?]
- Independence: [Are observations independent? If clustered, is this addressed?]
- Normality/sample size: [Is $n \geq 30$, or is the distribution approximately normal?]

**Step 3: Plug in values**
- $\bar{x}$ = [sample mean]
- $s$ = [sample standard deviation]
- $n$ = [sample size]
- $\text{df} = n - 1$ = [value]
- $t^*$ = [critical value for chosen confidence level]

Formula: $\text{CI} = \bar{x} \pm t^* \times (s/\sqrt{n})$

**Step 4: Evaluate**
- $\text{SE} = s/\sqrt{n}$ = [calculation]
- Margin of error $= t^* \times \text{SE}$ = [calculation]
- Lower bound = [calculation]
- Upper bound = [calculation]
- **[XX]% CI: [lower, upper] [units]**

**Step 5: Interpret**
We are [XX]% confident that the true [parameter in context] is between [lower bound] and [upper bound] [units].

**Step 6: Conclude**
[Answer the research question. Discuss policy implications. Acknowledge limitations if relevant.]

---

## Common mistakes to avoid

As you apply the six-step process, watch out for these frequent errors:

**Skipping Step 2 (verification):** Students often rush to calculations without checking conditions. If your sample is not random or observations are not independent, your confidence interval may be meaningless. Always verify assumptions before proceeding.

**Misinterpreting the confidence level (Step 5):** Remember, we do not say "There is a 95% probability that $\mu$ is in this interval." The population mean is fixed; our interval is random. The correct interpretation is: "We are 95% confident that our interval captures $\mu$," or equivalently, "If we repeat this process many times, 95% of intervals will contain $\mu$."

**Forgetting units (Steps 4-5):** Always report confidence intervals with units. An interval of [4.44, 5.16] means nothing without knowing these are years of schooling. Units provide essential context.

**Over-precision (Step 4):** STATA reports results to many decimal places. Reporting a mean of 4.8000000 years with a confidence interval of [4.43862891, 5.16137109] suggests false precision. Round to 2-3 significant figures: 4.8 years, [4.44, 5.16].

**Stopping at Step 5:** Many students stop after interpreting the interval without addressing Step 6. Always connect your statistical findings to the policy question that motivated the analysis. What do these numbers mean for decision-makers?

**Ignoring practical significance (Step 6):** A statistically rigorous confidence interval can still have limited practical value if it is too wide to inform decisions, or if it precisely estimates something of little policy relevance. In Step 6, ask: "Does this answer help solve a real problem?"

## When the six-step process is insufficient

The framework presented here applies to straightforward scenarios: estimating a single population mean from a simple random sample or a well-designed survey. More complex situations require extensions:

**Comparing two groups:** You need a confidence interval for the difference between means, not a single mean. The process is similar but uses pooled or unpooled standard errors.

**Clustered or stratified sampling:** Standard errors must account for the sampling design. STATA's `svy` commands incorporate sampling weights, clustering, and stratification {cite:p}`worldbank2024lsms`.

**Small samples from non-normal populations:** With $n < 30$ and skewed data, consider transformations (such as log transformation) or non-parametric alternatives (such as bootstrap confidence intervals).

**Multiple comparisons:** If you construct many confidence intervals simultaneously, some will fail to contain the true parameter purely by chance (5% when using 95% CIs). Adjustments like the Bonferroni correction address this issue.

When you encounter these more complex situations, the six-step framework remains valuable as a conceptual guide. You will modify the details -- using different formulas, different software commands, or different distributions -- but the structure remains: state, verify, calculate, evaluate, interpret, conclude.

## Building professional habits

Following a standardized procedure may feel tedious initially, but it builds essential professional habits. When you work as a policy analyst, consultant, or researcher:

**Documentation matters:** Colleagues, supervisors, and reviewers need to understand your methods. Systematic reporting makes your work transparent and reproducible.

**Assumptions matter:** Policymakers rely on your numbers. If your confidence interval rests on shaky assumptions -- non-random samples, violated independence -- decisions based on your analysis may fail. Step 2 protects against this.

**Communication matters:** Statistical jargon alienates non-specialist audiences. Step 5 trains you to interpret results in plain language. Step 6 trains you to connect evidence to decisions.

**Integrity matters:** The six-step process creates checkpoints where you can catch errors, recognize limitations, and communicate uncertainty honestly. This strengthens rather than undermines your credibility.

As you practice this framework -- in problem sets, research projects, and eventually professional work -- the steps will become second nature. You will internalize the logic: verify before calculating, interpret before concluding, and always connect statistical evidence to the real-world questions that motivated your analysis.

