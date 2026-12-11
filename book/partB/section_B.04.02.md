## Initial data inspection

Before you can clean or transform your data, you need to understand what you're working with. This section introduces a systematic workflow for inspecting data when you first load it into STATA. These initial inspection steps reveal the problems you'll need to fix and help you plan your cleaning strategy.

Think of data inspection like a doctor's initial examination -- you need to identify the symptoms before you can prescribe treatment. In Sarah's case from the chapter opening, her first look at the education dataset immediately revealed several problems: cryptic variable names, string variables that should be numeric, and unlabeled values. Without this inspection, she might have tried to analyze data that would produce meaningless or incorrect results.

### Loading and first look

The first step in any data cleaning workflow is loading your data and taking an initial visual inspection. This helps you get oriented and spot obvious problems before diving into details.

#### Loading data into STATA

To begin working with a dataset, you need to load it into STATA's memory. The basic command is:

```stata
use "filename.dta", clear
```

The `.dta` extension indicates a STATA data file. The `clear` option tells STATA to clear any data currently in memory before loading the new file. This prevents conflicts between datasets.

For Sarah's education data:

```stata
use "raw_education_data.dta", clear
```

After running this command, STATA loads the data and you'll see variable names appear in the Variables window on the right side of the screen.

#### Visual inspection with browse

Once your data is loaded, the `browse` command opens a spreadsheet-like view of your dataset:

```stata
browse
```

This command opens the Data Browser window, where you can visually inspect your data much like you would in a spreadsheet program. The Data Browser shows observations as rows and variables as columns.

:::{container} placeholder
**Screenshot** of STATA Data Browser window showing a dataset with mixed variable types.
:::

What to notice in the browser window? When you browse your data, pay attention to several key indicators:

**Text color signals variable type**: STATA displays string variables in red text and numeric variables in black text. This color coding is critical for identifying type problems. If you see red text in a variable that should contain numbers -- like age or income -- you've found a problem that needs fixing.

In Sarah's education dataset, the age variable appeared in red, immediately signaling that it was stored as text rather than numbers. This meant she couldn't calculate average age or use age in statistical analyses without first converting it.

**Variable names**: Look at the column headers. Are variable names clear and intuitive, or cryptic and hard to understand? Names like `q3_4b_rev_final_2` tell you nothing about what the variable contains. Names like `age` or `income` are self-explanatory.

**Value patterns**: Scan down the columns looking for unexpected patterns. Do you see obvious errors like ages over 120 or negative incomes? Are there inconsistent formats, such as some values showing "Yes" while others show "1" for the same concept?

**Missing data**: Look for blank cells or special codes (like 99 or 999) that might indicate missing values. Large blocks of missing data might indicate problems with how the data was collected or merged.

You can also browse specific variables rather than the entire dataset:

```stata
browse age income gender
```

This shows only the variables you specify, which is useful for large datasets with many variables.

#### Counting observations

A simple but important first check is to count how many observations your dataset contains:

```stata
count
```

STATA responds with the total number of rows in your dataset. For Sarah's education data:

:::{container} placeholder
STATA **count** command output.
:::

This number gives you a baseline. When you later combine datasets or drop observations, you'll want to verify that your count changes as expected. Unexpected changes in the number of observations can indicate errors in your data manipulation.

### Understanding dataset structure

Visual browsing gives you a first impression, but the `describe` command provides systematic information about your dataset's structure.

#### The describe command

The `describe` command shows you the technical details of your dataset:

```stata
describe
```

This command produces output showing every variable in your dataset along with key information about how STATA stores and displays each one.

:::{container} placeholder
STATA **describe** command output.
:::

You can also examine a single variable in detail:

```stata
describe age
```

This shows information only for the specified variable, which is useful when you're investigating a specific problem.

#### Interpreting describe output

The `describe` output contains several columns that tell you important information about each variable:

**Variable names** appear in the first column. These are the names you'll use when writing commands. If you see names that are unclear or inconsistent, you'll want to rename them.

**Storage type** indicates how STATA stores the data internally. The most important distinction is between string and numeric types:
- `str8`, `str15`, `str20`, etc. indicate string variables (text). The number indicates the maximum number of characters.
- `byte`, `int`, `float`, `double` indicate numeric variables with different ranges and precision.

When you see a string storage type for a variable that should contain numbers, you've identified a type conversion problem.

**Display format** shows how STATA formats the variable when displaying it. You usually don't need to modify this.

**Value label** indicates whether value labels are defined for the variable. Value labels attach meaning to numeric codes -- for example, making 1 display as "Male" and 2 as "Female". The label column shows the name of the label set if one exists, or is blank if no labels are defined.

**Variable label** provides a text description of what the variable contains. Well-documented datasets have clear, informative variable labels. Missing labels suggest you'll need to add documentation.

#### Using describe to identify problems

Sarah's education data revealed several problems when she ran `describe`:
- The `age` variable showed storage type `str10`, meaning it was stored as text rather than numbers
- The `income` variable was `str15`, also stored as text (probably due to commas in the numbers like "1,234")
- The `gender` variable showed it had a value label called `gender_lb`, but when she browsed the data, she saw only codes (1, 2) without labels displaying

These findings from `describe` told Sarah exactly which variables needed type conversion and which needed value labels applied.

### Variable-level inspection

While `describe` tells you *about* your variables, the `codebook` command tells you what's *in* them. This command provides detailed statistical and diagnostic information for each variable.

