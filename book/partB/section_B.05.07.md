# Putting it all together: complete workflow

By now, you have learned individual commands for exploring data, calculating descriptive statistics, and comparing groups. But effective data analysis requires more than knowing individual commands -- it requires a systematic approach that ensures you understand your data thoroughly before drawing conclusions. In this section, we bring together everything from the previous sections into a complete, professional workflow that you can apply to any dataset you encounter.

Think of this workflow as a conversation with your data. You begin by introducing yourself (loading the data), then asking basic questions (what variables exist? how many observations?), moving to more detailed inquiries (what do the distributions look like? are there outliers?), and finally conducting focused investigations (how do outcomes differ across groups?). Each step builds on the previous one, and skipping steps can lead to errors or missed insights.

The workflow presented here is not merely academic -- it reflects how professional policy analysts approach new datasets in practice. Whether you are working with Living Standards Measurement Study (LSMS) household surveys, administrative records, or program evaluation data, this systematic approach will help you avoid common pitfalls and produce reliable, policy-relevant findings.

## Systematic data exploration checklist

The checklist below provides a step-by-step guide for exploring any dataset. While the specific commands may vary depending on your data and research questions, the overall logic remains constant: start broad, then narrow your focus, and always document what you find.

**Step 1: load and verify (30 seconds)**

Before you can analyze data, you need to ensure it loads correctly and contains what you expect.

```stata
* Set working directory
cd "C:/Users/YourName/PolicyData"

* Load data
use school_data.dta, clear

* Verify it loaded correctly
count
```

The `count` command is your first sanity check. Does the number of observations match what you expect? If you anticipate 500 schools but see 50, something went wrong. If you see 500,000, you may have loaded the wrong file. This simple check catches many errors before they propagate through your analysis.

**Step 2: understand structure (2 minutes)**

Once data is loaded, get oriented to its structure.

```stata
* Overview of all variables
describe

* Quick summary of all variables
codebook, compact

* Visual spot-check of first observations
browse in 1/20
```

The `describe` command shows you what variables exist, their types (numeric or string), and their labels. The `codebook, compact` option gives you a condensed view of all variables including missing data counts. Finally, `browse` lets you visually inspect the first 20 observations to verify that the data looks sensible.

**What to look for:**
- Do variable names make sense? Are they clearly labeled?
- How many variables are there? Is this manageable or overwhelming?
- What proportion of variables are categorical versus continuous?
- Do you see obvious data quality issues in the browser (e.g., impossible values)?

**Step 3: examine key variables (5 minutes)**

After understanding the overall structure, examine your key analysis variables in detail.

```stata
* Detailed examination of primary variables
codebook test_score enrollment teacher_ratio urban region

* Note findings in comments
// test_score: 487 obs (13 missing - 2.6%)
// enrollment: 500 obs (complete data)
// teacher_ratio: 495 obs (5 missing - 1%)
```

The full `codebook` command (without the `compact` option) provides comprehensive information about each variable: type, range, number of unique values, missing data patterns, and summary statistics. This is your most powerful exploratory command {cite:p}`statacorp2023`.

**What to look for:**
- How much missing data exists? Is it systematic or random?
- What is the range of values? Are there impossible values (e.g., negative ages, test scores above 100)?
- For categorical variables, how many categories exist? Are they balanced or skewed?
- For continuous variables, do the mean and standard deviation seem reasonable?

**Step 4: describe categorical variables (3 minutes)**

Generate frequency tables for your categorical variables to understand their distributions.

```stata
* Frequency tables for categorical variables
tab region
tab urban
tab region urban, row
```

Cross-tabulations (two-way tables) are particularly valuable for understanding relationships between categorical variables. The `row` option shows what percentage of each region is urban, which may reveal important patterns for your analysis.

**What to look for:**
- Are categories distributed evenly or is one category dominant?
- Do cross-tabulations reveal unexpected patterns?
- Are there very small categories that might cause problems in subgroup analysis?

**Step 5: describe continuous variables (5 minutes)**

Calculate summary statistics for continuous variables.

