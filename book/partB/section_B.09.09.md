# Important limitations of simple regression

Regression analysis is a powerful tool for understanding relationships between variables, but it comes with important limitations. Every regression model makes assumptions about the data and the relationships it represents. When these assumptions are violated, the results can be misleading -- sometimes severely so.

This section examines three critical limitations of simple regression that policy researchers must understand. First, regression assumes that relationships are linear, but many policy-relevant relationships are not straight lines. Second, factors we omit from the model can bias our coefficient estimates in ways that lead to incorrect conclusions. Third, and most fundamental, regression shows association but cannot by itself establish causation.

Understanding these limitations is not pessimistic -- it is realistic. Recognizing what regression can and cannot do allows us to use it appropriately, interpret results carefully and communicate findings honestly. These limitations also motivate the extensions to regression that we explore in the remainder of this chapter and in subsequent chapters.

## The linearity assumption

When we fit a regression line, we assume that the relationship between $X$ and $Y$ can be represented as a straight line. Mathematically, we assume that expected $Y$ changes by a constant amount ($\beta_1$) for each one-unit increase in $X$, regardless of the starting value of $X$.

This assumption is sometimes reasonable. But often it is not.

### When relationships are not straight lines

Consider agricultural policy in Sub-Saharan Africa. Many governments provide subsidies for fertilizer to increase crop yields and improve food security. A policy researcher might ask: what is the relationship between fertilizer application and maize yields?

If we collect data from farmers and estimate a simple regression with fertilizer use as $X$ and maize yield as $Y$, we assume the relationship looks like this:

`[PLACEHOLDER: Scatter plot with straight regression line. X-axis: "Fertilizer application (kg/hectare)". Y-axis: "Maize yield (tonnes/hectare)". Points scattered around an upward-sloping straight line. Title: "Linear relationship assumption".]`

But agronomic research tells a different story. At low levels of fertilizer use, each additional kilogram substantially increases yields. At moderate levels, additional fertilizer still helps but with diminishing returns. At very high levels, additional fertilizer may provide little benefit or even reduce yields due to nutrient imbalance or soil damage. The true relationship looks more like this:

`[PLACEHOLDER: Scatter plot with curved relationship. Same axes as previous plot. Points follow an S-shaped or concave curve (steep at low X, flattening at high X). A straight regression line is overlaid, clearly missing the curvature. Title: "Actual non-linear relationship".]`

When we force a straight line through data that actually follow a curve, our slope estimate ($\beta_1$) represents some average rate of change. But this average may not accurately describe the relationship at any particular level of fertilizer use. The estimated slope will underestimate the effect at low application rates and overestimate it at high rates {cite:p}`vanlauwe2011agronomic`. <!-- additional citation candidate: Twomlow et al. 2010 Nutr Cycl Agroecosyst 88:3-15 'Micro-dosing as a pathway to Africa's Green Revolution' -->

### Diagnosing non-linearity

The most important diagnostic tool for detecting non-linear relationships is also the simplest: look at the scatter plot before estimating the regression.

If the points follow a curved pattern -- whether U-shaped, inverted U-shaped, S-shaped, or any other non-linear pattern -- a straight line will not fit well. This is why we emphasized in section 4 the importance of visualizing data before running regressions. The scatter plot reveals patterns that summary statistics and regression coefficients hide.

Consider a policy evaluation of an agricultural extension program in Kenya. We want to know whether the program increases adoption of improved farming practices. We collect data from 450 farmers, some of whom participated in zero, one, two, three or four training sessions. We measure adoption of practices on a scale from 0 to 10.

Before running a regression, we create a scatter plot:

`[PLACEHOLDER: Scatter plot showing non-linear relationship. X-axis: "Number of training sessions attended (0-4)". Y-axis: "Adoption of improved practices (0-10)". Points show little change from 0 to 1 sessions, then steep increase from 1 to 2 sessions, then leveling off from 2 to 4 sessions (threshold or saturation effect). Title: "Training attendance and practice adoption".]`

The pattern is clear: there is little effect of attending one session compared to none. A substantial effect appears when farmers attend two sessions. Additional sessions beyond two provide little additional benefit. This threshold pattern cannot be captured by a single slope coefficient from a straight-line regression.

A researcher who runs the regression without examining the scatter plot might conclude: "Each additional training session is associated with 1.2-point increase in adoption $(p < 0.01)$." This is technically correct as an average across all farmers, but it misses the policy-relevant finding: two sessions appear necessary for meaningful behavior change, while additional sessions yield diminishing returns.

