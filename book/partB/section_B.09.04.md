# Estimation in STATA

Now that we understand the conceptual foundation of regression analysis and the least squares principle, we turn to the practical task of estimating regression models with real data. This section introduces the essential STATA commands for running regressions, explains how to read and interpret STATA output, provides a systematic workflow for regression analysis, and walks through a complete worked example using data from Nepal.

## The regression command

STATA makes estimating regression models straightforward with the `regress` command. The basic syntax follows a consistent pattern across all regression applications:

```stata
regress depvar indepvar
```

In this command, `depvar` is the dependent variable (the outcome we want to explain) and `indepvar` is the independent variable (the explanatory variable). For example, if we want to examine the relationship between age at marriage and education attainment, with education as our dependent variable, we would write:

```stata
regress edu marriage_age
```

STATA allows you to abbreviate the `regress` command to just `reg`, which many analysts prefer for efficiency:

```stata
reg edu marriage_age
```

Both commands produce identical results. Use whichever feels more natural to you.

### The robust option

As we discussed in section 3, heteroskedasticity -- where the variance of errors changes across different values of the independent variable -- can affect the accuracy of our standard errors, confidence intervals and hypothesis tests. While the coefficient estimates themselves remain unbiased, incorrect standard errors lead to unreliable statistical inference.

STATA provides a simple solution through the `robust` option, which adjusts standard errors to account for potential heteroskedasticity:

```stata
regress depvar indepvar, robust
```

The robust option uses what statisticians call "heteroskedasticity-robust standard errors" (also known as Huber-White or sandwich estimators). When you add this option, STATA recalculates the standard errors in a way that remains valid whether or not heteroskedasticity is present in your data.

Comparing output with and without robust standard errors reveals an important pattern. The coefficient estimates remain exactly the same -- this is expected, because heteroskedasticity does not bias the coefficients themselves. What changes are the standard errors, which in turn affect the t-statistics, *p*-values and confidence intervals reported in the output.

:::{admonition} Best practice: Always use robust standard errors
:class: tip

Many applied researchers now routinely include the `robust` option in all regression commands. This practice has several advantages. First, robust standard errors provide valid inference whether or not heteroskedasticity is present -- they protect against a violation of the homoskedasticity assumption without requiring us to test for it first. Second, robust standard errors are typically only slightly larger than conventional standard errors when homoskedasticity holds, meaning the cost of this protection is minimal. Third, using robust standard errors as a default simplifies your workflow and aligns with current best practices in policy research {cite:p}`angrist2009mostly`.

For these reasons, we recommend that you make `robust` a standard part of your regression commands from now on.
:::

## Reading STATA output

Understanding how to read STATA regression output is essential for interpreting your results correctly. When you run a regression, STATA produces a table containing several pieces of information. Let us examine each component systematically.

**[PLACEHOLDER: Annotated STATA regression output showing header section with F-statistic, R-squared and $N$; main table with variable names, coefficients, standard errors, t-statistics, *p*-values and confidence intervals; intercept row labeled _cons]**

The output divides into three main sections: the header, the main table and the footer. The **header** appears at the top and provides summary information about the model as a whole. It includes the number of observations ($N$), the F-statistic for the overall model test, and measures of model fit including R-squared. We will discuss the F-statistic and R-squared in detail in later sections, but for now, note that the number of observations tells you how many cases were included in the analysis (after any missing values were excluded).

The **main table** forms the heart of the output and contains one row for each variable in your model. For a simple regression with one independent variable, you will see two rows: one for your independent variable and one for the constant (intercept), which STATA labels as `_cons`.

For each variable, STATA reports several values across the columns:

- **Coefficient** (labeled "Coef."): This is your estimate of the regression parameter. For the independent variable, this is the slope ($b_1$); for the constant, this is the intercept ($b_0$). The coefficient tells you the estimated change in the dependent variable associated with a one-unit change in the independent variable.

