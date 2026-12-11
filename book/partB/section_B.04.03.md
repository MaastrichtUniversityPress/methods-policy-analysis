## Renaming and labeling variables

Returning to Sarah's education dataset, recall that when she first opened the file, she encountered variable names like `q3_4b_rev_final_2` and `SchoolIDNumber_2020_ver3`. These names create several problems: they require excessive typing, increase the likelihood of errors, and make code difficult to read. More fundamentally, they obscure meaning -- six months from now, will Sarah remember what `q3_4b_rev_final_2` represents?

This section addresses how to transform cryptic, unwieldy variable names into clear, usable ones, and how to attach descriptive information that makes your dataset self-documenting. These tasks might seem cosmetic, but they are essential professional practice. Clear variable names and comprehensive labels reduce errors, facilitate collaboration, and ensure that you -- and others -- can understand your data weeks, months, or years later.

### Why rename?

When data arrives in STATA, variable names often reflect their origins rather than their usefulness. Survey software generates codes like `q3_4b_rev_final`. Excel imports produce verbose names like `WhatIsTheStudentsGenderPleas` (Excel truncates column headers in unpredictable ways). Database exports yield `tbl_respondent_demographic_age_yrs`. Datasets combined from multiple sources contain inconsistent variations: `SchoolID` in one file, `school_id` in another, `schlid` in a third.

These problematic names create concrete difficulties:

**Excessive typing**: Writing `SchoolIDNumber_2020_ver3` repeatedly throughout your analysis increases work and creates opportunities for typos.

**Higher error rates**: Mistyping `q3_4b_rev_final_2` as `q3_4b_rev_final_3` produces errors that may go undetected.

**Unclear code**: Commands like `regress outcome q3_4b_rev_final_2 q7_income_hh_2019_usd` are nearly impossible to understand without constant reference to external documentation.

**Inconsistency**: When the same concept appears as `SchoolID`, `school_id`, and `schlid`, readers cannot tell whether these represent the same variable or different ones.

Renaming variables immediately after import addresses all of these problems. Good variable names follow consistent conventions:

- **Short but clear**: `age` rather than `respondent_age_in_completed_years`, but `household_income` rather than `hhinc` if the latter is ambiguous
- **Lowercase with underscores**: `school_id` rather than `SchoolID` or `schoolid`
- **Consistent prefixes for related variables**: `hh_income`, `hh_size`, `hh_head` makes the relationship obvious
- **Meaningful abbreviations**: `num_teachers` or `n_teachers` rather than `nt` or `number_of_teachers`

Countries vary in their data management conventions. Researchers working across international contexts should establish clear naming conventions at the project's outset and document them {cite:p}`white2013nine`. In collaborative international projects, agreeing on naming standards prevents confusion when datasets are combined.

### Renaming syntax

STATA's rename command follows a straightforward pattern:

```stata
rename oldname newname
```

The abbreviated form `ren` works identically. The command requires that `oldname` identifies an existing variable and that `newname` follows STATA's naming rules (starts with a letter, contains only letters, numbers, and underscores, maximum 32 characters).

Returning to Sarah's dataset, she could rename her problematic variables systematically:

```stata
use "raw_data/student_data.dta", clear

// Rename survey question codes to meaningful names
rename q3_4b_rev_final_2 gender
rename q7_income_hh_2019_usd household_income
rename SchoolIDNumber_2020_ver3 school_id
rename q12_age_respondent age
```

After running these commands, subsequent code becomes immediately clearer. Compare:

```stata
// Before renaming
summarize q7_income_hh_2019_usd if q3_4b_rev_final_2 == 1

// After renaming
summarize household_income if gender == 1
```

For renaming multiple variables with systematic patterns, STATA provides batch renaming options:

```stata
// Rename multiple variables at once
rename (q3_4b q7_income q9_educ q12_age) (gender income education age)
```

This simultaneous renaming reduces code and ensures consistency. The parentheses contain parallel lists -- the first variable in the first parentheses becomes the first name in the second parentheses, and so forth.