### Consequences of ignoring non-linearity

When we fit a straight line to a non-linear relationship, several problems arise:

**Misleading slope estimates**: The coefficient $\beta_1$ represents an average effect that may not apply at any specific value of $X$. In the fertilizer example, the single slope coefficient might suggest a uniform benefit across all application rates, obscuring the fact that benefits are largest at low rates and smallest at high rates.

**Poor predictions**: If we use a linear model to predict outcomes outside the range of observed data (extrapolation), errors can be substantial. A linear model fit to fertilizer data from 0 to 100 kg/hectare might predict that 200 kg/hectare doubles the yield increase -- when in reality yields might plateau or even decline.

**Incorrect policy recommendations**: Suppose a linear regression suggests that each additional kilogram of fertilizer increases yield by 0.05 tonnes per hectare. A policymaker might conclude that doubling fertilizer subsidies will double the yield gains. But if the relationship is actually concave (diminishing returns), the second 50 kilograms of fertilizer will increase yields much less than the first 50 kilograms. The policy would cost twice as much for less than twice the benefit.

### What to do about non-linearity

When the scatter plot reveals a non-linear relationship, you have several options:

1. **Transform variables**: Sometimes applying a mathematical transformation (such as logarithms or square roots) can linearize the relationship. We explore these transformations in later chapters.

2. **Use polynomial regression**: Add $X^2$ (and possibly $X^3$) terms to the model to capture curvature. This allows the slope to change at different values of $X$.

3. **Use categorical variables**: Convert the continuous $X$ variable into categories (for example, low/medium/high fertilizer use) and estimate separate effects for each category.

4. **Use non-parametric methods**: Techniques like lowess smoothing can fit flexible curves without assuming a specific functional form.

The key point is this: **always examine the scatter plot**. If the relationship is approximately linear, proceed with simple regression. If it is clearly curved, acknowledge the limitation and consider whether the linearity assumption is close enough for your purposes or whether you need a more flexible approach.

## Omitted variable bias

Perhaps the most serious limitation of simple regression is **omitted variable bias** -- the problem that occurs when factors we have not included in the model affect both the independent variable and the dependent variable.

In simple regression, all factors other than $X$ that influence $Y$ are contained in the error term ($\varepsilon$). We have assumed throughout this chapter that these omitted factors are independent of $X$ -- that is, knowing the value of $X$ tells us nothing about the values of the omitted factors. When this assumption holds, our estimate of $\beta_1$ is unbiased.

But what if this assumption does not hold? What if some factor $Z$ affects both $X$ and $Y$, and we have left $Z$ out of our model?

### How omitted variables create bias

Return to the child marriage example from Nepal. We estimated a regression of educational attainment ($Y$) on age at first marriage ($X$). The positive coefficient (0.25) suggests that delaying marriage is associated with more education.

But consider what this simple regression omits. Many factors influence both when a woman marries and how much education she attains:

- **Family wealth**: Wealthier families can afford to keep daughters in school longer and may delay marriage until education is complete. Poorer families may encourage earlier marriage for economic reasons.
- **Parents' education**: Educated parents tend to value education for their daughters and may discourage early marriage.
- **Rural vs. urban residence**: Urban families typically have better access to schools and different marriage norms than rural families.
- **Region and ethnicity**: Cultural practices regarding marriage age and girls' education vary across Nepal's diverse regions and ethnic groups.

All of these factors are in the error term ($\varepsilon$) of our simple regression. And all of them are correlated with age at marriage ($X$). This creates a problem.

:::{figure} /_static/figures/B.09.09.4.png
---
align: center
---
:::


Suppose wealthier families both delay marriage and invest more in education. When we see that women who marry later have more education, we cannot tell whether this is because:

1. Delaying marriage itself allows more time for schooling (the direct effect of $X$ on $Y$), or
2. Coming from a wealthier family leads to both later marriage and more education (the confounding effect of $Z$).

Our simple regression coefficient $\beta_1$ captures both pathways. It attributes all of the difference in education between early and late marriers to marriage timing itself, when some or even most of the difference might actually be due to family wealth.

This is omitted variable bias. The estimated coefficient $\beta_1$ is biased -- it does not equal the true direct effect of $X$ on $Y$ because it also picks up the effect of the omitted variable $Z$.

### The direction of bias

Whether omitted variable bias makes our coefficient too large or too small depends on two factors:

1. How the omitted variable affects $Y$
2. How the omitted variable is correlated with $X$

In the Nepal example:
- Family wealth increases education (positive effect on $Y$)
- Family wealth increases age at marriage (positive correlation with $X$)

When both of these are positive, the bias is positive -- our estimate of $\beta_1$ is too large. We overestimate the effect of marriage age on education because we are also capturing the effect of wealth.

Consider a different example. Suppose we estimate the relationship between class size ($X$) and student test scores ($Y$) across primary schools in Uganda, and we find a positive coefficient: larger classes are associated with higher test scores. Should we conclude that cramming more students into classrooms improves learning?

Almost certainly not. The positive relationship likely reflects omitted variable bias. Schools with more resources (better teachers, more materials, parental involvement) attract more students, leading to larger classes. These same resources also improve test scores. The omitted variable (school resources) is positively correlated with both class size and test scores, creating positive bias. The true effect of class size on learning is probably negative, but the omitted variable bias swamps this negative effect, producing a misleading positive coefficient {cite:p}`angrist2009mostly`.

### Recognizing omitted variable bias

How can you tell whether your regression suffers from omitted variable bias? Several warning signs:

**Implausible coefficient**: If the sign of the coefficient contradicts theory or common sense (such as larger classes improving test scores), suspect omitted variable bias.

**Coefficient changes dramatically when controls are added**: If adding a related variable to the model causes the main coefficient to change substantially, the original estimate was biased. We explore this in Part 2 on multiple regression.

**Theoretical reasoning**: Use your knowledge of the policy context. Ask yourself: what factors affect both $X$ and $Y$? If you can list several important factors that are not in the model, omitted variable bias is likely.

### What to do about omitted variable bias

The most straightforward solution to omitted variable bias is to **measure and include the omitted variables**. This is the motivation for multiple regression, which we take up in the next sections. By adding family wealth, parents' education, region and other factors to the Nepal marriage regression, we can reduce (though not eliminate) the bias in the marriage age coefficient.

But this solution has limits. We can only control for variables we can measure. Some important factors may be difficult or impossible to measure directly:

- Innate ability or motivation
- Quality of teaching (as distinct from teacher credentials)
- Cultural attitudes or social norms
- Historical factors or path dependence

When important confounders cannot be measured, observational regression analysis alone cannot give us unbiased estimates of causal effects. This is why experimental and quasi-experimental research designs (such as randomized controlled trials or natural experiments) are so valuable for policy evaluation -- they address omitted variable bias through research design rather than statistical control. We discuss these approaches in Part A of this book.

For now, the key lessons are:

1. Simple regression is vulnerable to omitted variable bias whenever unmeasured factors affect both $X$ and $Y$.
2. The bias can be positive or negative, depending on the pattern of correlations.
3. Recognizing potential omitted variables requires substantive knowledge of the policy context, not just statistical sophistication.
4. Adding control variables (multiple regression) helps, but does not solve the problem completely {cite:p}`smith2015essential`.

## Association is not causation

Throughout this chapter, we have been careful to use language like "associated with" rather than "causes" when interpreting regression coefficients. This caution is deliberate and essential. It is time to make explicit why regression analysis, despite its power and widespread use, cannot by itself establish causation.

The relationship between age at marriage and education in Nepal illustrates the problem perfectly. Our regression shows a strong positive association: women who marry later have more education. But we cannot conclude from this regression that delaying marriage causes higher educational attainment. Several alternative explanations are equally consistent with the observed association.

### Three threats to causal interpretation

**Reverse causation**: Perhaps the arrow of causation runs in the opposite direction, or in both directions. Instead of late marriage leading to more education, perhaps more education leads to later marriage. Girls who stay in school longer may delay marriage until they complete their studies. Or parents who invest in daughters' education may also encourage later marriage. Both $X$ and $Y$ could be outcomes of earlier family decisions.

In many policy contexts, reverse causation is plausible. Does economic growth cause increased government spending on infrastructure, or does infrastructure spending cause economic growth? Does social capital strengthen democratic institutions, or do democratic institutions build social capital? Regression alone cannot tell us which direction causation flows.

**Confounding (omitted variable bias)**: As we discussed in the previous subsection, third variables can affect both $X$ and $Y$, creating a spurious association. Family wealth, parents' education and regional culture all influence both marriage age and educational attainment in Nepal. The observed correlation between $X$ and $Y$ may be entirely due to these confounding factors, with no direct causal link from $X$ to $Y$ at all.

