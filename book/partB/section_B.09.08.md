# Goodness of fit: $R^2$

When we estimate a regression line, we obtain coefficients that tell us the direction and magnitude of the relationship between $X$ and $Y$. The slope tells us how much $Y$ changes per unit of $X$. The *t*-test tells us whether this relationship is statistically significant. But we have not yet asked: how well does this line actually fit the data?

Some relationships are strong and tight -- the points cluster closely around the regression line. Other relationships are weaker -- the points are more dispersed, even if the line still represents the best fit. We need a way to quantify this difference.

**R-squared** ($R^2$, also called the coefficient of determination) provides one answer to this question. It measures the proportion of variation in $Y$ that is explained by $X$. While widely reported in regression analyses, $R^2$ is often misunderstood and frequently overemphasized. This section explains what $R^2$ measures, how to interpret it and -- equally important -- why a low $R^2$ does not necessarily mean a relationship is unimportant for policy.

## The question: how well does the model fit?

Consider two scatter plots, both showing the relationship between two variables:

`[PLACEHOLDER: Two scatter plots side by side. Left panel: tight clustering around regression line (e.g., R²=0.85). Right panel: more dispersed points with same slope but wider spread (e.g., R²=0.15). Both panels show regression lines with similar slopes but very different amounts of scatter around the line.]`

In both cases, ordinary least squares finds the best-fit line -- the line that minimizes the sum of squared errors. The slopes might even be similar. But the quality of the fit is clearly different. In the left panel, knowing $X$ allows us to predict $Y$ quite accurately. In the right panel, $X$ is still related to $Y$, but substantial variation in $Y$ remains unexplained.

For policy researchers, this distinction matters. If we want to predict outcomes, a model that explains more variation is more useful. If we want to understand relationships -- whether age at marriage is associated with education, whether cash transfers are associated with school attendance, whether infrastructure investment is associated with economic growth -- then the strength of the relationship and the amount of variation explained are two separate questions.

$R^2$ helps us answer the second question: how much of the variation in $Y$ does our model explain?

## Variance decomposition

To understand $R^2$, we need to think about variation in the dependent variable $Y$. Some observations have high values of $Y$, others have low values. This variation can be quantified as the sum of squared differences from the mean: $\sum(y_i - \bar{y})^2$. We call this the **total sum of squares** (SST).

When we fit a regression line, we decompose this total variation into two parts:

1. **Variation explained by the regression**: How much do the predicted values $(\hat{y}_i)$ vary? This is measured by the **regression sum of squares** (SSR): $\sum(\hat{y}_i - \bar{y})^2$.

2. **Variation not explained by the regression**: How far are the actual values from the predicted values? This is measured by the **error sum of squares** (SSE): $\sum(y_i - \hat{y}_i)^2$.

The remarkable mathematical property of ordinary least squares is that these three quantities satisfy a simple relationship:

$$\text{SST} = \text{SSR} + \text{SSE}$$

In words: total variation equals explained variation plus unexplained variation.

:::{figure} /_static/figures/B.09.08.2.png
---
align: center
---
:::


This decomposition applies to every point in the dataset. When we sum across all observations, we get the relationship $\text{SST} = \text{SSR} + \text{SSE}$. The regression line accounts for some of the variation in $Y$ (SSR), but some variation remains in the residuals (SSE).

$R^2$ tells us what fraction of the total variation is explained by the regression.

## R-squared: definition and interpretation

**R-squared** is defined as the ratio of explained variation to total variation:

$$R^2 = \text{SSR} / \text{SST}$$

Equivalently, we can write:

$$R^2 = 1 - (\text{SSE} / \text{SST})$$

Both formulas give the same result. The first emphasizes the proportion explained. The second emphasizes the proportion that remains unexplained.

$R^2$ ranges from 0 to 1:
- **$R^2 = 0$** means the regression line explains none of the variation in $Y$. The line is horizontal at $\bar{y}$, and knowing $X$ provides no information about $Y$.
- **$R^2 = 1$** means the regression line explains all the variation in $Y$. Every point falls exactly on the line, with no residuals.
- **$R^2 = 0.15$** means the regression line explains 15% of the variation in $Y$. The remaining 85% is due to other factors not included in the model.

$R^2$ is often expressed as a percentage. An $R^2$ of 0.15 means "15 percent of the variation in $Y$ is explained by $X$."

### Interpretation template

