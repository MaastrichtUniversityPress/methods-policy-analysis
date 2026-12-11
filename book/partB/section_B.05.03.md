# Describing categorical variables

In chapter B.3, we learned that categorical variables represent qualities or characteristics rather than quantities -- region of residence, gender, education level, program eligibility. These variables divide observations into distinct groups. Now we learn how to describe these variables systematically in STATA, moving from conceptual understanding to practical implementation.

Categorical variables require different analytical tools than continuous variables. You cannot calculate a meaningful "average region" or "standard deviation of gender." Instead, we count how many observations fall into each category and calculate what proportion of the total they represent. STATA's `tabulate` command (abbreviated `tab`) provides exactly these tools.

This section introduces frequency tables as the foundation for describing categorical data, then builds toward more sophisticated cross-tabulations that reveal relationships between categorical variables -- essential for policy analysis that asks questions like "Do urban and rural households differ in program enrollment?" or "Which regions have the highest poverty rates?"

## Frequency tables with tabulate

The `tabulate` command counts observations in each category of a variable and displays the results in a clear table format. This is your primary tool for understanding categorical variables.

**Basic syntax:**
```stata
tabulate varname
```

Or using the abbreviation (which most analysts prefer):
```stata
tab varname
```

Let's examine the `region` variable in our Malawi household dataset. Malawi is divided into three administrative regions: Northern, Central, and Southern. Understanding the geographic distribution of our sample is essential before any regional analysis.

```stata
tab region
```

STATA produces output like this:

```
          Region |      Freq.     Percent        Cum.
-----------------+-----------------------------------
        Northern |      1'892       15.77       15.77
         Central |      5'249       43.74       59.51
        Southern |      4'859       40.49      100.00
-----------------+-----------------------------------
           Total |     12'000      100.00
```

**Reading the output** requires understanding each column:

- **Region**: The value labels for each category. If the variable has value labels defined (covered in chapter B.2), STATA displays them here. Without labels, you would see numeric codes (1, 2, 3).
- **Freq.**: Frequency -- the count of observations in each category. Northern region has 1'892 households in the sample.
- **Percent**: Percentage of the total. Northern region represents 15.77% of all households sampled.
- **Cum.**: Cumulative percentage -- the running total as you move down the table. After Northern and Central, we've accounted for 59.51% of the sample.

The cumulative percentage is most useful for ordinal variables where categories have a natural order (education levels, income quintiles). For nominal variables like region, where categories have no inherent sequence, cumulative percentages are less informative -- though STATA calculates them automatically.

### Interpreting frequency tables for policy analysis

Raw frequencies tell you sample composition. The Malawi sample includes 1'892 Northern households, 5'249 Central households, and 4'859 Southern households. But percentages make comparisons easier and more intuitive.

Central region dominates the sample at nearly 44%, while Northern region represents only about 16%. Southern region falls in between at just over 40%. These proportions should roughly match the actual population distribution across regions if the sample is representative -- something you would verify by comparing to census data {cite:p}`nsomw2019malawi`.

For policy targeting, these proportions matter. If you're designing a national program, you need to know that Central region contains nearly half your target population. If program resources are allocated equally across regions, Northern region receives disproportionately more resources per capita than Central or Southern regions. Whether that's appropriate depends on program goals -- equity might require proportional allocation, while targeting poverty might require allocation based on need rather than population.

:::{admonition} Connection to chapter B.3
:class: note

In chapter B.3, section 3, we defined nominal variables as categorical variables without inherent order. Region exemplifies this -- Northern is not "higher" or "lower" than Central, just different. The percentages from `tabulate` tell us the **mode** (most common category) immediately: Central region is the modal category at 43.74%.
:::

### Binary variables with tabulate

Binary variables -- those with only two categories -- are particularly common in policy analysis: program participant (yes/no), urban/rural location, employed/unemployed, eligible/ineligible. The `tabulate` command works identically, but the output is simpler.

```stata
tab urban
```

```
Urban/rural |      Freq.     Percent        Cum.
------------+-----------------------------------
      Rural |      9'360       78.00       78.00
      Urban |      2'640       22.00      100.00
------------+-----------------------------------
      Total |     12'000      100.00
```

