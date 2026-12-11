# Choosing the right visualization

One of the most common questions when working with data is: which graph should I use? The answer depends on two key factors: the structure of your data and the question you want to answer. Making the right choice is not just about technical correctness -- it determines whether your audience will understand your findings or miss the point entirely.

Consider a policy researcher analyzing household survey data from rural Malawi. She has information on household agricultural expenditures, crop yields, regional location, farm size categories, and household demographics. Should she create a histogram? A scatter plot? A box plot? The answer depends on what story she needs to tell. If she wants to show how expenditures vary across regions, a box plot makes sense. If she wants to examine whether higher expenditures are associated with better yields, a scatter plot is appropriate. If she simply wants to understand the distribution of expenditures in her sample, a histogram is the right choice.

This section provides a systematic framework for matching visualization types to data structures and research questions. Rather than memorizing rules, you will learn to think through the logic of what you are trying to show and select the graph that best reveals the pattern in your data.


## Decision framework: data type and research question

The process of selecting a visualization begins with two straightforward questions. First, what type of variables are you working with? Second, what relationship or pattern are you trying to reveal? Answering these questions systematically will lead you to the appropriate graph type.


### Understanding your data structure

The most fundamental distinction is between **categorical** and **continuous** variables {cite:p}`diez2019openintro`. Categorical variables divide observations into distinct groups with no inherent ordering or numerical meaning. Examples include region (Northern, Central, Southern), crop type (maize, tobacco, groundnuts), or program participation status (participant, non-participant). Continuous variables, by contrast, take numerical values along a scale. Examples include household income, land area cultivated, or kilograms of fertilizer applied.

This distinction matters because different graph types are designed for different data structures. A histogram, for instance, is meaningless for categorical data -- you cannot create bins for "Northern Region" or "Southern Region." Similarly, a pie chart makes no sense for a continuous variable like income, which has potentially thousands of different values.

The second structural consideration is how many variables you want to visualize simultaneously. Are you examining the distribution of a single variable? Comparing that variable across groups? Exploring the relationship between two continuous variables? Each scenario calls for a different approach.


### Defining your research question

Beyond data structure, your specific research question shapes the visualization choice. Common analytical goals in policy research include:

- **Describing a distribution**: What is the typical value? How spread out are the observations? Are there unusual values?
- **Comparing groups**: Do regions differ in their average outcomes? Is one group more variable than another?
- **Examining relationships**: Are two variables associated? Does one tend to increase when the other increases?
- **Showing composition**: What proportion of the total does each category represent?
- **Tracking change over time**: How has an indicator evolved across months or years?

Return to our Malawi example. If the researcher asks "What is the distribution of agricultural expenditures among households in the sample?", she needs a histogram or box plot showing a single continuous variable. If she asks "Do agricultural expenditures differ across the three regions?", she needs to compare groups -- a box plot with one box per region, or perhaps a bar chart showing average expenditures by region. If she asks "Is there a relationship between agricultural expenditures and crop yields?", she needs a scatter plot showing two continuous variables.

The research question and data structure work together to determine the appropriate visualization. A decision framework helps navigate these choices systematically.


### A systematic approach to graph selection

:::{figure} /_static/figures/B.06.02.1.png
---
align: center
---
:::

The decision tree provides a logical path from your data and question to the appropriate graph type. Start by identifying whether you are working with categorical or continuous variables, and how many variables you want to visualize. Then consider your specific analytical goal. The tree guides you to the visualization that best suits your needs.

For one categorical variable, pie charts and bar charts both show the distribution across categories. Bar charts are generally preferred because they make it easier to compare similar-sized categories {cite:p}`schwabish2014economist`.

For one continuous variable, histograms reveal the shape of the distribution -- whether it is symmetric or skewed, whether there are unusual values, and where most observations fall. Box plots show the same variable but emphasize different features: the median, the middle 50% of observations, and outliers.

When comparing a continuous variable across groups defined by a categorical variable, box plots excel. They allow you to see at a glance whether groups differ in their typical values, their variability, or their outliers.

For two continuous variables, scatter plots are the natural choice. They reveal whether the variables move together (positive association), move in opposite directions (negative association), or show no clear pattern.

This framework is not rigid. Sometimes more than one graph type could work, and trying multiple options helps you see your data from different angles. The goal is not to find the single "correct" answer, but to think systematically about what you want to show and choose a visualization that makes the pattern clear.


## Common graph types at a glance

While STATA offers many specialized visualization options, a small number of graph types cover most needs in policy research. This section provides a quick reference to the most commonly used visualizations, when to use them, and how to create them in STATA.


### Reference table: graph types and STATA commands

The table below summarizes the essential graph types for policy analysis. Each row describes a different data structure and research goal, along with the corresponding visualization and STATA command.

