## Recoding variables

You have learned to create entirely new variables from scratch using `generate`. But often you need to transform an existing variable into a different form -- collapsing a continuous measure into categories, simplifying many categories into fewer ones, or creating binary indicators from multi-category variables. These transformations require **recoding**, one of the most common operations in data preparation for policy analysis.

Recoding is particularly important when preparing data for policy targeting. A government program might provide child benefits to households with children under five years old, elderly pensions to those 60 and above, or educational subsidies to youth aged 15 to 24. Your raw data contains exact ages, but policy design requires age categories. Similarly, detailed occupation codes might need simplification into "employed" versus "unemployed" for labor market analysis, or multiple education levels might collapse into "completed secondary" versus "not completed" for program eligibility.

This section teaches you to recode variables systematically, label your categories clearly, and verify your recoding succeeded.

### When and why to recode variables

**Recoding** transforms the values of an existing variable according to rules you specify. Unlike `generate`, which creates variables from scratch, `recode` takes an existing variable and reassigns its values to new categories or codes.

You will recode variables in these common situations:

**Creating categories from continuous variables**: Policy analysis rarely uses raw continuous measures. Instead, you create analytically or programmatically meaningful groups. Age becomes "children," "working-age adults," and "elderly." Income becomes quintiles or deciles. Years of education become "no education," "primary," "secondary," and "tertiary."

**Simplifying complex categorical variables**: Survey data often contains excessive detail. A variable might distinguish 15 different occupations, but your analysis needs only "agricultural" versus "non-agricultural" workers. Or a health survey might record 20 specific illness types, but you need just "chronic" versus "acute" conditions.

**Creating binary indicators from categorical variables**: Many analyses require yes/no variables. You might create a "tertiary education" dummy from a variable with multiple education levels, or an "employed" indicator from detailed employment status codes.

**Grouping rare responses**: When a categorical variable has some values appearing very infrequently, you often combine these rare categories. For instance, if surveying household composition and finding only three polygamous households among 5,000, you might recode these together with "other" household structures rather than treating them as a separate category.

**Standardizing inconsistent coding**: Sometimes different survey waves code the same concept differently, or you merge datasets where "yes" is coded as 1 in one dataset but 2 in another. Recoding harmonizes these inconsistencies.

Consider a practical example from social protection policy. Tanzania's social protection system includes multiple programs targeting different demographic groups: the Tanzania Social Action Fund (TASAF) provides support to vulnerable households, the Community Health Fund serves different age groups, and various programs target orphans, elderly, and people with disabilities {cite:p}`worldbank2024tasaf`. To analyze program coverage and identify gaps, you need to categorize the population according to program eligibility criteria. Your LSMS dataset contains exact ages, but the programs work with age categories. You must recode.

### The `recode` command: basic syntax

The `recode` command follows this structure:

```stata
recode oldvar (rule1) (rule2) (rule3), generate(newvar)
```

Each rule specifies how to transform old values into new ones. The `generate()` option creates a new variable rather than overwriting the original -- **always use this option**. You cannot recover your original data if you recode without `generate()`, and you may later need the original values for verification or alternative analyses.

**Recoding rules** can take several forms:

**Single value transformation**: `(1=1)` keeps value 1 as 1, while `(1=2)` changes all 1s to 2s.

**Range transformation**: `(1/5=1)` assigns value 1 to everything from 1 through 5. The `/` indicates a continuous range.

**List transformation**: `(1 3 5=1)` assigns value 1 to observations coded 1, 3, or 5 (not a continuous range).

**Special values**: `(nonmissing=1)` assigns 1 to all non-missing values. `(missing=.)` ensures missing values remain missing. `(else=.)` assigns missing to all values not mentioned in other rules.

Let's see a simple example. Suppose you have a variable indicating number of meals eaten yesterday, ranging from 0 to 4. For food security analysis, you want to create a binary indicator of food insecurity (fewer than two meals):

```stata
recode meals_yesterday (0/1=1) (2/max=0), gen(food_insecure)
```

This creates `food_insecure` coded as 1 for households eating zero or one meal, and 0 for those eating two or more meals. The keyword `max` means "the maximum value in the data," so you don't need to know the exact upper limit.

But there's a problem with this code. Can you identify it?

