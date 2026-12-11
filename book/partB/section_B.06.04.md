# Visualizing distributions

While categorical data visualizations show how observations are distributed across distinct groups, continuous variables -- income, expenditure, yields, test scores, health indicators -- require different tools. Understanding the distribution of continuous variables is fundamental to policy analysis: Are health expenditures concentrated among a few households or spread evenly? Is agricultural productivity clustered around a typical value or highly variable? Do outcomes follow predictable patterns or show unusual extremes? This section introduces histograms, the primary tool for visualizing distributions of continuous data.

## Histograms: understanding data distributions

Histograms reveal the shape of a distribution by dividing the range of values into intervals (called bins) and showing how many observations fall into each interval. Unlike categorical data where groups are predetermined, histograms create groups from continuous measurements, transforming numbers into a visual pattern we can interpret.

### When to use histograms

Histograms are appropriate whenever you need to understand the distribution of a continuous variable. Common policy applications include:

- Examining income or expenditure distributions to assess inequality
- Understanding variation in agricultural yields across farms
- Analyzing the spread of test scores or health outcomes
- Identifying unusual values that might indicate measurement errors
- Assessing whether data follow expected patterns (for example, normal distribution)

The key requirement is a continuous or near-continuous variable with enough observations to reveal a pattern -- typically at least 30 to 50 observations, though more is better.

### How histograms work

A histogram divides the entire range of your variable into equal-width intervals called bins. For each bin, the histogram displays the number or percentage of observations falling within that range. The visual pattern reveals the distribution's shape.

Consider household monthly health expenditure from the Ethiopia Socioeconomic Survey. Values might range from zero birr (households with no health spending in the survey period) to several thousand birr (households facing major health expenses). A histogram groups these values -- perhaps into 100 birr intervals -- and shows how many households fall into each spending range.

:::{figure} /_static/figures/B.06.04.1.png
---
align: center
---
:::

### Creating basic histograms in STATA

STATA creates histograms with the `histogram` command followed by the variable name:

```stata
histogram health_exp
```

This produces a histogram of household health expenditure with the variable range on the horizontal ($x$) axis and density on the vertical ($y$) axis.

:::{container} placeholder
**Histogram** produced by the command above.
:::

The abbreviated form `hist` works identically:

```stata
hist health_exp
```

### Understanding the y-axis: density, frequency, and percent

By default, STATA displays density on the y-axis. Density is mathematically useful but not intuitively interpretable for most policy audiences. The area of each bar represents the proportion of observations in that bin, and the total area of all bars equals one. While this has statistical advantages, few policymakers think naturally in terms of density.

For more intuitive interpretation, use the `percent` option to display percentages:

```stata
histogram health_exp, percent
```

Now the y-axis shows the percentage of households falling into each spending bin. If the bar spanning 200-300 birr has a height of 15%, this means 15% of surveyed households had monthly health expenditures between 200 and 300 birr.

:::{container} placeholder
**Histogram** produced by the command above.
:::

Alternatively, use `frequency` to show counts:

```stata
histogram health_exp, frequency
```

This displays the actual number of households in each bin. If your sample includes 3,000 households and the bar shows 450, this means 450 households had expenditures in that range.

For policy communication, `percent` is usually clearest. It allows direct statements like "thirty percent of households spent less than 100 birr on health in the past month" without requiring your audience to calculate proportions from counts.

### Overlaying a normal distribution

Later chapters on statistical inference (B.7-B.9) will discuss the normal distribution and its importance for many analytical techniques. Histograms provide a quick visual check of whether your data approximate a normal distribution.

The `normal` option overlays a normal curve on your histogram:

```stata
histogram health_exp, percent normal
```

:::{container} placeholder
**Histogram** produced by the command above.
:::

The normal curve shows what the distribution would look like if it followed a perfectly bell-shaped pattern centered on the mean. Comparison reveals whether your actual data match this pattern. For health expenditure, we typically see substantial departure from normality -- the data are right-skewed with many households spending little and a few spending much.

### Interpreting histogram patterns: the SSCO framework

When examining any histogram, systematically describe four characteristics: shape, center, spread, and outliers. This SSCO framework (adapted from {cite:t}`diez2019openintro`) ensures comprehensive interpretation.

 Shape: symmetry and skewness

