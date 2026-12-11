# Comparing groups: conditional statistics

## The power of conditional analysis

Policy questions rarely ask about populations as a whole. Instead, they focus on differences between groups: Do urban and rural households have different income levels? Are educational outcomes better in some regions than others? Did a program work differently for men and women? Answering these questions requires comparing statistics across subgroups -- what we call **conditional statistics**.

Consider a household survey dataset with 5'000 observations. Calculating the mean household income tells you something about the average household, but it hides crucial variations. Households in cities may earn substantially more than those in rural areas. Households headed by women may face different economic circumstances than those headed by men. Regional differences may reveal where policy interventions are most needed. Without conditional statistics, these patterns remain invisible.

STATA provides two main approaches for conditional analysis:
- The `if` qualifier: Calculate statistics for a specific subset
- The `by` prefix: Calculate statistics separately for each group

This section shows you how to use both approaches to reveal the patterns that matter for policy analysis.

## Single condition: the if qualifier

### Basic syntax

The `if` qualifier tells STATA to calculate statistics only for observations meeting a specific condition. The syntax is:

```stata
command if condition
```

For example, if you want to know the average household income only for urban households, you would write:

```stata
summarize income if urban == 1
```

STATA processes this command in two steps. First, it identifies which observations have `urban` equal to 1. Second, it calculates the summary statistics using only those observations. The result shows you statistics for urban households only.

### Comparison operators

To specify conditions, you need comparison operators. STATA uses the following:

- `==` equal to
- `!=` not equal to
- `>` greater than
- `<` less than
- `>=` greater than or equal to
- `<=` less than or equal to

**Critical note**: The comparison operator for "equal to" is two equal signs (`==`), not one. A single equal sign (`=`) is used for assignment, not comparison, and using it in an `if` statement will cause an error or unexpected behavior.

### Practical example: urban-rural comparisons

Using the LSMS dataset, suppose you want to compare household consumption between urban and rural areas. The variable `urban` equals 1 for urban households and 0 for rural households. The variable `consumption` measures total household consumption in local currency.

First, examine urban households:

```stata
summarize consumption if urban == 1
```

This produces output similar to:

```
    Variable |        Obs        Mean    Std. Dev.       Min        Max
-------------+---------------------------------------------------------
 consumption |      2'108    245'872       98'234    45'000    780'000
```

Now examine rural households:

```stata
summarize consumption if urban == 0
```

```
    Variable |        Obs        Mean    Std. Dev.       Min        Max
-------------+---------------------------------------------------------
 consumption |      2'892    142'567       67'890    28'000    520'000
```

**Policy interpretation**: Urban households in this dataset consume substantially more on average -- 245'872 versus 142'567 in local currency. This 72% difference reveals significant urban-rural inequality. Urban households also show greater variation (higher standard deviation), suggesting more income diversity in cities. The minimum consumption is higher in urban areas (45'000 vs. 28'000), indicating that even the poorest urban households consume more than the poorest rural ones.

These numbers raise policy questions: Does the urban-rural gap reflect differences in income, prices, or both? Should poverty reduction programs target rural areas more heavily? Are the comparison groups really comparable, or do urban and rural households differ in size, composition, or other characteristics that affect consumption?

### Common mistakes with conditions

**Mistake 1: Single equals sign**

```stata
summarize consumption if urban = 1  // WRONG
```

Using a single `=` will cause an error. Always use `==` for comparisons.

**Mistake 2: Forgetting quotes for string variables**

If you have a string variable like `region` that takes values like "North", "South", "East", and "West", you must put the value in quotes:

```stata
summarize consumption if region == "North"  // CORRECT
summarize consumption if region == North    // WRONG
```

Without quotes, STATA looks for a variable named North, which does not exist.

**Mistake 3: Confusing value labels with actual values**

Value labels are the text descriptions STATA shows for numeric variables. The underlying data is still numeric. If `urban` is coded as 1 and 2 with labels "Urban" and "Rural", you must use the numbers in your condition:

```stata
summarize consumption if urban == 1     // CORRECT
summarize consumption if urban == Urban // WRONG
```

