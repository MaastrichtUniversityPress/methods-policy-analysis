## Describing continuous variables

## The `summarize` command: core statistics

When working with continuous variables -- such as household expenditure, years of education, or agricultural yields -- we need different tools than those used for categorical variables. The `summarize` command is STATA's workhorse for describing continuous data, providing the essential statistics you need to understand a variable's central tendency and spread.

**Command**: `summarize varname` (or `sum varname`)

**Purpose**: Calculate mean, standard deviation, minimum, and maximum for continuous variables

**Connection to chapter B.3**: Recall from chapter B.3 section 6 that measures of central tendency (mean, median) and measures of spread (standard deviation, range) help us understand the typical value and variability in our data. The `summarize` command puts these concepts into practice.

**STATA Box B.5.4.1**: Basic summarize
```stata
summarize total_expenditure

/* Output:
    Variable |        Obs        Mean    Std. dev.       Min        Max
-------------+---------------------------------------------------------
total_expen~e|      5,432    285,450      147,820     45,000  1,250,000
*/
```

### Reading the output

Each column in the `summarize` output tells us something important about our variable {cite:p}`worldbank2024lsms`:

- **Obs**: Number of observations with non-missing data (5,432 households in this example)
- **Mean**: Average value across all observations (285,450 in local currency units)
- **Std. dev.**: Standard deviation, measuring spread around the mean (147,820)
- **Min**: Smallest observed value (45,000)
- **Max**: Largest observed value (1,250,000)

Notice that STATA automatically excludes missing values from calculations. If your dataset has 6,000 households but only 5,432 have expenditure data, STATA calculates statistics using the 5,432 complete cases. The observation count tells you how many cases were used -- always check this number to understand potential missing data issues.

### Policy interpretation

Let's interpret this output in policy-relevant terms. For household expenditure in this example:

- "The average household spends 285,450 per year"
- "Typical variation is $\pm147{,}820$ from the average" (about 52% of the mean)
- "Expenditure ranges from 45,000 to 1,250,000 -- a 28-fold difference between lowest and highest"
- "Substantial inequality in consumption exists, with some households spending very little while others spend much more"

The large standard deviation relative to the mean (coefficient of variation = 147,820 / 285,450 = 0.52) suggests considerable heterogeneity. This immediately raises policy questions: Who are the low-spending households? Are they food insecure? What drives the variation?

### Missing data note

The difference between total observations and the count in `summarize` output reveals missing data. If you loaded a dataset with 6,000 households but see only 5,432 observations in the output, 568 households (9.5%) have missing expenditure data.

Missing data can bias your analysis if it's systematic. For example, if the wealthiest households refuse to report income, your mean will underestimate true average income. Always investigate:

```stata
// Count total observations
count

// Count missing expenditure
count if missing(total_expenditure)

// Who has missing data? Check by region
tab region if missing(total_expenditure)
```

Understanding the pattern of missing data helps you assess whether your descriptive statistics accurately represent the population.

## Summarizing multiple variables

Policy analysis rarely examines one variable in isolation. You'll want to compare expenditure patterns, demographic characteristics, and outcome measures simultaneously. STATA's `summarize` command handles multiple variables efficiently.

**Command**: `summarize var1 var2 var3`

**STATA Box 4.2**: Multiple variables
```stata
summarize total_expenditure food_expenditure household_size

/* Output shows all three variables in table:
    Variable      |        Obs        Mean    Std. dev.       Min        Max
------------------+---------------------------------------------------------
total_expendit~e  |      5,432    285,450      147,820     45,000  1,250,000
food_expenditure  |      5,445    142,680       68,420     18,000    580,000
household_size    |      5,520       4.85         2.31          1         14
*/
```

### Efficiency gains

Summarizing multiple variables simultaneously saves time and allows immediate comparison. From this output, we see:

- Total expenditure: mean 285,450, SD 147,820 (52% coefficient of variation)
- Food expenditure: mean 142,680, SD 68,420 (48% coefficient of variation)
- Household size: mean 4.85 persons, SD 2.31 (48% coefficient of variation)

