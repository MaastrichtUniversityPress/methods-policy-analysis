## Complete workflow example

In this section, we return to Sarah's education data challenge from the chapter opening and walk through a complete data cleaning workflow. This example synthesizes all the skills covered in the chapter -- inspection, renaming, labeling, type conversion, variable creation, merging, and verification -- into a single, systematic process. By seeing how these pieces fit together, you can develop your own workflow for any dataset you encounter.

### The scenario

Sarah, a policy analyst at a Ministry of Education, has been tasked with analyzing national school enrollment patterns. She needs to combine data from three sources to create a single, analysis-ready dataset:

**Raw datasets**:
1. `student_data.xlsx` -- Student demographic information exported from Excel
2. `test_scores_2021.dta` -- Standardized test results in STATA format
3. `school_info.csv` -- School characteristics exported from a database

**Problems identified during initial inspection**:
- Variable names are unclear and inconsistent (for example, `q3_4b_rev_final_2`)
- Age is stored as string with mixed formats ("15", "16 years", "refused")
- Income contains commas making it a string variable ("1,234.56")
- Gender is coded as 1 and 2 without value labels
- Missing values are coded inconsistently across files (blank cells, 99, 999, -999)
- The three datasets need to be merged using school and student identifiers

**Goal**: Create a single, clean, analysis-ready dataset where every variable has a clear name, appropriate type, proper labels, and documented transformations. All decisions must be recorded in a do-file to ensure the process is fully replicable.

:::{container} placeholder
**Screenshot** showing the messy raw data in browse window, with annotations highlighting the problems listed above.
:::

### Complete do-file (annotated)

The following do-file demonstrates a complete cleaning workflow. Each section is clearly marked and includes comments explaining both what the code does and why those decisions were made. This is the professional standard for data preparation in policy research {cite:p}`gentzkow2014code,long2009workflow`.

