# The regression model

We have learned how to draw a line through a scatter plot using the least squares principle. The result is a regression equation with an intercept ($b_0$) and a slope ($b_1$) that summarize the linear relationship in our sample data. But to make full use of regression analysis for policy research, we need to move beyond this descriptive approach. We need a framework that allows us to make inferences about populations, test hypotheses, and understand what our estimates really mean.

This section introduces the **regression model** -- a formal statistical framework that treats the relationship we observe in our sample as an estimate of an underlying population relationship. This shift from description to model is crucial because it enables us to quantify uncertainty, test whether relationships are statistically meaningful, and make predictions beyond our sample.

## From description to model

When we fit a regression line to data, we are not simply describing the points we happen to have observed. We are using those points as a sample to learn about a relationship in a broader population. The Nepal data contains 7,987 women, but we want to understand something more general -- the relationship between marriage age and education for Nepali women overall, or perhaps for women in similar contexts across South Asia.

This requires us to think carefully about the **data generating process** -- the underlying mechanism that produces the values we observe. No two variables in social science are perfectly related. Even if early marriage genuinely reduces educational opportunities, we will not see that all women who married at age 15 have exactly the same years of schooling, or that the difference between marrying at 15 versus 16 produces exactly the same change for every woman. Individual circumstances, family resources, local school quality, personal motivation, and countless other factors introduce variation in the outcome.

The **population regression model** formalizes this insight:

$$Y_i = \beta_0 + \beta_1 X_i + \varepsilon_i$$

This equation describes how the dependent variable ($Y$) is generated for each individual $i$ in the population. Let us examine each component carefully.

**$\beta_0$ and $\beta_1$** are the **population parameters** -- the true, fixed values that characterize the relationship between $X$ and $Y$ in the population. We can think of $\beta_0$ as the true intercept and $\beta_1$ as the true slope. These are unknown to us; they are what we want to learn about through regression analysis.

**$\varepsilon_i$ (epsilon)** is the **error term** or **disturbance** for individual $i$. This captures everything about $Y_i$ that is not explained by the linear relationship with $X_i$. The error term is not a mistake or measurement error -- it is a fundamental part of how we model social processes.

Why do we need an error term? Consider the Nepal example again. Two women who both married at age 18 may have very different educational attainment -- one completed 8 years of schooling, another completed 12 years. The regression model says that age at marriage explains part of the variation in education (through $\beta_0 + \beta_1X_i$), but other factors also matter (captured by $\varepsilon_i$). For these two women with the same marriage age, the model predicts the same value $(\beta_0 + \beta_1 \times 18)$, but their actual education levels differ because of their different error terms.

What goes into the error term? Many things:
- Family wealth (wealthier families may provide more education)
- Parents' education levels (educated parents may value schooling more)
- Geographic location (urban vs. rural, proximity to schools)
- Ethnic or caste background (affecting educational opportunities)
- Individual ability and motivation
- Local economic opportunities (affecting incentives to stay in school)
- Random life events (illness, family crises, teacher quality)

The error term ensures the equation holds exactly for every observation. Without it, we would be claiming that $X$ alone perfectly determines $Y$, which is never true in social science.

The regression model makes specific assumptions about the error term. These assumptions are crucial because they determine whether our estimates are valid and our inferences reliable. The key assumptions are:

1. **$E(\varepsilon) = 0$**: The expected value (mean) of the error term is zero. On average across the population, the factors in the error term do not push $Y$ systematically above or below the regression line. The intercept $\beta_0$ absorbs any overall shift.

2. **$E(\varepsilon \mid X) = 0$**: More importantly, the expected value of the error is zero *conditional on* any value of $X$. This means that for women who married at age 18, the average error is zero; for women who married at age 20, the average error is also zero; and so on. This assumption is violated if variables in the error term are correlated with $X$ -- a problem called omitted variable bias that we address through multiple regression in Part 2.

