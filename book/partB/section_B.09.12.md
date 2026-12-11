# Goodness of fit in multiple regression

When we estimate multiple regression models with several independent variables, we need ways to assess how well the model fits the data overall. The goodness of fit measures we learned for simple regression -- $R^2$ and the variance decomposition underlying it -- extend naturally to the multiple regression context. However, multiple regression introduces an important complication: because $R^2$ mechanically increases whenever we add variables to a model, we need an adjusted measure that accounts for model complexity.

## Variance decomposition revisited

Recall from section 8 that we can decompose the total variation in our dependent variable into two components: the variation explained by our model and the unexplained variation. This same logic applies to multiple regression.

The total variation in $Y$, measured as the sum of squared deviations from the mean, remains:

**SST** = $\sum(y_i - \bar{y})^2$

The explained variation, now attributable to all independent variables together, is:

**SSR** = $\sum(\hat{y}_i - \bar{y})^2$

And the unexplained variation, captured by the residuals, is:

**SSE** = $\sum(y_i - \hat{y}_i)^2$

Just as before, these three quantities satisfy the fundamental relationship:

$$\text{SST} = \text{SSR} + \text{SSE}$$

The only difference in multiple regression is that SSR now reflects the combined explanatory power of all independent variables, rather than a single variable. When we add a second independent variable to our model, we may explain additional variation that was previously unexplained. This means SSR can increase and SSE can decrease, but SST -- the total variation in $Y$ -- remains constant regardless of what variables we include in our model.

:::{figure} /_static/figures/B.09.12.1.png
---
align: center
---
:::

## R-squared in multiple regression

The formula for R-squared is exactly the same as in simple regression:

$$R^2 = \text{SSR} / \text{SST} = 1 - (\text{SSE} / \text{SST})$$

The interpretation, however, must account for multiple independent variables. We now say: "$R^2$ is the proportion of variance in $Y$ explained by all independent variables in the model, taken together."

Let's return to our Nepal education example. In section 8, we estimated a simple regression of women's education on age at first marriage and found $R^2 = 0.15$. This means that age at marriage alone explains 15% of the variation in educational attainment. The remaining 85% of variation is due to other factors not captured by our model.

Now suppose we estimate a multiple regression that includes additional control variables suggested by theory: household wealth and parents' education. Both factors likely influence when a young woman marries and how much schooling she receives. <!-- citation needed? --> The STATA output might look like this:

```stata
* Multiple regression with control variables
regress edu marriage_age wealth parents_edu, robust

Source |       SS           df       MS      Number of obs   =     7,987
-------+----------------------------------   F(3, 7983)      =    981.23
Model |  42156.82         3   14052.27      Prob > F        =    0.0000
Residual | 108345.11     7,983    13.57      R-squared       =    0.2802
-------+----------------------------------   Adj R-squared   =    0.2800
Total  | 150501.93     7,986    18.85      Root MSE        =    3.684

-------------------------------------------------------------------------------
         edu | Coefficient  Std. err.      t    P>|t|     [95% conf. interval]
-------------+----------------------------------------------------------------
marriage_age |      0.220      0.010    21.55   0.000        0.200       0.240
      wealth |      0.685      0.058    11.75   0.000        0.571       0.799
 parents_edu |      0.318      0.019    16.84   0.000        0.281       0.355
       _cons |      2.456      0.235    10.46   0.000        1.996       2.916
-------------------------------------------------------------------------------
```

The $R^2$ of 0.28 tells us that marriage age, household wealth and parents' education together explain 28% of the variation in women's education. This is nearly double the 15% explained by marriage age alone.

**An important property of $R^2$: it always increases (or stays the same) when we add variables**

This may seem like good news -- we can always improve our model fit by adding more variables. However, this property creates a problem. $R^2$ increases mechanically even if we add variables that have no real relationship with $Y$ {cite:p}`wooldridge2020introductory`.

Why does this happen? Remember that OLS chooses coefficients to minimize the sum of squared errors. When we add a new variable, OLS has more flexibility. In the worst case, if the new variable is completely useless, OLS can simply set its coefficient to zero and the model fit stays the same. More typically, OLS will find some coefficient value that reduces SSE at least slightly, even if the variable has no genuine relationship with $Y$ in the population.

