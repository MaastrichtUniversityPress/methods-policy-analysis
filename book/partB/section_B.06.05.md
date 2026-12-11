# Comparing groups

When policy analysts examine data, they often need to compare outcomes across different groups. Does health expenditure vary between urban and rural households? Are educational outcomes different across provinces? Do program beneficiaries experience better outcomes than non-beneficiaries? While we could compute separate means or medians for each group, these single numbers hide important information about the full distribution of values within each group. **Box plots** provide a powerful visualization tool that reveals not just the center of each group's distribution, but also its spread, shape, and unusual observations -- all in a single, compact graph.

This section introduces box plots as the primary tool for comparing continuous variables across categorical groups. You will learn to read and interpret the components of a box plot, create them in STATA, and understand when they provide more insight than simple summary statistics.

## Box plots: anatomy and interpretation

A **box plot** (also called a box-and-whisker plot) displays the distribution of a continuous variable through five key numbers: the minimum, first quartile, median, third quartile, and maximum. Together, these form what statisticians call the **five-number summary** {cite:p}`diez2019openintro`. Rather than presenting these numbers in a table, a box plot shows them visually, making it easy to compare distributions across multiple groups at a glance.

### Understanding the components

:::{figure} /_static/figures/B.06.05.1.png
---
align: center
---
:::

Each element of a box plot conveys specific information about the data:

**The box**: The rectangular box spans from the first quartile (Q1) to the third quartile (Q3). This box contains the middle 50% of observations. The length of the box represents the **interquartile range** (IQR), which equals Q3 minus Q1. A longer box indicates greater variability in the middle half of the data; a shorter box indicates the middle values are more concentrated.

**The median line**: A line inside the box marks the median (Q2), the value that splits the data in half. If the median line appears closer to the bottom of the box, the distribution is right-skewed (with a long tail of high values). If it appears closer to the top, the distribution is left-skewed. A median line near the center of the box suggests a more symmetric distribution.

**The whiskers**: Lines extending from the top and bottom of the box are called whiskers. They reach out to the most extreme values that are still considered part of the typical range. Specifically, the whiskers extend to the most extreme observations that fall within 1.5 times the IQR from the edges of the box {cite:p}`diez2019openintro`:

- The lower whisker extends down to the smallest value greater than or equal to $Q_1 - 1.5 \times \text{IQR}$
- The upper whisker extends up to the largest value less than or equal to $Q_3 + 1.5 \times \text{IQR}$

If no observations fall beyond these boundaries, the whiskers simply extend to the actual minimum and maximum values in the data.

**Outliers**: Any observations that fall beyond the whiskers are plotted as individual points. These are values more than 1.5 times the IQR below Q1 or above Q3. While called outliers, these points are not necessarily errors -- they may represent genuinely unusual cases that warrant investigation. For instance, in household expenditure data, outliers might represent very wealthy households, data entry errors, or households with unusual circumstances that merit closer examination.

### Reading box plots for policy insights

Consider a box plot comparing monthly household health expenditure between urban and rural areas in Tanzania, using data from the Living Standards Measurement Study (LSMS). The box plot immediately reveals several patterns:

[PLACEHOLDER: Side-by-side box plots comparing health expenditure between urban and rural households. Urban box plot should show: median around 25,000 TZS, Q1 around 12,000, Q3 around 45,000, with several high-value outliers up to 150,000. Rural box plot should show: median around 8,000 TZS, Q1 around 3,000, Q3 around 18,000, with fewer outliers and lower maximum values.]

**Comparing centers**: The median line shows typical health expenditure. If the urban median sits substantially higher than the rural median, this indicates that the typical urban household spends more on health than the typical rural household. This difference might reflect higher costs in urban areas, better access to health services, or higher incomes allowing greater health spending.

**Comparing spread**: The length of each box shows variability in health spending within each group. A much longer box for urban households would indicate greater inequality in urban health expenditure -- some urban households spend very little while others spend much more. A shorter rural box would suggest more similar spending levels among rural households.

