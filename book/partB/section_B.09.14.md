# Multicollinearity

When you include multiple independent variables in a regression model, you might wonder: what happens when some of these variables are related to each other? This is the issue of **multicollinearity**, one of the most common challenges researchers face when estimating multiple regression models.

Understanding multicollinearity is essential for policy analysis. You need to know when it's a problem, how to detect it, and most importantly, what to do about it. As we'll see, the solution is not always what you might expect.

## What is multicollinearity?

**Multicollinearity** occurs when independent variables in your regression model are correlated with each other. Rather than being a simple yes-or-no problem, multicollinearity exists on a spectrum.

At one end, you have completely independent variables with no correlation. At the other end, you have perfect correlation where one variable can be predicted exactly from another. Most real-world situations fall somewhere in between.

Let's consider the Nepal child marriage data we've been working with throughout this chapter. Imagine we want to understand what factors affect women's educational attainment. We might include several variables in our model:

- Age at first marriage
- Household wealth index
- Mother's education level
- Father's education level
- Number of siblings
- Urban or rural residence

Some of these variables will inevitably be correlated. For example, mother's education and father's education tend to be positively correlated because people often marry partners with similar educational backgrounds. Household wealth and parental education are also typically correlated, as more educated parents tend to have higher incomes.

This is multicollinearity. It's not a data error or a problem with your analysis necessarily. It's simply a reflection of how the social world works: many factors that influence policy outcomes are themselves interconnected.

The key question is not whether multicollinearity exists in your data, but whether it's severe enough to create problems for your analysis.

==PLACEHOLDER: FIGURE OF CORRELATION PATTERNS==
Figure showing spectrum from no correlation to perfect correlation, with examples at different points (cf. B.8.)

### The spectrum of multicollinearity

We can think about multicollinearity in terms of the correlation between independent variables:

**No correlation** $(r = 0)$: Independent variables are completely unrelated. This is rare in social science data but makes estimation straightforward.

**Moderate correlation** ($|r|$ between 0.3 and 0.7): Common in policy research. Variables share some relationship but retain substantial independent variation. Generally not problematic.

**High correlation** ($|r|$ between 0.7 and 0.9): Variables are strongly related. This is where you need to pay attention. A rough guideline often used is $|r| > 0.8$ as the threshold for concern.

**Perfect correlation** $(|r| = 1)$: Variables have an exact linear relationship. This creates a technical problem that prevents estimation.

## Perfect multicollinearity

Let's start with the most extreme case: **perfect multicollinearity**. This occurs when there is an exact linear relationship between two or more independent variables.

### Common examples

**Binary variables for mutually exclusive categories**: Imagine you want to control for whether women live in urban or rural areas in Nepal. You create two dummy variables:
- `urban` coded as 1 for urban, 0 for rural
- `rural` coded as 1 for rural, 0 for urban

These variables are perfectly negatively correlated because `rural = 1 - urban` for every observation. If you know someone's value on the urban variable, you can predict their value on the rural variable with complete certainty.

**Age, birth year, and survey year**: Suppose your dataset includes:
- Current age
- Birth year
- Survey year

These have a perfect relationship: age = survey year - birth year. Knowing any two of these variables allows you to calculate the third exactly.

**Income components that sum to total**: If you include variables for:
- Agricultural income
- Non-agricultural income
- Total household income

And total income equals the sum of agricultural and non-agricultural income, you have perfect multicollinearity.

### Why perfect multicollinearity is a problem

When variables are perfectly correlated, ordinary least squares regression cannot estimate separate coefficients for them. Mathematically, there are infinite combinations of coefficients that would fit the data equally well {cite:p}`wooldridge2020introductory`.

Think about the urban-rural example. If both variables are in the model, OLS cannot determine whether an observed difference in education should be attributed to the urban coefficient or the rural coefficient. The two effects are completely confounded.

### How STATA handles perfect multicollinearity

The good news is that you don't need to diagnose perfect multicollinearity yourself. STATA automatically detects it and handles it for you.

When STATA encounters perfectly correlated variables, it will drop one of them from the regression and display a note in the output:

```stata
regress education marriage_age urban rural, robust
```

