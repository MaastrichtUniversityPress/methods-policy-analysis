# One-tailed vs two-tailed tests

When formulating hypotheses for a statistical test, researchers must decide whether to use a **one-tailed test** (also called a one-sided test) or a **two-tailed test** (also called a two-sided test). This decision affects the rejection region, the critical values, and ultimately the power of the test to detect effects. The choice should be made before looking at the data and should be based on the research question and theoretical expectations.

## The three types of tests

Statistical tests can be classified into three categories based on the alternative hypothesis {cite:p}`diez2019openintro,caffo2015statistical`. Table B.6.1 summarizes these three types.

==PLACEHOLDER: TABLE B.8.13.1 TEST TYPE COMPARISON==
*Table caption: Comparison of two-tailed and one-tailed hypothesis tests*
*Table content description: Four-column table with headers "Test type", "Null hypothesis", "Alternative hypothesis", "When to use", and "Rejection region (at $\alpha = 0.05$)". Rows:*
- *Row 1: Two-tailed | $\mu_1 = \mu_2$ | $\mu_1 \neq \mu_2$ | Interest in detecting differences in either direction; no strong prior expectation of direction | 2.5% in each tail (critical values $\pm1.96$ for z-distribution)*
- *Row 2: One-tailed (right) | $\mu_1 \leq \mu_2$ | $\mu_1 > \mu_2$ | Directional hypothesis expecting higher values; only interested in detecting increases | 5% in right tail (critical value +1.645 for z-distribution)*
- *Row 3: One-tailed (left) | $\mu_1 \geq \mu_2$ | $\mu_1 < \mu_2$ | Directional hypothesis expecting lower values; only interested in detecting decreases | 5% in left tail (critical value -1.645 for z-distribution)*

### Two-tailed tests

A **two-tailed test** is used when the research question asks whether two groups differ, without specifying the direction of the difference. The alternative hypothesis states that the parameter is not equal to the null value ($H_a: \mu \neq \mu_0$ or $H_a: \mu_1 \neq \mu_2$).

Consider a study using the Nigeria LSMS data examining whether a community-driven development program affected household consumption. Researchers had no strong theoretical reason to expect consumption to increase or decrease -- the program involved community participation in local governance, which could improve resource allocation (increasing consumption) or create conflicts that disrupt economic activity (decreasing consumption) {cite:p}`mansuri2013localizing`. The appropriate test is two-tailed because effects in either direction are theoretically plausible and practically important.

In a two-tailed test at $\alpha = 0.05$, the rejection region is split equally between both tails of the distribution, with 2.5% in each tail. This means the critical values are further from zero than in a one-tailed test. For the standard normal distribution, the critical values are $\pm1.96$; for the t-distribution, the values depend on degrees of freedom but are always larger in absolute value than for a one-tailed test.

### One-tailed tests: right-tailed

A **right-tailed test** (also called an upper-tailed test) is used when the research question specifically asks whether one group has higher values than another, and decreases are either theoretically impossible or of no practical interest. The alternative hypothesis states that the parameter is greater than the null value ($H_a: \mu > \mu_0$ or $H_a: \mu_1 > \mu_2$).

Research using Tanzania LSMS data examined whether a nutrition education program increased the height-for-age z-scores of children under five {cite:p}`alderman2006longterm`. The researchers used a one-tailed test because the intervention was designed to improve child nutrition -- there was no mechanism by which the program could harm child growth, and policy interest centered entirely on detecting improvements. A finding that the program decreased child height would be so unexpected as to suggest measurement error or confounding rather than a true effect.

In a right-tailed test at $\alpha = 0.05$, the entire 5% rejection region is placed in the right tail of the distribution. For the standard normal distribution, the critical value is +1.645 (compared to +1.96 for a two-tailed test). This makes it easier to reject the null hypothesis when the effect is in the expected direction.

### One-tailed tests: left-tailed

A **left-tailed test** (also called a lower-tailed test) is used when the research question specifically asks whether one group has lower values than another. The alternative hypothesis states that the parameter is less than the null value ($H_a: \mu < \mu_0$ or $H_a: \mu_1 < \mu_2$).

A study using Uganda LSMS data tested whether participating in farmer cooperatives reduced post-harvest crop losses {cite:p}`bernard2009reaching`. Researchers hypothesized that cooperatives would reduce losses through improved storage facilities and faster market access. The one-tailed test focused on detecting reductions because the policy question was whether cooperatives help farmers avoid waste -- increases in post-harvest loss would not change the policy recommendation to support cooperative formation.

In a left-tailed test at $\alpha = 0.05$, the entire 5% rejection region is in the left tail, with a critical value of -1.645 for the standard normal distribution.

## Visual representation of rejection regions

The three types of tests differ in where they place the rejection region. Figure B.6.X illustrates this visually.