| Data structure | Research question | Graph type | STATA command |
|---|---|---|---|
| One categorical variable | What is the distribution across categories? | Bar chart | `graph bar, over(varname)` |
| One categorical variable | What proportion falls in each category? | Pie chart | `graph pie, over(varname)` |
| One continuous variable | What is the distribution? | Histogram | `histogram varname` |
| One continuous variable, examined by groups | How do distributions differ across groups? | Box plot | `graph box contvar, over(groupvar)` |
| Two continuous variables | What is the relationship between them? | Scatter plot | `scatter yvar xvar` |
| One continuous variable over time | How does it change over time? | Line graph | `twoway line yvar timevar` |

This table is not exhaustive, but it covers the visualizations you will use most often. In the Malawi agricultural expenditure example, each of these graph types might be useful at different stages of the analysis. A histogram shows the overall distribution of expenditures. A box plot compares expenditures across the three regions (Northern, Central, Southern). A scatter plot examines whether households that spend more on inputs achieve higher yields. Each graph reveals a different facet of the data.


### Categorical data: pie charts and bar charts

For categorical variables, pie charts and bar charts both display how observations are distributed across categories. **Pie charts** work best when you want to emphasize that categories represent parts of a whole that sum to 100%. For example, if your survey sample includes 45% of households from the Central Region, 35% from the Southern Region, and 20% from the Northern Region, a pie chart makes the proportional breakdown immediately visible.

However, pie charts have limitations. When categories have similar sizes, it becomes difficult to distinguish them visually. If three regions each contain approximately one-third of households, viewers will struggle to determine which is largest. For this reason, many visualization experts recommend using pie charts sparingly, and only when the proportional interpretation is central to your message {cite:p}`tufte2001visual`.

**Bar charts** overcome this limitation by representing each category with a bar whose height (or length, for horizontal bars) corresponds to the frequency or proportion. Comparing bar heights is easier than comparing pie slice angles or areas, making bar charts more versatile. They accommodate more categories without becoming cluttered, and they clearly show which categories are larger or smaller.

In STATA, creating these graphs is straightforward:

```stata
* Pie chart showing distribution of households across regions
graph pie, over(region)

* Bar chart showing the same information
graph bar, over(region)

* Horizontal bar chart (useful for long category names)
graph hbar, over(region)
```

For our Malawi example, if the researcher wants to show what share of surveyed households cultivate each major crop type (maize, tobacco, groundnuts, other), either graph type could work. A pie chart emphasizes that these categories account for all households. A bar chart makes it easier to see that maize cultivation is twice as common as groundnut cultivation.


### Continuous data: histograms

**Histograms** are the workhorse visualization for understanding the distribution of a continuous variable. They divide the range of values into bins and show how many observations fall into each bin. The resulting pattern reveals the shape of the distribution: whether most values cluster around a central point, whether the data are symmetric or skewed, and whether there are gaps or unusual values.

Consider agricultural expenditures in Malawi. A histogram might reveal that most households spend between 5'000 and 15'000 Malawian kwacha per season, with a long tail of higher-spending households. This right-skewed pattern is common for expenditure and income data -- a few households spend much more than typical, stretching the distribution toward higher values {cite:p}`diez2019openintro`.

In STATA:

```stata
* Basic histogram showing distribution of agricultural expenditures
histogram agr_expenditure

* Histogram with percentages on the y-axis (easier to interpret)
histogram agr_expenditure, percent

* Histogram with overlaid normal curve (for assessing normality)
histogram agr_expenditure, percent normal
```

The choice of bin width affects the histogram's appearance. Too few bins and you lose detail; too many bins and the pattern becomes noisy. STATA selects a reasonable default, but you can adjust using the `bin()` option if needed. For most exploratory work, the default serves well.


### Comparing groups: box plots

When you want to compare a continuous variable across categories, **box plots** provide a compact and informative display. Each box shows the distribution for one group, allowing you to compare centers, spreads, and outliers at a glance.

A box plot displays five key values: the minimum, the first quartile (Q1), the median, the third quartile (Q3), and the maximum {cite:p}`diez2019openintro`. The box itself spans from Q1 to Q3, containing the middle 50% of observations. A line inside the box marks the median. Whiskers extend to the most extreme values within 1.5 times the interquartile range, and any observations beyond the whiskers appear as individual points, flagged as potential outliers.

This compact representation makes it easy to answer questions like: Which region has higher typical expenditures? Which region shows more variability? Are there unusual households with extremely high or low expenditures?

In our Malawi example:

```stata
* Box plot comparing agricultural expenditures across regions
graph box agr_expenditure, over(region)
```

The resulting graph might show that the Central Region has the highest median expenditure, the Southern Region has the widest spread (indicating more variability among households), and the Northern Region has two outliers with unusually high expenditures. All of this information is visible in a single graph, making box plots particularly valuable for comparing multiple groups.


