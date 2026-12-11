# Professional `.do` file practices

Every policy analyst eventually faces this moment: you open a folder from six months ago, find a file named `analysis_final_FINAL_revised.do`, run it, and discover it produces completely different results than you remember. Or worse, it does not run at all because the file paths are wrong, the data has moved, or you forgot which version of the dataset to use. This frustrating experience is entirely preventable through professional `.do` file practices.

**Do-files** are the foundation of reproducible quantitative policy analysis. They are text files containing all the STATA commands needed to transform raw data into analytical results. When written well, a do-file allows you (or a colleague, or a reviewer) to reproduce your exact analysis months or years later. When written poorly, do-files become sources of confusion and error rather than solutions.

This section presents professional practices that separate reliable, reproducible analysis from chaotic, error-prone work. These are not optional "nice-to-have" features -- they are essential professional standards expected in policy research organizations, government agencies, and academic institutions worldwide.

## Why do-files matter

### The reproducibility problem

Consider a typical policy analysis workflow without do-files:

1. Open STATA and load a dataset
2. Try various commands in the Command window
3. Generate interesting results
4. Copy output to a report
5. Close STATA (everything disappears)

What happens when your supervisor asks: "Can you recalculate those statistics excluding the capital city?" Or when a colleague questions: "Which version of the data did you use?" Or when you need to update the analysis with new data? Without a record of your commands, you must start over, trying to remember what you did.

This approach has fundamental problems:

**Not reproducible**: Commands typed directly into the Command window vanish when you close STATA. There is no record of what you did, making it impossible to reproduce your results.

**Not documented**: Months later, you will not remember why you excluded certain observations or how you created specific variables. Critical analytical decisions are lost.

**Not shareable**: Colleagues cannot verify your work or build on your analysis. Collaboration becomes difficult.

**Error-prone**: Typing commands repeatedly introduces typos and inconsistencies. A small error early in the analysis cascades through all subsequent steps.

**Not auditable**: Reviewers, supervisors, or journal editors cannot verify your methods. This is particularly problematic in policy contexts where decisions affect people's lives and require accountability {cite:p}`christensen2019transparent`.

### The do-file solution

A do-file solves all these problems. It is a plain text file (with a `.do` extension) containing every command needed for your analysis, from loading data through producing final outputs. When you run the do-file, STATA executes all commands in sequence, exactly as written.

Benefits of working exclusively with do-files include:

**Reproducibility**: Run the same do-file tomorrow, next month, or next year -- you get identical results (assuming the input data has not changed).

**Documentation**: Comments in the do-file explain what you did and why. Your analytical decisions are preserved.

**Collaboration**: Share the do-file with colleagues who can run your exact analysis, verify results, or extend your work.

**Error correction**: Find a mistake? Fix it once in the do-file and rerun everything. No need to remember and retype 50 commands.

**Efficiency**: Updating analysis with new data requires only running the do-file again. What took hours to do manually now takes seconds.

**Transparency**: Others can review your methods step by step. This builds trust in your findings and strengthens policy recommendations {cite:p}`lupia2014openness`.

### Professional standard: never work without a do-file

Establish this rule from the start of your career: **every analysis must be done in a do-file**. Typing commands directly in the Command window is acceptable only for quick exploration (checking a variable name, testing a command syntax) but never for analysis that produces results you will use or report.

This discipline feels cumbersome initially but becomes natural with practice. The time invested in writing good do-files pays dividends immediately and compounds over time. Experienced analysts can complete projects faster because their code is organized, documented, and reusable.

:::{figure} /_static/figures/B.05.06.1.png
---
align: center
---
:::

## Do-file structure

A well-structured do-file follows a consistent organization that makes it easy to understand and maintain. The structure presented here is based on international best practices and adapted from professional policy research organizations {cite:p}`dime2021analytics`.

### Essential components

Every professional do-file should include these components in this order:

 1. Header section

