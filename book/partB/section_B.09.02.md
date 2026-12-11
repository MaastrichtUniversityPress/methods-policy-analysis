# Visualizing and quantifying relationships

After establishing that we need methods beyond simple group comparisons, we turn to the practical question: how do we actually see and measure relationships between variables? This section introduces scatter plots as our primary visual tool and the least squares principle as our quantitative method.

## Scatter plots: seeing patterns

Before we apply any mathematical formulas or statistical tests, we need to look at our data. **Scatter plots** are the essential tool for visualizing relationships between two continuous variables. Each point on a scatter plot represents a single observation -- one person, one household, one country, or whatever our unit of analysis happens to be.

Reading scatter plots is straightforward. The independent variable ($X$) appears on the horizontal axis, and the dependent variable ($Y$) on the vertical axis. If we want to examine whether household income affects children's school attendance, we place income on the horizontal axis and school attendance on the vertical axis. Each dot represents one household, positioned according to its income and attendance values.

What makes scatter plots valuable is their ability to reveal patterns that summary statistics might hide. When we look at a scatter plot, we can immediately identify several key features of the relationship between our variables.

==PLACEHOLDER: FIGURE B.9.2.1 Scatter plot, positive linear relationship==
Description: LSMS Nigeria, scatter plot showing household expenditure per capita (horizontal axis, in local currency units) versus years of education of household head (vertical axis) using LSMS Nigeria data. Points should show a clear upward pattern from bottom-left to top-right, indicating positive association. Approximately 1,200-1,500 observations. Include axis labels with units.

The first pattern is a **positive relationship**. As the independent variable increases, the dependent variable tends to increase as well. The scatter plot above illustrates this with data from Nigeria, where households with better-educated household heads tend to have higher per capita expenditure. The points generally move upward as we move from left to right across the plot.

==PLACEHOLDER: FIGURE B.9.2.2 Scatter plot, negative linear relationship==
Description: LSMS Tanzania, scatter plot showing household size (horizontal axis, number of members) versus per capita food expenditure (vertical axis, in local currency units) using LSMS Tanzania data. Points should show a clear downward pattern from top-left to bottom-right, indicating negative association. Approximately 1,000-1,200 observations. Include axis labels with units. 

Conversely, a **negative relationship** means that as one variable increases, the other tends to decrease. The Tanzania example above shows how larger households typically have lower per capita food expenditure -- resources must be shared among more people. The points generally move downward as we progress from left to right.

==PLACEHOLDER: FIGURE B.9.2.3 Scatter plot, no clear relationship==
Description: LSMS Ethiopia, scatter plot showing month of birth (horizontal axis, 1-12) versus height-for-age z-score for children under 5 (vertical axis) using LSMS Ethiopia data. Points should appear randomly scattered with no discernible pattern. Approximately 800-1,000 observations. Include axis labels with units.

Not all scatter plots reveal clear patterns. Sometimes the points appear randomly scattered, with no systematic tendency to move up or down as the independent variable changes. The example from Ethiopia shows this for birth month and child nutrition -- there is **no meaningful relationship** between these variables. This is valuable information in itself: it tells us that some factor we might have suspected was important actually shows no association with our outcome.

==PLACEHOLDER: FIGURE B.9.2.4 Scatter plot, curved, non-linear relationship==
Description: LSMS Malawi, scatter plot showing age of household head (horizontal axis, 20-80 years) versus total household agricultural output value (vertical axis, in local currency units) using LSMS Malawi data. Points should show an inverted U-shape: rising from age 20 to approximately age 45-50, then declining. Approximately 900-1,100 observations. Include axis labels with units. 

Relationships are not always straight lines. The Malawi agricultural data reveals a **non-linear relationship** where productivity initially rises with the age and experience of the household head, peaks somewhere in middle age, then declines as heads grow older and perhaps less able to perform heavy farm work. The points trace a curved pattern rather than a straight line.

Beyond direction and linearity, scatter plots also reveal the **strength** of relationships. A strong relationship appears as a tight cluster of points that closely follow a clear pattern -- if you drew a line through the points, most would fall very close to that line. A weak relationship shows points that are widely dispersed, forming only a vague pattern with substantial scatter around any line you might draw.

==PLACEHOLDER: FIGURE B.9.2.5 Scatter plot, strong positive relationship==
Description: LSMS Uganda, scatter plot showing adult household members' years of education (horizontal axis) versus ownership of durable goods index (vertical axis, 0-10 scale) using LSMS Uganda data. Points should cluster tightly around an upward-sloping pattern. Approximately 1,000-1,300 observations. Include axis labels with units.

The Uganda example shows a strong positive relationship where education and asset ownership are closely linked. While individual points deviate from the pattern, the overall trend is unmistakable.

==PLACEHOLDER: FIGURE B.9.2.6 Scatter plot, weak positive relationship==
Description: LSMS Niger, scatter plot showing distance to nearest health facility (horizontal axis, in kilometers) versus household health expenditure (vertical axis, in local currency units) using LSMS Niger data. Points should show considerable scatter with only a weak upward tendency. Approximately 800-1,000 observations. Include axis labels with units.

