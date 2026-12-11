## Documentation and replicability

You have spent hours cleaning your data -- renaming variables, fixing types, handling missing values, merging datasets. Your cleaned dataset is ready for analysis. But there is one final, critical step: ensuring that your work is documented and replicable.

This section explains why documentation matters for policy research, how to write do-files that others (including future you) can understand and run, and how to test whether your work is truly replicable.

### Why documentation matters

#### Replicability as a scientific standard

In chapter A.1, we introduced replicability as one of the fundamental criteria for scientific research. **Replicability** means that other researchers, given the same data and following the same procedures, should be able to reproduce your results. This is not merely an academic nicety -- it is essential for building trust in research findings and ensuring that policy decisions rest on solid foundations {cite:p}`herndon2014debt,christensen2018transparency`.

In policy research, replicability serves several purposes:

- **Accountability**: Stakeholders may question your findings, especially if they challenge existing policies or call for expensive interventions. You must be able to defend every decision you made.
- **Iteration**: Policy environments change. You may need to update your analysis with new data or re-run it for a different context. Without documentation, this becomes nearly impossible.
- **Collaboration**: Other researchers may want to build on your work, or you may need to hand off your analysis to a colleague. Clear documentation makes this possible.
- **Transparency**: Ethical research requires openness about methods and decisions. Hidden or undocumented steps undermine trust in findings.

#### When documentation fails: the Reinhart-Rogoff case

In 2010, economists Carmen Reinhart and Kenneth Rogoff published an influential paper arguing that when a country's public debt exceeds 90% of GDP, economic growth is severely curtailed {cite:p}`reinhart2010growth`. The finding was widely cited by policymakers around the world to justify austerity measures in the wake of the 2008 financial crisis.

Three years later, in April 2013, graduate student Thomas Herndon and his professors at the University of Massachusetts Amherst attempted to replicate the Reinhart-Rogoff results for a class assignment. They could not. After obtaining the original Excel spreadsheet directly from the authors, Herndon and colleagues discovered a critical error: when calculating average growth rates, Reinhart and Rogoff had accidentally excluded five countries (Australia, Austria, Belgium, Canada, and Denmark) due to an Excel formula error {cite:p}`herndon2014debt`.

When the calculation was corrected, the relationship between debt and growth looked very different. Instead of countries with debt above 90% experiencing negative growth $(-0.1\%)$, they actually averaged positive growth of 2.2%. The core conclusion that had influenced austerity policies globally was based on a spreadsheet mistake that went undetected for three years.

This case illustrates several critical lessons:

1. **Errors happen**: Even experienced researchers make mistakes. Careful documentation and code sharing allow others to catch these errors.
2. **Hidden work is vulnerable**: Because Reinhart and Rogoff's data and code were not initially available, the error went undetected for years, during which time the flawed conclusion influenced major policy decisions.
3. **Replicability protects research integrity**: When Herndon and colleagues could replicate the work, they found the error -- demonstrating that transparency strengthens rather than weakens research.

The Reinhart-Rogoff case catalyzed a broader push for transparency in economics research. Many leading journals now require authors to provide complete data and code at the time of publication {cite:p}`vilhuber2020reproducibility,christensen2018transparency`. This represents a recognition that documentation is not optional -- it is fundamental to research integrity.

#### Documentation in practice

For your data cleaning work, **documentation equals your do-file plus comments**. Everything you did to transform raw data into analysis-ready data must be:

- **Written in code** (not done through point-and-click menus)
- **Explained through comments** (not just what you did, but why)
- **Organized systematically** (following a clear structure others can follow)
- **Verifiable** (others can run your code and get the same results)

This is what separates professional policy research from amateur work. Let's examine how to write do-files that meet these standards.

### Writing good do-files

A well-written do-file tells a clear story about what you did and why. It should be structured, commented, and organized so that anyone -- including you six months from now -- can understand and replicate your work.

#### Essential components of a do-file

Every data cleaning do-file should contain five essential components.

 1. Header

Begin every do-file with a header that provides essential information about the project. This header should include:

```stata
/***************************************************
* PROJECT: Brief project description
* AUTHOR: Your name
* DATE: YYYY-MM-DD (update when modified)
* PURPOSE: What this do-file does
* INPUT: List of input files
* OUTPUT: List of output files
* NOTES: Any special requirements/dependencies
***************************************************/
```

For example:

```stata
/***************************************************
* PROJECT: Education Inequality Analysis - Uganda
* AUTHOR: Sarah Omondi
* DATE: 2024-01-15
* MODIFIED: 2024-01-22
* PURPOSE: Clean and merge student, school, and household data
* INPUT:
*   - raw_data/students_2023.dta
*   - raw_data/schools_2023.csv
*   - raw_data/household_survey.xlsx
* OUTPUT:
*   - analysis_data/education_clean.dta
* NOTES: Requires -ssc install mdesc- for missing value analysis
***************************************************/
```

This header immediately tells anyone opening your file what it does, what data it needs, and what it produces.

 2. Setup section

After the header, include a setup section that prepares the STATA environment:

```stata
// SETUP
clear all              // Clear any data in memory
set more off           // Don't pause output
version 17             // Specify STATA version (for compatibility)

// Set working directory
cd "/Users/somondi/projects/education_analysis"

// Start log file
log using "logs/01_data_cleaning.txt", replace text
```

The setup section ensures that your do-file starts with a clean environment and that all output is recorded in a log file for review.

:::{admonition} What is a log file?
:class: tip

A **log file** records everything that appears in your STATA results window -- commands, output, error messages. This creates a permanent record of your analysis that you can review later. Always use log files for data cleaning and analysis work.

To start a log: `log using "filename.txt", replace text`
To close a log: `log close`
:::

 3. Section headers

Divide your do-file into clear sections using headers. This makes it easy to navigate and understand the workflow:

```stata
/*** SECTION 1: IMPORT AND INSPECT DATA ***/

// Code for importing data goes here...

/*** SECTION 2: RENAME AND LABEL VARIABLES ***/

// Subsection: Variable names
// Subsection: Variable labels
// Subsection: Value labels

/*** SECTION 3: FIX VARIABLE TYPES ***/

// Fix string variables that should be numeric
// Encode categorical strings

/*** SECTION 4: HANDLE MISSING VALUES ***/

// And so on...
```

These headers create a roadmap through your work. Someone reading the do-file can quickly understand the workflow and jump to specific sections.

 4. Comments explaining decisions

This is perhaps the most important component. Every significant decision should be explained with a comment.

**Good comments explain why you did something**:

```stata
// Income has 8.1% missing values
// Distribution of missing appears random across regions and age groups
// Decision: Use listwise deletion (drop incomplete cases)
drop if missing(income)
```

**Bad comments just repeat what the code says**:

```stata
// Drop if income is missing
drop if missing(income)
```

The bad comment tells us nothing we could not see from the code itself. The good comment explains the reasoning behind the decision.

Here are more examples of good versus bad comments:

**Good: Explains reasoning**
```stata
// Remove observations with age > 100
// Only 3 cases, all likely data entry errors (e.g., "125" instead of "25")
// Checked: no plausible cases in this elderly age range in our sample
replace age = . if age > 100
```

**Bad: Just describes command**
```stata
// Replace age with missing if age is greater than 100
replace age = . if age > 100
```

**Good: Provides context for decision**
```stata
// Currency conversion for Kyrgyzstan observations
// Income was recorded in som (KGS), need to convert to USD
// Exchange rate on survey date (2023-06-15): 1 USD = 87.3 KGS
// Source: National Bank of the Kyrgyz Republic
replace income_usd = income_kgs / 87.3 if country == "KG"
```

**Bad: No context**
```stata
// Convert income
replace income_usd = income_kgs / 87.3 if country == "KG"
```

The pattern should be clear: **explain why, not just what**. Anyone can see what the code does. Your comments should explain the thinking behind it.

 5. Verification after changes

After every transformation, include code that verifies the change worked as intended:

```stata
// Create age categories
recode age (11/14=1 "11-14") (15/16=2 "15-16") (17/19=3 "17-19"), gen(age_cat)

// VERIFY: Check that recoding worked correctly
tabulate age_cat age, missing
// Look for:
//   - Are all ages assigned to correct categories?
//   - Are there unexpected missing values?
//   - Did we capture all possible ages?
```

