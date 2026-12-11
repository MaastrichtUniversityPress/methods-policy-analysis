## Combining datasets

In policy research, you will rarely work with a single dataset. Student enrollment data comes from one office, test scores from another, and school characteristics from a third source. Household surveys collect individual-level information but need to be linked with community-level infrastructure data. Understanding how to systematically combine multiple datasets is essential for comprehensive policy analysis.

STATA provides two primary commands for combining datasets: **append** for adding observations (stacking datasets vertically) and **merge** for adding variables (joining datasets horizontally). Each serves a distinct purpose and requires careful execution to ensure data integrity.

### `append`: adding observations

Use `append` when you have the same variables measured for different groups of observations. This is common when combining data from different time periods, regions, or sample groups.

**Common scenarios for append:**
- Survey data from multiple years (2019 survey + 2020 survey + 2021 survey)
- Regional datasets collected separately (northern districts + southern districts)
- Different sample groups in the same study (students + teachers surveyed separately)

:::{figure} /_static/figures/B.04.08.1.png
---
align: center
---
:::

#### Basic append syntax

```stata
use "dataset1.dta", clear
append using "dataset2.dta"
```

The first dataset (loaded with `use`) is called the master dataset. The second dataset (specified after `using`) is appended to it. You can append multiple datasets sequentially:

```stata
use "district_north.dta", clear
append using "district_south.dta"
append using "district_east.dta"
```

#### Example: combining regional school data

Imagine you are analyzing school enrollment across three districts where data was collected separately:

```stata
// Load first district
use "schools_north.dta", clear
// Contains: school_id, school_name, enrollment, teachers
// 78 observations

append using "schools_south.dta"
// Adds 91 observations

append using "schools_east.dta"
// Adds 65 observations

// Check total
count
// Should show 234 observations (78 + 91 + 65)
```

#### What happens during append

When you append datasets, STATA:
- Stacks observations from the using dataset below the master dataset
- Matches variables by name (case-sensitive)
- Creates missing values for variables that exist in only one dataset

If `district_north.dta` has a variable called `urban` but `district_south.dta` does not, all observations from the south district will have missing values for `urban`.

#### Creating source identifiers

Before appending, create an identifier showing which dataset each observation came from. This allows you to track the source of your data:

```stata
// Load and mark first district
use "schools_north.dta", clear
generate district = "North"

// Append and mark second district
append using "schools_south.dta"
replace district = "South" if district == ""

// Append and mark third district
append using "schools_east.dta"
replace district = "East" if district == ""

// Verify
tabulate district
```

#### Verification steps

After appending, always verify the operation succeeded:

```stata
// Check total observation count
count
// Should equal sum of individual datasets

// Check for unexpected variables
describe
// Any variables you didn't expect?

// Examine source distribution
tabulate district
// Do counts match what you expected?

// Look for unexpected missing values
codebook enrollment
// Are there missing values only from certain sources?
```

#### Common append problems

**Problem: variable names don't match**

If one dataset has `gender` and another has `sex`, STATA treats these as separate variables. The combined dataset will have both, with missing values where they don't overlap. Solution: rename variables to match before appending.

```stata
// In one of the datasets
use "schools_south.dta", clear
rename sex gender
save "schools_south.dta", replace
```

**Problem: variable types don't match**

If `school_id` is numeric in one dataset but string in another, append will fail or produce unexpected results. Solution: convert to same type before appending (see section 4 on variable types).

**Problem: value labels differ**

If `school_type` is coded as 1 = "Public", 2 = "Private" in one dataset but 1 = "Government", 2 = "Non-government" in another, values will combine but labels may conflict. Solution: standardize value labels before appending.

### `merge`: adding variables

Use **merge** when you have different variables for the same (or overlapping) observations. This is the most common way to build comprehensive datasets from multiple sources.

**Common scenarios for merge:**
- Individual characteristics + test scores (matched by student ID)
- Student-level data + school-level characteristics (students nested in schools)
- Household survey + community infrastructure data (households nested in communities)
- Baseline survey + follow-up survey for same participants

:::{figure} /_static/figures/B.04.08.2.png
---
align: center
---
:::

#### The critical requirement: unique identifiers

Merging requires at least one **identifier variable** (ID) that appears in both datasets and uniquely identifies observations. Without a reliable ID, you cannot merge.

Good identifiers:
- Student ID numbers (if each student has unique ID)
- Household ID codes
- School registration numbers
- Administrative unit codes (district codes, village IDs)