Malawi's sample reflects its predominantly rural character: 78% of households are classified as rural, only 22% as urban. This has immediate implications for program design -- interventions must work in rural contexts where infrastructure, market access, and service delivery differ fundamentally from urban areas.

For binary variables, you only need to report one percentage because the second is determined by subtraction (100% minus the first). Most analysts report the percentage for the category of primary interest: "22% of households are urban" or equivalently "78% are rural."

## Tabulate options

The basic `tab` command provides essential information, but STATA offers options that reveal additional patterns crucial for data quality assessment and analysis planning. Options in STATA are always added after a comma following the main command.

### Including missing values

By default, `tabulate` excludes missing values from the frequency table and percentages. This can hide serious data quality problems. The `missing` option (abbreviated `miss` or even just `m`) forces STATA to include missing values in the output.

```stata
tab region, missing
```

```
          Region |      Freq.     Percent        Cum.
-----------------+-----------------------------------
        Northern |      1'892       15.77       15.77
         Central |      5'249       43.74       59.51
        Southern |      4'859       40.49      100.00
               . |          0        0.00      100.00
-----------------+-----------------------------------
           Total |     12'000      100.00
```

In this case, the region variable has zero missing values (shown as `.` in STATA) -- excellent news for data quality. Every household has been assigned to a region. But this is not always true.

Consider a variable like `program_enrolled` that indicates whether a household participates in a safety net program:

```stata
tab program_enrolled, missing
```

```
Program enrolled |      Freq.     Percent        Cum.
-----------------+-----------------------------------
              No |      8'347       69.56       69.56
             Yes |      3'421       28.51       98.07
               . |        232        1.93      100.00
-----------------+-----------------------------------
           Total |     12'000      100.00
```

Now we see a problem: 232 households (1.93%) have missing values for program enrollment. This raises questions: Why are these values missing? Are they missing randomly, or systematically? If households didn't respond to this question, are they more likely to be non-participants who didn't pay attention to program-related questions, or participants reluctant to report enrollment?

**Missing data patterns matter** because they can introduce bias. If missingness is systematic -- correlated with the outcome you're studying -- your analysis may produce misleading results. Always check for missing values before analysis, and investigate patterns when you find them.

:::{admonition} Professional practice
:class: tip

Develop the habit of adding `missing` to every initial `tabulate` command when exploring data. Type `tab varname, miss` as your default. The two extra keystrokes prevent you from overlooking data quality issues that could undermine your entire analysis.
:::

### Displaying numeric codes with nolabel

Variables in STATA often have both numeric codes (1, 2, 3) and value labels (Northern, Central, Southern) assigned to those codes. The `nolabel` option tells STATA to show the numeric codes instead of the labels.

```stata
tab region, nolabel
```

```
     Region |      Freq.     Percent        Cum.
------------+-----------------------------------
          1 |      1'892       15.77       15.77
          2 |      5'249       43.74       59.51
          3 |      4'859       40.49      100.00
------------+-----------------------------------
      Total |     12'000      100.00
```

This reveals that Northern = 1, Central = 2, Southern = 3 in the underlying data. Why does this matter?

First, when you write conditional statements (section 5), you need to know the numeric codes: `if region == 2` for Central region, not `if region == "Central"`. Second, `nolabel` helps you verify that labels are attached correctly -- occasionally you'll discover that codes don't match what you expected, indicating an error in data labeling.

Third, some variables have numeric codes that carry meaning beyond simple labels. Survey weights, sampling strata, or constructed indices might display as labeled categories but have meaningful numeric values underneath. Using `nolabel` reveals the actual data structure.

### Sorting by frequency

By default, `tabulate` displays categories in the order they're coded in the data (usually the order they appeared in the survey or the logical order like regions from north to south). The `sort` option displays categories from most to least frequent instead.

```stata
tab district, sort
```

For variables with many categories -- like Malawi's 28 districts -- sorting by frequency immediately highlights which categories dominate the sample. This is particularly useful when exploring unfamiliar datasets: which districts have the most observations? Which employment categories are most common? Which crop types appear most frequently?

However, `sort` loses the logical ordering that may be important for interpretation. Districts displayed from most to least common lose their geographic relationships. Use `sort` for initial exploration, but report tables in logical order for final analysis.

