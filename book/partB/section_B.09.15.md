# Model specification

## The model specification question

You have learned how to estimate multiple regression models and interpret coefficients while holding other factors constant. But this raises a fundamental challenge that every policy researcher faces: **which variables should you include in your model?**

This question has no mechanical answer. Include too few variables and you risk omitted variable bias -- your coefficient estimates will be wrong because you have left out important confounders. Include too many variables and you face overfitting, multicollinearity, and models so complex they become difficult to interpret and communicate. Add variables that do not belong in the model and you may introduce new biases or obscure the relationships you are trying to understand.

Model specification is the process of deciding which variables to include as your dependent variable, which to include as your main independent variable of interest, and which to include as control variables. Unlike running a regression command or calculating a standard error, model specification requires judgment informed by theory, substantive knowledge of your policy context, and transparency about the choices you make.

Consider a policy researcher examining whether children's nutritional status improves when mothers receive cash transfers. The dependent variable is clear: a measure of child nutrition, perhaps height-for-age z-scores. The main independent variable is also straightforward: whether the household received cash transfers. But what control variables should the researcher include?

Household income seems relevant -- wealthier families may provide better nutrition regardless of cash transfers. Mother's education likely matters -- more educated mothers may make better nutritional choices. Father's education? Household size? Access to clean water? Distance to health facilities? Community-level poverty rates? Regional variation in food prices? The list of potentially relevant variables can quickly become overwhelming.

Each choice matters. Omitting household income would bias the cash transfer coefficient if wealthier families are less likely to receive transfers and also provide better nutrition independently. But including too many household characteristics might introduce multicollinearity, making it difficult to estimate any individual effect precisely. Including variables that are consequences of the cash transfer rather than confounders could mask the true impact you are trying to measure.

There is no "correct" model that reveals the one true relationship. Instead, responsible policy research requires making principled decisions based on theory, being transparent about those decisions, and testing whether your findings are robust to reasonable alternative specifications. Researchers must move beyond mechanical model selection based on statistical criteria alone and instead ground their choices in careful thinking about what they are trying to measure and why.

## Theory-driven specification

The most important principle for model specification is this: **if a variable is theoretically relevant, keep it in the model even if the coefficient is not statistically significant**.

This guidance runs counter to what many researchers instinctively want to do. When you estimate a regression and see that one of your control variables has a *p*-value of 0.24, it is tempting to remove it and re-estimate the model. After all, the variable is not significant, so why keep it? But this logic is flawed in several important ways.

First, control variables serve a different purpose than your main independent variable of interest. You include control variables not because you want to test hypotheses about them, but because you want to reduce bias in your coefficient of interest. A control variable can reduce omitted variable bias even when its own coefficient is not statistically significant. What matters is whether the control variable is correlated with both your dependent variable and your main independent variable -- not whether you can reject the null hypothesis that its coefficient equals zero.

Second, statistical significance depends heavily on sample size and statistical power. In a small sample, even important relationships may fail to achieve statistical significance. Dropping variables simply because they are not significant in your particular sample is arbitrary -- another researcher with a larger sample might find the same variable highly significant. Your specification decisions should be based on theory and prior knowledge, not on the particular statistical outcomes in your dataset.

Third, dropping variables based on their *p*-values is a form of p-hacking or specification searching. If you estimate a model, drop non-significant variables, re-estimate, and repeat until you have a model where everything is significant, you have engaged in data mining. The *p*-values and confidence intervals in your final model will no longer have their intended statistical properties, because you have selected your model based on the data rather than specifying it in advance based on theory.

So how should you decide which variables to include? The answer is to think carefully about the causal relationships you are studying and identify variables that could confound those relationships.

A **confounder** is a variable that affects both your dependent variable and your main independent variable. For example, in studying cash transfers and child nutrition, household wealth is a confounder if: (1) wealthier households provide better nutrition to children, and (2) wealth affects whether a household receives cash transfers (perhaps poorer households are targeted for the programme). If you omit household wealth from your model, the estimated effect of cash transfers will be biased because it will partly reflect differences in underlying wealth rather than the pure effect of the transfer.

To identify confounders, you can work through the following process:

**Step 1: List all variables that theory and prior research suggest affect your dependent variable.** For child nutrition, this might include household income, parental education, access to healthcare, water and sanitation infrastructure, number of children in the household, and local food prices. Draw on theoretical frameworks from economics, public health, sociology, or other relevant disciplines. Review previous studies on similar topics. Think about the mechanisms through which your dependent variable is determined.

