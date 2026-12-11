# Getting oriented: first steps with data

Imagine you've just received an LSMS dataset for Malawi -- 12'000 households, 80 variables across multiple files, and a 200-page technical document. Your supervisor needs a preliminary analysis by the end of the week to inform a policy brief on rural poverty. Where do you start?

The answer is systematic data exploration. Before calculating a single statistic, before creating any visualization, you need to understand what you're working with. This section introduces the professional workflow that separates effective analysts from those who rush into analysis and later discover critical errors.

## The data explorer's workflow

**The cardinal rule**: Never rush to analysis. Understand your data first.

This principle may seem obvious, but it's violated constantly. Students and early-career analysts often jump straight to running regressions or creating visualizations, only to discover later that they've been analyzing the wrong variables, missing crucial patterns in their data, or basing conclusions on coding errors they never detected. Professional data analysis requires patience and discipline at the start.

A systematic workflow for encountering any new dataset consists of seven essential steps:

1. **Load and verify data** -- Confirm the data file opens correctly and contains what you expect
2. **Count observations** -- Know immediately how many units you're analyzing
3. **List variables** -- See what information is available
4. **Examine key variables in detail** -- Understand the variables most relevant to your analysis
5. **Visual spot-check** -- Look at actual data values to catch obvious problems
6. **Initial statistical summaries** -- Get a sense of distributions and typical values
7. **Identify issues for investigation** -- Flag problems that need resolution before analysis

This workflow operationalizes the data quality framework introduced in chapter B.1 {cite:p}`worldbank2021lsmsguide`. In that chapter, we learned conceptually about data quality dimensions -- accuracy, completeness, consistency, and timeliness. Now we learn how STATA commands reveal whether our data meets these standards.

The workflow is *iterative* rather than strictly linear. As you examine variables, you'll often need to go back and load different files, check additional variables, or investigate patterns you didn't expect. But the basic sequence -- orient before analyzing -- should guide every encounter with data.

:::{admonition} Professional habit
:class: tip

Create a template do-file for data exploration that includes all seven steps as section headers with blank commands beneath each. Every time you receive new data, open this template, save it with a descriptive name (e.g., `malawi_lsms_2020_initial_exploration.do`), and fill in the commands. This ensures you never skip critical steps.
:::

## Loading data

Every STATA session begins with loading data into memory. STATA holds only one dataset in memory at a time, so loading new data replaces whatever was there before. This design encourages careful workflow: save your work before loading new data.

The basic command to load STATA-format data is:

```stata
use filename.dta, clear
```

Let's examine each component. The command `use` tells STATA to load a data file. The filename must include the `.dta` extension, which indicates STATA's native data format. The `clear` option tells STATA to replace any data currently in memory -- without this option, STATA will refuse to load new data if you already have data loaded (a safety feature to prevent accidental data loss).

Before loading data, you need to tell STATA where to find the file. You have two options: provide the full path to the file, or set your working directory and use relative paths.

**Option 1: Full file path** (works on Windows)
```stata
use "C:/Users/PolicyAnalyst/Data/LSMS_Malawi/household.dta", clear
```

**Option 1: Full file path** (works on Mac/Linux)
```stata
use "/Users/PolicyAnalyst/Data/LSMS_Malawi/household.dta", clear
```

**Option 2: Set working directory, then use relative path**
```stata
* For Windows:
cd "C:/Users/PolicyAnalyst/Data/LSMS_Malawi"

* For Mac/Linux:
cd "/Users/PolicyAnalyst/Data/LSMS_Malawi"

* Then load data (works the same on all platforms):
use household.dta, clear
```

The second approach is generally preferred for do-files because it's cleaner and easier to share with colleagues -- they only need to change the working directory line, not every single data file reference. Notice that file paths in STATA always use forward slashes `/`, even on Windows (though Windows also accepts backward slashes `\`). Using forward slashes makes your code work across operating systems.

Notice also that paths containing spaces must be enclosed in quotation marks. `cd "C:/My Documents/Policy Data"` works correctly, while `cd C:/My Documents/Policy Data` will produce an error because STATA interprets each word separated by a space as a different command argument.

**Where is your working directory currently?** If you're unsure, type:

```stata
pwd
```

This stands for "print working directory" and displays your current location. STATA will look for files in this directory unless you provide a full path.

### Common errors when loading data

**Error: "file not found"**
Most common cause: you're not in the directory where the file is located. Check your working directory with `pwd`, verify the file actually exists in that location, and check that you've spelled the filename correctly (STATA is case-sensitive on Mac/Linux).

**Error: "no; data in memory would be lost"**
Cause: you already have data loaded and didn't include the `clear` option. Either add `, clear` to your `use` command, or type `clear` on its own first to explicitly clear memory before loading new data.