```stata
* Basic summaries
summarize test_score enrollment teacher_ratio

* Detailed statistics for key outcome variable
summarize test_score, detail
```

The basic `summarize` command gives you the essential five-number summary: count, mean, standard deviation, minimum, and maximum. Adding the `detail` option provides percentiles, which are crucial for understanding the full distribution and identifying potential outliers.

**What to look for:**
- Is the mean close to the median (50th percentile)? If not, the distribution is skewed.
- Are there extreme outliers? Check values beyond $\text{mean} \pm 3$ standard deviations.
- Do the minimum and maximum values make sense? A negative income or an age of 250 suggests data errors.

**Step 6: compare groups (5 minutes)**

Most policy questions involve comparing outcomes across groups. Calculate descriptive statistics separately for relevant subgroups.

```stata
* Compare urban and rural schools
tabstat test_score, by(urban) statistics(mean sd min max n)

* Compare across regions
bysort region: summarize test_score

* Multiple variables by group
tabstat test_score enrollment teacher_ratio, by(region) ///
    statistics(mean sd n)
```

Group comparisons often reveal the most policy-relevant findings in descriptive analysis. An overall average might hide substantial disparities between urban and rural areas, across regions, or between socioeconomic groups.

**What to look for:**
- Are there substantial differences between groups? How large are the gaps?
- Is one group much more variable than another?
- Do patterns hold across multiple outcome variables or are they specific to one measure?

**Step 7: document findings (5 minutes)**

The final step is to document what you found. Add comments to your do-file summarizing key findings, data quality issues, and next steps.

```stata
/*
KEY FINDINGS:
- Urban schools score 5.1 points higher than rural (75.2 vs 70.1)
- Regional variation is modest (71.2 to 73.5 points)
- 13 schools missing test scores - need to investigate why
- 2 schools score below 40 - potential outliers or data errors

NEXT STEPS:
- Investigate missing data patterns
- Verify low-scoring schools
- Create visualizations (Chapter B.4)
- Consider multivariate analysis (Chapter B.7)
*/
```

This documentation serves multiple purposes. It helps you remember your findings when you return to the analysis later. It communicates your process to collaborators or supervisors. And it creates a research trail showing how you moved from raw data to conclusions.

**Total time for comprehensive exploration:** Approximately 25 minutes. This is time well spent. Rushing to analysis without proper exploration leads to errors, misinterpretations, and wasted effort correcting problems later.

## Case study: complete analysis

Let us now see how the seven-step workflow operates in practice. Imagine you are a policy analyst who has just received an education dataset from a household survey. Your supervisor has asked you to prepare a brief descriptive analysis of school performance to inform policy discussions about education equity. You have two days to deliver initial findings.

**The scenario:**
- Dataset: 500 schools from a national education survey
- Variables: school identifier, region, urban/rural location, enrollment, test scores, teacher-student ratio, socioeconomic status indicators
- Task: Describe overall performance and identify equity concerns
- Deliverable: Policy brief with key findings

**The do-file:**

Below is a complete do-file implementing the seven-step workflow. Notice how the structure follows our checklist, with clear section headers, informative comments, and findings documented as we go.

