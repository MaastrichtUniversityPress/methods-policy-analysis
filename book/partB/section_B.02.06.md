# Basic command syntax

Understanding STATA's command syntax is essential for conducting reproducible policy analysis. This section introduces the building blocks of STATA commands -- the grammar rules that govern how you communicate your analytical intentions to the software. While the syntax may seem rigid at first, it becomes second nature with practice and ensures that your commands execute precisely as intended.

## General syntax structure

Every STATA command follows a predictable structure. Understanding this structure allows you to construct commands correctly and troubleshoot errors when they occur.

**Standard form**:
```
command varlist [if] [in] [weight] , options
```

**Components**:
- **command**: What action STATA should perform (e.g., `summarize`, `tabulate`, `generate`)
- **varlist**: Which variables to include (one variable, multiple variables, or none for all variables)
- **[if]**: Optional condition that limits analysis to observations meeting specified criteria
- **[in]**: Optional specification of observation range (e.g., first 100 observations)
- **[weight]**: Optional weighting specification (advanced, used frequently in survey analysis)
- **, options**: Optional modifiers that change command behavior, always preceded by a comma

Elements in square brackets `[ ]` are optional -- you include them only when needed. The comma before options is required when you specify options.

:::{figure} /_static/figures/B.02.06.1.png
---
align: center
---
STATA command structure
:::

This command tells STATA to: (1) summarize (calculate descriptive statistics), (2) for the variable `hh_consumption` (household consumption expenditure), (3) only for observations where `rural` equals 1 (rural households), (4) with detailed output including percentiles and additional statistics.

Let's examine each component in detail.

**The command**: This is the action verb. Common commands for policy analysis include:
- `summarize` -- descriptive statistics
- `tabulate` -- frequency distributions
- `list` -- display observations
- `generate` -- create new variables
- `regress` -- regression analysis (covered in later chapters)

**The varlist**: Specifies which variables the command should act upon. You can specify:
- A single variable: `summarize hh_income`
- Multiple variables: `summarize hh_income hh_consumption hh_size`
- No variables (command applies to all variables): `summarize`

**The if condition**: Restricts analysis to observations meeting specified criteria:
```stata
summarize education_exp if hh_size > 5
```
This analyzes education expenditure only for households with more than five members.

**The in range**: Specifies observation numbers (less commonly used):
```stata
list hhid hh_income in 1/10
```
This lists household IDs and income for observations 1 through 10.

**Options**: Modify command behavior. Different commands have different options:
```stata
summarize hh_consumption, detail
tabulate region, missing
```

The `detail` option provides additional statistics. The `missing` option includes missing values in tabulation.

:::{admonition} Try it yourself
:class: tip

**Exercise 6.1**: Command structure practice

Using a loaded LSMS dataset, try these commands and observe the differences:

1. `summarize hh_consumption`
2. `summarize hh_consumption, detail`
3. `summarize hh_consumption if region == 1`
4. `summarize hh_consumption if region == 1, detail`

Notice how each component changes the output. Pay attention to which statistics appear with the `detail` option.
:::

## Command abbreviations

STATA allows abbreviating most commands to their shortest unique form. This feature saves typing but can reduce code clarity, particularly for those new to STATA or reviewing your code later.

**Common abbreviations**:

| Full command | Minimum abbreviation | Common usage |
|--------------|---------------------|--------------|
| `summarize` | `su` | `sum` |
| `describe` | `d` | `des` or `describe` |
| `tabulate` | `ta` | `tab` |
| `generate` | `g` | `gen` |
| `replace` | `replace` | `replace` (no abbreviation) |
| `regress` | `reg` | `reg` |

**Examples**:
```stata
* These commands are identical:
summarize hh_income
sum hh_income
su hh_income

* These are also identical:
describe education_years
des education_years
d education_years
```

**How to find abbreviations**: Use STATA's help system:
```stata
help summarize
```

In the help file, the minimum abbreviation appears underlined under the syntax section. For example, `summarize` shows `su` as the minimum abbreviation, with `mmarize` appearing ununderlined.

:::{container} placeholder
**Screenshot** of help file showing underlined minimum abbreviation for a command
:::

**Best practice**: When writing do-files for policy research, prioritize clarity over brevity. Full command names make code more readable for collaborators, supervisors, and your future self. Abbreviations are useful for interactive work at the command line but can reduce code transparency in formal analysis.

Consider these two approaches:

```stata
* Less clear (heavy abbreviation):
su inc if r == 1, d

* More clear (full commands):
summarize hh_income if rural == 1, detail
```

The second version immediately communicates intent to any reader, while the first requires familiarity with both STATA abbreviations and your variable naming scheme.

For international collaborations and policy work where code review is common, err on the side of clarity. The minor time savings from abbreviations rarely justifies the potential for confusion.

## Variable lists

STATA provides flexible ways to specify which variables a command should act upon. Understanding these options helps you work efficiently with the multi-topic structure of LSMS datasets, which often contain hundreds of variables.

### Single and multiple variables

**Single variable**:
```stata
summarize hh_consumption
```

**Multiple variables** (separated by spaces):
```stata
summarize hh_consumption hh_income hh_size
```

**All variables** (omit varlist entirely):
```stata
summarize
```

Running `summarize` without specifying variables produces summary statistics for every variable in the dataset. In LSMS datasets with hundreds of variables, this generates extensive output and is typically used only for initial data exploration.

### Wildcards for efficiency

When working with systematically named variables, wildcards save considerable time and reduce typing errors.

**Asterisk wildcard (`*`)**: Matches any number of characters (including zero characters)

```stata
* All variables starting with "educ":
summarize educ*
```

If your dataset includes variables named `educ_years`, `educ_level`, `educ_expenditure`, and `educ_primary`, this command summarizes all of them.

**Practical example from LSMS**: Many LSMS surveys use systematic naming for income sources. Income from wages might be `inc_wage`, from agriculture `inc_ag`, from remittances `inc_remit`, from pensions `inc_pension`, and so on. To summarize all income variables:

```stata
summarize inc_*
```

This is equivalent to typing:
```stata
summarize inc_wage inc_ag inc_remit inc_pension inc_transfer inc_other
```

The wildcard approach is faster, less error-prone, and automatically includes any income variables added to the dataset later.

**Question mark wildcard (`?`)**: Matches exactly one character

```stata
summarize cons_food?
```

This matches `cons_food1`, `cons_food2`, `cons_food3`, etc., but not `cons_food10` (two characters after "food") or `cons_food` (zero characters after "food").

**Combining wildcards**:
```stata
summarize cons_food?3
```

This matches variables with names starting with "cons_food", followed by any single character, ending with "3". Examples: `cons_food13`, `cons_food23`, `cons_food33`.

**Multiple wildcards**:
```stata
summarize *_expenditure
```

This matches any variable ending with "_expenditure": `health_expenditure`, `education_expenditure`, `food_expenditure`, etc.

:::{figure} /_static/figures/B.02.06.3.png
---
align: center
---
Wildcards in STATA.
:::

### Practical application: LSMS consumption modules

LSMS consumption modules often include dozens of food items with systematic naming. Consider a dataset where food consumption variables are named: `food_cereals`, `food_meat`, `food_fish`, `food_dairy`, `food_vegetables`, `food_fruits`, and so forth.

To analyze all food consumption variables:
```stata
* Without wildcards (tedious and error-prone):
summarize food_cereals food_meat food_fish food_dairy food_vegetables food_fruits

* With wildcards (efficient):
summarize food_*
```

Similarly, for non-food expenditure categories (`nonfood_housing`, `nonfood_transport`, `nonfood_health`, etc.):
```stata
summarize nonfood_*
```

:::{admonition} Try it yourself
**Exercise 6.2**: Practice with wildcards

Using an LSMS dataset loaded into STATA:

1. Use `describe` to view all variables in the dataset
2. Identify variables with systematic naming patterns (e.g., all education variables, all income variables)
3. Write commands using wildcards to summarize groups of related variables
4. Verify that the wildcard produces the intended variable list

**Challenge**: How would you summarize only food consumption variables that contain the word "cereals"? What about all variables related to health (which might be named `health_status`, `health_expenditure`, `health_insurance`, etc.)?
:::

## Conditional execution with `if`

Policy analysis frequently requires examining subgroups within a population. The `if` qualifier allows you to restrict any STATA command to observations meeting specified conditions. This is fundamental for distributional analysis, targeting studies, and understanding heterogeneous policy impacts.

### Basic conditional syntax

Add `if` followed by a logical expression after the variable list:

```stata
summarize hh_consumption if rural == 1
```

This analyzes consumption only for rural households (where the `rural` variable equals 1).

### Comparison operators

STATA supports standard comparison operators:

| Operator | Meaning | Example |
|----------|---------|---------|
| `==` | Equal to | `if region == 3` |
| `!=` | Not equal to | `if employed != 0` |
| `>` | Greater than | `if hh_income > 50000` |
| `>=` | Greater than or equal | `if age >= 18` |
| `<` | Less than | `if education_years < 6` |
| `<=` | Less than or equal | `if hh_size <= 3` |

**Critical note**: Equality uses **two** equal signs (`==`), not one. Writing `if region = 3` generates an error. This distinction prevents confusion between testing equality (comparison) and assigning values (assignment, which uses a single `=` in generation commands).

### Policy application: Rural-urban comparisons

A fundamental question in development policy concerns rural-urban disparities in living standards. Using conditional execution, you can analyze these populations separately.

```stata
* Summary statistics for rural households:
summarize hh_consumption if rural == 1

* Summary statistics for urban households:
summarize hh_consumption if rural == 0
```

Comparing the mean consumption values reveals whether urban households have higher living standards on average, a common finding in LSMS data from Sub-Saharan Africa and South Asia.

### Policy application: Age-specific analysis

Education policy often targets specific age groups. To analyze school enrollment for primary-school-age children (typically ages six through twelve):

```stata
summarize enrolled if age >= 6 & age <= 12
```

### Logical operators for complex conditions

Real policy questions often involve multiple criteria. STATA's logical operators allow combining conditions.

**AND operator (`&`)**: Both conditions must be true

```stata
summarize education_exp if rural == 1 & hh_size > 4
```

This analyzes education expenditure for rural households with more than four members. Only observations meeting both criteria are included.

**OR operator (`|`)**: At least one condition must be true

```stata
summarize hh_income if inc_wage > 0 | inc_business > 0
```

This analyzes income for households with earnings from wages OR business activities (or both).

**Practical example**: To analyze consumption for households receiving either remittances or government transfers:

```stata
summarize hh_consumption if inc_remit > 0 | inc_transfer > 0
```

### Combining multiple conditions

Policy targeting often requires complex eligibility criteria. Consider a social protection program targeting poor rural households with children.

```stata
summarize eligible if rural == 1 & hh_consumption < poverty_line & children_under14 > 0
```

This identifies households that are: (1) rural, (2) below the poverty line, and (3) have at least one child under fourteen.

### Policy application: Income source analysis

LSMS datasets track multiple income sources, enabling analysis of income diversification strategies. Consider analyzing total household income by source combinations {cite:p}`worldbank2024lsms`.

**Households with wage income**:
```stata
summarize total_income if inc_wage > 0
```

**Households with pension income**:
```stata
summarize total_income if inc_pension > 0
```

**Households with wage OR pension income**:
```stata
summarize total_income if inc_wage > 0 | inc_pension > 0
```

Notice the number of observations in the combined analysis. If households with wage income number 4,200, households with pension income number 1,800, but households with either wage or pension income number only 5,100, this reveals that 900 households receive both types of income -- a diversified income portfolio that may indicate lower vulnerability to income shocks.

### String comparisons

Not all conditions involve numeric comparisons. LSMS datasets include categorical variables stored as strings (text), such as region names or occupation categories.

**String comparison syntax** (requires quotation marks):
```stata
summarize hh_income if region == "Northern"
summarize hh_income if region == "Central"
```

**Multiple string values** (using OR):
```stata
summarize hh_income if region == "Northern" | region == "Southern"
```

**Important**: String comparisons are case-sensitive. `region == "Northern"` differs from `region == "northern"`. If your comparison produces zero observations unexpectedly, check the exact spelling and capitalization using `tabulate region` or `describe region`.

### Negating conditions

To analyze observations that do NOT meet a condition, use the `!=` (not equal) operator or negate a logical expression.

```stata
* Households NOT in the Northern region:
summarize hh_consumption if region != "Northern"

* Households with NO wage income:
summarize hh_consumption if inc_wage == 0
```

:::{admonition} Try it yourself
:class: tip

**Exercise 6.3**: Conditional analysis practice

Using an LSMS dataset, perform these analyses and interpret the results:

1. Calculate summary statistics for household consumption separately for rural and urban areas
2. Compare education expenditure for households with and without children
3. Analyze income for households receiving remittances
4. Identify how many households have income from multiple sources (e.g., both wages and agriculture) by comparing the number of observations across different conditions

**Reflection question**: What do the differences in mean values across these subgroups suggest about inequality and policy targeting priorities?
:::

### Common mistakes with conditional statements

Several errors commonly occur when learning conditional syntax:

**Using `=` instead of `==`**:
```stata
* WRONG:
summarize hh_income if rural = 1

* CORRECT:
summarize hh_income if rural == 1
```

**Forgetting quotation marks for strings**:
```stata
* WRONG:
summarize hh_income if region == Northern

* CORRECT:
summarize hh_income if region == "Northern"
```

**Missing parentheses with complex logic**: When combining AND and OR operators, use parentheses to clarify precedence:
```stata
* Potentially ambiguous:
summarize hh_income if rural == 1 & inc_wage > 0 | inc_business > 0

* Clear with parentheses:
summarize hh_income if rural == 1 & (inc_wage > 0 | inc_business > 0)
```

The second version explicitly states: rural households with income from wages OR business. Without parentheses, STATA evaluates conditions left to right, which may produce unintended results.

## Tab auto-completion

Modern programming environments include features that reduce typing errors and increase efficiency. STATA's tab auto-completion is one such feature, particularly valuable when working with LSMS datasets containing hundreds of variables with long, descriptive names.

### How tab completion works

When typing a variable name, file path, or command, press the Tab key. STATA attempts to complete what you're typing based on available options.

**Three possible outcomes**:

1. **Unique match**: STATA completes the name immediately
2. **No match**: Nothing happens (no matching options exist)
3. **Multiple matches**: STATA completes to the longest common prefix

### Variable name completion

Consider an LSMS dataset with variables: `education_years`, `education_level`, `education_expenditure`, `education_primary`, and `employment_status`.

**Example 1 -- Unique match**:
Type `summarize employ` and press Tab. STATA completes to:
```stata
summarize employment_status
```

Only one variable starts with "employ", so completion is immediate and unique.

**Example 2 -- Multiple matches, partial completion**:
Type `summarize edu` and press Tab. STATA completes to:
```stata
summarize education_
```

Multiple variables start with "edu", but all share the prefix "education_". STATA completes to this common prefix, and you must type additional characters to specify which variable you want.

Type `summarize education_e` and press Tab. STATA completes to:
```stata
summarize education_expenditure
```

Now only one variable matches "education_e" (education_expenditure), enabling completion.

**Example 3 -- No completion possible**:
Type `summarize xyz` and press Tab. Nothing happens -- no variables start with "xyz".

:::{container} placeholder
**Diagram** of the tab completion sequence for a variable name
:::

### File path completion

Tab completion works for file paths when using commands like `use`, `import`, or `cd`. This is particularly helpful for avoiding typos in long directory paths.

```stata
cd "/Users/researcher/Documents/LSMS_Tanzania_2019/data/household"
```

Instead of typing this entirely, type:
```stata
cd "/Users/researcher/Doc
```

Press Tab, and STATA completes to "Documents". Continue typing and pressing Tab at each directory level.

### Benefits for reproducible research

Tab completion offers several advantages for policy research:

1. **Reduces typing errors**: Mistyped variable names generate errors. Auto-completion ensures exact matches.
2. **Speeds workflow**: Less time typing means more time analyzing.
3. **Handles long variable names**: LSMS variable names can be lengthy and descriptive. Auto-completion makes them manageable.
4. **Confirms variable existence**: If Tab produces no completion, the variable doesn't exist -- catching typos immediately.

### Practical workflow integration

Develop a habit of using Tab when typing variable names and file paths. The initial learning curve is minimal, and the efficiency gains accumulate rapidly, particularly when working with complex LSMS datasets.

**Example workflow**:
```stata
* Start typing command and variable:
sum hh_co [Press Tab]

* STATA completes to:
summarize hh_consumption

* Add condition:
summarize hh_consumption if reg [Press Tab]

* STATA completes to:
summarize hh_consumption if region
```

### Platform differences

Tab completion functions identically on Windows, Mac, and Linux versions of STATA. However, file path completion follows each operating system's conventions (forward slashes on Mac/Linux, either forward or backward slashes on Windows).

:::{admonition} Try it yourself
**Exercise 6.4**: Tab completion practice

Practice tab completion with your LSMS dataset:

1. Use `describe` to view all variables
2. Choose a variable with a long name (e.g., `education_expenditure_primary_school`)
3. Type only the first few letters and use Tab to complete the name
4. Repeat with variable names that share common prefixes (e.g., multiple income variables)
5. Practice file path completion when changing directories or loading datasets

**Tip**: As you practice, notice how Tab helps you discover variables you may have forgotten. Type a partial prefix and press Tab to see what variables match that pattern.
:::