:::{figure} /_static/figures/B.08.13.2.png
---
align: center
---
:::

Notice that for the same significance level $(\alpha = 0.05)$, the one-tailed tests have critical values closer to zero than the two-tailed test. This is because the entire 5% rejection region is allocated to one tail rather than split between two tails. A test statistic of $z = 1.75$ would lead to rejecting the null hypothesis in a right-tailed test (1.75 > 1.645) but failing to reject in a two-tailed test (1.75 < 1.96).

## The power advantage and its cost

One-tailed tests are more powerful than two-tailed tests for detecting effects in the hypothesized direction. By placing the entire rejection region in one tail, a one-tailed test requires a smaller test statistic to reject the null hypothesis.

Consider testing whether a microcredit program in Bangladesh increased women's household decision-making power, measured using the LSMS women's empowerment module {cite:p}`pitt1998impact`. Suppose the observed test statistic is $t = 1.80$ with sufficient degrees of freedom that the t-distribution closely approximates the normal distribution.

- With a **two-tailed test** at $\alpha = 0.05$: The critical values are approximately $\pm1.96$. Since 1.80 < 1.96, we fail to reject $H_0$.
- With a **right-tailed test** at $\alpha = 0.05$: The critical value is approximately +1.65. Since 1.80 > 1.65, we reject $H_0$.

The one-tailed test has greater power to detect the hypothesized increase. However, this power advantage comes with an important limitation: one-tailed tests cannot detect effects in the opposite direction. If the microcredit program actually decreased women's decision-making power (perhaps by increasing debt burden and household stress), the right-tailed test would fail to detect this harmful effect, regardless of how large it was.

This limitation is not merely statistical but has real policy implications. A one-tailed test effectively assumes that effects in the opposite direction either cannot occur or are unimportant. For the microcredit example, using a one-tailed test means deciding in advance that harm to women's empowerment is either impossible or not worth testing for. This is a strong assumption.

## Choosing between one-tailed and two-tailed tests

The decision between one-tailed and two-tailed tests should be made during the research design phase, before collecting or analyzing data. Switching from a two-tailed to a one-tailed test after seeing the data is a questionable research practice that inflates the Type I error rate.

The default recommendation is to use **two-tailed tests** unless there is a strong justification for a directional hypothesis. Two-tailed tests are more conservative and can detect unexpected effects in either direction {cite:p}`diez2019openintro`.

### When two-tailed tests are appropriate

Use a two-tailed test when any of the following apply:

1. **No strong directional prediction**: Theory does not clearly predict the direction of effect. For example, testing whether rainfall shocks affect child schooling using Ethiopian LSMS data {cite:p}`dercon2009insurance` -- droughts might reduce schooling (families need child labor) or increase it (reduced agricultural work creates time for school).

2. **Effects in both directions matter for policy**: Even if theory predicts a direction, policy implications depend on knowing about effects in either direction. Testing whether a land certification program in Rwanda affects agricultural productivity using LSMS data -- increases would support scaling the program, but decreases would suggest the program harms farmers.

3. **Exploratory research**: Investigating relationships without strong prior expectations. Initial LSMS data analysis often uses two-tailed tests when examining multiple potential correlates of poverty or wellbeing.

4. **Conventional practice in field**: Some disciplines and journals expect two-tailed tests as the default. Following conventions makes research comparable to existing literature.

### When one-tailed tests may be justified

Use a one-tailed test only when all of the following conditions are met {cite:p}`caffo2015statistical`:

1. **Strong theoretical basis for direction**: Theory clearly predicts the direction of effect, with no plausible mechanism for effects in the opposite direction.

2. **Effects in opposite direction have no policy relevance**: Detecting effects in the other direction would not change policy recommendations or scientific understanding. This is a strong claim -- are we truly unconcerned about potential harm?

3. **Decision made before seeing data**: The choice of a one-tailed test must be specified in advance, ideally in a pre-analysis plan or protocol.

4. **Increased power is important**: Sample size is limited and detecting small effects in the hypothesized direction is scientifically or practically important.

Even when these conditions are met, researchers should consider the reputational risk. One-tailed tests are sometimes viewed with suspicion as a way to achieve statistical significance with weaker evidence. Using a two-tailed test and reporting that effects are in the expected direction is often more credible than using a one-tailed test.

### Guidance for LSMS-based research

In practice, most policy research using LSMS data employs two-tailed tests. Even when interventions are designed to improve outcomes (such as conditional cash transfers intended to increase school enrollment), researchers typically use two-tailed tests for several reasons:

- Programs can have unintended negative effects that are important to detect
- Reviewers and policymakers expect two-tailed tests
- The loss in statistical power is often negligible with the large sample sizes typical in LSMS surveys
- Two-tailed tests provide a complete picture of effect uncertainty through confidence intervals

