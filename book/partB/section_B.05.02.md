# Comprehensive variable examination

You've loaded the Malawi LSMS dataset, counted observations (12'672 households), and used `describe` to see that it contains 83 variables. You've visually browsed a few dozen rows. Now comes the crucial next step: examining individual variables in comprehensive detail.

The previous section gave you the 10'000-meter view of your dataset. This section zooms in to understand what each variable actually contains -- its distribution, typical values, unusual values, missing data patterns, and data quality issues. This granular understanding separates analysts who truly know their data from those who merely think they do.

The tool for this comprehensive examination is STATA's `codebook` command. Master this command and you'll catch errors before they contaminate your analysis, understand distributions before attempting statistical tests, and communicate findings with confidence backed by thorough knowledge.

## The codebook command: your best friend

Among all STATA commands for descriptive statistics, `codebook` provides the most comprehensive information about a single variable. Think of it as combining `describe`, `summarize`, `tabulate`, and several other commands into one powerful diagnostic tool.

The basic syntax is simple:

```stata
codebook varname
```

Let's examine what `codebook` reveals by looking at a continuous variable from the Malawi LSMS -- per capita expenditure (`pcexp`), measured in Malawian Kwacha (MK):

```stata
codebook pcexp
```

Output:
```
pcexp                                    Per capita consumption (MK)
---------------------------------------------------------------------------
                  type:  numeric (float)

                 range:  [28745.5, 8937241]           units:  .01
         unique values:  12,671                  missing .:  0/12,672

                  mean:   387'649
              std. dev:   412'358

           percentiles:        10%       25%       50%       75%       90%
                            98'234   156'782   267'419   452'678   751'234
```

This single command produces a wealth of information. Let's learn to read it systematically.

### Understanding codebook output for continuous variables

**Variable name and label**: The header shows `pcexp` with its descriptive label "Per capita consumption (MK)". This confirms we're examining the right variable and reminds us of the units.

**Type**: `numeric (float)` tells us this is stored as a floating-point number (decimals allowed), not a string or integer. The parenthetical "(float)" specifies the storage type. For analysis purposes, what matters is "numeric" -- we can perform mathematical operations on this variable.

**Range**: `[28'745.5, 8'937'241]` shows the minimum and maximum values in the dataset. The lowest per capita expenditure is MK 28'746 (roughly); the highest is nearly MK 9 million. This 310-fold difference from minimum to maximum immediately signals high inequality in consumption.

The `units: .01` indicates the smallest increment STATA can represent with float precision. Generally ignore this detail unless working with extremely precise measurements.

**Unique values**: `12,671` unique values in a dataset of 12'672 observations means almost every household has a distinct per capita expenditure -- characteristic of continuous variables. If you saw "12 unique values" for this variable, it would signal a problem: either the variable was inadvertently rounded or you're analyzing the wrong variable.

**Missing values**: `missing .: 0/12,672` is critical information. Zero observations have missing data for consumption -- the variable is complete. The notation "0/12,672" means "0 missing out of 12,672 total observations". When you see "150/12,672", you know 150 households lack data for this variable (1.2% missing rate), which you'd need to investigate.

Missing data isn't always a problem -- sometimes non-response is expected and limited. But you must *know* about missingness before analysis. Running regressions without checking for missing data can produce biased results if missingness correlates with other variables {cite:p}`little2019statistical`.