Use the `nolabel` option with `tabulate` to see the actual numeric values: `tab urban, nolabel`

## Multiple conditions: combining criteria with AND and OR

### The AND operator: both conditions must be true

Many policy questions require multiple conditions. For example: What is average consumption for urban households in the northern region? Or: What is the school enrollment rate for girls aged 6 to 12?

STATA uses the ampersand (`&`) as the AND operator. Both conditions must be true for an observation to be included.

**Syntax:**
```stata
command if condition1 & condition2
```

**Example: Urban households in northern region**

```stata
summarize consumption if urban == 1 & region == 1
```

This calculates summary statistics only for observations where `urban` equals 1 AND `region` equals 1. If a household is urban but in a different region, it is excluded. If a household is in the northern region but is rural, it is also excluded.

**Example: Age ranges**

```stata
summarize enrolled if age >= 6 & age <= 12
```

This examines school enrollment for children aged 6 to 12, inclusive. The condition `age >= 6` means "age is greater than or equal to 6", and `age <= 12` means "age is less than or equal to 12". Only children meeting both criteria are included.

**Example: Three or more conditions**

You can chain multiple conditions together:

```stata
summarize consumption if urban == 1 & region == 1 & hhsize >= 5
```

This examines consumption for urban households in region 1 with five or more members. All three conditions must be true.

### The OR operator: at least one condition must be true

Sometimes you want observations that meet any of several criteria. For example: households receiving either remittances or pension income. Or: households in the northern or southern regions.

STATA uses the vertical bar or pipe character (`|`) as the OR operator. At least one condition must be true for an observation to be included.

**Syntax:**
```stata
command if condition1 | condition2
```

**Example: Remittances or pension income**

```stata
summarize consumption if remittances > 0 | pension > 0
```

This includes households that receive remittances, households that receive pension income, and households that receive both. A household is excluded only if both `remittances` and `pension` equal zero.

**Example: Multiple regions**

```stata
summarize consumption if region == 1 | region == 2
```

This combines statistics for region 1 and region 2. You might use this to analyze northern and southern regions together while excluding eastern and western regions.

### Combining AND and OR with parentheses

For complex conditions, you may need to combine AND and OR logic. Use parentheses to control the order of evaluation.

**Example: Urban households in north or south**

```stata
summarize consumption if urban == 1 & (region == 1 | region == 2)
```

The parentheses ensure STATA first identifies households in region 1 or region 2, then filters for urban households within those regions. Without parentheses, the logic would be ambiguous.

**Example: Targeting criteria for a social program**

Suppose a program targets either: (a) rural households with low consumption, or (b) urban households with elderly heads and low consumption. The condition would be:

```stata
list hhid if (urban == 0 & consumption < 100000) | (urban == 1 & hhhead_age >= 65 & consumption < 100000)
```

This uses the `list` command to show household IDs meeting the targeting criteria. The parentheses make the logic clear: either the first set of conditions is true, or the second set is true.

### A critical warning about missing values

STATA treats missing values (represented by a period `.`) as very large numbers -- larger than any actual value. This creates a common error:

```stata
summarize consumption if consumption > 100000
```

This appears to select households with consumption above 100'000. But it also includes all households with missing consumption data, because missing (`.`) is greater than 100'000.

**Solution 1: Explicitly exclude missing**

```stata
summarize consumption if consumption > 100000 & consumption < .
```

The condition `consumption < .` excludes missing values.

**Solution 2: Use the missing() function**

```stata
summarize consumption if consumption > 100000 & !missing(consumption)
```

The `!missing(consumption)` condition means "consumption is not missing". The exclamation point (`!`) means "not".

**Best practice**: When using greater than (`>`) or less than (`<`) operators, always consider whether missing values could affect your results. Add an explicit condition to exclude them if necessary.

## Comparing groups with the by prefix

### Why use by instead of repeated if statements?

You have seen how to compare groups using separate `if` statements:

```stata
summarize consumption if region == 1
summarize consumption if region == 2
summarize consumption if region == 3
summarize consumption if region == 4
```