Food accounts for roughly half of total expenditure (142,680 / 285,450 = 50%), consistent with Engel's Law in lower-income contexts. The similar coefficients of variation suggest comparable relative variability across these measures.

### Wildcard shortcuts

When variable names follow consistent patterns, wildcards save typing:

```stata
// All variables starting with "expenditure_"
summarize expenditure_*

// All variables ending with "_income"
summarize *_income

// All variables (often produces too much output)
summarize *
```

Be cautious with `summarize *` -- it summarizes every variable in your dataset, including categorical variables coded as numbers. This can produce misleading output. For example, if region is coded 1-4, `summarize region` will calculate a meaningless "average region" of 2.3.

### Comparison interpretation

Comparing standard deviations across variables requires attention to scale. A standard deviation of 147,820 for expenditure (measured in currency units) cannot be directly compared to a standard deviation of 2.31 for household size (measured in persons). However, the coefficient of variation $(\text{CV} = \text{SD}/\text{Mean})$ provides scale-free comparison:

- Total expenditure CV: 147,820 / 285,450 = 0.52
- Food expenditure CV: 68,420 / 142,680 = 0.48
- Household size CV: 2.31 / 4.85 = 0.48

All three variables show similar relative variability (around 48-52%), though absolute variability differs dramatically due to measurement scales.

## Detailed summary statistics

The basic `summarize` command provides essential statistics, but often you need more detail about your variable's distribution. The `detail` option adds percentiles, skewness, and kurtosis -- powerful tools for understanding distributional shape.

**Command**: `summarize varname, detail` (or `sum varname, d`)

**Purpose**: Add percentiles, median, skewness, and kurtosis to basic statistics

**STATA Box 4.3**: Detailed summary
```stata
sum total_expenditure, detail

/* Output shows:
                    Total annual household expenditure
-------------------------------------------------------------
      Percentiles      Smallest
 1%       62,000         45,000
 5%       98,500         48,200
10%      125,000         52,100
25%      178,000         55,800       Obs               5,432
50%      258,000                      Sum of Wgt.       5,432

75%      365,000       Largest        Mean          285,450
90%      485,000       1,180,000      Std. dev.     147,820
95%      590,000       1,205,000
99%      820,000       1,235,000      Variance    21,850,624,400
                       1,250,000      Skewness         1.42
                                      Kurtosis         5.18
*/
```

### New information provided

The detailed summary expands considerably on basic output:

**Percentiles** (P1, P5, P10, P25, P50, P75, P90, P95, P99): Show the distribution across the full range of data. The 50th percentile (P50) is the median -- the value where half of observations fall below and half above.

**Quartiles** highlighted (P25, P50, P75): These divide the data into four equal groups and are particularly useful for policy targeting.

**Smallest and Largest values**: The four smallest and largest values help identify potential outliers or data entry errors.

**Variance**: The squared standard deviation $(\text{SD}^2)$, which is less interpretable than SD but appears in many statistical formulas.

**Skewness**: Measures asymmetry of the distribution. Values near zero indicate symmetry, positive values indicate right-skew (long upper tail), negative values indicate left-skew (long lower tail) {cite:p}`deaton1997analysis`.

**Kurtosis**: Measures tail thickness. Values near 3 indicate normal-like tails, values above 3 indicate heavy tails (more extreme values), values below 3 indicate light tails.

### Connection to chapter B.3

Chapter B.3 section 6 introduced percentiles and quartiles conceptually. Now we see how STATA calculates them. The percentiles tell us:

- $P_{25} = 178{,}000$: One-quarter of households spend less than 178,000
- $P_{50} = 258{,}000$: Half of households spend less than 258,000 (median)
- $P_{75} = 365{,}000$: Three-quarters of households spend less than 365,000
- Interquartile range $(\text{IQR}) = P_{75} - P_{25} = 365{,}000 - 178{,}000 = 187{,}000$

The IQR captures the middle 50% of households -- those between the 25th and 75th percentiles. It's a robust measure of spread, unaffected by extreme values.

### Key insights from percentiles

Percentiles reveal distributional details invisible in mean and standard deviation alone:

**Median vs. mean**: P50 (median) = 258,000 while $\text{mean} = 285{,}450$. The mean exceeds the median by 27,450 (about 10.6%), indicating right-skew. Some high-spending households pull the mean upward, but the median better represents the typical household.

**Dispersion across the distribution**:
- Bottom quarter (P0-P25): Range 45,000 to 178,000 (133,000 spread)
- Second quarter (P25-P50): Range 178,000 to 258,000 (80,000 spread)
- Third quarter (P50-P75): Range 258,000 to 365,000 (107,000 spread)
- Top quarter (P75-P100): Range 365,000 to 1,250,000 (885,000 spread)

The top quarter shows far greater spread than the other quarters -- another sign of right-skew and inequality.

**Policy targeting implications**:
- "The bottom 10% of households spend less than 125,000 annually" (P10)
- "The bottom 25% spend less than 178,000" (P25)
- "The top 10% spend more than 485,000" (P90)
- "The top 1% spend more than 820,000" (P99)

These percentiles help identify vulnerable populations and define eligibility thresholds for targeted programs.

### Understanding skewness and kurtosis

For our expenditure example, skewness = 1.42 (positive) confirms right-skew: a long upper tail of high spenders. This is typical for income and expenditure data -- most households cluster at moderate levels, while a few spend much more {cite:p}`worldbank2016poverty`.

Kurtosis = 5.18 (above 3) indicates heavy tails: more extreme values than a normal distribution would predict. This suggests some households with expenditure far from the mean, both high and low.

These statistics matter for policy analysis. Right-skewed, heavy-tailed distributions mean:
- The mean overestimates typical household expenditure
- Standard poverty lines based on means may miss many vulnerable households
- Outliers require investigation -- are they real or data errors?

:::{container} placeholder
**Histogram** of total_expenditure with normal curve overlay.
:::

## Extracting specific statistics

The detailed summary provides a wealth of information, but sometimes you need to extract specific values for reporting or further calculations.

### Finding the median

The median is the 50th percentile (P50) in the detailed summary output. Unlike the mean, which STATA reports in basic `summarize`, the median requires the `detail` option.

```stata
sum total_expenditure, detail
// Median appears at P50 in percentiles section
// In our example: Median = 258,000
```

The median represents the household exactly in the middle of the expenditure distribution. Half of all households spend less than this amount, half spend more. When distributions are skewed, the median often better represents "typical" than the mean does.

### Calculating the interquartile range (IQR)

STATA doesn't directly report the IQR, but you can calculate it from the percentiles:

$$\text{IQR} = P_{75} - P_{25}$$

From our example:
- $P_{75} = 365{,}000$
- $P_{25} = 178{,}000$
- $\text{IQR} = 365{,}000 - 178{,}000 = 187{,}000$

**Connection to chapter B.1 section 6.3.2**: The IQR measures spread for the middle 50% of observations. It's robust to outliers -- extreme values don't affect it. For right-skewed expenditure data, the IQR often provides a more stable measure of variability than the standard deviation.

Policy interpretation: "The middle 50% of households have expenditures ranging across 187,000 -- from 178,000 (P25) to 365,000 (P75). This represents the 'typical' range of spending for households neither very poor nor very wealthy."

### Percentile-based ranges

You can describe different portions of the distribution using percentile ranges:

- **Bottom 10%**: Below $P_{10} = 125{,}000$ (potentially food insecure households)
- **Bottom quartile**: $P_0$–$P_{25}$: 45,000 to 178,000 (vulnerable households)
- **Middle 50%**: $P_{25}$–$P_{75}$: 178,000 to 365,000 (IQR, typical households)
- **Top quartile**: $P_{75}$–$P_{100}$: 365,000 to 1,250,000 (better-off households)
- **Top 10%**: Above $P_{90} = 485{,}000$ (wealthy households)

These ranges help define eligibility criteria, identify target populations, and assess inequality.

## Mean vs. median: practical decision

Chapter B.3 section 6 explained conceptually when to use mean versus median. Now we see how STATA output helps make this decision in practice.

**STATA reveals distribution shape**: Comparing mean and median immediately indicates skewness:

- $\text{Mean} \approx \text{Median}$ → Symmetric distribution → Mean appropriate
- $\text{Mean} > \text{Median}$ → Right-skewed → Median better represents "typical"
- $\text{Mean} < \text{Median}$ → Left-skewed → Median better represents "typical"

### Example 1: Household expenditure (right-skewed)

From our detailed summary above:
- Mean: 285,450
- Median: 258,000
- Difference: 27,450 (mean is 10.6% higher)
- Skewness: 1.42 (positive, confirming right-skew)

**Interpretation**: The mean exceeds the median because high-spending households pull the mean upward. The skewness statistic confirms positive skew. For policy communication, the median better represents the typical household's expenditure.

**Policy communication**:
- Less accurate: "Average household expenditure is 285,450"
- More accurate: "Median household expenditure is 258,000, with average 285,450 inflated by high spenders"
- Best: "Half of households spend less than 258,000 annually (median), though average spending is 285,450"

### Example 2: Household size (approximately symmetric)

```stata
sum household_size, detail

// Mean: 4.85
// Median: 5.00
// Skewness: 0.18
```

Mean and median are nearly identical (4.85 vs. 5.00), and skewness is close to zero. This suggests a roughly symmetric distribution. For household size, either mean or median appropriately represents typical households, though we might report the median since household size is discrete and 5 persons is an actual possible value while 4.85 is not.

### Example 3: Age of household head (approximately symmetric)

```stata
sum age_head, detail

// Mean: 43.2
// Median: 42.0
// Skewness: 0.31
```

Again, mean and median are close (43.2 vs. 42.0), with low skewness. Age distributions in household surveys are often approximately symmetric, making the mean an appropriate summary.

**Policy communication**: "Average age of household heads is 43 years" (mean appropriate for symmetric data).

### Example 4: Agricultural land holdings (highly right-skewed)

```stata
sum land_hectares, detail

// Mean: 2.8 hectares
// Median: 1.2 hectares
// Skewness: 3.45
```

The mean greatly exceeds the median (2.8 vs. 1.2 hectares), and skewness is strongly positive. A few large landholders pull the mean upward. Most farmers have small plots, but reporting the mean would misrepresent typical farm size.

**Policy communication**: "Half of farming households cultivate 1.2 hectares or less (median), though large landholders bring the average to 2.8 hectares."

### Decision rule

Use this simple rule based on STATA output:

1. Run `summarize varname, detail`
2. Compare mean to median:
   - If difference < 10% of mean → either measure works; mean is conventional
   - If difference > 10% of mean → median better represents typical value
3. Check skewness statistic:
   - If skewness between -0.5 and +0.5 → approximately symmetric, use mean
   - If skewness outside this range → skewed, consider median
4. For policy reports, report both when space allows and explain choice

## 4.6 Identifying outliers with STATA

**Connection to chapter B.3 section 6**: Outliers are observations with values far from the bulk of the data. They may represent data entry errors, exceptional cases, or measurement problems. STATA's `summarize, detail` output provides the information needed to identify outliers systematically.

### Using percentiles: the $1.5 \times \text{IQR}$ rule

The most common statistical definition of outliers uses the interquartile range {cite:p}`tukey1977exploratory`:

- **Lower fence**: $P_{25} - 1.5 \times \text{IQR}$
- **Upper fence**: $P_{75} + 1.5 \times \text{IQR}$
- Values beyond these fences are potential outliers

**Example calculation** using household expenditure:
- $P_{25} = 178{,}000$
- $P_{75} = 365{,}000$
- $\text{IQR} = 365{,}000 - 178{,}000 = 187{,}000$
- Lower fence: 178,000 - 1.5(187,000) = 178,000 - 280,500 = -102,500
- Upper fence: 365,000 + 1.5(187,000) = 365,000 + 280,500 = 645,500

Since expenditure cannot be negative, the lower fence is effectively zero. Any household spending more than 645,500 is a potential outlier by this definition.

