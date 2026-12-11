## Handling missing values

Missing data is perhaps the most common problem in real-world datasets. Survey respondents skip questions, administrative records have gaps, sensors fail, and forms get submitted incomplete. How you identify and handle missing values can profoundly affect your analysis -- and the policy decisions based on it.

This section teaches you to recognize missing values in STATA, understand their implications, and make transparent, defensible choices about how to handle them.

### Understanding missing values in STATA

STATA represents missing values with a single period (`.`). At first glance, this seems straightforward. The problem is that STATA treats the missing value symbol as a **very large positive number** -- essentially positive infinity. This quirk causes unexpected and potentially dangerous behavior if you're not careful.

**The problem: missing values in conditions**

Consider this seemingly innocent code:

```stata
// Create indicator for elderly (age 65+)
generate elderly = 1 if age >= 65
```

This command does not do what you might expect. Because `.` is treated as a very large number, the condition `age >= 65` evaluates to `true` for all missing values. Anyone with missing age data gets coded as elderly, which is clearly wrong.

**The solution: explicitly exclude missing values**

You must explicitly exclude missing values from your conditions:

```stata
// CORRECT: Exclude missing values explicitly
generate elderly = 1 if age >= 65 & age < .

// Alternative using the missing() function
generate elderly = 1 if age >= 65 & !missing(age)
```

Both approaches work. The first (`age < .`) exploits STATA's treatment of missing as infinity: all real numbers are less than infinity. The second uses the `missing()` function, which returns `true` if a value is missing and `false` otherwise. The exclamation mark (`!`) means "not," so `!missing(age)` means "age is not missing."

**Why this matters: a cautionary tale from Ethiopia**

In 2011, researchers analyzing Ethiopia's Productive Safety Net Programme initially reported that households with elderly members were significantly more likely to be chronically food insecure {cite:p}`berhane2011safety`. This finding seemed paradoxical given that the program specifically targeted vulnerable groups including the elderly. Upon investigation, the team discovered a coding error: missing values in the age variable had been inadvertently included when creating the "has elderly member" indicator. When missing values were properly excluded, the relationship disappeared {cite:p}`berhane2014impact`. The initial finding was an artifact of improper missing value handling, not a real pattern in the data.

This example underscores a critical principle: **missing values are not just a technical nuisance. They can silently corrupt your analysis and lead to wrong policy conclusions.**

:::{admonition} Warning: The missing value trap
:class: warning

STATA treats `.` (missing) as a very large positive number. This means:
- `.` > 100 evaluates to `true`
- `if age > 65` includes observations where age is missing
- Mathematical operations with missing values return missing

**Always** explicitly handle missing values in conditions and calculations using `& varname < .` or `& !missing(varname)`.
:::

### Identifying missing values

Before you can handle missing values appropriately, you need to know where they are and how many you have. STATA provides several commands for diagnosing missing data.

**Using codebook**

The `codebook` command shows missing value counts and percentages for each variable:

```stata
codebook income

// Example output:
// ----------------------------------------------------------------
// income                                   Household monthly income (USD)
// ----------------------------------------------------------------
//
//                   type:  numeric (float)
//
//                  range:  [150, 45000]                 units:  1
//          unique values:  3,847                    missing .:  1,234/15,234
//
//                   mean:   3,245.67
//               std. dev:   2,108.34
//
//            percentiles:        10%       25%       50%       75%       90%
//                               800      1,500     2,850     4,200     6,500
```

This output tells you that 1,234 observations (8.1% of 15,234) have missing values for income. This is your first critical diagnostic: **what percentage of your data is missing?**

**Counting missing observations**

You can count missing values explicitly:

```stata
// Count observations with missing income
count if missing(income)
// Result: 1,234

// Equivalent using the . symbol
count if income == .
// Result: 1,234

// Count observations with complete data
count if !missing(income)
// Result: 14,000
```

**Including missing in tabulations**

By default, `tabulate` excludes missing values from frequency tables. Use the `missing` option to see them:

```stata
// Default: missing values excluded
tabulate education_level

// Include missing values as a category
tabulate education_level, missing
```

Example output:

```
Education level |      Freq.     Percent        Cum.
----------------+-----------------------------------
        Primary |      5,432       39.07       39.07
      Secondary |      6,234       44.84       83.91
       Tertiary |      2,234       16.09      100.00
----------------+-----------------------------------
          Total |     13,900      100.00

// With missing option:

Education level |      Freq.     Percent        Cum.
----------------+-----------------------------------
        Primary |      5,432       35.64       35.64
      Secondary |      6,234       40.90       76.55
       Tertiary |      2,234       14.66       91.21
              . |      1,334        8.79      100.00
----------------+-----------------------------------
          Total |     15,234      100.00
```

