# Descriptive statistics

Visualization shows us the data; descriptive statistics quantify what we see. These numerical summaries answer fundamental questions: What's typical? How spread out are the values? How are variables related? Descriptive statistics are essential both for understanding data ourselves and for communicating findings to others. In policy contexts, these summaries often become the headline -- "median income rose 3%," "unemployment rate fell to 5.2%," "correlation between education and earnings is 0.65." Understanding what these numbers mean and how to calculate them correctly is fundamental to evidence-based policy work.

## Measures of central tendency

When we have a dataset with many observations, one of the first questions we ask is: what's a typical value? Measures of central tendency provide different answers to this question, each with its own advantages and appropriate uses.

### Mean (arithmetic average)

The **mean** is the arithmetic average -- the sum of all values divided by the count of observations. The formula is straightforward:

$$\bar{x} = \frac{\sum_{i=1}^{n} x_i}{n}$$

where $\bar{x}$ is the sample mean, $x_i$ represents each individual observation, and $n$ is the number of observations.

**Advantages**: The mean uses all data points -- every value contributes to the calculation. It's familiar to everyone and has useful mathematical properties that make it the foundation for many statistical techniques we'll encounter in later chapters.

**Disadvantages**: The mean is sensitive to outliers. Extreme values pull the mean in their direction, sometimes creating a misleading picture of what's "typical."

Consider an example from {cite:t}`smith2015essential`: Colorado administered a test to four teachers. One teacher scored 20, while the other three averaged 83. The reported mean was 67. This mean (67) seriously misrepresented typical performance, which was actually 83 for most teachers. The single low score of 20 pulled the mean down dramatically.

In another case documented by {cite:t}`smith2015essential`, a congressional wealth report mistakenly listed one member's wealth as \$200 million instead of \$2 million -- an error of two zeros. This single data entry error raised the average wealth of all members by approximately 50%, misleading the nation about congressional wealth. This example demonstrates how a single outlier can profoundly affect the mean.

**When to use the mean**:
- When the distribution is symmetric (not skewed)
- When you need to know total amounts (for example, average farm production for calculating national food supply)
- When it's the reporting convention in your field
- When extreme values are meaningful and should influence the summary

**Example calculation**: Consider household income data from five families in a neighborhood: \$20'000, \$25'000, \$30'000, \$35'000, \$40'000.
- Sum: \$150'000
- Count ($n$): 5
- Mean: \$150'000 / 5 = \$30'000

```stata
* Calculate mean income
summarize income
* Output shows: mean, standard deviation, min, max, number of observations
```

### Median

The **median** is the middle value when data are ordered from lowest to highest -- the 50th percentile. Half of the observations fall below the median, and half fall above it.

**Calculation**:
- For an odd number of observations: The median is the middle value
- For an even number of observations: The median is the average of the two middle values

**Advantages**: The median is robust to outliers -- extreme values don't affect it. The median often better represents "typical" for skewed distributions. It's also intuitive: exactly half of observations are below this value, half above.

**Disadvantages**: The median ignores most of the data -- only the position matters, not the actual values. It also doesn't have some mathematical properties that the mean has, which matters for more advanced statistical techniques.

{cite:t}`smith2015essential` provides a striking example: in 2013, median household income in the United States was \$52'000, while mean household income was \$72'000. The gap of \$20'000 reflects inequality -- a relatively small number of very wealthy households pull the mean up substantially. The median of \$52'000 better represents the typical household's experience.

**When to use the median**:
- When the distribution is skewed (has a long tail)
- When outliers are present
- When you want to describe typical experience rather than total amounts
- When you need a robust estimate that won't be distorted by extreme values

**Example calculation**: Consider household income data from five families: \$20'000, \$25'000, \$30'000, \$35'000, \$140'000.
- Ordered data: \$20'000, \$25'000, \$30'000, \$35'000, \$140'000
- Middle position: 3rd value (for $n=5$, median is position 3)
- Median: \$30'000
- Note: The mean would be \$50'000, pulled upward by the \$140'000 outlier

```stata
* Calculate median income
summarize income, detail
* The detail option shows percentiles including median (P50)
```

