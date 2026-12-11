# Variable types

Understanding variable types is crucial for policy analysis -- it determines which statistical methods we can use, how we visualize data, and how we interpret results. The same underlying concept can be measured in different ways, and each choice creates a different type of variable with different analytical possibilities.

**Key principle**: Variable type is about mathematical properties, not content. Consider "age": we could measure it as a continuous variable (age in years: 23, 45, 67), an ordinal variable (age brackets: 18–30, 31–50, 51+), or even a binary variable (child/adult). The classification determines which analyses are possible and appropriate.

## Binary variables

**Binary variables** have exactly two possible values. They are deceptively simple but foundational to policy analysis, appearing in nearly every dataset we work with.

**Examples from policy contexts**:
- Program enrollment: enrolled/not enrolled in conditional cash transfer program
- Employment status: employed/unemployed
- Policy adoption: country has implemented carbon pricing/has not
- Treatment assignment: received intervention/did not receive intervention
- Compliance: household meets sanitation standards/does not meet standards

**Coding conventions**: Binary variables are typically coded as 0 and 1 for analysis. This seemingly arbitrary choice has important mathematical advantages. By convention, 0 represents absence or the reference category, while 1 represents presence or the category of interest. With this coding, the mean of a binary variable equals the proportion of observations coded as 1 -- a useful property we'll see throughout quantitative analysis.

**Example**: In a dataset of 1'000 households in rural Colombia, if 340 are coded 1 for "has access to clean water" and 660 are coded 0, the mean of this variable is 0.34, which directly tells us that 34% of households have access to clean water.

:::{admonition} STATA implementation
:class: tip

Working with binary variables in STATA:

```stata
// Frequency table shows distribution
tabulate has_clean_water

// Summary statistics: mean equals proportion
summarize has_clean_water
// Output shows mean = 0.34 (34% have access)

// Create binary variable from categorical
generate urban = (area_type == "urban")
// Creates binary: 1 if urban, 0 otherwise
```
:::

## Nominal variables

**Nominal variables** have multiple categories with no inherent order. The categories are simply different from one another -- we cannot say one is "higher" or "better" than another in any meaningful way.

**Examples**:
- Country: Brazil, Argentina, Chile, Peru, Mexico
- Religion: Catholic, Protestant, Jewish, Muslim, Hindu, Buddhist, non-religious
- Occupation: teacher, farmer, nurse, engineer, construction worker, merchant
- Policy type: regulation, subsidy, tax incentive, information campaign, direct provision
- Region: North, South, East, West, Central

**Key limitation**: We cannot perform mathematical operations on nominal variables. The concept of "average country" is meaningless. We cannot say that Mexico > Chile or that Protestant > Catholic. The categories are simply different.

**Coding for analysis**: For data management purposes, we often assign numeric labels to categories (1 = Brazil, 2 = Argentina, 3 = Chile, and so on). However, these numbers are purely arbitrary labels. They do not represent quantities or rankings. The fact that Argentina is coded 2 and Brazil is coded 1 does not mean Argentina is "twice" Brazil or "greater than" Brazil -- the numbers are simply convenient tags for the computer to work with.

**Common error**: Treating these arbitrary numeric codes as actual numbers. If we calculate the "average country" in our dataset and get 2.7, this number is completely meaningless. It does not represent any real quantity or characteristic.

**Policy example**: A study of education reform across Latin American countries codes Brazil = 1, Colombia = 2, Chile = 3, Peru = 4. The mean of 2.5 tells us nothing about educational systems. Instead, we should report frequencies: "Of the 120 schools in our sample, 30 are in Brazil, 40 in Colombia, 25 in Chile, and 25 in Peru."

:::{admonition} STATA implementation
:class: tip

Working with nominal variables:

```stata
// Frequency table is appropriate
tabulate country

// See value labels assigned to numbers
codebook country
// Shows: 1 "Brazil", 2 "Colombia", 3 "Chile", etc.

// Do NOT calculate mean for nominal variables
// summarize country
// ↑ This would give meaningless results
```
:::

## Ordinal variables