The variable `food_insecure` now exists, but when you tabulate it, you see only numbers: 0 and 1. Anyone reading your results -- including you in three months -- won't immediately know what these numbers mean. You must add value labels.

### Recoding with value labels

Professional data analysis requires self-documenting data. When you create categories through recoding, label them immediately -- **within the same command**. The `recode` command allows you to specify labels directly in each recoding rule:

```stata
recode oldvar (rule1 "Label for category 1") (rule2 "Label for category 2"), gen(newvar)
```

Returning to our food security example, the properly labeled version looks like this:

```stata
recode meals_yesterday (0/1=1 "Food insecure") (2/max=0 "Food secure"), gen(food_insecure)
```

Now when you tabulate the variable, STATA displays meaningful labels rather than just numbers:

```stata
tabulate food_insecure
```

Output:
```
  food_insecure |      Freq.     Percent
----------------+----------------------
   Food secure  |      8,234       89.12
 Food insecure  |      1,005       10.88
----------------+----------------------
          Total |      9,239      100.00
```

This is immediately interpretable. Anyone can understand your results without checking documentation.

:::{container} placeholder
STATA **tabulate output** with and without value labels.
:::

The general pattern is: `(values = newcode "Label text")`. The label must appear in quotation marks, and you can use spaces and descriptive text. Make labels clear and concise -- they appear in all your output tables.

### Comprehensive example: Age categories for social protection targeting

Let's work through a complete, realistic example using Tanzania LSMS data. You are analyzing social protection program coverage and need to categorize household members according to policy-relevant age groups. Tanzania's social protection system includes programs targeting:

- Children under five (early childhood health and nutrition programs)
- School-age children 5 to 14 years (education support)
- Youth 15 to 24 years (skills training and employment programs)
- Working-age adults 25 to 59 years (productive inclusion programs)
- Elderly 60+ years (social pensions and elderly care)

Source: {cite:p}`worldbank2024tasaf,un2023tanzania`

Your LSMS dataset contains a variable `age` recording each household member's age in completed years. You need to create `age_category` that assigns each person to the appropriate program targeting group.

#### Step 1: Inspect the original variable

Before recoding any variable, always examine it carefully:

```stata
// Load Tanzania LSMS individual-level data
use "tza_lsms_individual.dta", clear

// Check the age variable
codebook age
```

The `codebook` output shows you:
- **Type**: Numeric (byte)
- **Range**: 0 to 98 years
- **Unique values**: 99
- **Missing values**: 23 observations (0.15%)
- **Mean**: 22.3 years
- **Distribution**: Median 18 years, 25th percentile 8 years, 75th percentile 35 years

You also see that the data contains plausible values -- ages range from newborns to elderly, with no impossible values like 150 or negative numbers. The small number of missing values (23 out of 15,234 individuals) is manageable.

#### Step 2: Plan your recoding rules

Based on the policy categories, you plan these transformations:

- Ages 0 to 4 → Category 1 "Under 5"
- Ages 5 to 14 → Category 2 "School-age (5-14)"
- Ages 15 to 24 → Category 3 "Youth (15-24)"
- Ages 25 to 59 → Category 4 "Working-age (25-59)"
- Ages 60 to maximum → Category 5 "Elderly (60+)"
- Missing ages → Remain missing

Note the careful attention to boundaries. A four-year-old falls in "Under 5," while a five-year-old starts "School-age." This matches how age eligibility typically works in education programs -- children enter primary school at age five.

#### Step 3: Execute the recode command

Write the complete recode command with labels:

```stata
recode age ///
    (0/4=1 "Under 5") ///
    (5/14=2 "School-age (5-14)") ///
    (15/24=3 "Youth (15-24)") ///
    (25/59=4 "Working-age (25-59)") ///
    (60/max=5 "Elderly (60+)"), ///
    gen(age_category)
```

The `///` allows you to continue the command across multiple lines, making it easier to read. This is particularly useful for complex recoding with many categories.

STATA executes the command and reports:

```
(15211 differences between age and age_category)
```

This tells you that 15,211 observations had their values changed from the original `age` to the new `age_category`. Since you have 15,234 total observations and 23 missing values, you expect 15,211 non-missing observations to be recoded. The numbers match -- a good sign.

#### Step 4: Verify the recoding succeeded

**Never assume your recode worked correctly.** Always verify. Use three verification strategies:

**Verification 1: Tabulate the new variable**