- **Standard Error** (labeled "Std. Err." or "Robust Std. Err." if you used the robust option): This measures the uncertainty in your coefficient estimate. Smaller standard errors indicate more precise estimates. The standard error is used to construct confidence intervals and test statistics.

- **t-statistic** (labeled "t"): This is the test statistic for the null hypothesis that the true coefficient equals zero. STATA calculates it by dividing the coefficient by its standard error: $t = \text{coefficient} / \text{standard error}$. Larger absolute values of $t$ (further from zero) provide stronger evidence against the null hypothesis.

- ***p*-value** (labeled "P>|t|"): This gives the probability of observing a t-statistic as extreme as the one calculated (or more extreme) if the null hypothesis were true. Small *p*-values (typically less than 0.05) lead us to reject the null hypothesis and conclude that the variable has a statistically significant relationship with the dependent variable.

- **95% Confidence Interval** (labeled "[95% Conf. Interval]"): These two columns provide the lower and upper bounds of the 95% confidence interval for the coefficient. We are 95% confident that the true population parameter falls within this range. If the interval excludes zero, this is equivalent to rejecting the null hypothesis at the 5% significance level.

The **intercept row** (labeled `_cons` for "constant") provides the same information for the intercept term. As we discussed in section 3, the intercept represents the predicted value of the dependent variable when the independent variable equals zero.

Let us interpret an example. Suppose we estimate the relationship between age at marriage and education attainment using data from Nepal, and STATA reports:

```
------------------------------------------------------------------------------
         edu |      Coef.   Std. Err.      t    P>|t|     [95% Conf. Interval]
-------------+----------------------------------------------------------------
marriage_age |   .2482145   .0112473    22.07   0.000     .2261607    .2702683
       _cons |   3.824591   .2145037    17.83   0.000     3.404034    4.245148
------------------------------------------------------------------------------
```

We interpret these results as follows. The coefficient on `marriage_age` is 0.248, meaning that each additional year of delayed marriage is associated with approximately one-quarter of a year (or about three months) of additional education. The robust standard error is 0.011, indicating fairly precise estimation. The t-statistic of 22.07 is very large, and the *p*-value of 0.000 (actually less than 0.001, but STATA displays it as 0.000) provides overwhelming evidence against the null hypothesis that there is no relationship. The 95% confidence interval runs from 0.226 to 0.270, telling us we can be 95% confident that each year of delayed marriage is associated with between 0.23 and 0.27 additional years of education.

The intercept of 3.82 suggests that when age at marriage equals zero, predicted education would be 3.82 years. However, as we discussed earlier, this interpretation is not meaningful in this context because marriage cannot occur at age zero. The intercept is nevertheless necessary for the regression equation and for making predictions.

## Ten-step regression workflow

Regression analysis is not a single action but rather an iterative process involving multiple stages. Moving directly from research question to regression output often leads to problems: inappropriate variable selection, undetected data issues, misinterpretation of results or overlooked assumption violations. A systematic workflow helps ensure that you conduct your analysis carefully and thoughtfully.

The following ten-step process provides a framework for moving from research question to final interpretation {cite:p}`smith2015essential`. While the steps are numbered sequentially, remember that the process is iterative -- you may need to return to earlier steps based on what you discover later. For example, unexpected results in step nine might send you back to step seven to check for data anomalies, or findings in step ten might lead you to reconsider your variable selection in step one.

### Step 1: Identify dependent and independent variables from your research question

Begin by translating your research question into concrete variables. What outcome are you trying to explain (your dependent variable)? What factor might influence this outcome (your independent variable)? Be as specific as possible. Rather than a vague question like "Does marriage affect women?", formulate a precise question such as "Is age at first marriage associated with educational attainment among women in Nepal?" This precision immediately identifies education attainment as the dependent variable and age at marriage as the independent variable.

### Step 2: Write the regression model as an equation

Express your proposed relationship formally using regression notation. For the Nepal example, we would write:

$$\text{education} = \beta_0 + \beta_1 \times \text{marriage\_age} + \varepsilon$$

