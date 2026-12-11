# Visualizing relationships

When policy researchers want to understand how two variables are related, scatter plots are the visualization of choice. Does household income increase with education? Do agricultural yields improve with farm size? Is there a relationship between government spending and service delivery outcomes? These questions all involve examining how two continuous variables move together -- and scatter plots make these relationships visible.

## Scatter plots: seeing associations

A **scatter plot** displays the relationship between two continuous variables by plotting each observation as a point, with one variable determining the horizontal position and the other determining the vertical position. The resulting pattern of points reveals whether and how the variables are associated.

### When to use scatter plots

Scatter plots are appropriate when you want to:
- Examine the relationship between two continuous variables
- Identify whether higher values of one variable tend to occur with higher (or lower) values of another
- Detect patterns that suggest how variables might be related
- Identify observations that deviate from the general pattern

Unlike the visualizations we have examined so far -- histograms showing single variable distributions, box plots comparing groups -- scatter plots require *paired* data. Each observation must have values for both variables, and those values must correspond to the same unit (the same household, the same district, the same time period).

### Creating scatter plots in STATA

The basic command for creating a scatter plot in STATA is straightforward:

```stata
scatter yvar xvar
```

The first variable listed (`yvar`) is plotted on the vertical axis (Y-axis), and the second variable (`xvar`) is plotted on the horizontal axis (X-axis). STATA will create a point for each observation at the coordinates defined by its values on these two variables.

**Convention for axis assignment**: By convention, we place the *outcome* or *response variable* on the Y-axis and the *explanatory* or *predictor variable* on the X-axis. This reflects our research question: we are often asking "How does $Y$ change as $X$ changes?" For example, if we are examining how household food expenditure changes with total consumption, we would plot food expenditure on the Y-axis and total consumption on the X-axis.

Here is a simple example using LSMS data from Nigeria, examining the relationship between total household consumption and food expenditure:

```stata
// Basic scatter plot
scatter food_exp total_cons
```

[**PLACEHOLDER: Scatter plot showing relationship between total household consumption (X-axis) and food expenditure (Y-axis) using Nigeria LSMS data. Points show positive relationship with moderate scatter.**]

The plot immediately reveals a pattern: households with higher total consumption tend to spend more on food, though the relationship is not perfectly tight.

### Customizing scatter plots

For datasets with many observations, the default marker size can make scatter plots difficult to read, with points overlapping and obscuring the pattern. STATA provides several options for improving readability:

```stata
// Scatter plot with smaller markers
scatter food_exp total_cons, msize(small)

// Even smaller markers for very large datasets
scatter food_exp total_cons, msize(tiny)
```

STATA offers twelve different marker sizes, from `minuscule` to `huge`. For most policy datasets with hundreds or thousands of observations, `small` or `tiny` works well.

As with other graph types, you should add clear titles and labels to make your scatter plot self-explanatory:

```stata
// Professional scatter plot with labels
scatter food_exp total_cons, ///
  msize(small) ///
  title("Household food expenditure and total consumption") ///
  xtitle("Total household consumption (Naira per year)") ///
  ytitle("Food expenditure (Naira per year)") ///
  note("Source: Nigeria LSMS 2018-19, n=4'976 households")
```

[**PLACEHOLDER: Same scatter plot as above but with professional labels, title, and source note. Markers are smaller (msize small) for better readability.**]

The line continuation symbol (`///`) allows you to break long commands across multiple lines in your do-file, making your code more readable -- a practice we introduced in Section B.4.7.

### Policy applications of scatter plots

Scatter plots are widely used in policy research to examine relationships such as:
- **Development economics**: Household income versus expenditure on education or health
- **Agricultural policy**: Farm size versus crop yields; fertilizer use versus production
- **Education policy**: Class size versus student performance; teacher experience versus learning outcomes
- **Health policy**: Healthcare facility density versus health outcomes; vaccination coverage versus disease incidence
- **Urban planning**: Population density versus infrastructure quality; distance to services versus utilization

In each case, the scatter plot helps researchers see whether the hypothesized relationship exists in the data, how strong it is, and whether there are unusual cases that deserve further investigation.

## Interpreting scatter plots

Reading a scatter plot effectively requires systematic attention to four key features: direction, form, strength, and outliers. Together, these elements describe the relationship between the two variables.

### A framework for interpretation

When examining any scatter plot, describe what you observe using this framework:

1. **Direction**: Is the association positive, negative, or absent?
2. **Form**: Does the pattern appear linear (straight line) or nonlinear (curved)?
3. **Strength**: How closely do the points cluster around the pattern?
4. **Outliers**: Are there observations that deviate substantially from the overall pattern?

Let us examine each element in detail.

### Direction of association

The **direction** of an association describes how the two variables move together.

**Positive association**: Higher values of $X$ tend to occur with higher values of $Y$. Visually, the cloud of points slopes upward from left to right. For example, household consumption and food expenditure typically show positive association -- wealthier households spend more on food.

**Negative association**: Higher values of $X$ tend to occur with lower values of $Y$. The cloud of points slopes downward from left to right. For example, food share of budget (the proportion of total expenditure spent on food) often shows negative association with total consumption -- wealthier households spend a *smaller proportion* of their budget on food, even though the absolute amount may be higher.

**No association**: There is no systematic relationship between $X$ and $Y$. The points form a random cloud with no clear upward or downward trend. For example, the age of the household head and the share of budget spent on education might show no clear pattern.

[**PLACEHOLDER: Three scatter plots arranged horizontally showing (1) strong positive linear association, (2) negative association, (3) no association (random cloud). Each plot should use different LSMS variables from Tanzania or Malawi to show policy-relevant examples.**]

### Form of association

The **form** describes the shape of the relationship.

