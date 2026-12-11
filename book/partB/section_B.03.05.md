# Data visualization

Before analyzing data, we must look at it. Visualization serves two equally important purposes in policy research. First, it is an analytical tool that helps researchers explore data, identify patterns, spot errors, and generate hypotheses. Second, it is a communication tool that conveys findings to policymakers, stakeholders, and the public. Both purposes require understanding what different visualizations show, how to create them appropriately, and how they can mislead.

## Why visualize data?

Data tables are precise but overwhelming. Consider a dataset with 500 observations and 20 variables -- 10,000 numbers. Reading through this table reveals little about patterns or relationships. A well-designed graph can reveal what hundreds of numbers obscure.

Visualization serves four main purposes in policy research:

**Show variation across units and time.** Policy interventions target variation -- differences between regions, changes over time, disparities across groups. Graphs make this variation visible. For example, a time series graph showing monthly unemployment rates across Indonesian provinces immediately reveals which regions experience the most volatility and whether patterns are synchronized or divergent.

**Explore patterns in data.** Before conducting formal statistical tests, researchers use graphs to understand their data. Is the relationship between education spending and test scores linear or curved? Are there outliers that might drive results? Do missing data cluster in certain time periods? Exploratory visualization answers these questions and shapes subsequent analysis.

**Reduce complexity.** Large datasets contain more information than human minds can process. Visualization distills complexity into interpretable form. A box plot comparing income distributions across five regions conveys in seconds what pages of summary statistics cannot.

**Tell a story.** Policymakers and the public lack time to read detailed statistical tables. An effective graph conveys the essential message immediately. When the World Health Organization presents vaccination coverage data to national health ministers, a map showing geographic gaps in coverage communicates urgency far more effectively than a spreadsheet.

Visualization also serves a critical quality control function. Visual inspection often reveals data problems that summary statistics miss. A histogram showing test scores ranging from 0 to 500 on a 100-point scale immediately flags a data entry error. A scatter plot might reveal that all observations for one variable cluster at exactly the same value, suggesting measurement problems.

## Matching variable types to visualizations

The fundamental principle of effective visualization is matching graph type to variable type. Each visualization technique is designed for specific kinds of data. Using the wrong type obscures rather than reveals patterns.

### Bar charts for categorical data

**Purpose:** Compare values across categories

Bar charts display data for categorical variables -- nominal or ordinal variables where each observation belongs to one of several discrete groups. The height of each bar represents the value for that category (often frequency, percentage, or mean of some outcome). Bars are typically separated by small gaps to emphasize that categories are discrete, not continuous.

**Example: Government budget allocation across sectors**

Consider data from Ghana's 2020 national budget showing expenditure allocation across five major sectors: education (24%), health (12%), infrastructure (18%), agriculture (15%), and administration (31%). A bar chart immediately reveals that education and administration receive the largest shares, while health receives the smallest despite being critical for development.

:::{container} placeholder
**Vertical bar chart** showing five bars representing the five sectors, heights proportional to budget percentages.
:::

The bars should have equal widths. This is essential because the human eye judges magnitude by area, not just height. Bars with unequal widths create misleading visual impressions. For example, if the education bar were twice as wide as the health bar, the visual area difference would be four times the actual difference in budget shares.

Bar charts can be oriented vertically or horizontally. Vertical bars work well when category names are short. Horizontal bars accommodate longer category names that would overlap if displayed vertically.

**Example: Policy implementation status across countries**

The International Labour Organization tracks ratification of Convention 183 on maternity protection across countries. A horizontal bar chart comparing 15 Southern African Development Community member states shows implementation status (ratified, signed but not ratified, not signed). Horizontal orientation allows full country names to be displayed clearly without rotation or abbreviation.

:::{container} placeholder
**Horizontal bar chart** showing 15 countries along Y-axis, with bars extending right showing three different patterns/colors for three implementation statuses.
:::

