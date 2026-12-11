# `log`ging your work

Do-files document what you intend to do. Log files document what actually happened. While do-files contain your analytical commands, log files capture the complete record of STATA's execution -- every command run, every output table generated, every error message encountered. For policy research demanding accountability and transparency, logging transforms your analysis from a series of actions into verifiable documentation.

This section introduces log files as an essential component of reproducible policy research. Combined with do-files from Section 3, logging ensures that your analytical sessions can be reviewed, verified, and shared with collaborators, supervisors, and stakeholders.

## Why log?

Logging serves four critical functions in policy research. Understanding these functions clarifies why professional policy organizations expect logged analyses as standard practice.

### Documentation

Log files create a complete record of your analytical session. Every command executed, every table produced, every summary statistic calculated appears in the log exactly as it appeared in your Results window. This documentation proves invaluable when revisiting analysis weeks or months later.

Consider a researcher at Tanzania's National Bureau of Statistics analyzing the 2019/2020 Household Budget Survey. Initial analysis occurs in March 2020. In August 2020, the ministry requests additional calculations. Without log files, the researcher must re-run all commands to determine what was previously calculated. With log files, the researcher opens the March log, reviews the exact analyses conducted, and identifies what additional work is needed. The log file serves as a detailed analytical diary.

### Reproducibility

Reproducibility requires more than showing your code -- you must demonstrate that the code produces the results you claim. A do-file shows commands; a log file proves those commands generated specific output {cite:p}`long2009workflow`.

When submitting research for peer review or presenting findings to ministry officials, providing both do-files and log files demonstrates transparency. Reviewers can examine your code, run it themselves, and compare their output to your logged output. Any discrepancies become immediately apparent, enabling identification of software version differences, data access issues, or coding errors.

### Troubleshooting

Error messages disappear from the Results window when you close STATA. If an analysis fails while you're away from your computer (perhaps running overnight with a large dataset), you return to find STATA idle with no record of what went wrong.

Log files preserve every error message. This is particularly valuable when working with complex LSMS datasets where variable naming inconsistencies, missing values, or data type mismatches can generate cryptic errors. A researcher analyzing the Nigeria General Household Survey might encounter errors related to string-to-numeric conversion in income variables. The log file documents the exact error message, the command that triggered it, and the context in which it occurred -- essential information for troubleshooting.

### Professional standards

International development organizations, research institutes, and government statistical agencies expect logged analysis. The World Bank's Development Impact Evaluation (DIME) group requires log files for all analytical work {cite:p}`bjarkefur2021development`. National statistical offices following international best practices document their data processing and analysis through logging. Research papers submitted to policy journals increasingly require replication files that include both code and logged output.

Logging is not an advanced technique reserved for complex analyses -- it is a baseline professional standard, as fundamental as commenting your code or organizing your files. Learning to log your work now establishes habits that will serve you throughout your policy research career.

:::{admonition} Policy maker's perspective
A senior economist at Ethiopia's Policy Studies Institute reflects on the role of logging in ministry work: "When we present poverty estimates to the Ministry of Finance, they don't simply accept our numbers. They ask how we calculated them, what assumptions we made, what data we excluded. Log files let us show them exactly what we did. We can say, 'Here is the command that generated this table, and here is the output showing that 43,729 households were included.' That specificity builds trust. Without logs, we're asking them to trust us. With logs, we're showing them our work."
:::

## Starting a log file

STATA provides straightforward commands for initiating log files. The essential syntax is `log using` followed by a filename, but several options affect how logs are created and managed.

### Basic log command

The simplest log command specifies only a filename:

```stata
log using "analysis_log.log"
```

This creates a log file named `analysis_log.log` in your current working directory. From this point forward, everything appearing in the Results window is simultaneously written to the log file.

**File format**: The `.log` extension creates a plain text file readable in any text editor. This universal accessibility makes `.log` files preferable for sharing with collaborators who may not have STATA.

Alternatively, specify `.smcl` (STATA Markup and Control Language) format:

```stata
log using "analysis_log.smcl"
```

SMCL files preserve STATA's formatting, including colors, clickable links, and special characters. However, they require STATA to view properly. For most policy research where sharing and archiving are priorities, `.log` format is recommended.

