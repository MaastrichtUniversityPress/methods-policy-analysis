# The data cleaning workflow

In the chapter opening, we met Sarah, a policy analyst confronted with a messy dataset full of cryptic variable names, inconsistent coding, and formatting problems. Sarah's situation is not unusual -- it is the norm. Most data arrives in forms that are far from ready for analysis, and transforming that raw data into a usable format is both time-consuming and essential.

This section introduces the systematic workflow that will help you approach any dataset with confidence, no matter how messy it appears at first glance.

## Why data cleaning matters

Research on data science workflows reveals a striking pattern: data scientists spend between 60% and 80% of their time on data preparation and cleaning rather than on analysis itself {cite:p}`crowdflower2016data,rahm2000data`. For those new to quantitative research, this statistic often comes as a surprise. Shouldn't analysis be the main task?

The reality is that data cleaning **is** analysis. It is where you come to understand your data intimately, where you discover its limitations, and where you ensure that the conclusions you draw later rest on solid foundations. Without systematic data preparation, even the most sophisticated analytical techniques will produce unreliable results.

### Why data quality problems arise

Data rarely arrives ready to use for several reasons:

**Collection and entry errors**: Surveys may be administered inconsistently, field workers may interpret questions differently, or respondents may misunderstand what is being asked. Data entry introduces additional errors through typos, transposed digits, or misclassified categories.

**Format inconsistencies**: When data comes from multiple sources -- regional offices, different time periods, or various collection instruments -- each source may use different coding schemes, variable names, or value formats. A household income variable might be recorded in local currency in one dataset and US dollars in another, or age might appear as "25" in one file and "25 years" in another.

**Undocumented decisions**: Original data collectors may have made coding choices that seem logical to them but are opaque to you. Missing values might be coded as "99", "-999", or left blank. Gender might be coded as "1" and "2", but without documentation, you cannot know which number represents which category.

**Technical import issues**: When data moves from spreadsheets, databases, or other formats into STATA, technical problems often emerge. Numbers stored as text, dates in unfamiliar formats, or decimal commas instead of decimal points can all prevent proper analysis.

### The consequences of poor data quality

The stakes are high in policy research. Consider a ministry of health analyzing hospital admission rates to allocate resources across regions. If the data contains systematic errors -- such as one region recording only serious cases while another records all admissions -- the resulting policy will misallocate resources, potentially with life-or-death consequences.

Or imagine an education ministry using student test scores to evaluate teacher performance. If the dataset contains duplicate records for some students, records from different years mixed together, or incorrectly merged student and school information, teachers may be unfairly penalized or rewarded based on flawed data.

Bad data leads to wrong analysis. Wrong analysis leads to misguided policy. The chain of consequences makes data quality not merely a technical concern but an ethical one.

### What data cleaning is not

Before proceeding, we should clarify several misconceptions:

**Data cleaning is not cheating**: Some researchers worry that modifying data somehow compromises its integrity. This concern confuses data cleaning with data manipulation. Cleaning corrects errors and standardizes formats; it does not change substantive values to produce desired results.

**Data cleaning is not optional for small datasets**: The size of a dataset does not determine whether cleaning is necessary. A dataset with 100 observations can be just as messy as one with 100'000 observations, and systematic errors affect small and large datasets equally.

**Data cleaning is not a detour from "real" analysis**: It is a fundamental part of research methodology. The choices you make during data preparation -- how to handle missing values, how to categorize continuous variables, which observations to exclude -- directly affect your findings.

### What data cleaning is

Data cleaning is an **essential professional skill** that distinguishes rigorous research from amateur work. International organizations, government ministries, and research institutions all require documented, systematic data preparation.

Data cleaning is **quality control** that enables valid inference. Just as a laboratory scientist must ensure equipment is calibrated and samples are pure, a policy analyst must ensure data is accurate and consistently formatted before drawing conclusions.

Data cleaning is an **ethical responsibility**. Transparency requires documenting every modification to your data. Anyone reviewing your work should be able to understand exactly what you changed and why. This documentation protects both you and your audience from the consequences of hidden errors or questionable decisions.

## The systematic workflow

Approaching data cleaning without a plan often leads to confusion, forgotten steps, and time wasted backtracking. A systematic workflow ensures you address each aspect of data quality in logical order, checking your work at each stage.

:::{figure} /_static/figures/B.04.01.1.png
---
align: center
---
:::

### The ten-step workflow

The following workflow organizes the data cleaning process from initial import through final verification. While presented as a linear sequence, real data cleaning is often iterative -- you may need to cycle back to earlier steps as you discover new issues.

**Step 1: Import**
Load your data into STATA from its original format (Excel, CSV, or other formats). At this stage, you are simply bringing the data into your working environment.

**Step 2: First inspection**
Take a quick look at the overall structure using commands like `browse`, `describe`, and `count`. You are not yet examining details, just getting oriented: How many observations? How many variables? What types of variables? Do variable names make sense?

**Step 3: Rename and label**
Make your data self-documenting by giving variables clear, consistent names and descriptive labels. If your dataset has variables called "q3_4b_rev_final_2", now is the time to rename them to something you can understand and type easily.