```stata
/*==============================================================================
PROJECT:  School Performance Descriptive Analysis
AUTHOR:   Policy Analyst
DATE:     2024-01-15
PURPOSE:  Initial exploration of education survey data for policy brief
DATA:     school_data.dta (national education survey, N=500)
==============================================================================*/

*------------------------------------------------------------------------------
* SETUP
*------------------------------------------------------------------------------
clear all
set more off
cd "C:/PolicyData/Education"

*------------------------------------------------------------------------------
* STEP 1: LOAD AND VERIFY
*------------------------------------------------------------------------------
use school_data.dta, clear
count
// Output: 500 schools - matches expected sample size

*------------------------------------------------------------------------------
* STEP 2: UNDERSTAND STRUCTURE
*------------------------------------------------------------------------------
describe
codebook, compact
browse in 1/20

// Dataset contains 500 schools, 20 variables
// Mix of categorical (region, urban) and continuous (scores, enrollment)
// All variables properly labeled

*------------------------------------------------------------------------------
* STEP 3: EXAMINE KEY VARIABLES
*------------------------------------------------------------------------------
codebook test_score enrollment teacher_ratio urban region ses_quintile

// KEY OBSERVATIONS FROM CODEBOOK:
// test_score: 487 obs (13 missing = 2.6%), range 32.5-98.3, mean 72.4
// enrollment: 500 obs (complete), range 120-850, mean 450.2
// teacher_ratio: 495 obs (5 missing = 1%), range 10-32, mean 18.5
// urban: 42% urban, 58% rural (210 vs 280 schools, 10 missing)
// region: North 36%, South 24%, East 28%, West 12% (unbalanced)
// ses_quintile: 5 categories representing socioeconomic status

*------------------------------------------------------------------------------
* STEP 4: DESCRIBE CATEGORICAL VARIABLES
*------------------------------------------------------------------------------

* Regional distribution
tab region

* Urban-rural distribution
tab urban, missing

* Regional variation in urbanization
tab region urban, row

// FINDINGS:
// West region has highest urbanization rate (50%)
// North region has lowest urbanization rate (44%)
// 10 schools have missing urban/rural classification

*------------------------------------------------------------------------------
* STEP 5: DESCRIBE CONTINUOUS VARIABLES - OVERALL
*------------------------------------------------------------------------------

* Basic summaries of all continuous variables
summarize test_score enrollment teacher_ratio

* Detailed examination of primary outcome
summarize test_score, detail

// FINDINGS:
// Test scores: Mean 72.4, median 72.0 (nearly identical - symmetric)
// Range: 32.5 to 98.3 (66-point spread)
// IQR: 64.1 to 80.5 (middle 50% spans 16.4 points)
// Standard deviation: 12.8 points
// 10% of schools score below 54.2
// 10% of schools score above 88.9

*------------------------------------------------------------------------------
* STEP 6: COMPARE GROUPS - EQUITY ANALYSIS
*------------------------------------------------------------------------------

* Urban-rural comparison
tabstat test_score, by(urban) statistics(mean sd min max n)

// FINDINGS:
// Urban schools: Mean 75.2 (SD 11.5, N=210)
// Rural schools: Mean 70.1 (SD 13.4, N=277)
// Gap: 5.1 points favoring urban schools
// Rural schools show greater variability (SD 13.4 vs 11.5)

* Regional comparisons
tabstat test_score enrollment teacher_ratio, by(region) ///
    statistics(mean sd n)

// FINDINGS:
// East region scores highest (73.5), North lowest (71.2)
// Regional gap is modest (2.3 points) compared to urban-rural gap
// Teacher ratios vary from 17.8 (South) to 19.5 (West)

* Socioeconomic gradient
tabstat test_score, by(ses_quintile) statistics(mean sd n)

// FINDINGS:
// Clear SES gradient: Bottom quintile 65.8, top quintile 78.5
// SES gap (12.7 points) is larger than urban-rural gap (5.1 points)
// Greatest variability in bottom quintile (SD 14.2)

*------------------------------------------------------------------------------
* STEP 7: IDENTIFY OUTLIERS AND DATA QUALITY ISSUES
*------------------------------------------------------------------------------

* Low-performing schools (potential outliers)
list school_id region urban test_score enrollment if test_score < 40

// FINDINGS:
// 2 schools score below 40 (IDs 087 and 234)
// Both located in North region, one urban and one rural
// Need to verify if these are data errors or genuine low performers

* Missing test scores - is there a pattern?
count if missing(test_score)
tab region if missing(test_score)

// FINDINGS:
// 13 schools missing test scores (2.6% of sample)
// Missing scores concentrated in West region (8 out of 13)
// May indicate data collection issues in that region

* High teacher ratios (capacity concerns)
list school_id region teacher_ratio enrollment if teacher_ratio > 25

// FINDINGS:
// 15 schools have teacher-student ratios exceeding 25:1
// Concentrated in North and East regions
// May indicate teacher shortage or enrollment surge

/*==============================================================================
SUMMARY FOR POLICY BRIEF

MAIN FINDINGS:

1. OVERALL PERFORMANCE
   - Average test score: 72.4 out of 100
   - Substantial variation: scores range from 32.5 to 98.3
   - Distribution is symmetric (mean ≈ median)
   - 25% of schools score below 64.1 (bottom quartile)

2. URBAN-RURAL EQUITY GAP
   - Urban schools outperform rural schools by 5.1 points
   - Gap represents approximately 0.4 standard deviations
   - Rural schools show greater variability (less consistent quality)
   - This is a moderate but meaningful equity concern

3. SOCIOECONOMIC INEQUALITY
   - Strong SES gradient: 12.7-point gap between richest and poorest
   - SES gap is larger than urban-rural gap
   - Poorest schools show greatest variability in quality
   - This represents the most substantial equity challenge

4. REGIONAL PATTERNS
   - Modest regional variation (71.2 to 73.5 points)
   - North region consistently underperforms
   - West region has data quality concerns (missing test scores)

5. DATA QUALITY CONCERNS
   - 13 schools (2.6%) missing test scores, concentrated in West
   - 2 schools with very low scores (below 40) - verify data accuracy
   - 15 schools with high teacher ratios (>25:1) - capacity issue

POLICY IMPLICATIONS:

1. TARGETING: Rural schools and lowest SES quintile schools need support
2. INVESTIGATION: North region's consistent underperformance requires inquiry
3. CAPACITY: High teacher ratios in some schools suggest staffing shortages
4. DATA: West region data quality issues must be addressed for reliable analysis

NEXT STEPS:

1. Visualize distributions and gaps (use techniques from Chapter B.4)
2. Investigate why 13 schools are missing test score data
3. Verify the two very low-performing schools (errors or real?)
4. Conduct multivariate analysis to separate confounded effects (Chapter B.7)
5. Collect qualitative data on successful schools for policy learning
==============================================================================*/
```

