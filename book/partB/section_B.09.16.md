# Chapter summary and connections

This chapter introduced linear regression analysis, one of the most widely used statistical methods in policy research. We began with simple regression -- examining the relationship between one independent variable and one dependent variable -- and built toward multiple regression, which allows us to control for confounding factors while estimating relationships of policy interest.

## Key take-aways from bi-variate regression

**Regression quantifies relationships systematically**. Rather than simply comparing groups, regression models how much an outcome changes as a predictor changes. The least squares principle provides an objective method for fitting the best line through data, minimizing the sum of squared vertical distances from points to the line.

**Interpretation requires precision**. The slope coefficient tells us how much the dependent variable changes, on average, when the independent variable increases by one unit. Every interpretation must specify direction, magnitude, units and acknowledgment of average relationships. For binary independent variables, the slope equals the difference in means between groups -- regression generalizes the *t*-test.

**Statistical inference extends from means to slopes**. Just as we tested hypotheses about population means in earlier chapters, we test whether regression slopes differ from zero using t-statistics, *p*-values and confidence intervals. The sampling distribution of the slope coefficient underlies all inference, and robust standard errors protect against heteroskedasticity -- a common violation where error variance changes across values of the independent variable.

**$R^2$ measures fit but is not everything**. The coefficient of determination tells us what proportion of variation in the dependent variable is explained by the independent variable. Low $R^2$ is normal in social science, where human behavior depends on countless factors. A relationship can be statistically significant, substantively meaningful and have low $R^2$ simultaneously. Magnitude and policy relevance matter more than proportion of variance explained.

**Assumptions have consequences**. Regression assumes linear relationships, but many policy-relevant relationships are curved or have thresholds. Always examine scatter plots before estimating models. Omitted variable bias occurs when factors affecting both the independent and dependent variables are excluded from the model, creating biased coefficient estimates. These limitations motivated our extension to multiple regression.

**Correlation does not imply causation**. This principle deserves emphasis: regression shows associations, not causal effects. Reverse causation, confounding and selection can all produce observed correlations that are not causal. Establishing causation requires research designs beyond observational regression -- experiments, quasi-experiments or careful longitudinal analysis.

## Key take-aways from multiple regression

**Holding other factors constant changes everything**. The fundamental shift from simple to multiple regression is the addition of control variables and the phrase "holding other factors constant" to every interpretation. We no longer describe the raw association between $X$ and $Y$; we describe the relationship between $X$ and $Y$ among observations with similar values on control variables.

**Control variables reduce omitted variable bias**. By including variables that affect both our main independent variable and our dependent variable, we isolate the relationship of interest from confounding influences. Theory and prior research should guide which controls to include. A variable can reduce bias even when its coefficient is not statistically significant.

**Adjusted $R^2$ accounts for model complexity**. Unlike regular $R^2$, which mechanically increases whenever variables are added, adjusted $R^2$ penalizes model complexity. It can decrease when adding variables that improve fit only marginally. Use adjusted $R^2$ when comparing nested models, but never select models solely to maximize fit statistics.

**F-tests address multiple testing problems**. Testing many coefficients individually inflates Type I error rates. With ten independent variables, there is a 40% chance of at least one false positive if all null hypotheses are true. F-tests allow testing multiple coefficients jointly while controlling overall error rates. Use F-tests for overall model significance, testing groups of related variables and comparing nested models.

**Multicollinearity affects precision, not bias**. When independent variables are correlated, coefficient estimates remain unbiased but standard errors increase. This makes estimates less precise and reduces statistical power. Perfect multicollinearity prevents estimation, but STATA detects and handles this automatically. For imperfect multicollinearity, keep theoretically important variables even if correlation creates large standard errors. Theory should guide variable inclusion, not correlation matrices.

**Model specification requires judgment**. There is no mechanical procedure for choosing which variables to include. Theory-driven specification asks which factors confound the relationship of interest, includes them as controls regardless of statistical significance, and avoids dropping controls to "fix" multicollinearity. Sensitivity analysis -- estimating multiple reasonable specifications and showing how results change or remain stable -- builds confidence in findings.

## Critical limitations and honest communication

Throughout this chapter, we emphasized limitations that policy researchers must acknowledge:

**Regression cannot establish causation from observational data alone**. The coefficients we estimate, whether in simple or multiple regression, describe associations. Even with extensive controls, unmeasured confounders may remain. Credible causal claims require research designs that address confounding, reverse causation and selection -- topics covered in Part A and advanced chapters in Part B.

**No model is complete**. Every regression omits some potentially relevant variables because they are unmeasured, unknown or mediators we should not control. Transparency about which factors we controlled and which we could not is essential for credible policy research.

**Statistical significance is not practical importance**. With large samples, tiny effects become statistically significant. With small samples, important effects may fail to reach significance. Always evaluate both statistical evidence and substantive magnitude when drawing policy conclusions.

