# Common mistakes and ethical considerations

Data visualization is a powerful tool for understanding and communicating evidence, but this power comes with responsibility. Poorly designed graphs can mislead audiences, whether through honest mistakes or deliberate manipulation. This section identifies common errors in creating and interpreting visualizations and addresses the ethical obligations researchers face when presenting data visually.

Understanding these pitfalls serves two purposes. First, it helps you avoid mistakes in your own work, ensuring your visualizations accurately represent the data and support sound policy decisions. Second, it equips you to critically evaluate visualizations produced by others -- a crucial skill when research evidence is increasingly communicated through charts and graphs.

## Technical mistakes

Technical errors in visualization arise from choosing inappropriate graph types, making poor design decisions, or misusing STATA commands. While usually unintentional, these mistakes can seriously distort how audiences understand your data.

### Using the wrong graph type for your data

The most fundamental mistake is selecting a graph type that does not match your data structure. This happens when researchers focus on what a graph looks like rather than what it is designed to show.

Consider a researcher examining household composition in a Nigerian community using LSMS data. They want to show the distribution of household sizes (a continuous variable) but create a pie chart instead of a histogram. Pie charts are designed for categorical data -- they show how a whole divides into distinct parts. Household size is continuous (1, 2, 3, 4, 5 members, etc.), and a pie chart would either require artificial binning or produce an incomprehensible number of slices. A histogram would show the distribution clearly.

Similarly, using a histogram for categorical data produces misleading results. If you want to show how many health facilities in Bangladesh fall into different ownership categories (government, private, NGO), a bar chart is appropriate. A histogram would suggest these categories exist on a continuum when they do not.

The decision tree from section B.4.2 provides guidance, but the underlying principle is straightforward: categorical data requires categorical visualizations (pie or bar charts), continuous data requires distributional visualizations (histograms, box plots), and relationships between two continuous variables require scatter plots. When in doubt, think about what question you are trying to answer and what pattern you want to reveal.

### Misleading axis scales

Axis manipulation is one of the most common ways graphs mislead audiences. The most frequent problem occurs when bar charts do not start at zero on the value axis.

[PLACEHOLDER: Two side-by-side bar charts showing the same data (e.g., literacy rates in three Vietnamese provinces: 87%, 89%, and 91%). Left chart has y-axis starting at 0%, showing modest differences. Right chart has y-axis starting at 85%, making the same differences appear dramatic. Caption: "The same data tells very different stories depending on where the y-axis begins."]

When the y-axis starts at 85% instead of 0%, the visual heights of bars exaggerate small differences. A bar twice as tall as another suggests a value twice as large, but when the axis is truncated, this relationship breaks down. Viewers instinctively judge bar lengths, not the numeric values on the axis, making truncated charts fundamentally misleading.

This rule applies specifically to bar charts because viewers interpret bar lengths as proportional to values. For line graphs showing change over time, starting at zero may not always be necessary or appropriate. A line graph showing Ghana's GDP growth rate over ten years might reasonably use an axis ranging from -2% to 8% rather than starting at zero, because the focus is on the pattern of change, not absolute magnitudes {cite:p}`few2012show`.

The key question is: does your axis scale accurately represent the relationship you want to convey? If you truncate a bar chart's axis, ask yourself whether this choice helps your audience understand the data or whether it exaggerates differences to make your findings appear more dramatic.

### Overloading graphs with too much information

In attempting to be comprehensive, researchers sometimes create graphs so dense with information that they become impossible to interpret. A scatter plot with fifteen different colors representing fifteen countries, each with multiple data series, overwhelms rather than informs.

Consider a researcher examining agricultural productivity across multiple crops in Malawi using LSMS data. They create a single line graph showing yields over time for maize, tobacco, groundnuts, rice, cassava, sweet potato, beans, and sorghum -- eight overlapping lines in different colors, impossible to distinguish. The researcher wants to show "agricultural trends," but the graph shows nothing clearly.

The solution is usually to split complex information across multiple focused graphs. Create separate panels for major crops, or show only the three most important crops in one graph with others in a supplementary figure. Each graph should communicate one clear message.

[PLACEHOLDER: Example of an overloaded graph with 8-10 overlapping lines versus a clean alternative showing 3 key series in separate small-multiple panels. Data could show crop yields over time from Tanzania LSMS.]