### The `replace` option

If a log file with the specified name already exists, STATA refuses to overwrite it without explicit permission. Running the basic command above when `analysis_log.log` already exists produces an error:

```
file analysis_log.log already exists
r(602);
```

The `replace` option authorizes STATA to overwrite existing files:

```stata
log using "analysis_log.log", replace
```

This is useful when iteratively developing an analysis. You run your do-file, identify an error, modify the code, and run it again. The `replace` option ensures each run creates a fresh log without accumulating output from previous attempts.

**Caution**: The `replace` option permanently deletes the previous log file. If you need to preserve earlier versions, use different filenames or the `append` option.

### The `append` option

Rather than replacing an existing log, you can append new content to it:

```stata
log using "analysis_log.log", append
```

This adds the current session's output to the end of the existing log file. Appending is useful for ongoing projects where you want a cumulative record of all analytical sessions.

However, for most policy research, separate log files for each analytical session provide better organization. Appending can create very long log files that are difficult to navigate when searching for specific analyses.

### Organizing log files

Rather than saving logs in your main project directory, organize them in a dedicated subfolder:

```stata
log using "log/analysis_log.log", replace
```

This assumes you have created a `log/` subfolder (recall the recommended folder structure from Section 4). Organizing logs separately prevents clutter and makes archiving straightforward.

### Descriptive filenames

Generic names like `log.log` or `analysis.log` provide little information when you accumulate multiple logs. Descriptive names incorporating dates and analysis topics improve organization:

```stata
log using "log/poverty_analysis_2024-12-20.log", replace
```

Three months later, you immediately know this log contains poverty analysis conducted on December 20, 2024. When working on multiple analyses simultaneously, topic-specific names prevent confusion:

```stata
log using "log/education_enrollment_analysis.log", replace
log using "log/health_expenditure_analysis.log", replace
log using "log/income_sources_analysis.log", replace
```

### Automated timestamps

For researchers running analyses frequently, manually typing dates becomes tedious and creates opportunities for errors (forgetting to update the date, creating multiple logs with the same date on the same day). STATA can automatically generate timestamps in filenames.

The `ideal.do` template introduced in Section 3 demonstrates this approach:

```stata
log using "log/Log `c(current_date)' `c(current_time)'.log", replace
```

**How this works**:
- `` `c(current_date)' `` inserts the current date (e.g., "20 Dec 2024")
- `` `c(current_time)' `` inserts the current time (e.g., "14:23:15")
- The surrounding backticks and single quotes (`` `...' ``) tell STATA to evaluate these as commands, not literal text

When you run this command on December 20, 2024 at 2:23 PM, STATA creates:

```
Log 20 Dec 2024 14:23:15.log
```

This filename is unique to the minute, preventing conflicts even if you run multiple analyses in one day.

**Advantages**:
- No manual date entry required
- Filenames are automatically unique
- Exact time provides detailed record of when analysis occurred

**Disadvantages**:
- Filenames include spaces (requiring quotation marks in commands)
- Generic "Log" prefix provides no information about analysis content
- Date format may not sort chronologically in file browsers (day-month-year vs year-month-day)

### Combined approach: Descriptive names with automated dates

Combining descriptive prefixes with automated timestamps provides the best of both approaches:

```stata
log using "log/poverty_`c(current_date)'.log", replace
```

This creates filenames like `poverty_20 Dec 2024.log`, balancing content description with automatic dating.

For chronological sorting in file browsers, specify date format explicitly:

```stata
local today = string(date(c(current_date), "DMY"), "%tdCCYY-NN-DD")
log using "log/poverty_`today'.log", replace
```

This creates `poverty_2024-12-20.log`, which sorts chronologically. The syntax is more complex, but `local` macros (covered fully in advanced STATA courses) are not required for effective logging at this stage.

:::{admonition} Choosing your approach
**For beginners**: Start with manual descriptive names including dates: `"log/poverty_analysis_2024-12-20.log"`. This is simple, clear, and sufficient for most analyses.

**For frequent users**: Adopt automated timestamps once comfortable with basic logging: `"log/Log `c(current_date)' `c(current_time)'.log"`. The efficiency gains accumulate with regular use.

**For collaborative projects**: Agree on naming conventions with your team. Consistency matters more than which specific approach you choose.
:::

### Log file location and working directory

Log files are created in your current working directory unless you specify a path. If your working directory is set to your main project folder (recall Section 4), the command:

```stata
log using "log/poverty_analysis_2024-12-20.log", replace
```

creates the log in the `log/` subfolder within your project directory.

If you have not set a working directory, STATA saves the log file wherever it defaults to (often your user home directory), making it difficult to locate later. **Always set your working directory** at the start of your do-file before initiating logging.

:::{container} placeholder
**Screenshot** showing proper folder structure with log files organized in dedicated subfolder
:::

## Managing logs

Once a log file is open, STATA provides commands to pause, resume, and close logging. Understanding these commands enables flexible documentation suited to different analytical needs.

### Checking log status

To verify whether a log is currently active:

```stata
log query
```

STATA responds with information about any open logs, including the filename and status. If no log is open, STATA reports "no log file open."

### Temporarily pausing logs

Sometimes you need to run commands without logging the output. Perhaps you're exploring data interactively, testing different approaches, or running diagnostic commands whose output would clutter the log.

Pause logging with:

```stata
log off
```

STATA stops writing to the log file but keeps it open. Commands executed after `log off` appear in your Results window but not in the log file.

Resume logging with:

```stata
log on
```

STATA resumes writing to the same log file, appending new output after the point where logging was paused.

**When to pause logging**:
- Exploratory data browsing not relevant to final analysis
- Testing commands to verify syntax before committing to logged analysis
- Running commands whose output is excessively verbose (e.g., listing thousands of observations)

**When NOT to pause logging**:
- During analysis that generates results you might reference later
- When running commands that modify data (these should always be logged for reproducibility)
- When troubleshooting errors (you want the error messages in the log)

### Closing logs

When your analytical session concludes, close the log file:

```stata
log close
```

This finalizes the log, ensuring all output is written to disk. The log file is now complete and can be opened in any text editor for review.

**Critical practice**: Always close your log at the end of your do-file. Failing to close logs can result in incomplete log files if STATA crashes or the computer loses power. The final command in your do-file should be `log close`.

### Managing multiple logs

STATA can maintain multiple log files simultaneously, distinguished by names. This advanced feature is useful for complex projects requiring separate logs for different analysis components.

**Named logs**:

```stata
log using "log/descriptive_stats.log", replace name(descriptives)
log using "log/regressions.log", replace name(models)
```

Now two logs are active simultaneously. Commands executed appear in both logs.

**Closing specific logs**:

```stata
log close descriptives
```

This closes only the log named "descriptives," leaving the "models" log open.

**Closing all logs**:

```stata
log close _all
```

This closes every open log file, regardless of name.

For most policy research applications, a single log per analytical session is sufficient. Multiple logs add complexity that is rarely justified for standard analyses.

### The `capture log close` command

The recommended practice for starting do-files (from Section 3 and `ideal.do`) includes:

```stata
capture log close
```

This command closes any currently open log files. The `capture` prefix suppresses error messages if no log is open.

**Why this matters**: If you run a do-file while a log is already open from a previous session, STATA would generate an error when encountering `log using` (because a log is already active). The do-file execution would halt. Including `capture log close` at the start of every do-file prevents this issue.

**Standard do-file header structure** (from Section 3):

```stata
* SETUP
clear all
set more off
capture log close

* WORKING DIRECTORY
cd "/path/to/project"

* START LOG
log using "log/analysis_log.log", replace
```

This sequence ensures a clean analytical environment: memory cleared, pagination disabled, any previous logs closed, working directory set, new log initiated.

:::{figure} /_static/figures/B.02.07.2.png
---
align: center
---
The log lifecycle in STATA.
:::

## Log file best practices

Professional logging requires more than simply turning logs on and off. These practices enhance log file usefulness for documentation, collaboration, and long-term archiving.

### Start logging early

Initiate your log file immediately after setting the working directory and before loading data:

```stata
* SET WORKING DIRECTORY
cd "/Users/researcher/Tanzania_HBS_2019"

