# Best practices and workflow

Learning individual STATA commands is important, but understanding how to combine them into a coherent, professional workflow is what transforms you from a beginner into a competent analyst. This section brings together everything you have learned in this chapter -- do-files, working directories, data management, logging, and command syntax -- to demonstrate how professional policy analysts structure their work for reproducibility, clarity, and collaboration.

A well-designed workflow serves multiple purposes. It ensures that your analysis can be reproduced by others, which is essential for scientific credibility and peer review {cite:p}`christensen2019transparent`. It creates a clear record of your analytical decisions, which supports accountability when your work informs policy recommendations. It facilitates collaboration with colleagues and stakeholders who need to understand, verify, or build upon your analysis. And perhaps most practically, it helps your future self reconstruct what you did and why when you return to a project weeks or months later.

The workflow practices presented here reflect standards used by international organizations conducting policy research {cite:p}`worldbank2018rstandardsreproducible, who2019datamanagement`. While organizational requirements vary in specifics, the core principles -- documentation, organization, reproducibility -- remain constant across contexts.

## A complete workflow example

The best way to understand workflow is to see it in action. This section walks through a complete analysis session from start to finish, demonstrating how the individual skills you have learned integrate into professional practice. The example analyzes household survey data to examine the relationship between household income and children's school enrollment -- a common policy question in education planning.

The scenario: You are a policy analyst working with Tanzania's Ministry of Education, Science and Technology. The ministry is developing a targeted scholarship program and needs to understand how household economic status relates to school enrollment rates. You have received household survey data collected in 2023 and need to produce initial descriptive statistics to inform program design.

:::{figure} /_static/figures/B.02.09.1.png
---
align: center
---
Workflow stages.
:::

Here is the complete do-file for this analysis session:

```stata
/*==============================================================================
Project:  Tanzania Education Access Analysis
Purpose:  Examine relationship between household income and school enrollment
          to inform scholarship program targeting
Author:   [Your Name]
Date:     March 15, 2025
Data:     Tanzania Household Budget Survey 2023 (hypothetical)
          Source: National Bureau of Statistics
Note:     Preliminary analysis for Ministry of Education planning
==============================================================================*/

********************************************************************************
* SETUP
********************************************************************************

* Clear any data from memory and reset settings
clear all

* Disable pagination of output (prevent manual pausing)
set more off

* Close any open log files to prevent conflicts
capture log close

********************************************************************************
* SET WORKING DIRECTORY
********************************************************************************

* Set working directory to project folder
* Windows users: cd "C:/Users/Name/Tanzania_Education"
* Mac users: cd "/Users/Name/Tanzania_Education"
* Linux users: cd "/home/name/Tanzania_Education"

cd "/Users/analyst/Tanzania_Education"

* Verify working directory is correct
pwd

********************************************************************************
* START LOGGING
********************************************************************************

* Create log file with descriptive name and timestamp
* Saving to dedicated log subfolder for organization
log using "log/education_enrollment_2025-03-15.log", replace

* Display start time for documentation
display "Analysis started: $S_DATE at $S_TIME"

********************************************************************************
* LOAD DATA
********************************************************************************

* Import data from Excel file provided by National Bureau of Statistics
* Data stored in input subfolder to preserve original file
import excel "input/tanzania_household_survey_2023.xlsx", ///
    sheet("Household_Data") firstrow clear

* Quick check: how many households in dataset?
display "Number of households: " _N

********************************************************************************
* INITIAL DATA EXPLORATION
********************************************************************************

* Examine dataset structure
describe

* Check key variables for analysis
summarize monthly_income enrollment_primary enrollment_secondary, detail

* Examine enrollment by region
tabulate region enrollment_primary

* Check for missing data
misstable summarize monthly_income enrollment_primary enrollment_secondary

********************************************************************************
* BASIC ANALYSIS
********************************************************************************

* Calculate enrollment rates by income quartile
* First, create income quartiles
xtile income_quartile = monthly_income, nquantiles(4)

* Label quartiles for clarity
label define quartile_labels 1 "Lowest 25%" 2 "Second 25%" ///
    3 "Third 25%" 4 "Highest 25%"
label values income_quartile quartile_labels

* Cross-tabulate enrollment by income quartile
tabulate income_quartile enrollment_primary, row

* Calculate mean income by enrollment status
bysort enrollment_primary: summarize monthly_income

********************************************************************************
* SAVE WORKING VERSION
********************************************************************************

* Save processed dataset with income quartiles for future analysis
* Using descriptive name with date to track versions
* Saving to output folder to preserve original data file
save "output/tanzania_survey_with_quartiles_2025-03-15.dta", replace

* Confirm successful save
display "Working dataset saved successfully"

********************************************************************************
* SESSION COMPLETION
********************************************************************************

* Display completion time
display "Analysis completed: $S_DATE at $S_TIME"

* Close log file to ensure all output is written to disk
log close

/*==============================================================================
End of analysis session

Next steps:
- Review log file for results
- Share preliminary findings with ministry team
- Develop more detailed multivariate analysis
==============================================================================*/
```