### Making labels illegible

A graph with excellent data but unreadable text fails its purpose. Common problems include text that is too small, overlapping labels, and using variable names instead of descriptive labels.

Variable names like `hh_inc_q4_2022` mean something to you when writing code, but they mean nothing to your audience. Axis labels should describe the measure in plain language: "Household income, fourth quarter 2022 (Ugandan Shillings)."

Text size matters enormously. A graph that looks perfect on your computer screen may become illegible when shrunk to fit in a policy brief. Always view exported graphs at their final size before including them in documents. If you cannot read the axis labels comfortably, neither can your audience.

In STATA, you can adjust label sizes and orientations when they overlap:

```stata
// Labels overlap when there are many categories
graph bar, over(district)

// Fix by making labels smaller and angling them
graph bar, over(district, label(angle(45) labsize(small)))

// Or use horizontal bars for better readability
graph hbar, over(district)
```

When category names are long (as they often are for administrative regions or program types), horizontal bar charts usually provide better readability than vertical ones.

### Poor color choices

Color should enhance understanding, not hinder it. Two common problems are using colors that some viewers cannot distinguish and using colors with insufficient contrast.

Approximately 8% of men and 0.5% of women have some form of color vision deficiency, most commonly difficulty distinguishing red from green {cite:p}`simunovic2010colour`. A graph that uses red and green to distinguish two critical categories -- say, districts that did and did not meet vaccination targets -- will be incomprehensible to colorblind readers. Blue-orange color schemes generally work better for accessibility.

Similarly, light yellow text on a white background or dark blue bars on a black background lack sufficient contrast for comfortable reading. Test your graphs in grayscale to ensure they remain interpretable without color:

```stata
// Use grayscale-friendly scheme for graphs that may be printed
graph box test_score, over(region) scheme(s1mono)
```

The `s1mono` scheme in STATA is specifically designed to work well in grayscale, using patterns and shading rather than relying on color distinctions alone.

## Interpretation mistakes

Even technically correct graphs can be misinterpreted. These mistakes involve drawing incorrect conclusions from visual patterns.

### Confusing correlation with causation

This is perhaps the most consequential interpretation error in policy research. When a scatter plot shows that two variables move together, it is tempting to conclude that one causes the other. The visual pattern seems to tell a causal story, but association alone does not establish causation.

Consider a scatter plot showing a strong positive relationship between the number of mobile phone towers and GDP per capita across Ethiopian regions. Does this mean building mobile towers increases economic development? Does economic development lead to more tower construction? Or do both result from some third factor, such as population density or infrastructure investment?

[PLACEHOLDER: Scatter plot showing hypothetical positive relationship between mobile phone tower density and GDP per capita across regions, with title emphasizing correlation not causation. Data could reference Ethiopian LSMS or similar source.]

The scatter plot shows only that the two variables are associated. It cannot tell you whether:
- $X$ causes $Y$ (more towers enable economic growth)
- $Y$ causes $X$ (wealthier regions attract more infrastructure investment)
- $Z$ causes both $X$ and $Y$ (urbanization drives both telecommunications infrastructure and economic activity)
- The association is coincidental

Establishing causation requires additional evidence: controlled experiments, quasi-experimental designs, careful reasoning about temporal order, or theoretical mechanisms. Visualizations can suggest hypotheses about causal relationships, but they cannot prove them. As a policy researcher, you must resist the temptation to infer causation from association, no matter how striking the visual pattern appears {cite:p}`hernan2018scientific`.

### Over-interpreting patterns in small samples

With small datasets, random variation can create patterns that appear meaningful but reflect nothing more than chance. A scatter plot of ten observations might show a clear upward trend, but with so few data points, this pattern could easily disappear with a different sample.

The human brain is remarkably good at detecting patterns -- sometimes too good. We see trends and relationships even in random noise. With fifty observations, you can have reasonable confidence that patterns reflect real relationships. With ten observations, patterns may be coincidental.

Consider a pilot program evaluation with health outcomes measured for twelve villages in Nepal -- six receiving the intervention and six serving as controls. A box plot might show higher median outcomes in treatment villages, but with only six observations per group, random variation could easily produce this difference even if the program had no effect.