### Trimmed mean

The **trimmed mean** offers a compromise between the mean and median. To calculate a trimmed mean, we discard a specified percentage of observations from each extreme and then calculate the mean of the middle observations. A common choice is the 10% trimmed mean: drop the lowest 10% and highest 10%, then average the remaining 80%.

**Advantage**: The trimmed mean combines the efficiency of the mean (using most of the data) with some of the robustness of the median (protecting against extreme values).

{cite:t}`smith2015essential` uses the example of figure skating judges. Consider scores: 4.5, 4.8, 5.0, 5.1, 5.2, 5.3, 5.3, 9.5, 9.8. The regular mean is 6.05, distorted by what appear to be biased judges giving 9.5 and 9.8. If we drop the highest and lowest scores, we have: 4.8, 5.0, 5.1, 5.2, 5.3, 5.3, with a trimmed mean of 5.12 -- much more representative of the typical judge's assessment.

**When to use**: When some outliers are expected but you want to use more data than just the median. Trimmed means are less common in policy research but can be useful when you suspect measurement errors at the extremes.

### Mode

The **mode** is simply the most frequent value in a dataset.

**Limitation**: The mode may not be unique -- a dataset can have multiple modes (bimodal or multimodal distributions).

**Best use**: The mode is most useful for categorical data. For example, if we survey people about their primary occupation and find that "farmer" appears most frequently, that's the mode. We cannot calculate the mean occupation (what would "average occupation" mean for a nominal variable?), but we can identify the most common category.

**For continuous data**: The mode is less useful because there may be no repeated values. To find a mode for continuous data, we typically need to group observations into bins first.

## Choosing between mean and median

{cite:t}`smith2015essential` points out a useful diagnostic: when the mean is greater than the median, this suggests positive skew (a right-skewed distribution with a long tail toward high values).

Consider student study time with a mean of 110 minutes and median of 90 minutes. The fact that $\text{mean} > \text{median}$ tells us that some students study much more than typical, creating a long right tail that pulls the mean upward.

:::{container} placeholder
**Illustration** showing mean vs. median in symmetric and skewed distributions.
:::

**Decision guide**:

| When to use **mean** | When to use **median** |
|----------------------|------------------------|
| Distribution is symmetric | Distribution is skewed |
| No extreme outliers present | Outliers are present |
| Need totals or sums | Describing typical experience |
| Following reporting convention | Need robust estimate |

**Policy context matters**: The choice between "average" measures has different policy implications. Mean income is relevant for tax revenue calculations because the sum matters -- we need to know total income to estimate tax receipts. Median income is relevant for describing typical household experience -- it tells us what the middle household earns, which is often more meaningful for understanding living standards.

**Best practice**: Report both measures when space allows. When you can only report one, explain which measure you're using and why. The choice isn't just technical -- it affects policy narrative. "Average income increased" could mean the median improved (typical households are better off) or could mean just top earners gained more while the median stayed flat (only the mean was pulled upward). Understanding this distinction is essential for honest policy communication.

## Measures of spread (dispersion)

Central tendency alone gives an incomplete picture. Two groups could have identical means but very different spreads. Measures of dispersion tell us: how spread out are the values? How much variation exists?

Spread matters for policy because it indicates inequality, variability, heterogeneity, risk, and consistency -- all important for policy design and evaluation.

### Percentiles and quartiles

A **percentile** is a value below which a given percentage of observations fall. Some key percentiles divide the distribution into quarters:

- **P25 (Q1, first quartile)**: 25% of observations fall below this value, 75% above
- **P50 (Q2, median)**: 50% fall below, 50% above
- **P75 (Q3, third quartile)**: 75% fall below, 25% above

Example: In a study of student study time, if $P_{25} = 60$ minutes and $P_{75} = 150$ minutes, this means:
- 25% of students study less than 60 minutes
- 75% of students study less than 150 minutes (equivalently, 25% study more than 150 minutes)

**Policy use**: Percentiles help describe how an outcome is distributed across a population. For instance, "25% of schools have student-teacher ratios above 30:1" describes the 75th percentile. Or: "the bottom quartile of the income distribution receives only 5% of total income" uses quartiles to describe inequality.