3. **Constant variance**: The variance of $\varepsilon$ is the same for all values of $X$. This is the homoskedasticity assumption we encountered in section 2.3. When it is violated (heteroskedasticity), we use robust standard errors.

4. **Independence**: The error terms for different observations are independent of each other. This assumption can be violated when observations are clustered (students within schools, households within villages) or observed over time.

When these assumptions hold, ordinary least squares gives us the best possible estimates of $\beta_0$ and $\beta_1$ {cite:p}`smith2015essential`.

Sometimes we write the regression model in **expected value form**:

$$E(Y|X) = \beta_0 + \beta_1 X$$

This notation emphasizes that we are modeling the expected or average value of $Y$ conditional on knowing $X$. It omits the error term because we are focusing on the systematic relationship rather than individual deviations from it. Both forms of the model convey the same information, but the expected value form is cleaner when we want to emphasize prediction or average relationships.

The transition from fitting a line to specifying a model may seem like unnecessary formality, but it is essential. The model makes our assumptions explicit -- we can examine them, test them, and recognize when they might be violated. It distinguishes between the systematic relationship $(\beta_0 + \beta_1X)$ that we can estimate and the random variation ($\varepsilon$) that we cannot eliminate. And it sets up the statistical framework we need for hypothesis testing and confidence intervals.

## Population vs. sample

The regression model describes a relationship in the population, characterized by the unknown parameters $\beta_0$ and $\beta_1$. But we do not have data on the entire population of Nepali women. We have a sample of 7,987 women. Our task is to use this sample to estimate the population parameters.

This logic should be familiar from Chapter B.5. There, we distinguished between the population mean ($\mu$), which is unknown, and the sample mean ($\bar{x}$), which we calculate from our data and use as an estimate of $\mu$. The same distinction applies to regression:

- **$\beta_0$ and $\beta_1$**: True population parameters (unknown; what we want to learn about)
- **$b_0$ and $b_1$**: Sample estimates (calculated from our data using OLS)

Some textbooks and software use different notation for sample estimates, writing them as $\hat{\beta}_0$ and $\hat{\beta}_1$ (beta-hat-zero and beta-hat-one) to emphasize that they are estimates. We will use both $b$ and $\hat{\beta}$ notation interchangeably -- they mean the same thing.

The key insight is that $b_0$ and $b_1$ are **statistics** -- numbers calculated from sample data -- and like all statistics, they vary from sample to sample. If we could draw a different random sample of 7,987 Nepali women, we would get slightly different values for $b_0$ and $b_1$. The true population parameters $\beta_0$ and $\beta_1$ remain fixed, but our estimates bounce around them due to sampling variability.

:::{figure} /_static/figures/B.09.03.1.png
---
align: center
---
:::

This sampling variability is not a problem -- it is simply a fact we must acknowledge and account for. Just as we constructed confidence intervals for population means in Chapter B.6, we will construct confidence intervals for regression coefficients. Just as we tested hypotheses about whether $\mu$ equals some value, we will test hypotheses about whether $\beta_1$ equals zero (no relationship) or some other value.

The bridge between sample estimates and population parameters is the **sampling distribution**. If we could draw many samples and estimate the regression in each one, the distribution of $b_1$ values across those samples would form a sampling distribution centered on the true $\beta_1$. Under the assumptions we discussed in section 3.1, this sampling distribution is approximately normal when the sample size is reasonably large.

The **standard error of the slope**, $\text{SE}(b_1)$, measures the standard deviation of this sampling distribution. It tells us how much $b_1$ typically varies from sample to sample. A small standard error means the estimate is precise -- different samples would give similar results. A large standard error means substantial uncertainty -- the estimate could vary widely across samples. STATA calculates this standard error for us and reports it alongside the coefficient estimate.