**Interpreting the case study:**

This do-file demonstrates several best practices for professional data analysis:

**Clear organization:** The file is divided into sections matching our seven-step workflow, making it easy to follow the analysis logic and locate specific parts later.

**Inline documentation:** Comments throughout explain what each command does and what was found. The analyst's future self -- or a colleague reviewing the work -- can understand the analysis without running the code.

**Progressive understanding:** Each step builds on previous ones. We first understand overall distributions, then examine subgroups, then investigate specific issues. This prevents premature conclusions.

**Honesty about limitations:** The do-file explicitly notes data quality concerns rather than hiding them. This honesty is crucial for research integrity and helps prevent policy decisions based on flawed data.

**Policy framing:** Findings are interpreted in policy-relevant terms (equity gaps, targeting implications, capacity concerns) rather than purely statistical terms. This bridges the gap between analysis and action.

**Clear next steps:** The file concludes with concrete follow-up tasks, creating a roadmap for deeper analysis. Good research is iterative, and documenting next steps ensures continuity.

## Common pitfalls and troubleshooting

Even experienced analysts encounter errors and unexpected results. This section covers the most common pitfalls when conducting descriptive statistics in STATA, based on typical beginner mistakes. Learning to recognize and fix these errors quickly is an essential skill.

**Pitfall 1: not checking for missing data**

**The error:** Running `tabulate region` without the `missing` option, then being surprised when the percentages don't match what you expected.

**Why it happens:** By default, `tabulate` excludes missing values from percentage calculations. If 10% of your observations have missing region codes, the percentages shown for the non-missing categories will be based on only 90% of your sample.

**The solution:** Always include the `missing` option when first examining categorical variables:

```stata
* This shows only non-missing values
tab region

* This shows the complete picture
tab region, missing
```

For continuous variables, `summarize` reports the number of non-missing observations, but you should explicitly check the extent of missing data using `codebook`.

**Pitfall 2: using the wrong command for variable type**

**The error:** Running `summarize region` when region is a categorical variable.

