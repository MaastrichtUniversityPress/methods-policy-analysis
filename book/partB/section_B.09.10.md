# Lessons learned from simple linear regression

We have covered substantial ground in understanding how regression analysis works. Before moving forward to multiple regression, let's consolidate what we have learned and preview what comes next.

## What we've learned

Simple linear regression provides a powerful set of tools for quantifying relationships between variables. Here are the key lessons:

**The mechanics of regression**. Ordinary least squares finds the best-fit line by minimizing the sum of squared errors. This principle gives us unique coefficient estimates -- an intercept ($\beta_0$) and a slope ($\beta_1$) -- that describe the linear relationship between an independent variable and a dependent variable.

**Interpretation is precise**. The slope coefficient tells us how much the dependent variable changes, on average, when the independent variable increases by one unit. We learned to interpret continuous independent variables ("each additional year of delayed marriage is associated with 0.25 more years of education") and binary independent variables ("women with children have 0.73 fewer years of education than women without children").

**Uncertainty matters**. Because we work with samples rather than entire populations, our coefficient estimates contain uncertainty. Hypothesis tests, *p*-values, and confidence intervals help us assess whether observed relationships are likely to reflect real patterns in the population or merely sampling variation. We can test whether $\beta_1$ differs from zero using three equivalent approaches: checking if the confidence interval excludes zero, comparing the t-statistic to a critical value, or examining the *p*-value.

**Heteroskedasticity is common but manageable**. When the variance of errors changes across values of the independent variable, our standard errors become unreliable. The solution is straightforward: always use robust standard errors in STATA by adding the `robust` option to the `regress` command. This protects our inference without changing the coefficient estimates themselves.

**$R^2$ is not everything**. The coefficient of determination ($R^2$) tells us what proportion of variation in the dependent variable is explained by the independent variable. While widely reported, $R^2$ should not be overemphasized. In social science, human behavior is complex and influenced by many factors. A low $R^2$ does not mean a relationship is unimportant for policy -- a relationship can be statistically significant, substantively meaningful, and have a low $R^2$ all at the same time {cite:p}`smith2015essential`.

**Correlation does not imply causation**. This bears repeating: regression shows us associations, not causal effects. When we found that delayed marriage is associated with more education in Nepal, we cannot conclude that delaying marriage *causes* higher education. The relationship could run the other direction (more education leads to delayed marriage), or both could be influenced by a third factor like family wealth.

## What's next

Simple regression has a fundamental limitation: it controls for nothing. When we estimated the relationship between marriage age and education in Nepal, all other factors that influence education -- family wealth, parents' education, region of residence, ethnicity, access to schools -- were lumped into the error term.

This creates a serious problem. If any of these omitted factors are correlated with marriage age, our estimate of $\beta_1$ will be biased. For example, wealthier families may both delay their daughters' marriages and invest more in their education. Our simple regression cannot distinguish between the effect of marriage timing itself and the effect of family wealth.

Multiple regression provides a solution by allowing us to include additional independent variables as controls. Instead of:

```stata
regress education marriage_age, robust
```

We can estimate:

```stata
regress education marriage_age family_wealth parents_education urban, robust
```

The interpretation changes in one critical way: we add the phrase "holding other factors constant." With multiple regression, we can say "holding constant family wealth, parents' education, and urban residence, each additional year of delayed marriage is associated with 0.22 more years of education."

Part 2 of this chapter introduces the multiple regression model, shows how to interpret coefficients when controlling for other variables, and discusses how to decide which control variables to include. We will also learn about F-tests for testing multiple coefficients simultaneously and explore how to specify and compare different regression models.

## Policy maker's perspective

::::{admonition} When is simple regression enough?
:class: tip

As a policy maker or analyst, you will encounter regression results in reports, briefs, and academic studies. Understanding when simple regression is appropriate -- and when to be skeptical -- is essential.

**Simple regression may be sufficient when:**

- You want to describe the overall relationship between two variables without making causal claims. For example: "What is the association between class size and test scores across schools in our district?"
- The relationship itself is the focus, not isolating a specific causal effect. For instance, documenting that neighborhoods affected by Rotterdam's housing restrictions experienced different price trends than nearby neighborhoods.
- You are conducting exploratory analysis before building more complex models.
- The research design itself controls for confounding (such as a randomized experiment where treatment assignment is unrelated to other factors).

**You should expect multiple regression when:**

- The research question requires causal interpretation or policy recommendations. Claims like "reducing class size will improve test scores" demand controlling for confounding factors like student background, teacher quality, and school resources.
- Observational data are used and many factors could influence both the independent and dependent variables. Most real-world policy data fall into this category.
- The goal is to isolate the effect of one variable while "holding other factors constant."

**Questions to ask when you see regression results:**

1. *What is being compared?* Make sure you understand what the coefficient actually measures.
2. *What factors are being controlled for?* In simple regression, the answer is "none" -- everything else is in the error term.
3. *What factors are NOT being controlled for?* Think about potential confounders that could bias the results.
4. *Is the interpretation causal or associational?* Be wary of causal language ("$X$ causes $Y$") in studies using simple regression with observational data.
5. *Is the effect size meaningful in practice?* Statistical significance is not the same as practical importance.
6. *Are the assumptions reasonable?* Does a linear relationship make sense? Could there be heteroskedasticity or non-linearity?

As we move into multiple regression, you will gain tools to address some of these concerns. However, even multiple regression cannot solve all problems -- it remains a tool for quantifying associations in data, not a substitute for careful research design and critical thinking.