This works, but it is inefficient and error-prone when you have many groups. The `by` prefix provides a better approach: it runs the command separately for each value of a grouping variable, producing all results with a single command.

### Basic syntax with by

**Syntax:**
```stata
sort groupvar
by groupvar: command
```

The `by` prefix requires the data to be sorted by the grouping variable first. If the data is not sorted, STATA will display an error message.

**Example: Consumption by region**

```stata
sort region
by region: summarize consumption
```

STATA produces separate output for each region:

```
-> region = 1

    Variable |        Obs        Mean    Std. Dev.       Min        Max
-------------+---------------------------------------------------------
 consumption |      1'247    198'456       89'234    32'000    680'000

-> region = 2

    Variable |        Obs        Mean    Std. Dev.       Min        Max
-------------+---------------------------------------------------------
 consumption |      1'089    167'234       76'543    28'000    590'000

-> region = 3

    Variable |        Obs        Mean    Std. Dev.       Min        Max
-------------+---------------------------------------------------------
 consumption |      1'423    215'678       94'567    38'000    720'000

-> region = 4

    Variable |        Obs        Mean    Std. Dev.       Min        Max
-------------+---------------------------------------------------------
 consumption |      1'241    189'123       81'234    35'000    640'000
```

**Policy interpretation**: Region 3 has the highest average consumption (215'678), while region 2 has the lowest (167'234). The difference is about 29%. Region 3 also has the most observations (1'423 households), while region 2 has the fewest (1'089). This reveals both economic disparities and differences in regional population density or sampling.

### The bysort shortcut

Typing `sort` and `by` as separate commands becomes tedious. STATA provides `bysort` as a shortcut that sorts and processes in one step:

```stata
bysort region: summarize consumption
```

This is exactly equivalent to:

```stata
sort region
by region: summarize consumption
```

Use `bysort` for cleaner, more efficient code.

### When to use by versus separate if statements

**Use `by`/`bysort` when:**
- You want statistics for all groups of a categorical variable
- The groups are defined by a single variable (or you can create one)
- You want to avoid repetitive typing

**Use separate `if` statements when:**
- You need only a few specific subgroups, not all groups
- Your subsets are defined by complex conditions that cannot be captured in a single grouping variable
- You want to compare specific groups side-by-side without scrolling through output

Both approaches are valid. Choose the one that makes your code clearer and your workflow more efficient.

## Advanced group comparisons: the tabstat command

### Limitations of by prefix

The `by` prefix produces separate output blocks for each group, which can be difficult to compare. You must scroll through the results to compare means across regions, for example. For policy briefs or reports, you often want a single table showing all groups side by side.

The `tabstat` command solves this problem.

### Basic syntax

**Syntax:**
```stata
tabstat varlist, by(groupvar) statistics(statlist)
```

- `varlist`: One or more variables to summarize
- `by(groupvar)`: The grouping variable
- `statistics(statlist)`: Which statistics to display

**Example: Consumption by region**

```stata
tabstat consumption, by(region) statistics(mean sd min max n)
```

This produces a clean table:

```
Summary for variables: consumption
     by categories of: region

   region |      mean        sd       min       max         N
----------+--------------------------------------------------
        1 |  198'456   89'234    32'000   680'000     1'247
        2 |  167'234   76'543    28'000   590'000     1'089
        3 |  215'678   94'567    38'000   720'000     1'423
        4 |  189'123   81'234    35'000   640'000     1'241
----------+--------------------------------------------------
    Total |  193'254   86'729    28'000   720'000     5'000
```

**Advantages:**
- All groups in one table for easy comparison
- Total row at bottom shows overall statistics
- Clean format suitable for including in reports
- Choose exactly which statistics to display

### Available statistics

Common statistics you can request:

- `mean` -- arithmetic mean
- `median` -- 50th percentile
- `sd` -- standard deviation
- `var` -- variance
- `min` -- minimum value
- `max` -- maximum value
- `range` -- maximum minus minimum
- `sum` -- sum of all values
- `n` -- number of non-missing observations
- `p25` -- 25th percentile
- `p50` -- 50th percentile (median)
- `p75` -- 75th percentile