**Selection**: The observations in our sample may not represent a random slice of the population. Women who marry late may differ systematically from women who marry early in ways we have not measured. If more independent or ambitious women both pursue education and resist family pressure for early marriage, we would observe a positive association between marriage age and education even if marriage timing itself had no causal effect on schooling.

### What regression CAN show

Given these limitations, what can we learn from regression? Regression is excellent for:

**Describing associations**: Regression tells us whether two variables tend to move together, in which direction and by how much. This is valuable information even without causal interpretation.

**Quantifying relationships**: Even if we cannot be certain about causation, knowing the magnitude of the association can inform policy decisions. If the association between an intervention and an outcome is very small, the intervention may not be worth pursuing even if it is causal.

**Making predictions**: If our goal is to predict $Y$ from $X$ (rather than understand causation), regression is well-suited. For prediction, we care whether $X$ is associated with $Y$, not whether $X$ causes $Y$. Weather forecasting uses regression models extensively, not to understand what causes weather, but to predict it.

**Controlling for observable confounders**: While simple regression cannot eliminate omitted variable bias, multiple regression (Part 2) allows us to account for measured confounding factors. This does not prove causation, but it strengthens the plausibility of a causal interpretation by ruling out some alternative explanations.

**Informing theory**: Patterns of association can support or challenge theoretical claims. If a theory predicts a positive relationship between $X$ and $Y$ but we consistently observe negative or null relationships, the theory needs revision.

### What regression CANNOT show (without additional design)

Regression alone cannot establish that $X$ causes $Y$. Observing that $X$ and $Y$ are correlated does not tell us:

- Whether $X$ causes $Y$, $Y$ causes $X$, or both
- Whether the association is due to confounding by unmeasured variables
- Whether the relationship would persist if we intervened to change $X$

To make credible causal claims, we need more than regression analysis. We need research designs that address reverse causation, confounding and selection:

- **Randomized experiments**: Randomly assigning $X$ eliminates confounding and reverse causation, because $X$ is determined by the researcher rather than by factors that also affect $Y$.

- **Quasi-experimental designs**: Natural experiments, regression discontinuity designs and instrumental variables can approximate random assignment when true experiments are not possible.

- **Longitudinal data with fixed effects**: Panel data methods can control for time-invariant confounders, though not for time-varying confounders.

These approaches use regression as a tool, but they combine it with research designs that allow causal inference. We discuss these designs in Chapter A.4 and in advanced chapters in Part B.

### Language matters

Because the distinction between association and causation is so important, the language we use matters. When reporting regression results:

**Use language that conveys association**:
- "is associated with"
- "is correlated with"
- "predicts"
- "is related to"

**Avoid language that implies causation** (unless justified by research design):
- "causes"
- "increases" or "decreases" (unless clearly referring to predictions, not interventions)
- "impacts"
- "leads to"

Even subtle differences in phrasing can mislead readers about what the evidence shows. A regression of health outcomes on health insurance coverage might show that insured people are healthier. Saying "insurance coverage is associated with better health" is accurate. Saying "insurance coverage improves health" implies causation that the regression alone does not establish.

This distinction is not pedantic. Policymakers rely on research to make decisions about how to allocate scarce resources. If we claim that $X$ causes $Y$ when we have only shown association, and policymakers intervene to change $X$ expecting to change $Y$, the intervention may fail -- wasting resources and undermining trust in evidence-based policy.

### Honest limitations build credibility

Some students worry that acknowledging these limitations makes regression seem weak or useless. The opposite is true. Researchers who honestly acknowledge what their evidence can and cannot show build credibility. Overstating findings -- claiming causation from correlational evidence -- invites legitimate criticism and makes all quantitative policy analysis seem unreliable.

The most influential policy research combines high-quality descriptive regression analysis with honest interpretation. Patterns of association revealed by regression motivate causal questions: *if* this relationship is causal, the policy implications would be important. Establishing whether the relationship is causal then requires additional evidence -- experimental manipulations, natural experiments, careful longitudinal analysis or triangulation across multiple studies using different methods.

Regression analysis is a powerful tool for understanding policy-relevant relationships. But it is a tool, not a magic wand. Used carefully, with honest interpretation and appropriate humility about its limits, regression provides essential evidence for policy decisions. Used carelessly, with causal claims that exceed what the data can support, regression misleads {cite:p}`angrist2009mostly`.

