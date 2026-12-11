# Visualizing categorical data

Categorical variables -- those that place observations into distinct groups or categories -- are fundamental to policy analysis. Whether examining the distribution of households by water source, the types of health facilities serving a region, or the educational levels of program beneficiaries, categorical data help us understand who is being served and how resources are distributed. This section introduces two primary visualization tools for categorical data: pie charts and bar charts.

## Pie charts: showing parts of a whole

Pie charts divide a circle into slices, with each slice representing the proportion of observations in a particular category. They excel at showing how a whole is distributed among its parts, making them intuitive for audiences unfamiliar with statistical graphics.

### When to use pie charts

Pie charts work best when you need to show how 100% of something is divided among categories. Common policy applications include:

- Budget allocation across government ministries or programs
- Distribution of beneficiaries across regions
- Composition of household expenditure categories
- Breakdown of service delivery modalities

The key requirement is that your categories are mutually exclusive and collectively exhaustive -- every observation belongs to exactly one category, and all observations are accounted for.

### Creating basic pie charts in STATA

STATA creates pie charts using the `graph pie` command with the `over()` option to specify which categorical variable defines the slices. Consider an example from household survey data examining drinking water sources.

```stata
graph pie, over(water_source)
```

This command produces a pie chart showing the proportion of households using each type of water source. If your categorical variable has value labels assigned (as recommended in Chapter B.2), STATA will automatically use these labels in the chart legend.

:::{container} placeholder
Basic **pie chart** showing distribution of household water sources.
:::

The abbreviated version `gr pie` works identically:

```stata
gr pie, over(water_source)
```

### Ordering slices for clarity

By default, STATA orders pie slices in the order categories appear in your data. You can improve readability by ordering slices from smallest to largest using the `sort` option:

```stata
graph pie, over(water_source) sort
```

This arranges slices clockwise starting at 12 o'clock, from smallest to largest. To reverse the order (largest to smallest), add `descending`:

```stata
graph pie, over(water_source) sort descending
```

Sorting makes it easier for readers to identify the dominant categories and compare relative sizes.

### Interpreting pie charts

When reading a pie chart, focus on:

- **Dominant categories**: Which slice is largest? This shows the most common category.
- **Relative proportions**: How do categories compare to each other? Are they roughly equal, or is one clearly dominant?
- **Balance vs concentration**: Is the distribution fairly balanced across categories, or concentrated in one or two?

In the water source example, if the "piped water" slice occupies more than half the circle, this immediately signals that the majority of households have access to improved water infrastructure. If slices are roughly equal, this suggests a fragmented service delivery landscape requiring different policy approaches for different populations.

### Policy example: household water access in Nigeria

Using data from the Nigeria Living Standards Survey, a pie chart of water sources reveals the infrastructure challenges facing policymakers. If we observe that surface water and unprotected wells together account for 40% of households, this quantifies the population at risk from waterborne diseases and helps target infrastructure investments {cite:p}`worldbank2019nigeria`.

```stata
graph pie, over(water_source) sort descending ///
  title("Distribution of Household Drinking Water Sources") ///
  subtitle("Nigeria LSMS 2018-2019")
```

:::{container} placeholder
Customized **pie chart** showing distribution of household water sources with title and subtitle.
:::

### Limitations of pie charts

While intuitive, pie charts have important limitations:

**Difficulty comparing similar sizes**: Human eyes struggle to compare the angles of similarly-sized slices. If three categories each represent roughly 25-30% of the total, it can be difficult to determine which is actually largest. This is where bar charts excel.

**Maximum number of categories**: Pie charts become cluttered and hard to read with more than five or six categories. If you have many small categories, consider grouping them into "Other" or using a different visualization.