**Symmetric distributions** show mirror-image patterns on either side of the center. Educational test scores sometimes approximate symmetry, with roughly equal numbers of students scoring above and below the mean.

**Right-skewed (positively skewed) distributions** have a long tail extending to the right, toward higher values. The bulk of observations cluster at lower values with progressively fewer observations at higher values. Income and expenditure data nearly always show right skewness -- most households have modest incomes with progressively fewer earning high incomes.

**Left-skewed (negatively skewed) distributions** have a long tail extending to the left. These are less common but might appear in contexts like exam scores when most students perform well with a few struggling.


:::{container} placeholder
Three **histograms** side-by-side.
:::

Health expenditure in Ethiopia shows pronounced right skewness:

```stata
histogram health_exp, percent normal ///
  title("Distribution of Monthly Household Health Expenditure") ///
  subtitle("Ethiopia Socioeconomic Survey 2018-2019") ///
  xtitle("Monthly Health Expenditure (Birr)") ///
  ytitle("Percent of Households")
```

:::{container} placeholder
**Histogram** produced by the command above.
:::

The right skew indicates that while most households spend relatively little on health (often because they cannot afford care or avoid seeking it), some face catastrophic health expenditures.

 Center: where is the typical value?

The center of a distribution indicates where the "typical" observation lies. In a histogram, this corresponds to the location of the peak or highest concentration of observations.

For symmetric distributions, the peak aligns with both the mean and median. For skewed distributions, these measures diverge. In right-skewed health expenditure data, the peak (mode) appears at lower values than the median, which in turn is lower than the mean. The mean gets pulled toward the long tail of high expenditures.

**Policy implication**: When data are right-skewed, the mean overstates typical experience. Reporting that "average household health expenditure is 300 birr per month" might be technically correct but misleading if the median is only 150 birr -- most households spend far less than the mean suggests. The histogram makes this pattern immediately visible.

 Spread: how variable are the data?

The spread or width of the distribution indicates how much variation exists around the center. A narrow histogram with observations tightly clustered suggests little variability -- households have similar health expenditures. A wide histogram spreading across a large range suggests high variability -- health expenditures differ substantially across households.

In the Ethiopia health expenditure example, substantial spread indicates heterogeneous experiences. Some households avoid health spending entirely (zero expenditure), while others face major expenses. This variability matters for policy design -- uniform subsidies may fail to address diverse needs.

:::{container} placeholder
Two **histograms** side-by-side.
:::

 Outliers: unusual observations

Outliers are observations far from the bulk of the distribution. In a histogram, they appear as bars separated by empty bins from the main pattern, often in the tails.

Outliers warrant investigation. They might represent:

- **Genuine extremes**: Households facing truly catastrophic health expenses due to serious illness or injury
- **Data entry errors**: A decimal point in the wrong place, turning 300 birr into 30,000 birr
- **Different subpopulations**: Urban private hospital users mixed with rural households relying on free public clinics
- **Coding issues**: Missing value codes (like 99999) entered as actual values

Always investigate outliers before deciding how to handle them. Removing genuine extremes discards valuable information about policy-relevant experiences. Retaining coding errors corrupts your analysis.

```stata
// Identify households with very high health expenditure
list household_id health_exp if health_exp > 5000
```

This allows you to examine specific cases, check against other variables (did this household also report major illness?), and determine whether values are plausible.

### Policy example: health expenditure in Ethiopia

Ethiopia has pursued universal health coverage, but household health spending remains substantial {cite:p}`worldbank2022ethiopia`. A histogram of health expenditure from the Ethiopia Socioeconomic Survey reveals the policy challenge:

```stata
// Create detailed histogram of health expenditure
histogram health_exp, percent ///
  title("Monthly Household Health Expenditure") ///
  subtitle("Ethiopia Socioeconomic Survey 2018-2019") ///
  xtitle("Expenditure (Ethiopian Birr)") ///
  ytitle("Percent of Households") ///
  note("Source: Ethiopia LSMS, World Bank") ///
  scheme(s1mono)
```

:::{container} placeholder
Polished **histograms** produced by the command above.
:::

The distribution reveals several policy-relevant patterns:

**High concentration at low spending**: A large proportion of households report minimal health expenditure. This could indicate either effective public provision, inability to afford care, or reliance on traditional healers not captured in formal expenditure.

**Long right tail**: While most spend little, some households face expenditures of 2,000 birr or more per month -- potentially catastrophic amounts relative to typical rural incomes. These households likely experienced major illness or hospitalization.

**Skewed mean**: The mean expenditure of 247 birr substantially exceeds the median of 95 birr. Reporting only the mean would overstate typical household burden.

**Policy implications**: The distribution suggests that health financing policy must address two distinct challenges: expanding access for the many households currently spending little (possibly avoiding needed care), and protecting the few households facing catastrophic expenditures through insurance or subsidy mechanisms.

### Connection to descriptive statistics from Chapter B.3

Histograms provide visual representation of concepts introduced in Chapter B.3. The center of the distribution corresponds to measures of central tendency (mean, median, mode). The spread corresponds to measures of variability (standard deviation, interquartile range). Skewness, described visually in the histogram's shape, can be quantified numerically.

Combining histogram visualization with numerical summaries provides comprehensive understanding:

```stata
// Visual summary
histogram health_exp, percent normal

// Numerical summary
summarize health_exp, detail
```

The `summarize, detail` command provides the five-number summary (minimum, Q1, median, Q3, maximum), mean, standard deviation, skewness, and other statistics. Together with the histogram, these give complete characterization of the distribution.

### Modality: one peak or many?

Most distributions discussed in introductory statistics are **unimodal** -- they have a single peak or mode. Health expenditure shows one peak near zero with declining frequency as expenditures increase.

Some distributions are **bimodal** with two distinct peaks, or **multimodal** with several peaks. This often indicates mixed subpopulations in your data.

**[PLACEHOLDER: Figure B.6.4.9 - Example of bimodal distribution, perhaps showing agricultural yields from two different farming systems (irrigated and rainfed) combined in one dataset. Two distinct peaks visible.]**

Bimodality suggests investigating whether you have actually combined two different groups. If a histogram of crop yields shows two peaks, you might have mixed data from irrigated and rainfed farms, which should be analyzed separately. Recognizing multimodality prevents treating heterogeneous groups as a single population.

:::{admonition} Interpretation checklist
:class: tip

When describing a histogram, systematically address:

1. **Shape**: Is the distribution symmetric or skewed (left or right)? Unimodal or multimodal?
2. **Center**: Where is the peak? Where do most observations cluster?
3. **Spread**: How wide is the distribution? Do observations vary little or substantially?
4. **Outliers**: Are there unusual values far from the main pattern? Do they warrant investigation?

Never describe a histogram by simply stating "it looks like a bell curve" or "it's skewed." Provide specific observations about what the pattern reveals regarding your policy question.
:::

## The bin width decision

Histograms require dividing continuous data into discrete bins. The number and width of bins substantially affects the histogram's appearance and the patterns you can perceive. Too few bins obscure detail; too many bins create noise.

### How bin width affects pattern perception

Consider the Ethiopia health expenditure data. With very few bins -- say, five bins spanning the entire range -- the histogram becomes oversmoothed. You see that expenditures cluster at lower values, but nuance disappears. With very many bins -- say, 100 bins -- the histogram becomes noisy, with random fluctuations obscuring the underlying pattern.

**[PLACEHOLDER: Figure B.6.4.10 - Three histograms of the same health expenditure data with different bin numbers: 5 bins (oversmoothed), 20 bins (appropriate), 50 bins (too granular). Demonstrate how choice affects interpretation.]**

The optimal bin width reveals the distribution's essential features without introducing misleading detail or suppressing real patterns. This is more art than science, but STATA's defaults work well as a starting point.

### STATA's default bin selection

When you run `histogram varname` without specifying bin numbers, STATA uses a formula to determine appropriate bins based on your sample size and data range. For most applications, this default produces reasonable results.

However, you should always examine the histogram and adjust if the default obscures important patterns or introduces spurious detail.

### Controlling bins with the bin() option

The `bin()` option specifies how many bins STATA should use:

```stata
// Few bins
histogram health_exp, percent bin(10)

// Many bins
histogram health_exp, percent bin(50)
```