```stata
tabulate age_category
```

Output:
```
           age_category |      Freq.     Percent
------------------------+----------------------
                Under 5 |      2,145       14.08
     School-age (5-14)  |      3,892       25.54
        Youth (15-24)   |      2,567       16.85
  Working-age (25-59)   |      5,834       38.29
        Elderly (60+)   |        773        5.07
------------------------+----------------------
                  Total |     15,211       99.85
```

This shows you the distribution across categories. You can assess whether it makes demographic sense. In Tanzania, you'd expect a young population (it has a median age around 18 years), so seeing large percentages in the younger categories is appropriate. The 5% elderly matches Tanzania's demographic profile.

But notice something: the total is 15,211, not 15,234. Where are the 23 missing observations?

```stata
tabulate age_category, missing
```

Adding the `, missing` option shows:

```
           age_category |      Freq.     Percent
------------------------+----------------------
                Under 5 |      2,145       14.08
     School-age (5-14)  |      3,892       25.54
        Youth (15-24)   |      2,567       16.85
  Working-age (25-59)   |      5,834       38.29
        Elderly (60+)   |        773        5.07
                      . |         23        0.15
------------------------+----------------------
                  Total |     15,234      100.00
```

Perfect. The 23 missing values in `age` remained missing in `age_category`. This is correct behavior.

**Verification 2: Cross-tabulate old and new variables**

The most thorough verification is a cross-tabulation showing exactly how old values mapped to new categories:

```stata
tabulate age_category age
```

This produces a large table (99 columns for each unique age value), which may be overwhelming. Instead, use a more focused check:

```stata
// Check the boundaries specifically
tabulate age_category age if age >= 4 & age <= 6
```

Output:
```
                       |          age
          age_category |         4          5          6 |     Total
-----------------------+---------------------------------+---------
               Under 5 |       156          0          0 |       156
    School-age (5-14)  |         0        152        148 |       300
-----------------------+---------------------------------+---------
                 Total |       156        152        148 |       456
```

Excellent! All four-year-olds went to "Under 5," while all five- and six-year-olds went to "School-age (5-14)." The boundary between categories worked correctly.

Check another boundary:

```stata
tabulate age_category age if age >= 59 & age <= 61
```

Output:
```
                       |          age
          age_category |        59         60         61 |     Total
-----------------------+---------------------------------+---------
  Working-age (25-59)  |        87          0          0 |        87
        Elderly (60+)  |         0         42         38 |        80
-----------------------+---------------------------------+---------
                 Total |        87         42         38 |       167
```

Again, perfect. The 59-year-olds stayed in "Working-age," while those 60 and above became "Elderly."

**Verification 3: Summary statistics comparison**

Check that the number of observations matches expectations:

```stata
// Count non-missing in original variable
count if !missing(age)
// 15,211

// Count non-missing in new variable
count if !missing(age_category)
// 15,211
```

They match. All non-missing ages became non-missing categories.

You can also verify the value labels applied correctly:

```stata
label list age_category
```

Output:
```
age_category:
           1 Under 5
           2 School-age (5-14)
           3 Youth (15-24)
           4 Working-age (25-59)
           5 Elderly (60+)
```

The labels are exactly as you specified.

#### Step 5: Document your recoding decision

In your do-file, add comments explaining the recoding:

```stata
/*** Creating age categories for social protection analysis ***/

// Age categories based on Tanzania social protection program targeting:
// - Under 5: Early childhood programs (health, nutrition)
// - 5-14: School-age (education support)
// - 15-24: Youth (skills training, employment)
// - 25-59: Working-age adults (productive inclusion)
// - 60+: Elderly (social pensions)
// Source: World Bank TASAF program documentation

recode age ///
    (0/4=1 "Under 5") ///
    (5/14=2 "School-age (5-14)") ///
    (15/24=3 "Youth (15-24)") ///
    (25/59=4 "Working-age (25-59)") ///
    (60/max=5 "Elderly (60+)"), ///
    gen(age_category)

// Verification: Cross-check boundaries
tabulate age_category age if age >= 4 & age <= 6
tabulate age_category age if age >= 59 & age <= 61
tabulate age_category, missing
```

This documentation serves multiple purposes:
- Future you remembers why these specific boundaries were chosen
- Collaborators understand the categorization logic
- The analysis is replicable -- someone else can verify your decisions
- You can justify the categories if questioned by stakeholders

