## Creating new variables

Creating new variables is one of the most common tasks in data preparation. Whether calculating household per capita income, creating age categories for analysis, or constructing complex policy-relevant indicators, you will regularly need to generate variables that don't exist in the raw data. This section teaches you to create variables systematically while avoiding common mistakes that can silently corrupt your analysis.

### Why create new variables?

Raw survey data rarely contains all the variables you need for analysis. Policy research frequently requires creating derived variables -- variables calculated from existing data. Consider these common scenarios:

**Transforming continuous variables**: You might need to create age squared for regression analysis, or take the logarithm of income to reduce skewness in the distribution.

**Calculating rates and ratios**: Poverty analysis requires per capita measures (household income divided by household size), education policy uses student-teacher ratios (students divided by teachers), health research calculates disease prevalence rates.

**Creating analytical categories**: Continuous age might need to be grouped into policy-relevant categories (children, working-age adults, elderly) for targeting social programs.

**Constructing indices**: Welfare analysis might require creating a wealth index from multiple asset ownership variables, or a food security index from various dietary indicators.

**Generating flags and indicators**: You might create a dummy variable indicating whether a household falls below the poverty line, or whether a child is enrolled in school.

Each of these requires using STATA's variable creation commands correctly. More importantly, each requires careful attention to missing values -- a single mistake here can silently corrupt your entire analysis.

### The `generate` command: basic syntax

The `generate` command creates a new variable. Once created, the variable appears as a new column in your dataset.

**Basic structure**:
```stata
generate newvar = expression
```

You can abbreviate `generate` to `gen`:
```stata
gen newvar = expression
```

The `expression` can be:
- A constant: `gen one = 1`
- Another variable: `gen income_copy = income`
- A mathematical operation: `gen income_squared = income^2`
- A more complex calculation: `gen per_capita_income = household_income / household_size`

**Mathematical operators**:
- `+` addition
- `-` subtraction
- `*` multiplication
- `/` division
- `^` exponentiation (raising to a power)

**Example from poverty analysis**:

Imagine you are analyzing household welfare in Vietnam using the Living Standards Measurement Survey. The survey contains household total consumption (`hh_consumption`) and household size (`hh_size`), but policy analysts typically work with per capita consumption to account for household composition. You need to create this variable:

```stata
gen consumption_pc = hh_consumption / hh_size
```

After executing this command, browse your data to verify:
```stata
browse hh_consumption hh_size consumption_pc
```

:::{container} placeholder
**Screenshot** showing browse window with original variables and newly created per capita variable.
:::

This seems straightforward. But there's a critical trap waiting.

### The missing value trap

Here's where many analyses go wrong. Consider what happens if some households have missing values for consumption or household size:

```stata
// Household 1: consumption = 5000, size = 4 → per capita = 1250 ✓
// Household 2: consumption = missing, size = 4 → per capita = missing ✓
// Household 3: consumption = 5000, size = missing → per capita = missing ✓
```

So far, this seems fine. Missing inputs produce missing outputs. But now consider creating a dummy variable for elderly household heads (age 60 or above):

```stata
gen elderly = 1 if age >= 60
```

What happens when `age` is missing? In STATA, **missing values are stored as very large numbers** (technically, as positive infinity). This means:
- `age >= 60` when age is missing evaluates to **TRUE**
- Missing ages get coded as `elderly = 1`
- Your analysis now incorrectly includes missing values as elderly!

This is not an error message you'll see. STATA happily executes the command. Your results table will look fine. Your regression will run. But your conclusions will be wrong.

**The solution**: You must **explicitly exclude missing values** when creating variables with conditions.

### The three-step approach to creating variables

To avoid the missing value trap, we recommend a systematic three-step approach, especially when learning:

**Step 1: Generate an empty variable**
```stata
gen newvar = .
```

This creates a variable filled with missing values.

**Step 2: Replace with calculated values**
```stata
replace newvar = expression
```

This fills in the values based on your calculation or condition.

**Step 3: Handle missing values explicitly**
```stata
replace newvar = . if missing(required_variables)
```

This ensures missing values are handled correctly.

#### Example: Creating an elderly indicator

Let's create a variable indicating whether the household head is 60 or older, using data from a social pension program in the Philippines:

**Step 1: Generate empty variable**
```stata
gen elderly = .
```

**Step 2: Assign value for elderly household heads**
```stata
replace elderly = 1 if age_hh >= 60
```

**Step 3: Ensure missing ages stay missing** (critical step!)
```stata
replace elderly = 1 if age_hh >= 60 & age_hh < .
```