These verification steps serve two purposes. First, they catch errors immediately. Second, they document that you checked your work -- important evidence of careful analysis.

#### Template do-file structure

Here is a complete template showing all components together:

```stata
/***************************************************
* PROJECT: [Project name]
* AUTHOR: [Your name]
* DATE: [YYYY-MM-DD]
* PURPOSE: [What this do-file does]
* INPUT: [Input file(s)]
* OUTPUT: [Output file(s)]
* NOTES: [Special requirements]
***************************************************/

/*** SETUP ***/
clear all
set more off
cd "[path/to/working/directory]"
log using "logs/cleaning_log.txt", replace text

/*** SECTION 1: LOAD AND INSPECT DATA ***/

use "raw_data/dataset.dta", clear

// Initial inspection
browse
describe
count

// Expected: [number] observations
// If different, investigate why

/*** SECTION 2: RENAME VARIABLES ***/

// Rename key variables for clarity
rename q3_4b gender
rename q7_income household_income
// [Continue with other renamings...]

/*** SECTION 3: VARIABLE LABELS ***/

label variable gender "Respondent gender"
label variable household_income "Monthly household income (USD)"
// [Continue with other labels...]

/*** SECTION 4: VALUE LABELS ***/

// Gender labels
label define gender_lb 1 "Male" 2 "Female" 3 "Other"
label values gender gender_lb

// [Other value labels...]

// VERIFY labels applied correctly
codebook gender

/*** SECTION 5: FIX VARIABLE TYPES ***/

// Age imported as string, need numeric
describe age  // Currently: str10

// [Explanation of why this happened and how to fix...]
destring age, replace

// VERIFY conversion
describe age  // Should now be: numeric
summarize age  // Check range makes sense

/*** SECTION 6: [Continue with remaining cleaning steps...] ***/

// Each section:
//   - Clear header
//   - Explanation of what and why
//   - Code
//   - Verification

/*** FINAL SECTION: SAVE CLEANED DATA ***/

// Save analysis-ready dataset
save "analysis_data/cleaned_dataset.dta", replace

// Export to CSV for sharing
export delimited "analysis_data/cleaned_dataset.csv", replace

// Close log
log close

/*** CLEANING COMPLETE ***/
// Next step: Load cleaned data for descriptive analysis (see do-file 02_descriptives.do)
```

This template provides a foundation you can adapt for any data cleaning project. The key is consistent structure, clear comments, and verification at each step.

### Testing replicability

How do you know if your work is truly replicable? The gold standard is simple: give your do-file and data to someone else and see if they can reproduce your results.

#### Replicability checklist

Before sharing your work or moving to analysis, test your do-file against this checklist:

**File paths and data access**
- [ ] All file paths are clearly specified (not assumed to be in a particular location)
- [ ] Path to working directory is easy to modify (ideally just one line to change)
- [ ] All input data files referenced in the do-file actually exist
- [ ] All output directories referenced in the do-file exist (or do-file creates them)

**Required packages and dependencies**
- [ ] Any required user-written packages are listed at the top of the do-file
- [ ] Installation commands are provided (e.g., `ssc install mdesc`)
- [ ] STATA version requirements are noted if relevant

**Code completeness**
- [ ] No manual steps are required (everything is in code)
- [ ] No point-and-click operations (all commands scripted)
- [ ] Do-file runs from start to finish without intervention
- [ ] Do-file produces all output files it claims to produce

**Documentation quality**
- [ ] Header includes all essential information (author, date, purpose, inputs, outputs)
- [ ] Section headers organize the workflow clearly
- [ ] Comments explain all non-obvious decisions
- [ ] Comments explain "why" not just "what"
- [ ] Verification steps are included after transformations

**Output and verification**
- [ ] Log file is created and captures all output
- [ ] Final dataset matches described characteristics (number of observations, variables)
- [ ] All key variables are properly labeled (variables and values)
- [ ] Do-file includes checks that verify data quality

#### Testing with a colleague

The most rigorous test of replicability is to give your materials to a colleague and ask them to reproduce your results. This may feel uncomfortable -- what if they find errors? -- but it is precisely the point. Finding errors before you use the data for analysis is far better than discovering them later (or never discovering them at all).