The header identifies what the do-file does and provides context for future users (including your future self):

```stata
********************************************************************************
**                     DESCRIPTIVE STATISTICS - EDUCATION DATA               **
********************************************************************************
*
* Project:      LSMS education equity analysis
* Author:       [Your Name]
* Affiliation:  [Your Organization]
* Date:         January 15, 2024
* Modified:     January 22, 2024
* Purpose:      Calculate descriptive statistics for school enrollment and
*               test scores, comparing urban/rural and regional differences
*
* Input:        household_survey.dta (LSMS household roster)
*               education_module.dta (LSMS education module)
* Output:       tables/descriptive_stats.xlsx
*               logs/education_descriptives_2024-01-15.log
*
* Notes:        Analysis for policy brief on education equity
*               Focuses on children aged 6-14
*               Uses LSMS sampling weights throughout
********************************************************************************
```

This header follows a standard format used in policy research. The title (in the box) provides immediate identification. The metadata tells you who wrote this code, when, and why. The input/output documentation specifies exactly which files are used and created. The notes section captures context that might not be obvious from the code itself.

Notice that the header includes a "Modified" date. Update this each time you make significant changes to the do-file, creating a simple version history.

 2. Setup section

The setup section prepares STATA for analysis and should always appear in this order:

```stata
************************* SETUP *************************

** Close any open log files
capture log close _all

** Clear memory and set defaults
clear all
set more off
set maxvar 10000

** Set working directory
* Note: Adjust path for your computer
cd "/Users/analyst/LSMS_analysis"

** Confirm working directory
pwd

** Start log file
log using "logs/education_descriptives_`c(current_date)'.log", replace text
```

Let's examine each command:

**`capture log close _all`**: Closes any log files that might be open from a previous session. The `capture` prefix prevents STATA from showing an error message if no log was open. This is good practice because it allows the do-file to run cleanly regardless of STATA's current state.

**`clear all`**: Removes any data currently in memory and resets STATA to a clean state. This ensures your analysis starts fresh without interference from previous work.

**`set more off`**: Tells STATA not to pause when output fills the screen. When running do-files that produce substantial output, you do not want STATA waiting for you to press a key after every screen of results.

**`set maxvar 10000`**: Increases the maximum number of variables STATA can handle. LSMS and other large surveys often have thousands of variables, exceeding STATA's default limit. Adjust this number based on your dataset size.

**`cd "path"`**: Changes to your working directory -- the folder containing your data, code, and outputs. Once you set the working directory, you can use relative paths (just file names) rather than full paths for all subsequent commands.

**`pwd`**: Displays the current working directory in the results window. This confirmation helps you verify you are working in the correct location.

**`log using "path"...`**: Opens a log file that records all commands and output from your session. The `c(current_date)` component automatically includes the date in the filename, creating unique log files for each analysis session. The `text` option creates a plain text log (`.log`) rather than STATA's binary format (`.smcl`), making logs easier to read in any text editor.

 3. Data loading section

Load data immediately after setup:

```stata
************************* LOAD DATA *************************

** Load main household dataset
use "data/household_survey.dta", clear

** Basic verification
count
describe
```

The `clear` option in `use` replaces any data in memory. Following data loading with `count` and `describe` provides immediate verification that the data loaded correctly and contains the expected observations and variables.

If your analysis merges multiple datasets, load the primary dataset here and merge others in the next section.

 4. Analysis section

This is where your analytical work happens. Organize commands into logical blocks with clear section headers:

```stata
************************* VARIABLE PREPARATION *************************

** Create age categories for children
gen child_age_group = 1 if age >= 6 & age <= 10
replace child_age_group = 2 if age >= 11 & age <= 14
label define age_groups 1 "Ages 6-10" 2 "Ages 11-14"
label values child_age_group age_groups

** Create urban/rural indicator (if not already present)
* Note: Urban defined as localities with pop > 20,000
recode locality_type (1/2 = 1 "Urban") (3/5 = 0 "Rural"), generate(urban)