**Ordinal variables** have multiple categories with a meaningful order, but the distances between categories are not necessarily equal. We can rank the categories from lowest to highest, but we cannot assume that the difference between adjacent categories is the same.

**Examples**:
- Education level: no formal education → primary → secondary → tertiary
- Income brackets: low income → middle income → high income
- Agreement scale: strongly disagree → disagree → neutral → agree → strongly agree
- Health status: poor → fair → good → very good → excellent
- Policy priority ranking: low priority → medium priority → high priority

**Key distinction from nominal**: Order matters. Someone with tertiary education has more schooling than someone with primary education. We can meaningfully say tertiary > primary.

**Key distinction from continuous**: The intervals between categories may not be equal. The difference in actual years of schooling between "no formal education" and "primary education" (typically 6 years) is different from the difference between "primary" and "secondary" (typically 6–7 years), which is different again from "secondary" to "tertiary" (4+ years). More importantly, the _impact_ of these different educational levels may not be proportional.

**Critical insight for policy analysis**: When we treat ordinal categories as if they had equal intervals, we are making a strong assumption. Consider a five-point scale rating satisfaction with public services: the psychological distance between "very dissatisfied" and "dissatisfied" may be quite different from the distance between "satisfied" and "very satisfied." A person moving from very dissatisfied to dissatisfied represents improvement, but not necessarily the same amount of improvement as someone moving from neutral to satisfied.

**Analysis implications**:
- We can say Category A > Category B (unlike nominal variables)
- We cannot say Category B – Category A = Category C – Category B (unlike continuous variables)
- We should not calculate means (though researchers sometimes do, acknowledging the assumption)
- Medians and modes are appropriate measures of central tendency
- Rankings and percentile-based analyses work well

**Example with policy relevance**: Self-rated health is commonly measured on a five-point scale: poor → fair → good → very good → excellent. This ordering is clear and meaningful. However, the difference in actual health status between "poor" and "fair" may be quite different from the difference between "good" and "very good." If we calculate that average health is "3.2" (between "good" and "very good"), we are assuming equal intervals. Some researchers make this assumption for convenience, but we should acknowledge it explicitly {cite:p}`norman2010likert`.

**Latin American policy example**: Brazil's Bolsa Família program uses household per capita income to classify families into poverty categories {cite:p}`lindert2007nuts`. These categories are ordinal: extreme poverty < moderate poverty < vulnerable. While we can rank families, the program recognizes that moving from extreme to moderate poverty represents different challenges than moving from moderate poverty to vulnerability, justifying different benefit levels rather than assuming proportional relationships.

:::{admonition} STATA implementation
:class: tip

Working with ordinal variables:

```stata
// Frequency table shows distribution across ordered categories
tabulate education_level

// Appropriate summary statistics
// Median and mode are safe
tabulate education_level
// Mode is most frequent category

// Can calculate mean with caution
summarize education_level
// Note: This assumes equal intervals between categories
// Document this assumption if you use it
```
:::

## Continuous variables

**Continuous variables** take numerical values with meaningful, equal intervals between successive values. These variables represent quantities that we can measure or count, and the full range of mathematical operations is valid.

**Two subtypes**:

1. **Discrete continuous variables**: Countable values, typically whole numbers
   - Number of children in household: 0, 1, 2, 3, 4...
   - Number of hospital visits in past year
   - Number of policy reforms enacted
   - Number of students per classroom

2. **Truly continuous variables**: Measurable values that can theoretically take any value within a range
   - Income in local currency
   - Age in years (including decimals: 23.5 years)
   - Test scores on a 0–100 scale with equal-interval scoring
   - Gross domestic product
   - Unemployment rate (percentage)
   - Distance to nearest health clinic in kilometers

**Mathematical properties**: Equal intervals mean that the difference between 20 and 30 is the same as the difference between 60 and 70. This enables:
- Addition and subtraction with meaningful results
- Multiplication and division
- Calculation of means, standard deviations, correlations
- Linear regression and other advanced techniques