From the detailed summary, we saw:
- Maximum = 1,250,000 (well above 645,500 → outlier)
- $P_{95} = 590{,}000$ (slightly below upper fence)
- $P_{99} = 820{,}000$ (above upper fence → outliers exist in top 1%)

This suggests roughly 1-5% of households have expenditure high enough to be considered outliers.

### Using standard deviation: the 3 SD rule

An alternative approach defines outliers as values more than 3 standard deviations from the mean:

- Lower threshold: $\text{Mean} - 3 \times \text{SD}$
- Upper threshold: $\text{Mean} + 3 \times \text{SD}$

**Example calculation**:
- $\text{Mean} = 285{,}450$
- $\text{SD} = 147{,}820$
- Lower: 285,450 - 3(147,820) = 285,450 - 443,460 = -158,010 (effectively zero for expenditure)
- Upper: 285,450 + 3(147,820) = 285,450 + 443,460 = 728,910

Any household spending more than 728,910 is a potential outlier by the 3 SD rule. This is a more conservative threshold than the IQR rule (728,910 vs. 645,500) and will flag fewer outliers.

The 3 SD rule assumes an approximately normal distribution. For skewed data like expenditure, the IQR rule is generally more appropriate.

### Investigating outliers in STATA

Once you've identified potential outliers, investigate them:

```stata
// List households with very high expenditure (above upper fence)
list household_id region total_expenditure if total_expenditure > 645500

// Count how many outliers exist
count if total_expenditure > 645500

// Examine characteristics of high-spending households
summarize household_size education_head if total_expenditure > 645500

// Compare to typical households
summarize household_size education_head if total_expenditure <= 645500
```

### What to do with outliers

Identifying outliers is the first step; deciding what to do requires judgment:

**Investigate first**:
- Are these data entry errors? (e.g., extra zero: 1,250,000 should be 125,000)
- Are these measurement errors? (e.g., annual expenditure reported as monthly)
- Are these genuine extreme values? (e.g., wealthy urban households)

**Check for patterns**:
```stata
// Do outliers cluster in certain regions?
tab region if total_expenditure > 645500

// Are they urban or rural?
tab urban if total_expenditure > 645500

// Do they have unusual characteristics?
sum household_size education_head assets if total_expenditure > 645500
```

**Decision options**:
1. **Keep them**: If they're genuine extreme values, they belong in your data
2. **Correct them**: If you identify errors, fix them (document all changes)
3. **Drop them**: If you cannot verify and they distort analysis (use cautiously, document)
4. **Analyze with and without**: Report results both ways to show sensitivity
5. **Transform the variable**: Log transformation often reduces influence of outliers for skewed variables (covered in later chapters)

### Example: Investigating potential outliers

```stata
// First, identify outliers
sum total_expenditure, detail
// Calculate fences: IQR = 187,000, Upper fence = 645,500

// List the outliers
list household_id region urban total_expenditure if total_expenditure > 645500

/* Output might show:
     household_id    region        urban    total_expen~e
  1.         2,847    Kampala           1        1,250,000
  2.         3,105    Kampala           1        1,235,000
  3.         1,524    Kampala           1        1,205,000
  4.         4,892    Central           1        1,180,000
  5.           673    Kampala           1          987,500
  ... (several more rows)
*/

// Pattern: Most outliers are urban, many in Kampala (capital)
// This suggests they're likely genuine wealthy households, not errors

// Examine their characteristics
tabstat household_size education_head assets, ///
    by(expenditure_outlier) statistics(mean median)
// where expenditure_outlier = 1 if total_expenditure > 645500, 0 otherwise
```

If investigation reveals outliers are wealthy urban households with high education and assets, they're likely genuine and should remain in the data. Your analysis should acknowledge the skewed distribution, perhaps reporting median alongside mean, or using appropriate statistical methods for skewed data.

:::{container} placeholder
**Box plot** showing distribution of total_expenditure with outliers
:::


:::{admonition} Practical guidance on outliers
:class: tip

Always investigate outliers before deciding what to do with them. STATA's tools help identify unusual values, but your judgment determines whether they're errors or genuine extremes. Document all decisions about outlier treatment, as these choices can significantly affect your results and conclusions.
:::