**Error: "file ... not STATA format"**
Cause: you're trying to load a file that isn't in `.dta` format. If you have CSV, Excel, or other formats, you need different import commands (covered in chapter B.2). LSMS data downloaded from the World Bank is typically provided in STATA format, but occasionally you'll encounter other formats that require conversion.

Let's load a household-level file from the Malawi LSMS survey:

```stata
* Set working directory
cd "/Users/PolicyAnalyst/LSMS_Malawi"

* Load household data file
use ihs5_household.dta, clear
```

:::{container} placeholder
**Screenshot** showing STATA Results window after successful data load.
:::

When data loads successfully, STATA displays minimal output -- usually just the dataset label if one exists. No news is good news. If you see an error message, the data didn't load and you need to resolve the issue before proceeding.

## Counting observations

Immediately after loading data, ask: *How many observations do I have?*

The command is simple:

```stata
count
```

STATA responds with a single number -- the total number of observations (rows) in your dataset.

```stata
count
```
Output:
```
12,672
```

Why does this matter? Several reasons:

**Sample size determines statistical power**. With 12'672 households, we can detect smaller effects and have more confidence in our estimates than with 100 households. This connects to inference concepts in chapters B.5 and B.6 -- larger samples generally produce more precise estimates.

**Unexpected counts signal problems**. If you're loading what should be Malawi's national household survey and you see 47 observations, something went wrong. Perhaps you loaded the wrong file, or applied a filter that dramatically reduced your sample. An implausible count is often your first warning that you're not working with the data you think you're working with.

**This is the first number you need to know**. Every statistical summary you subsequently produce will reference this number. When you see "mean household size: 4.8" later, you need to know that's the mean across 12'672 households, not 100 or 100'000.

### Conditional counting

The `count` command becomes more powerful when combined with conditions. Want to know how many rural households you have?

```stata
count if rural == 1
```
Output:
```
10,429
```

This tells us that 10'429 of our 12'672 households (82%) are classified as rural -- immediately revealing that Malawi's LSMS sample reflects a predominantly rural country, which matches what we know about Malawi's population distribution.

We'll explore conditional commands in detail in section 6. For now, just note that nearly every STATA command can be restricted to a subset of observations using `if` conditions.

:::{admonition} Quick check
:class: tip

After loading any new dataset, immediately type `count` and verify the number matches your expectations. If the technical documentation says the survey covered 12'000 households but you see 45'000 observations, you've likely loaded an individual-level file instead of a household-level file. Catching this immediately saves hours of confusion later.
:::

## Understanding data structure

The next essential command reveals what variables exist in your dataset and how they're structured:

```stata
describe
```

This produces a compact summary showing:
- Number of observations and variables
- Variable names
- Storage types (numeric vs. string)
- Variable labels (descriptive text explaining what each variable measures)
- Value labels (for categorical variables, the meanings of numeric codes)

Let's look at example output:

```stata
describe
```

Output:
```
Contains data from ihs5_household.dta
  obs:        12,672                          IHS5 Household Data
 vars:            83                          15 Jan 2021 14:32

variable name   storage type    display format      value label      variable label
---------------------------------------------------------------------------------------------------
hhid            str14           %14s                                 Household ID
region          byte            %8.0g               region_lbl       Geographic region
                                                                     1. Northern
                                                                     2. Central
                                                                     3. Southern
district        byte            %23.0g              district_lbl     District
urban           byte            %8.0g               urban_lbl        Urban/rural location
                                                                     0. Rural
                                                                     1. Urban
hhsize          byte            %8.0g                                Household size
pcexp           float           %9.0g                                Per capita consumption (MK)
poor            byte            %8.0g               poor_lbl         Poverty status
                                                                     0. Non-poor
                                                                     1. Poor
educ_head       byte            %19.0g              educ_lbl         Education of household head
age_head        byte            %8.0g                                Age of household head
---------------------------------------------------------------------------------------------------
Sorted by: hhid
```

This output contains essential information that shapes all subsequent analysis. Let's learn to read it systematically.

### Reading the header

The header tells us this dataset contains 12'672 observations and 83 variables, confirming our earlier count. The dataset has a descriptive label ("IHS5 Household Data") and was last saved on 15 January 2021. This date information can be useful for tracking data versions when working with updated or revised datasets.

### Reading variable information

Each variable occupies one row. From left to right:

**Variable name** -- the name you'll type in STATA commands. Variable names must be concise (maximum 32 characters) and contain no spaces. LSMS datasets often use abbreviations: `hhid` for household identifier, `pcexp` for per capita expenditure, `educ_head` for education of household head. These names are case-sensitive on some systems.

