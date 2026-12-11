# Making data visible

In Chapter B.1, we explored why visualization matters for understanding data and communicating findings. We saw examples of histograms, scatter plots, and box plots, and discussed how different graph types reveal different patterns in data. Now we turn to the practical question: how do we create these visualizations using STATA?

This chapter bridges conceptual understanding with technical implementation. By the end, you will be able to explore any dataset systematically through visualization, create appropriate graphs for different research questions, and produce professional-quality graphics for policy audiences.

## Why visualize?

Consider a simple question about household welfare in Ghana: how does consumption expenditure vary across households? We could examine this question using a table showing summary statistics for the 8,687 households in the Ghana Living Standards Survey Round 6 (GLSS6). The table might show the minimum value, maximum value, mean, median, and standard deviation. These five numbers would tell us something about the distribution of household consumption.

But now look at the same data visualized as a histogram:

:::{container} placeholder
**Histogram** showing distribution of household consumption expenditure in GLSS6.
:::

The pattern becomes immediately visible. Most households cluster at lower consumption levels. The distribution is heavily right-skewed, with a long tail of higher-consuming households. We can see that the "typical" household consumes far less than the mean would suggest because a small number of high-consuming households pull the average upward. This insight emerges in seconds from the graph, but requires careful thought to extract from a table of numbers.

This illustrates the human brain's remarkable capacity to process visual information. We perceive patterns, identify outliers, and compare groups much more rapidly and accurately through visualization than through tables of numbers {cite:p}`tufte2001visual`. A well-designed graph can reveal in moments what might take hours to discover through numerical analysis alone.

Visualization serves policy research in two essential ways. First, graphs help us **explore and understand data**. When working with a new dataset, creating visualizations reveals the structure of the data, identifies potential problems, and generates hypotheses about relationships worth investigating further. Second, graphs help us **communicate findings** to others. Policymakers, stakeholders, and the public engage with visual information more readily than with tables of regression coefficients or statistical tests. A clear, honest graph can be more persuasive than pages of text.

In the context of policy research, this dual role becomes particularly important. Policy audiences are often busy, may lack technical training in statistics, and need to understand findings quickly and accurately. A visualization that clearly shows how school enrollment varies across regions, or how health outcomes differ between programme participants and non-participants, can be more effective than any amount of written explanation.

## Two purposes: exploration and communication

When we create visualizations, we typically serve one of two distinct purposes, each with different standards and requirements.

**Exploratory graphics** are for the researcher's eyes. These are the graphs you create while trying to understand your data -- quick, iterative visualizations that help you spot patterns, identify outliers, check assumptions, and generate hypotheses. When exploring the Ghana Living Standards Survey data, you might create dozens of histograms to examine the distribution of each variable, scatter plots to look for relationships between consumption and other household characteristics, and box plots to compare outcomes across regions. These graphs do not need to be polished or beautiful. They need to be fast and informative.

**Presentation graphics** are for your audience. These are the graphs that appear in reports, policy briefs, academic papers, and presentations. They communicate your findings clearly and persuasively to readers who did not conduct the analysis. These graphs require careful attention to labels, titles, colors, and design choices. Every element should help the viewer understand the message quickly and accurately.

The same graph type might serve both purposes, but at different stages. Consider a scatter plot showing the relationship between years of education and household consumption in Ghana:

:::{container} placeholder
Basic **scatter plot** created with default STATA settings.
:::

This exploratory version serves perfectly well for initial analysis. You can quickly see a positive relationship between education and consumption, identify the general pattern, and spot a few outliers. But compare this to a presentation-ready version of the same graph:

:::{container} placeholder
Polished **scatter plot** of the same data.
:::

The second version communicates the same information but meets a different standard. It can stand alone without explanation. The title tells the viewer what the graph shows, the axis labels are clear and include units, and a source note establishes credibility. A non-technical reader can understand the finding immediately.

In practice, your workflow typically moves from exploration to communication. You begin by exploring the data through multiple quick visualizations. As you develop understanding, you refine the most important graphs for presentation. STATA makes this progression natural -- default graph settings work well for exploration, and customization options allow you to produce publication-quality graphics when needed.

Consider a policy example. A Ministry of Health analyst examining healthcare utilization patterns might explore the data by creating:
- Histograms of healthcare visits by household
- Box plots comparing utilization across regions
- Scatter plots of utilization versus household characteristics
- Bar charts of insurance coverage by demographic groups

Most of these graphs will never be seen outside the analyst's office. But when the analysis reveals that rural households utilize healthcare facilities substantially less than urban households even after controlling for income, the analyst creates a carefully designed graph showing this pattern for the Minister's briefing document. This presentation graph serves a different purpose and requires different standards than the exploratory graphs that led to the finding.

Throughout this chapter, we will emphasize both purposes. The technical skills you develop -- creating histograms, box plots, and scatter plots -- serve exploration and communication equally. But we will also address how to transform exploratory graphs into presentation-ready graphics through customization and design choices.

## STATA's graphing capabilities

STATA provides comprehensive built-in support for creating visualizations. You do not need to install additional software or learn multiple tools. The same STATA installation you use for data management, descriptive statistics, and regression analysis also creates publication-quality graphics.

The core graph commands we will cover in this chapter include:

- `histogram` -- for examining distributions of continuous variables
- `graph bar` -- for comparing categorical data
- `graph box` -- for comparing distributions across groups
- `scatter` -- for examining relationships between two continuous variables

Each command has numerous options for customization, but the basic syntax remains simple and consistent. A histogram of household consumption requires just two words:

```stata
histogram consumption
```

This simplicity supports exploration. When you want to quickly check the distribution of a variable, you type the command and see the result immediately. As your needs become more sophisticated, you can add options to control appearance, add labels, and refine the output.

STATA graphs can be exported in multiple formats. For inclusion in documents (Word, LaTeX), PDF format preserves quality at any size. For presentations or web use, PNG format works well. The export process is straightforward:

```stata
graph export "figure1.pdf"
```

Perhaps most importantly for policy research, STATA graphs are **reproducible**. When you create graphs by writing commands in a do-file rather than using point-and-click menus, your entire analysis workflow becomes documented and repeatable. A colleague can run your do-file and produce exactly the same visualizations. Six months later, when you need to update the analysis with new data, you simply run the same commands. This reproducibility is essential for transparent, credible policy research.

As we discussed in Chapter B.2, the do-file workflow extends naturally to visualization. Your do-file might load data, clean variables, create descriptive statistics, and then generate the key visualizations for your analysis -- all in one reproducible script. When you discover an error in data cleaning, you fix it once and re-run the entire script. Every graph updates automatically with the corrected data.

In the sections that follow, we will explore each graph type systematically. For each, we will cover when to use it, how to create it in STATA, how to interpret the results, and how to customize it for professional presentation. Along the way, we will build your capacity to conduct systematic exploratory data analysis and to communicate findings effectively through visualization.

The goal is not to memorize every option of every command. STATA's help system provides comprehensive documentation that you can reference as needed. Rather, the goal is to develop judgment about which visualizations serve which purposes, skill in creating and customizing graphs efficiently, and critical awareness of how design choices affect interpretation. These capabilities will serve you throughout your career in policy research, regardless of which specific datasets or policy questions you encounter.