* START LOG
log using "log/poverty_analysis_2024-12-20.log", replace

* LOAD DATA
use "input/household_consumption.dta", clear
```

This ensures the log captures your data loading command. When reviewing the log later, you immediately see which dataset the analysis used. Starting the log after loading data means the log lacks this critical information.

### Include metadata in do-files

While log files automatically include timestamps, additional context helps when reviewing logs later. Add comments at the start of your do-file describing the analysis purpose, data source, and expected outputs:

```stata
/*==============================================================================
Analysis: Poverty rates by region for Tanzania HBS 2019/2020
Purpose:  Calculate poverty headcount and gap for policy brief
Author:   Research Team, National Bureau of Statistics
Date:     December 20, 2024
Data:     HBS 2019/2020 household consumption module
==============================================================================*/
```

These comments appear in the log file (comments in do-files are echoed to logs), providing essential context.

### Use section headers

Long analyses benefit from clear section divisions. Add comment headers before major analytical components:

```stata
********************************************************************************
* SECTION 1: LOAD AND PREPARE DATA
********************************************************************************

use "input/household_consumption.dta", clear
merge 1:1 hhid using "input/household_demographics.dta"

********************************************************************************
* SECTION 2: DEFINE POVERTY LINE
********************************************************************************

summarize consumption_pc [pw=weight], detail
gen poor = (consumption_pc < poverty_line)

********************************************************************************
* SECTION 3: CALCULATE POVERTY RATES BY REGION
********************************************************************************

tabulate region poor [pw=weight], row
```

These headers appear in the log file, making it easy to navigate to specific sections. A colleague reviewing your log can quickly locate the regional poverty calculations without reading through data preparation commands.

### Preserve log files with final results

When finalizing an analysis for publication, presentation, or policy briefing, archive the corresponding log file alongside your do-file and data. Three months after submitting a poverty analysis to the Ministry of Finance, questions arise about specific statistics. With archived logs, you locate the exact analysis session that produced those numbers.

**Recommended archiving strategy**:

Create a `final/` folder within your project directory. When analysis is complete, copy the final do-file, log file, and a README to this folder:

```
Tanzania_Poverty_Analysis/
├── input/
├── code/
├── output/
├── log/
│   ├── poverty_2024-12-15.log
│   ├── poverty_2024-12-18.log
│   └── poverty_2024-12-20.log  ← Final version
└── final/
    ├── poverty_analysis_FINAL.do
    ├── poverty_analysis_FINAL.log
    └── README.txt
```

The README documents which data files were used, any assumptions made, and contact information. This package provides complete documentation for replication.

### Review logs for quality assurance

Before finalizing an analysis, review the log file systematically. This quality assurance step catches errors that might be missed when focusing on individual commands in the Results window.

**What to check**:

1. **No error messages**: Red error messages in the log indicate commands that failed. Even if you corrected the error and re-ran the command successfully, the failed attempt remains in the log. Clean logs should contain only successful executions.

2. **Expected observations**: When subsetting data with `if` conditions, verify that the number of observations matches expectations. Analyzing poverty among rural households when you expected 12,000 rural observations but the log shows only 850 suggests a data problem or coding error.

3. **Reasonable values**: Review summary statistics output. If household consumption shows a mean of 8,500,000, is that in local currency units? Foreign currency? An error in variable construction? The log preserves all output for systematic review.

4. **Complete sections**: Verify that all planned analytical components appear in the log. If your analysis plan includes regional breakdowns but the log shows only national statistics, you've missed a component.

This review process is particularly important for high-stakes policy analysis where errors have consequences. Nigeria's National Bureau of Statistics reviewing poverty estimates for budget allocation, or Ethiopia's Policy Studies Institute preparing briefing materials for Parliament, cannot afford errors. Log review provides a final verification step.

:::{admonition} Example: Log file excerpt
A well-structured log file from a Tanzania poverty analysis might include:

```
  name:  <unnamed>
       log:  /Users/researcher/Tanzania_HBS_2019/log/poverty_analysis_2024-12-20.log
  log type:  text
 opened on:  20 Dec 2024, 14:23:15