Output:
```
note: rural omitted because of collinearity

------------------------------------------------------------------------------
             |               Robust
   education |      Coef.   Std. Err.      t    P>|t|     [95% Conf. Interval]
-------------+----------------------------------------------------------------
marriage_age |   .2510847   .0113824    22.06   0.000     .2287729    .2733966
       urban |   1.284721   .1342156     9.57   0.000     1.021611    1.547831
       rural |   (omitted)
       _cons |   3.817438   .2145967    17.79   0.000     3.396765    4.238111
------------------------------------------------------------------------------
```

Notice that STATA has dropped the `rural` variable and notes it was "omitted because of collinearity." The regression proceeds with only the `urban` variable.

### The solution to perfect multicollinearity

The solution is straightforward: include only one of the perfectly correlated variables in your model.

For mutually exclusive categories like urban and rural, include only one. The omitted category becomes the reference group. In our example, keeping `urban` means the coefficient compares urban residents to rural residents (the reference group).

For cases like age and birth year, choose the variable that makes most theoretical sense for your research question. If you're studying how marriage age affects education, include current age. If you're studying cohort effects, birth year might be more relevant.

The key principle is that you cannot estimate separate effects for variables that are perfectly correlated because they do not vary independently in your data.

## Imperfect multicollinearity

More common and more subtle is **imperfect multicollinearity**: high but not perfect correlation between independent variables.

### An example from Nepal

Let's return to our Nepal education example. Suppose we want to include both:
- Mother's years of education
- Father's years of education

These variables are highly correlated (suppose $r = 0.82$ in our data) because spouses tend to have similar educational backgrounds. But the correlation is not perfect: there are many cases where mothers and fathers have different education levels.

We might also want to include:
- Household wealth index
- Number of household assets

These too are highly correlated (suppose $r = 0.88$) because the wealth index is calculated partly based on asset ownership. Again, not perfectly correlated, but close.

### Consequences of imperfect multicollinearity

Unlike perfect multicollinearity, imperfect multicollinearity does not prevent estimation. STATA will run your regression and provide estimates. However, high multicollinearity creates several problems:

**Large standard errors**: When independent variables are highly correlated, it becomes difficult to separate their individual effects. This uncertainty is reflected in larger standard errors for the correlated variables {cite:p}`gujarati2021basic`.

**Wide confidence intervals**: Large standard errors lead to wide confidence intervals, meaning less precise estimates of the true parameters.

**Reduced statistical power**: With larger standard errors, you're less likely to reject the null hypothesis even when a relationship exists. Variables that truly matter might appear statistically insignificant.

**Unstable coefficients**: Small changes in the data or model specification can lead to large changes in estimated coefficients. Adding or removing observations, or including or excluding other variables, might substantially change your results.

Let's see this in action with a hypothetical example from the Nepal data:

```stata
* Model with only mother's education
regress education marriage_age mothers_edu wealth, robust

------------------------------------------------------------------------------
   education |      Coef.   Std. Err.      t    P>|t|     [95% Conf. Interval]
-------------+----------------------------------------------------------------
marriage_age |   .2245618   .0115032    19.52   0.000     .2020134    .2471102
 mothers_edu |   .3842156   .0186243    20.63   0.000     .3477085    .4207227
      wealth |   .5621847   .0423815    13.27   0.000     .4791042    .6452652
       _cons |   2.156438   .2418762     8.92   0.000     1.682331    2.630545
------------------------------------------------------------------------------
```

```stata
* Model with both mother's and father's education (correlated at r=0.82)
regress education marriage_age mothers_edu fathers_edu wealth, robust

------------------------------------------------------------------------------
   education |      Coef.   Std. Err.      t    P>|t|     [95% Conf. Interval]
-------------+----------------------------------------------------------------
marriage_age |   .2198534   .0116842    18.81   0.000     .1969486    .2427582
 mothers_edu |   .2156847   .0428156     5.04   0.000     .1317526    .2996168
 fathers_edu |   .1842915   .0415283     4.44   0.000     .1028762    .2657068
      wealth |   .4915623   .0468327    10.49   0.000     .3997532    .5833714
       _cons |   2.358421   .2516843     9.37   0.000     1.865011    2.851831
------------------------------------------------------------------------------
```

Notice what happened when we added father's education (which is highly correlated with mother's education):

- The coefficient on mother's education dropped from 0.38 to 0.22
- The standard error on mother's education more than doubled (from 0.019 to 0.043)
- The coefficient on wealth also changed (from 0.56 to 0.49)
- Both parental education variables are still statistically significant, but less precise

