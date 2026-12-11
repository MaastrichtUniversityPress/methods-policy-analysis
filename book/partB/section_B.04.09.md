## Conditional operations

Conditional operations allow you to apply commands to specific subsets of your data rather than the entire dataset. This is essential for data cleaning because problems rarely affect all observations uniformly. You might need to fix currency conversion for one country, recode missing values that appear only in certain age groups, or create variables that apply only to specific populations.

Think back to Sarah's education dataset from the chapter opening. Some problems appeared across all observations (variable names, missing labels), but others were specific: income was recorded in the wrong currency for certain schools, age formatting varied by survey wave, and some test scores had implausible values only in particular districts. Conditional operations let you target these specific problems precisely.

### Basic `if` conditions

The **if** statement restricts a command to observations that meet a specified condition. The basic syntax is:

```stata
command if condition
```

This tells STATA: "Execute this command, but only for observations where the condition is true."

#### Logical operators

To specify conditions, you use logical operators that compare values:

- `==` equal to (note the double equals!)
- `!=` not equal to
- `>` greater than
- `<` less than
- `>=` greater than or equal to
- `<=` less than or equal to

**Critical reminder**: Use `==` (double equals) for comparisons, not `=` (single equals). A single equals sign assigns values, while double equals compares them. This is one of the most common mistakes in STATA.

#### Examples with education data

Let's see how Sarah uses conditional operations to clean her education dataset.

**Example 1: Examining a specific group**

Before making changes, Sarah wants to understand the data for different school types. Public schools use a different income reporting system than private schools, so she inspects them separately:

```stata
// Check income values for public schools only
summarize income if school_type == 1

// Check income values for private schools only
summarize income if school_type == 2
```

The first command calculates summary statistics only for observations where `school_type` equals 1 (public schools). The second command does the same for private schools (coded as 2).

**Example 2: Conditional replacement**

Sarah discovers that for one district (district code 7), income was accidentally recorded in local currency rather than USD. The exchange rate is 150:1. She fixes this for that district only:

```stata
// Convert income from local currency to USD for district 7
replace income = income / 150 if district == 7
```

This divides income by 150, but only for observations where `district` equals 7. All other observations remain unchanged.

**Example 3: Creating conditional variables**

Sarah needs to identify students who are overage for their grade level. Students older than 18 are considered overage:

```stata
// Create overage indicator
generate overage = 1 if age > 18
```

