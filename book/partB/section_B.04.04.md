## Variable types and conversion

Returning to Sarah's education dataset, recall that when she first opened the file, several variables appeared in red text in the browse window -- age was stored as text like "15 years" and income contained commas like "1,234". Meanwhile, gender was coded as 1 and 2 without any indication of what those numbers meant. These are classic symptoms of variable type problems that, if left unresolved, will prevent any meaningful analysis.

This section teaches you to diagnose variable type issues and convert variables to the correct format. Understanding the difference between numeric and string variables -- and knowing when and how to convert between them -- is fundamental to data preparation.

### Understanding variable types

STATA recognizes two fundamental categories of variables: **numeric** and **string**. This distinction is not merely technical -- it determines what you can do with your data.

**Numeric variables** contain numbers that STATA can use in mathematical operations. You can calculate means, run regressions, create scatter plots, and perform all standard statistical procedures. Numeric variables appear in black text in the browse window.

**String variables** contain text. STATA treats them as characters, not quantities. You cannot calculate the mean of a string variable, even if that string happens to contain numbers like "15" or "1,234". String variables appear in red text in the browse window.

#### Checking variable types

You can identify a variable's type in several ways:

**In the browse window:**
- Black text = numeric variable
- Red text = string variable

**Using the describe command:**
```stata
describe age
```

The output shows the storage type. Common numeric types include `byte` (integers from -127 to 127), `int` (larger integers), `float` and `double` (decimal numbers). String types appear as `str` followed by a number indicating maximum character length, such as `str10` or `str15`.

**By clicking the variable name** in the Variables window (right side of screen), the Properties panel displays the storage type.

#### Why variable type matters

Consider Sarah's age variable, stored as `str10`. When she tries to calculate the average age of students:

```stata
summarize age
```

STATA reports zero observations -- not because the variable is empty, but because `summarize` only works with numeric variables. The command cannot process text, even when that text represents numbers.

The same problem affects regression analysis, correlation calculations, and most statistical procedures. Before you can analyze your data, variables must be in the correct type.

#### The confusing case of value labels

Here is where many beginners stumble: **value labels are not the same as string variables**. This distinction is critical.

Consider a gender variable. You might have data stored in three different ways:

**Option 1: Numeric without labels**
```
1
2
1
2
```

The variable is numeric (storage type: `byte`), but the numbers 1 and 2 have no inherent meaning. You must remember or document that 1 means male and 2 means female.

**Option 2: String variable**
```
"Male"
"Female"
"Male"
"Female"
```

The variable contains actual text (storage type: `str6`). It is self-explanatory, but STATA cannot use it in most analytical commands. You cannot include a string variable in a regression.

**Option 3: Numeric with value labels (the best approach)**

The variable stores numbers (1, 2) but displays labels:
```
Male
Female
Male
Female
```

Storage type is `byte` (numeric), but when you browse or tabulate, STATA shows "Male" and "Female" instead of 1 and 2. Crucially, the underlying data is still numeric -- you can use this variable in any statistical procedure. The labels simply make output readable.

In the browse window, **value labels appear in blue**. This color coding helps you distinguish three situations:
- Black text = numeric variable without labels
- Blue text = numeric variable with value labels
- Red text = string variable

:::{admonition} Visual guide
:class: tip

:::{container} placeholder
**Screenshot** showing browse window with multiple columns.
:::

This distinction matters enormously. When Sarah sees gender displayed as "Male" and "Female" in blue text, she knows it is actually numeric and ready for analysis. If she sees it in red text, she knows it needs conversion.

#### Common type problems

Data import processes often create type mismatches:

**Numbers stored as strings** occur when:
- Excel columns are formatted as text
- Numbers contain non-numeric characters (commas, currency symbols)
- CSV files use different decimal separators (commas instead of periods)
- Leading zeros are preserved (postal codes, ID numbers)

**Example from Sarah's dataset:**
```stata
describe income
```
Output: `str15` -- stored as string due to comma separators in original Excel file.

**Example from a health survey in Bangladesh:**
```stata
codebook patient_age
// Type: string (str12)
// Examples: "25", "34 years", "infant", "99"
```

The age variable mixes numeric values ("25"), text additions ("34 years"), categorical responses ("infant"), and missing value codes ("99" meaning "refused to answer"). This variable needs careful cleaning before conversion.

**Categorical text needing numeric codes** occurs when survey responses are recorded as words rather than numbers:

**Example from agricultural survey in Colombia:**
```stata
browse land_ownership
// Displays: "Owned", "Rented", "Communal", "Owned", "Rented"
// Storage type: str9
```

For regression analysis examining how land ownership affects crop yields, this needs conversion to numeric with value labels.

### Converting string to numeric: destring

The `destring` command converts string variables containing numbers into numeric variables. This is one of the most frequently used data cleaning operations.

#### Basic syntax

```stata
destring varname, replace
```

The `replace` option tells STATA to overwrite the existing variable. Without it, STATA returns an error.

#### Example: Sarah's age variable

Sarah's age variable contains values like "15", "16", "17" but is stored as `str10`. Converting it:

```stata
// Check current status
describe age
// Output: storage type str10

// Convert to numeric
destring age, replace
// STATA reports: age converted to numeric (byte)

// Verify conversion
describe age
// Output: storage type byte

// Now statistical commands work
summarize age
// Output: mean, standard deviation, min, max
```

After `destring`, the age variable is numeric and all statistical commands function properly.

#### Handling non-numeric characters

Real data rarely converts this cleanly. Variables often contain mixed content that prevents direct conversion.

**Problem: Comma separators**

Sarah's income variable displays "1,234" and "5,678" -- the commas make it a string. Direct conversion fails:

```stata
destring income, replace
// Error: income has nonnumeric characters; no replace
```

**Solution: Remove commas first**

```stata
// Remove all commas
replace income = subinstr(income, ",", "", .)

// Now destring works
destring income, replace

// Verify
summarize income
```

The `subinstr()` function (substring substitute) removes commas before conversion. The syntax is `subinstr(variable, "find", "replace", .)` where the final `.` means "replace all occurrences".

**Problem: Text mixed with numbers**

In a public health survey in Uganda, the age variable contains:

```
"15 years"
"23 years"
"infant"
"refused"
```

Direct `destring` fails because of the text. Two approaches exist:

**Approach 1: Force option**

```stata
destring age, replace force
```

The `force` option tells STATA: "Convert what you can, set the rest to missing." Results:

```
15
23
.
.
```

"15 years" becomes 15 (STATA extracts the leading number), but "infant" and "refused" become missing values (`.`).

**Approach 2: Clean strings first**

For more control, remove problematic text before converting:

```stata
// Remove " years"
replace age = subinstr(age, " years", "", .)

// Convert specific text to missing
replace age = "" if age == "infant"
replace age = "" if age == "refused"

// Now destring without force
destring age, replace
```

This approach makes your cleaning decisions explicit and documentable -- future readers (including yourself) understand exactly what happened to each value.

**Example from education data in the Philippines:**

A school enrollment dataset has student counts stored as text with units:

```stata
codebook enrollment
// Type: str20
// Examples: "245 students", "189 students", "1,234 students"

// Step 1: Remove " students"
replace enrollment = subinstr(enrollment, " students", "", .)

// Step 2: Remove commas
replace enrollment = subinstr(enrollment, ",", "", .)

// Step 3: Convert to numeric
destring enrollment, replace

// Verify
summarize enrollment
// Now works correctly
```

#### Checking conversion success

Always verify that `destring` worked as expected:

```stata
// Check variable type changed
describe age

// Check values are sensible
codebook age
summarize age

// Check for unexpected missing values
count if missing(age)

// Look at actual values
browse age
```

If you expected 1,000 observations but only 800 converted successfully (200 became missing), investigate why. Perhaps those 200 contain text you did not anticipate.

:::{admonition} Warning: Missing values can appear silently
:class: warning

When using `destring` with the `force` option, values that cannot convert become missing without warning. Always check how many missing values exist after conversion:

```stata
destring age, replace force
count if missing(age)
```

If this count seems high, examine the original string variable to understand what failed to convert.
:::

### Converting numeric to string: tostring

The `tostring` command converts numeric variables into strings. This is less common than `destring`, but important in specific situations.

#### When to use tostring

**ID variables** should often be strings, not numbers:

```stata
// Student ID stored as numeric: 1234, 1235, 1236
describe student_id
// Type: float

// Convert to string
tostring student_id, replace

// Now: "1234", "1235", "1236"
describe student_id
// Type: str4
```

Why? Because ID numbers have no mathematical meaning. You would never calculate the mean student ID. Storing IDs as strings:
- Prevents accidental mathematical operations
- Preserves leading zeros (important for postal codes, phone numbers)
- Makes merge operations clearer

**Example from household survey in Kenya:**