The standard error depends on several factors:
- The variance of the error term (more variation in $\varepsilon$ leads to larger SE)
- The sample size (larger $n$ leads to smaller SE)
- The variance of $X$ (more variation in $X$ leads to smaller SE)

Understanding this population-versus-sample distinction prevents common mistakes. When we say "the coefficient is 0.25," we are not claiming that the true population parameter equals exactly 0.25. We are saying that 0.25 is our best estimate from this particular sample. The true value might be 0.23 or 0.27 or 0.25 exactly -- we cannot know for certain. But we can use statistical inference to quantify our uncertainty and test hypotheses about plausible values.

This framework also helps us understand what it means to "control for" other variables in multiple regression (Part 2). When we add control variables, we are attempting to reduce the error variance by explaining more of the variation in $Y$. This does not change the true $\beta_1$, but it can change our estimate $b_1$ if the controls are correlated with $X$. The population parameter is fixed; our estimate shifts as we refine our model {cite:p}`wooldridge2020introductory`.

## Interpreting the intercept ($\beta_0$)

Having established the regression model framework, we can now turn to interpretation -- understanding what the parameters mean substantively. We begin with the intercept, though in practice it often receives less attention than the slope.

The **intercept** ($\beta_0$) represents the expected value of the dependent variable when the independent variable equals zero:

$$\text{When } X = 0, \text{ then } E(Y|X=0) = \beta_0$$

Returning to our Nepal example, suppose our estimated regression equation is:

$$\widehat{\text{education}} = 3.82 + 0.25 \times \text{marriage age}$$

The intercept tells us: when marriage age equals zero, the predicted years of education is 3.82. But marriage age cannot be zero -- women do not marry at birth. The intercept here is not substantively meaningful. It is simply the mathematical value needed to anchor the regression line at the correct height given the slope and the data.

This is **very common** in regression analysis. Often, $X = 0$ is either impossible (age, income, test scores cannot be negative or zero) or lies far outside the observed data range (no women in the sample married at age zero). In such cases, do not waste effort interpreting the intercept substantively. Acknowledge its mathematical role but focus interpretation on the slope.

When is the intercept meaningful? Three situations:

**First**, when zero is a substantively meaningful and observed value of $X$. If we regress household food expenditure on household size, and $X = 0$ represents single-person households (which do exist), then the intercept tells us the expected food expenditure for single-person households. This is interpretable.

**Second**, when we have **centered** the independent variable by subtracting its mean. If we create $X_{\text{centered}} = \text{marriage age} - 18$ (subtracting the mean marriage age), then $X_{\text{centered}} = 0$ corresponds to a woman who married at the average age. The intercept then represents the predicted education for an average-age marriage, which is meaningful. Centering is a useful transformation when we want an interpretable intercept.

**Third**, when $X$ is a binary variable (which we discuss in section 3.5), the intercept represents the expected value for the reference group $(X = 0)$. This is always interpretable because the reference group actually exists in the data.

For continuous variables like marriage age that do not include zero, the key message is simple: **do not over-interpret the intercept**. Reporting it is fine -- it is part of the regression equation and necessary for making predictions. But do not struggle to give it substantive meaning when none exists. Save your interpretive energy for the slope, which almost always matters more for policy questions.

One technical note: the intercept does play a role in satisfying the assumption $E(\varepsilon) = 0$. By including an intercept, we allow the regression line to shift up or down to match the average level of $Y$ in the data. This ensures that the residuals average to zero. A regression "through the origin" (forcing the intercept to be zero) is rarely appropriate in social science {cite:p}`smith2015essential`.

## Interpreting the slope ($\beta_1$): continuous $X$

The **slope** is the heart of most regression analyses. It quantifies the relationship between $X$ and $Y$ -- precisely what we want to know for policy purposes. But interpreting slopes correctly requires care. Small wording changes can shift from accurate interpretation to causal claims we cannot support. This section provides templates and examples to build your interpretation skills.