This creates a new variable called `overage` that equals 1 when age is greater than 18. For students aged 18 or younger, `overage` will be missing (we'll address this shortly).

**Example 4: Selective data cleaning**

During data inspection, Sarah finds that some test scores exceed 100, which is impossible given the scoring system. She sets these to missing:

```stata
// Set impossible test scores to missing
replace math_score = . if math_score > 100
replace reading_score = . if reading_score > 100
```

These commands replace values greater than 100 with missing (`.`), but leave valid scores unchanged.

#### Checking your conditional operations

After any conditional operation, verify that it worked as intended. Use tabulation or summary statistics with the same condition:

```stata
// After fixing district 7 income, check the correction
summarize income if district == 7
// Compare to other districts
summarize income if district != 7
```

The `!=` operator means "not equal to," so this second command shows statistics for all districts except district 7.

### Combining conditions with AND and OR

Real data cleaning often requires multiple conditions. You need to identify observations that meet several criteria simultaneously, or observations that meet any one of several criteria. STATA provides two operators for combining conditions.

#### The AND operator: `&``

The ampersand `&` means "and" -- both conditions must be true. Use this when you need observations that simultaneously satisfy multiple criteria.

**Syntax**:
```stata
command if condition1 & condition2
```

**Example: Multiple criteria for targeting**

Sarah needs to identify students who are both overage (older than 18) and enrolled in lower grades (grade 9 or below). These students might need special intervention:

```stata
// Identify overage students in lower grades
generate intervention_needed = 1 if age > 18 & grade <= 9
```

This creates the variable only when both conditions are true: age greater than 18 AND grade less than or equal to 9.

**Example: Handling the missing value trap**

Remember from section 7 that STATA treats missing values (`.`) as very large numbers. This causes problems with conditional statements. Consider this apparently simple command:

```stata
// WRONG: This includes missing values!
generate elderly = 1 if age >= 18
```

Because missing is treated as larger than any number, observations with missing age values will incorrectly get `elderly = 1`. The solution is to explicitly exclude missing values using the `&` operator:

```stata
// CORRECT: Excludes missing values
generate elderly = 1 if age >= 18 & age < .
```

The condition `age < .` means "age is less than missing," which is true for all non-missing values. This is such a common pattern that you should make it automatic: whenever you use `>=` or `>` with a variable that might have missing values, add `& varname < .`.

**Alternative syntax for excluding missing**:
```stata
generate elderly = 1 if age >= 18 & !missing(age)
```

The `!missing()` function returns true for non-missing values. Both approaches work; choose whichever you find more readable.

**Example: Conditional correction with multiple criteria**

Sarah discovers that test scores were miscalculated in one specific school (school ID 145) during one specific testing period (round 2). She recalculates them:

```stata
// Recalculate test scores for school 145 in round 2 only
replace math_score = math_score * 1.15 if school_id == 145 & test_round == 2
```

Only observations that are both in school 145 AND in test round 2 are adjusted.

#### The OR operator: `|`

The pipe symbol `|` means "or" -- either condition (or both) can be true. Use this when you need observations that satisfy at least one of several criteria.

**Syntax**:
```stata
command if condition1 | condition2
```

**Example: Grouping related categories**

Sarah wants to analyze students from schools with limited resources. In her data, this includes both public schools (code 1) and religious schools (code 3), but not private schools (code 2):

```stata
// Create indicator for resource-limited schools
generate limited_resources = 1 if school_type == 1 | school_type == 3
```

This assigns the value 1 to students in schools that are either public OR religious.

**Example: Identifying multiple types of missing data**

In Sarah's dataset, missing values were coded inconsistently in the original data. Some appear as actual missing (`.`), others as 99, and others as 999. She standardizes this:

```stata
// Recode all missing value codes to actual missing
replace income = . if income == 99 | income == 999 | missing(income)
```

This replaces income with missing if income equals 99 OR equals 999 OR is already missing. The last condition (`missing(income)`) might seem redundant, but it's included for completeness and documentation.

**Example: Flagging data quality issues**

Sarah creates a flag for observations with any data quality problems so she can review them:

```stata
// Create data quality flag
generate problem_flag = 0
replace problem_flag = 1 if age < 10 | age > 25 | missing(income) | math_score > 100
```

First she creates the flag variable set to 0 for all observations. Then she sets it to 1 for any observation with an implausible age (under 10 or over 25), missing income, or impossible test score.

#### Combining AND and OR in complex conditions

You can combine both operators in a single statement, but you must use parentheses to make your logic clear. Without parentheses, STATA evaluates conditions in a specific order that might not match your intention.

**Example: Age groups with exclusions**

Sarah wants to identify young students (under 16) OR old students (over 19) who are also enrolled in public schools:

```stata
// Students at age extremes in public schools
generate age_extreme_public = 1 if (age < 16 | age > 19) & school_type == 1
```

The parentheses ensure that STATA first evaluates "age less than 16 OR greater than 19," then applies the additional condition that school type must equal 1. Without parentheses, STATA would evaluate this as: (age < 16) OR (age > 19 AND school_type == 1), which would include all students under 16 regardless of school type.

**Example: Targeting multiple schools with specific characteristics**

Sarah needs to analyze students from two specific schools (school IDs 101 and 205) who scored below 50 on math:

```stata
// Low-performing students in schools 101 and 205
generate targeted_support = 1 if (school_id == 101 | school_id == 205) & math_score < 50
```

Again, parentheses clarify the logic: students must be in either school 101 OR school 205, AND they must have a math score below 50.

#### Important limitations

**Do not mix AND and OR without clear structure**. STATA can handle complex conditions, but they become difficult for humans to understand and verify. If you find yourself writing a condition with multiple ANDs and ORs, consider breaking it into steps:

```stata
// Instead of this complex condition:
generate complex = 1 if (age < 16 | age > 19) & (school_type == 1 | school_type == 3) & (income < 5000 | missing(income))

// Consider this step-by-step approach:
generate age_extreme = 1 if age < 16 | age > 19
generate limited_resource = 1 if school_type == 1 | school_type == 3
generate low_income = 1 if income < 5000 | missing(income)
generate complex = 1 if age_extreme == 1 & limited_resource == 1 & low_income == 1
```

The second approach is more code, but much easier to verify and debug. It also creates intermediate variables that might be useful for other analyses.

### Common conditional cleaning operations

Conditional operations appear throughout the data cleaning workflow. Here are patterns you'll use repeatedly.

#### Correcting systematic errors in subsets

Data collection errors often affect specific subgroups systematically. Conditional operations let you fix these targeted problems.

**Example: Currency conversion for specific regions**

In multi-country educational surveys, different countries report in different currencies. Sarah's dataset includes schools from three countries, each requiring different conversion to USD:

```stata
// Convert local currency to USD by country
replace income = income / 150 if country == "KG"  // Kyrgyzstan
replace income = income / 87 if country == "UZ"   // Uzbekistan
replace income = income / 430 if country == "KZ"  // Kazakhstan
```

Each replacement applies only to observations from the specified country.

**Example: Fixing data entry errors**

Sarah notices that in one district, ages were entered with an extra digit (e.g., "150" instead of "15"). She can identify these systematically:

```stata
// Fix age entry errors in district 12
replace age = age / 10 if district == 12 & age > 100
```

This divides age by 10, but only for district 12 AND only for impossible age values (greater than 100).

#### Creating category-specific variables

Often you need to create variables that differ by group or have meaning only for specific observations.

**Example: Grade-appropriate test scores**

Different tests are used for different grade levels. Sarah creates standardized score variables:

```stata
// Standardize scores by grade level
generate std_score = .
replace std_score = (math_score - 45) / 12 if grade <= 9
replace std_score = (math_score - 52) / 15 if grade >= 10 & grade < .
```

She first creates an empty variable, then fills it with different calculations depending on grade level.

**Example: School-type-specific indicators**

In Sarah's analysis, dropout risk factors differ between public and private schools. She creates a composite risk indicator with different thresholds:

```stata
// Dropout risk differs by school type
generate dropout_risk = 0
replace dropout_risk = 1 if school_type == 1 & (income < 3000 | age > 18)
replace dropout_risk = 1 if school_type == 2 & (income < 5000 | math_score < 40)
```

Public school students (type 1) are flagged if they have low income OR are overage. Private school students (type 2) are flagged if they have low income OR low test scores -- different criteria for different contexts.

#### Selective data exclusion

Sometimes you need to remove observations that don't belong in your analysis, but only under specific conditions.

**Example: Removing observations outside study parameters**

Sarah's analysis focuses on regular students, excluding those in special programs. However, she wants to keep all students from two pilot schools (IDs 78 and 92) regardless of program enrollment:

```stata
// Drop special program students except from pilot schools
drop if special_program == 1 & school_id != 78 & school_id != 92
```

This drops observations if they are in special programs AND not in school 78 AND not in school 92.

**Example: Handling extreme outliers selectively**

Extreme values might be valid in some contexts but errors in others. Sarah finds that some students reported family income over 100,000 USD -- plausible for private schools but likely errors for public schools:

```stata
// Set implausible high incomes to missing for public schools only
replace income = . if income > 100000 & school_type == 1
```

High income values remain for private schools but are set to missing for public schools.

#### Creating analytical flags and indicators

Conditional operations are essential for creating variables that identify observations needing special attention or meeting analytical criteria.

**Example: Multiple data quality flags**

Sarah creates a comprehensive data quality indicator:

```stata
// Initialize quality flag
generate data_quality_concern = 0

// Flag various quality issues
replace data_quality_concern = 1 if missing(age) | missing(gender) | missing(grade)
replace data_quality_concern = 1 if age < 10 | age > 25
replace data_quality_concern = 1 if math_score > 100 | reading_score > 100
replace data_quality_concern = 1 if income < 0 & !missing(income)

// Review flagged cases
tabulate data_quality_concern
browse if data_quality_concern == 1
```

This creates a binary indicator that equals 1 if any data quality problem exists, allowing easy filtering for review.

**Example: Eligibility determination**

Policy programs often have complex eligibility criteria. Sarah needs to identify students eligible for a support program:

```stata
// Program eligibility: low income AND (low performance OR overage)
generate eligible = 0
replace eligible = 1 if income < 5000 & (math_score < 45 | age > 18) & age < .
```

Students are eligible if they meet income criteria AND either performance or age criteria. The final `& age < .` ensures missing age values don't incorrectly qualify.

### Common mistakes with conditional operations

Conditional statements are powerful but error-prone. Here are mistakes to watch for and how to avoid them.

#### Mistake 1: Single equals instead of double equals

**The problem**: Confusing assignment (`=`) with comparison (`==`).

```stata
// WRONG: This is assignment, not comparison
generate error = 1 if school_type = 1
```

STATA will give an error message: "= invalid name." The error message isn't particularly helpful about what went wrong.

**The solution**: Always use double equals for comparisons.

```stata
// CORRECT: Double equals for comparison
generate correct = 1 if school_type == 1
```

**How to remember**: Think "equal-equal" when checking if things are equal, "equal" when making things equal.

#### Mistake 2: Forgetting about missing values

**The problem**: Not accounting for how STATA treats missing as a very large number.

```stata
// WRONG: Includes missing values!
generate overage = 1 if age >= 18
```

If `age` is missing for some observations, they will incorrectly receive `overage = 1` because `. >= 18` is true.

**The solution**: Always exclude missing explicitly when using `>=` or `>`.

```stata
// CORRECT: Excludes missing values
generate overage = 1 if age >= 18 & age < .

// ALSO CORRECT: Alternative syntax
generate overage = 1 if age >= 18 & !missing(age)
```

**How to remember**: Any time you write `>=` or `>`, ask yourself: "Could this variable be missing? If so, add the missing check."

#### Mistake 3: Forgetting to set the "else" category

**The problem**: Creating a variable conditionally but not specifying what happens to observations that don't meet the condition.

```stata
// INCOMPLETE: What about non-overage students?
generate overage = 1 if age >= 18 & age < .
```

This creates `overage = 1` for students aged 18 and above, but leaves `overage` missing for younger students. Depending on your analysis, you might want them coded as 0 instead.

**The solution**: Explicitly set the variable for all relevant cases.

```stata
// COMPLETE: Specifies both categories
generate overage = 1 if age >= 18 & age < .
replace overage = 0 if age < 18
```

Or use this one-step approach:

```stata
// ALTERNATIVE: Single command using 0/1 logic
generate overage = (age >= 18) if !missing(age)
```

This works because `(age >= 18)` evaluates to 1 if true and 0 if false.

**When missing is appropriate**: Sometimes leaving non-qualifying observations as missing is correct -- for instance, if you're creating a variable that is conceptually undefined for some observations. Document your choice in comments.

#### Mistake 4: Illogical condition combinations

**The problem**: Creating conditions that cannot possibly be true, or that don't mean what you think they mean.

```stata
// ILLOGICAL: No value can be both > 100 AND < 50
generate impossible = 1 if test_score > 100 & test_score < 50
```

No observation will ever satisfy this condition. You probably meant OR:

```stata
// CORRECT: Values that are outliers on either end
generate outlier = 1 if test_score > 100 | test_score < 50
```

**Another common error**: Misunderstanding operator precedence.

```stata
// AMBIGUOUS: What does this mean?
generate unclear = 1 if age < 16 | age > 19 & school_type == 1
```

STATA evaluates this as: `age < 16 | (age > 19 & school_type == 1)`, which includes all students under 16 regardless of school type, plus students over 19 in public schools. If you wanted students at age extremes who are also in public schools, you need:

```stata
// CLEAR: Parentheses make logic explicit
generate clear = 1 if (age < 16 | age > 19) & school_type == 1
```

**The solution**: Use parentheses to make your logic explicit, even when not strictly necessary. Future you will thank you.

#### Mistake 5: Not verifying conditional operations

**The problem**: Assuming your conditional operation worked as intended without checking.

After any conditional operation, verify the results:

```stata
// After creating a conditional variable
generate overage = 1 if age >= 18 & age < .
replace overage = 0 if age < 18

// VERIFY: Check the results
tabulate overage age
// or
tabulate overage
summarize age if overage == 1
summarize age if overage == 0
```

Cross-tabulation shows exactly how age values mapped to the new variable. Summary statistics confirm that the overage group has higher ages than the not-overage group.

#### Mistake 6: Overcomplicating conditions

**The problem**: Writing a single complex conditional statement when multiple simpler steps would be clearer and easier to debug.

```stata
// OVERCOMPLICATED: Hard to verify
generate complex_flag = 1 if (age < 16 | age > 19) & school_type == 1 & (math_score < 40 | missing(math_score)) & income < 5000 & !missing(income)
```

If this doesn't work as expected, which part is wrong? Hard to tell.

**The solution**: Break complex conditions into intermediate steps.

```stata
// CLEARER: Step by step
generate age_extreme = (age < 16 | age > 19) if !missing(age)
generate low_math = (math_score < 40) if !missing(math_score)
generate low_income = (income < 5000) if !missing(income)
generate complex_flag = 1 if age_extreme == 1 & school_type == 1 & low_math == 1 & low_income == 1
```

This is more code, but each step can be verified independently. You can also use the intermediate variables in other analyses.

#### Debugging strategy

When a conditional operation doesn't work as expected:

1. **Check your operators**: Is it `==` not `=`? Are your `&` and `|` correct?
2. **Check for missing values**: Did you exclude them where necessary?
3. **Simplify**: Test the condition with one criterion at a time
4. **Inspect specific cases**: Use `list` to see observations that should or shouldn't qualify
5. **Verify results**: Use tabulation and summary statistics to confirm the operation worked

```stata
// Example debugging workflow
// 1. Create the variable
generate test_var = 1 if age >= 18 & school_type == 1

// 2. How many observations got the value?
count if test_var == 1

// 3. Do they have the characteristics we expect?
summarize age if test_var == 1
tabulate school_type if test_var == 1

// 4. Look at a few specific cases
list student_id age school_type test_var in 1/20

// 5. Check for missing patterns
count if missing(test_var) & !missing(age) & !missing(school_type)
```

:::{table} Quick Reference: Logical Operators
:name: B.04.09.1

| Operator | Meaning | Example | True when... |
|----------|---------|---------|-------------|
| `==` | Equal to | `age == 18` | age equals 18 |
| `!=` | Not equal | `age != 18` | age is anything except 18 |
| `>` | Greater than | `age > 18` | age is more than 18 |
| `<` | Less than | `age < 18` | age is less than 18 |
| `>=` | Greater or equal | `age >= 18` | age is 18 or more |
| `<=` | Less or equal | `age <= 18` | age is 18 or less |
| `&` | AND | `age > 18 & gender == 1` | Both conditions true |
| `|` | OR | `age < 16 | age > 19` | Either condition true |
:::

:::{admonition} The Missing Value Trap
:class: warning

STATA treats missing values (`.`) as very large positive numbers. This means:

- `. > 18` is TRUE
- `. >= 18` is TRUE
- `. == .` is TRUE
- `. != 18` is TRUE

But:

- `. < 18` is FALSE
- `. <= 18` is FALSE

Always exclude missing values explicitly when using `>=` or `>`:


```stata
// WRONG
generate old = 1 if age >= 65

// RIGHT
generate old = 1 if age >= 65 & age != .
```
:::
