# Assumptions and diagnostics: heteroskedasticity

In the previous sections, we learned how to estimate and interpret regression models. We tested hypotheses about relationships between variables and constructed confidence intervals. But all of this inference -- the hypothesis tests, the *p*-values, the confidence intervals -- rests on certain assumptions about our data and our model. When these assumptions are violated, our conclusions can be misleading.

One of the most common violations in policy research is **heteroskedasticity**, a situation where the variability of our outcome changes across different values of our independent variable. The good news is that heteroskedasticity doesn't affect our coefficient estimates themselves. The bad news is that it makes our standard errors wrong, which means all our hypothesis tests and confidence intervals become unreliable. Fortunately, there's a straightforward solution that has become standard practice in applied work.

## What is heteroskedasticity?

When we estimate a regression model, we make several assumptions about the error term ($\varepsilon$). One of these assumptions is **homoskedasticity**, which means "same spread" or "constant variance." Under homoskedasticity, the variance of the errors remains constant across all values of the independent variable.

To understand this visually, return to our Nepal child marriage example. Recall that we regressed years of education on age at first marriage for 7,987 women. When we look at the scatter plot with the regression line, homoskedasticity means that the vertical spread of points around the line should be roughly the same whether we're looking at women who married at age 15 or women who married at age 25.

==PLACEHOLDER: FIGURE B.9.7.X Scatter Plot==
Scatter plot showing education vs. age at marriage with regression line. Panel (a) shows homoskedastic pattern: points scattered evenly around line at all $X$ values. Panel (b) shows heteroskedastic pattern: spread of points increases as age at marriage increases, creating a funnel shape widening to the right.

In panel (a) of the figure, we see homoskedasticity. The distance from the regression line to the data points -- these distances are our residuals -- remains roughly constant as we move from left to right along the X-axis. Some women have more education than predicted, some have less, but the amount of variation is similar across all marriage ages.

Panel (b) shows a different pattern. At younger marriage ages, the points cluster tightly around the line. But as marriage age increases, the spread widens considerably. This funnel or cone shape is the classic signature of **heteroskedasticity**, meaning "different spread" or "non-constant variance." The variance of the errors is changing as $X$ changes.

Why might we see heteroskedasticity in the Nepal data? Consider what happens as women delay marriage. For women marrying very young -- say at age 12 or 13 -- there are strong social and economic forces at work, often related to poverty, that limit their educational opportunities. The outcome is more constrained: nearly all have very low education. But for women who marry later, the reasons vary much more. Some marry later because they're pursuing education. Others marry later for different reasons entirely -- family circumstances, geographic mobility, personal choice -- and their educational attainment varies widely. This growing diversity of experiences creates more variation in educational outcomes at higher marriage ages.

Heteroskedasticity appears in many policy contexts:

- **Income and health spending**: Low-income households spend similar (small) amounts on healthcare, while high-income households show enormous variation in spending patterns {cite:p}`wagstaff2003catastrophic`.
- **Agricultural productivity**: In good rainfall years, farmers using different techniques and inputs show high variation in yields; in drought years, nearly everyone's yield is poor {cite:p}`just1983stochastic`.
- **Educational achievement**: In well-resourced schools, student performance varies widely based on individual ability and effort; in severely under-resourced schools, nearly all students struggle {cite:p}`heyneman1983improving`.

The pattern can also run in reverse -- variance decreasing as $X$ increases. The key characteristic is that the spread is not constant.

## Consequences of heteroskedasticity

When heteroskedasticity is present in our data, it creates problems for our statistical inference. But -- and this is important -- the nature of the problem is specific and limited.

**The good news**: Our coefficient estimates remain **unbiased**. The ordinary least squares procedure still gives us coefficients ($b_0$ and $b_1$) that are, on average, equal to the true population parameters ($\beta_0$ and $\beta_1$). The regression line is still in the right place. Our predictions are still valid. If we simply want to know the average relationship between $X$ and $Y$, heteroskedasticity doesn't prevent us from learning that.