Wait -- this looks like we're doing step 2 again. We are! When you write the condition correctly in step 2, you can skip step 3. Let me show you both approaches:

**Approach A: Three separate steps (most explicit, best for learning)**
```stata
// Step 1: Create empty
gen elderly = .

// Step 2: Fill in elderly cases
replace elderly = 1 if age_hh >= 60 & age_hh < .

// Step 3: Fill in non-elderly cases
replace elderly = 0 if age_hh < 60
```

**Approach B: Two steps (commonly used)**
```stata
// Step 1: Create with default value
gen elderly = 0

// Step 2: Replace for elderly, excluding missing
replace elderly = 1 if age_hh >= 60 & age_hh < .
```

**Approach C: One step (most efficient, but requires care)**
```stata
// One step, but you MUST handle missing explicitly
gen elderly = (age_hh >= 60 & age_hh < .)
```

In approach C, the parentheses create a logical statement that evaluates to 1 (true) or 0 (false), with missing values properly excluded. This is elegant but requires understanding how logical statements work.

**Which approach should you use?** When learning, use approach A or B. The explicit steps make your logic clear and help you catch mistakes. As you gain experience, approach C becomes efficient for simple cases.

**Verification is essential** (regardless of approach):
```stata
// Cross-tabulate to verify
tabulate elderly age_hh, missing

// The 'missing' option shows if missing ages were miscoded
// Check: Do any missing ages appear as elderly = 1? If yes, you made a mistake.
```

:::{container} placeholder
Annotated **tabulate** output showing results with missing option, highlighting how to verify no missing ages were miscoded.
:::

#### Example: Creating poverty status indicator

Let's apply the three-step approach to a common policy task: identifying households below the national poverty line. Using data from Indonesia's SUSENAS survey:

```stata
// The poverty line for Indonesia in 2023 is 505'469 rupiah per capita per month
// We have per capita consumption: consumption_pc

// Step 1: Generate empty variable
gen poor = .

// Step 2: Code poor households (below poverty line)
replace poor = 1 if consumption_pc < 505469 & consumption_pc < .

// Step 3: Code non-poor households (at or above poverty line)
replace poor = 0 if consumption_pc >= 505469 & consumption_pc < .

// Verify
tabulate poor, missing
count if missing(poor)
count if missing(consumption_pc)
// The count of missing should match: if consumption_pc is missing, poor should be missing
```

Note the condition `consumption_pc < .` in **both** replace statements. This ensures:
- Households with missing consumption are **not** coded as poor
- Households with missing consumption are **not** coded as non-poor
- Missing values remain missing, which is honest and appropriate

**Why is this important for policy?** If you accidentally code missing consumption as "non-poor," your poverty rate will be underestimated. If you code them as "poor," your poverty rate will be overestimated. Either mistake means bad targeting for social programs. The true answer is: we don't know their poverty status, so it should remain missing.

### Mathematical transformations

Policy analysis frequently requires mathematical transformations of variables. Here are common examples:

#### Logarithmic transformations

Income and consumption variables are typically right-skewed (few very rich households, many poorer households). Taking the natural logarithm reduces this skew and is standard in regression analysis:

```stata
gen log_income = log(income)
```

**Warning**: The logarithm of zero or negative values is undefined. Check for these:
```stata
// Check for problematic values
count if income <= 0
// If any exist, decide how to handle:
// Option 1: Set to missing
replace log_income = . if income <= 0
// Option 2: Add small constant before logging (discuss with advisor)
```

#### Square and higher-order terms

Regression models sometimes require polynomial terms to capture non-linear relationships. For example, the relationship between age and income often follows an inverted U-shape (rising with age, then declining):

```stata
// Age squared for regression
gen age_squared = age^2

// Always check for missing
replace age_squared = . if missing(age)
```

#### Creating rates and ratios

Policy indicators often involve rates: dependency ratios, student-teacher ratios, etc.

**Example from Cambodia education data**:
```stata
// Calculate student-teacher ratio at the school level
gen student_teacher_ratio = total_students / total_teachers

// Verify sensible values
summarize student_teacher_ratio
// Check: Are there impossibly high ratios? (> 100 might indicate errors)
// Check: Are there ratios below 1? (more teachers than students seems unlikely)
list school_id total_students total_teachers student_teacher_ratio if student_teacher_ratio > 100
```

When creating ratios, watch for:
- **Division by zero**: What if a school reports zero teachers? STATA will produce missing.
- **Missing values**: If either numerator or denominator is missing, result is missing (correct)
- **Implausible values**: Very high or very low ratios might indicate data errors requiring investigation