**Why it happens:** STATA will not stop you from summarizing a categorical variable, but the output is meaningless. The "mean" of region (when coded as 1=North, 2=South, 3=East, 4=West) has no useful interpretation.

**The solution:** Match your command to variable type:
- Categorical variables: use `tabulate`
- Continuous variables: use `summarize`
- When uncertain: use `codebook` first to determine variable type

**Pitfall 3: forgetting to sort before using by**

**The error:** Running `by region: summarize test_score` without first sorting the data by region.

**Why it happens:** The `by` prefix requires data to be sorted by the grouping variable. STATA cannot calculate separate statistics for each region if the data is not organized that way.

**The solution:** Use `bysort` instead of `by`, which automatically sorts first:

```stata
* This will generate an error if data not already sorted
by region: summarize test_score

* This always works
bysort region: summarize test_score
```

Alternatively, manually sort first:

```stata
sort region
by region: summarize test_score
```

**Pitfall 4: single equals sign in conditional statements**

**The error:** Writing `if region = 1` instead of `if region == 1`.

**Why it happens:** In many programming contexts, a single `=` is used for comparison. But in STATA, `=` is the assignment operator (used in generate and replace commands), while `==` is the comparison operator.

**The solution:** Always use double equals `==` when specifying conditions:

```stata
* WRONG - this will cause an error
summarize test_score if urban = 1

* CORRECT
summarize test_score if urban == 1
```

Other comparison operators include: `!=` (not equal), `>` (greater than), `<` (less than), `>=` (greater than or equal), and `<=` (less than or equal).

**Pitfall 5: missing values in conditional statements**

**The error:** Running `count if teacher_ratio > 25` and getting more observations than expected because STATA treats missing values as very large numbers.

**Why it happens:** In STATA, missing numeric values (represented by `.`) are treated as larger than any actual number. So when you ask for `teacher_ratio > 25`, you also get all observations where teacher_ratio is missing.

**The solution:** Explicitly exclude missing values in conditions:

```stata
* This includes missing values (treated as very large)
count if teacher_ratio > 25

* This excludes missing values - method 1
count if teacher_ratio > 25 & teacher_ratio < .

* This excludes missing values - method 2
count if teacher_ratio > 25 & !missing(teacher_ratio)
```

The second method using `!missing()` is generally clearer and less error-prone.

**Pitfall 6: forgetting quotes for string variables**

**The error:** Running `count if district = Central` instead of `count if district == "Central"`.

**Why it happens:** When working with string (text) variables, STATA needs quotation marks to distinguish the literal text "Central" from a variable name or other command element.

**The solution:** Always use quotes when specifying values of string variables:

```stata
* WRONG
count if district == Central

* CORRECT
count if district == "Central"
```

**General troubleshooting approach**

When a command fails or produces unexpected results:

1. **Read the error message carefully.** STATA's error messages are often informative. "not sorted" tells you exactly what to fix. "variable not found" suggests a typo in the variable name.

2. **Check your variable names.** STATA is case-sensitive. `Region` and `region` are different variables. Use `describe` to verify exact variable names.

3. **Verify the variable exists and data is loaded.** Run `count` to ensure data is in memory. Run `describe varname` to confirm the variable exists.

4. **Test with a simpler version first.** If a complex command fails, try a simpler version. If `summarize test_score if urban == 1 & region == 1` fails, first try `summarize test_score`. Then add conditions one at a time.

5. **Use the built-in help system.** STATA's help files are comprehensive and come with every installation {cite:p}`statacorp2023`. Type `help summarize` or `help tabulate` to see complete syntax, options, and examples. The help files often include notes about common errors and how to avoid them.

6. **Check your working directory.** If STATA cannot find your data file, verify you are in the correct directory using `pwd` (print working directory). Change directories with `cd "path/to/folder"`.

Remember that making errors is a normal part of learning STATA. Every experienced analyst has spent time puzzling over error messages and unexpected results. The key is developing a systematic approach to troubleshooting that helps you identify and fix problems quickly.