The guideline is not absolute, but be especially cautious interpreting patterns when you have fewer than thirty observations total. Acknowledge the limitation explicitly: "This exploratory analysis with twelve villages suggests a potential benefit, but the small sample prevents firm conclusions."

### Ignoring outliers instead of investigating them

Outliers -- observations far from the typical pattern -- are easy to dismiss as aberrations. A scatter plot of education spending and literacy rates across Tanzanian districts shows a clear positive relationship, except for two districts with high spending but low literacy. The temptation is to ignore these points as "exceptions" and focus on the overall pattern.

This is a mistake. Outliers often contain the most important information. Those two Tanzanian districts with high spending and low literacy demand investigation: Is the spending data correct? Are there recent conflicts or natural disasters affecting school attendance? Is corruption diverting funds? Do these districts have unique characteristics (remote location, linguistic diversity) that affect both spending needs and educational outcomes?

Sometimes outliers indicate data errors that need correction. Sometimes they reveal important subgroups that require different approaches. Sometimes they identify the most interesting cases for qualitative investigation. Occasionally they are genuine aberrations with no policy significance. But you cannot know which until you investigate.

In STATA, box plots automatically identify outliers as points beyond the whiskers. When you see them, note them explicitly and investigate before deciding how to handle them.

```stata
// Create box plot showing outliers
graph box literacy_rate, over(region) ///
  title("Two regions show unusually low literacy despite high spending") ///
  note("Outlier regions marked with points; require further investigation")
```

### Assuming equal group sizes in visual comparisons

Box plots and many bar charts do not indicate how many observations contribute to each category. Two boxes of similar size might represent very different amounts of data -- one based on 500 observations, the other on 15. This matters because small samples are more subject to random variation and should be interpreted more cautiously.

[PLACEHOLDER: Two side-by-side box plots with similar appearance but very different sample sizes ($n=450$ vs $n=12$) explicitly labeled, demonstrating that visual similarity can mask important differences in underlying data. Could use example of comparing health outcomes across provinces with very different population sizes.]

Always report sample sizes for group comparisons, either in the graph note or in accompanying text:

```stata
// Include sample sizes in graph note
graph box income, over(province) ///
  title("Income distribution by province") ///
  note("Sample sizes: Province A n=234, Province B n=189, Province C n=45")
```

When one group has substantially fewer observations than others, acknowledge this explicitly in interpretation. Results from small groups should be presented tentatively.

## Ethical issues in visualization

Beyond technical competence, data visualization involves ethical responsibilities. The design choices you make can help audiences understand evidence honestly or can manipulate them toward predetermined conclusions.

### Deliberately misleading design choices

The axis truncation described earlier as a technical mistake becomes an ethical issue when done intentionally to exaggerate effects. A government ministry showing employment data with an axis starting at 95% rather than 0% to make a modest increase from 96% to 97% appear dramatic is not making a design mistake -- it is deceiving the audience {cite:p}`cairo2019truthful`.

Other manipulative techniques include:
- Selectively displaying only favorable data while omitting contradictory evidence
- Cherry-picking time periods to show desired trends (starting the graph right before an increase, ending it right before a decline)
- Using three-dimensional effects that distort perception of magnitudes
- Choosing bin widths in histograms to hide or exaggerate patterns
- Displaying subgroups selectively to emphasize differences or similarities

[PLACEHOLDER: Example of 3D pie chart where visual distortion makes slices appear different sizes than they actually are, compared to honest 2D version of same data. Could use example of budget allocation across sectors.]

The distinction between legitimate design choices and manipulation comes down to intent and transparency. If you are making choices to help your audience understand the data more clearly, that is appropriate. If you are making choices to persuade your audience toward conclusions the data do not fully support, that is manipulation.

A useful test: Would you make the same design choice if it worked against your preferred conclusion? If you would only truncate the axis when it makes your favored policy look better, that suggests the choice is not about clarity but about persuasion.

### Using decoration to obscure truth

Edward Tufte famously criticized "chartjunk" -- unnecessary visual elements that distract from data {cite:p}`tufte2001visual`. While dramatic graphics may attract attention, they often reduce understanding. Three-dimensional bars, shadows, gradients, and decorative backgrounds make graphs harder to read without adding information.