**Step 2: Among those variables, identify which ones also affect your main independent variable.** If a variable affects only the dependent variable but has no relationship with the independent variable, it is not a confounder. It may still be worth including to improve the precision of your estimates (reduce residual variance), but it will not bias your main coefficient. For example, access to healthcare might affect child nutrition, but if healthcare access is unrelated to receiving cash transfers, then it is not a confounder for the cash transfer effect.

**Step 3: Exclude variables that are consequences of your main independent variable rather than confounders.** This is crucial and often overlooked. If a variable is on the causal pathway between your independent variable and your dependent variable -- what methodologists call a **mediator** -- then including it as a control will bias your results in the opposite direction.

For example, suppose cash transfers improve child nutrition partly by increasing household spending on nutritious food. If you control for food expenditure in your regression, you will block this causal pathway and underestimate the true effect of cash transfers. The cash transfer affects food expenditure, which in turn affects nutrition. Including food expenditure as a control removes the part of the cash transfer effect that operates through this mechanism. Unless you specifically want to isolate the direct effect of cash transfers that does not operate through food expenditure (which is a different research question), you should not control for mediators.

**Step 4: Exclude variables that are caused by both your independent variable and your dependent variable.** These are called **colliders** in the causal inference literature. Controlling for a collider can create spurious associations between variables that are actually independent. Colliders are less common in typical policy research, but understanding them helps avoid subtle specification errors.

This theory-driven approach to specification has an important implication: you need to specify your model before you look at your results. Ideally, you should write down your regression equation -- including all control variables you plan to include -- before estimating the model. This prevents the temptation to add or remove variables based on whether they "work" in your particular sample. Pre-specification also makes your research more transparent and credible, because it demonstrates that your findings are not the result of trying many different models until you found one that gave the results you wanted.

What if you genuinely are not sure whether a variable should be included? This uncertainty is common and legitimate. The solution is not to make an arbitrary choice and hope for the best. Instead, estimate multiple versions of your model -- both with and without the uncertain variable -- and report how your main coefficient changes. This approach, called sensitivity analysis, is discussed in section 15.4 below.

## What not to do

Model specification requires careful judgment, and there are several common practices that undermine the validity and credibility of regression analysis. Understanding what not to do is as important as understanding best practices.

**Do not choose your model to maximize $R^2$ or adjusted $R^2$**. It is tempting to compare several models and select the one with the highest $R^2$ on the grounds that it "explains the most variation" in your dependent variable. But this approach confuses two different questions. $R^2$ tells you how well your model fits the data -- how much of the variation in $Y$ is explained by all your $X$ variables together. But model specification is about identifying the variables you need to include to get unbiased estimates of the relationship you care about. A model with lower $R^2$ but the right control variables is better than a model with higher $R^2$ that omits important confounders or includes irrelevant variables.

Moreover, as discussed in section 12, $R^2$ mechanically increases every time you add a variable, even if that variable is pure noise. Maximizing $R^2$ leads to overfitting -- including variables that happen to correlate with your dependent variable in your particular sample but have no real relationship in the population. Such models appear to fit well but perform poorly when applied to new data or different samples.

**Do not add or drop variables based on whether they are statistically significant**. This practice, often called specification searching or p-hacking, was discussed above. It leads to biased estimates, inflated statistical significance, and findings that do not replicate in other samples. Statistical significance is an outcome of your analysis, not a criterion for model specification. Theory should determine which variables go in your model, and those variables should stay in the model regardless of their *p*-values.

**Do not run many different models and report only the "best" one**. Researchers sometimes estimate dozens of different specifications -- trying different combinations of control variables, different functional forms, different subsets of the data -- and then present only the model that gives the strongest or most interesting results. This approach severely biases the research process. When you try many different specifications, some will show significant results purely by chance. If you report only those specifications, readers are misled about the strength of the evidence. This is specification searching on a larger scale, and it has the same problems.

If you do estimate multiple specifications, you should report them all (or at least report a representative range). Better yet, specify your model in advance based on theory and commit to reporting those results regardless of how they turn out. This is increasingly common in policy research, where researchers pre-register their analysis plans before examining the data.