Writing the equation serves several purposes. It forces you to be explicit about what you are testing. It helps you communicate your approach to others. And it provides a reference point when you interpret your results -- you can return to this equation to remember exactly what relationship you specified.

### Step 3: Collect or access appropriate data

Identify a dataset that contains measures of both your dependent and independent variables. Consider whether the dataset is appropriate for your question. Does it include the right population? Does it have sufficient observations? Are the variables measured in a valid and reliable way? For many policy questions, existing survey datasets (such as MICS, DHS or national surveys) provide high-quality data that has already been collected and documented.

### Step 4: Import the data to STATA

Load your dataset into STATA using the appropriate command for your file format. For STATA datasets (with .dta extension), use the `use` command:

```stata
use "filepath/filename.dta", clear
```

The `clear` option tells STATA to clear any data currently in memory before loading the new dataset.

### Step 5: Clean and prepare the data

Before running any analysis, examine your data carefully. Check for missing values, outliers, coding errors and other data quality issues. Use commands like `describe`, `summarize` and `codebook` to understand the structure and properties of your variables. Look at frequency distributions using `tabulate` for categorical variables. Verify that variables are coded as you expect. For example, check whether age at marriage is recorded in years or months, and whether impossible values (such as negative ages) appear in the data.

Missing data deserves particular attention. STATA automatically excludes observations with missing values on any variable in your regression, but you should understand how much data you are losing and whether the pattern of missing data might bias your results. Use the `misstable summarize` command to examine missing data patterns.

### Step 6: Generate new variables if needed

You may need to create new variables before running your regression. This might involve recoding existing variables, creating dummy variables, computing interaction terms, or transforming variables. Use the `generate` command for creating new variables and `replace` for modifying existing ones. Always check your work after creating variables -- use `tabulate` or `summarize` to verify that the new variable has the properties you intended.

### Step 7: Visualize the data and check summary statistics

Never run a regression without first looking at your data visually. Create a scatter plot of your dependent and independent variables:

```stata
scatter depvar indepvar
```

The scatter plot reveals patterns that summary statistics might miss: non-linear relationships, outliers, clusters of points, or the presence (or absence) of a systematic relationship. If you cannot see any pattern in the scatter plot, a regression is unlikely to find a meaningful relationship.

In addition to visual inspection, examine summary statistics for both variables. Calculate means, standard deviations, minimum and maximum values. Compare these statistics to what you expect based on your knowledge of the context. Unexpected values signal potential data problems that require investigation.

### Step 8: Estimate the model using the regress command

Now you are ready to estimate your model. Run the regression with robust standard errors:

```stata
regress depvar indepvar, robust
```

Save your commands in a do-file so that you (or others) can replicate your analysis exactly. Include comments in your do-file explaining what each command does and why you made particular choices.

### Step 9: Interpret the coefficients

Examine the coefficient on your independent variable. What is its sign (positive or negative)? What is its magnitude? Make sure you interpret the coefficient in terms of the units in which your variables are measured. Write out a complete interpretation in words, following the template: "As [independent variable] increases by one [unit], expected [dependent variable] increases/decreases by [coefficient value] [units]."

Check whether the sign and magnitude make sense based on your theoretical expectations and knowledge of the substantive context. A coefficient in the wrong direction or with an implausible magnitude suggests possible problems with your model, data or theoretical reasoning.

### Step 10: Interpret the test results

Examine the statistical inference components of your output: the standard error, t-statistic, *p*-value and confidence interval. Is the coefficient statistically significant at conventional levels (typically $p < 0.05$)? What does the confidence interval tell you about the range of plausible values for the true effect?

Remember that statistical significance is not the same as practical importance. A statistically significant coefficient might be too small to matter for policy purposes, while a large and policy-relevant coefficient might not achieve statistical significance in a small sample. Consider both the statistical evidence and the substantive magnitude when drawing conclusions.

:::{admonition} An iterative process
:class: note