**[PLACEHOLDER: Figure B.6.4.11 - Side-by-side comparison of Ethiopia health expenditure with bin(10) versus bin(30). Same data, noticeably different appearance in terms of smoothness and detail.]**

Try several values to find the clearest representation. For health expenditure spanning a wide range with substantial right skew, you might find that 20-30 bins reveal the pattern well without excessive noise.

### Guidelines for bin selection

While no rigid rule determines optimal bins, consider these guidelines:

**Sample size matters**: Larger samples can support more bins. With 100 observations, 15 bins might be maximum. With 10,000 observations, 50 bins might be appropriate.

**Range matters**: Variables spanning a large range (like income from 0 to 100,000) need different bin widths than variables spanning a small range (like test scores from 0 to 100).

**Purpose matters**: For exploration, err toward more bins to reveal detail. For presentation to non-technical audiences, err toward fewer bins for simpler patterns.

**Check your message**: Does the histogram clearly show what you intend to communicate? If the key pattern is "most households spend little, but some spend a lot," can a viewer see this immediately, or does bin choice obscure it?

### When to adjust from defaults

Adjust bins when:

- The default histogram looks oddly jagged or excessively smooth
- Important features (like gaps in the distribution or secondary peaks) are hidden
- The histogram includes so many bins that it resembles random noise
- Policy communication requires emphasizing particular features

### Practical workflow

Develop histograms iteratively:

1. Start with STATA defaults: `histogram varname, percent`
2. Examine the pattern. Does it reveal the distribution clearly?
3. If oversmoothed, increase bins: `histogram varname, percent bin(30)`
4. If too noisy, decrease bins: `histogram varname, percent bin(15)`
5. Repeat until the essential distribution features are clear
6. Add labels and formatting for final presentation

For the Ethiopia health expenditure example:

```stata
// Try different bin numbers to find clearest representation
histogram health_exp, percent bin(15)
histogram health_exp, percent bin(25)
histogram health_exp, percent bin(40)

// Select the version that best shows the right-skewed pattern
// Perhaps bin(25) provides good balance
histogram health_exp, percent bin(25) ///
  title("Distribution of Monthly Health Expenditure") ///
  subtitle("Ethiopia Socioeconomic Survey 2018-2019") ///
  xtitle("Monthly Expenditure (Birr)") ///
  ytitle("Percent of Households") ///
  note("Source: Ethiopia LSMS, World Bank") ///
  scheme(s1mono)
```

**[PLACEHOLDER: Figure B.6.4.12 - Final histogram with carefully chosen bin width that clearly shows distribution shape without oversimplifying or introducing noise. Professional formatting applied.]**

### The width() option: an alternative approach

Instead of specifying the number of bins with `bin()`, you can specify bin width directly with `width()`:

```stata
histogram health_exp, percent width(100)
```

This creates bins of exactly 100 birr width: 0-100, 100-200, 200-300, and so forth. This can be useful when you want bins aligned to substantively meaningful values.

For example, if policy discussions focus on households spending "under 200 birr" versus "over 200 birr," you might use `width(100)` to create bins that align with these thresholds. However, for most exploratory analysis, the `bin()` option provides more straightforward control.

:::{admonition} Common pitfall: over-interpreting binning artifacts
:class: warning

Bin choice is arbitrary -- different bin numbers produce different-looking histograms from the same data. Do not over-interpret small features that appear or disappear with minor bin adjustments. Focus on robust patterns that persist across reasonable bin choices: overall shape (symmetric or skewed), approximate center, presence of outliers.

If a pattern only appears with one specific bin number and vanishes with slight changes, treat it skeptically. Real distributional features should be visible across multiple reasonable binning choices.
:::

### Policy reporting: choosing bins for clarity

When creating histograms for policy reports or briefs, prioritize clarity over statistical precision. Your audience should immediately grasp the distribution's essential features.

For health expenditure policy communication, you might use broader bins (fewer bins) than you would for detailed statistical analysis. A simpler histogram with 15 bins might communicate "most households spend little, some face high costs" more clearly than a detailed 40-bin version showing every fluctuation.

Test your histogram with a non-technical colleague: Can they describe the pattern without your explanation? If not, simplify.

