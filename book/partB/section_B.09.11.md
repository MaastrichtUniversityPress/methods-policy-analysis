# From one to many independent variables

## The limitation of simple regression

In the previous sections, we examined the relationship between age at marriage and education attainment among women in Nepal using simple regression. We found a statistically significant positive relationship: each additional year of delayed marriage was associated with 0.25 additional years of education $(p < 0.001)$. This tells us something important about the association between these two variables. But is this the complete picture?

Consider what we know about factors that influence women's education attainment. Marriage age is surely one factor, but many others also play a role. A woman from a wealthy urban family with highly educated parents likely has very different educational opportunities than a woman from a poor rural family whose parents never attended school. Regional differences matter too. In Nepal, educational access and gender norms vary considerably between the mountain regions, hills, and Terai plains {cite:p}`unicef2019nepal`. Ethnic and caste differences create further variation in educational opportunities and expectations around marriage timing {cite:p}`ghimire2006marriage`.

All of these factors -- household wealth, parents' education, geographic region, ethnicity, urban versus rural residence, number of siblings -- potentially affect both marriage timing and educational attainment. In our simple regression model, all of these influences were lumped together into the error term $\varepsilon$. We wrote:

$$\text{Education}_i = \beta_0 + \beta_1 (\text{Marriage age})_i + \varepsilon_i$$

But that error term contains a great deal of systematic variation. If these omitted factors correlate with marriage age, our estimate of $\beta_1$ may be biased. This is the problem of **omitted variable bias**.

For example, imagine that wealthier families both encourage longer schooling and allow daughters to marry later. If we do not account for household wealth, part of the association we attribute to marriage age actually reflects the effect of wealth. Our coefficient on marriage age would be biased upward -- it captures both the direct relationship between marriage timing and education and the indirect relationship operating through wealth.

This is not a problem unique to the Nepal example. Whenever we study social phenomena, multiple factors operate simultaneously. A policy analyst examining the effect of:

- Microfinance access on household income must consider existing wealth, education, entrepreneurial experience, social networks, and regional economic conditions
- Vaccination campaigns on child mortality must account for baseline health infrastructure, maternal education, household sanitation, and nutritional status
- Agricultural extension programs on crop yields must control for farm size, soil quality, rainfall patterns, access to markets, and farmer education levels

Simple regression, by definition, can include only one independent variable. Everything else goes into the error term. To address this limitation, we need **multiple regression**.

:::{figure} /_static/figures/B.09.11.1.png
---
align: center
---
:::

## The multiple regression model

Multiple regression extends simple regression by including several independent variables simultaneously. The population model becomes:

$$Y_i = \beta_0 + \beta_1 X_{1i} + \beta_2 X_{2i} + \beta_3 X_{3i} + \ldots + \beta_k X_{ki} + \varepsilon_i$$

where:
- $Y_i$ is the dependent variable for observation $i$
- $X_{1i}, X_{2i}, \ldots, X_{ki}$ are $k$ independent variables
- $\beta_0$ is the intercept
- $\beta_1, \beta_2, \ldots, \beta_k$ are the slope coefficients for each independent variable
- $\varepsilon_i$ is the error term

For our Nepal example, we might specify:

$$\text{Education}_i = \beta_0 + \beta_1 (\text{Marriage age})_i + \beta_2 (\text{Wealth})_i + \beta_3 (\text{Mother's education})_i + \beta_4 (\text{Father's education})_i + \beta_5 (\text{Urban})_i + \beta_6 (\text{Region})_i + \varepsilon_i$$

The fundamental principle remains the same: ordinary least squares (OLS) finds the coefficients that minimize the sum of squared residuals:

$$\min \sum (Y_i - \hat{Y}_i)^2$$

The difference is that now we are minimizing across multiple dimensions simultaneously.

### Geometric intuition: from lines to planes to hyperplanes

In simple regression with one independent variable, we visualized the relationship as a scatter plot in two dimensions. The regression line was the best-fit line through those points.

When we add a second independent variable, we move into three dimensions. Each observation now has three values: $Y$ (the outcome), $X_1$ (first independent variable), and $X_2$ (second independent variable). Instead of fitting a line, we fit a **plane** through a cloud of points in three-dimensional space {cite:p}`smith2015essential`. The plane tilts in the $X_1$ direction according to $\beta_1$ and in the $X_2$ direction according to $\beta_2$.

[PLACEHOLDER: 3D scatter plot showing points in space ($Y$, $X_1$, $X_2$) with regression plane. The plane should be partially transparent to show points above and below. Include axes labels and indication of how the plane slopes in each direction.]