This ten-step workflow is presented sequentially, but real regression analysis rarely proceeds linearly through these steps just once. More commonly, you move back and forth between steps as you learn about your data and refine your approach. Unexpected results in step ten might send you back to step seven to check for outliers. A weak relationship in step eight might prompt you to reconsider your variable selection in step one. This iteration is normal and healthy -- it reflects careful, thoughtful analysis rather than mechanical application of a formula.
:::

## Worked example: child marriage and education in Nepal

To see how this workflow operates in practice, let us work through a complete example examining the relationship between age at marriage and educational attainment among women in Nepal. This example uses data from the Multiple Indicator Cluster Survey (MICS), a household survey conducted by UNICEF in collaboration with national governments to monitor the situation of children and women {cite:p}`unicef2019mics`.

Child marriage remains a significant policy concern globally and in Nepal specifically. Target 5.3 of the Sustainable Development Goals commits countries to eliminating harmful practices including child marriage {cite:p}`un2015transforming`. Understanding the associations between early marriage and other life outcomes, such as education, helps inform policy responses to this challenge.

### Steps 1-2: Identifying variables and specifying the model

Our research question is: "Is age at first marriage associated with educational attainment among women in Nepal?" This question identifies two variables. Our dependent variable is educational attainment, which the MICS dataset measures as the highest grade or class the woman attended. Our independent variable is age at first marriage or union, measured in years.

We specify our regression model as:

$$\text{education} = \beta_0 + \beta_1 \times \text{marriage\_age} + \varepsilon$$

Based on existing research and theoretical reasoning, we hypothesize that $\beta_1 > 0$ -- that is, women who marry at older ages tend to have more education. However, we must remember that this hypothesis concerns association, not causation. The relationship could reflect several mechanisms: early marriage might interrupt schooling, more educated women might choose to delay marriage, or both education and marriage age might be influenced by family socioeconomic status and other factors.

### Steps 3-4: Accessing and importing the data

The MICS 6 survey for Nepal was conducted in 2019 and includes 7,987 women of reproductive age. The data is freely available after registration through the MICS website (mics.unicef.org). For this example, we assume the data has been downloaded and saved as a STATA dataset.

We import the data with:

```stata
use "nepal_mics.dta", clear
```

### Step 5: Cleaning and checking the data

We begin by examining the two variables we will use in our analysis:

```stata
describe edu marriage_age
summarize edu marriage_age
codebook edu marriage_age
```

The `describe` command shows us the variable types and labels. The `summarize` command provides basic summary statistics including the mean, standard deviation, minimum and maximum. The `codebook` command gives more detailed information including the number of unique values and missing values.

From this examination, we verify that both variables are numeric and measured in years, with education ranging from 0 to 16 years and age at marriage ranging from 10 to 48 years. We note that some women have missing values for marriage age (those who have never married), which STATA will automatically exclude from the regression.

We also check for implausible values. Ages at marriage below 10 years would be highly unusual and might indicate data errors. Maximum values above 50 might also warrant investigation. Examining the distribution of both variables helps us understand what we are working with.

### Step 6: Generating new variables

For this simple example, we do not need to create new variables. We will use the education and marriage age variables as they exist in the dataset. In more complex analyses, we might want to create categorical versions of these variables, interaction terms, or transformations, but for our current purposes the original variables suffice.

### Step 7: Visualizing the data

Before estimating the regression, we create a scatter plot:

```stata
scatter edu marriage_age
```

==PLACEHOLDER: FIGURE B.9.4.1 Scatter plot==
Nepal MICS scatter plot showing education (vertical axis) vs. age at marriage (horizontal axis). Points show general upward trend with considerable scatter. Axes labeled in years.

The scatter plot reveals several important patterns. First, there is clear visual evidence of a positive relationship -- the cloud of points slopes upward from left to right, indicating that women who marry at older ages tend to have more education. Second, there is substantial variability around this general trend, with some women who married young having relatively high education and some who married older having relatively low education. This variability is normal and expected in social science data -- the relationship is not deterministic but probabilistic. Third, we see that the data points are relatively dense at younger ages of marriage and spread out more at older ages, possibly suggesting heteroskedasticity (which is why we will use robust standard errors).