**Linear association**: The points cluster around a straight line. Linear relationships are the simplest to describe and analyze, and they form the foundation for linear regression analysis.

**Nonlinear association**: The points cluster around a curved pattern rather than a straight line. Nonlinear relationships are common in policy contexts. Examples include:
- Diminishing returns: Returns to education may increase rapidly at low levels but level off at higher levels
- Threshold effects: Health outcomes may improve little until healthcare spending reaches a critical level, then improve rapidly
- U-shaped relationships: Some outcomes may worsen and then improve (or improve and then worsen) as a variable increases

[**PLACEHOLDER: Scatter plot showing nonlinear relationship with diminishing returns pattern. Example: Years of education (X-axis) versus monthly earnings (Y-axis) using Nigeria LSMS data, showing steep increases at low education levels that flatten at higher levels.**]

When you observe a nonlinear pattern, linear regression may not be the most appropriate analytical approach. You may need transformations (such as logarithms) or more flexible modeling strategies.

### Strength of association

The **strength** of an association describes how closely the points cluster around the underlying pattern (whether linear or nonlinear).

**Strong association**: The points cluster tightly around a line or curve. You can predict $Y$ from $X$ with relatively high accuracy. For example, total household consumption and total expenditure typically show strong positive association -- they measure related concepts and track closely together.

**Moderate association**: There is a clear pattern, but points are more scattered around it. Prediction is less precise, though the general relationship is apparent.

**Weak association**: The points are widely scattered, and while there may be a slight trend, it is not pronounced. Prediction from $X$ to $Y$ would be highly imprecise.

Strength is independent of direction: you can have a strong negative association or a weak positive association. And strength does not imply importance -- even a weak association may be substantively significant for policy if the relationship is causal.

[**PLACEHOLDER: Two scatter plots side by side showing (1) strong positive association with tight clustering, (2) weak positive association with much more scatter. Both should show upward slope but different degrees of scatter. Use LSMS data from Malawi.**]

### Outliers and influential observations

**Outliers** are observations that lie far from the general pattern of the scatter plot. They deserve special attention because they may:
- Represent data entry errors or measurement problems that require correction
- Identify unusual cases that do not follow the typical pattern, which may be substantively interesting
- Have disproportionate influence on statistical analyses (particularly regression)

When you spot outliers in a scatter plot, investigate them. Do not automatically exclude them, but understand what makes them unusual. Sometimes the most interesting policy insights come from understanding why certain cases deviate from the norm.

### A detailed example: household consumption and expenditure patterns

Consider a scatter plot examining the relationship between total household consumption and expenditure on education using LSMS data from Tanzania:

[**PLACEHOLDER: Scatter plot with total annual household consumption (X-axis, Tanzanian Shillings) versus annual education expenditure (Y-axis, Tanzanian Shillings). Data from Tanzania LSMS. Plot should show positive association with moderate scatter, a few outliers with very high education spending, and hint of nonlinearity at higher consumption levels.**]

Using our framework, we would interpret this plot as follows:

**Direction**: Positive association. Households with higher total consumption tend to spend more on education. This makes sense -- education is a normal good that households purchase more of as they become wealthier.

**Form**: Broadly linear with possible nonlinearity at higher consumption levels. The relationship appears roughly straight across most of the range, though there may be steeper increases in education spending at higher consumption levels (wealthier households may send children to better schools or tertiary education).

**Strength**: Moderate association. There is a clear upward trend, but substantial variation around it. Two households with similar total consumption levels may spend quite differently on education, reflecting differences in household priorities, number of school-age children, or access to educational opportunities.

**Outliers**: Several households show unusually high education expenditure relative to their consumption levels -- these appear in the upper-left portion of the plot. Investigation might reveal that these are households with children in expensive boarding schools or university, representing a temporary financial strain that elevates education spending above what their permanent income would suggest.

**Policy implications**: The positive association confirms that education spending increases with household resources. However, the moderate strength suggests that total consumption alone does not determine education investment -- other factors matter. The outliers might represent households making sacrificial investments in education, which could be relevant for understanding demand for educational subsidies or student loans.

### Understanding what scatter plots do not show

While scatter plots are powerful tools for visualizing relationships, it is critical to understand their limitations:

:::{warning}
**Correlation does not imply causation**

A scatter plot shows *association* -- whether and how two variables move together. It does not, and cannot, demonstrate that one variable causes changes in the other.

If we observe that districts with more health clinics have lower child mortality, there are multiple possible explanations:
- Health clinics reduce mortality (causal effect from clinics to outcomes)
- Districts with healthier populations demand more clinics (reverse causation)
- Wealthier districts have both more clinics and better health for other reasons (confounding)

The scatter plot alone cannot distinguish among these explanations. Establishing causation requires additional evidence: experimental or quasi-experimental research designs, temporal ordering, theoretical reasoning, and ruling out alternative explanations.

When describing scatter plots, use language that reflects association, not causation: "Districts with more clinics tend to have lower mortality" rather than "More clinics reduce mortality."
:::

### Connecting to statistical analysis

Scatter plots provide visual foundation for quantitative analysis of relationships between variables. When you observe a linear pattern in a scatter plot, it suggests that linear regression -- a statistical method for modeling the relationship between variables -- may be appropriate. We will explore regression in detail in Chapter B.7.

For now, the key insight is that visualization and statistical analysis work together. Scatter plots help you:
- Identify whether a relationship exists before fitting statistical models
- Assess whether a linear model is appropriate or whether the relationship is nonlinear
- Detect outliers that may require special attention in statistical analysis
- Understand the strength of a relationship, which will be quantified by correlation coefficients or regression R-squared values

Always create scatter plots before running regressions. The visual understanding you gain will make the statistical results more interpretable and help you avoid applying inappropriate models to your data.