************************* DESCRIPTIVE STATISTICS *************************

** Overall enrollment rates
tabulate enrolled
tabulate enrolled [aweight = survey_weight]

** Enrollment by urban/rural
tabstat enrolled, by(urban) statistics(mean sd n)

** Regional comparisons
bysort region: summarize test_score

** Age group analysis
table child_age_group, contents(mean enrolled sd enrolled n enrolled)


************************* IDENTIFY ISSUES *************************

** Check for missing test scores
count if missing(test_score) & enrolled == 1
list household_id child_id age if missing(test_score) & enrolled == 1

** Identify potential outliers
summarize test_score, detail
list household_id test_score if test_score < r(p1) | test_score > r(p99)
```

Each section has a clear purpose, signaled by a section header. Commands are grouped logically (all variable preparation together, all descriptive statistics together). This organization makes the do-file easy to navigate and understand.

Notice the use of blank lines to separate logical units within sections. This white space improves readability significantly.

 5. Closing section

End every do-file with proper cleanup:

```stata
************************* CLOSING *************************

** Save modified dataset if needed
* save "data/education_analyzed.dta", replace

** Display completion message
display "Analysis completed on `c(current_date)' at `c(current_time)'"

** Close log file
log close _all

** Clear memory
clear all
```

The completion message creates a timestamp in your log showing when the analysis finished. Closing the log explicitly ensures all output is written to disk. Clearing memory establishes a clean ending state.

### Complete template

Here is a complete do-file template you can use for your own analyses:

```stata
********************************************************************************
**                          [YOUR PROJECT TITLE]                              **
********************************************************************************
*
* Project:      [Project name]
* Author:       [Your name]
* Date:         [Date created]
* Purpose:      [Brief description of what this do-file does]
*
* Input:        [List of input datasets]
* Output:       [List of outputs produced]
*
* Notes:        [Important context or decisions]
********************************************************************************


************************* SETUP *************************

capture log close _all
clear all
set more off
set maxvar 10000

cd "[your/working/directory]"
pwd

log using "logs/analysis_`c(current_date)'.log", replace text


************************* LOAD DATA *************************

use "data/your_dataset.dta", clear

count
describe


************************* YOUR ANALYSIS *************************

* [Your analytical commands go here]
* [Organize into logical sections with headers]


************************* CLOSING *************************

display "Analysis completed on `c(current_date)' at `c(current_time)'"
log close _all
clear all
```

:::{container} placeholder
**Overview** of essential do-file commands for quick reference.
:::

## Commenting best practices

Comments are messages to human readers (including your future self) explaining what your code does and why. STATA ignores comments when executing code, so you can write freely without affecting analysis.

### Comment syntax

STATA provides three ways to add comments:

**Line comments with asterisk**: A line starting with `*` is treated as a comment:

```stata
* This entire line is a comment
* Calculate mean test scores for urban areas
summarize test_score if urban == 1
```

**Inline comments with double-slash**: Text after `//` on a line is treated as a comment:

```stata
summarize test_score if urban == 1  // Urban schools only
tabulate region  // Four regions in sample
```

**Block comments with slash-star**: Text between `/*` and `*/` is treated as a comment, even across multiple lines:

```stata
/*
This is a block comment.
It can span multiple lines.
Useful for detailed explanations or temporarily disabling code.
*/

summarize test_score  /* you can also use block comments inline */
```

### What to comment

**Comment the why, not the what**: Your comments should explain your reasoning and context, not simply describe what the code does. The code itself shows *what* happens; comments explain *why*.

Good example:
```stata
* Exclude households with negative income (likely data errors from Question 4.2)
drop if household_income < 0
```

Poor example:
```stata
* Drop observations where household income is less than zero
drop if household_income < 0
```