Poor identifiers:
- Names (spelling variations, duplicates)
- Dates alone (multiple events on same date)
- Non-unique codes

#### Types of merge

The type of merge depends on the structure of your data -- specifically, how many observations per ID value exist in each dataset.

**1:1 merge** (one-to-one)
- One observation per ID in both datasets
- Example: Student characteristics (one row per student) + Test scores (one row per student)

**m:1 merge** (many-to-one)
- Many observations per ID in master, one observation per ID in using
- Example: Students (many students per school) + School characteristics (one row per school)
- This is very common when adding group-level variables to individual-level data

**1:m merge** (one-to-many)
- One observation per ID in master, many observations per ID in using
- Less common
- Example: Household head information (one row per household) + All household members (multiple rows per household)

Choosing the correct merge type is critical. STATA will produce an error if you specify the wrong type and the data structure doesn't match.

### Merge syntax and process

The basic merge syntax specifies the merge type, the ID variable(s), and the dataset to merge:

```stata
use "master.dta", clear
merge type idvar using "using.dta"
```

#### Example: `1:1` merge

Merging student attendance data with test score data, where both are at student level:

```stata
// Load master dataset: attendance data
use "attendance.dta", clear
// Contains: student_id, days_present, days_absent
// 5,000 observations (5,000 students)

describe student_id
// Verify it uniquely identifies observations

// Merge with test scores
merge 1:1 student_id using "test_scores.dta"
// test_scores.dta contains: student_id, math_score, reading_score
// Also 5,000 observations

// Result: Combined dataset with attendance AND test scores
// Still 5,000 observations, now with 5 variables total
```

#### Example: `m:1` merge

Adding school-level characteristics to student-level data. Many students attend each school, so we have many student observations for each school observation:

```stata
// Load master dataset: student data
use "students.dta", clear
// Contains: student_id, school_id, gender, age
// 5,000 observations (5,000 students across 234 schools)

describe school_id
// This is NOT unique at student level (multiple students per school)

// Merge with school characteristics
merge m:1 school_id using "schools.dta"
// schools.dta contains: school_id, school_type, num_teachers, location
// 234 observations (234 schools)

// Result: Each student now has school characteristics attached
// Still 5,000 observations, but now includes school variables
// School characteristics are repeated for all students in same school
```

In an m:1 merge, the "many" dataset is the master (students), and the "one" dataset is the using (schools). Each school's characteristics are copied to every student in that school.

#### Example: `1:m` merge

Adding all household members to household head data:

```stata
// Load master dataset: household head information
use "household_heads.dta", clear
// Contains: household_id, head_age, head_education
// 1,200 observations (1,200 households)

// Merge with all household members
merge 1:m household_id using "all_members.dta"
// all_members.dta contains: household_id, member_id, member_age, member_gender
// 6,800 observations (6,800 individuals across 1,200 households)

// Result: Household head characteristics attached to each member
// Now 6,800 observations with both head and member information
```

#### Merging on multiple ID variables

Sometimes a single ID variable doesn't uniquely identify observations. For example, students might take multiple tests, requiring both `student_id` and `test_date` to uniquely identify each observation:

```stata
use "student_background.dta", clear
// Contains: student_id, test_date, anxiety_score, sleep_hours

merge 1:1 student_id test_date using "test_results.dta"
// test_results.dta contains: student_id, test_date, test_score

// Both ID variables must match for observations to merge
```

### The `_merge` variable

After executing a merge, STATA automatically creates a variable called `_merge` that indicates the match status of each observation. Understanding `_merge` is essential for verifying merge success.

#### `_merge` values

The `_merge` variable takes three possible values:

- **_merge == 1**: Observation appears only in master dataset (not in using)
- **_merge == 2**: Observation appears only in using dataset (not in master)
- **_merge == 3**: Observation matched (appears in both datasets)

#### Checking merge results

Immediately after merging, tabulate `_merge`:

```stata
tabulate _merge

// Example output:
     _merge |      Freq.     Percent
------------+------------------------
          1 |        134        2.68  // Master only
          2 |          0        0.00  // Using only
          3 |      4,866       97.32  // Matched
------------+------------------------
      Total |      5,000      100.00
```

#### Interpreting `_merge`

**Mostly _merge == 3 (matched)**: This is what you usually want. It means most observations in both datasets found their match.

**Some _merge == 1 (master only)**: Observations in your master dataset had no match in the using dataset.
- For 1:1 merge: Why don't these IDs appear in the using dataset? Missing data? Data collection issues?
- For m:1 merge: Why don't these students have school information? Non-existent school codes? Coding errors?