**The bad news**: The standard errors are **wrong**. Specifically, the formulas that STATA uses by default to calculate standard errors assume homoskedasticity. When that assumption is violated, the calculated standard errors don't accurately reflect the true uncertainty in our estimates {cite:p}`white1980heteroskedasticity`.

This creates a cascade of problems:
- **Wrong standard errors** lead to wrong t-statistics (since $t = b_1 / \text{SE}$)
- Wrong t-statistics lead to **wrong *p*-values**
- Wrong standard errors also lead to **wrong confidence intervals** (since $\text{CI} = b_1 \pm t^* \times \text{SE}$)

The practical consequence is that we might conclude a relationship is statistically significant when it isn't, or fail to detect a significant relationship that exists. Our hypothesis tests become unreliable. We're making inference decisions based on incorrect measures of uncertainty.

Importantly, heteroskedasticity doesn't bias the coefficients in one direction or another. The problem is that our confidence in those estimates -- reflected in the standard errors -- is miscalibrated. We might be too confident (SEs too small) or not confident enough (SEs too large), depending on the pattern of heteroskedasticity.

Let's make this concrete with the Nepal example. Suppose the true relationship between marriage age and education is captured by a slope of $\beta_1 = 0.25$ years. OLS will still estimate that slope correctly on average, whether heteroskedasticity is present or not. But if we have heteroskedasticity and we use the default standard errors, we might calculate $\text{SE} = 0.008$ when the true standard error is actually 0.011. This makes our t-statistic too large ($t = 0.25/0.008 = 31.25$ instead of $t = 0.25/0.011 = 22.73$) and our *p*-value too small, potentially leading us to overstate our confidence in the finding.

## Solution: robust standard errors

The solution to heteroskedasticity is remarkably straightforward. Statisticians have developed formulas for calculating standard errors that remain valid even when heteroskedasticity is present. These are called **heteroskedasticity-robust standard errors** or simply **robust standard errors** {cite:p}`white1980heteroskedasticity`.

In STATA, we request robust standard errors by adding the `robust` option to our regression command:

```stata
* Standard OLS (assumes homoskedasticity)
regress edu marriage_age

* OLS with robust standard errors
regress edu marriage_age, robust
```

That's it. One additional word in our command protects us against heteroskedasticity.

What exactly changes in the output? Let's compare the two approaches using our Nepal data:

**[PLACEHOLDER: Table B.7.7a -- Side-by-side comparison of STATA regression output for Nepal child marriage data. Left column shows standard output (without robust), right column shows output with robust option. Highlight that coefficients are identical but SEs, t-statistics, *p*-values, and confidence intervals differ.]**

Several things to notice:

First, **the coefficients are identical**. The intercept and slope don't change at all. This confirms that heteroskedasticity doesn't bias our estimates of the relationship itself. Whether we use robust standard errors or not, we get the same answer about how much education changes per year of delayed marriage.

Second, **the standard errors change**. In the Nepal example, the robust standard error for the marriage age coefficient is slightly larger than the standard SE (0.011 vs. 0.010). This is common -- robust SEs are often somewhat larger, reflecting the additional uncertainty that the default formulas missed.

Third, **everything that depends on the standard error changes accordingly**. The t-statistic becomes smaller (because $t = b_1 / \text{SE}$ and SE got larger). The *p*-value becomes slightly larger (though in this case it remains well below 0.001). The confidence interval becomes slightly wider.

Let's work through the specific numbers:

```stata
* Without robust SEs
regress edu marriage_age

/*
Output shows:
Coefficient on marriage_age: 0.250
Standard error: 0.010
t-statistic: 25.00
*p*-value: < 0.001
95% CI: [0.230, 0.270]
*/

* With robust SEs
regress edu marriage_age, robust

/*
Output shows:
Coefficient on marriage_age: 0.250  (unchanged)
Standard error: 0.011  (larger)
t-statistic: 22.73  (smaller)
*p*-value: < 0.001  (slightly larger, still highly significant)
95% CI: [0.228, 0.272]  (slightly wider)
*/
```