```stata
* Display percentiles including quartiles
summarize income, detail
* Output shows P1, P5, P10, P25, P50, P75, P90, P95, P99
```

### Interquartile range (IQR)

The **interquartile range** (IQR) is the difference between the third and first quartiles:

$$IQR = Q3 - Q1$$

The IQR represents the range of the middle 50% of the data.

**Example**: If study time has $Q_3 = 150$ minutes and $Q_1 = 60$ minutes, then $\text{IQR} = 150 - 60 = 90$ minutes. The middle half of students' study times span a 90-minute range.

**Advantages**:
- Robust to outliers (ignores the top and bottom 25%)
- Easy to interpret (the range of the middle half)
- Used in box plots to identify outliers

**Policy use**: The IQR describes inequality or dispersion while ignoring extremes. For example: "middle 50% of household incomes range from \$30'000 to \$55'000" gives a sense of typical variation without being distorted by billionaires or those with zero income.

### Variance

**Variance** measures the average squared deviation from the mean. The formula is:

$$\sigma^2 = \frac{\sum_{i=1}^{n} (x_i - \bar{x})^2}{n}$$

**Calculation steps**:
1. Calculate the mean
2. For each observation, calculate $(x_i - \bar{x})^2$ (the squared deviation from the mean)
3. Average these squared deviations

**Concept**: Variance quantifies how far observations typically are from the mean. Larger variance means more spread; smaller variance means observations cluster tightly around the mean.

**Problem**: The units are squared. If we're measuring income in dollars, variance is in dollars-squared, which is difficult to interpret intuitively.

**When to use**: Variance is useful for theoretical work and for comparing dispersion across groups, but for interpretation we typically use standard deviation instead.

**Why do we square the deviations?** Two reasons:
1. Positive and negative deviations would cancel out if we didn't square them (observations above the mean and below the mean would sum to zero)
2. Squaring has convenient mathematical properties that make variance central to statistical theory

**Example**: Study time variance = 3'364 minutes². This is hard to interpret directly, but the variance is useful for calculations that we'll use in later statistical procedures.

```stata
* Variance is not shown by default in summarize output
summarize income
* To display variance after running summarize:
display r(Var)
```

### Standard deviation (SD)

The **standard deviation** is simply the square root of the variance:

$$\sigma = \sqrt{\text{variance}}$$

**Concept**: Standard deviation measures average deviation from the mean, in the original units. It answers the question: on average, how far are observations from the mean?

**Example**: If study time has a standard deviation of 58 minutes, this means that on average, students' study times deviate from the mean by about 58 minutes.

**Interpretation for normal distributions**: When data follow a normal (bell-shaped) distribution:
- Approximately 68% of observations fall within 1 standard deviation of the mean
- Approximately 95% fall within 2 standard deviations
- Approximately 99.7% fall within 3 standard deviations

**Advantages**:
- Same units as the original data (interpretable!)
- Standard measure of dispersion used across fields
- Foundation for many statistical techniques

**Properties** {cite:p}`smith2015essential`:
1. **Same units as data**: If income is in dollars, SD is in dollars
2. **Scales with data**: If all values double, SD doubles (variance quadruples)
3. **Sensitive to outliers**: Like the mean, extreme values affect SD substantially
4. **More sensitive than IQR**: SD responds more to changes in dispersion than IQR does

**Policy uses**:
- Measuring inequality: higher SD indicates more inequality
- Assessing variability: higher SD means less consistent or predictable outcomes
- Quality control: low SD indicates consistent outcomes across units

**Why not use absolute deviation** (sum of $|x_i - \bar{x}|$)? This seems simpler -- no squaring required. However, absolute deviations are mathematically harder to work with. Standard deviation is central to statistical theory, which is why we use it despite the extra step of squaring and square-rooting.

```stata
* Calculate standard deviation
summarize income
* SD is shown in the output as "Std. dev."
```