Notice how the percentages change when missing values are included in the denominator. This matters when you report descriptive statistics: are you describing the full sample or only those with non-missing values?

**Using mdesc (if installed)**

The user-written command `mdesc` provides a quick overview of missing values across multiple variables:

```stata
// Install if needed
ssc install mdesc

// Check missing values for multiple variables
mdesc income education_level age gender
```

Example output:

```
    Variable    |     Missing          Total     Percent Missing
----------------+-----------------------------------------------
     income     |       1,234         15,234           8.10
education_level |       1,334         15,234           8.75
     age        |          45         15,234           0.30
     gender     |           0         15,234           0.00
----------------+-----------------------------------------------
```

This gives you a quick snapshot of data completeness across key variables, which is essential for planning your analysis strategy.

:::{container} placeholder
STATA **codeboook output** with annotations highlighting the missing value information
:::

### Why data are missing

Not all missing data are created equal. Understanding **why** data are missing helps you decide how to handle them. Missing data mechanisms fall into three categories, each with different implications {cite:p}`rubin1976inference,little2019statistical`:

**Missing Completely at Random (MCAR)**

Data are MCAR when the probability of being missing is unrelated to any variable, observed or unobserved. This is the ideal scenario but rare in practice.

*Example*: A random subset of survey forms were lost in a flood. The forms that survived vs. those that were lost have no systematic relationship to respondents' characteristics or answers.

**Missing at Random (MAR)**

Data are MAR when the probability of being missing depends on observed variables but not on the unobserved value itself.

*Example*: In a household survey in rural Bangladesh, income data are more likely to be missing for women than men because of cultural norms about women discussing finances with (often male) enumerators. <!-- citation needed --> Gender is observed, so you can account for this pattern. But conditional on gender, whether income is missing doesn't depend on the actual income value.

**Missing Not at Random (MNAR)**

Data are MNAR when the probability of being missing depends on the unobserved value itself. This is the most problematic scenario.

*Example*: In a survey about household assets in Kenya, wealthier households are less likely to report their income because they fear taxation or attracting attention {cite:p}`harttgen2013growth`. The missing values are systematically related to what the value would have been if observed.

Why does this distinction matter? Because it determines whether your analysis will be biased:

- **MCAR**: Standard methods (listwise deletion) produce unbiased estimates, though you lose statistical power.
- **MAR**: Standard methods can be biased, but you can adjust using the observed variables.
- **MNAR**: Standard methods are biased, and the bias is difficult or impossible to correct without strong assumptions.

In practice, you rarely know with certainty which mechanism applies. But you should **think carefully about why data might be missing** and report your assumptions transparently.

### 7.4 Strategies for handling missing values

Once you've identified missing values and thought about why they're missing, you must decide what to do. There are three main approaches, each with advantages and limitations.

#### Strategy 1: Leave values as missing (listwise deletion)

The simplest approach is to leave missing values as missing. Most STATA commands automatically exclude observations with missing values on the variables being analyzed. This is called **listwise deletion** or **complete case analysis**.

```stata
// Regression automatically drops observations with missing values
regress test_score household_income parent_education
// STATA will use only observations with non-missing values on all three variables
```

**When appropriate:**
- Data are missing completely at random (MCAR)
- Missingness is rare (< 5% on key variables)
- You have sufficient sample size after exclusions

**Advantages:**
- Simple and transparent
- No need to make assumptions about missing values
- Standard statistical theory applies

**Limitations:**
- Reduces sample size (loss of statistical power)
- Can introduce bias if data are not MCAR
- May exclude important subgroups systematically

**Documentation requirement:**

```stata
// ALWAYS document how missing values affect sample size
// Example comment in do-file:

/* Missing value analysis:
   - income: 1,234 observations missing (8.1%)
   - education: 1,334 observations missing (8.7%)
   - Final analysis sample: 13,105 observations (86.0% of original sample)
   - Decision: Listwise deletion justified because missingness appears random
     (no association between missingness and observed characteristics)
*/

// You might check this assumption:
tab gender if missing(income)
tab gender if !missing(income)
// If distributions are similar, missingness may be unrelated to gender
```

#### Strategy 2: Explicitly delete observations

Sometimes you want to create a complete-case dataset before analysis rather than relying on automatic exclusion.