**Some _merge == 2 (using only)**: Observations in the using dataset had no match in the master dataset.
- For 1:1 merge: Why are there IDs in using that aren't in master? Extra observations? Different sample?
- For m:1 merge: Why are there schools with no students? Schools closed? Sampling design?

#### Investigating mismatches

When you have unexpected _merge values, investigate before proceeding:

```stata
// List observations that didn't match from master
list student_id school_id if _merge == 1
// Why don't these students have test scores?

// List observations that didn't match from using
list student_id math_score if _merge == 2
// Why do these test scores have no student information?

// Check for ID formatting issues
browse student_id if _merge == 1
// Do the IDs look different? Leading zeros? String vs numeric?
```

#### Example: investigating a problematic merge

```stata
merge 1:1 student_id using "test_scores.dta"

tabulate _merge
//      _merge |      Freq.     Percent
// ------------+------------------------
//           1 |      2,450       49.00  // Half didn't match!
//           2 |      2,134       42.68
//           3 |        416        8.32
// ------------+------------------------

// This is a problem. Only 8% matched!

// Investigate master dataset IDs
list student_id in 1/10
//   student_id
// 1.      ST001
// 2.      ST002
// 3.      ST003

// Investigate using dataset IDs
use "test_scores.dta", clear
list student_id in 1/10
//   student_id
// 1.         1
// 2.         2
// 3.         3

// Aha! Master has string IDs ("ST001"), using has numeric IDs (1)
// Must fix before merging (see section 8.5)
```

#### Keeping or dropping unmatched observations

After investigating, decide what to do with unmatched observations:

```stata
// Keep only matched observations
keep if _merge == 3

// Keep master observations (matched or not)
keep if _merge == 1 | _merge == 3

// Keep all observations
// (do nothing, keep everything)
```

Document your decision in comments:

```stata
// Merge resulted in 134 students without test scores (absent on test day)
// Keeping these students in dataset for enrollment analysis
// They will have missing values for test score variables
keep if _merge == 1 | _merge == 3
```

#### Cleaning up `_merge`

Before doing another merge, you must drop the `_merge` variable:

```stata
drop _merge
```

If you try to merge again without dropping `_merge`, STATA will produce an error because it tries to create `_merge` but the variable already exists.

For sequential merges:

```stata
// First merge
merge 1:1 student_id using "test_scores.dta"
tabulate _merge
drop _merge

// Second merge
merge m:1 school_id using "school_characteristics.dta"
tabulate _merge
drop _merge
```

### Common merge problems

Merge operations frequently encounter problems. Recognizing and solving these issues is a key data preparation skill.

#### Problem 1: ID variables have different types

The most common merge problem: ID is string in one dataset, numeric in another.

```stata
// Attempt merge
merge 1:1 student_id using "test_scores.dta"

// Check results
tabulate _merge
// All _merge == 1 or _merge == 2 (nothing matched!)

// Investigate
describe student_id
// master: str5 (string)

use "test_scores.dta", clear
describe student_id
// using: int (numeric)
```

**Solution**: Convert both to the same type before merging. Usually convert numeric to string (preserves leading zeros if present):

```stata
// In master dataset
use "students.dta", clear
describe student_id
// string, good

// In using dataset
use "test_scores.dta", clear
tostring student_id, replace
save "test_scores.dta", replace

// Now merge
use "students.dta", clear
merge 1:1 student_id using "test_scores.dta"
tabulate _merge
// Should see successful matches
```

#### Problem 2: ID formatting differs

Even when both IDs are the same type, formatting can prevent matching:

```stata
// Master has: "001", "002", "003"
// Using has: "1", "2", "3"
// These won't match!

// Master has: "ST-001"
// Using has: "ST001"
// These won't match!
```

**Solution**: Standardize formatting before merging. For numeric IDs converted to string with leading zeros:

```stata
// Pad with zeros
generate student_id_new = string(student_id, "%03.0f")
// Converts 1 → "001", 2 → "002", etc.

drop student_id
rename student_id_new student_id
```

For string formatting issues, use string functions:

```stata
// Remove hyphens
replace student_id = subinstr(student_id, "-", "", .)

// Remove spaces
replace student_id = subinstr(student_id, " ", "", .)
```

#### Problem 3: ID variable not unique

STATA will report an error if you specify a merge type that requires unique IDs but the ID variable has duplicates:

```stata
merge 1:1 student_id using "test_scores.dta"
// Error: variable student_id does not uniquely identify observations in master
```

**Diagnosis**: Check for duplicates:

```stata
duplicates report student_id
// Shows: # of observations, # of duplicates

duplicates list student_id
// Lists the duplicate IDs
```

**Solution 1**: Identify what makes observations unique. Perhaps you need multiple ID variables:

```stata
// Maybe students took multiple tests
duplicates list student_id
// Shows student 1001 appears twice

list student_id test_date test_subject if student_id == 1001
//   student_id   test_date   test_subject
// 1.      1001   2021-05-15          Math
// 2.      1001   2021-06-20       Reading

// Solution: merge on both student_id and test_date
merge 1:1 student_id test_date using "test_scores.dta"
```

**Solution 2**: Remove duplicates if they are errors:

```stata
// If duplicates are genuine errors (data entry mistakes)
duplicates tag student_id, generate(dup)
browse if dup > 0
// Examine duplicates, determine which to keep

duplicates drop student_id, force
// Keeps first occurrence, drops rest (use cautiously!)
```

#### Problem 4: No observations match

Sometimes a merge completes without errors, but `_merge` shows no matches:

```stata
merge m:1 school_id using "schools.dta"

tabulate _merge
//      _merge |      Freq.
// ------------+-------------
//           1 |      5,000  // All master only
//           2 |        234  // All using only
//           3 |          0  // No matches!
```

**Diagnosis**: Examine ID values in both datasets:

```stata
// Look at master school IDs
tabulate school_id
// Shows: 1, 2, 3, 4, ...

// Look at using school IDs
use "schools.dta", clear
list school_id in 1/10
// Shows: "SCH001", "SCH002", "SCH003", ...

// Problem: numeric vs string IDs with different formats
```

**Solution**: Fix ID formatting to match exactly (see Problems 1 and 2 above).

#### Problem 5: Merge type error

Specifying the wrong merge type produces an error:

```stata
// Attempting 1:1 merge when data is actually m:1
merge 1:1 school_id using "schools.dta"
// Error: variable school_id does not uniquely identify observations in master

// This is correct: many students per school
merge m:1 school_id using "schools.dta"
```

**Solution**: Think carefully about your data structure:
- How many observations per ID in master?
- How many observations per ID in using?
- Choose merge type accordingly

#### Merge troubleshooting workflow

When a merge fails or produces unexpected results:

1. **Check ID types**: `describe idvar` in both datasets
2. **Check ID values**: `list idvar in 1/20` in both datasets
3. **Check for duplicates**: `duplicates report idvar` in both datasets
4. **Verify merge type**: Think through data structure (1:1, m:1, or 1:m?)
5. **Tabulate _merge**: Understand match pattern
6. **Investigate mismatches**: `list` observations where `_merge != 3`
7. **Document findings**: Explain in do-file comments what you discovered

:::{figure} /_static/figures/B.04.08.3.png
---
align: center
---
:::

#### Best practices for successful merging

**Before merging**:
- Verify ID variables exist in both datasets
- Check that ID types match (`describe`)
- Confirm ID values are in same format
- Verify IDs are unique (if using 1:1 or m:1 from using dataset)
- Create backup of datasets before modifying

**During merging**:
- Use clear, informative variable names for IDs
- Add comments explaining what you're merging and why
- Execute merge and immediately check results

**After merging**:
- Always `tabulate _merge`
- Investigate any unexpected mismatches
- Decide whether to keep or drop unmatched observations
- Document decisions in do-file comments
- Drop `_merge` before next merge

**In do-file**:
```stata
/*** MERGE STUDENT TEST SCORES ***/

// Merge test scores (1:1 student level)
// Source: district_testing_2021.dta
// ID: student_id (unique in both datasets)

merge 1:1 student_id using "district_testing_2021.dta"

// Check merge results
tabulate _merge
// Result: 4,866 matched (97.3%)
//         134 students in master only (absent on test day)
//         0 test scores in using only

// Keep all students (matched and master-only)
// Students without test scores will have missing values for test variables
drop _merge

// Verify
count
// 5,000 students total
```

Systematic data combination through append and merge allows you to build comprehensive datasets from multiple sources. The key is careful attention to identifiers, thorough verification of results, and complete documentation of decisions. When you encounter problems -- and you will -- work through them systematically rather than skipping verification steps. The time invested in careful merging prevents analysis errors that could undermine your policy conclusions.