We also examine summary statistics again, now with the scatter plot in mind:

```stata
summarize edu marriage_age
```

This confirms that the average age at marriage in our sample is approximately 18 years, with average education of about 6 years. The standard deviations tell us there is substantial variation in both variables across women.

### Step 8: Estimating the model

Now we estimate our regression model using robust standard errors:

```stata
regress edu marriage_age, robust
```

STATA produces the following output:

```
Linear regression                               Number of obs     =      7,987
                                                F(1, 7985)        =     487.08
                                                Prob > F          =     0.0000
                                                R-squared         =     0.1521
                                                Root MSE          =     4.0324

------------------------------------------------------------------------------
             |               Robust
         edu |      Coef.   Std. Err.      t    P>|t|     [95% Conf. Interval]
-------------+----------------------------------------------------------------
marriage_age |   .2482145   .0112473    22.07   0.000     .2261607    .2702683
       _cons |   3.824591   .2145037    17.83   0.000     3.404034    4.245148
------------------------------------------------------------------------------
```

### Step 9: Interpreting the coefficients

The coefficient on `marriage_age` is 0.248. We interpret this as follows:

"Among women in Nepal, each additional year of delayed first marriage is associated with approximately 0.25 additional years of education (about three months of schooling)."

This interpretation specifies the direction of the relationship (positive), the magnitude (0.25 years), and the units of both variables (years). It uses the language of association rather than causation, appropriately reflecting the observational nature of our data.

The intercept of 3.82 suggests that when age at marriage equals zero, predicted education would be about four years. However, this interpretation is not meaningful because marriage at age zero is impossible. The intercept is still necessary for the regression equation and will be used when we make predictions for realistic values of marriage age.

### Step 10: Interpreting the test results

We now examine the statistical inference components:

- The robust standard error is 0.011, which is quite small relative to the coefficient of 0.248. This indicates precise estimation of the relationship.

- The t-statistic is 22.07, which is very large. This provides overwhelming evidence against the null hypothesis that there is no relationship between marriage age and education.

- The *p*-value is reported as 0.000 (actually less than 0.001), which is far below the conventional significance level of 0.05. We confidently reject the null hypothesis.

- The 95% confidence interval ranges from 0.226 to 0.270. We can be 95% confident that the true relationship in the population falls somewhere in this range. Importantly, the entire interval lies well above zero, consistent with our rejection of the null hypothesis.

Putting these pieces together, we conclude that there is strong statistical evidence of a positive association between age at marriage and educational attainment in Nepal. The relationship is not only statistically significant but also substantively meaningful -- delaying marriage by just four years would be associated with about one additional year of education, which could have important implications for women's opportunities and well-being.

### Additional considerations

While our analysis provides clear evidence of an association, we must be cautious about causal interpretation. The positive relationship between marriage age and education could reflect several mechanisms:

1. Early marriage might interrupt girls' schooling, preventing them from completing their education.
2. Girls who continue in school might delay marriage as a result of being in school.
3. Family socioeconomic status, parental education, and other factors might influence both education and marriage age, creating a spurious correlation.

Most likely, all three mechanisms operate simultaneously. Disentangling causal effects from observational data like this requires more sophisticated approaches, which we will explore when we study multiple regression in Part 2 of this chapter. For now, we can confidently describe the association while acknowledging that establishing causation would require additional evidence.

The R-squared value of 0.15 tells us that age at marriage explains about 15% of the variation in education across women. While this might seem low, it is actually quite substantial for a single explanatory variable in social science. Many factors influence educational attainment -- family wealth, parental education, distance to schools, cultural norms, individual abilities and preferences, and more. That marriage age alone accounts for 15% of this variation suggests it is indeed an important factor.