```stata
// Drop observations missing on key analysis variables
drop if missing(income) | missing(education)

// Check impact
count
// Shows how many observations remain
```

**When appropriate:**
- You're conducting multiple analyses using the same variables
- You want to ensure all analyses use identical samples
- You need to merge datasets and want complete cases only

**Critical warning:** Unlike Strategy 1 where STATA temporarily excludes missing observations, `drop` **permanently removes them from your dataset**. Always save the original data first, and document your decision thoroughly.

```stata
/* Data preparation for analysis
   Original N = 15,234
   Dropped 2,129 observations (14.0%) with missing values on:
   - income (1,234 missing, 8.1%)
   - education (1,334 missing, 8.7%)
   - 439 observations had missing values on both variables
   Final analytical sample N = 13,105 (86.0%)
*/

drop if missing(income) | missing(education)
```

#### Strategy 3: Distinguish types of missing values

STATA allows you to define extended missing values (`.a`, `.b`, `.c`, ..., `.z`) to distinguish different reasons for missingness. This helps you make more nuanced decisions and provides transparency about data quality.

**Example: Survey non-response in a household income survey**

In household surveys, income might be missing for several reasons:
- Respondent refused to answer
- Respondent said "don't know"
- Question was not applicable (e.g., household has no income)
- Data lost or not recorded

Rather than coding all these as `.`, you can use extended missing values:

```stata
// First, identify why income is missing
// (Assume you have a variable income_missing_reason coded 1-4)

tabulate income_missing_reason

// Create extended missing values based on reason
replace income = .r if income_missing_reason == 1  // refused
replace income = .d if income_missing_reason == 2  // don't know
replace income = .n if income_missing_reason == 3  // not applicable
replace income = .m if income_missing_reason == 4  // missing/not recorded

// Now you can analyze patterns
tabulate income_missing_reason gender
// Are men more likely to refuse than women?

count if income == .r
// How many refusals?

count if income == .d
// How many "don't know" responses?
```

This approach lets you:
- Preserve information about **why** data are missing
- Analyze patterns in non-response
- Make different decisions for different types of missing (e.g., drop refusals but keep "not applicable")
- Provide transparent reporting about data quality

**Example from practice:**

In the 2018-19 Tanzania National Panel Survey, enumerators recorded different codes for non-response {cite:p}`nbs2019tanzania`. Researchers analyzing poverty dynamics used these codes to distinguish households that refused to report income (potentially wealthier and worried about taxation) from those who genuinely had no income in that period (potentially poorer and engaged in subsistence activities). Treating these two groups identically would have biased poverty estimates in unknown directions.

```stata
// Create analysis variables with appropriate handling by type
generate income_analysis = income

// Replace "not applicable" with zero (household has no cash income)
replace income_analysis = 0 if income == .n

// Keep refusals and "don't know" as missing (unknown values)
// Note: In STATA, .r and .d are already treated as missing for calculations

// Analyze sensitivity
summarize income_analysis  // includes former "not applicable" as zero
summarize income if income < .  // excludes all missing types
```

:::{tip} Extended missing values in practice

Extended missing values (`.a` through `.z`) are treated as missing in all STATA calculations, but you can distinguish between them in conditions:

```stata
// These are equivalent:
count if missing(income)
count if income >= .

// But you can be specific:
count if income == .r  // count refusals only
count if income == .d  // count "don't know" only
count if income > . & income < .z  // count any extended missing
```

All extended missing values are greater than `.` but less than `.z` in STATA's ordering: `. < .a < .b < ... < .z`
:::

:::{figure} /_static/figures/B.04.07.2.png
---
align: center
---
:::

### What about imputation?

You may have heard of **imputation** -- statistical techniques for filling in missing values with plausible estimates. Methods range from simple mean substitution to sophisticated multiple imputation algorithms {cite:p}`little2019statistical`.

Imputation is beyond the scope of this book for several reasons:

**First**, imputation requires strong assumptions about why data are missing. If those assumptions are wrong, imputation can introduce more bias than it removes. For beginning analysts, transparent handling of missing values (leaving them missing and reporting how many) is often safer than potentially misleading imputation.

**Second**, proper imputation is technically complex. Modern approaches like multiple imputation require creating several complete datasets with different imputed values, analyzing each separately, and combining results -- well beyond basic data preparation {cite:p}`schafer1997analysis`.

