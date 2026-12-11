# Statistical inference in multiple regression

In simple regression, we learned to test whether a single coefficient differs from zero using *t*-tests and confidence intervals. Multiple regression requires the same tools, but also introduces new challenges. When we have several independent variables, testing each coefficient separately can lead us astray. This section shows how to test hypotheses about individual coefficients and -- crucially -- how to test multiple coefficients simultaneously.

## Testing individual coefficients

The good news: hypothesis testing for individual coefficients in multiple regression works exactly the same way as in simple regression. The interpretation changes slightly, but the mechanics remain familiar.

**The hypotheses**

For any coefficient $\beta_j$ in our model, we can test:
- $H_0: \beta_j = 0$ (controlling for other variables in the model, $X_j$ has no relationship with $Y$)
- $H_a: \beta_j \neq 0$ (controlling for other variables, $X_j$ is related to $Y$)

The key addition is "controlling for other variables" -- a phrase that should now be second nature when interpreting multiple regression results.

**The test statistic**

The t-statistic follows the same formula we used in simple regression:

$$t = b_j / \text{SE}(b_j)$$

where $b_j$ is our estimated coefficient and $\text{SE}(b_j)$ is its standard error. Under the null hypothesis, this statistic follows a t-distribution with $N - k - 1$ degrees of freedom, where $N$ is sample size and $k$ is the number of independent variables (excluding the intercept).

**Reading STATA output**

STATA's regression table reports everything we need for hypothesis testing. Consider this output from our Nepal education analysis, now including control variables:

==PLACEHOLDER: STATA OUTPUT==
Regression of education on marriage age, household wealth, and parents' education.

For each variable, STATA provides:
- **Coefficient**: The estimated effect (holding other variables constant)
- **Std. Err.**: The standard error of the coefficient
- **t**: The t-statistic testing $H_0: \beta = 0$
- **P>|t|**: The two-tailed *p*-value
- **[95% Conf. Interval]**: The confidence interval for the true coefficient

Suppose the marriage age coefficient is 0.22 with a standard error of 0.012, t-statistic of 18.33, and *p*-value less than 0.001. We would interpret this as: "Holding constant household wealth and parents' education, we reject the null hypothesis that marriage age has no relationship with education attainment $(p < 0.001)$. Each additional year of delayed marriage is associated with 0.22 more years of education."

**What changed from simple regression?**

Only the interpretation. We now explicitly acknowledge that we are controlling for other factors in the model. The coefficient for marriage age in our multiple regression (0.22) might differ from the simple regression coefficient (0.25) because we have now accounted for confounding by wealth and parental education.

**A critical reminder**

Statistical significance tells us whether a relationship exists beyond random chance. It does not tell us:
- Whether the relationship is causal (we still face potential omitted variable bias)
- Whether the magnitude is large enough to matter for policy (we must evaluate practical significance separately)
- Whether our model is correctly specified (we may still have linearity violations, measurement error, or other problems)

## The multiple testing problem

Testing individual coefficients seems straightforward. But when we have many independent variables, testing each one separately creates a hidden danger: the multiple testing problem.

**The logic of significance levels**

When we set $\alpha = 0.05$, we accept a 5% chance of rejecting a true null hypothesis -- a Type I error or "false positive." For a single test, this seems reasonable. But what happens when we conduct many tests?

**The problem compounds**

Imagine we estimate a regression with ten independent variables and test each coefficient at the 0.05 level. If the null hypothesis is true for all ten coefficients (none actually related to $Y$), what is the probability we incorrectly reject at least one null hypothesis?

For independent tests, the probability of at least one false positive is:

$$P(\text{at least one false positive}) = 1 - (0.95)^n$$

where $n$ is the number of tests. Let us see how this accumulates:
- One test: 5.0% chance of false positive
- Two tests: 9.8% chance
- Five tests: 22.6% chance
- Ten tests: 40.1% chance
- Twenty tests: 64.2% chance