When reporting $R^2$, use language like:

- "Age at marriage explains 15% of the variation in educational attainment among women in our sample."
- "The regression of school enrollment on cash transfer receipt has an $R^2$ of 0.08, indicating that cash transfers explain 8% of the variation in enrollment."

### Finding $R^2$ in Stata output

When you run a regression in Stata, $R^2$ appears at the top of the output table:

```stata
regress edu marriage_age, robust

      Source |       SS           df       MS      Number of obs   =     7,987
-------------+----------------------------------   F(1, 7985)      =    486.64
       Model |  3847.291          1   3847.291   Prob > F        =    0.0000
    Residual | 21753.846      7,985   2.72456   R-squared       =    0.1502
-------------+----------------------------------   Adj R-squared   =    0.1501
       Total | 25601.137      7,986   3.20547   Root MSE        =    1.6506
```

In this output, `R-squared = 0.1502` means that age at marriage explains about 15% of the variation in educational attainment.

### The relationship to correlation

For simple regression with one independent variable, $R^2$ has a special property: it equals the square of the correlation coefficient between $X$ and $Y$.

If the correlation between marriage age and education is $r = 0.39$, then $R^2 = (0.39)^2 = 0.15$.

This relationship holds only for simple regression. When we move to multiple regression (with more than one independent variable), the interpretation of $R^2$ becomes slightly more complex, as we will see in section 12.

## Important: low $R^2$ doesn't mean unimportant

A common misunderstanding about $R^2$ deserves careful attention: **a low $R^2$ does not mean that a relationship is unimportant for policy**.

This confusion arises because $R^2$ is often treated as a measure of model quality. If a model explains only 15% of the variation, students sometimes conclude that the model is "bad" or that the independent variable "doesn't matter." This is wrong.

Consider the Nepal child marriage example. Age at marriage explains 15% of the variation in women's educational attainment. Does this mean marriage age is unimportant for education policy?

No. The coefficient of 0.25 tells us that each additional year of delayed marriage is associated with an additional quarter-year of schooling. For a woman who marries at 20 instead of 16, this amounts to an extra year of education. This is a substantively meaningful relationship -- delaying child marriage could have real effects on educational outcomes.

The fact that $R^2$ is only 0.15 simply means that many other factors also affect educational attainment: family wealth, parental education, access to schools, cultural norms, individual aptitude and many unmeasured factors. These factors contribute to the 85% of variation not explained by marriage age. But this does not diminish the importance of marriage age itself.

### Why $R^2$ is often low in social science

Human behavior and social outcomes are complex. Educational attainment depends on dozens of factors -- family background, economic resources, school quality, individual motivation, peer effects, health, geographic location and many others. No single variable can explain all this variation.

Similarly, child health depends on nutrition, sanitation, healthcare access, genetics, maternal education, household income and environmental factors. Economic growth depends on investment, productivity, institutions, trade, technology, human capital and political stability. Crime rates depend on poverty, policing, social norms, unemployment, inequality and many community characteristics.

In such contexts, an $R^2$ of 0.15 to 0.30 is common -- and this is perfectly consistent with important, policy-relevant relationships. The independent variable of interest (marriage age, cash transfers, infrastructure investment) explains some of the variation, but not all. The rest is explained by factors outside the model.

### International policy examples of important relationships with low $R^2$

Research on education policy in Kenya found that class size explains approximately 12% of the variation in student test scores {cite:p}`duflo2011peer`. Should we conclude that class size is unimportant? No -- the estimated effect suggested that reducing class size by 10 students increases test scores by 0.14 standard deviations, a meaningful impact. The low $R^2$ simply reflects that test scores depend on many factors beyond class size: teacher quality, home environment, student preparation, curriculum, school resources and individual differences.

A study of agricultural extension services in Ethiopia found that access to extension services explained 9% of the variation in crop yields {cite:p}`ragasa2013gender`. Yet the magnitude of the effect was substantial: farmers with extension access had yields 18% higher on average. The low $R^2$ indicates that yields depend heavily on rainfall, soil quality, seed varieties, fertilizer use, pests and farmer experience -- but extension services still matter.

Research on health facility usage in Tanzania showed that distance to the nearest clinic explained only 7% of the variation in whether children received vaccinations {cite:p}`makinen2000inequalities`. But the coefficient showed a clear pattern: each additional kilometer of distance reduced vaccination probability by 4 percentage points. For policy makers deciding where to build new clinics, this relationship is important, even if distance is not the only factor affecting vaccination rates.