This means we cannot use $R^2$ alone to compare models with different numbers of variables. A model with ten variables will almost always have a higher $R^2$ than a model with three variables, even if seven of those ten variables are irrelevant. We need a measure that penalizes us for adding variables that don't substantially improve the model.

## Adjusted R-squared

**Adjusted R-squared** (denoted $\bar{R}^2$ or $R^2_{\text{adj}}$) modifies the $R^2$ formula to account for the number of independent variables in the model:

$$\bar{R}^2 = 1 - (1 - R^2) \times [(N - 1) / (N - k - 1)]$$

Where:
- $N$ = sample size
- $k$ = number of independent variables (excluding the intercept)

The term [(N-1)/(N-k-1)] is a **penalty factor** that increases as we add more variables. With more variables, the denominator (N-k-1) gets smaller, making the penalty factor larger. This penalty counteracts the mechanical increase in $R^2$.

Adjusted $R^2$ has several important properties that differ from regular $R^2$:

**1. It can decrease when we add variables**

Unlike $R^2$, adjusted $R^2$ will decrease if we add a variable that improves the fit only slightly. The penalty for model complexity outweighs the small improvement in $R^2$.

**2. It can be negative**

When a model fits very poorly -- worse than simply using the mean of $Y$ as a prediction -- adjusted $R^2$ can take negative values. Regular $R^2$ ranges from 0 to 1, but adjusted $R^2$ can fall below zero.

**3. It is better for comparing models**

When comparing nested models (models where one contains all the variables of another, plus additional variables), adjusted $R^2$ provides a fairer comparison because it accounts for model complexity.

Let's see a concrete example of how $R^2$ and adjusted $R^2$ can move in opposite directions. Suppose we estimate three models of women's education in Nepal:

**Model 1: Simple regression**
```stata
regress edu marriage_age, robust
```
- $R^2 = 0.1500$
- Adjusted $R^2 = 0.1499$
- With $N=7{,}987$ and $k=1$: $\bar{R}^2 = 1 - (1-0.15) \times (7986/7985) = 0.1499$

**Model 2: Adding meaningful controls**
```stata
regress edu marriage_age wealth parents_edu, robust
```
- $R^2 = 0.2802$
- Adjusted $R^2 = 0.2800$
- With $N=7{,}987$ and $k=3$: $\bar{R}^2 = 1 - (1-0.28) \times (7986/7983) = 0.2800$

**Model 3: Adding a useless variable**

Now imagine we add a variable that has no real relationship with education -- perhaps the phase of the moon on the date of the survey. Even though this variable is completely irrelevant, OLS will find some coefficient for it, and $R^2$ will increase slightly:

```stata
regress edu marriage_age wealth parents_edu moon_phase, robust
```
- $R^2 = 0.2805$  ← increased slightly
- Adjusted $R^2 = 0.2799$  ← decreased
- With $N=7{,}987$ and $k=4$: $\bar{R}^2 = 1 - (1-0.2805) \times (7986/7982) = 0.2799$

Notice what happened: $R^2$ increased from 0.2802 to 0.2805 (as it always does when we add a variable), but adjusted $R^2$ actually decreased from 0.2800 to 0.2799. The tiny improvement in fit from the moon phase variable was not enough to justify the added complexity of one more variable. Adjusted $R^2$ signals that Model 2 fits better than Model 3, even though Model 3 has a higher regular $R^2$.

**[Placeholder: Table showing Model 1, 2, and 3 side by side with columns for $k$ (number of variables), $R^2$, and Adjusted $R^2$, highlighting how $R^2$ always increases but Adjusted $R^2$ can decrease]**

The difference between $R^2$ and adjusted $R^2$ becomes more pronounced with smaller sample sizes. When $N$ is very large relative to $k$, the penalty factor [(N-1)/(N-k-1)] is close to 1, and $R^2$ and adjusted $R^2$ will be nearly identical. But in smaller samples, the penalty for each additional variable is more substantial.

## Guidance on using $R^2$ and adjusted $R^2$

$R^2$ and adjusted $R^2$ are widely reported in regression analyses, and you will encounter them in nearly every published study. However, these measures are often misunderstood or overemphasized. Here is practical guidance on how to use them appropriately in policy research.

