# Chapter summary and connections

This chapter taught you to transform messy, unusable data into clean, analysis-ready datasets through systematic data preparation. You learned that data cleaning is not a detour from "real" analysis -- it is essential analysis work that determines whether your conclusions will be valid and your policy recommendations sound.

## Core principles

Three principles should guide all your data preparation work:

**Never modify original data**. Keep raw data files completely untouched. Save all cleaned versions with new names. If something goes wrong, you can always return to the starting point. Your raw data is a primary source that must be preserved.

**Document everything**. Every decision -- renaming variables, recoding values, handling missing data, merging datasets -- must be explained in your do-file with comments that explain not just what you did, but why. Future readers, including future you, must be able to understand and justify every choice.

**Check your work systematically**. After every transformation, verify the result using `browse`, `tabulate`, `summarize`, or `codebook`. Never assume a command worked as expected. Most errors are caught through verification, not through error messages.

## The systematic workflow

Data cleaning follows a ten-step workflow that you should adapt to every dataset:

1. **Import** your data into STATA
2. **First inspection** using `browse`, `describe`, and `count`
3. **Rename and label** variables for clarity and consistency
4. **Type check and fix** to ensure numeric variables are numeric, strings are strings
5. **Deep inspection** with `codebook` to understand what variables actually contain
6. **Create variables** through transformations and calculations
7. **Recode** to create categories from continuous variables or simplify complex categories
8. **Handle missing values** explicitly and transparently
9. **Combine data** through append (adding observations) or merge (adding variables)
10. **Final verification** before saving

At each step, you verify the transformation worked correctly. This systematic approach prevents errors from propagating through your analysis.

## Essential skills mastered

### Inspection and understanding

Before cleaning any dataset, you learned to inspect it systematically. The `describe` command reveals variable types and labels. The `codebook` command shows what variables actually contain -- range, unique values, examples, missing values, and distributions. Visual inspection using `browse` identifies string variables (red text) versus numeric variables (black text) and labeled numeric variables (blue text).

This inspection phase reveals problems: cryptic variable names, incorrect types, inconsistent missing value codes, formatting issues, and merge challenges. You learned to document these findings as a cleaning plan.

### Renaming and labeling

Clear, consistent variable names improve workflow and reduce errors. You learned to rename variables immediately after import using `rename`, following conventions like lowercase with underscores and consistent prefixes for related variables.

Variable labels (up to 80 characters) make output self-explanatory. Value labels attach meaning to numeric codes, enabling you to store categorical variables efficiently as numbers while displaying them meaningfully as text. The two-step process -- `label define` to create the label set, then `label values` to apply it -- allows label reuse across multiple variables.

### Variable types and conversion

Understanding the distinction between numeric and string variables is fundamental. Numeric variables enable mathematical operations and statistical procedures. String variables store text but cannot be analyzed numerically, even when they contain numbers.

You learned three conversion commands: `destring` converts numeric strings to true numeric variables, `tostring` converts numbers to strings (mainly for ID variables), and `encode` converts categorical strings to labeled numeric variables. Each serves specific purposes in preparing analysis-ready data.

The critical insight: value labels (numeric variables displaying as text in blue) differ fundamentally from string variables (actual text in red). Understanding this distinction prevents costly errors.

### Creating new variables

Policy analysis requires creating derived variables from raw data: per capita measures, age categories, indicators, indices. You learned to use `generate` for creating variables, `replace` for modifying them, and `egen` for extended functions like group statistics.

The chapter emphasized the missing value trap: STATA treats `.` (missing) as a very large positive number. This means `age >= 65` includes missing ages unless you explicitly exclude them with `& age < .` or `& !missing(age)`. This single habit prevents countless silent errors.

### Recoding variables

The `recode` command transforms existing variables into new forms -- creating categories from continuous variables, simplifying complex categories, or creating binary indicators. You learned to always use the `generate()` option to preserve original variables, to include value labels in the recoding command itself, and to verify results through cross-tabulation.

Recoding represents analytical decisions, not just technical operations. The categories you create can affect your results and conclusions. Document your choices clearly and verify they align with policy-relevant categories.

### Handling missing values

Missing data is inevitable. You learned to identify missing values using `codebook` and `count if missing()`, to understand why data might be missing (MCAR, MAR, or MNAR), and to make transparent decisions about how to handle missingness.

Three main strategies emerged: leave values as missing (listwise deletion), explicitly delete incomplete observations, or use extended missing values (`.a`, `.b`, etc.) to distinguish different reasons for missingness. Imputation techniques exist but require assumptions beyond this introductory treatment.

The ethical obligation: always report how missing values affected your sample. Transparency about data limitations builds trust in findings.

### Combining datasets