#### The codebook command

To examine a specific variable in detail:

```stata
codebook varname
```

For example, to inspect the age variable:

```stata
codebook age
```

:::{container} placeholder
STATA **codebook** command output for a string variable stored as text but containing numeric age data.
:::

You can also run `codebook` without specifying a variable to see information about all variables:

```stata
codebook
```

However, use this cautiously with large datasets, as the output can be overwhelming. It's usually better to examine variables one at a time or in small groups.

#### What codebook reveals

The `codebook` output provides different information depending on whether the variable is numeric or string, but always includes several key elements:

**Variable type and range**: For numeric variables, codebook shows the minimum and maximum values. For string variables, it shows the type and length. This immediately reveals impossible values -- ages of 250, negative incomes, or suspiciously coded values.

**Number of unique values**: This tells you how many distinct values appear in your data. A variable with only two unique values (0 and 1) is clearly binary. A variable with thousands of unique values is likely continuous or an identifier.

**Examples of values**: For variables with few unique values, codebook tabulates all of them. For variables with many unique values, it shows examples. This is where you discover problems like:
- String variables containing numbers: values like "15", "16", "17" shown as text
- Inconsistent formats: some values recorded as "15" and others as "15 years"
- Missing value codes: numbers like 99, 999, or -999 used to indicate missing data
- Unexpected text: values like "refused", "don't know", or "N/A"

**Missing values**: Codebook reports both the number and percentage of missing values for each variable. This is critical information for planning your analysis, as high rates of missing data may require special handling.

**Summary statistics** (for numeric variables only): When the variable is numeric, codebook shows the mean, standard deviation, and percentiles. These help you assess whether the values are plausible and identify outliers.

#### Using codebook to plan cleaning

Consider Sarah's examination of her age variable:

```stata
codebook age
```

The output revealed that age was stored as a string variable (`type: string str10`) with 247 unique values. The examples showed:
- `"15"` - numeric age stored as text
- `"16 years"` - age with text suffix
- `"refused"` - non-numeric response
- `"99"` - likely a missing value code

This single command told Sarah she needed to:
1. Remove the text "years" from values that included it
2. Convert "refused" and "99" to proper missing values
3. Convert the cleaned variable from string to numeric using `destring`

Similarly, when she examined income:

```stata
codebook income
```

The output showed the variable was stored as `str15` with examples like `"1,234.56"`. The commas made STATA treat these as text. Sarah's cleaning plan needed to include removing commas before converting to numeric.

For the gender variable:

```stata
codebook gender
```

:::{container} placeholder
STATA **codebook** command output for a numeric variable with value labels defined but not properly applied.
:::

This showed that while the variable was numeric (good), the values appeared as 1, 2, and 3 without text labels. Sarah needed to check whether value labels existed but weren't applied, or whether she needed to create them from scratch.

### Systematic inspection workflow

Effective data inspection follows a logical sequence. Here's the recommended workflow for every new dataset:

1. **Load and count**: Use `use` to load the data and `count` to verify the number of observations.

2. **Visual scan**: Use `browse` to get a general impression. Look for obvious problems with color coding (unexpected strings), missing data patterns, and formatting issues.

3. **Structural overview**: Use `describe` to understand the dataset structure. Identify variables with problematic types (strings that should be numeric) and missing labels.

4. **Variable-level diagnosis**: Use `codebook` on key variables or variables where you spotted problems. This reveals the specific issues you need to address.

5. **Document findings**: In your do-file, add comments noting the problems you've found. This creates a cleaning plan and documents why you make specific changes.

For Sarah's education dataset, her inspection revealed:
- String variables needing conversion: `age`, `income`
- Variables needing value labels: `gender`, `school_type`
- Cryptic variable names needing renaming: `q3_4b_rev_final_2`, `SchoolIDNumber_2020_ver3`
- Missing value codes to handle: 99 in age, 99999 in income
- Text to remove from values: " years" suffix in age

With this information documented, Sarah could proceed systematically through the cleaning steps outlined in subsequent sections, addressing each problem in turn and verifying her fixes.

### International data considerations

When working with data from different countries or international organizations, be aware that data standards and conventions vary. The inspection phase is when you discover these variations.

**Decimal separators**: Some countries use periods (1,234.56) while others use commas (1.234,56). Data imported from European sources may have commas as decimal separators, which STATA will interpret as text.

**Date formats**: Date conventions vary widely. The format 01/06/2023 means January 6 in some countries and June 1 in others. Always verify date formats during inspection and document the convention used.

**Missing value codes**: Different organizations use different conventions for missing data. Some use 99 or 999, others use -9 or -99, and still others use system-specific codes. The `codebook` command helps you identify which codes appear in your data.

**Character encoding**: Data from non-English sources may contain special characters that don't display correctly if the encoding is wrong. During browsing, look for garbled text or strange symbols that might indicate encoding issues.

**ID variable formats**: Some datasets use leading zeros in ID variables (001, 002) while others don't (1, 2). This becomes critical when merging datasets, as "001" and "1" won't match even though they represent the same ID.

A policy researcher working with household survey data from Kazakhstan, for example, discovered during inspection that income was recorded in thousands of tenge with decimal commas, dates followed the DD.MM.YYYY format, and missing values were coded as -9 across all variables. Documenting these conventions at the inspection stage prevented errors in later analysis.