## Cross-tabulations (two-way tables)

Single-variable frequency tables describe one characteristic at a time. But policy questions typically involve relationships: How does program enrollment vary by region? Do urban and rural areas differ in poverty rates? Are women more likely than men to participate in agricultural extension?

**Cross-tabulations** (also called two-way tables or contingency tables) show the joint distribution of two categorical variables simultaneously. This reveals patterns that single-variable tables cannot.

**Syntax:**
```stata
tab rowvar colvar
```

The first variable appears as rows, the second as columns. Which variable goes where is your choice, guided by which layout makes the table easier to interpret.

Let's examine the relationship between region and urban/rural location in Malawi:

```stata
tab region urban
```

:::{container} placeholder
STATA **crosstab output** generated above.
:::

The basic cross-tabulation shows frequencies in each cell -- the count of households that are both in a specific region AND in a specific location type. For example, the cell for Northern region × Rural shows how many Northern rural households appear in the sample.

While cell frequencies provide the raw data, **percentages make patterns visible**. STATA offers three percentage options:

### Row percentages

```stata
tab region urban, row
```

:::{container} placeholder
STATA **crosstab output** generated above.
:::

Row percentages answer the question: **Within each region, what percentage is urban versus rural?** Each row sums to 100%.

For example, if Northern region shows 85% rural and 15% urban, this tells us that Northern region is predominantly rural -- only 15 out of every 100 Northern households are urban. If Central region shows 75% rural and 25% urban, Central is slightly more urbanized than Northern. If Southern region shows 70% rural and 30% urban, Southern is the most urbanized of the three regions.

**Use row percentages when** your analytical question asks: "How does the column variable vary across categories of the row variable?" Here: How does urbanization vary across regions?

### Column percentages

```stata
tab region urban, col
```

:::{container} placeholder
STATA **crosstab output** generated above.
:::

Column percentages answer a different question: **Within each location type, what percentage comes from each region?** Each column sums to 100%.

For example, the rural column might show that of all rural households, 18% are in Northern region, 44% in Central region, and 38% in Southern region. The urban column might show that of all urban households, 8% are Northern, 42% are Central, and 50% are Southern.

This reveals whether regional composition differs between rural and urban areas. If Southern region makes up 50% of urban households but only 38% of rural households, urban areas are disproportionately concentrated in the South.

**Use column percentages when** your analytical question asks: "How does the row variable vary across categories of the column variable?" Here: How does regional distribution differ between rural and urban areas?

### Cell percentages

```stata
tab region urban, cell
```

:::{container} placeholder
STATA **crosstab output** generated above.
:::

Cell percentages show each combination as a percentage of the entire sample. For example, "Northern rural" might be 13.5% of all households, while "Southern urban" might be 12.1%.

Cell percentages are less commonly used because they're harder to interpret for most analytical questions. They answer: "What percentage of the total sample falls into each specific combination?" This is occasionally useful -- for example, if you want to know what proportion of all Malawian households are urban Southerners specifically. But row or column percentages usually provide more insight.

### Choosing the right percentage

Students often struggle with row versus column percentages. The key is to **match the percentages to your analytical question**:

- **"What percentage of [row category] is [column category]?"** → Use row percentages
  - What percentage of Northern households is urban? → Row percentages
  - What percentage of women are employed? → Row percentages (women as rows, employment as columns)

- **"What percentage of [column category] is [row category]?"** → Use column percentages
  - What percentage of urban households are in the North? → Column percentages
  - What percentage of employed people are women? → Column percentages (women as rows, employment as columns)

Notice that the same two variables can be analyzed with either row or column percentages depending on the question. There's no single "correct" choice -- only the choice that matches what you want to know.

:::{admonition} Policy interpretation
:class: note

Cross-tabulations reveal **patterns** but not **causes**. If urban areas are more concentrated in Southern region, this could reflect historical settlement patterns, economic development, political factors, or geographic features. The cross-tabulation shows the pattern exists; understanding why requires additional analysis, theory, and contextual knowledge. Never leap from descriptive patterns to causal claims without proper justification.
:::

## When `tabulate` isn't appropriate

The `tabulate` command works beautifully for categorical variables with a reasonable number of categories. But what constitutes "reasonable"?