The poor example merely restates what the code does. The good example explains *why* you are excluding these observations, providing reasoning that helps future readers understand your analytical decision.

**Explain non-obvious choices**:

```stata
* Use median instead of mean due to extreme outliers in income distribution
* (see histogram in preliminary_exploration.pdf)
tabstat household_income, by(region) statistics(median p25 p75)
```

**Document data decisions**:

```stata
* Note: LSMS defines "urban" as localities with population > 20,000
* This differs from national census definition (> 10,000)
* Using LSMS definition for consistency with sampling weights
recode locality_type (1/2 = 1 "Urban") (3/5 = 0 "Rural"), generate(urban)
```

**Explain conditional logic**:

```stata
* School-age children defined as ages 6-14 per national education policy
* Primary school: ages 6-11 (grades 1-6)
* Lower secondary: ages 12-14 (grades 7-9)
gen school_age = (age >= 6 & age <= 14)
```

**Flag issues for follow-up**:

```stata
* TODO: Investigate why 47 households have missing education expenditure
* These are mostly in Region 3 -- data collection issue?
count if missing(education_expenditure)
```

**Cite sources for methods**:

```stata
* Consumption aggregate calculation follows World Bank LSMS guidelines
* See: Deaton & Zaidi (2002), Chapter 3
gen monthly_consumption = food_exp + nonfood_exp + (durable_exp / 12)
```

### Comment organization patterns

**Section headers**: Use prominent headers to divide your do-file into major sections:

```stata
************************* VARIABLE CONSTRUCTION *************************
```

or

```stata
********************
** DATA CLEANING **
********************
```

Choose a style and use it consistently throughout your do-files.

**Subsection comments**: Within major sections, use simpler headers for subsections:

```stata
** Education variables
* [commands]

** Employment variables
* [commands]
```

**Inline explanations**: For complex commands, add brief inline comments:

```stata
egen total_consumption = rowtotal(food nonfood), missing  // missing option keeps obs with some missing components
```

### Comments for collaboration

When working in teams, comments become even more critical. Consider these practices:

**Attribution for contributions**:
```stata
* Modified 2024-02-15 by J. Kamau: Added regional urban/rural stratification
* Modified 2024-03-01 by A. Silva: Corrected sampling weight variable name
```

**Explanation of changes**:
```stata
* Previous version used household-level weights;
* changed to individual-level weights per team meeting 2024-02-20
```

**Questions for team members**:
```stata
* NOTE FOR TEAM: Should we exclude households with zero reported income,
* or recode to missing? Currently excluding -- see line 247.
```

### Comments to avoid

Some commenting practices create clutter without adding value:

**Obvious comments**:
```stata
* Load data
use dataset.dta, clear  // BAD: obvious from the command
```

**Outdated comments**: Comments that contradict the code are worse than no comments:
```stata
* Calculate statistics for urban areas only
summarize test_score  // BAD: comment says "urban only" but code has no filter
```

**Redundant comments**:
```stata
* Tabulate region variable to see distribution of regions
tabulate region  // BAD: repeats what is obvious
```

Better practice:
```stata
* Check regional distribution for sampling adequacy
tabulate region
```

**Over-commenting**: Every line does not need a comment. Group related commands and comment on what the group accomplishes:

Good:
```stata
* Create socioeconomic status index from asset ownership
gen has_refrigerator = (assets_1 == 1)
gen has_television = (assets_2 == 1)
gen has_vehicle = (assets_3 == 1)
egen ses_index = rowtotal(has_refrigerator has_television has_vehicle)
```

Excessive:
```stata
* Create refrigerator ownership indicator
gen has_refrigerator = (assets_1 == 1)
* Create television ownership indicator
gen has_television = (assets_2 == 1)
* Create vehicle ownership indicator
gen has_vehicle = (assets_3 == 1)
* Sum asset ownership to create SES index
egen ses_index = rowtotal(has_refrigerator has_television has_vehicle)
```