### Creating multiple categories: a practical example

Let's work through a complete example creating age categories for social protection targeting in the Philippines. The government wants to target programs to:
- Children (0-17 years): education and nutrition programs
- Working-age adults (18-59 years): employment programs
- Elderly (60+ years): social pension programs

#### Using recode (covered in detail in section 6)

```stata
// Create age categories using recode
recode age (0/17=1 "Children") (18/59=2 "Working-age") (60/max=3 "Elderly"), gen(age_group)

// Verify
tabulate age_group, missing
tabulate age_group age if age < 20 | age > 58, missing
// Check boundary cases: Are 17-year-olds children? Are 60-year-olds elderly? Are missing ages missing?
```

#### Using generate and replace (more explicit control)

Alternatively, create the same categories using `generate` and `replace`:

```stata
// Step 1: Create empty variable
gen age_group = .

// Step 2: Assign each category, carefully excluding missing
replace age_group = 1 if age >= 0 & age <= 17 & age < .
replace age_group = 2 if age >= 18 & age <= 59 & age < .
replace age_group = 3 if age >= 60 & age < .

// Step 3: Apply value labels
label define age_group_lb 1 "Children" 2 "Working-age" 3 "Elderly"
label values age_group age_group_lb

// Verify
tabulate age_group, missing
tabulate age age_group if inlist(age, 17, 18, 59, 60), missing
// The inlist() function checks boundary cases
```

Both approaches produce the same result. The `recode` approach is faster; the `generate/replace` approach gives you more explicit control and is easier to debug if something goes wrong.

### The `replace` command: modifying existing variables

The `replace` command changes values in an existing variable.

**Critical warning**: `replace` **permanently modifies** your data. You cannot undo it without reloading the original data. Always:
- Work from a saved original file
- Use `replace` cautiously
- Check results immediately after replacing
- Consider creating a new variable instead

**Basic syntax**:
```stata
replace varname = expression
replace varname = expression if condition
```

#### When to use replace

**Use case 1: Fixing data entry errors**

You discover that consumption for one province was recorded in thousands instead of actual values:

```stata
// Before fixing, examine the problem
summarize consumption if province == "Mindanao"
// Mean is 5000, but other provinces average 500'000 -- clear error

// Fix by multiplying by 100
replace consumption = consumption * 100 if province == "Mindanao"

// Verify the fix
summarize consumption if province == "Mindanao"
// Mean should now be similar to other provinces
```

**Use case 2: Recoding missing value codes**

Sometimes missing values are coded as numbers (99, 999, -9) instead of proper missing (`.`):

```stata
// Check for unusual values
tabulate age, missing
// Notice: Several observations show age = 99

// Check if 99 is really "missing" code
list id age if age == 99
// If these are clearly missing (not 99-year-olds), recode:

replace age = . if age == 99
```

**Use case 3: Currency conversions**

Your data has income in different currencies that need standardization:

```stata
// Convert Vietnamese dong to USD (exchange rate ≈ 24'000 VND per USD)
replace income_usd = income_vnd / 24000 if currency == "VND"

// Convert Philippine peso to USD (exchange rate ≈ 56 PHP per USD)
replace income_usd = income_php / 56 if currency == "PHP"
```

#### Best practices with `replace`

1. **Always use `if` conditions** to target specific cases unless you truly want to replace all values
2. **Check before and after**: Use `summarize` or `tabulate` before replacing, then again after
3. **Document your decisions**: Comment your do-file explaining why you made each change
4. **Consider gen instead**: When possible, create a new variable rather than replacing

**Example of good documentation**:
```stata
// Income for Mindanao province was recorded in thousands (confirmed with data team)
// Multiplying by 100 to convert to same scale as other provinces
// Affects 1'234 observations
replace consumption = consumption * 100 if province == "Mindanao"
```

### The `drop` command: removing variables

The `drop` command permanently removes variables from your dataset.

**Warning**: Like `replace`, you cannot undo `drop` without reloading data.

**Syntax**:
```stata
drop varname1 varname2 varname3
drop varlist  // can use wildcards
drop if condition  // drops observations, not variables!
```

#### Dropping variables

```stata
// Drop a single variable
drop temp_calculation

// Drop multiple variables
drop var1 var2 var3

// Drop using pattern matching
drop q1_* // drops all variables starting with q1_
```

#### When to drop variables

**Drop when**:
- Variables served temporary purpose (intermediate calculations no longer needed)
- Variables are duplicates
- Variables contain no information (all missing or all same value)
- Reducing dataset size for faster processing