**Storage type** -- how STATA stores the variable internally. Common types include:
- `byte`, `int`, `long`: different sizes of integers (whole numbers). `byte` stores -127 to 100, suitable for categorical variables with few categories.
- `float`, `double`: decimal numbers with different precision levels
- `str#`: text strings, where # indicates maximum characters (e.g., `str14` can hold 14 characters)

For most analysis, storage type doesn't matter -- STATA handles it automatically. The key distinction is **numeric** (byte, int, long, float, double) versus **string** (str#). You can only perform mathematical operations on numeric variables.

**Display format** -- how STATA shows the variable in output. Usually ignore this column.

**Value label** -- the name of a value label attached to this variable. Value labels translate numeric codes into meaningful text. When you see `region_lbl`, it tells you that numeric codes in the `region` variable (1, 2, 3) have associated labels (Northern, Central, Southern) that make output readable.

**Variable label** -- descriptive text explaining what the variable measures. Good datasets have informative variable labels. Compare `pcexp` (cryptic variable name) with "Per capita consumption (MK)" (clear variable label). Without the label, you wouldn't know what `pcexp` measures or that it's in Malawian Kwacha (MK).

### Understanding variable types from describe output

The `describe` output helps you classify variables by type (recall chapter B.1, section 3):

**Household identifier** (`hhid`): String type (`str14`), no variable label needed -- it's just an ID. Not for analysis; used for merging datasets and tracking observations.

**Categorical variables** (`region`, `district`, `urban`, `poor`): Numeric storage (byte), but have value labels showing category meanings. `region` has three categories (Northern, Central, Southern), `urban` is binary (0 = Rural, 1 = Urban). These variables represent groups, not quantities. You can tabulate them but shouldn't calculate means (what would "average region" mean?).

**Continuous variables** (`pcexp`, `hhsize`, `age_head`): Numeric storage (float or byte), represent quantities where arithmetic operations make sense. You can calculate means, standard deviations, and other statistics. Note that `hhsize` uses byte storage even though it's conceptually continuous -- this is fine as long as household sizes fit within the range a byte can hold.

**Ordinal variable** (`educ_head`): Has value labels suggesting ordered categories (likely: none, primary, secondary, tertiary), but stored as numeric. Somewhere between categorical and continuous -- the ordering matters, but the distances between categories may not be equal.

This classification -- identifying which variables are categorical, ordinal, or continuous -- determines which STATA commands you'll use to summarize them. We'll explore this in sections 3 and 4.

### When describe reveals problems

The `describe` command often exposes data issues:

**Missing variable labels**: If most variables show no variable label, you're working with poorly documented data. You'll need to consult the codebook or questionnaire extensively to understand what variables measure.

**Unexpected storage types**: If what should be a numeric variable appears as string (`str#`), you'll need to convert it before analysis (covered in chapter B.2). This often happens when datasets include non-numeric codes like "N/A" for missing values.

**Far too many variables**: If you see 500+ variables and your analysis needs only 10, consider creating a smaller working dataset with just the variables you need (using `keep` command, covered in B.2). Working with leaner datasets is faster and less confusing.

:::{admonition} Practice exercise 1.1
:class: note

Load the LSMS household dataset for your country of study. Run `describe` and answer these questions:

1. How many observations and variables does the dataset contain?
2. Identify three categorical variables -- what are their names and value labels?
3. Identify three continuous variables -- what do they measure?
4. Find the household identifier variable -- is it numeric or string?
5. What proportion of variables have descriptive variable labels?

Write your answers in a comment block in your do-file. This practice builds the habit of systematically examining new data before analysis.
:::

## Visual data inspection

After understanding the dataset structure, take a quick visual look at the actual data values. STATA provides two commands for this:

```stata
browse
```

This opens an interactive data browser window displaying your data in spreadsheet format. You can scroll through rows and columns, sort by clicking column headers, and search for specific values. The data browser is read-only by default -- you can't accidentally change values while exploring, which makes it safe for examination.

:::{container} placeholder
**Screenshot** showing STATA data browser showing first 10 rows of household data.
:::

The browser is useful for several purposes:

**Verify variable content matches expectations**. The `region` variable should show values like "Northern", "Central", "Southern" if value labels are working properly. If you see "1", "2", "3" instead, value labels may not be attached correctly.

**Check for obvious data entry errors**. Scrolling through age values, if you see "999" or "127" repeatedly, these likely represent missing data coded numerically rather than as proper missing values (`.` in STATA). Or if household size shows values like "45" when most are between 2 and 8, investigate whether this is real or an error.

**Understand missing data patterns visually**. If every fifth household has missing consumption data, you might spot a pattern that systematic statistical checks would also reveal but which becomes immediately obvious visually.