With three independent variables, we would need four dimensions (one for $Y$, three for the $X$ variables). We cannot easily visualize this, but mathematically the principle extends naturally: we fit a three-dimensional hyperplane in four-dimensional space. With $k$ independent variables, we fit a k-dimensional hyperplane in $(k+1)$-dimensional space.

While we lose the ability to visualize beyond three dimensions, the concept remains the same: we find the multidimensional surface that comes closest to all the data points, where "closest" means minimizing the sum of squared vertical distances from points to the surface {cite:p}`wooldridge2020introductory`.

The key insight is that each coefficient represents the slope of this surface in one particular direction, holding position in all other directions constant.

## New interpretation: "holding other factors constant"

The move from simple to multiple regression fundamentally changes how we interpret coefficients. This change is so important that it bears repeating until it becomes automatic.

**Simple regression interpretation:**
"As $X$ increases by one unit, expected $Y$ changes by $\beta_1$ units."

**Multiple regression interpretation:**
"**Holding other factors constant**, as $X$ increases by one unit, expected $Y$ changes by $\beta_1$ units."

Those four words -- "holding other factors constant" -- are essential. Without them, the interpretation is incorrect.

### Interpretation template for multiple regression

For our Nepal example, consider this multiple regression:

```stata
regress edu marriage_age windex5 helevel hedlevel urban, robust
```

where:
- `edu` = highest level of education completed (years)
- `marriage_age` = age at first marriage or union
- `windex5` = wealth index quintile (1=poorest, 5=richest)
- `helevel` = mother's education level (years)
- `hedlevel` = father's education level (years)
- `urban` = urban residence (1=urban, 0=rural)

Suppose the coefficient on `marriage_age` is 0.18 (we will see later why this differs from our simple regression estimate of 0.25). The correct interpretation is:

> "**Holding constant household wealth, mother's education, father's education, and urban/rural residence**, each additional year of delayed marriage is associated with 0.18 additional years of education, on average."

Alternative phrasings that mean the same thing:
- "**All else equal**, each additional year of delayed marriage is associated with 0.18 additional years of education."
- "**Controlling for** household wealth, parental education, and place of residence, each additional year of delayed marriage is associated with 0.18 additional years of education."
- "**Ceteris paribus** [Latin: other things being equal], each additional year of delayed marriage is associated with 0.18 additional years of education."

All of these phrases signal that we are examining the relationship between marriage age and education while accounting for other observable factors.

Notice also what we still cannot say: we cannot say that delaying marriage "causes" or "increases" education. Multiple regression controls for observed confounders, but it remains fundamentally an analysis of associations in observational data. Causation requires additional design features (randomization, natural experiments, instrumental variables) that we will explore in later chapters.

### Why did the coefficient change?

In simple regression, the coefficient on marriage age was 0.25. In multiple regression with controls, it is 0.18. Why?

The simple regression coefficient captured two things:
1. The direct association between marriage age and education
2. The indirect associations operating through correlated factors (wealth, parental education, etc.)

By adding control variables, we separate these components. The 0.18 coefficient represents the association between marriage age and education among women who have similar wealth, similar parental education, and similar urban/rural status. The difference $(0.25 - 0.18 = 0.07)$ represents the portion of the simple regression relationship that was actually due to confounding by these other factors.

This is exactly what we want. If our research question is "What is the relationship between marriage timing and education?", we want to know the relationship independent of other factors. Multiple regression allows us to isolate this relationship (or at least get closer to doing so) {cite:p}`angrist2009mostly`.

## What "holding constant" means

The phrase "holding other factors constant" appears in every multiple regression interpretation, but what does it actually mean? Let us develop three different ways of understanding this concept: intuitive, visual, and mathematical.

### Intuitive understanding: making fair comparisons

When we say we are "holding wealth constant," we mean we are comparing women who have the same level of wealth but differ in their age at marriage.

Imagine two women in our Nepal dataset:
- Woman A: married at age 18, household in 3rd wealth quintile, mother has 5 years education, father has 7 years education, lives in urban area
- Woman B: married at age 20, household in 3rd wealth quintile, mother has 5 years education, father has 7 years education, lives in urban area

These women are identical on all the control variables (wealth, parental education, urban residence) but differ by two years in marriage age. If Woman A has 8 years of education and Woman B has 8.5 years, that 0.5-year difference is associated with the two-year difference in marriage age, holding other factors constant.

Of course, our dataset contains thousands of women, not just these two. Multiple regression is essentially finding many such comparisons across all the data and averaging them to produce the coefficient estimate {cite:p}`gelman2007data`. Women with the same values on the control variables but different marriage ages form comparison groups. The coefficient tells us the average difference in education associated with a one-year difference in marriage age within these groups.