**3D effects distort perception**: Some software (though not STATA's defaults) offers 3D pie charts. These should be avoided -- the perspective distorts slice sizes, making charts actively misleading {cite:p}`tufte2001visual`.

:::{tip} When to choose pie charts
Use pie charts when:
- You have five or fewer categories
- Categories are substantially different in size
- Your main message is about proportions of a whole
- Your audience is non-technical and expects familiar formats

Consider alternatives when:
- Categories are similar in size (use bar charts instead)
- You have more than six categories
- Precise comparisons matter more than showing parts of a whole
:::

## Bar charts: comparing categories

Bar charts represent each category with a rectangular bar, with bar height (or length) proportional to the frequency or percentage of observations in that category. They offer significant advantages over pie charts for most policy applications.

### When to use bar charts

Bar charts excel at comparing values across categories. They are appropriate whenever you need to:

- Compare frequencies or proportions across multiple categories
- Work with more than five or six categories
- Enable precise visual comparison between similar-sized groups
- Present data where the "whole" is less important than individual category values

The same policy questions that might use pie charts -- distribution of beneficiaries, resource allocation, service composition -- can often be better served by bar charts.

### Creating basic bar charts in STATA

The `graph bar` command creates vertical bar charts with the same `over()` syntax used for pie charts:

```stata
graph bar, over(land_use)
```

This produces a bar chart where each category of land use (for example, maize cultivation, other crops, pasture, fallow, forest) appears as a separate bar along the horizontal axis, with bar height representing the percentage of land parcels in each category.

:::{container} placeholder
Basic **vertical bar chart** showing distribution of agricultural land use categories.
:::

The abbreviated form `gr bar` works identically:

```stata
gr bar, over(land_use)
```

### Vertical versus horizontal bar charts

By default, `graph bar` creates vertical bars with categories along the horizontal ($x$) axis and percentages along the vertical ($y$) axis. For horizontal bars, use `graph hbar`:

```stata
graph hbar, over(land_use)
```

:::{container} placeholder
**Hertical bar chart** of the same land use data, with categories on y-axis and percentages on x-axis.
:::

When should you choose horizontal over vertical?

- **Long category names**: If category labels are lengthy (for example, "Improved pit latrine with slab" or "Traditional birth attendant"), vertical bars force STATA to rotate text or truncate labels. Horizontal bars provide more space.
- **Many categories**: With seven or more categories, horizontal bars often display more clearly.
- **Audience convention**: Some policy domains have established conventions (for example, horizontal bars are common for ranking indicators).

Neither orientation is inherently superior -- choose based on clarity and audience expectations.

### Advantages over pie charts

Bar charts offer several benefits for policy communication:

**Easier comparison of similar values**: The human eye is much better at comparing bar heights along a common baseline than comparing pie slice angles. If three regions each serve 28%, 31%, and 33% of beneficiaries, these differences are immediately visible in bar heights but nearly indistinguishable in pie slices.

**Accommodates more categories**: Bar charts remain readable with 10-15 categories, while pie charts become cluttered beyond five or six.

**Natural ordering**: You can arrange bars by frequency (highest to lowest), alphabetically, or by meaningful order (for example, education levels from "no schooling" to "university"), making patterns more apparent.

**Precise reading**: By checking where bar tops align with axis labels, readers can estimate values more accurately than with pie slices.

For these reasons, bar charts are generally preferred in professional policy research and should be your default choice for categorical data visualization.

### Policy example: health facility types in Tanzania

Health sector planning requires understanding the mix of facility types serving a population. Using Tanzania's National Panel Survey, we can visualize the distribution of health facilities by type:

```stata
graph bar, over(facility_type)
```

A basic bar chart might reveal that dispensaries outnumber hospitals by a factor of ten, immediately highlighting the reliance on lower-tier facilities. However, we can improve this visualization substantially with customization.

### Customizing bar charts for professional presentation

Labels and titles transform a basic exploratory graph into a professional communication tool. Start with descriptive titles:

```stata
graph bar, over(facility_type) ///
  title("Distribution of Health Facilities by Type") ///
  ytitle("Percentage of Facilities") ///
  note("Source: Tanzania National Panel Survey 2019-2020")
```

:::{container} placeholder
Customized **vertical bar chart** of Tanzania health facility types with clear title, axis labels and source note.
:::

The `///` at the end of each line allows you to break long commands across multiple lines in your do-file, improving readability of your code. This is essential for complex graphs and demonstrates good coding practice (see Chapter B.0).

For horizontal bars with long category names:

```stata
graph hbar, over(facility_type) ///
  title("Distribution of Health Facilities by Type") ///
  subtitle("Tanzania National Panel Survey 2019-2020") ///
  xtitle("Percentage of Facilities") ///
  caption("Data: World Bank LSMS")
```

:::{container} placeholder
**Hertical bar chart** of health facilities with full labeling.
:::

Notice that for horizontal bars, we use `xtitle()` instead of `ytitle()` because percentages now appear on the horizontal ($x$) axis.

### Interpreting bar charts

When analyzing bar charts, systematically examine:

- **Highest and lowest categories**: Which categories have the most and fewest observations? In the health facility example, if dispensaries dominate, this suggests primary care is the main access point for most citizens.

- **Relative magnitudes**: How different are the categories? Are differences substantial or marginal? If hospitals represent only 5% of facilities but health posts represent 45%, this reveals a pyramidal structure with many small facilities and few specialized ones.

- **Patterns and clusters**: Are there natural groupings? For example, if community health facilities (dispensaries and health posts) together account for 80% of facilities while hospitals account for 10%, this quantifies the emphasis on community-level care.

- **Policy implications**: What does the distribution suggest for service delivery? A facility distribution dominated by dispensaries might indicate good geographic coverage but potential gaps in specialized care capacity.

### Before and after: the value of customization

Compare these two presentations of the same data on household education levels in Ethiopia:

**Basic version**:
```stata
graph bar, over(educ_level)
```

:::{container} placeholder
**Bar chart** produced by the command above.
:::

**Professional version**:
```stata
graph hbar, over(educ_level) ///
  title("Educational Attainment of Household Heads") ///
  subtitle("Ethiopia Socioeconomic Survey 2018-2019") ///
  xtitle("Percentage of Households") ///
  note("Source: Ethiopia LSMS, World Bank") ///
  scheme(s1mono)
```

:::{container} placeholder
**Bar chart** produced by the command above.
:::

The professional version requires only a few additional lines of code but dramatically improves communication. The graph can now stand alone without explanatory text -- essential when policymakers may view your graphic before reading your report.

### Ordering bars strategically

Unlike pie charts, bar charts do not require categories to sum to 100%, which gives you flexibility in ordering. Consider sorting bars by frequency to make patterns immediately visible:

While STATA does not have a single `sort` option for bar charts equivalent to pie charts, you can control category order by recoding your categorical variable or using the `sort` option within more advanced graphing commands. For exploratory analysis, the default alphabetical or value-label order is often sufficient. For presentation graphics, consider whether a meaningful substantive order (for example, education levels from lowest to highest) or a frequency-based order (most common to least common) best serves your message.

### Multiple categorical variables

Bar charts can compare categories across groups by using multiple `over()` options:

```stata
graph bar, over(water_source) over(urban_rural)
```

This creates grouped or stacked bars showing water source distribution separately for urban and rural households. This technique is powerful for revealing disparities and will be explored further in Section B.4.5 on comparing groups.

:::{container} placeholder
**Grouped bar chart** produced by the command above.
:::

:::{admonition} Common pitfall: misleading axis truncation
:class: warning

Always ensure your bar chart axis starts at zero. Truncating the axis -- for example, starting the y-axis at 50% instead of 0% -- can dramatically exaggerate differences between categories. While line graphs showing trends over time can appropriately use non-zero baselines, bar charts should always show the full bar from zero to maintain honest visual proportions.
:::

### Working example: comparing budget allocations

Budget transparency is a key governance issue. Consider a policy analyst examining government education spending across categories using administrative data:

```stata
// Load education budget data
use "education_budget.dta", clear

// Create horizontal bar chart for readability
graph hbar, over(spending_category) ///
  title("Education Budget Allocation by Category") ///
  subtitle("Fiscal Year 2023-2024") ///
  xtitle("Percentage of Total Education Budget") ///
  note("Source: Ministry of Education Annual Report") ///
  scheme(economist)
```

:::{container} placeholder
**Horizontal bar chart** produced by the command above.
:::

This visualization immediately reveals spending priorities. If teacher salaries consume 60% of the budget while learning materials receive only 8%, this quantifies the constraint on non-salary investments. Such a graphic can powerfully communicate budget structure to parliamentary committees or civil society organizations.

### Choosing between pie and bar charts: a decision framework

Given similar purposes, how should you choose between pie and bar charts?

**Choose pie charts when**:
- The "parts of a whole" framing is central to your message
- You have four or five clearly distinct categories
- Your audience is non-technical and expects familiar formats
- Categories differ substantially in size (for example, one category is 50%+)

**Choose bar charts when**:
- Precise comparison between categories is important
- You have six or more categories
- Categories are similar in size
- Category names are long
- You need to sort or reorder categories for clarity
- Professional or technical audiences expect rigorous presentation

When in doubt, choose bar charts. They are more versatile, more precise, and increasingly the standard in policy research and communication.