. /*==============================================================================
> Analysis: Poverty rates by region for Tanzania HBS 2019/2020
> Purpose:  Calculate poverty headcount and gap for policy brief
> Author:   Research Team, National Bureau of Statistics
> Date:     December 20, 2024
> Data:     HBS 2019/2020 household consumption module
> ==============================================================================*/

.
. * LOAD DATA
. use "input/household_consumption.dta", clear

.
. * SUMMARY STATISTICS
. summarize consumption_pc [pw=weight]

    Variable |        Obs        Mean    Std. dev.       Min        Max
-------------+---------------------------------------------------------
consumption_pc |     12,459    156,432.2    98,765.3    12,450    892,300

.
. * DEFINE POVERTY
. gen poor = (consumption_pc < 49,320)

.
. * POVERTY RATE BY REGION
. tabulate region poor [pw=weight], row

           |         poor
    region |         0          1 |     Total
-----------+----------------------+----------
  Dar es S |     78.23      21.77 |    100.00
    Arusha |     65.89      34.11 |    100.00
   Mwanza  |     58.12      41.88 |    100.00
     Mbeya |     61.33      38.67 |    100.00
-----------+----------------------+----------
     Total |     64.45      35.55 |    100.00

. log close
      name:  <unnamed>
       log:  /Users/researcher/Tanzania_HBS_2019/log/poverty_analysis_2024-12-20.log
  log type:  text
 closed on:  20 Dec 2024, 14:28:42
```

Notice how the log captures: (1) when the log opened and closed, (2) the file path, (3) the metadata comments from the do-file, (4) each command executed, (5) the complete output for each command, including the poverty tabulation showing that 35.55% of Tanzania's population fell below the poverty line in this analysis.
:::

### Version control for logs

Like do-files and datasets, log files benefit from systematic versioning. If you revise an analysis after feedback from policy stakeholders, create new log files rather than overwriting previous versions:

```
log/poverty_analysis_2024-12-20_initial.log
log/poverty_analysis_2024-12-22_revised.log
log/poverty_analysis_2024-12-28_final.log
```

This maintains a complete audit trail showing how the analysis evolved. If questions arise about why estimates changed between versions, you can compare logs to identify exactly what changed and why.

### Share logs with do-files

When collaborating with colleagues or submitting work for review, always provide both do-files and log files. The do-file shows your code; the log file proves the code ran successfully and shows what it produced.

For a research project analyzing Ghana's LSMS data, you might share:

```
Ghana_LSMS_Analysis.zip
├── Ghana_education_analysis.do
├── Ghana_education_analysis.log
├── README.txt
└── data/
    └── household_survey_2017.dta
```

A collaborator can:
1. Read your do-file to understand your approach
2. Review your log to see the results you obtained
3. Run your do-file with the provided data to verify they obtain identical results
4. Compare their log to your log to confirm perfect replication

This comprehensive documentation is the gold standard for reproducible policy research.

:::{admonition} Try it yourself 
:class: tip

**Exercise 7.1**: Create your first logged analysis

Using an LSMS dataset, create a simple logged analysis:

1. Create a new do-file with proper header (metadata, author, date, purpose)
2. Add setup commands (`clear all`, `set more off`, `capture log close`)
3. Set working directory to your project folder
4. Start a log file with a descriptive name including today's date
5. Load an LSMS dataset
6. Run basic exploratory commands (`describe`, `summarize`, `tabulate`)
7. Close the log
8. Open the log file in a text editor and review its contents

**Reflection questions**:
- Does the log contain all the information someone would need to understand what you did?
- If you ran this analysis again six months from now, would the log file help you remember your approach?
- What information is missing that would be useful to include?
:::

:::{admonition} Try it yourself 
:class: tip

**Exercise 7.2**: Practice log management

Extend your practice with log pausing and resuming:

1. Start a new do-file with logging
2. Run several commands with logging active
3. Pause the log with `log off`
4. Run some exploratory commands (these won't appear in the log)
5. Resume the log with `log on`
6. Run additional commands
7. Close the log
8. Review the log file -- verify that commands run while logging was paused do not appear

**Purpose**: This exercise demonstrates how to control what gets logged, useful when you need to explore data interactively without cluttering your documentation.
:::