```stata
/***************************************************
* PROJECT: Education Inequality Analysis
* AUTHOR: Sarah Analyst
* DATE: 2024-01-15
* UPDATED: 2024-01-15
* PURPOSE: Clean and prepare education data for analysis
* INPUT: student_data.xlsx, test_scores_2021.dta, school_info.csv
* OUTPUT: analysis_education.dta
* NOTES: Three datasets merged; missing values coded as 99/999 in raw data
***************************************************/

// SETUP
clear all
set more off
cd "/Users/sarah/education_project"

// LOG FILE
log using "cleaning_log.txt", replace text

/*** STEP 1: IMPORT STUDENT DATA ***/

// Import from Excel
import excel "raw_data/student_data.xlsx", firstrow clear

// Check what we have
browse
describe
count // 15,234 observations

/*** STEP 2: RENAME KEY VARIABLES ***/

// Rename to clear, consistent names
rename q3_4b_rev_final gender
rename q7_income_annual income
rename StudentIDNumber student_id
rename SchoolIDvar school_id
rename q12_age age

/*** STEP 3: LABEL VARIABLES ***/

label variable student_id "Unique student identifier"
label variable school_id "School identifier"
label variable gender "Student gender"
label variable age "Age in completed years"
label variable income "Annual household income (USD)"

/*** STEP 4: FIX VARIABLE TYPES ***/

// Age is string, should be numeric
describe age // Shows str15
codebook age
// Examples: "15", "16 years", "refused", "99"

// Clean age: Remove " years" suffix
replace age = subinstr(age, " years", "", .)

// Replace refusals and missing codes with empty string
replace age = "" if age == "refused"
replace age = "" if age == "99"

// Convert to numeric
destring age, replace

// Check results
codebook age
summarize age
// Mean 16.3, range 11-19 -- looks reasonable for secondary students

// Income has commas, is string
describe income // Shows str20
codebook income

// Remove commas
replace income = subinstr(income, ",", "", .)

// Convert to numeric
destring income, replace

// Check results
summarize income

/*** STEP 5: ENCODE CATEGORICAL STRINGS ***/

// Gender is string ("Male", "Female")
codebook gender
encode gender, gen(gender_num)

// Replace original with numeric version
drop gender
rename gender_num gender
label variable gender "Student gender"

// Check results
tabulate gender

/*** STEP 6: CREATE VALUE LABELS FOR CODED VARIABLES ***/

// School type is 1/2/3 without labels
label define school_type_lb 1 "Public" 2 "Private" 3 "Religious"
label values school_type school_type_lb

/*** STEP 7: HANDLE MISSING VALUES ***/

// Income: 99999 used as missing code in original data
replace income = . if income == 99999

// Check how many missing
count if missing(income) // 1,234 missing (8.1%)

// Document decision
// Income: 8.1% missing values; missing appears random based on
// cross-tabulation with other variables; will use listwise deletion in analysis

/*** STEP 8: CREATE NEW VARIABLES ***/

// Age categories for descriptive analysis
recode age (11/14=1 "11-14") (15/16=2 "15-16") (17/19=3 "17-19"), gen(age_cat)

// Verify recode worked correctly
tabulate age_cat age, missing

// Log income for regression analysis
gen log_income = log(income)

/*** STEP 9: SAVE CLEANED STUDENT DATA ***/

save "temp/students_cleaned.dta", replace

/*** STEP 10: IMPORT TEST SCORES ***/

use "raw_data/test_scores_2021.dta", clear

// Check structure
describe
count // 15,100 observations

// Rename ID variable to match student data
rename studentid student_id

// Label variables
label variable math_score "Math test score (0-100)"
label variable reading_score "Reading test score (0-100)"

// Check for impossible values
summarize math_score reading_score
// Math ranges 0-100 -- good
// Reading ranges 0-105 -- problem!

// Investigate scores over 100
list student_id reading_score if reading_score > 100
// 12 observations have scores > 100, likely data entry errors

// Conservative approach: Set to missing
replace reading_score = . if reading_score > 100

// Document decision
// Reading: 12 values (0.08%) set to missing due to impossible scores > 100
// Likely data entry errors (extra digit)

// Save cleaned test scores
save "temp/test_scores_cleaned.dta", replace

/*** STEP 11: IMPORT SCHOOL DATA ***/

import delimited "raw_data/school_info.csv", clear

// Check structure
describe
count // 234 schools

// Rename ID to match
rename schoolid school_id

// Label variables
label variable school_id "School identifier"
label variable num_teachers "Number of teachers"
label variable student_teacher_ratio "Student-teacher ratio"

// Save cleaned school data
save "temp/schools_cleaned.dta", replace

/*** STEP 12: MERGE DATASETS ***/

// Start with student data
use "temp/students_cleaned.dta", clear

// Add test scores (1:1 merge at student level)
merge 1:1 student_id using "temp/test_scores_cleaned.dta"

// Check merge results
tabulate _merge
// _merge==1: 134 students with no test scores (absent on test day)
// _merge==2: 0 (all test scores matched to a student)
// _merge==3: 15,100 students matched

// Keep all students even those without test scores
drop _merge

// Add school characteristics (m:1 merge -- many students per school)
merge m:1 school_id using "temp/schools_cleaned.dta"

// Check merge results
tabulate _merge
// _merge==1: 0 students
// _merge==2: 2 schools with no students in sample
// _merge==3: 15,234 students matched to schools

// Investigate unmatched schools
list school_id using "temp/schools_cleaned.dta" if _merge == 2
// Schools 105 and 222 have no students in data
// Note: These schools may have closed or have no students in target grades

// Keep only matched students (those with school data)
keep if _merge == 3
drop _merge

/*** STEP 13: FINAL VERIFICATION ***/

// Check final dataset structure
describe
count // 15,234 observations

// Codebook for key variables
codebook student_id school_id age gender income math_score reading_score

// Summary statistics
summarize age income math_score reading_score

// Cross-tabulations to check relationships
tabulate gender age_cat
tabulate school_type age_cat

// Check for any remaining issues
misstable summarize
// Shows missing value patterns across all variables

/*** STEP 14: SAVE FINAL DATASET ***/

// Save analysis-ready dataset
save "analysis_data/education_clean.dta", replace

// Export to CSV for sharing with collaborators
export delimited "analysis_data/education_clean.csv", replace

// Close log
log close

/*** CLEANING COMPLETE ***/
// Next step: Load analysis_data/education_clean.dta for analysis
```

This do-file represents professional-quality data preparation. Notice several key features:

**Complete documentation**: Every section is clearly labeled, and comments explain not just what the code does but why decisions were made. For example, the treatment of reading scores over 100 includes both the action taken and the reasoning.

**Systematic verification**: After each major transformation (type conversion, recoding, merging), the code includes verification commands to check that the operation worked as intended. This is not optional -- it is how you catch errors before they contaminate your analysis.

**Never modify original data**: The raw data files remain untouched. All intermediate steps are saved in a `temp` folder, and the final clean dataset is saved with a new name in the `analysis_data` folder.

**Full replicability**: Anyone with access to the raw data files and this do-file can reproduce the exact same cleaned dataset. This meets the scientific standard for replicability discussed in Part A {cite:p}`christensen2019transparent`.

:::{warning}
**Commands that cannot be undone**

Several commands in this workflow (`replace`, `drop`, `keep if`) permanently modify data in memory. These changes cannot be undone except by reloading the data from disk. This is why we:

1. Never modify original data files
2. Save intermediate versions
3. Test commands on small subsets first
4. Always verify results before proceeding