**Don't select models solely to maximize $R^2$ or adjusted $R^2$**

The most important decision in model specification is which variables to include, and this decision should be guided by theory, not by fit statistics {cite:p}`pearl2016causal`. If theory suggests a variable is a confounder -- affecting both your main independent variable and your dependent variable -- then you should include it as a control, regardless of whether it increases $R^2$ or adjusted $R^2$.

Consider our Nepal example. If we believe household wealth affects both when young women marry and how much schooling they receive, then omitting wealth from our model will bias our estimate of the marriage age effect. Including wealth is the theoretically correct choice, even if it didn't improve model fit at all.

Selecting variables to maximize fit statistics leads to **specification searching** or **p-hacking** -- trying many model specifications and reporting only the one that produces the most favorable results {cite:p}`simmons2011false`. This practice undermines the credibility of research and can produce misleading conclusions.

**Don't worry if $R^2$ is low in social science contexts**

In fields like physics or chemistry, researchers often achieve $R^2$ values above 0.90. But in social science and policy research, $R^2$ values are typically much lower. An $R^2$ of 0.30 or even 0.15 is common and does not mean the research is flawed {cite:p}`wooldridge2020introductory`.

Why are $R^2$ values lower in social science? Human behavior is influenced by countless factors -- individual choices, family background, institutional contexts, historical events, and random chance. No statistical model can capture all of these factors. Even if we have identified an important policy-relevant relationship, we should expect most of the variation in outcomes to remain unexplained.

Return to our education example. Even with marriage age, wealth and parents' education in the model, we explain only 28% of variation in educational attainment. The remaining 72% is due to factors we haven't measured: individual aptitude and motivation, school quality, distance to schools, community attitudes toward girls' education, local economic opportunities, and many others. This doesn't make our finding that delaying marriage by one year is associated with 0.22 additional years of schooling (holding wealth and parents' education constant) any less important for policy.

What matters for policy is the **magnitude** and **direction** of the relationship we have identified, not what percentage of total variation we have explained. A model with $R^2 = 0.15$ that shows a substantively meaningful and well-identified relationship is more valuable than a model with $R^2 = 0.60$ based on spurious correlations.

**Do report both $R^2$ and adjusted $R^2$ for transparency**

Even though you should not choose models based on these statistics, you should report them. Reporting both $R^2$ and adjusted $R^2$ allows readers to see how much variation your model explains and how much penalty is being applied for model complexity. This transparency helps readers assess the strength of evidence and compare your findings to other studies.

**Use adjusted $R^2$ when comparing nested models**

When you estimate multiple specifications as part of sensitivity analysis, adjusted $R^2$ provides a useful comparison tool. Suppose you want to show how your main coefficient of interest changes as you add control variables. You might estimate:
- Model 1: Main independent variable only
- Model 2: Main IV plus demographic controls
- Model 3: Main IV plus demographic and economic controls

Comparing adjusted $R^2$ across these models shows how much explanatory power the additional controls add, accounting for increased model complexity. If adjusted $R^2$ increases substantially from Model 1 to Model 2, the demographic controls are improving the model fit beyond what would be expected from simply adding more variables. If adjusted $R^2$ barely changes or decreases, the additional controls aren't adding much explanatory power.

However, this comparison is just one piece of evidence. The decision about which model to prefer should still be guided primarily by theory -- which specification best addresses potential confounding -- not by which has the highest adjusted $R^2$.

**In practice: a balanced approach**

Here is a sensible approach to using $R^2$ and adjusted $R^2$ in your policy research:

1. Specify your model based on theory, identifying the main variables of interest and relevant controls
2. Estimate the model and report both $R^2$ and adjusted $R^2$
3. Interpret the magnitude and direction of your coefficients in policy-relevant terms
4. As a robustness check, estimate alternative specifications and report how your main findings and adjusted $R^2$ change
5. Acknowledge that low $R^2$ is common and acceptable in social science
6. Never claim that a higher $R^2$ makes your model "better" if the higher value comes from adding theoretically inappropriate variables

==PLACEHOLDER: BOX "A policy researcher's perspective on $R^2$"==
Brief quote or scenario about how a practitioner might explain low $R^2$ to a policy maker who expected higher values