:::{container} placeholder
**Admonition** for the One-Month Rule.
:::

## Running do-files

### Creating and editing do-files

To create a new do-file in STATA, click the "New Do-file Editor" button (the icon showing a pencil and paper) or use the menu: **File > New > Do-file**. This opens STATA's built-in do-file editor.

The do-file editor is a simple text editor with STATA-specific features:
- Syntax highlighting (commands appear in different colors)
- Auto-completion for commands and variable names
- Ability to run selected commands
- Line numbering for easy reference

You can also create and edit do-files in any text editor (Notepad++, Sublime Text, VS Code, etc.). Do-files are plain text, so any editor works. Many analysts prefer external editors with more advanced features, but STATA's built-in editor is perfectly adequate for most purposes.

### Running do-files

There are several ways to execute do-files:

**Run entire do-file**: Click the "Execute (do)" button (icon showing a page with a gear) or press **Ctrl+D** (Windows/Linux) or **Cmd+Shift+D** (Mac). This runs all commands in the do-file from top to bottom.

**Run selected commands**: Highlight specific lines, then click "Execute (do)" or use the keyboard shortcut. This runs only the highlighted commands, useful for testing specific sections.

**Run from Command window**: Type `do "path/to/filename.do"` in the Command window. This is helpful when running do-files from specific locations or when automating batch processing.

### Reading STATA output

When you run a do-file, all commands and their outputs appear in the Results window. The log file (if you opened one) captures this exact output for later reference.

Learn to read STATA output systematically:

**Command echo**: STATA displays each command before its output, prefixed with a dot (`.`):
```
. summarize test_score

    Variable |        Obs        Mean    Std. Dev.       Min        Max
-------------+---------------------------------------------------------
  test_score |        487       72.43       12.84      32.5       98.3
```

The dot-prefixed line shows the command that ran. The table below shows the results.

**Error messages**: If a command fails, STATA displays an error message in red:
```
. summarize test_scores
variable test_scores not found
r(111);
```