**When to rename** matters significantly. Variables should be renamed immediately after importing data, before any analysis commands. This practice ensures that all subsequent code uses consistent names. If you rename variables midway through a do-file, readers encounter the same variable called `q3_4b` in early commands and `gender` in later commands, obscuring the fact that these commands operate on the same data. Consistency requires renaming at the beginning.

Some datasets, particularly those from major statistical agencies or established surveys, arrive with well-designed variable names. The Kyrgyz Integrated Household Survey (KIHS), for example, uses systematically structured names created by professional statisticians. In such cases, preserving original names maintains consistency with official documentation and facilitates comparison with other researchers' work {cite:p}`nsc2018kihs`. Rename only when necessary.


:::{container} placeholder
**Paired screenshots** showing side-by-side comparison of describe output before and after renaming.
:::

### Variable labels

While variable names must be brief for typing efficiency, brevity sacrifices comprehensive description. STATA addresses this tension through variable labels -- descriptions up to 80 characters that appear in output and provide detailed information about variable content.

Variable labels serve multiple purposes:

**Future comprehension**: You will not remember what every variable means six months from now. Labels embedded in the dataset travel with your data, unlike separate documentation files that may be lost or separated from the data file.

**Collaborative clarity**: Colleagues, supervisors, and clients need to understand your data without asking repeated questions. Properly labeled data enables independent work.

**Self-explanatory output**: Regression tables, summary statistics, and graphs display variable labels instead of cryptic names, making results immediately interpretable.

**Forced understanding**: Writing clear labels requires understanding what variables contain. Uncertain about units of measurement or time periods? The inability to write a clear label reveals gaps in your understanding that you can address immediately rather than discovering during analysis.

The syntax for variable labels is:

```stata
label variable varname "Descriptive text up to 80 characters"
```

The abbreviated form:

```stata
la var varname "Description"
```

For Sarah's education dataset:

```stata
label variable age "Respondent age in completed years"
label variable household_income "Household monthly income in USD"
label variable school_id "Unique school identifier assigned by Ministry of Education"
label variable gender "Student gender"
label variable enrolled "Currently enrolled in school (yes/no)"
```

Good variable labels specify:
- What the variable measures
- Units of measurement (years, USD, kilometers)
- Time reference (monthly, annual, lifetime)
- Source or construction (if relevant)

Compare output before and after labeling. Without labels, STATA regression output shows:

```
      Source |       SS           df       MS      Number of obs   =     9,913
-------------+----------------------------------   F(2, 9910)      =    387.45
       Model |  1823.58           2   911.79      Prob > F        =    0.0000
    Residual |  23322.16      9,910     2.35      R-squared       =    0.0725
-------------+----------------------------------   Adj R-squared   =    0.0723
       Total |  25145.74      9,912     2.54      Root MSE        =    1.5344

------------------------------------------------------------------------------
          y1 |      Coef.   Std. Err.      t    P>|t|     [95% Conf. Interval]
-------------+----------------------------------------------------------------
          x1 |   .1234567   .0123456    10.00   0.000     .0992567    .1476567
          x2 |   .2345678   .0234567    10.00   0.000     .1885829    .2805527
       _cons |   8.765432   .0987654    88.74   0.000     8.571833    8.959031
------------------------------------------------------------------------------
```

With labels:

```
      Source |       SS           df       MS      Number of obs   =     9,913
-------------+----------------------------------   F(2, 9910)      =    387.45
       Model |  1823.58           2   911.79      Prob > F        =    0.0000
    Residual |  23322.16      9,910     2.35      R-squared       =    0.0725
-------------+----------------------------------   Adj R-squared   =    0.0723
       Total |  25145.74      9,912     2.54      Root MSE        =    1.5344

------------------------------------------------------------------------------
Test score  |      Coef.   Std. Err.      t    P>|t|     [95% Conf. Interval]
-------------+----------------------------------------------------------------
Household monthly income (USD) |
             |   .1234567   .0123456    10.00   0.000     .0992567    .1476567
Student age in completed years |
             |   .2345678   .0234567    10.00   0.000     .1885829    .2805527
       _cons |   8.765432   .0987654    88.74   0.000     8.571833    8.959031
------------------------------------------------------------------------------
```