Bar charts can display multiple series to show comparisons. For example, comparing budget allocations before and after a fiscal reform would show two bars for each sector -- one for 2018, one for 2022 -- using different colors or patterns to distinguish the years.

**Creating bar charts in STATA:**

```stata
graph bar, over(sector)
```

This basic command creates a bar chart where `sector` is a categorical variable. If the variable has value labels assigned, STATA uses them automatically to label each bar.

For horizontal bars:

```stata
graph hbar, over(sector)
```

### Histograms for continuous data distributions

**Purpose:** Show the distribution of a continuous variable

While bar charts show categorical data, histograms display the distribution of continuous variables. A histogram divides the range of values into intervals (called bins) and shows how many observations fall into each interval. Unlike bar charts, histogram bars touch because the data form a continuum.

**Example: Household income distribution**

Data from Vietnam's 2020 Living Standards Survey includes monthly household income for 9,000 households. A histogram reveals the shape of the income distribution.

:::{container} placeholder
**Histogram** showing household income distribution.
:::


This histogram immediately reveals several important features:

**Center:** Most households have incomes between 5 million and 15 million dong per month.

**Spread:** Income ranges from near zero to over 45 million, indicating substantial inequality.

**Skewness:** The distribution has a long right tail. Many households have incomes substantially above the center, but few have incomes far below. This positive skew is typical of income distributions.

**Modality:** The distribution has one clear peak (unimodal), not multiple peaks that might indicate distinct subgroups.

The choice of interval width affects what the histogram reveals. Too few intervals (for example, just three intervals spanning the entire range) would show insufficient detail. Too many intervals (for example, 50 narrow intervals) create a jumbled appearance where random variation obscures the underlying pattern. As a rule of thumb, 5 to 10 intervals work well for most distributions, though this depends on sample size.

**Technical note on unequal intervals:** When intervals have unequal widths, bar heights must be adjusted. The height should equal the relative frequency divided by the interval width. This ensures that the area of each bar ($\text{height} \times \text{width}$) correctly represents the frequency. Without this adjustment, wider intervals appear more important than they actually are simply because they cover more space.

**Creating histograms in STATA:**

```stata
histogram income
```

By default, STATA displays density on the Y-axis, which can be difficult to interpret. To show percentages or frequencies instead:

```stata
histogram income, percent
histogram income, frequency
```

To specify the number of intervals:

```stata
histogram income, bin(8)
```

### Time series graphs for change over time

**Purpose:** Show how a variable changes across time

Time series graphs (also called line charts) display one or more continuous variables measured at multiple time points. They excel at revealing trends, turning points, seasonal patterns, and the timing of changes.

**Example: Infant mortality trends**

Consider data from the World Health Organization on infant mortality rates (deaths per 1,000 live births) for Bangladesh, Kenya, and Peru from 2000 to 2020. A time series graph makes patterns immediately visible.

:::{container} placeholder
**Line graph** showing infant mortality rates declining over time for several countries.
:::

This graph immediately reveals several insights. All three countries experienced substantial declines in infant mortality over this period, indicating progress in child health. Bangladesh started with the highest rate but achieved the steepest decline, falling from 65 to 25 deaths per 1,000 births. Peru maintained the lowest rate throughout and approached developed-country levels by 2020. The relatively parallel trends suggest that global health improvements affected all three countries, though from different starting points.

Time series graphs depend critically on consistent time intervals. If the graph showed annual data from 2000 to 2018, then switched to quarterly data for 2019-2020, the visual impression would be distorted. The compressed annual intervals and expanded quarterly intervals would create a false impression of trend changes. Always use equal spacing on the time axis.

**Scale choices matter.** The same data can tell different stories depending on whether we use an arithmetic or logarithmic scale. On an arithmetic scale, absolute changes appear equal. A decline from 60 to 50 deaths looks the same as a decline from 30 to 20 deaths -- both represent 10 fewer deaths. On a logarithmic scale, proportional changes appear equal. A 50% reduction appears the same regardless of the starting level. For variables that grow exponentially (such as GDP over long periods) or where proportional changes matter more than absolute changes, logarithmic scales are appropriate.