**Step 4: Type check and fix**
Verify that each variable has the correct type -- numeric variables should be stored as numbers, not text. This step often reveals import problems, such as numbers stored as strings because of formatting issues in the original file.

**Step 5: Deep inspection**
Examine each variable carefully using `codebook` and other diagnostic tools. Look for impossible values (ages of 250, negative counts), unexpected patterns, and inconsistent coding. This step helps you understand what the data actually contains, not what you assume it contains.

**Step 6: Create variables**
Generate new variables needed for analysis through transformations, calculations, or combinations of existing variables. You might create age categories from continuous age, calculate per capita income from household income and size, or construct indices from multiple items.

**Step 7: Recode**
Convert variables into forms suitable for analysis by creating categorical groupings from continuous variables, simplifying complex categories, or creating binary indicators from multi-category variables.

**Step 8: Handle missing values**
Identify where data is missing, understand why it is missing, and decide how to address missingness. This might involve recoding placeholder values (like "99" or "-999") to proper missing codes, documenting patterns of missingness, or making principled decisions about whether to exclude incomplete observations.

**Step 9: Combine data**
If your analysis requires information from multiple datasets, merge or append them as needed. This step requires careful attention to unique identifiers and verification that observations matched correctly.

**Step 10: Final verification**
Before proceeding to analysis, conduct a comprehensive check of your cleaned dataset. Run summary statistics, examine cross-tabulations, and verify that all transformations worked as intended. This final check often catches errors that slipped through earlier stages.

**Step 11: Save and document**
Preserve your cleaned data with a new filename (never overwrite the original), and ensure your do-file contains clear comments explaining every decision. Future readers -- including future you -- must be able to understand and replicate your work.

### The key principle: verify at each step

Notice that this workflow emphasizes checking and verification throughout the process. After you rename variables, you verify the changes worked. After you recode values, you examine the results. After you merge datasets, you check that observations matched properly.

Never assume a command worked as you intended. STATA will execute commands exactly as you write them, which is not always what you meant. The only way to catch errors is to check systematically after every transformation.

## Core principles

Beyond the specific steps in the workflow, four core principles should guide all your data preparation work.

### Never modify original data

Your raw data file should remain completely untouched. When you load data into STATA, immediately save the cleaned version with a new filename that makes the relationship clear (for example, "education_raw.dta" becomes "education_cleaned.dta").

This principle serves several purposes. First, if something goes wrong during cleaning -- you accidentally delete the wrong observations or make an irreversible mistake -- you can always reload the original data and start over. Second, reviewers of your work may want to verify your cleaning decisions by comparing raw and cleaned data. Third, you may later decide to make different cleaning choices and need to return to the starting point.

Think of your raw data as a primary source document. Historians do not write in the margins of original manuscripts; they take notes and create transcripts. Treat your data with the same respect.

### Document everything

Every decision you make during data cleaning must be recorded in your do-file with clear comments explaining not just what you did, but why.

Consider two approaches to documenting a decision to exclude observations:

**Insufficient documentation**:
```stata
drop if age > 100
```

**Proper documentation**:
```stata
// Remove three observations with age > 100
// These appear to be data entry errors (ages of 125, 150, 237)
// Manual inspection suggests typos (25 entered as 125, etc.)
// Decision: Exclude these three cases from analysis
// Sensitivity check: Results unchanged whether excluded or set to missing
drop if age > 100
```

The second version explains the problem, the investigation you conducted, your reasoning, and how you verified the decision was appropriate. Anyone reading your do-file -- including you in six months -- will understand exactly what happened and why.

Comments should focus on explaining your reasoning, not simply restating what the code does. "Drop if age greater than 100" adds no information beyond what the command itself says. "These three observations appear to be data entry errors based on patterns suggesting transposed digits" explains your thinking.

### Check your work

After every transformation, verify that the command produced the intended result. This verification typically uses commands like `browse`, `tabulate`, `summarize`, or `codebook` to examine what actually changed.

For example, after recoding age into categories:
```stata
recode age (0/17=1 "0-17") (18/64=2 "18-64") (65/max=3 "65+"), gen(age_cat)

// Check the recode worked correctly
tabulate age_cat age, missing
// Verify: All ages 0-17 coded as 1? Ages 18-64 coded as 2? 65+ coded as 3?
// Verify: Any unexpected missing values?
```

The cross-tabulation shows exactly how each original value mapped to the new categories, allowing you to catch errors like overlapping ranges, forgotten values, or incorrect cutpoints.

Checking seems to slow you down initially, but it actually saves time. Finding and fixing errors early is far easier than discovering them after you have completed an analysis and written a report. Worse still is having someone else -- a supervisor, a peer reviewer, or a policymaker -- discover errors you should have caught.

### Work systematically

Follow a consistent workflow rather than jumping around randomly. When you work systematically, you are less likely to forget steps, more likely to catch errors, and more able to explain your process to others.

Systematic work also means completing each step before moving forward. Do not try to fix variable types, create new variables, and merge datasets all at once. Work through one stage, verify it succeeded, then move to the next.

This disciplined approach may feel restrictive at first, especially when you notice a problem you are tempted to fix immediately. Resist that temptation. Note the issue, finish your current step, then address the problem in the appropriate place in your workflow.