If you make a mistake, simply reload the last saved version and try again.
:::

### Before and after comparison

The value of systematic data cleaning becomes clear when we compare the raw and cleaned datasets. The following comparisons show the transformation of Sarah's education data from unusable to analysis-ready.

#### Variable structure comparison

**Before (raw data)**:
```
Variable        Storage   Display    Value      Variable
name            type      format     label      label
-----------------------------------------------------------------------------
q3_4b_rev       str6      %9s
q7_income       str15     %15s
StudentID       float     %9.0g
q12_age         str10     %10s
```

**After (clean data)**:
```
Variable        Storage   Display    Value        Variable
name            type      format     label        label
-----------------------------------------------------------------------------
student_id      float     %9.0g                   Unique student identifier
income          double    %10.0g                  Annual household income (USD)
gender          byte      %8.0g      gender       Student gender
age             byte      %8.0g                   Age in completed years
age_cat         byte      %15.0g     age_cat
math_score      byte      %8.0g                   Math test score (0-100)
school_type     byte      %12.0g     school_type
```

The improvements are dramatic:
- **Variable names**: Changed from cryptic codes (`q3_4b_rev`) to clear, descriptive names (`gender`)
- **Variable types**: Corrected from string (`str10`) to appropriate numeric types (`byte`, `double`)
- **Variable labels**: Added descriptive labels explaining what each variable represents
- **Value labels**: Applied to categorical variables so tabulations show meaningful text

#### Tabulation comparison

**Before (raw data)**:
```
   q3_4b_rev |      Freq.
-------------+------------
           1 |      7,234
           2 |      7,891
           3 |        109
-------------+------------
       Total |     15,234
```

What does this tell us? Almost nothing. The variable name is meaningless, and the numeric codes 1, 2, 3 could represent anything.

**After (clean data)**:
```
      Gender |      Freq.     Percent
-------------+------------------------
        Male |      7,234       47.48
      Female |      7,891       51.79
       Other |        109        0.72
-------------+------------------------
       Total |     15,234      100.00
```

Now the same information is immediately interpretable. We can see that the sample is roughly balanced by gender (47.5 percent male, 51.8 percent female) with a small number identifying as other. This is output we can include directly in a policy report or academic paper.

#### Statistical summary comparison

**Before (raw data)**:
```
. summarize q12_age
q12_age not found
r(111);
```

The age variable is stored as string, so STATA cannot calculate statistics. We cannot compute means, cannot use age in regression, cannot create age groups. The variable is essentially unusable for quantitative analysis.

**After (clean data)**:
```
    Variable |        Obs        Mean    Std. dev.       Min        Max
-------------+---------------------------------------------------------
         age |     15,234       16.32        1.47         11         19
```

Now age is numeric and properly formatted. We can immediately see that students in the sample average 16.3 years old with a standard deviation of 1.5 years, and range from 11 to 19. We can use this variable in any statistical procedure.

:::{tip}
**Celebrate your work**

Data cleaning often feels like tedious preliminary work, but the before and after comparison shows its true value. You have transformed an unusable dataset into a professional, analysis-ready resource. The time invested in systematic cleaning will be repaid many times over when you begin analysis and find that:

- Every variable works as expected
- All output is clearly labeled and interpretable
- Your work is fully documented and replicable
- Collaborators can understand your data without constant questions

This is what separates professional policy research from amateur attempts.
:::

### Key takeaways for workflow development

As you develop your own data cleaning workflows, keep these principles in mind:

**Start with inspection**: Before changing anything, understand what you have. Use `browse`, `describe`, and `codebook` to identify all issues that need addressing.

**Work systematically**: Follow a consistent order of operations. The workflow in this example -- import, rename, label, fix types, create variables, merge, verify -- provides a template you can adapt to any dataset.

**Check after every step**: Never assume a command worked as expected. Verify the results using `tabulate`, `summarize`, `codebook`, or `browse`. Many errors are caught this way before they propagate through your analysis.

**Document everything**: Your do-file is your lab notebook. Explain every decision, especially non-obvious ones. Your future self and your collaborators will thank you.

**Preserve original data**: Never modify raw data files. Save cleaned data with new names. This allows you to start over if something goes wrong and provides an audit trail of your work.

**Test merge results**: When combining datasets, always examine the `_merge` variable before dropping it. Unexpected patterns in matching often reveal data quality issues or incorrect merge specifications.

With these skills and this systematic approach, you are now equipped to handle any data preparation challenge you encounter in policy research. The next chapter builds on this foundation to teach descriptive statistics -- but those statistics are only valid if the underlying data is clean, properly coded, and thoroughly documented. The work you do in data preparation is not a prelude to real analysis; it is analysis.