**Context adjustments** often improve interpretation. Population growth means that total numbers can rise even as per-capita rates fall. Inflation means that nominal values grow even when real values stagnate. For cross-country comparisons, currency conversion and purchasing power adjustments matter. Time series graphs should clearly indicate whether values are raw, per capita, inflation-adjusted, or otherwise transformed.

**Creating time series graphs in STATA:**

Before creating time series graphs, inform STATA which variable represents time:

```stata
tsset year
```

Then create the graph:

```stata
tsline infant_mortality
```

To plot multiple series:

```stata
tsline mortality_bangladesh mortality_kenya mortality_peru
```

### Scatter plots for relationships between variables

**Purpose:** Show the relationship between two continuous variables

Scatter plots display each observation as a point positioned according to its values on two continuous variables. They reveal whether variables are related (and if so, whether positively or negatively), the strength of the relationship, whether it is linear or nonlinear, and which observations are outliers.

**Example: Education spending and learning outcomes**

The Programme for International Student Assessment (PISA) assesses 15-year-old students' reading, mathematics, and science skills across countries. Consider data from 45 countries showing the relationship between annual per-student education expenditure (in thousands of US dollars, purchasing power adjusted) and mean mathematics scores.

:::{container} placeholder
**Scatter plot** shows annual per-student expenditure from 0 to 25 thousand dollars. Y-axis shows mean PISA mathematics score from 350 to 550.
:::

This scatter plot reveals a positive but imperfect relationship. Countries that spend more per student tend to achieve higher scores, but the relationship is far from deterministic. Vietnam achieves excellent results (scores above 520) despite relatively low spending (under 4,000 dollars per student), suggesting that spending alone does not determine outcomes. Qatar spends over 15,000 dollars per student but achieves middling scores around 420, indicating that money without effective policies yields limited returns. The pattern is roughly linear, though with substantial scatter around any fitted line.

**Convention:** The explanatory variable (the one we think might influence the other) typically appears on the horizontal X-axis. The dependent variable (the one we think might be influenced) appears on the vertical Y-axis. This convention implies a causal direction -- $X$ affects $Y$ -- though scatter plots alone cannot prove causation.

Scatter plots can be enhanced with fitted lines that summarize the relationship. A straight line shows the average linear relationship. Curved lines (polynomial or non-parametric fits) reveal non-linear patterns. Different colors or symbols can distinguish subgroups (for example, African countries in blue, Asian countries in red, Latin American countries in green) to show whether relationships vary across regions.

**Creating scatter plots in STATA:**

```stata
scatter math_score expenditure
```

The first variable appears on the Y-axis, the second on the X-axis. To add country name labels to each point:

```stata
scatter math_score expenditure, mlabel(country_name)
```

### Box plots for comparing distributions

**Purpose:** Show distribution summaries and compare across groups

Box plots (also called box-and-whisker plots) provide compact visual summaries of distributions. They display five key statistics: the minimum, first quartile (25th percentile), median (50th percentile), third quartile (75th percentile), and maximum. Modified box plots also identify outliers as separate points beyond the whiskers.

**Components of a box plot:**
- The box spans from the first quartile to the third quartile, containing the middle 50% of observations
- A line inside the box marks the median
- Whiskers extend from the box edges toward the minimum and maximum, but stop at the most extreme values within 1.5 times the interquartile range from the box
- Individual points beyond the whiskers represent outliers -- observations unusually far from the main distribution

**Example: Regional inequality in child malnutrition**

Data from India's National Family Health Survey measures stunting (height-for-age) among children under five years across 28 states and 8 union territories. Box plots comparing four major regions reveal regional patterns.