Policy research rarely relies on single datasets. You learned two fundamental combination operations:

**Append** stacks observations vertically when you have the same variables for different groups (multiple years, regions, or sample groups). Verification requires checking total observation counts and examining variable consistency across datasets.

**Merge** joins datasets horizontally when you have different variables for the same or overlapping observations. Merge requires unique identifiers and careful specification of merge type (1:1, m:1, or 1:m). The `_merge` variable shows match status and must always be examined before proceeding.

Common merge problems -- ID type mismatches, formatting differences, non-unique IDs, or no matches -- require systematic troubleshooting. The chapter provided strategies for diagnosing and solving each problem.

### Conditional operations

The `if` statement restricts commands to specific observations. You learned logical operators (`==`, `!=`, `>`, `<`, `>=`, `<=`) for comparisons, `&` for combining conditions that must all be true, and `|` for conditions where any can be true.

Conditional operations enable targeted data cleaning: fixing errors for specific subgroups, creating category-specific variables, excluding observations selectively, and creating analytical flags. The chapter emphasized using parentheses to make complex conditions clear and always verifying conditional operations succeeded.

### Documentation and replicability

The chapter concluded by connecting data preparation to scientific standards. Replicability -- others should be able to reproduce your results given your data and code -- is fundamental to research integrity. The Reinhart-Rogoff debt crisis case demonstrated the consequences when undocumented errors go undetected.

You learned to write professional do-files with five essential components: a header with project information, a setup section, clear section headers, comments explaining decisions (why, not just what), and verification after changes. The replicability checklist provides a tool for testing whether your work meets professional standards.

## What this chapter skipped

This chapter focused on foundational data preparation skills applicable to datasets of typical size (thousands to tens of thousands of observations). A planned section on "Modern Challenges: Big Data and AI Ethics" was not included in the final chapter. Topics such as handling datasets too large for memory, distributed computing approaches, automated data cleaning with machine learning, and ethical considerations in algorithmic data preparation are important but beyond the scope of an introductory treatment focused on manual, transparent data cleaning processes.

For the datasets you will encounter in most policy research contexts -- household surveys, administrative records, program evaluation data -- the systematic workflow presented in this chapter provides the foundation you need.

## Connections to upcoming chapters

The skills from this chapter are prerequisite for everything that follows in Part B:

**Chapter B.5 (Descriptive Statistics)** builds directly on clean, well-prepared data. Summary statistics are only meaningful when variables have correct types, appropriate labels, and documented handling of missing values. The work you do in B.4 determines whether descriptive statistics in B.5 will be accurate and interpretable.

**Chapter B.6 (Data Visualization)** requires properly labeled data. Variable labels become axis labels. Value labels become legend entries. Categories created through recoding determine how data can be visualized. Without the preparation from B.4, creating clear, publication-quality graphs is nearly impossible.

**Chapter B.7 (Sampling Distribution)** introduces inference from sample to population. Valid inference requires properly handled missing values, correctly merged datasets, and transparent documentation of sample construction. The decisions you make in B.4 -- which observations to exclude, how to handle missing values, how to combine data sources -- directly affect the generalizability of findings in B.7.

**Chapter B.8 (Estimation and Hypothesis Testing) and B.9 (Linear Regression)** apply advanced statistical techniques. These analyses fail silently when data is improperly prepared. String variables cannot appear in regressions. Missing values handled incorrectly bias estimates. Merged datasets with undetected problems produce nonsense results. The rigor of B.4 makes the analyses in B.8-B.9 trustworthy.

**Throughout Part B and beyond**, you will return repeatedly to the principles from this chapter. Every analysis begins with data preparation. Every finding rests on the foundation of clean, well-documented data. The professional standards for systematic workflow, comprehensive documentation, and complete replicability that you learned here apply to all quantitative policy research.

## Final reflection

Data preparation is where research integrity is won or lost. Errors made during cleaning -- incorrect type conversions, mishandled missing values, failed merges, undocumented decisions -- can invalidate all subsequent analysis. But systematic data cleaning, done carefully and documented thoroughly, creates a foundation that supports valid inference and defensible policy recommendations.

You have learned not just commands, but a professional approach to data preparation. The systematic workflow, the principle of never modifying original data, the habit of verification after every transformation, the commitment to documentation -- these practices distinguish rigorous research from amateur work.

As you move forward in Part B, remember: clean data is not a means to an end. It is the foundation on which everything else rests. The 60 percent of time that data scientists spend on preparation is time invested in ensuring that the analysis that follows can be trusted.

You now have the skills to transform any messy dataset into analysis-ready form. Use them systematically, document them thoroughly, and verify your work constantly. Your policy conclusions will be only as strong as the data preparation that underlies them.