This example demonstrates several professional workflow practices worth highlighting:

**Comprehensive header documentation**: The do-file begins with a header block that identifies the project, purpose, author, date, and data source. This metadata ensures that anyone opening the file -- including you in six months -- immediately understands the context. The header also includes a note about the analysis purpose, connecting it to real policy needs.

**Structured sections with clear markers**: The do-file organizes code into logical sections (Setup, Working Directory, Logging, Data Loading, etc.) separated by visual markers. This structure makes the code easy to navigate and understand. Someone can quickly jump to the "Data Exploration" section without reading through setup code.

**Explicit working directory management**: The do-file sets the working directory explicitly and includes commented examples for different operating systems. This makes the code more portable -- a colleague on Windows can easily adapt the path. The `pwd` command verifies that the directory change worked correctly before proceeding.

**Logging from the start**: Logging begins before any data operations, ensuring that the entire session is documented. The log filename includes both a descriptive name and a date stamp. The `replace` option allows rerunning the analysis without manual file deletion. Display statements mark the session start and end times, creating a complete record.

**Preservation of original data**: The original Excel file remains in the `input/` folder, untouched. All modifications happen in memory, and the processed dataset saves to the `output/` folder with a different name. This prevents accidental data corruption and maintains a clean separation between raw and processed data.

**Clear, informative comments**: Comments explain the purpose of operations, not just the syntax. For example, "Create income quartiles" explains what the code accomplishes, while the command itself shows how. Comments also note platform-specific alternatives and explain why certain steps matter.

**Defensive programming**: The `capture log close` command prevents errors if no log file is open. The `clear all` command ensures a clean starting state. These practices make the do-file robust and reliable when run multiple times.

**Documentation of next steps**: The closing comment block notes what should happen next. This helps with project continuity, especially when working in teams or returning to a project after a break.

When you run this do-file, STATA executes each command in sequence, producing output in the Results window and recording everything in the log file. The log file becomes a permanent record of what you did and what results you obtained. If your ministry colleagues question a finding, you can point to specific lines in the log that show exactly how you calculated it. If you need to present results at a meeting, you can extract tables directly from the log. If the National Bureau of Statistics releases corrected data, you can rerun the entire analysis simply by replacing the input file and executing the do-file again.

This workflow exemplifies the reproducibility imperative discussed in section 1.2. Every step is documented, every decision is visible, and every result can be verified. This is not merely good practice; it is essential for credible policy research.

## Reproducibility checklist

Before you share your analysis with colleagues, submit results to supervisors, or present findings to policymakers, verify that your work meets reproducibility standards. International organizations including the World Bank, United Nations agencies, and the World Health Organization have established guidelines for reproducible research {cite:p}`worldbank2018rstandardsreproducible, who2019datamanagement`. While specific requirements vary, the core principles remain consistent.