**Identifying skewness**: If the median line in the urban box sits near the bottom with a long whisker extending upward, this right skewness indicates that while most urban households have moderate health expenditure, a tail of households spends much more. This pattern is common in expenditure data and suggests that the mean would exceed the median.

**Spotting outliers**: Individual points beyond the whiskers represent households with unusually high or low health expenditure. A cluster of high-spending outliers in urban areas might represent wealthy households accessing private healthcare, while outliers with very low spending in rural areas might represent households unable to afford medical care -- a policy concern warranting intervention.

### What box plots reveal about distributions

Box plots compress rich distributional information into a compact visual summary. Here is how to systematically describe what a box plot shows:

1. **Center**: Where is the median? How do medians compare across groups?
2. **Spread**: How long is the IQR (the box length)? Are values tightly clustered or widely dispersed?
3. **Skewness**: Is the median centered in the box, or shifted toward one end? Are whiskers of similar or different lengths?
4. **Outliers**: Are there extreme values? In which direction? How many?

By answering these questions, you develop a complete picture of how groups differ -- not just in their typical values, but in the entire pattern of variation.

## Creating box plots in STATA

STATA makes it straightforward to create box plots for comparing groups. The basic syntax follows the pattern you have seen with other graphs: specify what to plot and how to divide it by categories.

### Basic box plot syntax

To create a box plot comparing a continuous variable across groups, use the `graph box` command with the `over()` option:

```stata
graph box continuous_variable, over(categorical_variable)
```

The continuous variable (such as household expenditure or child height) goes first, and the categorical variable that defines groups (such as region or urban/rural status) appears in the `over()` option.

For example, to compare household expenditure across regions in Nigeria using LSMS data:

```stata
graph box total_expenditure, over(region)
```

This creates a box plot with one box for each region, allowing immediate visual comparison.

You can abbreviate `graph box` as `gr box`:

```stata
gr box total_expenditure, over(region)
```

### Horizontal box plots

By default, STATA draws vertical box plots with the continuous variable on the vertical axis and groups along the horizontal axis. When category names are long or you have many groups, horizontal box plots can be easier to read. Use `graph hbox` instead of `graph box`:

```stata
graph hbox total_expenditure, over(region)
```

This rotates the plot 90 degrees, placing category labels on the vertical axis where they have more room.

### A worked example: health outcomes by location

Suppose you are analyzing child nutritional status using height-for-age z-scores from the Malawi LSMS dataset. You want to compare outcomes between urban and rural areas to inform where to target nutrition interventions. The variable `haz` contains height-for-age z-scores, and `urban` is coded as 1 for urban and 0 for rural households.

First, create a basic box plot:

```stata
graph box haz, over(urban)
```

This produces a functional graph, but it lacks informative labels. Add titles and axis labels to make it publication-ready:

```stata
graph box haz, over(urban) ///
  title("Child Nutritional Status by Location") ///
  subtitle("Malawi, 2019-2020") ///
  ytitle("Height-for-Age Z-Score") ///
  note("Source: Malawi LSMS 2019-2020, n=3,842 children under 5")
```

The `///` at the end of each line allows you to continue the command across multiple lines in your do-file, improving readability. Each option appears on its own line, making it easy to see what you have specified and to add or modify options later.

Breaking down these options:

- `title()` provides the main title describing what the graph shows
- `subtitle()` adds context about the data source and time period
- `ytitle()` labels the vertical axis with the variable name and units
- `note()` cites the data source and sample size

With these labels, the graph becomes self-explanatory -- a reader can understand what is being shown without needing to read surrounding text.

### Comparing multiple groupings

Box plots can show comparisons across more than one categorical variable by nesting multiple `over()` options. For example, to compare health expenditure across regions AND by urban/rural status:

```stata
graph box health_expenditure, over(urban) over(region)
```

This creates separate boxes for urban and rural households within each region, allowing you to see both regional differences and urban-rural differences simultaneously. The first `over()` option (urban/rural) appears as the innermost grouping, while the second `over()` option (region) divides the graph into major sections.

However, be cautious with multiple groupings. Too many combinations can make the graph cluttered and hard to interpret. If you have five regions and urban/rural splits, you will have ten boxes competing for attention. In such cases, consider creating separate graphs for each region or using a different visualization strategy.