:::{container} placeholder
**Several box plots** shows the percentage of children stunted for different country regions.
:::

This visualization immediately reveals several insights. Southern states achieve the lowest stunting rates with the most consistent performance -- the box is narrow and positioned lowest on the scale. Eastern states show both high median stunting and wide variation, with some states exceeding 50% stunting. The North shows high median stunting but less variability than the East. The West shows moderate median stunting but the widest variation, including one positive outlier (Goa) with exceptionally low stunting around 18%.

Box plots excel at comparing multiple groups side-by-side. While comparing five or six histograms becomes visually cluttered, comparing 10 or even 20 box plots remains clear because each summary is compact. This makes box plots ideal for policy applications like comparing outcomes across many regions, schools, or time periods.

**Creating box plots in STATA:**

```stata
graph box stunting, over(region)
```

This creates side-by-side box plots for the variable `stunting`, with one box per category in `region`.

### Other visualization types

**Maps** display geographic patterns by coloring regions according to variable values. Choropleth maps color administrative units (countries, provinces, districts) based on data values -- darker colors might represent higher values. Point maps place symbols at specific locations. Maps excel at revealing spatial clustering and regional disparities.

For example, a choropleth map showing COVID-19 vaccination rates across Colombian municipalities might reveal that urban centers achieved high coverage quickly while remote rural areas lagged, suggesting that transportation infrastructure rather than vaccine supply limited rollout. Maps require geographic data (coordinates or boundary files) and more specialized tools than the basic graph types covered here.

**Network graphs** display relationships between entities as nodes (points) connected by edges (lines). They reveal social connections, trade relationships, or organizational structures. For example, a network graph of international food trade might show that a few countries act as central hubs connecting otherwise disconnected regions, revealing vulnerabilities if those hubs experience production shocks. Network analysis is an advanced topic beyond the scope of this introductory chapter.

## Visualization ethics and common mistakes

Graphs should help people understand data, not admire artwork {cite:p}`smith2015essential`. The goal is to display data accurately and encourage readers to think about what the data reveal. Yet graphs can mislead -- sometimes through innocent mistakes, sometimes through deliberate manipulation. Understanding common pitfalls helps us both avoid creating misleading graphs and critically evaluate graphs we encounter in policy documents.

### Omitting the origin

A graph that omits the origin (zero point) magnifies small changes, making them appear more dramatic than they are. Consider a graph showing tax revenue increasing from 18.2% to 18.8% of GDP over five years. If the Y-axis runs from 18% to 19%, the visual impression suggests nearly doubling. If the Y-axis runs from 0% to 20%, the change appears modest -- which it is.

Omitting the origin is sometimes appropriate to show detail in a specific range. If we are tracking whether a central bank maintains inflation within a 2-4% target range, a graph with a Y-axis from 0% to 4% would compress all variation into the top half, making deviations from target hard to see. A Y-axis from 0% to 20% would be even worse. A Y-axis from 1.5% to 4.5% focused on the relevant range makes sense.

The ethical issue is not omitting the origin per se, but doing so without being explicit. Axis numbers should always be shown. If the origin is omitted, this should be obvious from the axis labels, not hidden.

### Selective time periods

Choosing when a time series graph begins and ends can dramatically alter the message. Stock market returns look excellent if we show January 2010 to December 2019 (a long bull market). They look catastrophic if we show January 2008 to December 2009 (financial crisis and initial recovery). Both are accurate but tell opposite stories.

The ethical principle is to use the longest time series available unless there is a clear substantive reason for a shorter period. If space constraints or changed measurement methods require a shorter period, acknowledge that other periods might tell different stories. When evaluating graphs created by others, always ask: Why does the graph start and end at these particular dates? Would different dates change the message?

### Chartjunk

Edward Tufte coined the term "chartjunk" for decorative elements that distract from data {cite:p}`smith2015essential`. Examples include unnecessary three-dimensional effects, decorative patterns filling bars, clashing colors, excessive grid lines, and pictorial embellishments. These elements reduce comprehension rather than enhance it.