This becomes an ethical issue when decoration obscures rather than clarifies. A graph with so many visual effects that the underlying data becomes difficult to discern prioritizes appearance over honesty. Policy decisions should be based on clear evidence, not attractive graphics.

The principle of maximizing the data-to-ink ratio remains sound: every visual element should serve a purpose in conveying information. Decoration for its own sake wastes attention and may actively hinder understanding.

### Hiding uncertainty and presenting preliminary findings as definitive

Real data are messy. Measurements contain error. Samples might not perfectly represent populations. Some findings are robust and well-established; others are exploratory and tentative. Ethical visualization acknowledges these limitations rather than hiding them.

A graph showing average program impacts without any indication of variability or confidence intervals implies more certainty than you likely have. A visualization of outcomes from a pilot study of twenty households presented without caveats suggests stronger evidence than exists.

The ethical obligation is not to avoid uncertain or preliminary findings -- exploratory analysis is valuable -- but to represent uncertainty honestly. Indicate when samples are small, acknowledge when findings are exploratory, and use visual elements like confidence intervals or shaded regions to show uncertainty when appropriate.

## A framework for ethical visualization

How can you ensure your visualizations meet ethical standards? We propose a simple framework based on three questions:

**Does this design help my audience understand the truth about the data?**
Your primary obligation is to the evidence, not to any particular policy conclusion. Every design choice should serve the goal of accurate understanding. If a choice makes the graph prettier but less informative, it fails this test. If it emphasizes a pattern that appears dramatic visually but modest in magnitude, it fails this test.

**Would I make the same choices if the data contradicted my expectations?**
This is the test of honesty. If you would only truncate an axis when it favors your argument, only choose a particular color scheme when it emphasizes certain comparisons, or only include certain subgroups when they support your conclusions, your design is manipulative rather than honest. Ethical visualization maintains consistent standards regardless of what the data show.

**Have I acknowledged limitations and uncertainties?**
Perfect data are rare. Sample sizes may be small, measurements may be imprecise, or findings may be exploratory rather than definitive. Ethical visualization does not hide these limitations. Use notes and captions to indicate when samples are small, when findings are preliminary, or when alternative interpretations exist. Your credibility as a policy researcher depends on earning trust, and trust depends on honesty about what you do and do not know.

## Checklist for honest, effective visualizations

Before finalizing any graph for presentation or publication, verify the following:

**Appropriate graph type**
- [ ] Graph type matches data structure (categorical vs. continuous)
- [ ] Graph type answers the research question being addressed
- [ ] Visualization reveals the pattern of interest clearly

**Honest design**
- [ ] Axes start at zero for bar charts (unless explicitly justified otherwise)
- [ ] Scales do not exaggerate or minimize differences misleadingly
- [ ] All relevant data are shown, not selectively displayed
- [ ] Time periods or subgroups are not cherry-picked

**Clear labeling**
- [ ] Title describes what the graph shows in plain language
- [ ] Axis labels include units and are descriptive (not variable names)
- [ ] Source is cited in note or caption
- [ ] Sample sizes indicated when comparing groups

**Accessible design**
- [ ] Text is readable at final display size
- [ ] Colors are distinguishable by colorblind readers
- [ ] Graph works in grayscale if it may be printed
- [ ] Labels do not overlap or crowd each other

**Simplicity**
- [ ] One clear message per graph
- [ ] Unnecessary decoration removed
- [ ] Information density appropriate for audience

**Acknowledgment of limitations**
- [ ] Uncertainties noted when relevant
- [ ] Small samples acknowledged
- [ ] Exploratory findings identified as such
- [ ] Outliers visible and explained if important

This checklist serves as a final review before you present any visualization. Not every item applies to every graph, but working through the list helps identify potential problems before your audience encounters them.

:::{tip} Visualization ethics in practice
When you are uncertain whether a design choice is appropriate, imagine explaining it to a skeptical colleague who disagrees with your policy conclusions. If you cannot justify the choice on grounds of clarity and honesty alone -- independent of whether it supports your argument -- reconsider the decision. Your obligation is to the evidence, not to any predetermined conclusion.
:::

The goal is not perfection -- all visualizations involve choices and simplifications. The goal is honesty: to represent your data as faithfully as possible and help your audience understand what the evidence shows, including its limitations. When visualization serves this goal, it fulfills its purpose in evidence-based policy research.