### Interpreting STATA's box plot output

When STATA draws a box plot, it automatically calculates the quartiles, determines whisker positions using the $1.5 \times \text{IQR}$ rule, and identifies outliers. You do not need to compute these values yourself. However, understanding what STATA does helps you interpret the output correctly.

Consider a box plot comparing monthly expenditure across three provinces in Tanzania:

[PLACEHOLDER: Three side-by-side box plots labeled Province A, Province B, and Province C, showing different distributions. Province A: median 45,000, symmetric distribution, few outliers. Province B: median 38,000, right-skewed (median near Q1), several high outliers. Province C: median 52,000, wide IQR indicating high variability, both low and high outliers.]

From this graph, you might observe:

"Province C shows the highest median expenditure at approximately 52,000 TZS, compared to 45,000 in Province A and 38,000 in Province B. However, Province C also exhibits the greatest variability, with the widest interquartile range spanning from about 28,000 to 88,000 TZS. Province B's distribution is notably right-skewed, with the median line positioned near the first quartile and several households spending far above the typical range, suggesting substantial inequality in expenditure. Province A shows the most symmetric distribution with relatively few outliers, indicating more uniform expenditure patterns."

This interpretation moves beyond simply noting which group has the highest median to describing the full distributional story -- the variability, skewness, and unusual observations that together paint a richer picture of differences across provinces.

### Common STATA box plot options

While basic box plots are often sufficient for exploratory analysis, several options can enhance clarity for presentation:

**Marker size for outliers**: If you have many outliers, they may overlap. Reduce marker size with:

```stata
graph box expenditure, over(region) marker(1, msize(tiny))
```

**Box plot schemes**: Apply consistent visual styling using schemes, as with other STATA graphs:

```stata
graph box expenditure, over(region) scheme(s1mono)
```

The `s1mono` scheme uses grayscale, which is useful for documents that will be printed in black and white.

**Horizontal orientation for long labels**: When category names are lengthy, horizontal box plots prevent label overlap:

```stata
graph hbox expenditure, over(province) ///
  title("Household Expenditure by Province")
```

Remember that you can always consult STATA's extensive documentation:

```stata
help graph box
```

This provides complete details on all available options for customizing box plots.

## When box plots are more informative than means

Policy analysts often summarize group differences by comparing means: "Average income in urban areas is 50% higher than in rural areas." While informative, this single number hides important distributional features that may matter greatly for policy design. Box plots reveal these hidden patterns by showing the full shape of each group's distribution.

### Seeing beyond central tendency

Imagine you are evaluating a cash transfer program in Uganda. You compute that the mean monthly expenditure is 120,000 UGX for beneficiary households and 115,000 UGX for non-beneficiaries -- seemingly a modest 5,000 UGX difference. Based on means alone, you might conclude the program has limited impact.

Now examine box plots for the same data:

[PLACEHOLDER: Two box plots side by side comparing beneficiaries and non-beneficiaries. Beneficiaries: median 95,000, Q1 70,000, Q3 130,000, relatively symmetric with few outliers. Non-beneficiaries: median 90,000, Q1 65,000, Q3 115,000, but with a long right tail and several extreme high-value outliers pulling the mean up to 115,000 UGX.]

The box plots tell a different story. While the medians are similar (95,000 vs. 90,000 UGX), the non-beneficiary group shows substantial right skewness with several households reporting extremely high expenditure. These outliers pull the mean up to 115,000 UGX, even though most non-beneficiary households spend less than 115,000 UGX. The beneficiary group shows a more symmetric distribution with the mean close to the median.

This reveals that the program may be achieving two things: (1) raising expenditure for typical beneficiary households, visible in the slightly higher median, and (2) creating a more equal distribution of expenditure among beneficiaries, visible in the reduced skewness. Neither pattern is apparent from comparing means alone. The box plot exposes the full distributional impact of the intervention.

### Detecting differences in variability

Policy interventions may affect not just average outcomes but also inequality within groups. Consider a comparison of test scores across schools that have implemented different teaching approaches. School A and School B both have a mean score of 65, suggesting equivalent performance.