For a **continuous independent variable**, the slope tells us the expected change in $Y$ associated with a one-unit increase in $X$. The interpretation template is:

> **As $X$ increases by one unit, the expected value of $Y$ increases/decreases by $\beta_1$ units.**

Let us break down the critical elements of this template:

**Direction**: Does $Y$ increase or decrease as $X$ increases? A positive slope means increase; a negative slope means decrease. State this clearly. Do not say "changes by" without specifying the direction.

**Magnitude**: How large is the change? State the value of $\beta_1$. This is the effect size -- how much $Y$ moves per unit of $X$.

**Units**: Specify units for both variables. A slope of 0.25 means nothing without knowing the units. Is it 0.25 years of education per year of marriage age? Or 0.25 percentage points? Or 0.25 thousands of dollars? Units matter for judging whether an effect is large or small.

**"Expected" or "on average"**: Use language that acknowledges variation. We are not saying every woman who delays marriage by one year gains exactly 0.25 years of education. We are saying this is the average relationship, the expected value. Individual women may gain more or less depending on factors in the error term.

Applying this template to our Nepal example where $b_1 = 0.25$:

> **Correct interpretation**: "As women delay age of first marriage by one additional year, expected educational attainment increases by 0.25 years. On average, each year of delayed marriage is associated with completing an additional three months of schooling."

Notice several features of this interpretation:
- Direction clearly stated (increases)
- Magnitude specified (0.25 years)
- Units given for both $X$ (years of marriage age) and $Y$ (years of education)
- Acknowledgment of average/expected relationship
- Translated 0.25 years into "three months" to make it more concrete

Let us see what a **bad interpretation** looks like:

> ❌ "Marriage age affects education by 0.25."

This fails nearly every criterion. No direction. No units. The word "affects" suggests causation. The number 0.25 is meaningless without context.

> ❌ "If we increase marriage age, education will increase by 0.25 years."

This sounds causal ("if we increase... will increase"). We cannot claim that intervening to change marriage age will change education based on observational data. This also sounds deterministic ("will increase") rather than acknowledging variation.

> ❌ "The coefficient on marriage age is 0.25 and it is significant."

This provides statistical information (significance) but no substantive interpretation. What does 0.25 mean? Always interpret the magnitude in substantive terms, not just statistical terms.

Let us practice with several conceptual templates from different policy contexts to build intuition:

**Example 1: Health policy**
Regression of infant mortality rate (deaths per 1,000 live births) on physicians per 1,000 population across 150 countries. Suppose $b_1 = -2.3$.

> **Interpretation**: "As the number of physicians per 1,000 population increases by one, the expected infant mortality rate decreases by 2.3 deaths per 1,000 live births. Countries with more physicians per capita tend to have lower infant mortality, with each additional physician per 1,000 people associated with approximately two fewer infant deaths per 1,000 births."

**Example 2: Environmental policy**
Regression of particulate matter concentration (PM2.5 in µg/m³) on distance from nearest highway (kilometers) using air quality monitoring stations. Suppose $b_1 = -1.8$.

> **Interpretation**: "As distance from the nearest highway increases by one kilometer, expected PM2.5 concentration decreases by 1.8 µg/m³. Monitoring stations farther from highways tend to record lower particulate matter levels, with each additional kilometer of distance associated with a reduction of 1.8 µg/m³ on average."

**Example 3: Economic development**
Regression of household per capita consumption expenditure (local currency units per month) on years of education of household head. Suppose $b_1 = 450$.

> **Interpretation**: "As the household head's years of education increase by one year, expected household per capita consumption expenditure increases by 450 local currency units per month. Households whose heads have more education tend to have higher consumption levels, with each additional year of schooling associated with 450 units higher monthly per capita expenditure on average."

These examples illustrate how the basic template adapts to different contexts while maintaining the core elements: direction, magnitude, units, and acknowledgment that we are describing average relationships.

A few additional points about interpreting slopes:

**Standardized vs. unstandardized coefficients**: The slopes we have discussed (0.25, $-2.3$, $-1.8$, 450) are **unstandardized coefficients** -- they are expressed in the original units of the variables. Sometimes researchers report **standardized coefficients** measured in standard deviation units, which can facilitate comparing effect sizes across variables with different units. We focus on unstandardized coefficients because they have clearer substantive interpretations for policy audiences.

**Practical vs. statistical significance**: A slope can be statistically significant (we are confident it is not zero) without being practically important. Conversely, a substantively large slope might not reach statistical significance in a small sample. Always consider both: Is the relationship statistically reliable? And is the magnitude large enough to matter for policy? We return to hypothesis testing in section 6.

**Linearity assumption**: Our interpretation assumes the relationship is linear -- the same one-unit change in $X$ produces the same expected change in $Y$ regardless of where we start. If marriage age increases from 15 to 16, we expect the same education gain as increasing from 24 to 25. This assumption may not hold. Always examine scatter plots to check linearity before interpreting slopes.

Finally, resist the temptation to interpret slopes causally unless you have strong research design supporting causal inference. The language "increases... expected value increases" describes association. The language "if we increase... will increase" implies causation. This distinction matters enormously for policy, which is why we emphasize it again in the box that follows.

==PLACEHOLDER: BOX correlation does not imply causation==

:::{warning} Correlation does not imply causation
After learning to estimate regression models and interpret coefficients, it is tempting to read policy recommendations directly from the results. If delaying marriage by one year is associated with 0.25 more years of education, should we implement policies to delay marriage to increase education? The answer requires extreme caution.

**Regression shows association, not causation.** The coefficient tells us that in our data, women who married later also have more education. But this pattern can arise through multiple mechanisms:

**Reverse causation**: Perhaps education delays marriage rather than marriage affecting education. Women who stay in school longer naturally marry later because they are still students. The arrow of causation may run backward: education → marriage age.

**Confounding**: A third variable may influence both marriage age and education. Wealth is an obvious candidate. Wealthier families can afford to keep daughters in school longer, and they may also delay marriage for cultural or economic reasons. We observe the association between marriage age and education, but wealth is the common cause:

```
         Wealth
        /      \
       ↓        ↓
  Marriage  Education
     Age
```

Poor families may marry daughters early *and* withdraw them from school early for the same underlying reason -- economic necessity. The correlation between marriage age and education reflects their common dependence on wealth, not necessarily a causal relationship between them.

**Selection**: Women who delay marriage may differ in unobservable ways from those who marry early -- perhaps in motivation, ability, family support, or future orientation. These unmeasured characteristics may drive both marriage timing and educational attainment. We cannot separate the effect of marriage age from the effect of these characteristics.

These are not merely theoretical concerns. Research on child marriage faces all these challenges. Some studies use quasi-experimental designs (changes in minimum marriage age laws, for instance) to establish more credible causal estimates. Others use statistical techniques like instrumental variables to address confounding. But ordinary regression alone cannot distinguish between these causal stories.

**Language matters enormously**. Compare these statements:

✓ **Appropriate**: "Delayed marriage is associated with higher educational attainment."
✓ **Appropriate**: "Women who marry later tend to have more education."
✓ **Appropriate**: "Each additional year of marriage age is correlated with 0.25 more years of schooling."

❌ **Inappropriate**: "Delaying marriage increases education."
❌ **Inappropriate**: "Early marriage causes lower education."
❌ **Inappropriate**: "To increase education, we should delay marriage."

The first set acknowledges association. The second set claims causation. Use associational language until your research design supports causal inference.

**When can we claim causation?** Randomized experiments provide the strongest evidence because random assignment breaks the correlation between treatment and confounders. Quasi-experimental designs (regression discontinuity, difference-in-differences, instrumental variables) can support causal claims under specific assumptions. We explore these designs in later chapters. But observational regression alone -- no matter how large the sample or how statistically significant the results -- cannot prove causation.