**Third**, in policy research, stakeholders and decision-makers often prefer transparent reporting of data limitations over black-box statistical adjustments. Saying "income data were missing for 8% of households, which we excluded from the analysis" is often more defensible than "we used predictive mean matching imputation" when presenting to a ministry of finance.

**If you encounter situations where imputation seems necessary** (e.g., missingness > 20% on key variables, clear MAR patterns you can model), consult with a statistician or methodologist. Imputation is a powerful tool, but it's also easy to misuse.

For the analyses in this book, we focus on transparent handling: identify missing values, understand patterns, make defensible choices, and report everything clearly.

### Documenting your decisions

Whatever strategy you choose, **documentation is essential**. Future readers of your research (including future you) need to understand:

- How much data were missing
- On which variables
- What you did about it
- Why you made that choice

**Example documentation in a do-file:**

```stata
/***********************************************************************
* MISSING VALUE ANALYSIS AND DECISIONS
* Dataset: National Education Survey 2022
* Analyst: Sarah Mwangi
* Date: 2024-01-15
***********************************************************************/

// STEP 1: Assess extent of missing data
codebook student_id age gender test_score household_income parent_education

/* FINDINGS:
   - student_id: 0 missing (0.0%) - good, unique identifier complete
   - age: 45 missing (0.3%) - minimal
   - gender: 0 missing (0.0%) - complete
   - test_score: 134 missing (0.9%) - students absent on test day
   - household_income: 1,234 missing (8.1%) - substantial missingness
   - parent_education: 1,334 missing (8.7%) - substantial missingness
*/

// STEP 2: Investigate patterns in missingness
// Are income and education missing for the same households?
count if missing(household_income) & missing(parent_education)
// Result: 439 observations missing both (2.9% of sample)

// Are certain groups more likely to have missing income?
tab urban if missing(household_income)
tab urban if !missing(household_income)
/* Result: Missing income more common in urban areas (12.3% vs 6.8%)
   Hypothesis: Urban households more likely to refuse income questions
   Implication: Data may be MAR (missing related to urbanicity) */

// STEP 3: Decision and implementation
/* DECISION: Use listwise deletion for income and parent_education

   Justification:
   - 8-9% missing is substantial but not catastrophic
   - Missingness appears MAR (related to observable urbanicity)
   - Will include urban/rural as control variable in analyses
   - Final sample size (13,105) sufficient for planned analyses
   - Alternative (imputation) requires assumptions we cannot verify

   Reporting: Will report sample sizes for all analyses and note that
   urban households were more likely to have missing data
*/

// Flag observations with complete data on key variables
generate complete_case = 1
replace complete_case = 0 if missing(household_income) | missing(parent_education)

label variable complete_case "=1 if complete data on income and parent education"

// Verify
tabulate complete_case
/*    complete_case |      Freq.     Percent        Cum.
   ----------------+-----------------------------------
                 0 |      2,129       13.97       13.97
                 1 |     13,105       86.03      100.00
   ----------------+-----------------------------------
           Total |     15,234      100.00
*/

// Save dataset with flag for later subsetting
save "data/education_cleaned.dta", replace

// For primary analyses, work with complete cases
keep if complete_case == 1
```

Notice how this documentation explains **what** was done, **why**, and **what the implications are**. This level of transparency is professional standard in policy research.

### Reporting missing values

When you present your analysis, you must report how missing values affected your sample. This is an ethical and scientific obligation.

**In a methods section:**

> "The original dataset contained 15,234 students. Household income was missing for 1,234 observations (8.1%) and parent education for 1,334 observations (8.7%). Missing values on these variables were more common among urban households (12.3%) than rural households (6.8%). We used listwise deletion, excluding observations with missing values on income or parent education, resulting in a final analytical sample of 13,105 students (86.0% of the original sample). Analyses including urbanicity as a control variable showed minimal differences in coefficients when comparing the full sample to the complete-case sample, suggesting that bias from selective missingness is limited."

**In a results table:**

```
Table 1: Sample characteristics (N=13,105)
----------------------------------------------------------
Variable                    n         Mean    SD    Missing
----------------------------------------------------------
Age (years)            13,105        16.3   1.8     45 (0.3%)
Test score (0-100)     12,971        67.2   14.5   134 (0.9%)
Household income (USD) 13,105     3,245.7  2108.3  [excluded]
Parent education       13,105         2.4    0.8   [excluded]
----------------------------------------------------------
Note: Sample restricted to students with complete data on
household income and parent education. Original sample: 15,234.
```

This transparency allows readers to judge for themselves whether missing data might bias your conclusions. It's the difference between research people can trust and research they must question.