[PLACEHOLDER: Two box plots comparing School A and School B test scores. Both have $\text{median}=65$, but School A has IQR from 55-75 (tight distribution) while School B has IQR from 45-85 (wide distribution). School B also shows more outliers on both ends.]

The box plots reveal that while average performance is identical, the distributions differ markedly. School A shows tight clustering of scores between 55 and 75, indicating relatively uniform student performance. School B shows wide variability with scores ranging from 45 to 85 in the middle 50%, suggesting some students perform very well while others struggle significantly.

For education policy, this distinction matters enormously. School B may need targeted interventions to support struggling students and reduce inequality in outcomes, even though its average performance equals School A's. The mean obscures this critical difference; the box plot exposes it.

### Identifying skewness and its policy implications

Many policy-relevant variables -- income, expenditure, healthcare costs, land holdings -- follow right-skewed distributions where most values cluster at the lower end and a tail extends toward high values. In such cases, the mean substantially exceeds the median because extreme high values pull it upward.

Box plots make skewness immediately visible through two features:

1. The median line position within the box: In right-skewed distributions, the median sits closer to Q1 (the bottom of the box) because values below the median are more compressed than values above it.

2. Whisker lengths: The upper whisker extends much farther than the lower whisker in right-skewed data, reflecting the long tail of high values.

For example, agricultural land holdings in Ethiopia typically show strong right skewness -- many farmers hold small plots, but a few hold very large farms. A box plot comparing land holdings across regions would immediately reveal this skewness:

[PLACEHOLDER: Box plot of agricultural land holdings (hectares) showing: $\text{median}=1.2$ ha positioned near $Q_1=0.8$ ha, $Q_3=2.5$ ha, short lower whisker to minimum 0.2 ha, long upper whisker to 8 ha, with numerous outliers above 8 ha extending to 25 ha.]

This skewness has policy implications. If you use the mean (say, 2.8 hectares) to represent "typical" farm size, you overstate the land available to most farmers, who actually hold closer to the median (1.2 hectares). Interventions designed around the mean size would not fit the reality most farmers face. The box plot prevents this error by showing both the median and the distribution shape.

### Revealing outliers and unusual cases

Outliers in policy data may represent measurement errors, but they often reflect genuinely unusual cases that warrant attention. Box plots flag these observations automatically, prompting investigation.

For instance, in household health expenditure data from Nigeria, a box plot might show several outliers with expenditure ten times the median. These could be:

- Data entry errors (an extra zero was typed)
- Households with catastrophic health events requiring hospitalization
- Extremely wealthy households accessing expensive private care

Each explanation has different policy implications. Errors should be corrected. Catastrophic expenditures suggest the need for health insurance or financial protection mechanisms. Extreme inequality in health spending might indicate unequal access requiring intervention.

The box plot does not tell you which explanation is correct, but it identifies the cases requiring investigation. Without the box plot, these outliers might remain hidden in the mass of data, or they might distort the mean without being detected.

### When means remain useful

This section emphasizes what box plots reveal that means hide, but means still have value. When distributions are approximately symmetric with few outliers, the mean and median are similar, and the mean's mathematical properties become useful (for instance, means are required for calculating total expenditure across all households). Box plots and means are complementary tools, not competitors.

The key is to visualize distributions with box plots before relying solely on means to summarize group differences. Once you understand the distributional shapes, you can decide whether means adequately represent the data or whether reporting medians, IQRs, and visualizations provides a more honest summary.

:::{tip} Checklist: comparing groups with box plots
When creating and interpreting box plots for policy analysis, ask yourself:

- [ ] Are the medians noticeably different across groups?
- [ ] Do groups show different amounts of variability (different IQR lengths)?
- [ ] Is skewness similar or different across groups?
- [ ] Are outliers present? If so, in which groups and in which direction?
- [ ] Does the distribution shape suggest the mean would accurately represent typical values, or would medians be more appropriate?
- [ ] What do distributional differences imply for policy design?

Answering these questions ensures you extract the full story from the data, not just the average.
:::