### Common recoding patterns for policy analysis

Beyond age categories, you will frequently recode these types of variables:

#### Education level

Education data often arrives with detailed categories (none, some primary, completed primary, some secondary, completed secondary, tertiary, post-graduate). For many policy analyses, you need simpler groupings:

```stata
// Simplify to basic education categories
recode education_level ///
    (0=1 "No education") ///
    (1/2=2 "Some primary") ///
    (3/4=3 "Primary completed") ///
    (5/6=4 "Secondary") ///
    (7/8=5 "Tertiary or higher"), ///
    gen(educ_simple)
```

Or create a binary indicator for policy targeting:

```stata
// Create indicator for "completed secondary or higher"
recode education_level ///
    (0/6=0 "Less than secondary") ///
    (7/8=1 "Secondary or higher"), ///
    gen(secondary_plus)
```

#### Employment status

Labor force surveys distinguish many employment states (employed full-time, employed part-time, self-employed, unemployed actively seeking, unemployed not seeking, student, retired, homemaker, unable to work). For labor market analysis, you often need just employed versus unemployed:

```stata
recode employment_status ///
    (1/3=1 "Employed") ///
    (4/5=0 "Unemployed") ///
    (6/9=.), ///
    gen(employed)
```

Note that students, retired persons, and homemakers are set to missing (`.`) rather than coded as unemployed, because they are not in the labor force. This distinction matters for calculating unemployment rates.

#### Household size

Household composition affects per capita calculations and program targeting. You might create size categories:

```stata
recode hh_size ///
    (1/2=1 "Small (1-2)") ///
    (3/5=2 "Medium (3-5)") ///
    (6/max=3 "Large (6+)"), ///
    gen(hh_size_cat)
```

#### Income or consumption quintiles

Welfare targeting often uses quintiles (dividing the population into five equal groups from poorest to richest). While you can use `recode` for this, STATA provides a specialized command `xtile` that's better suited:

```stata
// Create consumption quintiles
xtile consumption_quintile = consumption_pc, nquantiles(5)

// Label the quintiles
label define quint_lb 1 "Poorest" 2 "Poor" 3 "Middle" 4 "Rich" 5 "Richest"
label values consumption_quintile quint_lb
```

This isn't recoding, but achieves a similar categorization goal.

### Common mistakes and how to avoid them

**Mistake 1: Forgetting the `generate()` option**

```stata
// WRONG -- overwrites original variable!
recode age (0/17=1) (18/59=2) (60/max=3)

// CORRECT -- creates new variable
recode age (0/17=1) (18/59=2) (60/max=3), gen(age_group)
```

Without `generate()`, the original `age` variable is destroyed and replaced with category codes. You cannot verify your recoding, and you've lost information you might need later.

**Mistake 2: Overlapping ranges**

```stata
// WRONG -- overlapping!
recode age (0/18=1 "Youth") (18/65=2 "Adult") (65/max=3 "Elderly"), gen(age_cat)
```

Where does 18 go? Where does 65 go? STATA will use the first rule that matches, so 18 becomes "Youth" and 65 becomes "Adult." But this may not be what you intended, and it creates ambiguity. Be explicit about boundaries:

```stata
// CORRECT -- clear boundaries
recode age (0/17=1 "Youth") (18/64=2 "Adult") (65/max=3 "Elderly"), gen(age_cat)
```

**Mistake 3: Forgetting missing values**

```stata
// Check how missing values are handled
recode age (0/17=1) (18/64=2) (65/max=3), gen(age_group)
```

What happens to missing ages? By default, `recode` leaves missing values as missing, which is usually what you want. But if you're not careful with your rules, you might accidentally recode missing values:

```stata
// WRONG if you have missing values
recode age (min/17=1) (18/64=2) (65/max=3), gen(age_group)
```

The `min` keyword includes missing values in STATA (remember, missing values are treated as very large numbers). Instead use explicit numbers or verify missing values remain missing:

```stata
// After recoding, always check
tabulate age_group, missing
```

**Mistake 4: Not verifying the recode**

You wrote the command. STATA executed it without errors. You assume it worked. This is dangerous. Always verify using cross-tabulation:

```stata
// Always verify
tabulate new_var old_var
```

Spot-check critical boundaries. Ensure the recoding produced the distribution you expect.