### Visual understanding: slopes on the regression plane

Return to the three-dimensional visualization with two independent variables. The regression plane tilts in space. If we move along the plane in the $X_1$ direction while keeping $X_2$ constant (that is, we move parallel to the $X_1$ axis), the slope we encounter is $\beta_1$. If we move in the $X_2$ direction while keeping $X_1$ constant, the slope is $\beta_2$.

:::{figure} /_static/figures/B.09.11.3.png
---
align: center
---
:::


The coefficient $\beta_1$ is literally the slope of the plane in the $X_1$ direction when you do not change position in the $X_2$ direction. This is what "holding constant" means geometrically: keeping your position fixed in all directions except the one you are examining.

### Mathematical understanding: partial derivatives

For those comfortable with calculus, the multiple regression coefficient is a partial derivative. Given:

$$Y = \beta_0 + \beta_1X_1 + \beta_2X_2 + \beta_3X_3 + \varepsilon$$

The coefficient $\beta_1$ is:

$$\beta_1 = \partial Y/\partial X_1$$

The partial derivative $\partial Y/\partial X_1$ measures the rate of change in $Y$ with respect to $X_1$ while treating $X_2$, $X_3$, and all other variables as constants. This is the formal mathematical definition of "holding other factors constant" {cite:p}`wooldridge2020introductory`.

You do not need to know calculus to use or interpret multiple regression. The intuitive and visual understandings are sufficient for applied work. But if you do know calculus, recognizing that coefficients are partial derivatives provides a precise mathematical foundation for the "holding constant" interpretation.

### What "holding constant" is NOT

It is important to clarify what multiple regression does not do.

**Multiple regression is not experimental control.** We are not manipulating variables or assigning women to different marriage ages. We are analyzing observational data -- data on women who made their own choices (or had choices made for them by families and communities) about marriage timing. The data contains variation in marriage age, and we are examining how that variation associates with education while accounting for other observed factors.

**Multiple regression only controls for variables we include.** If an important confounder is unmeasured or omitted from the model, bias remains. For example, if we do not include measures of individual ability, motivation, or family attitudes toward education, and these factors affect both marriage age and schooling, our coefficient remains biased. Multiple regression controls only for what we measure and include {cite:p}`pearl2016causal`.

**Multiple regression does not create equivalent groups.** Unlike randomized experiments, where treatment and control groups are statistically equivalent on both observed and unobserved characteristics, regression can only account for observed differences. Selection bias may persist due to unmeasured confounders.

This is why we continue to avoid causal language. Multiple regression improves on simple regression by controlling for observable confounders, but it does not eliminate all threats to causal inference.

## Control variables

In multiple regression, we distinguish between variables based on our research interest.

**Main independent variable(s)**: The variable(s) we are primarily interested in understanding. In the Nepal example, marriage age is our main independent variable because our research question focuses on the relationship between marriage timing and education.

**Control variables**: Additional independent variables included not because we are interested in their coefficients per se, but because we need to account for them to reduce bias in the coefficient on our main variable(s).

### Purpose of control variables

Why include control variables? Three related reasons:

**1. Reduce omitted variable bias**

As we discussed earlier, omitting a variable that affects both $Y$ and $X$ creates bias in the coefficient on $X$. Including that variable as a control reduces this bias.

The formal result from econometric theory is that if the true model is:

$$Y = \beta_0 + \beta_1X_1 + \beta_2X_2 + \varepsilon$$

but we estimate only:

$$Y = \beta_0 + \beta_1X_1 + \varepsilon$$

then our estimate of $\beta_1$ will be biased. The bias is:

$$\text{Bias} = \beta_2 \times \frac{\text{Cov}(X_1, X_2)}{\text{Var}(X_1)}$$

The bias depends on two things: (1) the effect of the omitted variable $X_2$ on $Y$ (captured by $\beta_2$), and (2) the correlation between $X_1$ and $X_2$. If either is zero, there is no bias. But in social science, factors are often correlated, creating bias {cite:p}`angrist2009mostly`.

Including $X_2$ as a control eliminates this source of bias (assuming we have measured $X_2$ without error and specified the functional form correctly).

**2. Account for confounding**

Confounding occurs when a third variable influences both the independent and dependent variables, creating a spurious association between them.

In our Nepal example, household wealth is a confounder. Wealthier households can afford to keep daughters in school longer and may also have different marriage timing norms. If we do not control for wealth, part of the relationship between marriage age and education reflects the confounding influence of wealth.