This is imperfect multicollinearity at work. The high correlation between mother's and father's education makes it difficult to determine how much of the education effect comes from mothers versus fathers.

### What is NOT affected by multicollinearity

It's crucial to understand what multicollinearity does not do:

**Coefficient estimates remain unbiased**: The expected value of your coefficients is still correct. Multicollinearity affects precision, not bias {cite:p}`kennedy2008guide`.

**Predictions remain accurate**: Your model's predictions (fitted values) are still reliable. The combined effect of the correlated variables is estimated correctly, even if the individual effects are imprecise.

**Overall model fit is unchanged**: $R^2$ and adjusted $R^2$ are not affected by multicollinearity.

This is fundamentally different from omitted variable bias, which does create biased estimates. Multicollinearity is about imprecision (large standard errors), not invalidity (biased coefficients).

## Diagnosing multicollinearity

How do you know if multicollinearity is a problem in your data? There are two main diagnostic tools.

### Correlation matrix

The simplest approach is to examine correlations among your independent variables:

```stata
correlate marriage_age mothers_edu fathers_edu wealth siblings urban
```

Output:
```
             | marria~e mother~u father~u   wealth siblings    urban
-------------+------------------------------------------------------
 marriage_age|   1.0000
 mothers_edu |   0.4256   1.0000
 fathers_edu |   0.3894   0.8203   1.0000
      wealth |   0.3721   0.5648   0.5234   1.0000
    siblings |  -0.2156  -0.3721  -0.3456  -0.4123   1.0000
       urban |   0.1842   0.4123   0.3892   0.6215  -0.2891   1.0000
```

Look for correlation coefficients with absolute values greater than 0.8. In this example, the correlation between mother's education and father's education $(r = 0.82)$ exceeds this threshold, suggesting potential multicollinearity concerns.

The correlation between urban residence and wealth $(r = 0.62)$ is moderately high but probably not problematic.

Note that this method only detects pairwise correlations. It's possible to have multicollinearity involving three or more variables even when no pairwise correlation is very high. This brings us to the second diagnostic.

### Variance inflation factor

The **variance inflation factor** (VIF) measures how much the variance of a coefficient is inflated due to correlation with other independent variables.

After running a regression, you can calculate VIF values:

```stata
regress education marriage_age mothers_edu fathers_edu wealth siblings urban, robust
vif
```

Output:
```
    Variable |       VIF       1/VIF
-------------+----------------------
 fathers_edu |      3.24    0.308642
 mothers_edu |      3.18    0.314465
      wealth |      2.12    0.471698
       urban |      1.87    0.534759
    siblings |      1.42    0.704225
marriage_age |      1.28    0.781250
-------------+----------------------
    Mean VIF |      2.19
```

The VIF tells you how much larger the standard error is compared to what it would be if that variable were uncorrelated with other independent variables.

::::{tip}
**Interpreting VIF**

VIF is calculated as: $\text{VIF} = 1 / (1 - R^2_j)$, where $R^2_j$ is the $R^2$ from regressing independent variable j on all other independent variables.

A VIF of 1 indicates no correlation with other variables. VIF values increase as correlation increases.
::::

**Rules of thumb**:
- $\text{VIF} = 1$: No correlation
- $\text{VIF} < 5$: Generally acceptable
- VIF between 5 and 10: Moderate multicollinearity, monitor carefully
- $\text{VIF} > 10$: Severe multicollinearity, requires attention

In our example, the highest VIF is 3.24 for father's education. While this indicates some multicollinearity (the standard error is about 1.8 times larger than it would be without correlation), it's well below the threshold of 10 that suggests severe problems.

Some researchers use a more conservative threshold of $\text{VIF} > 5$, which would still not be triggered in this example.

:::{figure} /_static/figures/B.09.14.2.png
---
align: center
---
:::

## Dealing with multicollinearity

You've diagnosed multicollinearity in your data. Now what? You have several options, and the best choice depends on your specific situation.

### Option 1: Do nothing ("It is what it is")

Often, the best response to multicollinearity is to accept it {cite:p}`allison2012safely`.

If theory says both variables should be in your model, keep them both even if they're correlated. Remember: multicollinearity creates large standard errors but does not bias your coefficients. The combined effect of the correlated variables is still estimated correctly.