Here is how to conduct a replication test:

1. **Prepare a replication package** containing:
   - Your do-file
   - All raw data files
   - A README file explaining how to run the do-file
   - Any required supplementary files (data dictionaries, codebooks)

2. **Give the package to a colleague** with these instructions:
   - Read the README
   - Modify the working directory path (if needed)
   - Run the do-file from start to finish
   - Check whether the output matches what you described

3. **Ask for feedback**:
   - Did the do-file run without errors?
   - Were all steps clear?
   - Were any decisions unclear or confusing?
   - What would have made the do-file easier to understand?

4. **Revise based on feedback**:
   - Fix any errors discovered
   - Clarify any confusing sections
   - Add missing documentation
   - Re-test if major changes were made

This process may seem time-consuming, but it saves far more time than it costs. Errors caught during the cleaning stage are easy to fix. Errors discovered during analysis (or after publication) are catastrophic.

#### Common replicability failures

Based on the checklist above, here are the most common reasons do-files fail to replicate:

**Problem**: Hard-coded absolute paths
**Example**: `cd "/Users/sarah/Desktop/my_project"`
**Solution**: Use relative paths or include a clear note about changing the path

**Problem**: Undocumented manual steps
**Example**: "I manually deleted the duplicate observations in Excel before importing"
**Solution**: All data modifications must be in code with explanations

**Problem**: Missing package installation
**Example**: Do-file uses `mdesc` but never installs it
**Solution**: Include `ssc install mdesc` with a comment

**Problem**: Assumed file structure
**Example**: Do-file saves to "analysis_data/" which doesn't exist
**Solution**: Create directories in code: `mkdir analysis_data`

**Problem**: Unclear or missing comments
**Example**: `replace income = income/150 if country == "KG"` (no explanation)
**Solution**: Explain why (currency conversion, exchange rate used)

**Problem**: No verification
**Example**: Recode age categories but never check if it worked
**Solution**: Always include verification commands after transformations

#### Why this matters for policy research

You may be thinking: "This seems like a lot of work for data cleaning. Why is it so important?"

Consider the consequences of non-replicable research in policy contexts:

- A government bases an education reform on your analysis, investing millions in the recommended changes. Two years later, new analysts cannot reproduce your results. The policy credibility is destroyed.

- You analyze the impact of a social protection program and recommend expansion. Your supervisor asks for clarification on specific data decisions. Without documentation, you cannot explain your choices with confidence.

- You complete an analysis and move to a new position. Your replacement needs to update the analysis with new data. Without clear documentation, they must start from scratch.

- A stakeholder questions your findings and asks to see your data cleaning procedures. You cannot provide a clear record of what you did and why.

In every case, poor documentation undermines the value of your work. Good documentation, conversely, **increases the impact of your research** by making it trustworthy, verifiable, and usable by others.

The investment in documentation pays dividends throughout your career. Colleagues learn to trust your work. Supervisors know your analyses are reliable. Policymakers can defend decisions based on your research. And you can return to your own work months or years later and understand exactly what you did.

Documentation is not separate from research -- it is research. Treat it accordingly.

:::{tip} Section summary
**Documentation and replicability are not optional extras** -- they are fundamental to research integrity and essential for policy research credibility.

**Key principles**:
- Replicability means others can reproduce your results given your data and code
- Poor documentation has real consequences, as the Reinhart-Rogoff case demonstrates
- Good do-files include: header, setup, section headers, explanatory comments, and verification steps
- Comments should explain "why" not just "what"
- Test replicability by having a colleague run your do-file

**Practical steps**:
- Use the do-file template provided as a starting point
- Work through the replicability checklist before considering your work complete
- Conduct peer review of do-files when possible
- Remember: documentation equals do-file plus comments

**Connection to policy research**: Documentation builds trust in your findings, enables accountability, allows iteration with new data, and protects your reputation as a careful researcher.
:::

---

:::{figure} /_static/figures/B.04.11.1.png
---
align: center
---
:::

:::{figure} /_static/figures/B.04.11.2.png
---
align: center
---
:::

:::{figure} /_static/figures/B.04.11.3.png
---
align: center
---
:::