**Don't drop when**:
- You might need the variable later (keep it, just don't use it)
- It's the original variable after recoding (keep original until new variable verified)
- You're unsure what the variable means (investigate first)

#### Example: Cleaning up after variable creation

```stata
// Created intermediate variables for complex calculation
gen income_hh = y1 + y2 + y3 + y4  // total household income
gen adults = .  // count adults
replace adults = hh_size - children
gen income_per_adult = income_hh / adults

// After verifying income_per_adult is correct, can drop intermediates
drop income_hh adults

// BUT: Keep original variables y1, y2, y3, y4 in case need to recalculate
```

#### Alternative: `keep` command

Sometimes easier to specify what to keep:

```stata
// Keep only analysis variables
keep id province consumption_pc poor age_group

// Everything else is dropped
```

Use `keep` when you know exactly which variables you need and want to drop everything else.

### Extended generate: the `egen` command

The `egen` command ("extended generate") provides functions that regular `generate` cannot do. It's particularly useful for:
- Calculating group statistics (means, maxes, sums within groups)
- Creating categorical groupings
- Complex string operations

**Basic syntax**:
```stata
egen newvar = function(arguments)
```

#### Finding the maximum value

Suppose you want to know, for each household, what the maximum age in the entire sample is (perhaps to calculate how far each person is from the maximum age):

```stata
// Regular generate cannot do this
// gen max_age = max(age)  // This doesn't work!

// Use egen instead
egen max_age = max(age)

// Check
summarize age
// Note the maximum value shown
summarize max_age
// The mean of max_age equals the maximum from age, and every observation has this value
```

This creates a variable where every observation has the same value: the maximum age in the dataset.

#### Group statistics

The real power of `egen` appears with group statistics. Suppose you want each household member to know their household's average age:

```stata
// Calculate mean age within each household
bysort household_id: egen hh_mean_age = mean(age)

// Now each household member has their household's average age
list household_id person_id age hh_mean_age in 1/20
```

:::{container} placeholder
**Output** showing how hh_mean_age is constant within households but varies across households.
:::

The `bysort household_id:` prefix tells STATA to calculate the mean separately for each household.

#### Policy application: Targeting based on household composition

Using data from Vietnam's targeted poverty program, identify households with high dependency ratios (many children or elderly relative to working-age adults):

```stata
// Count household members in each age category
bysort household_id: egen n_children = total(age < 18)
bysort household_id: egen n_working = total(age >= 18 & age < 60)
bysort household_id: egen n_elderly = total(age >= 60)

// Calculate dependency ratio
gen dependency_ratio = (n_children + n_elderly) / n_working

// Flag high-dependency households for program targeting
gen high_dependency = (dependency_ratio > 1.5) if !missing(dependency_ratio)

// Verify
summarize dependency_ratio
tabulate high_dependency
```

Note the careful handling of missing values in the final step: `if !missing(dependency_ratio)` ensures households with missing dependency ratios don't get miscoded.

#### Other useful `egen` functions

**Creating categorical groups**:
```stata
// Divide income into 5 equal groups (quintiles)
egen income_quintile = cut(income), group(5)

// Verify equal sizes
tabulate income_quintile
```

**String operations**:
```stata
// Concatenate first and last name
egen full_name = concat(first_name last_name), punct(" ")
```

**Row statistics** (across variables for same observation):
```stata
// Average of three test scores for each student
egen avg_test_score = rowmean(math_score reading_score science_score)
```

To see all `egen` functions:
```stata
help egen
```

:::{container} placeholder
**Screenshot** of `egen` help file showing the long list of available functions,
or **overview table** highlighting frequently used `egen` functions.
:::

### Verification: Did your variable creation work?

After creating any new variable, **always verify** it worked as intended. Never assume success.

#### Verification checklist

1. **Browse the data**:
```stata
browse relevant_vars newvar
// Look at actual values -- do they make sense?
```

2. **Summarize**:
```stata
summarize newvar
// Check: Min/max plausible? Mean makes sense? Any missing?
```

3. **Tabulate** (for categorical):
```stata
tabulate newvar, missing
// Check: Categories as expected? Missing values reasonable?
```

4. **Cross-tabulate** with source variables:
```stata
tabulate newvar sourcevar
// Verify relationship between new and original
```

5. **Check boundary cases**:
```stata
// For age groups, specifically check the boundaries
list age age_group if inlist(age, 17, 18, 59, 60)
// Verify: Is 17 in "children"? Is 18 in "working-age"? Etc.
```

6. **Check missing values**:
```stata
count if missing(newvar)
count if missing(sourcevar)
// If source is missing, new variable should be too
```

#### Example verification workflow

```stata
// Created elderly indicator
gen elderly = 1 if age >= 60 & age < .
replace elderly = 0 if age < 60

// Verify thoroughly
summarize elderly
// Check: Min is 0, max is 1, mean is proportion elderly

tabulate elderly, missing
// Check: How many elderly? How many not? Any missing?

tabulate elderly age, missing
// Check: Does every age map to correct category?

list age elderly if age >= 58 & age <= 62
// Check boundary specifically

count if missing(age)
count if missing(elderly)
// Should match: if age missing, elderly should be missing
```

If any verification step reveals a problem, don't proceed. Fix the variable creation and verify again.

### Complete example: Creating variables for poverty analysis

Let's put it all together with a complete example using data from a conditional cash transfer program in the Philippines (4Ps program). The program targets poor households with children, so we need to create several variables for eligibility determination.

```stata
/*** SETUP ***/
use "philippine_household_survey.dta", clear

/*** 1. CREATE PER CAPITA CONSUMPTION ***/
// Step 1: Generate empty variable
gen consumption_pc = .

// Step 2: Calculate per capita, excluding missing
replace consumption_pc = total_consumption / hh_size if !missing(total_consumption) & !missing(hh_size)

// Verify
summarize total_consumption hh_size consumption_pc
browse hh_id total_consumption hh_size consumption_pc in 1/50

/*** 2. CREATE POVERTY STATUS ***/
// Official poverty line: 12'030 pesos per capita per month (2023)
gen poor = .
replace poor = 1 if consumption_pc < 12030 & consumption_pc < .
replace poor = 0 if consumption_pc >= 12030 & consumption_pc < .

// Label
label define poor_lb 0 "Non-poor" 1 "Poor"
label values poor poor_lb
label variable poor "Household below official poverty line"

// Verify
tabulate poor, missing
proportion poor  // What % are poor?

/*** 3. CREATE AGE GROUPS FOR PROGRAM TARGETING ***/
// Program targets households with children 0-18
gen child = .
replace child = 1 if age >= 0 & age <= 18 & age < .
replace child = 0 if age > 18 & age < .

label define child_lb 0 "Adult" 1 "Child"
label values child child_lb

// Verify
tabulate child, missing
tabulate age child if age >= 17 & age <= 20, missing

/*** 4. COUNT CHILDREN PER HOUSEHOLD ***/
// Use egen to count children within each household
bysort hh_id: egen n_children = total(child)

// Verify
summarize n_children
list hh_id person_id age child n_children if hh_id <= 3
// Check: Does count match actual number of children shown?

/*** 5. CREATE PROGRAM ELIGIBILITY INDICATOR ***/
// Eligible if: poor AND has at least one child
gen eligible_4ps = .
replace eligible_4ps = 1 if poor == 1 & n_children >= 1 & !missing(poor) & !missing(n_children)
replace eligible_4ps = 0 if (poor == 0 | n_children == 0) & !missing(poor) & !missing(n_children)

label define eligible_lb 0 "Not eligible" 1 "Eligible"
label values eligible_4ps eligible_lb
label variable eligible_4ps "Eligible for 4Ps conditional cash transfer"

// Verify
tabulate eligible_4ps, missing
tabulate poor n_children if n_children <= 5, row
// Check: Are all eligible households both poor and have children?
// Are all non-eligible households either non-poor or childless?

/*** 6. FINAL VERIFICATION ***/
// Create cross-tab to verify logic
tabulate poor eligible_4ps
// All poor households with children should be eligible
// All non-poor households should be ineligible
// All households without children should be ineligible

// Check for any logical inconsistencies
list hh_id poor n_children eligible_4ps if eligible_4ps == 1 & (poor == 0 | n_children == 0)
// Should return no observations

list hh_id poor n_children eligible_4ps if eligible_4ps == 0 & poor == 1 & n_children >= 1
// Should return no observations

// Final summary
proportion eligible_4ps
// What % of households are eligible?
```

This complete workflow demonstrates:
- Creating derived variables (consumption_pc)
- Creating indicators with proper missing value handling (poor, child)
- Using egen for group statistics (n_children)
- Creating complex eligibility criteria (eligible_4ps)
- Thorough verification at each step
- Clear documentation via comments

**Placeholder: Annotated output showing the verification results for each step**

:::{container} placeholder
Annotated **output** showing the verification results for each step.
:::