You can request multiple statistics, separated by spaces:

```stata
tabstat consumption, by(region) statistics(mean p25 p50 p75 sd)
```

### Multiple variables

`tabstat` can summarize several variables at once:

```stata
tabstat consumption income, by(region) statistics(mean sd n)
```

This produces:

```
Summary statistics: mean, sd, N
     by categories of: region

   region | consump~n   income
----------+----------------------
        1 |  198'456  235'678
          |   89'234  102'345
          |    1'247    1'247
----------+----------------------
        2 |  167'234  198'765
          |   76'543   87'654
          |    1'089    1'089
----------+----------------------
        3 |  215'678  256'789
          |   94'567  109'876
          |    1'423    1'423
----------+----------------------
        4 |  189'123  223'456
          |   81'234   93'456
          |    1'241    1'241
----------+----------------------
    Total |  193'254  229'123
          |   86'729   99'234
          |    5'000    5'000
----------+----------------------
```

Each variable gets its own column, with the requested statistics shown in rows within each region.

### Comparing tabstat and bysort

Consider the same analysis using both approaches:

**Using bysort:**
```stata
bysort urban: summarize consumption
```

Produces:
```
-> urban = 0
    Variable |        Obs        Mean    Std. Dev.       Min        Max
-------------+---------------------------------------------------------
 consumption |      2'892    142'567       67'890    28'000    520'000

-> urban = 1
    Variable |        Obs        Mean    Std. Dev.       Min        Max
-------------+---------------------------------------------------------
 consumption |      2'108    245'872       98'234    45'000    780'000
```

**Using tabstat:**
```stata
tabstat consumption, by(urban) statistics(mean sd min max n)
```

Produces:
```
Summary for variables: consumption
     by categories of: urban

    urban |      mean        sd       min       max         N
----------+--------------------------------------------------
        0 |  142'567   67'890    28'000   520'000     2'892
        1 |  245'872   98'234    45'000   780'000     2'108
----------+--------------------------------------------------
    Total |  186'453   91'234    28'000   780'000     5'000
```

Both show the same information. `tabstat` is more compact and easier to read. Use whichever format suits your needs.

### Practice exercise

Using the LSMS dataset (or your own data), complete this exercise:

1. Choose a continuous outcome variable (such as consumption, income, or years of education)
2. Choose a categorical grouping variable (such as region, urban/rural, or education level of household head)
3. Compare the outcome across groups using three methods:
   - Conditional `summarize` with `if` statements for two groups
   - `bysort` with `summarize`
   - `tabstat`
4. Write a short interpretation (2-3 sentences) of what the differences reveal

This exercise builds familiarity with all three approaches so you can choose the most appropriate method for each analysis.

## Policy-relevant group comparisons

Conditional statistics are not just a technical skill -- they are the foundation of equity analysis, program evaluation, and policy targeting. This section shows three common applications.

### Application 1: equity analysis across socioeconomic groups

Many policy questions focus on equity: Are benefits distributed fairly? Do disadvantaged groups have worse outcomes?

Household surveys often include a measure of socioeconomic status (SES), sometimes organized into quintiles where 1 represents the poorest 20% of households and 5 represents the richest 20%.

**Example: Education access by wealth quintile**

```stata
tabstat enrolled_children, by(wealth_quintile) statistics(mean n)
```

Hypothetical output:

```
Summary for variables: enrolled_children
     by categories of: wealth_quintile

  wealth_q~e |      mean         N
-------------+--------------------
           1 |      0.73     1'235
           2 |      0.81     1'198
           3 |      0.87     1'052
           4 |      0.92       987
           5 |      0.96       823
-------------+--------------------
       Total |      0.84     5'295
```

**Policy interpretation**: School enrollment shows a clear wealth gradient. In the poorest quintile, 73% of children are enrolled. In the richest quintile, 96% are enrolled. The 23 percentage point gap reveals significant inequality in education access. Policy responses might include targeted scholarships, school fee waivers, or cash transfer programs conditional on school attendance for the poorest households.

Notice also that the sample size decreases in higher quintiles. This could reflect survey design (fewer wealthy households sampled) or demographics (wealthier households have fewer children on average).