**Rule of thumb**: If a variable has more than 10-15 unique values, `tabulate` produces output too long to interpret easily. The table scrolls off your screen, patterns become invisible, and percentages become uninformatively small.

Consider tabulating household identification numbers:

```stata
tab hhid
```

In a dataset with 12'000 households, this produces a table with 12'000 rows -- one per household -- each showing one observation (0.008% of the sample). The output is useless. Household ID is a **unique identifier**, not a categorical variable suitable for frequency tables.

Similarly, consider a variable like `age` coded in single years from 0 to 95. While age is sometimes treated categorically (age groups), tabulating single-year ages produces a table with approximately 96 rows. This is technically feasible but rarely informative. You cannot grasp patterns from a 96-row frequency table.

### Solutions for high-cardinality variables

When a categorical variable has too many categories to tabulate effectively:

**Solution 1: Treat as continuous** (if numerically meaningful)

If the categories have numeric meaning -- like single-year ages or number of children -- use `summarize` instead:

```stata
summarize age
```

This provides mean, standard deviation, minimum, and maximum -- more informative than a long frequency table.

**Solution 2: Use codebook for overview**

```stata
codebook age
```

The `codebook` command shows the number of unique values, the range, and (for variables with relatively few values) a frequency table. It adapts to the variable type, providing appropriate information without overwhelming detail.

**Solution 3: Create categories first**

If you genuinely need frequency tables for a high-cardinality variable, create categories before tabulating. For age, you might create age groups:

```stata
generate age_group = .
replace age_group = 1 if age < 15
replace age_group = 2 if age >= 15 & age < 30
replace age_group = 3 if age >= 30 & age < 50
replace age_group = 4 if age >= 50 & age < 65
replace age_group = 5 if age >= 65 & age < .

label define age_grp 1 "Under 15" 2 "15-29" 3 "30-49" 4 "50-64" 5 "65+"
label values age_group age_grp

tab age_group
```

Now you have a manageable five-category variable suitable for tabulation. Creating categorical variables from continuous ones is covered in detail in chapter B.2.

**When in doubt**: If you're unsure whether a variable has too many categories, try tabulating it. If the output fills your screen and you cannot grasp patterns at a glance, it has too many categories. Use an alternative approach.

## Interpreting mode from tabulation

In chapter B.1, section 6.1.4, we defined the **mode** as the most frequently occurring value -- the category (or number) that appears more often than any other. For categorical variables, the mode is the primary measure of central tendency because mean and median are undefined for nominal data. You cannot calculate an "average region" or a "median gender."

Reading the mode from `tabulate` output is trivial: **find the row with the highest frequency**. That category is the mode.

From our earlier region tabulation:

```
          Region |      Freq.     Percent        Cum.
-----------------+-----------------------------------
        Northern |      1'892       15.77       15.77
         Central |      5'249       43.74       59.51
        Southern |      4'859       40.49      100.00
-----------------+-----------------------------------
           Total |     12'000      100.00
```

Central region has the highest frequency (5'249 households, 43.74%). Therefore, **Central is the modal region**. If you randomly select one household from this sample, Central region is the single most likely category.

For binary variables, identifying the mode is even simpler -- it's whichever category exceeds 50%. For our urban/rural variable, rural is the mode at 78%.

### Why mode matters for categorical variables

The mode tells you the **most common category** -- the typical or representative value. In policy communication, this translates to statements like:

- "The typical household in our sample is located in Central region"
- "The modal household is rural rather than urban"
- "Most program participants are women" (if female is the modal category for gender among participants)

Unlike mean and median, which require careful interpretation when distributions are skewed, the mode is straightforward: it's simply the most frequent category. This makes it particularly useful for policy audiences unfamiliar with statistical concepts.

However, the mode has limitations. If categories are nearly equally distributed, the mode may be uninformative. If Northern region had 33%, Central 34%, and Southern 33%, knowing that Central is the mode (by one percentage point) tells you almost nothing useful -- the sample is roughly equally distributed across regions, and focusing on the modal category obscures this key fact.

**Use the mode descriptively** as one piece of information about your categorical variables, but always examine the full frequency distribution. The percentages across all categories provide far more insight than the mode alone.