Household IDs are coded `001`, `002`, ..., `127`. If stored as numeric, STATA drops the leading zeros, turning `001` into `1`. When merging with other datasets that use `001`, the merge fails. Converting to string preserves the original format:

```stata
tostring household_id, replace
// Now: "001", "002", "003", etc.
```

#### Basic syntax

```stata
tostring varname, replace
```

As with `destring`, the `replace` option overwrites the existing variable.

#### Format options

You can control how numbers convert to strings:

```stata
// Default conversion
tostring income, replace
// Result: "1234.5", "5678.9"

// Specify decimal places
tostring income, replace format(%9.2f)
// Result: "1234.50", "5678.90"
```

The format option uses STATA display formats. `%9.2f` means "display with 2 decimal places".

#### Practical example: Preparing for merges

Sarah needs to merge her student dataset with a school-level dataset. Both have school IDs, but they are stored differently:

**Student dataset:** `school_id` is numeric (1, 2, 3, ...)
**School dataset:** `school_id` is string ("001", "002", "003", ...)

Attempting to merge fails because types do not match. Solution:

```stata
// In student dataset
tostring school_id, replace format(%03.0f)
// Converts 1 → "001", 2 → "002", etc.

// Now merge succeeds
merge m:1 school_id using "school_data.dta"
```

The format `%03.0f` means "3 digits, 0 decimal places, pad with leading zeros".

:::{admonition} When not to use tostring
:class: tip

Avoid converting variables to string if you plan to analyze them numerically. Age, income, test scores, and similar quantitative measures should remain numeric. Only convert IDs, codes, and categorical identifiers that have no mathematical meaning.
:::

### Encoding categorical strings: encode

The `encode` command solves a common problem: you have categorical data stored as text ("Male", "Female", "Other"), but STATA requires numeric variables for most analyses. The `encode` command converts string categories to numeric codes while automatically creating value labels.

#### How encode works

The `encode` command:
1. Examines unique values in a string variable
2. Assigns a numeric code to each unique value
3. Creates value labels automatically
4. Generates a new numeric variable with those labels applied

This is the preferred method for converting categorical string data to analysis-ready format.

#### Basic syntax

```stata
encode stringvar, generate(newvar)
// Abbreviated:
encode stringvar, gen(newvar)
```

The `generate()` option creates a new variable, preserving the original string variable for reference.

#### Example: Gender variable

Sarah's dataset has gender recorded as text:

```stata
// Check current variable
describe gender
// Type: str6

browse gender
// Displays: "Male", "Female", "Male", "Female", "Other" (in red text)

// Encode it
encode gender, gen(gender_num)

// Check new variable
describe gender_num
// Type: byte (numeric!)
// Value label: gender_num

// View the encoding
label list gender_num
// Shows: 1 "Female"  2 "Male"  3 "Other"

// Tabulate to see labels in use
tabulate gender_num
```

Output:
```
   gender_num |      Freq.     Percent
--------------+------------------------
       Female |      7,891       51.79
         Male |      7,234       47.48
        Other |        109        0.72
--------------+------------------------
        Total |     15,234      100.00
```

The tabulation displays category labels, but the underlying variable is numeric. Sarah can now use `gender_num` in regressions and other statistical procedures.

#### Important: Alphabetical ordering

The `encode` command assigns numeric codes **in alphabetical order**, not in the order values appear in the data or in any logical order you might prefer.

In the gender example above:
- "Female" = 1 (comes first alphabetically)
- "Male" = 2
- "Other" = 3

This can create problems if the ordering matters. Consider an education level variable:

```stata
// Education stored as: "Primary", "Secondary", "Tertiary"
encode education, gen(education_num)

label list education_num
// 1 "Primary"  2 "Secondary"  3 "Tertiary"
```

Here alphabetical order happens to match the logical progression (primary → secondary → tertiary), so it works well.

But consider a variable measuring agreement:

```stata
// Agreement stored as: "Strongly Disagree", "Disagree", "Neutral", "Agree", "Strongly Agree"
encode agreement, gen(agreement_num)

label list agreement_num
// 1 "Agree"  2 "Disagree"  3 "Neutral"  4 "Strongly Agree"  5 "Strongly Disagree"
```

Alphabetical order destroys the logical ordering. If you later treat this as an ordinal variable (as in ordered logit regression), the ordering will be nonsensical.

#### When alphabetical ordering is a problem

If category ordering matters for your analysis, use the manual approach instead of `encode`:

```stata
// Create new numeric variable
generate agreement_num = .

// Assign values in logical order
replace agreement_num = 1 if agreement == "Strongly Disagree"
replace agreement_num = 2 if agreement == "Disagree"
replace agreement_num = 3 if agreement == "Neutral"
replace agreement_num = 4 if agreement == "Agree"
replace agreement_num = 5 if agreement == "Strongly Agree"

// Create value labels
label define agree_lb 1 "Strongly Disagree" 2 "Disagree" 3 "Neutral" 4 "Agree" 5 "Strongly Agree"

// Apply labels
label values agreement_num agree_lb

// Verify
tabulate agreement_num
```

This requires more code but gives you complete control over the numeric ordering.

#### Practical example: Land tenure in Peru

An agricultural survey asks farmers about land tenure. Responses are recorded as text:

```stata
codebook land_tenure
// Type: str20
// Unique values: 5
// Examples: "Owned", "Rented", "Sharecropped", "Communal", "Family"

// Encode for analysis
encode land_tenure, gen(tenure_code)

// Check encoding
label list tenure_code
// 1 "Communal"  2 "Family"  3 "Owned"  4 "Rented"  5 "Sharecropped"

// Use in regression
regress crop_yield tenure_code plot_size
```

The alphabetical ordering does not matter here -- these are truly nominal categories with no inherent order. The `encode` command worked perfectly.

#### Example: Vaccination status in Vietnam

A health survey tracks vaccination status as text:

```stata
browse vaccination_status
// Displays: "Fully Vaccinated", "Partially Vaccinated", "Not Vaccinated"

encode vaccination_status, gen(vax_status)

label list vax_status
// 1 "Fully Vaccinated"  2 "Not Vaccinated"  3 "Partially Vaccinated"
```

Alphabetical ordering put "Not Vaccinated" before "Partially Vaccinated". If treating this as ordinal (which makes sense -- not vaccinated < partially < fully), you should recode or use the manual approach:

```stata
generate vax_status_ordered = .
replace vax_status_ordered = 0 if vaccination_status == "Not Vaccinated"
replace vax_status_ordered = 1 if vaccination_status == "Partially Vaccinated"
replace vax_status_ordered = 2 if vaccination_status == "Fully Vaccinated"

label define vax_lb 0 "Not Vaccinated" 1 "Partially Vaccinated" 2 "Fully Vaccinated"
label values vax_status_ordered vax_lb
```

#### Verifying encode results

Always check encoding results:

```stata
// Cross-tabulate original and encoded variables
tabulate gender gender_num, missing

// This shows how each string value mapped to a number
// Check for:
//  - Unexpected missing values
//  - Misspellings creating separate categories
//  - Alphabetical ordering problems
```

Common issues revealed by verification:

**Misspellings create extra categories:**
```
"Male", "male", "MALE" → Three separate numeric codes
```

Solution: Standardize text before encoding:

```stata
replace gender = proper(gender)  // Capitalize first letter
encode gender, gen(gender_num)
```

**Leading/trailing spaces create duplicates:**
```
"Male", "Male ", " Male" → Three separate codes
```

Solution:

```stata
replace gender = strtrim(gender)  // Remove leading/trailing spaces
encode gender, gen(gender_num)
```

:::{admonition} Encode vs. manual coding: When to use each
:class: tip

**Use `encode` when:**
- Variables are purely nominal (no inherent order)
- Alphabetical ordering is acceptable
- You want quick conversion

**Use manual coding when:**
- Categories have logical ordering (education levels, agreement scales)
- You need specific numeric values for interpretation
- You are recoding from an existing numeric variable
:::

#### Sarah's complete workflow

Returning to Sarah's education dataset, she now applies these conversions:

```stata
// 1. Convert age from string to numeric
replace age = subinstr(age, " years", "", .)
replace age = "" if age == "refused"
destring age, replace
// Result: numeric age variable

// 2. Convert income from string to numeric
replace income = subinstr(income, ",", "", .)
destring income, replace
// Result: numeric income variable

// 3. Encode gender
encode gender, gen(gender_code)
drop gender
rename gender_code gender
// Result: numeric gender with value labels

// 4. Convert student ID to string (it's an identifier, not a quantity)
tostring student_id, replace format(%06.0f)
// Result: student IDs as strings with leading zeros preserved

// Verify all conversions
describe
codebook gender age income student_id
```

Her dataset is now ready for analysis: quantitative variables are numeric, categorical variables are numeric with labels, and ID variables are strings.