In this case, our substantive conclusions don't change. The relationship between marriage age and education remains highly statistically significant, and the confidence interval is only slightly wider. But that's not always the case. In some datasets, using robust SEs can change a "significant" result to "non-significant," or vice versa. The key point is that the robust SEs give us the correct measure of uncertainty.

How do robust standard errors work? The technical details involve adjusting the formulas to account for the actual pattern of variance in the residuals, rather than assuming it's constant {cite:p}`long2000using`. We don't need to understand the mathematical mechanics to use them effectively. What matters is understanding when and why to use them.

## Recommendation: always use robust standard errors

Given that robust standard errors provide protection against heteroskedasticity, should we always use them? The answer from most methodologists and applied researchers is: **yes** {cite:p}`angrist2009mostly`.

Here's the logic:

**If homoskedasticity actually holds** (variance is truly constant), then robust SEs are still valid. They'll be very close to the standard SEs, perhaps slightly larger. The cost is minimal -- a small loss in statistical efficiency, meaning slightly wider confidence intervals and slightly less statistical power. But the estimates remain unbiased and the inference remains valid.

**If heteroskedasticity is present** (variance is not constant), then standard SEs are wrong and robust SEs are correct. Using standard SEs leads to invalid inference. Using robust SEs protects us.

This asymmetry makes the choice clear. Robust SEs work correctly in both scenarios. Standard SEs only work correctly in one scenario. Using robust SEs is a form of insurance -- it protects us against model misspecification at minimal cost.

Moreover, we rarely know for certain whether homoskedasticity holds. Even if we test for it (see below), tests have limited power and we might not detect heteroskedasticity even when it exists. The safe approach is to use robust SEs by default.

This has become increasingly standard practice in applied policy research. Leading journals in economics, political science and public policy now often require or strongly encourage robust standard errors in all regression analyses. Many textbooks and statistical guides now recommend making `robust` your default option {cite:p}`angrist2009mostly,stock2015introduction`.

There are a few situations where you might not use robust SEs:
- When using certain specialized regression techniques that aren't compatible with robust SEs
- When working with very small samples $(n < 30)$, where robust SEs can be unstable
- When you have specific theoretical reasons to believe homoskedasticity holds and want to maximize statistical power

But for typical policy research with moderate to large samples and observational data, **using robust standard errors should be your default practice**.

From this point forward in the chapter -- and in your own analyses -- we'll include the `robust` option in all regression commands. Make it a habit. Your .do files should look like this:

```stata
* Load and prepare data
use "nepal_mics.dta", clear
summarize edu marriage_age

* Estimate regression with robust SEs
regress edu marriage_age, robust

* Interpret results
```

One practical note: the `robust` option is also called `vce(robust)` in STATA (vce stands for variance-covariance estimator). These commands are equivalent:

```stata
regress edu marriage_age, robust
regress edu marriage_age, vce(robust)
```

Use whichever syntax you find clearer. Both produce identical results.

## Diagnosing heteroskedasticity

:::{admonition} Advanced Material
:class: note
This section covers formal methods for detecting heteroskedasticity. While useful for understanding your data, these techniques are optional if you follow the recommendation to always use robust standard errors. Feel free to skip this section on first reading.
:::

Although we recommend using robust standard errors as a matter of course, it can still be valuable to understand whether and how heteroskedasticity appears in your data. Diagnosis helps you understand your data's structure and can inform other modeling decisions beyond just the choice of standard errors.

### Visual diagnosis: residual plots

The most intuitive way to check for heteroskedasticity is to examine the pattern of residuals. Recall that residuals $(\hat{\varepsilon}_i)$ are the differences between observed values and predicted values: $\hat{\varepsilon}_i = y_i - \hat{y}_i$. If homoskedasticity holds, these residuals should show constant variance across all values of $X$.

We can create a **residual plot** in STATA:

```stata
* Estimate regression and generate residuals
regress edu marriage_age, robust
predict residuals, residuals

* Create residual plot
scatter residuals marriage_age, yline(0)
```

The `yline(0)` option adds a horizontal line at zero, helping us see the pattern.