**Advantages for policy analysis**:
- Full range of statistical techniques available
- Maximum information retained (unlike collapsing into categories)
- Precise comparisons possible
- Can model complex relationships

**Policy relevance**: Most quantitative policy indicators are continuous variables. Poverty rates, economic growth, health outcomes, education achievement -- these are typically measured continuously, allowing sophisticated analysis and precise targeting.

**Example -- Income measurement in Uruguay**: A household survey measures monthly income in Uruguayan pesos. Income measured as a continuous variable ($12'500, $18'200, $45'600...) preserves maximum information. We can calculate means, identify the precise income distribution, model relationships between income and other factors, and set exact eligibility thresholds for social programs {cite:p}`amarante2016income`.

If instead we collapsed income into broad categories (low/medium/high), we would lose information. A household earning ₱14'000 and another earning ₱19'000 might both be "low income," obscuring meaningful differences in their economic circumstances and potentially making both eligible or ineligible for the same programs despite their different situations.

:::{admonition} STATA implementation
:class: tip

Working with continuous variables:

```stata
// Full summary statistics available
summarize income
// Shows: mean, SD, min, max, number of observations

// Visualize distribution
histogram income

// Analyze relationships
scatter health_spending life_expectancy

// Calculate correlations
correlate education_years income
```
:::

## String variables

**String variables** contain text data: letters, words, or sentences rather than numbers. While essential for identification and record-keeping, string variables present challenges for statistical analysis since most techniques require numeric data.

**Examples**:
- Names: respondent name, municipality name, program name
- Addresses: street address, neighborhood
- Open-ended survey responses: "What is your main challenge in accessing healthcare?"
- Policy document text: legislation text, policy descriptions
- Identifiers: national ID numbers stored as text, case reference numbers

**The analysis challenge**: We cannot calculate the "average name" or the "standard deviation of addresses." Most statistical techniques require numeric variables. String variables must be transformed before quantitative analysis.

**Common tasks with string variables**:

1. **Keep for identification only**: Use for matching records, labeling outputs, but do not analyze statistically. Example: keeping municipality names to label graphs showing municipal-level outcomes.

2. **Convert to categorical variables**: Code text responses into meaningful categories. Example: open-ended responses about employment challenges might be coded into categories like "lack of transportation," "childcare constraints," "insufficient openings," "discrimination."

3. **Advanced text analysis**: For rich text data, specialized techniques like word frequency analysis, sentiment analysis, or topic modeling may be appropriate, but these are beyond basic quantitative methods.

**Policy example from Mexico**: The _Prospera_ program (formerly _Oportunidades_) maintains string variables for beneficiary names and addresses for record-keeping and payment delivery {cite:p}`skoufias2005progresa`. These identify individuals but are not analyzed statistically. Meanwhile, survey data includes string responses to "What would help your children attend school more regularly?" Researchers code these open-ended responses into categorical variables: "economic constraints," "distance to school," "quality concerns," "safety issues," enabling quantitative analysis of barrier types.

:::{admonition} STATA implementation
:class: tip

Working with string variables:

```stata
// Examine unique values in string variable
codebook municipality_name
// Shows how many unique text values exist

// Convert string to categorical numeric variable
encode municipality_name, generate(municipality_code)
// Creates numeric codes with value labels preserving text

// Keep string variables for labeling
scatter outcome municipality_code, ///
    mlabel(municipality_name)
// Uses string to label points on graph
```
:::

## Practical guide: identifying variable types

To work effectively with data, we must correctly identify variable types. This decision tree provides a systematic approach:

:::{figure} /_static/figures/B.03.03.1.png
---
align: center
---
Decision tree for identifying variable types.
:::

**Step-by-step process**:

1. **Is it text?** → String variable
2. **Only 2 values?** → Binary variable
3. **Meaningful order to categories?**
   - No → Nominal variable
   - Yes → Continue to step 4
4. **Equal intervals between values?**
   - No → Ordinal variable
   - Yes → Continuous variable

**Practice exercise**: The following exercise helps develop the skill of classifying variables correctly.

:::{admonition} Exercise 3.1: Classify variables
:class: note

For each variable from a education policy dataset, identify its type: binary, nominal, ordinal, continuous, or string. Consider how the variable is measured and what mathematical operations are meaningful.

:::{container} placeholder
**Exercise** involving 5-6 variables with clear answers and brief explanations
:::


:::{table} This table summarizes the key characteristics that distinguish variable types.

| Type | Order? | Equal intervals? | Math operations | Policy examples |
|------|--------|------------------|-----------------|-----------------|
| Binary | Not applicable | Not applicable | Limited (proportion, comparison) | Yes/No program enrollment |
| Nominal | No | No | None (frequencies only) | Country, ethnicity, sector |
| Ordinal | Yes | No | Limited (median, rankings) | Education level, satisfaction rating |
| Continuous | Yes | Yes | All | Income, age, test scores, GDP |
:::

**Important caveat**: The same underlying concept can be measured in different ways, resulting in different variable types. Your research question and data collection method determine which type you create.

## Operationalization revisited

In Chapter A.2, we discussed operationalization -- the process of translating abstract concepts into measurable variables. Now we can see how operationalization choices create different variable types, each with distinct analytical possibilities and limitations.

**Example: Measuring poverty**

The abstract concept of "poverty" can be operationalized in multiple ways:

**Continuous variable -- Income in local currency**:
- Measurement: Monthly household income in pesos, reais, soles, etc.
- Variable type: Continuous
- Analytical advantage: Preserves maximum information; can calculate precise means, model relationships, set exact thresholds
- Example: World Bank poverty measures using daily income in purchasing power parity dollars {cite:p}`worldbank2022poverty`

**Ordinal variable -- Income categories**:
- Measurement: Classify households as low income/middle income/high income
- Variable type: Ordinal
- Analytical advantage: Simplifies communication; robust to measurement error in exact amounts
- Limitation: Loses information about variation within categories
- Example: Some national poverty assessments group households into terciles or quintiles

**Binary variable -- Below/above poverty line**:
- Measurement: Household income below defined threshold (yes/no)
- Variable type: Binary
- Analytical advantage: Clear classification for program eligibility; simple to communicate
- Limitation: Treats households just below and just above line as categorically different; ignores poverty depth
- Example: Mexico's CONEVAL multidimensional poverty line {cite:p}`coneval2019poverty`

**Multidimensional index -- Combining multiple indicators**:
- Measurement: Composite score combining income, education, health, living conditions
- Variable type: Continuous
- Analytical advantage: Captures poverty's multiple dimensions; aligns with capability approach
- Limitation: Weighting of dimensions involves normative choices
- Example: UNDP's Multidimensional Poverty Index {cite:p}`alkire2011multidimensional`

**Each operationalization choice**:
- Captures different aspects of poverty
- Enables different types of analysis
- Requires different amounts of data
- Involves different value judgments
- Loses some information while emphasizing other information

**Policy implications**: How we measure shapes what we see and what actions we can take. Consider two scenarios:

*Binary poverty measurement*: "Poverty rate decreased from 15.2% to 14.8%" -- looks like small improvement. A household earning \$1 above the poverty line is counted identically to a wealthy household.

*Continuous income measurement*: "Median income increased from \$15'000 to \$15'600" -- shows magnitude of change and distributional information. We can see whether gains concentrated among near-poor or distributed broadly.

Different measures might lead to different policy conclusions. A program that moves households from $0.95 \times \text{poverty line}$ to $1.05 \times \text{poverty line}$ looks highly successful in binary terms (people exit poverty) but represents modest improvement in continuous terms.

**Connection to research design**: As we discussed in Chapter A.3, measurement decisions have far-reaching consequences. Variable type is not just a technical classification -- it reflects fundamental choices about what aspects of reality we consider important and measurable. These choices shape the questions we can answer and the policies we can evaluate.

**Best practice**: When possible, collect data at the most detailed level (continuous is usually best) and aggregate later if needed. It is easy to convert continuous income to categories or binary poverty status. The reverse is impossible -- once we have recorded only "low income," we cannot recover the specific amount.