Does this mean regression is useless for policy? Not at all. Documenting associations is valuable. Showing which factors correlate with outcomes guides where to look for causal mechanisms. Regression can test whether patterns predicted by theory actually appear in data. And when combined with strong research designs, regression is a powerful tool for causal inference.

But we must be honest about limitations. Present regression results as evidence of associations. Discuss plausible causal stories but acknowledge alternatives. Recognize that policy interventions may not produce the effects implied by observational correlations. This honesty builds credibility and leads to better policy decisions {cite:p}`angrist2009mostly`.
:::

## Interpreting the slope ($\beta_1$): binary $X$

Not all independent variables are continuous. Often we want to examine differences between two groups -- an intervention group versus a control group, urban versus rural areas, program participants versus non-participants. These situations call for a **binary independent variable**, also called a dummy variable or indicator variable, which takes only two values: 0 and 1.

Binary variables are coded so that one category (the **reference group**) receives the value 0, and the other category (the **comparison group**) receives the value 1. The choice of reference group is arbitrary -- researchers simply pick whichever makes interpretation clearer.

When the independent variable is binary, regression produces results we can already interpret using tools from Chapter B.6, but the regression framework adds flexibility and connects to multiple regression in Part 2. Let us see how interpretation changes.

Consider extending our Nepal analysis by creating a binary variable for whether a woman has children. In the MICS dataset, we can construct this variable:

```stata
* Generate binary variable for having children
* Variable hh6 in MICS contains number of children ever born
generate has_children = (hh6 > 0) if !missing(hh6)
label variable has_children "Has at least one child (1=yes, 0=no)"
label define children_lbl 0 "No children" 1 "Has children"
label values has_children children_lbl

* Check the variable
tabulate has_children
```

This creates a variable that equals 1 for women who have had at least one child and 0 for women who have never had children. Let us regress education on this binary variable:

```stata
regress edu has_children, robust
```

**[FIGURE: Placeholder for regression output with binary IV]**
*Description: STATA output table from the regression above. Show the standard regression output format with the coefficient table. The coefficient on has_children should be approximately $-0.73$ (negative), with SE around 0.12, t-statistic around $-6$, and $p < 0.001$. The intercept should be approximately 6.9. Include all standard columns: coefficient, robust SE, $t$, *p*-value, 95% CI. Mark this as hypothetical output based on MICS Nepal data structure, since actual values would need to be computed.*

Suppose the results show $b_1 = -0.73$ for `has_children`. How do we interpret this?

The interpretation template for binary variables is:

> **The group with $X = 1$ has $\beta_1$ units higher/lower $Y$, on average, than the group with $X = 0$.**

Applying this to our example:

> "Women who have children have 0.73 fewer years of education, on average, than women who have no children."

Notice the structure:
- We compare the two groups explicitly (has children vs. no children)
- We state the direction (fewer, i.e., negative)
- We specify the magnitude (0.73 years)
- We use "on average" to acknowledge variation

We can equivalently say:
- "Having children is associated with 0.73 fewer years of education on average."
- "Women with at least one child have completed 0.73 fewer years of schooling than childless women, on average."

**The key insight**: When $X$ is binary, the slope coefficient $\beta_1$ equals the **difference in means** between the two groups. This is exactly what we would calculate with a *t*-test in Chapter B.6. Let us verify:

```stata
* Compare means of education between the two groups
ttest edu, by(has_children)

* This will show:
* Mean for has_children=0 (no children): approximately 6.9 years
* Mean for has_children=1 (has children): approximately 6.2 years
* Difference: 6.2 − 6.9 = −0.73 years
```

The *t*-test confirms that women with children average 0.73 fewer years of education. The regression coefficient is identical to this difference. This demonstrates that **regression generalizes the *t*-test** -- the *t*-test is a special case of regression with a binary independent variable.