Dropping a variable to "fix" multicollinearity often creates a bigger problem: omitted variable bias. If both mother's and father's education independently affect children's education, dropping one creates bias in your remaining coefficients.

Accept the larger standard errors as the cost of including the theoretically relevant variables. Your estimates will be less precise, but they will be unbiased.

As one econometrician put it: "Multicollinearity is God's will, not a problem with your research design" {cite:p}`kennedy2008guide`. In other words, it reflects the reality of your data. Variables are correlated in the real world, and that's simply how it is.

**When to choose this option**: When both variables are theoretically important, when you're primarily interested in overall model predictions rather than individual coefficients, or when VIF values are moderate (5-10) rather than severe.

### Option 2: Combine variables (if theoretically justified)

If two highly correlated variables measure essentially the same underlying concept, you might combine them into a single measure.

For example, if mother's education and father's education are both proxies for "household educational environment," you could:

Create an average:
```stata
gen parents_edu = (mothers_edu + fathers_edu) / 2
```

Create an index:
```stata
gen parents_edu_index = mothers_edu + fathers_edu
```

Use the higher value:
```stata
gen max_parent_edu = max(mothers_edu, fathers_edu)
```

Similarly, if you have multiple measures of household wealth that are highly correlated, you might use principal components analysis or factor analysis to create a single wealth index.

**Important**: This should only be done when theoretically appropriate. Don't combine variables just because they're correlated. You need a substantive reason to believe they measure the same construct.

**When to choose this option**: When the correlated variables are multiple indicators of the same underlying concept, when you have theoretical grounds for combining them, or when developing a composite measure is common practice in your field.

### Option 3: Drop one variable (carefully)

As a last resort, you might drop one of the correlated variables. However, this should be done very carefully because it risks introducing omitted variable bias.

Only drop a variable if:
- The two variables truly measure the same thing (are essentially redundant)
- You have strong theoretical reasons to prefer one over the other
- VIF values are extremely high (above 10)
- You're primarily interested in other variables and the correlated variables are just controls

If you drop a variable, report this decision transparently and acknowledge it as a limitation.

For example, if mother's and father's education are so highly correlated that VIF exceeds 10, and you're primarily interested in the effect of marriage age (not parental education per se), you might keep just one parental education variable as a control.

```stata
* Instead of both parents' education
regress education marriage_age mothers_edu fathers_edu wealth, robust

* Use only one (choose based on theory or data availability)
regress education marriage_age mothers_edu wealth, robust
```

Be aware that the coefficient on mother's education will now capture some of the father's education effect, since they're correlated.

**When to choose this option**: When variables are nearly perfectly correlated, when one variable is clearly theoretically superior, or when one variable has much better data quality.

### Recommendations for practice

Here is practical guidance for dealing with multicollinearity in policy research:

**First**, check for multicollinearity using correlation matrices and VIF. Don't assume it's a problem without checking.

**Second**, if VIF values are below 5, don't worry about it. The multicollinearity is not severe enough to cause major problems.

**Third**, if VIF values are between 5 and 10, acknowledge the multicollinearity but usually keep all theoretically important variables. Report the VIF values and wider confidence intervals. Your estimates are less precise, but they're not wrong.

**Fourth**, if VIF values exceed 10, consider your options carefully. Theory should guide your decision, not just the statistics.

**Fifth**, whatever you decide, be transparent. Report correlation matrices or VIF values. Explain your reasoning for keeping or dropping variables. Acknowledge multicollinearity as a limitation if it affects precision of key estimates.

**Sixth**, remember that multicollinearity affects precision (standard errors) but not bias (coefficient values). In many cases, imprecise but unbiased estimates are preferable to precise but biased estimates from dropping theoretically important variables.

As a general principle in policy analysis: it is better to include the right variables and accept larger standard errors than to drop important variables to achieve false precision {cite:p}`angrist2009mostly`.

::::{note}
**Multicollinearity and sample size**

Multicollinearity is often less of a problem in large samples. With more observations, you have more information to separately identify the effects of correlated variables.

If you're facing severe multicollinearity in a small sample, collecting more data can sometimes help. However, if the variables are correlated in the population (not just your sample), more data won't eliminate the correlation, it will just estimate it more precisely.
::::