**Mean**: `387'649` (MK 387'649) is the average per capita expenditure. In late 2019/early 2020 when this survey was conducted, this equaled roughly USD 515 annually, or USD 1.40 per day -- below the World Bank's international poverty line of USD 2.15 per day (2017 PPP) {cite:p}`worldbank2022poverty`. This single number immediately contextualizes Malawi as a low-income country with widespread poverty.

**Standard deviation**: `412'358` (MK 412'358) exceeds the mean, indicating high variability and right-skewed distribution. Some households consume much more than the average, pulling the SD up. This pattern is typical for income and expenditure data in countries with high inequality.

**Percentiles**: The percentile information is particularly valuable for understanding distribution:
- **10th percentile** (MK 98'234): The poorest 10% of households consume less than this amount per capita
- **25th percentile** (MK 156'782): One quarter of households fall below this level -- the first quartile
- **50th percentile** (MK 267'419): Half of households consume less than this -- the median
- **75th percentile** (MK 452'678): Three quarters fall below this -- the third quartile
- **90th percentile** (MK 751'234): The top 10% consume more than this amount

Notice that the median (MK 267'419) is substantially lower than the mean (MK 387'649). This gap confirms right-skewness: a minority of high-consuming households pull the mean upward, while the median better represents the "typical" household. For policy communication about typical consumption levels, you'd report the median, not the mean (recall chapter B.1, section 6.2 on choosing between central tendency measures).

The percentile spread also reveals inequality. The 90th percentile household consumes 7.6 times more than the 10th percentile household $(751\text{'}234 \div 98\text{'}234)$, while the 75th percentile consumes 2.9 times the 25th percentile. These ratios quantify consumption inequality across the distribution.

### Why codebook is powerful

Tutorial 9 in the STATA introduction series emphasizes that `codebook` combines multiple commands' functionality. To obtain equivalent information without `codebook`, you'd need to run:

```stata
describe pcexp           // Get type and label
summarize pcexp          // Get mean, SD, min, max
summarize pcexp, detail  // Get percentiles
count if missing(pcexp)  // Get missing count
```

That's four separate commands versus one `codebook` call. For comprehensive variable examination, `codebook` is far more efficient.

Moreover, `codebook` adapts its output to the variable type. For categorical variables, it automatically produces a frequency table rather than meaningless statistics like "mean region code". Let's see how.

### Codebook output for categorical variables

Now examine a categorical variable -- geographic region:

```stata
codebook region
```

Output:
```
region                                                Geographic region
---------------------------------------------------------------------------
                  type:  numeric (byte)
                 label:  region_lbl

                 range:  [1,3]                        units:  1
         unique values:  3                        missing .:  0/12,672

            tabulation:  Freq.   Numeric  Label
                         2,416         1  Northern
                         6,547         2  Central
                         3,709         3  Southern
```

The output structure is similar but the content adapts to the categorical nature of the variable.

**Type and label**: `numeric (byte)` indicates numeric storage (using minimal memory since only three values exist), but `label: region_lbl` tells us value labels are attached. These labels translate the numeric codes (1, 2, 3) into meaningful text (Northern, Central, Southern).

**Range and unique values**: Range [1,3] with 3 unique values confirms three categories. If you saw 5 unique values when the codebook lists only 3 labeled categories, you'd know some households have codes (like 4 or 5) not included in the labeling scheme -- a data quality issue to investigate.

**Tabulation**: Instead of mean and percentiles (which would be nonsensical for categorical data), `codebook` produces a frequency table:
- 2'416 households (19.1%) in Northern region
- 6'547 households (51.7%) in Central region
- 3'709 households (29.3%) in Southern region

This immediately reveals that the sample has unequal regional distribution, with Central region comprising over half of all observations. For analysis requiring regional comparisons, you'd note that Northern region estimates will be based on fewer observations (potentially less precise) than Central region estimates.

The tabulation also confirms no missing values -- the frequencies sum to 12'672, matching the total observation count.

### Codebook reveals data quality issues immediately

Consider what happens when you examine a variable with problems. Suppose you run:

```stata
codebook age_head
```

And see output like:
```
age_head                                        Age of household head
---------------------------------------------------------------------------
                  type:  numeric (byte)

                 range:  [14,127]                     units:  1
         unique values:  76                      missing .:  0/12,672

                  mean:   47.23
              std. dev:   15.84

           percentiles:        10%       25%       50%       75%       90%
                                28        37        45        58        68
```

Look carefully at the range: [14, 127]. While 14 is plausible (some household heads in developing countries are quite young, especially in female-headed households where older daughters assume headship), 127 is implausible as an age. Either:

1. This is a data entry error (someone typed "127" instead of "27")
2. This is a code for missing data (many datasets use 99, 127, or 999 to represent missing values before they're properly converted to STATA's `.` missing code)
3. There truly exists a 127-year-old household head (highly unlikely but verifiable)

Without `codebook`, you might never notice this value. The mean (47.23) looks reasonable. The standard deviation (15.84) seems fine. But the maximum value reveals a problem requiring investigation.

You'd follow up with:

```stata
list hhid age_head if age_head > 100
```

This shows which specific household(s) have implausible ages, allowing you to check the original survey data or consult with data providers about whether this represents an error or a missing data code that needs recoding.

This example illustrates codebook's value as a data quality diagnostic. It doesn't just describe variables -- it exposes problems that would otherwise contaminate your analysis.

:::{admonition} Professional habit
:class: tip

Never analyze a variable without first running `codebook` on it. This five-second command prevents countless hours of debugging mysterious results caused by data issues you never knew existed. Make it automatic: type `codebook varname` immediately after deciding to include a variable in your analysis.
:::

## Selective codebook use

For the Malawi LSMS dataset with 83 variables, running `codebook` on every single variable produces overwhelming output. A strategic approach is necessary.

### The three-tier exploration strategy

**Tier 1: Overview with describe and codebook, compact**

Start with `describe` (covered in section 1.4) to see all variables at once. For a quick summary of all variables without detailed output for each, use:

```stata
codebook, compact
```

This produces a condensed table showing variable name, number of observations, number of unique values, missing count, and min/max for each variable in your dataset:

Output (abbreviated):
```
Variable      Obs  Unique    Missing       Min        Max  Label
----------------------------------------------------------------------------------
hhid       12,672  12,672          0                      Household ID
region     12,672       3          0         1          3  Geographic region
district   12,672      33          0         1         33  District
urban      12,672       2          0         0          1  Urban/rural location
hhsize     12,672      18          0         1         20  Household size
pcexp      12,672  12,671          0  28'745.5  8'937'241  Per capita consumption
poor       12,672       2          0         0          1  Poverty status
age_head   12,672      76          0        14        127  Age of household head
educ_head  12,672       5         89         0          4  Education of household head
[... additional variables ...]
----------------------------------------------------------------------------------
```

This compact overview allows you to quickly:
- Identify which variables have missing data (check Missing column)
- Spot potential identifier variables (unique values = total observations)
- See ranges for continuous variables
- Flag variables needing detailed investigation

For the Malawi data, this compact view immediately reveals:
- `hhid` is a perfect identifier (12'672 unique values in 12'672 observations)
- `region` has 3 categories, `district` has 33, `urban` is binary
- `educ_head` has 89 missing values (0.7% missing rate)
- `age_head` maximum of 127 looks suspicious (as discussed earlier)
- `pcexp` is complete with no missing values

**Tier 2: Detailed codebook for key analysis variables**

After the overview, run full `codebook` on variables central to your analysis. If investigating poverty determinants, you'd examine:

```stata
codebook pcexp poor hhsize age_head educ_head urban region
```

This produces detailed output for your seven key variables -- manageable in length but comprehensive in information. These are the variables you'll use in statistical models or descriptive analysis, so you need to understand their distributions thoroughly.

**Tier 3: Spot-checking based on overview findings**

The compact overview flagged `age_head` as potentially problematic $(\text{max} = 127)$. Use full codebook to investigate:

```stata
codebook age_head
```

If compact codebook showed many missing values for a variable you thought was complete, examine it:

```stata
codebook educ_head
```

This shows 89 missing values. The detailed output might reveal whether missingness is concentrated in certain regions or household types -- information you'd investigate further.

This three-tier approach -- overview, detailed examination of key variables, spot-checking flagged issues -- balances comprehensiveness with manageability.

### When to use which approach

**Use `describe` when**: You need to see all variable names and types quickly, particularly when first encountering a dataset or looking for a specific variable whose exact name you've forgotten.

**Use `codebook, compact` when**: You want to scan all variables for missing data patterns, identify potential problems, or get a quick sense of variable characteristics without detailed distributions.

**Use full `codebook varname` when**: You're about to analyze a variable and need complete information about its distribution, missingness, and data quality.

**Use multiple variables in one command** (`codebook var1 var2 var3`) when: You're examining a related set of variables and want comprehensive output for all of them in one go. Output will be sequential -- full codebook for var1, then var2, then var3.

:::{admonition} Workflow efficiency tip
:class: tip

In your do-file, create a section structure like:

```stata
* ============================================
* DATA EXPLORATION
* ============================================

* Overview
describe
codebook, compact

* Key analysis variables - detailed examination
codebook pcexp poor hhsize urban region

* Variables flagged for investigation
codebook age_head  // Suspicious max value
codebook educ_head // Missing data pattern
```

This documents your exploration process, making it reproducible and reviewable. When colleagues or supervisors ask "did you check for missing data?", your do-file provides evidence that you did.
:::

## Identifying variable types for analysis

Chapter B.1, section 3 taught you that variables come in different types -- binary, nominal categorical, ordinal categorical, and continuous -- and that each type requires different analytical approaches. You learned *conceptually* what these types mean and why they matter.

Now you need to *operationally* identify variable types when examining real data. The `codebook` command provides the clues you need to classify variables correctly.

### Classification clues from codebook output

**Clue 1: Number of unique values**

The "unique values" line in `codebook` output is your first classification indicator:

- **2 unique values**: Likely binary (yes/no, male/female, urban/rural, poor/non-poor)
- **3-15 unique values**: Likely categorical (regions, education levels, occupation categories)
- **Many unique values** (hundreds or thousands): Likely continuous (income, age, test scores)

This rule has exceptions. Household size might show 18 unique values (household sizes 1 through 18) but is conceptually discrete/count rather than truly continuous. Age might be continuous conceptually but if rounded to integers, shows only as many unique values as the range. Context matters.

**Clue 2: Value labels**

Presence of value labels (e.g., `label: region_lbl`) indicates a categorical variable. Continuous variables rarely have value labels; what would it mean to label every distinct income value?

However, some datasets attach labels to continuous variables as metadata. Check whether the labels describe the variable (e.g., "Income in US dollars") or describe categories (e.g., "1 = Northern, 2 = Central, 3 = Southern"). The latter signals categorical; the former is just documentation.

**Clue 3: Range and plausibility**

A variable ranging [0, 1] with two unique values is clearly binary. A variable ranging [1, 5] with 5 unique values might be ordinal (e.g., Likert scale: 1=Strongly disagree to 5=Strongly agree).

A variable ranging [28'745, 8'937'241] with 12'671 unique values is clearly continuous.

**Clue 4: Tabulation vs. percentiles**

When you run `codebook`, STATA decides whether to show a frequency tabulation or percentile statistics based on the number of unique values. If you see a tabulation with frequencies and percentages, STATA classified it as categorical. If you see percentiles and mean/SD, STATA classified it as continuous.

STATA's heuristic: if unique values $\leq 9$, show tabulation; if $> 9$, show percentiles. This works well but isn't perfect. A 1-10 Likert scale has 10 unique values and would show percentiles, even though you might prefer tabulation.

### Classifying the Malawi LSMS variables

Let's practice classification on several variables from the dataset:

**Variable 1: `urban`**
```stata
codebook urban
```
Output shows: 2 unique values (0, 1), labeled (0=Rural, 1=Urban)
**Classification**: Binary categorical

**Variable 2: `region`**
```stata
codebook region
```
Output shows: 3 unique values, labeled (Northern, Central, Southern), tabulation provided
**Classification**: Nominal categorical (no inherent ordering to regions)

**Variable 3: `educ_head`**
```stata
codebook educ_head
```
Output shows: 5 unique values (0-4), labeled (0=None, 1=Primary, 2=Secondary, 3=Tertiary, 4=Other), tabulation provided
**Classification**: Ordinal categorical (clear ordering from no education to tertiary)

**Variable 4: `hhsize`**
```stata
codebook hhsize
```
Output shows: 18 unique values (1-20), no labels, tabulation provided
**Classification**: Discrete count variable (conceptually continuous but takes only integer values)

**Variable 5: `pcexp`**
```stata
codebook pcexp
```
Output shows: 12'671 unique values, no labels, percentiles provided
**Classification**: Continuous

**Variable 6: `poor`**
```stata
codebook poor
```
Output shows: 2 unique values (0, 1), labeled (0=Non-poor, 1=Poor), tabulation provided
**Classification**: Binary categorical

### Why classification matters for analysis

Correctly identifying variable types determines which STATA commands you use and which statistics you calculate:

**For binary and categorical variables**:
- Use `tabulate` to see frequency distributions (section 3)
- Calculate proportions, not means
- In regression, use as categorical predictors (dummy variables)
- Report mode as measure of central tendency

**For continuous variables**:
- Use `summarize` for mean, SD, min, max (section 4)
- Use `summarize, detail` for percentiles
- Calculate mean, median, or both depending on distribution shape
- In regression, use as continuous predictors

**For ordinal variables**:
- Treat as categorical for descriptive statistics (use `tabulate`)
- Consider treating as continuous in some analyses if assuming equal intervals
- Report median or modal category as central tendency

Misclassifying variables leads to analytical errors. Calculating the "average region code" (mean of 1, 2, 3 for Northern, Central, Southern) is mathematically possible but conceptually meaningless. Treating household size as categorical when it's fundamentally a count variable wastes information and reduces statistical power.

:::{admonition} Practice exercise 2.1
:class: note

Using the LSMS dataset you loaded in section 1, run `codebook` on the following variables and classify each as binary, nominal categorical, ordinal categorical, discrete/count, or continuous:

1. `poor` -- poverty status
2. `district` -- district location
3. `age_head` -- age of household head
4. `pcexp` -- per capita expenditure
5. `hhsize` -- household size

For each variable, write a brief justification in your do-file explaining why you classified it that way. Include:
- Number of unique values from codebook output
- Whether value labels exist and what they indicate
- Whether tabulation or percentiles appear in output
- Your final classification

This exercise builds the habit of systematically examining variables before analysis rather than making assumptions about their types.
:::

### Handling ambiguous cases

Some variables defy easy classification. Age is fundamentally continuous but measured in integer years (discrete). Education years completed is technically discrete but often treated as continuous in analysis. Income deciles are ordinal but evenly spaced, tempting continuous treatment.

When classification is ambiguous:

1. **Consult the data documentation**: Survey codebooks often specify intended variable types
2. **Consider your research question**: Are you interested in age as a precise quantity (treat as continuous) or age groups (categorize into bins)?
3. **Examine the distribution**: If a supposedly continuous variable shows only 5-6 unique values, treat it as categorical regardless of theoretical continuity
4. **Follow disciplinary conventions**: Economists often treat Likert scales as continuous; psychologists more often treat them as ordinal

The key is to make *deliberate* choices about classification based on `codebook` evidence and analytical needs, rather than proceeding blindly and discovering classification errors after obtaining nonsensical results.

:::{admonition} Quick reference: Variable type identification
:class: tip

| Characteristic | Binary | Categorical | Ordinal | Continuous |
|---|---|---|---|---|
| Unique values | 2 | 3-15 typically | 3-10 typically | Many (100+) |
| Value labels | Usually yes | Usually yes | Usually yes | Rarely |
| Codebook shows | Tabulation | Tabulation | Tabulation | Percentiles |
| Example | Urban/rural | Region | Education level | Income |
| Primary statistic | Proportion | Frequencies | Median category | Mean or median |
| STATA command | `tabulate` | `tabulate` | `tabulate` | `summarize` |
:::

## Summary: know your variables thoroughly

This section introduced comprehensive variable examination using STATA's `codebook` command. You learned to extract and interpret detailed information about variable distributions, identify data quality issues, use strategic approaches to examine datasets with many variables, and classify variables by type to guide subsequent analysis.

**Key command introduced**:
- `codebook varname` -- comprehensive variable information including type, range, unique values, missing data, and either tabulation (categorical) or percentiles (continuous)
- `codebook, compact` -- condensed overview of all variables showing basic characteristics in table format

**Skills developed**:
- Reading codebook output for continuous variables (mean, SD, percentiles, range, missing count)
- Reading codebook output for categorical variables (frequency tabulations, value labels)
- Using codebook to detect data quality issues (implausible values, unexpected missingness, mislabeled categories)
- Implementing a three-tier exploration strategy (overview → key variables → flagged issues)
- Classifying variables as binary, categorical, ordinal, or continuous based on codebook evidence

**Analytical principle**:
Variable examination is not preliminary busywork -- it's essential investigation that prevents errors, reveals patterns, and enables valid statistical analysis. Analysts who skip thorough variable examination inevitably produce flawed results. Those who systematically examine variables using `codebook` build analysis on solid foundations.

The next section (section 3) applies this foundation by learning to describe categorical variables in detail using frequency tables and cross-tabulations. You'll see how the variable type classification developed here determines which analytical approaches to use.