**Do not include every available variable in your dataset**. This "kitchen sink" approach treats regression as a mechanical exercise: throw all the variables in and see what comes out significant. But this creates multiple problems. First, many variables may be irrelevant, adding noise and multicollinearity without improving your estimates. Second, some variables may be mediators or colliders that should not be controlled. Third, complex models with many variables become difficult to interpret and communicate, and they may overfit the data. Fourth, including many variables often means including many observations with missing data on at least one variable, dramatically reducing your sample size.

**Do not drop control variables because they create multicollinearity**. When two independent variables are highly correlated (multicollinearity), both will have large standard errors and wide confidence intervals. This makes it difficult to estimate their individual effects precisely. A common response is to drop one of the correlated variables. But this is usually a mistake.

Recall from section 14 that multicollinearity does not bias your coefficient estimates -- it only makes them less precise. Omitting a variable, by contrast, can severely bias your estimates if that variable is a confounder. Sometimes the right response is: "it is what it is." If theory says both variables should be in the model, keep them both even if the multicollinearity makes your estimates imprecise. Imprecise but unbiased estimates are better than precise but biased ones.

The exception is perfect or near-perfect multicollinearity where variables are measuring essentially the same thing. For example, including household income measured in both local currency and US dollars is redundant -- these variables contain identical information and you should include only one. Similarly, if you have multiple measures of essentially the same concept (three different measures of household wealth, for example), you might combine them into a single index rather than including all separately. But these decisions should be based on what the variables measure, not on statistical output.

## Sensitivity analysis

Given the uncertainty inherent in model specification, how can you demonstrate that your findings are robust? The answer is **sensitivity analysis** -- estimating multiple reasonable specifications and showing how your main results change (or remain stable) across those specifications.

The purpose of sensitivity analysis is not to find the "right" model. As discussed above, there is no single correct specification. Rather, sensitivity analysis builds confidence in your findings by demonstrating that your main conclusions do not depend on arbitrary choices about which control variables to include.

The basic approach is to estimate several versions of your model that differ in which control variables they include:

**Minimal controls**: Include only your main independent variable with no additional controls. This shows the raw association between $X$ and $Y$ without adjusting for anything. This specification is almost always biased due to omitted variables, but it provides a baseline for comparison.

**Moderate controls**: Include the most important confounders identified by theory. These are variables where there is strong prior evidence that they affect both your dependent variable and your independent variable. This is often your preferred specification -- the model you believe provides the best balance between reducing bias and avoiding unnecessary complexity.

**Full controls**: Include all variables that theory suggests might be relevant, even those where the confounding is less certain. This demonstrates that your findings remain even when you control for a wider range of factors.

Consider a study examining the relationship between household participation in agricultural cooperatives and crop yields using LSMS-ISA data. Studies of this type have been conducted across Sub-Saharan Africa, where agricultural cooperatives are common policy interventions {cite:p}`bernard2009reaching`. The researcher's main question is whether cooperative membership improves agricultural productivity.

The minimal specification might estimate:

```stata
regress crop_yield cooperative_member, robust
```

Suppose this shows that cooperative members have yields 187 kg/hectare higher on average $(p < 0.01)$. But this estimate is likely biased -- households that join cooperatives may differ systematically from non-members in ways that also affect productivity.

The moderate specification adds key confounders:

```stata
regress crop_yield cooperative_member land_size household_size ///
    education_head age_head female_head, robust
```

With these controls, imagine the coefficient on cooperative membership falls to 142 kg/hectare $(p < 0.05)$. The decline suggests that part of the raw association reflected differences in household characteristics rather than cooperative membership itself.

The full specification adds additional potential confounders:

```stata
regress crop_yield cooperative_member land_size household_size ///
    education_head age_head female_head asset_index ///
    distance_market rainfall soil_quality region_*, robust
```

With this extensive set of controls, the coefficient might be 128 kg/hectare $(p < 0.05)$. The estimate has decreased further but remains positive and statistically significant.

What should the researcher conclude? If the pattern looked like this, the finding would appear robust. Across all three specifications, cooperative membership is associated with higher yields. The magnitude decreases as controls are added -- from 187 to 142 to 128 kg/hectare -- which is expected if household characteristics partly explain both cooperative membership and productivity. But the relationship persists even with extensive controls.

The researcher might present these results in a table showing all three specifications side by side:

==PLACEHOLDER: TABLE Sensitivity Analysis==
Sensitivity analysis table showing three model specifications with dependent variable of crop yield (kg/hectare). Columns show: (1) No controls, (2) Moderate controls, (3) Full controls. Rows show coefficients and standard errors for cooperative membership (main variable of interest) and all control variables. Bottom rows show number of observations, $R^2$, and adjusted $R^2$ for each model. Table demonstrates how cooperative membership coefficient changes as controls are added, with note explaining that relationship remains positive and significant across specifications.