In each case, a low $R^2$ coexists with a substantively important and policy-relevant relationship. What matters is not the proportion of variation explained, but whether the magnitude of the effect is large enough to justify policy attention.

### Statistical significance is not affected by $R^2$

A separate but related point: whether a coefficient is statistically significant does not depend on $R^2$. A coefficient can be highly significant $(p < 0.001)$ even when $R^2$ is low, provided the sample is large enough. Conversely, a model with high $R^2$ might have non-significant coefficients if the sample is small.

Statistical significance depends on the t-statistic: $t = b_1 / \text{SE}(b_1)$. This ratio compares the estimated coefficient to its standard error. $R^2$ does not enter this calculation. You can have a precise estimate of a small effect (significant coefficient, low $R^2$), or an imprecise estimate of a strong relationship (non-significant coefficient, moderate $R^2$).

Policy decisions should be based on:
1. **Magnitude**: Is the effect large enough to matter?
2. **Precision**: How certain are we about the estimate? (confidence intervals)
3. **Significance**: Is the relationship statistically distinguishable from zero?

$R^2$ addresses none of these questions directly. It tells us how much variation is explained, which is useful for some purposes but not the primary criterion for judging importance.

## When $R^2$ matters (and when it doesn't)

Given these caveats, when should we pay attention to $R^2$?

### When $R^2$ matters: prediction

$R^2$ is most useful when the goal is **prediction**. If you want to forecast future values of $Y$ based on $X$, a higher $R^2$ means more accurate predictions. The residuals (unexplained variation) represent prediction errors. A model with $R^2 = 0.80$ will produce more accurate forecasts than a model with $R^2 = 0.15$.

For example:
- Predicting tax revenue from economic growth (for budget planning)
- Predicting school enrollment from demographic trends (for education planning)
- Predicting electricity demand from temperature (for infrastructure planning)

In these contexts, minimizing prediction error is the goal, and $R^2$ provides a direct measure of how well the model accomplishes this.

### When $R^2$ matters: model comparison

$R^2$ can be useful for comparing alternative models **with the same dependent variable**. If two models both predict educational attainment, the one with higher $R^2$ explains more variation. However, this comparison is only valid if the models use the same data and the same dependent variable.

Even for model comparison, $R^2$ should not be the sole criterion. A model with slightly lower $R^2$ but better theoretical justification, or a model that avoids omitted variable bias, may be preferable. We return to this issue when discussing multiple regression in section 12.

### When $R^2$ doesn't matter: understanding relationships

If the goal is to **understand whether and how $X$ affects $Y$**, $R^2$ is not the primary consideration. What matters is:
- The sign of the coefficient (positive or negative?)
- The magnitude of the coefficient (how large is the effect?)
- The statistical significance (is the effect distinguishable from zero?)
- The theoretical interpretation (does the relationship make sense?)

A coefficient can be important for policy even if it explains little variation. The Nepal example illustrates this clearly: marriage age matters for education policy, regardless of whether it explains 15% or 50% of the variation.

### When $R^2$ doesn't matter: comparing across contexts

Never compare $R^2$ values across different datasets or different dependent variables. An $R^2$ of 0.30 for predicting test scores in Kenya is not directly comparable to an $R^2$ of 0.15 for predicting vaccination rates in Tanzania. The amount of variation in the dependent variable differs across contexts, so the proportion explained is not comparable.

Even within the same country, comparing $R^2$ across different outcomes is misleading. Predicting years of education might yield $R^2 = 0.20$, while predicting literacy (yes/no) might yield $R^2 = 0.45$. This does not mean literacy is "easier to predict" in any meaningful sense -- the two dependent variables have different scales and different amounts of underlying variation.

### Summary guidance on $R^2$

**Do report $R^2$**: It is a standard part of regression output and provides useful information about model fit.

**Do not obsess over $R^2$**: Low $R^2$ is normal in social science and does not indicate a failed model.

**Do not select models based solely on $R^2$**: Theory and the avoidance of bias are more important than maximizing $R^2$.

**Do focus on coefficients**: The magnitude, sign, precision and significance of coefficients matter more than $R^2$ for most policy research questions.

**Do use $R^2$ for prediction tasks**: When forecasting is the goal, $R^2$ measures prediction accuracy.