:::{figure} /_static/figures/B.09.11.4.png
---
align: center
---
:::

By including wealth as a control variable, we block the confounding path Wealth → Marriage age, Wealth → Education, allowing us to isolate the direct association between marriage age and education.

**3. Demonstrate thoroughness and transparency**

In policy research, including relevant control variables demonstrates that you have thought carefully about alternative explanations and have attempted to account for them. Even if a control variable is not statistically significant, including it shows that you considered it.

Transparency about which factors you controlled for (and which you could not) allows readers to judge the credibility of your analysis. It is much better to acknowledge that you controlled for wealth, parental education, and region but could not control for individual ability or family attitudes than to present results without controls and hope readers do not notice the potential confounders.

### How to select control variables

The selection of control variables should be **theory-driven**, not **data-driven**. Do not choose controls based on statistical criteria like significance or $R^2$. Instead, ask:

1. **Does theory suggest this variable affects the dependent variable?** If social science theory and prior research indicate that a variable influences the outcome, consider including it.

2. **Is this variable correlated with my main independent variable?** If a variable affects $Y$ but is uncorrelated with $X$, it is not a confounder (though it may still improve precision by reducing residual variance). Focus on variables likely to be correlated with both.

3. **Is this variable a pre-treatment characteristic?** Include only variables measured before or independently of the main independent variable. Do not control for variables that might themselves be affected by the main independent variable, as this can induce bias (the "bad control" problem) {cite:p}`angrist2009mostly`.

4. **Can I actually measure this variable?** Some theoretically important variables may be unmeasurable (individual ability, family attitudes, etc.). Control for what you can measure, and acknowledge limitations due to unmeasured confounders in your interpretation.

For the Nepal child marriage example, we would include as controls:

- **Wealth index** (`windex5`): Household economic status affects both educational investment and marriage decisions
- **Mother's education** (`helevel`): Maternal education strongly predicts both daughters' schooling and marriage timing {cite:p}`basu1992culture`
- **Father's education** (`hedlevel`): Paternal education also influences family decisions about schooling and marriage
- **Urban/rural residence** (`urban`): Urban areas typically have better educational access and different marriage norms
- **Region**: Geographic variation in educational access and cultural norms around marriage in Nepal {cite:p}`unicef2019nepal`
- **Ethnicity/caste**: Different ethnic and caste groups have varying educational opportunities and marriage practices {cite:p}`ghimire2006marriage`

These variables are all measured at the household or community level and are arguably predetermined relative to individual marriage timing and education. They are all theoretically relevant based on prior research on education and marriage in South Asia.

### Common mistakes in selecting controls

**Mistake 1: Kitchen sink regression**
Including every available variable "just in case" leads to overfitting, multicollinearity, loss of degrees of freedom, and difficulty interpreting results. Only include variables justified by theory.

**Mistake 2: Data-driven selection**
Running many regressions and including only variables that are "significant" is a form of p-hacking. It capitalizes on chance and produces biased results. Decide on controls before looking at results, ideally based on pre-registered analysis plans.

**Mistake 3: Controlling for mediators**
If $X$ affects $Y$ through an intermediate variable M (that is, $X \to M \to Y$), controlling for M blocks the pathway we want to study. For example, if marriage age affects education partly by influencing household formation and time use, controlling for these mediators would underestimate the relationship between marriage age and education.

**Mistake 4: Dropping controls because they are "not significant"**
If theory says a variable is a confounder, include it even if its coefficient is not statistically significant. Its purpose is to reduce bias in other coefficients, not to be significant itself.

The principle is simple: let theory guide specification. When in doubt, err on the side of including a theoretically relevant control rather than omitting it.

### Controls in STATA

Adding control variables to a regression in STATA is straightforward. Simply list all independent variables after the dependent variable:

```stata
* Simple regression (for comparison)
regress edu marriage_age, robust

* Multiple regression with controls
regress edu marriage_age windex5 helevel hedlevel urban, robust
```

STATA will estimate coefficients for all variables simultaneously and produce standard errors, t-statistics, *p*-values, and confidence intervals for each.

We can compare the results side by side:

```stata
* Store simple regression results
quietly regress edu marriage_age, robust
estimates store model1

* Store multiple regression results
quietly regress edu marriage_age windex5 helevel hedlevel urban, robust
estimates store model2

* Display results in table
esttab model1 model2, se star(* 0.10 ** 0.05 *** 0.01) ///
    mtitles("Simple" "Multiple") ///
    title("Effect of Marriage Age on Education in Nepal")
```

This produces a table showing how the coefficient on `marriage_age` changes when we add controls -- making visible the reduction in omitted variable bias.