Exceptions exist for specialized research questions where directionality is unambiguous. For example, testing whether measurement error in consumption data is positive (indicating overreporting) might justify a one-tailed test because negative "measurement error" in the specified direction would instead indicate a different type of bias.

## Interpreting STATA output with directional tests

When conducting hypothesis tests in STATA using the `ttest` command, the output includes three *p*-values: one for a left-tailed test, one for a two-tailed test, and one for a right-tailed test. Researchers must select the *p*-value that corresponds to their pre-specified alternative hypothesis.

```stata
* Example: Testing if nutrition program increased child height
* H0: μ_treatment ≤ μ_control
* Ha: μ_treatment > μ_control (right-tailed)

ttest height_for_age, by(treatment_group)
```

The output will show:

```
------------------------------------------------------------------------------
         |     Obs        Mean    Std. err.   Std. dev.   [95% conf. interval]
---------+--------------------------------------------------------------------
  Control|     450      -1.234     .0456       .967      -1.324    -1.144
Treatment|     520      -1.089     .0423       .965      -1.172    -1.006
---------+--------------------------------------------------------------------
Combined |     970      -1.156     .0311       .969      -1.217    -1.095
---------+--------------------------------------------------------------------
    diff |              -.145     .0623                  -.268     -.022
------------------------------------------------------------------------------
    diff = mean(Control) - mean(Treatment)                        t = -2.3267
H0: diff = 0                                     Degrees of freedom =      968

    Ha: diff < 0                 Ha: diff != 0                 Ha: diff > 0
 Pr(T < t) = 0.0101         Pr(|T| > |t|) = 0.0202          Pr(T > t) = 0.9899
```

Since we hypothesized that treatment increases height (making the treatment mean larger, and thus the difference Control - Treatment negative), we use the **left-tailed** *p*-value: `Pr(T < t) = 0.0101`. This is less than $\alpha = 0.05$, so we reject $H_0$ and conclude the nutrition program significantly increased child height-for-age z-scores.

Using the wrong *p*-value leads to incorrect conclusions. If we mistakenly used the right-tailed *p*-value (0.9899), we would fail to reject $H_0$ despite strong evidence that the program worked. This common mistake can occur when researchers are not careful about the direction of the difference STATA calculates (group 1 minus group 2) versus the direction of their alternative hypothesis.

:::{admonition} Common mistake
:class: warning
STATA's `ttest` command calculates the difference as the first group minus the second group. When using `by(group_var)`, STATA determines which group is "first" based on the numeric or alphabetical ordering of group values. Always check the actual means in the output to verify which direction represents your alternative hypothesis.
:::

## Decision framework for selecting test type

==PLACEHOLDER: FIGURE B.8.13.2 DECISION TREE==
*Box title: Choosing between one-tailed and two-tailed tests*
*Box content description: Present this as a flowchart-style decision tree:*
*START: "I need to conduct a hypothesis test"*
- *Question 1: "Does theory clearly predict the direction of effect?"*
  - *NO → Use TWO-TAILED test*
  - *YES → Go to Question 2*
- *Question 2: "Would an effect in the opposite direction have no policy or scientific importance?"*
  - *NO → Use TWO-TAILED test*
  - *YES → Go to Question 3*
- *Question 3: "Can I specify this directional hypothesis before seeing the data?"*
  - *NO → Use TWO-TAILED test*  - *YES → Go to Question 4*
- *Question 4: "Is the gain in statistical power important given my sample size?"*
  - *NO → Consider TWO-TAILED test (more conservative, more credible)*
  - *YES → ONE-TAILED test may be justified*

When in doubt, use a two-tailed test. The cost in statistical power is usually small, and two-tailed tests are viewed as more rigorous and credible by most reviewers and policymakers.

## Key takeaways

The choice between one-tailed and two-tailed tests affects both the statistical properties of the test and its credibility to scientific and policy audiences:

1. **Two-tailed tests** are more conservative, can detect effects in either direction, and are the default choice for most research. They place half the rejection region in each tail of the distribution.

2. **One-tailed tests** are more powerful for detecting effects in the hypothesized direction but cannot detect effects in the opposite direction. They place the entire rejection region in one tail.

3. **The decision must be made before analyzing data**. Choosing a one-tailed test after observing the direction of results is a questionable research practice that inflates Type I error rates.

4. **Use one-tailed tests only when justified** by strong theory, lack of interest in opposite effects, and pre-specification of the directional hypothesis.

5. **In LSMS-based policy research**, two-tailed tests are standard practice even for interventions expected to improve outcomes, because detecting unexpected harmful effects is important for policy.

6. **STATA provides three *p*-values** for two-sample tests -- researchers must select the *p*-value corresponding to their pre-specified alternative hypothesis and verify the direction of the calculated difference.

The next section examines Type I and Type II errors, which helps explain why one-tailed tests are more powerful and introduces the trade-offs inherent in any hypothesis testing procedure.