This transparency builds credibility. Readers can see that the finding does not depend on a particular choice of controls. The researcher is not hiding alternative specifications that might tell a different story.

What if the coefficient changes dramatically or even switches sign across specifications? This is valuable information, not a failure. It suggests that your findings are sensitive to specification choices and that omitted variable bias may be substantial. In such cases, you should investigate why the estimates change -- which control variables are driving the differences? Are there particular confounders that appear to be very important? This investigation often reveals important insights about the mechanisms underlying the relationship you are studying.

Sensitivity analysis can extend beyond control variables. You might also examine:

- **Different subsamples**: Does the relationship hold for both male-headed and female-headed households? For urban and rural areas? For different regions?
- **Different measures of key variables**: If you have multiple measures of household wealth, do results hold across all of them?
- **Different functional forms**: Is the relationship robust to including squared terms or logarithmic transformations?

The key principle is transparency. Show readers that you have tested your findings against alternative approaches and that your main conclusions remain.

## 15.5 Updated workflow: from research question to robust findings

You learned a ten-step workflow for simple regression in section 4. Multiple regression requires an expanded and more iterative process. The workflow now includes **12 steps**, with new elements highlighted below:

1. **Identify dependent and independent variables from research question**
   What outcome are you trying to explain? What is your main policy variable or exposure of interest?

2. **Identify relevant control variables** ← NEW
   What variables might confound the relationship between your IV and DV? Use theory, prior research, and substantive knowledge to list potential confounders. Document your reasoning.

3. **Write regression model**
   Write out the full equation including all variables you plan to include. This pre-specification prevents specification searching.

4. **Collect data**
   Obtain the dataset you need. For policy research, this might be LSMS, MICS, administrative data, or data you collect yourself.

5. **Import to STATA**
   Load your data using the appropriate command (`use` for .dta files, `import` for other formats).

6. **Clean data**
   Handle missing values, identify outliers, check for data entry errors, ensure variables are coded correctly.

7. **Generate new variables if needed**
   Create any transformations (logs, squares), dummy variables, or indices required for your analysis.

8. **Visualize data, check summary statistics**
   Create scatter plots of key relationships. Use `summarize`, `tabulate`, and `correlate` to understand your variables.

9. **Estimate model**
   Run your regression with robust standard errors: `regress depvar mainiv controls, robust`

10. **Check overall F-test. If not significant, rebuild model** ← NEW
    Look at the F-statistic at the top of the regression output. If $p > 0.05$ for the overall F-test, your model as a whole does not explain significant variation in $Y$. This may indicate you need to rethink your specification.

11. **Interpret coefficients and tests**
    Interpret each coefficient using proper language ("holding other factors constant..."). Check which variables are statistically significant. Calculate predicted values if helpful.

12. **Do results make sense? If not, rebuild** ← NEW
    Step back and think substantively. Are the coefficient magnitudes plausible? Are the signs what you expected? If not, investigate why. You may have coding errors, model misspecification, or you may have discovered something genuinely unexpected that requires careful explanation.

This workflow is not linear -- it is **iterative**. Steps 8 through 12 often cycle multiple times as you refine your understanding of the data and check your results against theory and common sense. You might discover during visualization (step 8) that you need to generate different variables (back to step 7). You might find during interpretation (step 11) that results do not make sense, leading you to reconsider your specification (back to step 2) or check for data problems (back to step 6).

The additions in steps 2, 10, and 12 reflect the greater complexity and greater responsibility that comes with multiple regression. You are making more choices about what to include and what to exclude. Those choices have consequences for your results. The expanded workflow reminds you to justify your choices in advance (step 2), check that your model as a whole is functioning (step 10), and critically evaluate whether your findings are plausible (step 12).

Documentation is crucial throughout this process. Keep detailed notes about why you included particular control variables, what alternative specifications you considered, and what decisions you made when results were unexpected. These notes serve multiple purposes: they help you remember your reasoning when you write up results weeks or months later; they allow you to respond to questions from reviewers or policymakers; and they make your research reproducible by others.

The goal is not to find the perfect model -- no such thing exists in policy research. The goal is to make thoughtful, theoretically justified decisions about model specification, to test the robustness of your findings, and to be transparent about the choices you made and the limitations that remain.