With twenty independent variables, we are more likely than not to find at least one "significant" result purely by chance, even if no true relationships exist.

**A thought experiment**

Suppose a researcher collects data on women's education and 100 potential predictors: demographic variables, geographic indicators, economic measures, random noise variables. The researcher runs a regression with all 100 variables and finds that five are "statistically significant" at the 0.05 level. Should we be impressed?

Not at all. If none of the 100 variables truly predict education, we would expect about five to appear significant by random chance alone. The "findings" might be entirely spurious.

**The implications**

The multiple testing problem has serious consequences:
1. **Research integrity**: Results that appear statistically significant may reflect random chance rather than real patterns
2. **Replication failures**: "Significant" findings often disappear when tested with new data
3. **Policy mistakes**: Acting on spurious results wastes resources and may cause harm
4. **Publication bias**: Studies with many "significant" results are more likely to be published, even if findings are false positives

**Common situations with multiple testing**

The problem arises whenever we test many hypotheses:
- Multiple regression with many independent variables
- Testing different model specifications
- Analyzing multiple dependent variables
- Conducting subgroup analyses
- Testing for heterogeneous effects across categories

**What do we do?**

We need a method to test multiple coefficients simultaneously while maintaining our desired significance level across all tests. This is where F-tests come in.

## Joint hypothesis testing with F-tests

The F-test allows us to test multiple coefficients simultaneously while controlling the overall Type I error rate. Instead of conducting many separate *t*-tests (each with its own 5% error rate), we conduct a single F-test that maintains a 5% error rate for the entire set of hypotheses.

**The hypotheses**

An F-test evaluates whether a group of coefficients are jointly equal to zero:
- $H_0: \beta_1 = 0$ **AND** $\beta_2 = 0$ **AND** $\beta_3 = 0$ ... (all specified coefficients are zero)
- $H_1$: At least one $\beta_j \neq 0$

Notice the null hypothesis is a joint statement: **all** the specified coefficients equal zero. The alternative hypothesis states that **at least one** coefficient is non-zero. We cannot tell which ones; just that not all are zero.

**Three common uses**

1. **Overall model significance**: Do all independent variables together explain variation in $Y$?
   - $H_0$: All slope coefficients = 0 ($X$ variables jointly have no relationship with $Y$)
   - $H_1$: At least one slope coefficient $\neq 0$