### Application 2: preliminary program evaluation

Before estimating program impacts using rigorous methods (covered in later chapters), you often want a simple comparison between program participants and non-participants.

**Example: Agricultural training program**

Suppose a program trains farmers in improved agricultural techniques. The variable `trained` equals 1 for participating farmers and 0 for non-participants. The outcome is crop yield in kilograms per hectare.

```stata
tabstat crop_yield, by(trained) statistics(mean sd n)
```

Hypothetical output:

```
Summary for variables: crop_yield
     by categories of: trained

  trained |      mean        sd         N
----------+--------------------------------
        0 |    2'450       678     1'823
        1 |    2'890       721       542
----------+--------------------------------
    Total |    2'580       712     2'365
```

**Interpretation**: Trained farmers have higher average yields (2'890 kg/ha) than untrained farmers (2'450 kg/ha) -- an 18% difference. This suggests the program may be effective.

**Critical caveat**: This is NOT proof that training caused higher yields. Farmers who chose to participate may have been more motivated, better educated, or farming better land even before the program. This descriptive comparison is a useful starting point, but rigorous impact evaluation (Chapter B.7) is needed to establish causation.

### Application 3: identifying regional disparities for policy targeting

Governments often want to know which regions lag behind so they can target investments appropriately.

**Example: Access to improved water sources by region**

```stata
tabstat improved_water, by(region) statistics(mean n)
```

Where `improved_water` is a binary variable (1 if household has access to improved water source, 0 otherwise).

Hypothetical output:

```
Summary for variables: improved_water
     by categories of: region

   region |      mean         N
----------+--------------------
        1 |      0.89     1'247
        2 |      0.56     1'089
        3 |      0.78     1'423
        4 |      0.65     1'241
----------+--------------------
    Total |      0.72     5'000
```

**Policy interpretation**: Region 2 has the lowest access to improved water -- only 56% of households, compared to 89% in region 1. This 33 percentage point gap suggests region 2 should be a priority for water infrastructure investments. Region 4 also lags substantially (65%), while regions 1 and 3 have relatively good coverage.

The sample sizes are fairly balanced, so the differences are not artifacts of small samples in particular regions.

**Next step**: A policy analyst might break this down further by urban and rural areas within regions:

```stata
bysort region urban: summarize improved_water
```

This reveals whether the regional disparities are concentrated in rural areas or affect urban areas as well.

### Combining conditional analysis with policy questions

Every conditional statistic should answer a policy question:

- **Equity**: How do outcomes differ between advantaged and disadvantaged groups?
- **Targeting**: Which subgroups most need intervention?
- **Program design**: Do programs need different approaches for different groups?
- **Evaluation**: Did the program work equally well for everyone, or better for some groups than others?

As you analyze data, continually ask: What does this comparison reveal? What are the policy implications? Who should act on this information?

## Summary

:::{tip} Section summary
**Conditional statistics** reveal patterns hidden in overall averages. By comparing groups, you can identify disparities, assess equity, and inform policy targeting.

**Key STATA tools:**
- `if` qualifier: Filter observations based on one or more conditions
- `by` prefix: Run commands separately for each group (requires sorting first)
- `bysort`: Sort and group in a single command
- `tabstat`: Create comparison tables with flexible statistics

**Comparison operators:** `==` (equal), `!=` (not equal), `>` (greater than), `<` (less than), `>=` (greater than or equal), `<=` (less than or equal)

**Logical operators:** `&` (AND -- both conditions must be true), `|` (OR -- at least one condition must be true)

**Common mistakes to avoid:**
- Using `=` instead of `==` for comparisons
- Forgetting quotes for string variables
- Not excluding missing values when using `>` or `<` operators
- Forgetting to sort before using `by` prefix

**Policy applications:** Conditional statistics are essential for equity analysis, program evaluation, and identifying which groups or regions need targeted interventions.
:::

:::{figure} /_static/figures/B.05.05.1.png
---
align: center
---
:::

:::{container} placeholder
**Overview** of logical operators and comparison operators with examples for quick reference.
:::