Use this checklist to ensure your analysis is fully reproducible:

:::{admonition} Reproducibility checklist
:class: tip

**Code completeness**
- [ ] All analytical steps are documented in the do-file (no manual operations)
- [ ] The do-file runs from start to finish without errors
- [ ] The do-file produces the exact results reported in your analysis
- [ ] No steps require manual intervention (clicking, copying, external programs)

**Working directory and file paths**
- [ ] Working directory is set explicitly at the start of the do-file
- [ ] All file paths use relative paths from the working directory
- [ ] File paths work on different operating systems (forward slashes, or commented alternatives)
- [ ] Paths do not reference personal folders (e.g., "My Documents", "Desktop")

**Data integrity**
- [ ] Original data files are preserved unchanged in an `input/` folder
- [ ] All data modifications are coded in the do-file
- [ ] Modified datasets save to `output/` folder with descriptive names
- [ ] Data sources are documented in comments or header

**Documentation**
- [ ] Header includes project name, purpose, author, date, and data source
- [ ] Comments explain analytical decisions and non-obvious operations
- [ ] Variable transformations are documented (why you created income quartiles, recoded categories, etc.)
- [ ] Sections are clearly marked with headers

**Logging**
- [ ] Log file captures all output from analysis
- [ ] Log filename is descriptive (not "log1.log" or "temp.log")
- [ ] Log file closes properly at end of session
- [ ] Log file is included with shared materials

**Verification**
- [ ] Do-file has been tested on a clean STATA session
- [ ] A colleague (or you on a different computer) can run the code successfully
- [ ] Results in the log file match results in your report or presentation
- [ ] Code runs in reasonable time (if very long, note expected duration)

**Collaboration readiness**
- [ ] README file or header explains folder structure
- [ ] Any required packages or commands are documented
- [ ] Data use permissions and restrictions are noted
- [ ] Contact information included for questions

:::

This checklist operationalizes the transparency and accountability principles discussed in Chapter A.5 {cite:p}`ethicschapterref`. When you can check every box, you have created research that others can verify, critique, and build upon -- the hallmark of credible policy analysis.

Organizations often have additional requirements. The World Bank's Development Research Group, for instance, requires that all empirical papers include a "replication package" with code, data (when permissible), and a README file explaining exactly how to reproduce results {cite:p}`worldbank2018rstandardsreproducible`. United Nations agencies increasingly require that analytical work supporting policy recommendations be fully documented and, when possible, made publicly available. Familiarizing yourself with the standards of organizations you work with or aspire to join demonstrates professionalism and prepares you for real-world research contexts.

Even if you are working independently or on academic projects, treating reproducibility as a requirement rather than an aspiration will improve your work. You will catch errors more easily when you can rerun analysis quickly. You will learn more effectively when you can compare different analytical approaches systematically. And you will build a portfolio of work that demonstrates rigorous, transparent research practices to future employers or collaborators.

## Collaboration and sharing

Policy research is rarely solitary work. You collaborate with colleagues, report to supervisors, share findings with stakeholders, and increasingly, make your research publicly available for peer review and replication. Effective collaboration requires not just reproducible code, but thoughtful organization and clear communication about your work.

**What to share**: When sharing STATA analysis with colleagues or stakeholders, include these materials:

*Do-files*: Your complete code files are the foundation of reproducible research. Share the final, working version of your do-file -- the one that runs successfully from start to finish. If your project involved exploratory analysis or dead ends, consider whether sharing preliminary do-files adds value (for learning) or creates confusion (too many similar files). At minimum, share the do-file that produces your reported results.

*Log files*: The log file provides a complete record of your analysis output. This allows colleagues to verify results without running the code themselves, which is valuable when they lack the necessary data permissions or computational environment. Log files also document exactly what output your do-file produced, which can help diagnose issues if someone else gets different results.