The error explains what went wrong (`test_scores` does not exist) and provides an error code (`r(111)`). Common error codes become familiar with experience. When you see an error:
1. Read the message carefully (STATA's errors are usually informative)
2. Check for typos in variable names or command syntax
3. Verify the variable exists: `describe varname`
4. Check that data is loaded: `count`

**Warnings**: Some messages are warnings rather than errors. STATA displays the warning but continues running:
```
. tabulate region test_score
note: test_score has 13 missing values
```

Warnings alert you to potential issues (here, missing values) but do not stop execution. Pay attention to warnings -- they often reveal data quality problems.

### Iterative workflow

Professional analysts use an iterative workflow when developing do-files:

1. **Write a few commands** in the do-file editor
2. **Run those commands** (highlight and execute)
3. **Check the output** in the Results window
4. **Revise if needed** (fix errors, adjust commands)
5. **Add comments** explaining what you did
6. **Repeat** for the next section

This cycle continues until your analysis is complete. Work incrementally -- do not write 200 lines of code before testing. Test frequently to catch errors early.

Once the do-file is working correctly, run it from top to bottom to verify the complete sequence works. This final check often reveals problems that were not apparent when running sections individually (for example, a variable created in Section 3 is used incorrectly in Section 5).

### Debugging do-files

When a do-file fails partway through, use these debugging strategies:

**Check the error location**: STATA stops at the first error. Look at the command that failed and the commands immediately before it.

**Use `display` for diagnostics**: Insert `display` commands to check intermediate values:
```stata
* Calculate percentage
gen percent_enrolled = (enrolled / total) * 100
display "Checking percent calculation..."
summarize percent_enrolled
```

**Comment out sections**: Use block comments to temporarily disable sections and isolate the problem:
```stata
/*
* Temporarily disabled while debugging Section 4
gen problematic_variable = ...
*/
```

**Run line by line**: Highlight and run commands one at a time to find exactly where things go wrong.

**Check variable names**: Many errors come from simple typos. Use STATA's tab completion to reduce typos when typing variable names.

**Verify data state**: Use `describe`, `count`, and `list` commands to verify your data is in the expected state at critical points.

## Version control and organization

Professional policy analysis requires careful organization of files and systematic tracking of changes. As projects grow more complex, good organizational practices become essential for efficiency and reliability.

### File naming conventions

Adopt consistent, informative naming conventions for all project files:

**Do-files**: Use descriptive names indicating purpose and date:
- `01_data_cleaning_2024-01-15.do`
- `02_descriptive_statistics_2024-01-20.do`
- `03_regression_analysis_2024-02-01.do`

Number files to indicate sequence. Include dates for version tracking. Avoid names like `analysis.do`, `final.do`, or `final_v2_revised.do` that provide no information about content.

**Datasets**: Indicate processing stage and date:
- `household_survey_raw_2024-01-10.dta` (original data, never modified)
- `household_survey_cleaned_2024-01-15.dta` (after cleaning)
- `household_survey_analysis_2024-01-20.dta` (with constructed variables)

**Outputs**: Clearly identify content and date:
- `enrollment_by_region_2024-01-20.xlsx`
- `descriptive_statistics_table1_2024-01-20.xlsx`

**Log files**: Automatically dated logs help trace your analytical history:
- `analysis_15_Jan_2024.log`
- `descriptives_20_Jan_2024.log`

Using the ``c(current_date)'` feature in your log command creates these automatically.

### Folder structure

Organize project files into a clear folder hierarchy. A standard structure for policy analysis projects:

```
LSMS_Education_Analysis/
├── data/
│   ├── raw/
│   │   ├── household_survey_2023.dta
│   │   └── education_module_2023.dta
│   └── processed/
│       ├── household_cleaned_2024-01-15.dta
│       └── analysis_ready_2024-01-20.dta
├── code/
│   ├── 01_data_cleaning.do
│   ├── 02_variable_construction.do
│   ├── 03_descriptive_analysis.do
│   └── 04_regression_analysis.do
├── output/
│   ├── tables/
│   │   ├── table1_descriptives.xlsx
│   │   └── table2_regressions.xlsx
│   └── figures/
│       ├── enrollment_trends.png
│       └── regional_disparities.png
├── logs/
│   ├── cleaning_15_Jan_2024.log
│   └── analysis_20_Jan_2024.log
└── documentation/
    ├── codebook.pdf
    ├── analysis_notes.txt
    └── meeting_notes_2024-01-18.txt
```

This structure provides several benefits:

**Separation of concerns**: Raw data, processed data, code, and outputs are clearly separated. You know where to find everything.

**Protection of raw data**: Raw data lives in its own folder and is never modified. All cleaning and processing work on copies in the `processed` folder. If you make a mistake, you can always return to the pristine original data.

**Clear workflow**: Numbered do-files in the `code` folder show the analytical sequence. Anyone can understand the workflow by looking at the file names.

**Organized outputs**: Tables and figures are separated, making it easy to find specific outputs for reports or presentations.

**Documentation**: A dedicated folder for documentation, codebooks, and notes keeps contextual information accessible.

### Working directory approach

Set your working directory to the project's root folder (in this example, `LSMS_Education_Analysis`). Then use relative paths to access files:

```stata
cd "/Users/analyst/projects/LSMS_Education_Analysis"

* Load data using relative path
use "data/raw/household_survey_2023.dta", clear

* Save processed data using relative path
save "data/processed/household_cleaned.dta", replace

* Export table using relative path
export excel using "output/tables/descriptives.xlsx", replace
```

This approach has important advantages. If you move the entire project folder or share it with a colleague, the relative paths still work. Only the `cd` command at the top of your do-file needs to change to reflect the new location.

Contrast this with absolute paths that break when you move the project:

```stata
* BAD: absolute paths that break when project moves
use "C:/Users/analyst/projects/LSMS_Education_Analysis/data/raw/household_survey_2023.dta", clear
```

### Simple version control

For individual work or small teams without formal version control systems (like Git), implement simple versioning:

**Save dated versions of key do-files**:
```
code/
├── 02_descriptive_analysis_2024-01-15.do
├── 02_descriptive_analysis_2024-01-22.do
└── 02_descriptive_analysis_2024-02-01.do
```

Keep dated versions when making significant changes. If a new approach fails, you can revert to the previous working version.

**Use a "current" version**:
```
code/
├── 02_descriptive_analysis_current.do
└── archive/
    ├── 02_descriptive_analysis_2024-01-15.do
    └── 02_descriptive_analysis_2024-01-22.do
```

The `current` file is your active working version. When you make major changes, copy the current version to `archive` with a date stamp, then modify the current file.

**Document major changes**:

At the top of your do-file, maintain a change log:

```stata
********************************************************************************
*
* Version History:
* 2024-01-15: Initial version
* 2024-01-22: Added regional subgroup analysis (per supervisor feedback)
* 2024-02-01: Changed weighting from household to individual level
*
********************************************************************************
```

This provides a quick reference to how the analysis evolved.

### Backup strategy

Establish a reliable backup routine for all project files:

**Automated cloud backup**: Use services like Dropbox, OneDrive, or Google Drive to store your project folder. These sync automatically and maintain version history.

**Institutional storage**: Many organizations provide network drives or institutional repositories. Store projects there in addition to your local computer.

**External backup**: Periodically copy entire project folder to an external drive, especially before major changes.

**Raw data protection**: Keep the original raw data in at least three places:
1. Your project's `data/raw` folder
2. A backup drive or cloud storage
3. An institutional archive (if available)

Never rely on a single copy of irreplaceable data.

### Collaborative workflows

When working in teams, additional organizational practices become important:

**Shared folder structure**: All team members use identical folder structures and naming conventions. Document these conventions in a `README.txt` file in the project root.

**Coordinated do-files**: Assign different do-files to different team members to avoid conflicts:
- Person A: `01_data_cleaning.do`
- Person B: `02_variable_construction.do`
- Person C: `03_analysis.do`

**Communication**: Use a shared document (or project management tool) to track:
- Who is working on which files
- What changes were made
- Outstanding questions or issues
- Decisions made in team meetings

**Master do-file**: Create a master do-file that runs all component do-files in sequence:

```stata
********************************************************************************
**                          MASTER DO-FILE                                    **
**                     LSMS Education Equity Analysis                         **
********************************************************************************

clear all
set more off
cd "/Users/analyst/projects/LSMS_Education_Analysis"

* Run all analysis files in sequence
do "code/01_data_cleaning.do"
do "code/02_variable_construction.do"
do "code/03_descriptive_analysis.do"
do "code/04_regression_analysis.do"

display "Complete analysis finished at `c(current_time)`"
```

The master do-file provides a one-command method to reproduce the entire analysis from raw data to final results.

:::{container} placeholder
**Admonition** listing the WB best practices for collaborative research in an international environment.
:::

### Archiving completed projects

When a project is complete (report published, thesis submitted, policy brief released), create a final archive:

1. **Run complete analysis one final time** to ensure reproducibility
2. **Document everything**: Add a comprehensive README file explaining:
   - Project purpose and context
   - Data sources and dates
   - How to run the analysis (sequence of do-files)
   - Any special requirements or dependencies
   - Contact information for questions
3. **Check file organization**: Verify all files are in appropriate folders
4. **Create archive copy**: Copy the entire project folder to a separate archive location
5. **Add date**: Rename archive with completion date: `LSMS_Education_Analysis_FINAL_2024-02-15`

This final archive becomes the definitive version. If someone questions your results years later, you can retrieve this exact archive and reproduce everything.