By contrast, the Niger health data shows only a weak relationship. While there may be a slight tendency for health expenditure to vary with distance to facilities, the points are widely dispersed. Many other factors clearly influence health spending beyond facility proximity.

These visual patterns prepare us for the quantitative analysis to come. They help us anticipate what regression analysis might find, check whether our assumptions about linearity are reasonable, and identify observations that deviate substantially from the general pattern. Always examine a scatter plot before estimating a regression model. If your scatter plot shows no relationship, a regression analysis will simply confirm this with numbers. If it shows a curved relationship, a straight-line regression may be inappropriate.

## The question: where should the line go?

When we see a pattern in a scatter plot that suggests a linear relationship, a natural question emerges: can we draw a line that captures this relationship? And if we can draw many possible lines through the points, which one is "best"?

Consider the Nepal data on child marriage and education that we introduced in section 1. The scatter plot clearly shows a positive relationship -- women who married later tend to have more years of education. But imagine we asked five researchers to draw a line by hand through these points. Each would likely draw a slightly different line.

==PLACEHOLDER: FIGURE B.9.2.7 Scatter plot, Multiple possible lines==
Description: MICS Nepal, scatter plot showing age at first marriage (horizontal axis, 10-30 years) versus years of education (vertical axis, 0-15 years) using MICS Nepal data. Overlay 3-4 different straight lines of varying slopes and intercepts, all attempting to fit the data but with different positioning. Points should show clear positive relationship. Approximately 7,987 observations (or a random sample if too dense). Include axis labels with units.

Some lines might be steeper, suggesting a stronger relationship between marriage age and education. Others might be flatter. Some might run through the densest cluster of points in the middle, while others might tilt to pass closer to points at the extremes. Which researcher is correct?

The problem is one of **summarization**. We have nearly eight thousand observations in the Nepal data. We cannot present all eight thousand points every time we want to communicate the relationship between marriage age and education. We need a simple summary that captures the general pattern while acknowledging that individual observations deviate from it.

A straight line provides exactly this kind of summary. It is defined by just two numbers -- an intercept and a slope -- yet it can describe the central tendency of a relationship involving thousands of data points. But we need a clear criterion for choosing among all possible lines. Drawing by eye is subjective and irreproducible. Different analysts would reach different conclusions from the same data.

Our intuition suggests that the "best" line should be close to as many points as possible. If we draw a line that passes far from most observations, it poorly represents the data. The line should minimize the overall distance between itself and the actual data points.

But how do we measure "overall distance"? We could look at each point and calculate how far it lies from the line -- this distance is the **error** or **residual** for that observation. Then we could sum all these errors to get a measure of total distance. Yet this creates a problem: some points will lie above the line (positive errors) and others below it (negative errors). If we simply add the errors, positive and negative values will cancel out. A line that passes above half the points and below the other half could produce a sum of zero even if it lies far from every single observation.

The solution to this cancellation problem will lead us directly to the **least squares principle**, which provides a precise, mathematical definition of the "best" line. Before we get to the mathematics, though, try a mental exercise. If you were creating a rule for choosing the best line, how would you prevent positive and negative errors from canceling? How would you ensure that large errors are penalized more heavily than small ones? These intuitions motivate the approach we develop next.

## The least squares principle

The **ordinary least squares (OLS)** principle provides our answer to the question of which line is best. It rests on a simple mathematical insight: if we square each error before summing them, we solve both problems identified above. Squaring eliminates the cancellation issue because squared numbers are always positive -- it does not matter whether a point lies above or below the line. Squaring also automatically penalizes large errors more heavily than small ones. An observation that lies 10 units from the line contributes 100 to the sum of squared errors, while one that lies 5 units away contributes only 25. The line that minimizes this sum of squared errors is our OLS regression line.

:::{figure} /_static/figures/B.09.02.8.png
---
align: center
---
:::

Let us formalize this intuition. For any given observation $i$, we have:
- $y_i$: the actual observed value of the dependent variable
- $\hat{y}_i$: the predicted value based on the regression line
- $\varepsilon_i = y_i - \hat{y}_i$: the **residual** or error for this observation

The residual is simply the vertical distance from the observed point to the regression line. We measure vertical distance because we are predicting $Y$ from $X$, not the other way around. If the point lies above the line, the residual is positive; if below, it is negative.

The **sum of squared errors (SSE)** is:

$$\text{SSE} = \sum_{i=1}^{n} \varepsilon_i^2 = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$

The OLS regression line is the line that makes this sum as small as possible. Every other line we could draw through the scatter plot would produce a larger SSE. In this precise sense, the OLS line is "best" -- it minimizes the total squared distance between the line and the observed data.