*Data*: Share data files only when legally and ethically permissible. Many household surveys, health records, and administrative data include personally identifiable information or are subject to data use agreements that restrict sharing. Chapter A.5 discusses ethical obligations around data privacy and informed consent {cite:p}`ethicschapterref`. When you can share data, include both the original raw data (in the `input/` folder) and any processed datasets needed to run your do-files. When you cannot share data due to confidentiality or licensing restrictions, document where and how authorized users can access the data.

*README file*: A README file (plain text or markdown format) provides essential context for someone approaching your project fresh. Include: (1) a brief description of the project and research question, (2) a list of files and what each contains, (3) instructions for running the analysis (which do-file to run, in what order), (4) software requirements (STATA version, any additional packages), (5) data sources and access information, and (6) your contact information for questions.

*Folder structure*: Maintain the organized folder structure throughout your project. When you share the project folder, colleagues receive a logical, navigable structure rather than a jumble of files. The standard structure -- `input/`, `code/`, `output/`, `log/`, `graphs/` -- is widely recognized in quantitative research and helps collaborators orient themselves quickly.

**Organization for collaboration**: Several practices facilitate smooth collaboration on STATA projects:

Use descriptive, consistent file naming conventions. File names like `enrollment_analysis_final.do`, `enrollment_analysis_FINAL.do`, `enrollment_analysis_final2.do` create confusion. Instead, use date stamps (`enrollment_analysis_2025-03-15.do`) or version numbers (`enrollment_analysis_v3.do`) to track iterations clearly.

Separate do-files by function when projects grow complex. You might have one do-file for data cleaning (`01_clean_data.do`), another for creating analytical variables (`02_create_variables.do`), and a third for generating tables and figures (`03_analysis.do`). Numbering files makes the execution order clear.

Document dependencies explicitly. If your analysis do-file requires running the data cleaning do-file first, state this in comments at the top of both files and in your README.

Use comments liberally, especially when multiple people contribute code. If you modify a section originally written by a colleague, note what you changed and why. If a particular analytical choice reflects team discussion or supervisor direction, document that context.

Communicate about data updates. If the National Bureau of Statistics releases a corrected dataset and you update the `input/` file, inform collaborators so they do not continue working with the old data. Consider including data file date stamps or version numbers in filenames.

**Cross-cultural and cross-organizational collaboration**: International policy research often involves teams spanning countries, languages, and institutional cultures. Some additional considerations apply:

File paths must work across different computing environments. Use forward slashes in paths (which work on Windows, Mac, and Linux) or provide commented alternatives for each platform, as shown in the workflow example.

Variable names and comments in English facilitate international collaboration, even when team members share another language, because English serves as a common professional language in most international organizations. However, label and comment culturally specific concepts clearly -- terms like "informal sector employment" or "household head" may have different operational definitions across contexts.

Time zones matter when collaborating asynchronously. Date and time stamps in log files help teams understand the sequence of work. Consider using ISO date format (2025-03-15) rather than month-day-year or day-month-year formats that vary by region.

Be mindful of file size when sharing via email or limited-bandwidth connections. Large datasets may need alternative sharing methods (institutional repositories, cloud storage) rather than email attachments. Compressed (.zip) folders reduce transfer size.

**Public sharing and replication packages**: Increasingly, journals, funders, and organizations require or encourage making research materials publicly available. Platforms like the World Bank's Microdata Library, Harvard Dataverse, and Open Science Framework provide repositories for replication packages {cite:p}`harvard2023dataverse, cos2023open`. Public sharing advances scientific progress by allowing others to verify findings, learn from methods, and apply techniques to new contexts. When preparing materials for public sharing, be especially careful about data privacy, clearly document data sources and permissions, and test that everything works on a clean installation.

## Version control basics