==PLACEHOLDER: FIGURE B.9.2.X binary regression==
Description: Scatter plot with jittered points showing education (y-axis, 0-16 years) against has_children (x-axis, shown at 0 and 1 with slight horizontal jittering to prevent overplotting). Overlay two horizontal lines: one at the mean education for has_children=0 (approximately 6.9 years), one at the mean for has_children=1 (approximately 6.2 years). Draw the regression line connecting these two means. Annotate the vertical distance between the two means as "$b_1 = -0.73$". Use different colors or symbols for the two groups. Include a caption explaining that with binary $X$, the regression line simply connects the two group means, and the slope equals the difference in means.

Geometrically, the regression line with a binary $X$ simply connects the two group means. The slope is the vertical distance between them. The fitted line has only two points that matter -- the predicted values at $X = 0$ and $X = 1$ -- and these equal the group means.

This connection to the *t*-test also means that hypothesis testing works the same way. When we test $H_0: \beta_1 = 0$ in a regression with binary $X$, we are testing whether the two group means differ -- exactly what the *t*-test does. The *p*-value from the regression t-statistic will match (or be very close to) the *p*-value from an independent-samples *t*-test. The regression approach uses the same principles we already learned in Chapter B.6.

**Interpreting the intercept with binary *X***: When $X$ is binary, the intercept takes on clear substantive meaning. It is the expected value of $Y$ when $X = 0$ -- that is, the mean outcome for the reference group.

In our example, the intercept $b_0 \approx 6.9$ means that women with no children (the reference group where `has_children = 0`) average 6.9 years of education. The coefficient $b_1 = -0.73$ tells us that women with children score 0.73 years lower. Therefore, the mean for women with children is $6.9 + (-0.73) = 6.17$ years.

We can write out the predictions explicitly:

For women with no children $(X = 0)$:
$$\hat{Y} = 6.9 + (-0.73) \times 0 = 6.9 \text{ years}$$

For women with children $(X = 1)$:
$$\hat{Y} = 6.9 + (-0.73) \times 1 = 6.17 \text{ years}$$

The regression equation encodes the two group means using the intercept (reference group mean) and slope (difference from reference group).

**Creating binary variables**: Most datasets do not provide binary variables ready-made. You create them from categorical or continuous variables using `generate` with a logical condition:

```stata
* Create binary from continuous variable
generate married_young = (marriage_age < 18) if !missing(marriage_age)

* Create binary from categorical variable
generate urban = (residence == 1) if !missing(residence)
* Assuming residence coded as 1=urban, 2=rural

* Always label binary variables clearly
label variable married_young "Married before age 18 (1=yes, 0=no)"
label define young_lbl 0 "Married at 18+" 1 "Married before 18"
label values married_young young_lbl
```

The condition in parentheses evaluates to 1 if true and 0 if false. The `if !missing()` ensures that missing values remain missing rather than being coded as 0.

**Choosing the reference group**: Since coding is arbitrary (we could define `has_children = 1` for no children and 0 for has children), always label variables clearly and state which category is the reference group. Coefficients will have opposite signs depending on which group is 0 versus 1, but the substantive conclusion remains the same.

**Looking ahead**: Binary independent variables become even more useful in multiple regression (Part 2), where we can control for other factors while comparing groups. They also extend naturally to categorical variables with more than two categories, which we explore in later chapters. For now, recognize that regression with binary $X$ is conceptually identical to comparing two group means, but expressed in a framework that generalizes to more complex analyses {cite:p}`wooldridge2020introductory`.

The ability to handle both continuous and binary independent variables -- and to interpret both correctly -- is essential for policy analysis. Most regression analyses combine the two types, examining continuous relationships while comparing groups. Section 3 has equipped you with interpretation templates for both. The next section turns from interpretation to implementation: how do we actually estimate these models using STATA?