Why do we square the errors rather than taking absolute values? Several reasons support this choice. First, squared errors have convenient mathematical properties that make it possible to derive formulas for the slope and intercept using calculus. When we differentiate the SSE with respect to the slope and intercept and set these derivatives equal to zero, we obtain equations that can be solved analytically. Second, squaring penalizes outliers more heavily than absolute values would -- this can be advantageous when we want our line to be responsive to large deviations. Third, the squared error criterion connects naturally to variance, which is also based on squared deviations, creating conceptual links to other statistical methods {cite:p}`smith2015essential`.

The minimization itself relies on calculus. We treat the SSE as a function of the slope and intercept, then find the values that minimize this function. The mathematical details involve partial derivatives and systems of equations. For readers interested in the derivation, we provide it in the technical appendix to this chapter. For our purposes here, what matters is understanding what OLS does -- it systematically searches for the line that makes the sum of squared vertical distances as small as possible -- and trusting that software like STATA implements this minimization correctly.

One important clarification: we measure residuals as **vertical** distances from points to the line, not perpendicular distances. This choice reflects the asymmetry in regression analysis. We treat $Y$ as the variable we are trying to predict or explain, and $X$ as the predictor or explanatory variable. If we wanted to predict $X$ from $Y$ instead, we would measure horizontal distances and would generally get a different line. This asymmetry is fundamental: regression of $Y$ on $X$ is not the same as regression of $X$ on $Y$.

The beauty of the least squares principle is that it transforms a subjective problem -- "where should the line go?" -- into an objective calculation. Two analysts working with the same data will always obtain exactly the same OLS line, because the mathematical criterion is precise. The line may not pass through the most points, or through the densest cluster, or through any observation at all. But it minimizes the sum of squared errors, and that criterion uniquely determines the solution.

## What we get: the regression line

The result of applying the least squares principle is a specific line defined by two numbers: the **intercept** and the **slope**. These are the key outputs of any regression analysis.

The **regression equation** takes the form:

$$\hat{y} = b_0 + b_1 x$$

where:
- $\hat{y}$ (read as "y-hat") is the **predicted value** of the dependent variable
- $b_0$ is the **intercept** (also called the constant)
- $b_1$ is the **slope** (also called the coefficient on $X$)
- $x$ is the value of the independent variable

The notation with the "hat" ($\hat{y}$) signals that we are dealing with predicted values, not the actual observed values of $Y$. For any given value of $X$, the equation tells us what value of $Y$ we would predict based on the linear relationship.

:::{figure} /_static/figures/B.09.02.9.png
---
align: center
---
:::

The **intercept** ($b_0$) tells us the predicted value of $Y$ when $X$ equals zero. Geometrically, it is where the line crosses the vertical axis. In the Nepal education example, the intercept represents the predicted years of education for a woman who married at age zero -- which is obviously impossible and therefore not meaningful substantively. We will return to the interpretation of intercepts in the next section, as they often require care.

The **slope** ($b_1$) is more interesting for most policy questions. It tells us how much $Y$ is expected to change when $X$ increases by one unit. If the slope is positive, $Y$ tends to increase as $X$ increases; if negative, $Y$ decreases as $X$ increases. The magnitude of the slope indicates the strength of the relationship in the units of our variables.

Geometrically, the slope is "rise over run." If we move one unit to the right along the X-axis (the run), the slope tells us how many units we move up or down along the Y-axis (the rise). A slope of 0.25, as in the Nepal example, means that for every additional year of age at marriage (one unit of $X$), we predict an additional 0.25 years of education (the rise in $Y$). A slope of zero would indicate a horizontal line -- no relationship between $X$ and $Y$. A negative slope would indicate a downward-tilting line.

The OLS formulas for calculating the slope and intercept involve sums of the data values, but we will rarely calculate them by hand. STATA and other statistical software compute them instantly. The formulas are:

$$b_1 = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n}(x_i - \bar{x})^2}$$

$$b_0 = \bar{y} - b_1 \bar{x}$$

Notice that the slope depends on the covariance between $X$ and $Y$ (the numerator) relative to the variance of $X$ (the denominator). The intercept is chosen so that the line passes through the point ($\bar{x}$, $\bar{y}$) -- the means of $X$ and $Y$. This ensures that, on average, the regression line predicts the actual mean of $Y$ when $X$ is at its mean {cite:p}`smith2015essential`.

Together, these two numbers -- $b_0$ and $b_1$ -- completely define our regression line. They summarize the linear relationship between $X$ and $Y$ in our sample. Every observation's predicted value can be calculated by plugging its $X$ value into the equation. The residuals show how far each observation deviates from this linear pattern. And as we will see in later sections, we can use these estimates to make inferences about the relationship in the broader population from which our sample was drawn.

The transition from scatter plot to equation is crucial. The scatter plot helps us see the pattern and check our assumptions. The regression equation gives us precise numbers we can interpret, test statistically, and use for prediction. Both are essential. Never run a regression without first looking at the scatter plot. Never present a scatter plot without quantifying the relationship you claim to see. Together, visualization and quantification provide a complete picture of the relationship between our variables.