**Example calculation**: Consider income data: \$20'000, \$25'000, \$30'000, \$35'000, \$40'000
- Mean: \$30'000
- Deviations: -\$10'000, -\$5'000, \$0, \$5'000, \$10'000
- Squared deviations: 100'000'000, 25'000'000, 0, 25'000'000, 100'000'000
- Variance: 250'000'000 / 5 = 50'000'000
- Standard deviation: $\sqrt{50\text{'}000\text{'}000} \approx \$7\text{'}071$

This tells us that household incomes in this small neighborhood typically deviate from the mean by about \$7'071.

## Boxplots and quartiles (integration)

We encountered box plots in Section 5 as visualization tools. Now we can connect them explicitly to the quartile statistics we've just learned. Box plots are visual representations of the five-number summary: minimum, first quartile (Q1), median, third quartile (Q3), and maximum.

**Box plot components**:
- The **box** spans from Q1 to Q3 (representing the IQR, the middle 50% of data)
- The **line inside the box** marks the median
- The **whiskers** extend from the box edges
- Points beyond the whiskers are marked as **outliers**

In modified box plots, whiskers extend to the most extreme values within $1.5 \times \text{IQR}$ from the box edges. Any observations more than $1.5 \times \text{IQR}$ from the box edges are shown as separate points (outliers).

{cite:t}`smith2015essential` provides two illuminating examples:

**Example 1 -- US inflation 1981-2014**: A box plot of annual inflation rates over 34 years shows:
- Box spanning roughly 1.5% to 4.1% (the IQR)
- Median around 2.8%
- 1981 appearing as an outlier with 8.9% inflation
- Visual summary of 34 years in one compact graphic

**Example 2 -- Hard drive prices 2003-2007**: Side-by-side box plots across five years show:
- Declining medians each year (center line dropping)
- Shrinking boxes (decreasing dispersion in prices)
- Shorter whiskers (decreasing range)
- The entire trend visible at a glance

**Policy application**: Box plots excel at comparing distributions across groups compactly. You could show:
- Student test scores across 20 schools (20 box plots side by side)
- Program outcomes across 5 regions (5 box plots)
- Income distributions before and after a policy intervention (2 box plots)

**Advantage over histograms**: While histograms show distribution shape in detail, box plots allow comparison of many groups in limited space. If you have 20 groups, 20 histograms would be overwhelming, but 20 box plots can be comprehended quickly.

:::{figure} /_static/figures/B.03.06.2.png
---
align: center
---
Annotated boxplot.
:::

## Measures of relationship

When we have two variables, we often want to know: are they related? If so, how strong is the relationship and in what direction?

### Covariance

**Covariance** measures whether two variables tend to move together. The formula is:

$$s_{xy} = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{n}$$

**Concept**: For each observation, we calculate how far $x$ is from its mean and how far $y$ is from its mean, multiply these deviations, then average the products.

**Interpretation**:
- **Positive covariance**: Variables tend to increase together (when one is above its mean, the other tends to be above its mean too)
- **Negative covariance**: Variables move in opposite directions (when one is above its mean, the other tends to be below)
- **Zero covariance**: No linear relationship

**Problem**: Covariance is scale-dependent. The covariance of education and income might be 5'000 or 500'000 depending on units (years vs. months of schooling, dollars vs. thousands of dollars). This makes it impossible to compare covariances across different pairs of variables or to assess whether a covariance is "large" or "small."

For this reason, we rarely report covariance directly. Instead, we standardize it to create correlation.

### Correlation

**Correlation** is standardized covariance -- we divide covariance by the product of the two standard deviations:

$$r = \frac{s_{xy}}{s_x \times s_y}$$

where $s_x$ and $s_y$ are the standard deviations of variables $x$ and $y$.

**Range**: Correlation always falls between -1 and +1.
- **+1**: Perfect positive linear relationship (all points fall exactly on an upward-sloping line)
- **-1**: Perfect negative linear relationship (all points fall exactly on a downward-sloping line)
- **0**: No linear relationship
- Values between: Strength of relationship (closer to $\pm1$ means stronger)

**Properties**:
1. **Symmetrical**: $r(x,y) = r(y,x)$ -- the correlation of $x$ with $y$ equals the correlation of $y$ with $x$
2. **Unit-free**: The same value regardless of measurement units
3. **Scale-independent**: Multiplying variables by constants doesn't change $r$
4. **Only measures linear relationships**: Correlation can be zero even with a perfect nonlinear relationship

**Interpretation guide** (rough guidelines; context matters):
- $|r| < 0.3$: Weak relationship
- $0.3 \leq |r| < 0.7$: Moderate relationship
- $|r| \geq 0.7$: Strong relationship

{cite:t}`smith2015essential` provides several policy-relevant examples:

**Okun's Law** $(r = -0.82)$: GDP growth and unemployment change show strong negative correlation. When GDP grows by 1%, unemployment typically falls by about 0.4 percentage points. This relationship helps policymakers understand the employment consequences of economic growth.

**Fed Stock Valuation Model** $(r = +0.70)$: The S&P 500 earnings-to-price ratio correlates positively with bond rates at $r = +0.70$. This relationship helps assess whether the stock market is over- or undervalued.

**S&P returns vs. cigarette consumption** $(r = 0.04)$: Essentially zero correlation, as expected -- there's no logical connection between stock market performance and cigarette consumption.

**Visual representation**: Scatter plots show correlation visually:
- Strong positive: Points cluster along an upward-sloping line
- Strong negative: Points cluster along a downward-sloping line
- Zero: Points scattered with no discernible pattern

```stata
* Calculate correlation between two variables
correlate education income

* With significance test (covered in Chapter B.6)
pwcorr education income, sig

* Visualize the relationship
scatter income education
```

:::{container} placeholder
Series of **scatter plot** showing different correlation strengths.
:::

### Critical limitation: correlation ≠ causation

This is perhaps the most important warning in all of statistics, yet it's frequently ignored.

Correlation shows association -- that two variables tend to move together. It does **not** tell us:
- Which variable (if either) causes the other
- Whether a third variable causes both
- The direction of any causal relationship

**Example**: Midterm exam scores and final exam scores typically correlate around $r \approx 0.6$. Does midterm performance cause final performance? Or do both result from common factors like aptitude, effort, and preparation? The correlation alone cannot answer this question.

In policy contexts, we constantly encounter correlations: education correlates with income, healthcare spending correlates with life expectancy, corruption correlates with poverty. But to make policy decisions, we need to know about causation -- will increasing education cause income to rise? We'll address causal inference in later chapters (B.4, B.7), but for now, remember: correlation is a useful description of association, not proof of causation.

### Non-linear relationships

Correlation measures **linear** relationships only. It can completely miss curved relationships.

**Example**: Consider $y = 10x - x^2$ (an inverted U-shape). A scatter plot would show a clear pattern -- $y$ rises with $x$ initially, reaches a peak, then falls. But the correlation coefficient might be close to zero because the relationship isn't linear.

**Lesson**: Always visualize your data with a scatter plot before calculating correlation. The correlation coefficient is a useful summary, but it's not a substitute for looking at the data.

## Growth rates and percentage changes

Policy work constantly involves changes: "unemployment increased 50%," "GDP growth is accelerating," "crime decreased by 3 percentage points." Understanding how to calculate and interpret these changes correctly is essential -- and errors are common.

### Percentages provide context

{cite:t}`smith2015essential` makes a key point: percentages provide context that absolute changes lack. Consider: the Dow Jones fell 340 points. Is this bad?
- At 18'000 (2015 levels): 340 / 18'000 = 1.9% (a mild decline)
- From 381 (1929 crash): 340 / 381 = 89% (catastrophic!)

The same absolute change has vastly different implications depending on the base. This is why we use percentages.

### Calculating percentage change correctly

The formula for percentage change is:

$$\text{Percentage change} = 100 \times \frac{\text{new value} - \text{old value}}{\text{old value}}$$

**Critical**: Divide by the **old value**, not the new value.

{cite:t}`smith2015essential` documents a striking error: Newsweek reported that Chinese executive salaries had been "reduced 300%." The article stated that salaries fell from \$60'000 to \$20'000.

**Correct calculation**: (20'000 - 60'000) / 60'000 = -40'000 / 60'000 = -0.667 = **-66.67%**

The error likely came from dividing by the new value: (60'000 - 20'000) / 20'000 = 2 = 200% (though the published figure was even worse at 300%).

**Rule**: A percentage decrease cannot exceed 100%. The maximum possible decrease is 100% -- when something goes to zero. If you calculate a decrease larger than 100%, you've made an error.

Another example from {cite:t}`smith2015essential`: A Life Alert advertisement claimed their system resulted in "3'000 to 4'000% less" crime. This is mathematically impossible -- even if crime fell to zero (complete elimination), that would only be a 100% decrease.

### Base period matters

"Orange juice prices increased 50%" -- compared to when? Last month? Last year? Ten years ago? The same percentage has very different implications depending on the time frame:
- 50% over one month suggests crisis
- 50% over ten years is moderate inflation

{cite:t}`smith2015essential` cites a revealing example: On the same day, two newspapers reported American Express earnings differently. The New York Times headline: "+16%." The Wall Street Journal headline: "-16%." Both were accurate! They used different base periods:
- New York Times: Q4 compared to Q3 (quarter-to-quarter)
- Wall Street Journal: Q4 compared to year-ago Q4 (year-over-year)

**Lesson**: Always specify the base period clearly. Different choices can create entirely different narratives from the same data.

### Small base problem

Tiny denominators create enormous, misleading percentages. {cite:t}`smith2015essential` discusses Wellfleet, Massachusetts -- the same case we saw in the chapter opening vignette. The town reported "40 murders per 100'000 residents" -- the highest rate in Massachusetts, well above Boston's 17 per 100'000.

Investigation revealed: **zero** murders in Wellfleet. One misrecorded case plus a population of only 2'491 created the dramatic rate: $(1/2\text{'}491) \times 100\text{'}000 = 40.1$ per 100'000.

Compare this to Boston's rate based on 110 actual murders in a population of 645'000. The percentage alone is meaningless with such a small base.

**Solution**: Always report absolute numbers alongside percentages. "40 per 100'000 (based on 0 actual cases in population of 2'491)" immediately reveals the problem. "17 per 100'000 (based on 110 actual cases in population of 645'000)" demonstrates a meaningful rate.

**Policy implication**: This matters for program evaluations with small samples. A headline claiming "success rate increased 100%!" might mean improvement from 1 to 2 people. Always report both the percentage **and** the absolute numbers.

### Geometric mean for compound growth

When growth rates differ across time periods, the arithmetic mean is misleading for calculating average growth.

**Example from** {cite:t}`smith2015essential`: The Consumer Price Index rose 172% over 34 years (from 100 to 272). What was the average annual growth rate?

**Wrong approach**: 172% / 34 = 5.06% per year

Check: If CPI grew 5.06% every year for 34 years, we'd have: $(1.0506)^{34} = 5.95$ times the original value, or a 495% increase. But the actual increase was only 172% (2.72 times the original). The arithmetic mean overstates annual growth.

**Correct approach -- geometric mean**:

$$\text{Geometric mean} = \left(\frac{\text{Final value}}{\text{Initial value}}\right)^{1/n} - 1$$

For the CPI example: $(2.72)^{1/34} - 1 = 0.030 = 3.0\%$ per year

Check: $(1.030)^{34} = 2.72$ ✓

**Investment example** from {cite:t}`smith2015essential`: Returns of 5%, 20%, and 10% over three years. Starting with \$100:
- Year 1: $\$100 \times 1.05 = \$105$
- Year 2: $\$105 \times 1.20 = \$126$
- Year 3: $\$126 \times 1.10 = \$138.60$

Arithmetic mean: (5 + 20 + 10) / 3 = 11.67%

Geometric mean: $(1.05 \times 1.20 \times 1.10)^{1/3} - 1 = (1.386)^{1/3} - 1 = 0.115 = 11.5\%$

The geometric mean of 11.5% accurately describes the annual return: \$100 growing at 11.5% annually for three years yields \$138.60.

**When to use geometric mean**:
- GDP growth rates over multiple years
- Inflation rates over time
- Population growth rates
- Investment returns
- Any compound growth process

**Mathematical fact**: The geometric mean is always less than or equal to the arithmetic mean (equal only when all values are identical).

```stata
* Calculate geometric mean manually
* Assume growth rates are in variable gr
egen prod_gr = prod(1 + gr)
gen geom_mean = prod_gr^(1/_N) - 1
display geom_mean
```

## Outliers

**Outliers** are observations that are unusually far from other observations. They warrant special attention because they can profoundly affect statistical summaries (as we saw with the mean and standard deviation) and may indicate either important phenomena or data errors.

### Identifying outliers

**Visual methods**:
- **Histograms**: Values far from the bulk of the distribution
- **Box plots**: Points beyond the whiskers (more than $1.5 \times \text{IQR}$ from the quartiles)
- **Scatter plots**: Points far from the general pattern

**Statistical methods**:
- More than $1.5 \times \text{IQR}$ from the first or third quartile (the box plot rule)
- More than 2 or 3 standard deviations from the mean

**Example**: Income data: \$20'000, \$25'000, \$30'000, \$35'000, \$200'000

The \$200'000 is clearly an outlier. Note the effects:
- Mean: \$62'000 (pulled way up by the outlier)
- Median: \$30'000 (unaffected by the outlier)

### Handling outliers

**Step 1: Check for errors**
- Is this a data entry error? (An extra zero typed?)
- Is this a measurement error? (Wrong units?)
- Is this a recording error? (Decimal place wrong?)

Recall the congressional wealth example from {cite:t}`smith2015essential`: \$200 million instead of \$2 million was a data entry error -- two extra zeros. Such errors must be corrected.

**Step 2: Consider context**
- Is this a meaningful outlier? (A real billionaire in an income survey)
- Is this a process error? (A data collection problem)
- Is this observation even part of the target population?

**Options for valid outliers**:

1. **Keep**: If the outlier is valid and representative of the population, keep it. It's part of reality.

2. **Remove**: If there's clear evidence of error or the observation isn't part of the target population, remove it. Document this decision clearly.

3. **Transform**: Use transformations like logarithms that compress high values, reducing outlier influence while retaining all data.

4. **Use robust statistics**: Report median instead of mean, IQR instead of SD -- statistics that aren't sensitive to outliers.

5. **Report sensitivity**: Show results both with and without outliers to demonstrate whether conclusions depend on extreme values.

**Policy relevance**: In policy contexts, outliers may represent the most important cases:
- Extreme poverty (the very people policy should target)
- Program failures (cases needing investigation)
- Exceptional successes (potential models for replication)

Automatically removing outliers because they're "unusual" can eliminate the most important observations. Each outlier deserves investigation to understand what it represents.

## Descriptive statistics in practice

Descriptive analysis should follow a systematic workflow:

**Workflow**:
1. Load the data
2. Check variable types (`describe`, `codebook`)
3. Visualize distributions (histograms, box plots)
4. Calculate central tendency (mean, median)
5. Calculate dispersion (standard deviation, IQR)
6. Examine relationships (correlation, scatter plots)
7. Identify outliers
8. Investigate anomalies

```stata
* Complete descriptive analysis workflow

* 1. Load data
use "policy_data.dta", clear

* 2. Get overview
describe
codebook income education region

* 3. Visualize
histogram income
graph box income, over(region)
scatter outcome income

* 4-5. Central tendency and dispersion
summarize income, detail
* Shows mean, median, SD, IQR, percentiles

* By groups
by region: summarize income

* 6. Relationships
correlate income education
scatter income education

* 7-8. Identify and investigate outliers
* Box plots show outliers visually
graph box income
* List observations more than 3 SD from mean
summarize income
gen z_score = (income - r(mean)) / r(sd)
list country income if abs(z_score) > 3
```

:::{container} placeholder
STATA **summary statistics** output.
**Histogram** with mean and median marked.
**Box plot** showing quartiles and outliers.
**Correlation matrix** for multiple variables.
:::