### Relationships between continuous variables: scatter plots

**Scatter plots** visualize the relationship between two continuous variables by plotting each observation as a point, with one variable on the horizontal axis and the other on the vertical axis. The resulting pattern reveals whether the variables are associated -- whether they tend to increase together (positive association), move in opposite directions (negative association), or show no clear relationship.

By convention, the variable you think of as the outcome or response goes on the vertical ($y$) axis, while the predictor or explanatory variable goes on the horizontal ($x$) axis. In our Malawi example, if we hypothesize that higher agricultural expenditures lead to higher crop yields, yield belongs on the y-axis and expenditure on the x-axis:

```stata
* Scatter plot examining relationship between expenditures and yields
scatter crop_yield agr_expenditure
```

If the resulting scatter plot shows an upward pattern -- points clustering along an imaginary line that slopes up from left to right -- this suggests a positive association. Households that spend more on agricultural inputs tend to achieve higher yields. If points are widely scattered with no clear pattern, the variables may not be strongly related. Scatter plots also reveal outliers: observations that deviate from the general pattern and may warrant further investigation.

Scatter plots form the visual foundation for regression analysis, which you will encounter in Chapter B.7. For now, they serve as a powerful exploratory tool for identifying relationships between variables.


## Policy context matters

Choosing the right graph type is not purely a technical decision. The policy context -- your audience, your purpose, and the story you need to tell -- shapes which visualization will be most effective. The same data may call for different graphs depending on whether you are exploring patterns for your own understanding or communicating findings to decision-makers.


### Audience and purpose shape visualization choices

A visualization created for your own exploratory analysis can be rough. You understand the context, you know what the variables represent, and you are looking for patterns to guide further investigation. Default STATA output without extensive customization often suffices for this purpose.

But when you present findings to policymakers, program managers, or the public, standards change. Your audience has limited time, may lack statistical training, and needs to grasp the key message quickly. A cluttered or poorly labeled graph wastes their time and reduces your credibility. A clear, well-designed visualization makes your evidence accessible and persuasive.

Consider our Malawi researcher again. When conducting exploratory data analysis, she might create a dozen quick histograms and scatter plots with minimal formatting, trying different variables and transformations to understand the data structure. But when she presents findings to the Ministry of Agriculture on regional disparities in agricultural productivity, she will create a single, carefully designed box plot that clearly shows how the three regions differ. The graph will have a descriptive title, clearly labeled axes with units, and a note indicating the data source and sample size. Every element serves the goal of communicating the finding clearly.


### The same data, different visualizations for different questions

Return to the agricultural expenditure data from Malawi. Depending on what question the researcher wants to answer, the same underlying dataset calls for different visualizations.

**Question 1**: What is the overall distribution of agricultural expenditures among rural households?

For this question, a histogram is appropriate. It shows the shape of the distribution, revealing that most households spend a modest amount with a small number spending substantially more.

**Question 2**: Do agricultural expenditures differ across Malawi's three regions?

Now we are comparing groups, so a box plot works well. It shows not just the typical (median) expenditure in each region, but also the spread and the presence of outliers. A bar chart showing average expenditures by region could also work, though it would hide information about variability and outliers.

**Question 3**: Are higher agricultural expenditures associated with higher crop yields?

This question asks about the relationship between two continuous variables, making a scatter plot the natural choice. It reveals whether the hypothesized positive association appears in the data.

**Question 4**: What share of households in our sample come from each region?

This is a question about composition. Either a pie chart or a bar chart would work, with a bar chart generally preferred for ease of comparison.

Each question leads to a different visualization, even though all draw on the same dataset. Effective data analysts think carefully about the question before choosing the graph.


### Professional context: what story are you telling?

In policy research, visualizations do more than display numbers -- they tell stories that inform decisions. A graph showing that educational attainment has stagnated might support an argument for increased investment in schools. A scatter plot revealing no relationship between a policy intervention and outcomes might lead to program redesign.

Because visualizations carry persuasive power, you have an ethical responsibility to design them honestly. Misleading graphs -- whether through manipulated axes, selective data presentation, or inappropriate graph types -- undermine trust in evidence-based policy. Chapter A.5 discussed research ethics more broadly; those principles apply directly to visualization. You should design graphs to help your audience understand the data truthfully, not to persuade them toward a predetermined conclusion.

Ask yourself: Would I present this graph the same way if the data contradicted my preferred policy position? If the answer is no, revisit your design choices.

The best graph, ultimately, is the one your audience understands and trusts. Technical correctness matters, but so do clarity, honesty, and relevance to the policy question at hand. As you develop your data visualization skills, keep both the technical and contextual dimensions in mind.