2. **Subset significance**: Does a group of related variables jointly predict $Y$?
   - Example: Do family background variables (parents' education, household wealth, number of siblings) jointly predict education?
   - $H_0: \beta_{\text{parents}} = \beta_{\text{wealth}} = \beta_{\text{siblings}} = 0$ (all equal zero)
   - $H_1$: At least one of these coefficients $\neq 0$

3. **Model comparison**: Does adding a set of variables significantly improve model fit?
   - Example: Does adding regional variables improve our education model?
   - $H_0$: All regional coefficients = 0 (regions add nothing)
   - $H_1$: At least one regional coefficient $\neq 0$

**Interpreting F-test results**

If we reject the null hypothesis, we conclude that at least one of the tested coefficients differs from zero. The group of variables jointly matters for predicting $Y$. However, the F-test does not tell us **which** coefficients are non-zero. For that, we examine individual *t*-tests.

If we fail to reject the null hypothesis, we conclude that we lack evidence that any of the tested coefficients differ from zero. The variables jointly do not improve our model.

**Why F-tests matter for policy research**

Policy interventions often involve multiple components. A job training program might include skills training, job search assistance, and childcare support. An F-test can tell us whether these components jointly improve employment outcomes, even if testing each component separately yields inconclusive results.

Similarly, when evaluating whether certain factors should be included as controls, we can test them jointly rather than one at a time.

## Understanding the F-statistic

The F-test compares two models: a **restricted model** that imposes the null hypothesis (setting certain coefficients to zero) and an **unrestricted model** that estimates all coefficients freely. The F-statistic measures how much the restricted model worsens fit compared to the unrestricted model.

**The intuition**

Think of the F-test as asking: "How much does fit improve when we add a group of variables?" If adding the variables substantially reduces the sum of squared errors (SSE), the F-statistic will be large. If the variables add little, F will be small.

The F-statistic has this general form:

F = (improvement in fit per variable added) / (baseline variation per degree of freedom)

More precisely:

$$F = [(\text{SSE}_{\text{restricted}} - \text{SSE}_{\text{unrestricted}}) / J] / [\text{SSE}_{\text{unrestricted}} / (N - k - 1)]$$

Where:
- SSE_restricted: Sum of squared errors from the restricted model (null hypothesis imposed)
- SSE_unrestricted: Sum of squared errors from the unrestricted model (full model)
- J: Number of restrictions (number of coefficients being tested)
- $N$: Sample size
- $k$: Number of independent variables in the unrestricted model

**Breaking down the components**

The numerator (SSE_restricted - SSE_unrestricted) / J measures how much fit improves per variable added. If adding variables substantially reduces errors, this will be large.

The denominator $\text{SSE}_{\text{unrestricted}} / (N - k - 1)$ measures baseline variation in the unrestricted model per degree of freedom. This provides context for whether the improvement is large.

A large F-statistic means the variables add substantial explanatory power relative to baseline variation. A small F-statistic means they add little {cite:p}`smith2015essential`.

**The F-distribution**

Under the null hypothesis, the F-statistic follows an F-distribution with J and $(N - k - 1)$ degrees of freedom. We compare our calculated F-statistic to critical values from this distribution to determine statistical significance. STATA does this automatically and reports a *p*-value.

**What makes F large?**

The F-statistic will be large when:
- Adding the tested variables substantially improves fit (large numerator)
- The baseline variation is relatively small (small denominator)
- Sample size is large (more degrees of freedom, more precise estimates)

The F-statistic will be small when:
- The tested variables add little explanatory power
- Baseline variation is large (noisy data)
- Sample size is small (fewer degrees of freedom)

**A practical perspective**

You do not need to calculate F-statistics by hand. STATA computes them automatically. What matters is understanding what the F-test accomplishes: testing multiple coefficients simultaneously while controlling Type I error.

## Conducting F-tests in STATA

STATA provides F-tests automatically and allows us to conduct custom tests easily.

**The overall F-test**

Every time you run a regression in STATA, the output includes an overall F-test at the top:

```stata
regress edu marriage_age wealth parents_edu, robust
```

{PLACEHOLDER: STATA output header showing:
- Source, SS, df, MS information
- Model and Residual rows
- F(3, 7983) = 875.42
- Prob > F = 0.0000
- R-squared = 0.2473
- Root MSE = 3.1802}

The line "F(3, 7983) = 875.42" with "Prob > F = 0.0000" tests:
- $H_0: \beta_{\text{marriage\_age}} = 0$ AND $\beta_{\text{wealth}} = 0$ AND $\beta_{\text{parents\_edu}} = 0$
- $H_1$: At least one coefficient $\neq 0$

The F-statistic of 875.42 is enormous, and the *p*-value is less than 0.0001. We overwhelmingly reject the null hypothesis. The three independent variables jointly explain variation in education attainment.

This overall F-test answers: "Does my model as a whole explain anything?" If you cannot reject this null hypothesis, your model adds nothing beyond predicting the mean of $Y$ for everyone. This would be a fundamental problem.

**Custom F-tests with the `test` command**

After estimating a regression, use the `test` command to test any set of coefficients jointly:

```stata
* Estimate full model
regress edu marriage_age wealth parents_edu region_urban region_rural siblings, robust

* Test whether family background variables jointly matter
test wealth parents_edu siblings
```

STATA output:
```
 ( 1)  wealth = 0
 ( 2)  parents_edu = 0
 ( 3)  siblings = 0

       F(  3,  7980) =  156.43
            Prob > F =  0.0000
```

This tests $H_0: \beta_{\text{wealth}} = 0$ AND $\beta_{\text{parents\_edu}} = 0$ AND $\beta_{\text{siblings}} = 0$. The F-statistic is 156.43 with $p < 0.0001$, so we reject the null hypothesis. Family background variables jointly predict education, even controlling for marriage age and region.

**Testing regional variables**

```stata
test region_urban region_rural
```

This tests whether regional variables jointly matter. If F is small and $p > 0.05$, we might conclude that regional differences do not significantly predict education in this model.

**Multiple ways to specify tests**

You can test coefficients in several ways:

```stata
* By variable names
test wealth parents_edu

* Testing a single coefficient (equivalent to *t*-test)
test wealth
* Note: F = t² for single coefficient tests

* Testing all coefficients except the intercept (overall model test)
test marriage_age wealth parents_edu
```

**Interpreting custom F-test results**

When $p < \alpha$ (typically 0.05): Reject $H_0$. At least one of the tested coefficients is non-zero. The variables jointly contribute to explaining $Y$.

When $p \geq \alpha$: Fail to reject $H_0$. We lack evidence that any of the tested coefficients differ from zero. The variables jointly do not significantly improve the model.

**A worked example: Nepal education analysis**

Suppose we want to test whether adding household characteristics (wealth, number of siblings, household size) improves our model beyond marriage age alone.

```stata
* Restricted model: marriage age only
quietly regress edu marriage_age, robust
estimates store restricted

* Unrestricted model: add household characteristics
regress edu marriage_age wealth siblings hh_size, robust
estimates store unrestricted

* Test whether household variables jointly matter
test wealth siblings hh_size
```

Expected output:
```
 ( 1)  wealth = 0
 ( 2)  siblings = 0
 ( 3)  hh_size = 0

       F(  3,  7979) =  98.76
            Prob > F =  0.0000
```

Interpretation: We reject the null hypothesis $(p < 0.0001)$. Household characteristics jointly explain variation in education beyond marriage age. Including these controls significantly improves our model.

**Practical advice**

1. **Always check the overall F-test**: If not significant, your entire model is problematic
2. **Use custom F-tests** to evaluate groups of related variables (demographic controls, regional indicators, policy variables)
3. **Report F-test results transparently**: Include F-statistic, degrees of freedom, and *p*-value
4. **Follow up significant F-tests** by examining individual *t*-tests to see which specific variables drive the result

## When to use *t*-tests versus F-tests

Both *t*-tests and F-tests evaluate hypotheses about regression coefficients, but they serve different purposes. Knowing when to use each is essential for rigorous analysis.

**Use *t*-tests for single coefficients**

When you have a hypothesis about one specific coefficient, use a *t*-test:
- "Is marriage age related to education (controlling for other variables)?"
- "Does household wealth predict education?"
- "Do women in urban areas have more education than those in rural areas?"

Each of these questions concerns a single coefficient. The *t*-test directly answers whether that one coefficient differs from zero.

**Use F-tests for multiple coefficients**

When your hypothesis involves several coefficients jointly, use an F-test:
- "Do family background variables (parents' education, wealth, siblings) jointly predict education?"
- "Does the model as a whole explain variation in education?"
- "Do regional indicators jointly matter?"
- "Does adding a set of control variables significantly improve model fit?"

These questions cannot be answered by looking at individual *t*-tests because of the multiple testing problem. The F-test controls Type I error across all the coefficients tested simultaneously.

**Overall model significance**

Every regression should start with the overall F-test: Do all independent variables together explain variation in $Y$?
- $H_0$: All slope coefficients = 0
- If you cannot reject this null hypothesis, your model explains nothing

STATA reports this automatically at the top of regression output. In our Nepal example, F(3, 7983) = 875.42 with $p < 0.0001$ tells us the model overwhelmingly predicts education.

**Model comparison**

F-tests are essential for comparing nested models -- models where one is a restricted version of the other:
- **Model 1** (restricted): $\text{edu} = \beta_0 + \beta_1 (\text{marriage\_age}) + \varepsilon$
- **Model 2** (unrestricted): $\text{edu} = \beta_0 + \beta_1 (\text{marriage\_age}) + \beta_2 (\text{wealth}) + \beta_3 (\text{parents\_edu}) + \varepsilon$

The F-test evaluates: $H_0: \beta_2 = 0$ AND $\beta_3 = 0$. Does Model 2 fit significantly better than Model 1?

**Special case: $F = t^2$ for single coefficients**

When testing a single coefficient, the F-test and *t*-test are equivalent:
- $\text{F-statistic} = (\text{t-statistic})^2$
- Both yield identical *p*-values
- Use whichever is more convenient

In practice, we typically use *t*-tests for single coefficients because the output is more direct.

**A decision guide**

:::{figure} /_static/figures/B.09.13.3.png
---
align: center
---
:::

**Practical examples from Nepal education analysis**

**Question 1**: "Is delayed marriage associated with more education?"
- **Answer with**: *t*-test for marriage_age coefficient
- **Hypothesis**: $H_0: \beta_{\text{marriage\_age}} = 0$

**Question 2**: "Do family background variables jointly predict education?"
- **Answer with**: F-test for wealth, parents_edu, siblings
- **Hypothesis**: $H_0: \beta_{\text{wealth}} = 0$ AND $\beta_{\text{parents\_edu}} = 0$ AND $\beta_{\text{siblings}} = 0$

**Question 3**: "Does the full model explain variation in education?"
- **Answer with**: Overall F-test (automatic in STATA output)
- **Hypothesis**: $H_0$: All slope coefficients = 0

**Question 4**: "Does adding regional controls improve the model?"
- **Answer with**: F-test comparing models with and without regional variables
- **Hypothesis**: $H_0$: All regional coefficients = 0

**Common mistakes to avoid**

1. **Testing many coefficients with separate *t*-tests**: This inflates Type I error. Use an F-test instead.

2. **Ignoring the overall F-test**: Always check whether your model as a whole is significant before interpreting individual coefficients.

3. **Misinterpreting F-test results**: A significant F-test means "at least one coefficient is non-zero," not "all coefficients are non-zero." Follow up with *t*-tests to identify which.

4. **Using F-tests for non-nested models**: F-tests compare models where one is a restricted version of the other. For non-nested models, use other criteria (adjusted $R^2$, theory, out-of-sample prediction).

**Integration with previous material**

Recall from earlier sections that hypothesis testing in regression follows the same logic as testing means or proportions:
1. Specify null and alternative hypotheses
2. Calculate a test statistic
3. Compare to a reference distribution
4. Make a decision based on *p*-value or critical value

The *t*-test extends this logic to single regression coefficients. The F-test extends it further to multiple coefficients simultaneously, controlling for the multiple testing problem we identified earlier.

**Looking ahead**

Understanding when to use *t*-tests versus F-tests is fundamental to model specification (covered in section 15). When deciding which variables to include, F-tests help us evaluate whether groups of variables jointly contribute. This prevents both under-specification (omitting important controls) and over-specification (including unnecessary variables that reduce precision).

:::{tip} Section summary
**Individual coefficients**: Test using *t*-tests, with "controlling for other variables" interpretation.

**Multiple testing problem**: Testing many coefficients separately inflates Type I error. With ten independent tests, there is a 40% chance of at least one false positive.

**F-tests**: Allow testing multiple coefficients jointly while controlling overall Type I error rate. Test whether at least one coefficient in a set is non-zero.

**F-statistic intuition**: Measures improvement in fit per variable added, relative to baseline variation. Large F means variables substantially improve model.

**STATA implementation**: Overall F-test reported automatically. Use `test` command after regression for custom joint tests.

**When to use what**: *t*-tests for single coefficients; F-tests for multiple coefficients, overall model significance, and model comparison.

**Critical practice**: Always check the overall F-test before interpreting coefficients. A non-significant overall test indicates a fundamentally flawed model.
:::