Tufte's principle is to maximize the "data-to-ink ratio" -- the proportion of a graph's ink devoted to representing data rather than decoration. Every element should serve a purpose. Grid lines help readers estimate values, so they serve a purpose, but should be subtle (light gray) so they don't compete with the data. Three-dimensional bar charts serve no purpose because the third dimension represents nothing and makes heights harder to compare accurately.

**Good graph checklist**

Before finalizing any visualization, verify:
- Axes are labeled with units clearly indicated
- Scale intervals are consistent throughout
- Origin is included or its omission is obvious from axis labels
- Time period is appropriate (longest available or omission justified)
- Bar widths are equal (or histogram heights are density-adjusted for unequal intervals)
- Unnecessary decoration is removed
- Source is cited
- Sample size is indicated
- Any transformations are explained (for example, "logarithmic scale" or "inflation-adjusted")
- Title clearly states what the graph shows

## Choosing the right visualization

The decision guide for selecting visualizations flows from the types of variables you want to display and the message you want to convey.

**Showing the distribution of one continuous variable:** Use a histogram or box plot. Histograms reveal shape details (skewness, multiple peaks). Box plots are more compact and better for comparing many groups.

**Comparing values across categories:** Use a bar chart. Vertical bars work well for short category names. Horizontal bars accommodate longer names.

**Showing change over time:** Use a time series graph (line chart). Multiple lines can compare trends across groups or variables.

**Showing relationships between two continuous variables:** Use a scatter plot. Consider adding a fitted line to summarize the relationship.

**Comparing distributions across multiple groups:** Use side-by-side box plots. They show medians, spread, and outliers compactly for many groups.

**Showing geographic patterns:** Use a map (choropleth or point map). Requires geographic data and more specialized tools.

:::{figure} /_static/figures/B.03.05.7.png
---
align: center
---
Visualization decision tree.
:::

## Visualization for different audiences

The same data requires different visualizations depending on the audience. Three audience types have different needs and expectations.

**Technical audiences** (researchers, statisticians) can handle complexity. Graphs for academic journals or technical reports might include confidence intervals, multiple series, statistical annotations, and detailed legends. These audiences understand conventions and appreciate thoroughness.

**Policymakers** need simpler, cleaner visualizations focused on the key message. They have limited time and want actionable insights, not methodological details. Use straightforward graph types (bar charts, line charts), limit to one or two series per graph, emphasize trends and comparisons, and avoid technical jargon in labels and titles.

**Public and media audiences** need the simplest presentation. One clear message per graph. Use intuitive visuals with minimal text. Provide context through comparisons to familiar quantities. For example, rather than stating "carbon emissions increased by 500 million tonnes," state "carbon emissions increased by 500 million tonnes, equivalent to adding 100 million cars to the roads."

Consider unemployment data as an example. For a technical audience, show a time series with confidence intervals around the estimate, separate lines for different demographic groups, shaded regions indicating recession periods, and seasonal adjustment noted. For policymakers, show a simple line chart with current rate, trend direction, and comparison to the government's target. For the public, show a bar chart comparing the current year to the previous year with a simple percentage indicating the change.

## Practical considerations

**Color choices** affect accessibility and printing. Use colorblind-friendly palettes that distinguish colors for people with color vision deficiencies (avoid red-green combinations). Ensure colors distinguish when printed in black and white. Consider cultural meanings -- colors carry different associations in different contexts.

**Accessibility** requires high contrast between data and background, readable label sizes, and alternative text descriptions for digital formats so screen readers can convey content to visually impaired users.

**File formats** matter for different uses. Vector formats (PDF, SVG) scale without quality loss and are ideal for publications. Raster formats (PNG, JPG) have smaller file sizes and work well for web pages and presentations but lose quality when enlarged.