The second table requires no external reference to interpret. Labels make output self-documenting, a professional standard that builds trust in your analysis.

### Value labels

Many variables in policy datasets are categorical: gender, employment status, region, education level. STATA handles these variables most efficiently when they are stored as numbers (1, 2, 3) but displayed with meaningful labels ("male," "female," "other"). This approach combines computational efficiency with human readability.

Why store categorical variables as numbers rather than text strings?

**Mathematical operations**: Numeric variables enable all STATA commands. Most statistical procedures require numeric input. String variables must be converted before analysis.

**Storage efficiency**: Numbers require less memory than text strings, particularly important for large datasets.

**Processing speed**: STATA handles numeric data faster than string data.

**Standard practice**: International data repositories and statistical agencies use numeric coding with value labels as the standard format {cite:p}`ddi2020data`.

Creating value labels requires two steps:

**Step 1: Define the label set**

```stata
label define labelname 0 "label for 0" 1 "label for 1" 2 "label for 2"
```

Abbreviated: `la de labelname 0 "label" 1 "label"`

**Step 2: Apply the label set to a variable**

```stata
label values varname labelname
```

Abbreviated: `la val varname labelname`

This two-step process separates the label definition from its application. One label set can be applied to multiple variables, reducing redundancy.

For Sarah's education dataset:

```stata
// Step 1: Define gender labels
label define gender_lb 1 "Male" 2 "Female" 3 "Other" 4 "Prefer not to say"

// Step 2: Apply to gender variable
label values gender gender_lb

// Verify the labeling worked
tabulate gender
```

The tabulation now displays:

```
     Gender |      Freq.     Percent        Cum.
------------+-----------------------------------
       Male |      4,523       45.62       45.62
     Female |      5,234       52.78       98.40
      Other |        134        1.35       99.75
Prefer not to say |
             |         22        0.22      100.00
------------+-----------------------------------
      Total |      9,913      100.00
```

Without value labels, the same table would show only `1`, `2`, `3`, `4` -- requiring constant reference to documentation to interpret.

**Reusing label sets** across variables is both efficient and ensures consistency. Binary yes/no variables appear frequently:

```stata
// Define a reusable yes/no label
label define yesno 0 "No" 1 "Yes"

// Apply to multiple variables
label values enrolled yesno
label values employed yesno
label values married yesno
label values subsidy_recipient yesno
```

This approach guarantees that "No" always corresponds to `0` and "Yes" to `1` throughout your dataset, preventing the errors that arise when some variables code yes as `1` and others as `2`.

For variables with many categories, label definitions can be long but remain worthwhile:

```stata
// Education level with multiple categories
label define educ_lb 0 "No formal education" ///
                     1 "Some primary" ///
                     2 "Completed primary" ///
                     3 "Some secondary" ///
                     4 "Completed secondary" ///
                     5 "Some tertiary" ///
                     6 "Completed tertiary" ///
                     7 "Post-graduate"

label values education educ_lb
```

The `///` symbol tells STATA that the command continues on the next line, improving readability for long definitions.

**A note on automated encoding**: STATA provides an `encode` command that automatically converts string categorical variables to numeric variables with value labels. While convenient, `encode` assigns numeric codes alphabetically -- "Female" becomes `1` and "Male" becomes `2` because "Female" precedes "Male" alphabetically. This automated assignment may not match your preferred coding scheme or may conflict with coding in other datasets you need to merge. Section 4.4 addresses `encode` in detail. For now, manual definition of value labels, though more work initially, provides complete control over how categories are coded.

**International considerations**: When working with international data or multilingual contexts, value labels become even more critical. A variable coded `1`, `2`, `3` for administrative regions has no inherent meaning. Labels transform these codes into "Western Province," "Central Province," "Eastern Province." In multilingual projects, some researchers maintain parallel label sets in multiple languages, though this requires careful version control to ensure consistency across translations.

:::{figure} /_static/figures/B.04.03.2.png
---
align: center
---
:::

:::{container} placeholder
**Table** showing common reusable label sets (yes/no, gender, education levels) that can be defined once and applied to multiple variables.
:::