As you work on a project over days, weeks, or months, your do-files evolve. You try different approaches, make mistakes, receive feedback, and refine your analysis. How do you manage this evolution without losing track of what you did or creating chaos with files named `analysis_final_FINAL_v3_revised.do`?

Professional software developers use formal version control systems like Git and GitHub to track changes, coordinate teamwork, and maintain project history. These tools are powerful and increasingly standard in data science and computational research {cite:p}`bryan2018excuseme, ram2013git`. Learning Git is valuable for career development, particularly if you work in organizations that use it or aspire to positions requiring computational research skills.

However, Git has a learning curve, and this textbook's scope does not extend to teaching version control systems comprehensively. For many policy analysis projects, especially those conducted independently or in small teams, simpler version control approaches provide sufficient organization without additional tools.

**Date-stamped file names**: The most straightforward approach is including dates in filenames: `enrollment_analysis_2025-03-10.do`, `enrollment_analysis_2025-03-15.do`, `enrollment_analysis_2025-03-20.do`. This makes the temporal sequence obvious. You can see at a glance which version is most recent, and you can return to earlier versions if needed. Use ISO date format (year-month-day) because it sorts chronologically when files are listed alphabetically.

Advantages: Simple, requires no special tools, works across all platforms and sharing methods.

Disadvantages: Filenames proliferate (you accumulate many versions), requires discipline to date consistently, does not track what changed between versions.

**Version numbers**: Alternatively, use version numbers: `enrollment_analysis_v1.do`, `enrollment_analysis_v2.do`. Increment the version number each time you make significant changes.

Advantages: Cleaner than dates (fewer files if you save only major milestones), clear progression, simple.

Disadvantages: Does not indicate when changes were made, requires remembering which version has which features, version numbers can become arbitrary.

**Comments documenting changes**: Within your do-file, maintain a change log at the top of the header block:

```stata
/*==============================================================================
Project:  Tanzania Education Access Analysis
Author:   [Your Name]

Change log:
v3 (2025-03-20): Added regional analysis per supervisor feedback
v2 (2025-03-15): Corrected income variable calculation error
v1 (2025-03-10): Initial analysis with basic descriptive statistics
==============================================================================*/
```

This approach preserves a record of major changes within the file itself. Anyone reading the do-file can immediately see how it evolved and why.

**Archive folder for old versions**: Rather than cluttering your main `code/` folder with multiple versions, create a subfolder called `code/archive/` or `code/old_versions/`. Once you are confident a new version works correctly, move the previous version to the archive folder. This keeps your working directory clean while preserving history.

**"Final" version clarity**: When you complete an analysis and present results, clearly designate the final version. You might name it `enrollment_analysis_FINAL_2025-03-25.do`. If you later need to make revisions (for example, after peer review), consider whether this is a revision to the final version (`enrollment_analysis_FINAL_revised_2025-04-10.do`) or a new project phase with a different purpose.

**Backup and redundancy**: Version control also serves as backup protection. Keep your project folder in a location that is backed up regularly -- institutional network drives, cloud storage services (Dropbox, Google Drive, OneDrive), or external hard drives. Lost work is one of the most frustrating and avoidable research setbacks. Backing up files prevents catastrophic loss from computer failure, accidental deletion, or corrupted files.

**When to consider Git**: If you work on projects involving multiple collaborators who edit code simultaneously, if you need to track detailed line-by-line changes, if you work with organizations that use Git, or if you plan to pursue data science or computational research careers, investing time to learn Git pays dividends. Resources like "Happy Git with R" {cite:p}`bryan2018excuseme` (despite the R focus, much content applies to general Git use) and Software Carpentry's Git tutorials {cite:p}`carpentries2023git` provide accessible introductions. Many universities offer workshops on version control for researchers.

For now, the simple approaches described here provide sufficient version management for most policy analysis projects. The key principles -- track changes systematically, preserve history, maintain clarity about which version is current -- matter more than the specific tools you use.