**[PLACEHOLDER: Figure B.7.7b -- Residual plot for Nepal child marriage data. X-axis shows age at marriage, Y-axis shows residuals. Include horizontal line at $y=0$. Plot should show some evidence of increasing spread (funnel pattern) as marriage age increases, though perhaps not extreme.]**

What are we looking for?

**Homoskedasticity** appears as random scatter around the zero line, with roughly equal vertical spread across all $X$ values. The points form a horizontal band of constant width.

**Heteroskedasticity** appears as a pattern in the spread:
- **Funnel pattern**: Spread increases as $X$ increases (common with income, age, or other variables where variation grows with the mean)
- **Reverse funnel**: Spread decreases as $X$ increases
- **Diamond or bow-tie pattern**: Spread is large at both extremes but small in the middle

In the Nepal example, we might observe a modest funnel pattern -- residuals show somewhat more spread at higher marriage ages. This isn't always obvious to the eye, which is one reason formal tests can be helpful.

You can also plot residuals against predicted values instead of $X$:

```stata
* Generate predicted values
predict yhat

* Plot residuals against predicted values
scatter residuals yhat, yline(0)
```

This is especially useful in multiple regression (which we'll cover in Part 2), where you can't easily plot residuals against each individual $X$ variable.

### Formal test: Breusch-Pagan test

Visual inspection is valuable but subjective. STATA provides a formal statistical test for heteroskedasticity called the **Breusch-Pagan test** {cite:p}`breusch1979simple`. This test checks whether the variance of the residuals is related to the independent variable(s).

To conduct the test in STATA:

```stata
* Estimate regression
regress edu marriage_age

* Conduct Breusch-Pagan test
estat hettest
```

Note that we run the test **after** a standard (non-robust) regression. The `estat hettest` command analyzes the residuals from the most recently estimated model.

The test produces output like this:

```
Breusch-Pagan / Cook-Weisberg test for heteroskedasticity
         Ho: Constant variance
         Variables: fitted values of edu

         chi2(1)      =    45.23
         Prob > chi2  =   0.0000
```

**Interpretation**:
- **Null hypothesis ($H_0$)**: Homoskedasticity (constant variance)
- **Alternative hypothesis ($H_1$)**: Heteroskedasticity is present
- **Decision rule**: If *p*-value $< 0.05$, reject $H_0$ and conclude heteroskedasticity is present

In this example, $p < 0.001$, so we reject the null hypothesis. The test provides statistical evidence of heteroskedasticity in the Nepal data. This confirms what we might have suspected from the residual plot.

### Limitations of diagnostic tests

While heteroskedasticity tests can be informative, they have important limitations:

**Low power in small samples**: With small datasets $(n < 100)$, tests may fail to detect heteroskedasticity even when it exists. You might not reject $H_0$ simply because you don't have enough data to detect the pattern.

**High power in large samples**: With very large datasets $(n > 10{,}000)$, tests may reject $H_0$ for trivial amounts of heteroskedasticity that have negligible practical impact on inference. Statistical significance doesn't always mean practical importance.

**Binary decision problem**: The test gives a yes/no answer, but heteroskedasticity exists on a continuum. Moderate heteroskedasticity matters less than severe heteroskedasticity, but the test doesn't quantify severity.

**Multiple testing decisions**: If you test for heteroskedasticity, decide whether to use robust SEs based on the test, and then interpret your regression results, you're making multiple sequential decisions that can inflate error rates.

For these reasons, many researchers prefer the simpler approach: **always use robust SEs and skip the formal testing**. The test can be useful for understanding your data's structure, but it shouldn't determine whether you use robust SEs. Use robust SEs regardless.

### Other diagnostic tests

STATA offers other heteroskedasticity tests, including:
- **White's test**: More general test that doesn't assume a specific functional form for the heteroskedasticity
- **Cameron & Trivedi's decomposition**: Breaks down heteroskedasticity into different components

These are available through various commands (`estat imtest`, `whitetst`), but they're specialized tools that most applied researchers rarely need. Visual inspection of residual plots, combined with the default use of robust SEs, will serve you well in most policy research applications.