**Mistake 5: Inconsistent labeling**

```stata
// Unclear labels
recode age (0/17=1 "1") (18/64=2 "2") (65/max=3 "3"), gen(age_group)
```

These labels add nothing. The label "1" for code 1 provides no information. Use descriptive labels:

```stata
// Clear labels
recode age (0/17=1 "Under 18") (18/64=2 "18-64") (65/max=3 "65 and over"), gen(age_group)
```

### When recoding choices matter for analysis

The categories you create through recoding are **analytical decisions**, not just technical operations. These decisions can affect your results and conclusions.

Consider age categorization for analyzing education policy. You could defensibly create several different category schemes:

**Option A: Five-year age bands**
```stata
recode age (5/9=1) (10/14=2) (15/19=3) (20/24=4), gen(age_band)
```

**Option B: Education cycle alignment**
```stata
recode age (5/12=1 "Primary age") (13/18=2 "Secondary age") (19/24=3 "Tertiary age"), gen(age_educ)
```

**Option C: Policy program alignment**
```stata
recode age (5/10=1 "Early primary") (11/14=2 "Late primary") (15/17=3 "Secondary") (18/max=4 "Post-secondary"), gen(age_policy)
```

Each creates different groups and could lead to different findings. There is no single "correct" choice -- the appropriate categorization depends on your research question and policy context. You must:

1. **Justify your categories**: Explain why you chose specific boundaries
2. **Consider sensitivity**: Would different reasonable boundaries change your conclusions?
3. **Align with policy**: Use categories that match real program eligibility when possible
4. **Report your choices**: Document the categorization in your analysis

In the Tanzania social protection example earlier, we used specific age boundaries (0-4, 5-14, 15-24, 25-59, 60+) because these match actual program targeting criteria. Someone analyzing the same data for demographic research might use different categories (0-14, 15-64, 65+) following standard demographic conventions. Both are valid for their purposes.

### Advanced recoding: Using conditions

Sometimes you need to recode based on multiple variables, not just the one being recoded. While `recode` itself only operates on a single variable, you can combine it with conditional logic:

```stata
// First, use recode for basic categorization
recode age (0/17=1 "Minor") (18/max=2 "Adult"), gen(age_status)

// Then use replace with conditions to refine
replace age_status = 3 if age >= 65 & age < .
label define age_status_lb 1 "Minor" 2 "Adult" 3 "Elderly", modify
label values age_status age_status_lb
```

Or you might need different recoding rules for different groups:

```stata
// Create base employment categories
recode employment (1/3=1 "Employed") (4=2 "Unemployed") (5/7=3 "Inactive"), gen(emp_status)

// But reclassify students differently
replace emp_status = 4 if student == 1
label define emp_lb 1 "Employed" 2 "Unemployed" 3 "Inactive" 4 "Student", modify
label values emp_status emp_lb
```

This combines the power of `recode` for straightforward transformations with the flexibility of `replace` and `if` conditions for complex cases.

### Preserving recoding reproducibility

Your recoding decisions should be completely reproducible. Anyone (including you in six months) should be able to re-create your categorical variables exactly. This requires:

**Complete documentation in do-files**:
```stata
// Never recode using point-and-click menus
// Always write commands in do-files with comments explaining decisions
```

**Clear comments about rationale**:
```stata
// Age categories based on Tanzania education system structure:
// Ages 7-13: Primary school (Standard 1-7)
// Ages 14-17: Lower secondary (Form 1-4)
// Ages 18-19: Upper secondary (Form 5-6)
// Source: Tanzania Ministry of Education policy documents
```

**Verification built into workflow**:
```stata
// After recoding, always include verification
recode age (7/13=1 "Primary age") (14/17=2 "Lower secondary") (18/19=3 "Upper secondary"), gen(school_level)
tabulate school_level age if age >= 6 & age <= 20
```

**Version control for decisions**:
If you change your recoding approach, keep the old code commented out so you have a record:

```stata
// Original categorization (2024-01-15):
// recode age (0/14=1) (15/64=2) (65/max=3), gen(age_cat)

// Revised categorization (2024-02-03):
// Changed to match TASAF program targeting criteria
recode age (0/4=1) (5/14=2) (15/24=3) (25/59=4) (60/max=5), gen(age_cat)
```

This documents that you made a deliberate change and why.