**Verify data types**. Text appearing in a column confirms it's stored as string; numbers confirm numeric storage. If a column shows "1.0e+06" instead of "1000000", you're seeing scientific notation for very large numbers.

### Browse vs. list

An alternative to `browse` is `list`, which prints data values to the Results window rather than opening a separate browser:

```stata
list hhid region urban pcexp in 1/10
```

Output:
```
     +--------------------------------------------------+
     |     hhid        region   urban           pcexp |
     |--------------------------------------------------|
  1. | 10100101      Northern   Rural   287654.31250  |
  2. | 10100102      Northern   Rural   423891.75000  |
  3. | 10100103      Northern   Urban   682341.50000  |
  4. | 10100201      Northern   Rural   198234.37500  |
  5. | 10100202      Northern   Rural   345678.12500  |
     |--------------------------------------------------|
  6. | 10100301      Northern   Rural   412987.25000  |
  7. | 10200101       Central   Rural   298765.50000  |
  8. | 10200102       Central   Urban   789234.62500  |
  9. | 10200201       Central   Rural   334521.87500  |
 10. | 10200301       Central   Rural   445678.31250  |
     +--------------------------------------------------+
```

The syntax `list variables in 1/10` means "show me variables for observations 1 through 10". Without the `in 1/10` restriction, STATA would print all 12'672 rows, which would be overwhelming and unhelpful.

**When to use browse vs. list**:
- Use `browse` for interactive exploration -- you can scroll freely, sort, search
- Use `list` for documentation -- the output appears in your log file (section 7), creating a permanent record of what you examined
- Use `list` for examining specific cases -- e.g., `list hhid pcexp if pcexp > 5000000` shows only households with extremely high consumption

### Selective browsing

You can restrict `browse` to specific variables:

```stata
browse hhid region urban hhsize pcexp poor
```

This opens the browser showing only the six specified variables instead of all 83. When working with datasets containing hundreds of variables, selective browsing prevents visual overwhelm and helps you focus on variables relevant to your analysis.

You can also browse subsets of observations:

```stata
browse if urban == 1
```

This shows only urban households. Or:

```stata
browse in 1/100
```

This shows only the first 100 observations -- useful for large datasets where browsing millions of rows would be slow.

### Visual inspection limitations

Important caution: *do not rely solely on visual inspection*. The human eye cannot detect systematic patterns in thousands of rows of data. Visual browsing catches obvious problems -- clearly wrong values, unexpected missingness, storage type issues -- but cannot replace statistical summaries.

You cannot visually determine:
- The mean or median of a variable across 12'000 observations
- Whether outliers are scattered randomly or concentrated in certain subgroups
- Whether missing data is distributed evenly or systematically related to other variables
- The full range of values when you can only see a few hundred rows on screen

Think of browsing as a spot-check, not a comprehensive examination. After browsing, you proceed to systematic statistical exploration using commands covered in subsequent sections.

:::{admonition} Practice exercise 1.2
:class: note

Using the LSMS dataset you loaded earlier:

1. Open the data browser and scroll through the first 50 observations. Do the values look reasonable? Do you see any obvious errors or unexpected patterns?

2. Use `list` to display household ID, region, and per capita expenditure for the first 20 observations. In your do-file, write a comment describing what you observe.

3. Browse only households in urban areas (`browse if urban == 1`). Approximately what proportion of your sample is urban? (You'll verify this statistically in section 4.)

4. List observations where household size is greater than 12 (`list hhid hhsize if hhsize > 12`). How many such households exist? Do these values seem plausible or might they be errors?

Document your findings as comments in your do-file.
:::

## Summary: before analyzing, understand

This section introduced the critical first steps that precede all data analysis: loading data correctly, counting observations, understanding dataset structure, and visually inspecting data values. These steps take perhaps five minutes but prevent hours of downstream confusion and errors.

**Key commands introduced**:
- `use filename.dta, clear` -- load STATA data file
- `cd "path"` -- set working directory
- `pwd` -- display current working directory
- `count` -- count total observations
- `count if condition` -- count observations meeting a condition
- `describe` -- show dataset structure and variable properties
- `browse` -- open interactive data browser
- `list variables in #/#` -- print specific observations to Results window

**Workflow established**:
1. Set working directory or use full file paths
2. Load data with `use`
3. Verify load succeeded and count observations
4. Examine structure with `describe`
5. Visually inspect with `browse` or `list`
6. Document initial findings in do-file comments

This workflow becomes automatic with practice. Every time you encounter new data -- whether from LSMS, another survey, administrative records, or experimental data -- begin with these steps before proceeding to statistical summaries or analysis.

In section 2, we build on this foundation by learning to examine individual variables in comprehensive detail using the `codebook` command -- STATA's most powerful tool for understanding what your data actually contains.

