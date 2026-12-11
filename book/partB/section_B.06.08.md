# Exploratory data analysis workflow

**Learning objective**: Apply systematic approach to exploring new datasets through visualization.

When you first encounter a new dataset, the temptation is often to jump directly to testing hypotheses or building models. This is a mistake. Before conducting any formal analysis, you need to understand your data -- its structure, patterns, limitations, and quirks. **Exploratory data analysis (EDA)** is the systematic process of using visualization and summary statistics to understand what your data can (and cannot) tell you.

This section presents a practical workflow for exploring datasets through visualization. We'll follow a health policy analyst working with household survey data from Ethiopia, systematically examining variables related to child nutrition and health outcomes. The approach we demonstrate here applies to any policy dataset you encounter.

## The purpose of exploratory data analysis

Exploratory data analysis serves several critical functions in policy research. First, it helps you understand the basic structure of your data -- what variables you have, how they're distributed, what ranges they cover. Second, EDA reveals patterns and relationships that might inform your analysis strategy. Third, and perhaps most importantly, EDA helps you identify data quality issues before they contaminate your results.

In policy research, EDA is not optional. Policymakers rely on your analysis to make decisions that affect people's lives. Discovering after publication that your key variable had miscoded values, or that your sample is fundamentally different from what you assumed, undermines not just your credibility but trust in evidence-based policy more broadly.

EDA is iterative and exploratory by nature. You create a graph, notice something interesting or puzzling, create another graph to investigate, and gradually build understanding. The graphs you create during EDA are typically for your eyes only -- quick, rough visualizations that help you think. Only later will you refine selected graphs for presentation to audiences.

## A systematic exploration strategy

While EDA is exploratory, it benefits from a systematic approach. We recommend following this general sequence:

1. **Univariate exploration**: Examine the distribution of each key variable individually
2. **Bivariate exploration**: Investigate relationships between pairs of variables
3. **Subgroup exploration**: Look for patterns within categories or groups
4. **Outlier investigation**: Identify and examine unusual observations
5. **Documentation**: Record findings to inform your analysis plan

This sequence moves from simple to complex, building understanding incrementally. You may loop back through steps as new questions arise. Throughout the process, you're looking for both substantive patterns (relationships worth investigating) and data problems (errors requiring cleaning).

## Worked example: exploring child health data from Ethiopia

To make this concrete, let's follow a realistic example. Suppose you're a policy analyst working for Ethiopia's Ministry of Health. The government is considering expanding a nutrition intervention program and wants evidence on the current nutritional status of children and its relationship to household characteristics. You have access to Living Standards Measurement Study (LSMS) data from Ethiopia, which includes information on child health, household demographics, and economic status.

You open the dataset for the first time. What do you do?

### Step 1: Univariate exploration of continuous variables

Begin with your key outcome variable -- in this case, child nutritional status. The LSMS includes anthropometric measurements. Let's focus on weight-for-age z-scores, a standardized measure of whether children are underweight for their age.

Your first graph is simple: a histogram showing the distribution of weight-for-age z-scores.

```stata
* Load the Ethiopia LSMS child health dataset
use "eth_lsms_child_health.dta", clear

* Examine distribution of weight-for-age z-scores
histogram weight_age_z, percent ///
  title("Distribution of Weight-for-Age Z-Scores") ///
  subtitle("Children Under 5, Ethiopia LSMS") ///
  xtitle("Weight-for-Age Z-Score") ///
  ytitle("Percent of Children")
```

**[PLACEHOLDER: Histogram showing roughly normal distribution centered slightly below zero, with left skew indicating some severely underweight children]**

What does this tell you? Several important things:

- The distribution is roughly bell-shaped but slightly left-skewed
- The center is slightly below zero (mean around -0.8), indicating children in this sample are on average somewhat underweight relative to reference populations
- There's a tail of very low z-scores (below -3), representing severely underweight children
- The range is approximately -5 to +3, which is plausible for this measure

This single graph has already given you substantive findings (undernutrition is present and the distribution suggests some severe cases) and verified data quality (values fall within plausible ranges).

Next, add a normal curve overlay to assess whether the distribution approximates normality:

```stata
histogram weight_age_z, percent normal ///
  title("Weight-for-Age Z-Scores with Normal Curve") ///
  xtitle("Weight-for-Age Z-Score") ///
  ytitle("Percent")
```

**[PLACEHOLDER: Same histogram with overlaid normal curve showing slight deviation, particularly in left tail]**

The distribution is close to normal but not perfectly so -- acceptable for most purposes, and the left skew makes substantive sense (more children are underweight than overweight in this context).

Now examine your key explanatory variables. Household wealth is captured in the LSMS through a wealth index:

```stata
histogram wealth_index, percent ///
  title("Distribution of Household Wealth Index") ///
  xtitle("Wealth Index (Quintiles)") ///
  ytitle("Percent of Households")
```

**[PLACEHOLDER: Histogram showing relatively even distribution across five wealth quintiles, roughly 20% in each]**

The wealth index appears approximately evenly distributed, which makes sense given it's designed as quintiles. Good -- no obvious sampling problems favoring rich or poor households.

For each key continuous variable, create a histogram and examine:
- **Shape**: Symmetric, skewed, or multimodal?
- **Center**: Where is the typical value?
- **Spread**: How much variation exists?
- **Range**: Are all values plausible?
- **Outliers**: Any unusual observations?

### Step 2: Univariate exploration of categorical variables

Your dataset includes categorical variables like region, urban/rural residence, and maternal education level. For these, create bar charts:

```stata
* Distribution of sample by region
graph hbar, over(region) ///
  title("Sample Distribution by Region") ///
  ytitle("Region") ///
  note("Source: Ethiopia LSMS")
```

**[PLACEHOLDER: Horizontal bar chart showing unequal distribution across regions, with some regions having substantially more observations than others]**

This reveals important information: the sample is not evenly distributed across regions. Some regions have far more observations than others. This is typical of household surveys (sampling is proportional to population), but you need to remember this when making regional comparisons -- estimates for smaller regions will be less precise.

Check maternal education:

```stata
graph bar, over(mother_education) ///
  title("Maternal Education Levels") ///
  note("Source: Ethiopia LSMS")
```

**[PLACEHOLDER: Bar chart showing most mothers have no formal education, smaller groups with primary, secondary, and very few with tertiary education]**

The distribution shows that most mothers in the sample have no formal education, with decreasing proportions at higher education levels. This is substantively important -- maternal education is a known determinant of child health, and you have substantial variation to analyze.

For urban/rural residence:

```stata
graph bar, over(urban_rural) ///
  title("Sample Distribution: Urban vs Rural") ///
  note("Source: Ethiopia LSMS")
```

**[PLACEHOLDER: Bar chart showing approximately 75-80% rural, 20-25% urban]**

The sample is predominantly rural, reflecting Ethiopia's population distribution. Again, this is important context for interpreting results.

### Step 3: Bivariate exploration -- relationships between variables

Now that you understand individual variables, examine relationships. Your policy question centers on how household characteristics relate to child nutritional status. Start with the most theoretically important relationship: household wealth and child weight-for-age.

```stata
* Relationship between household wealth and child nutrition
scatter weight_age_z wealth_index, msize(tiny) ///
  title("Household Wealth and Child Nutritional Status") ///
  xtitle("Wealth Index") ///
  ytitle("Weight-for-Age Z-Score") ///
  note("Source: Ethiopia LSMS")
```

**[PLACEHOLDER: Scatter plot showing slight positive relationship -- cloud of points trending upward from left to right, but with substantial scatter]**

The scatter plot reveals:
- A **positive relationship**: Wealthier households tend to have children with higher weight-for-age z-scores
- The relationship is **weak to moderate**: There's considerable variation at each wealth level
- The pattern appears roughly **linear**: No obvious curve
- **No obvious outliers**: Points generally within expected range

This is substantively important -- wealth appears associated with better nutritional outcomes, though the relationship is far from deterministic.

Next, examine whether urban/rural residence matters. Box plots are ideal for comparing a continuous variable across categories:

```stata
graph box weight_age_z, over(urban_rural) ///
  title("Child Nutritional Status: Urban vs Rural") ///
  ytitle("Weight-for-Age Z-Score") ///
  note("Source: Ethiopia LSMS")
```

**[PLACEHOLDER: Box plot showing two boxes side by side, urban children with slightly higher median and less variability than rural]**

The box plots show:
- **Urban children have slightly higher median** weight-for-age z-scores (center line higher)
- **Urban children show less variability** (narrower box)
- **Both groups have outliers** in the lower tail (severely underweight children exist in both settings)
- **The distributions overlap substantially**: Urban residence is associated with better outcomes on average, but there's considerable overlap

This suggests urban/rural residence matters, but is not the sole determinant of nutritional status.

Maternal education is another key variable. With multiple education levels, box plots again serve well:

```stata
graph box weight_age_z, over(mother_education) ///
  title("Child Nutritional Status by Maternal Education") ///
  ytitle("Weight-for-Age Z-Score") ///
  note("Source: Ethiopia LSMS")
```

**[PLACEHOLDER: Box plot with four boxes showing progressive increase in median weight-for-age z-score as maternal education increases from none to primary to secondary to tertiary]**

This reveals a clear pattern:
- **Strong positive gradient**: Each additional level of maternal education is associated with higher child weight-for-age z-scores
- **The effect is substantial**: Children of mothers with tertiary education have median z-scores about 1 point higher than children of mothers with no education
- **Variability decreases at higher education levels**: Boxes get narrower, suggesting more consistent outcomes
- **Outliers appear primarily at lower education levels**

This is one of your strongest findings from EDA -- maternal education shows a clear, dose-response relationship with child nutritional status.

### Step 4: Subgroup exploration -- patterns within categories

Your bivariate exploration suggested both wealth and residence type matter. Do these factors interact? Examine wealth effects separately for urban and rural children:

```stata
* Separate scatter plots for urban and rural
scatter weight_age_z wealth_index if urban_rural == 1, ///
  msize(tiny) title("Urban Households") ///
  xtitle("Wealth Index") ytitle("Weight-for-Age Z-Score") ///
  name(urban, replace)

scatter weight_age_z wealth_index if urban_rural == 0, ///
  msize(tiny) title("Rural Households") ///
  xtitle("Wealth Index") ytitle("Weight-for-Age Z-Score") ///
  name(rural, replace)
```

**[PLACEHOLDER: Two scatter plots side by side -- both showing positive relationship between wealth and nutrition, but relationship appears stronger in rural areas]**

The separate plots suggest the wealth gradient may be steeper in rural areas -- being wealthy matters more for child nutrition in rural settings than urban ones. This could reflect differential access to health services, food markets, or other resources. This is a hypothesis worth testing formally in later analysis.

Similarly, examine regional variation:

```stata
graph box weight_age_z, over(region) ///
  title("Child Nutritional Status by Region") ///
  ytitle("Weight-for-Age Z-Score") ///
  note("Source: Ethiopia LSMS")
```

**[PLACEHOLDER: Box plot with multiple boxes showing substantial variation across regions -- some regions have consistently higher outcomes, others lower, with different levels of variability]**

Regional differences are substantial -- some regions have median z-scores near zero, others substantially negative. This could reflect agricultural productivity, infrastructure, disease burden, or other regional factors. If your policy intervention targets specific regions, this variation is critical context.

### Step 5: Using visualization to spot data problems

EDA is not just about finding substantive patterns -- it's also about identifying data quality issues. Let's examine child age, which should be continuous and positive:

```stata
histogram child_age_months, percent ///
  title("Distribution of Child Age") ///
  xtitle("Age (Months)") ///
  ytitle("Percent")
```

**[PLACEHOLDER: Histogram showing ages from 0 to 60 months (5 years), but with unusual spikes at ages 12, 24, 36, 48, and 60 -- multiples of 12]**

This histogram reveals a data quality issue: **age heaping**. There are spikes at exact years (12 months, 24 months, etc.), suggesting some respondents or enumerators rounded ages to the nearest year. This is common in surveys where birth dates are not precisely known. It's not necessarily fatal to your analysis, but you should note it as a limitation.

Check for implausible values by examining the tails:

```stata
summarize weight_age_z, detail
```

If you see z-scores below -6 or above +6, these are almost certainly data errors -- such extreme deviations are biologically implausible. Let's suppose your summary shows a minimum of -5.2 and maximum of 3.8 -- both within plausible ranges, so no obvious errors.

Look for unexpected missingness patterns:

```stata
* Count missing values
count if missing(weight_age_z)
count if missing(wealth_index)
count if missing(mother_education)
```

Suppose you find that 15% of children are missing weight-for-age z-scores. This could indicate selective measurement -- perhaps enumerators couldn't weigh all children. You create a graph to investigate:

```stata
* Generate indicator for missing weight data
generate missing_weight = missing(weight_age_z)

* Compare characteristics of children with/without weight data
graph box wealth_index, over(missing_weight) ///
  title("Household Wealth by Availability of Child Weight Data") ///
  ytitle("Wealth Index")
```

**[PLACEHOLDER: Box plot showing similar wealth distributions for children with and without weight data -- missing appears random with respect to wealth]**

Good news -- missingness doesn't appear related to household wealth. Check other variables similarly. If you found that weight data was systematically missing for poorer households, you'd need to address this potential selection bias in your analysis.

Look for suspicious patterns in continuous variables. Create a scatter plot of height-for-age against weight-for-age:

```stata
scatter height_age_z weight_age_z, msize(tiny) ///
  title("Relationship Between Height and Weight Z-Scores") ///
  xtitle("Weight-for-Age Z-Score") ///
  ytitle("Height-for-Age Z-Score")
```

**[PLACEHOLDER: Scatter plot showing strong positive correlation -- children who are underweight for age also tend to be short for age, with roughly linear pattern]**

This shows the expected positive correlation -- underweight and stunting often occur together. If you saw no relationship, or a negative one, that would be suspicious and warrant investigation.

### Step 6: Documenting findings to inform analysis

At the end of EDA, you should have clear understanding of your data and preliminary findings to guide formal analysis. For this example, document:

**Data structure and quality**:
- Sample includes approximately 4,000 children under 5 from Ethiopian households
- Predominantly rural (75%), distributed across multiple regions with unequal representation
- Weight-for-age data available for 85% of children; missingness appears random
- Age heaping present (rounding to whole years) but not severe
- All anthropometric values within plausible ranges

**Substantive patterns identified**:
- Mean weight-for-age z-score is -0.8, indicating average child is somewhat underweight
- Approximately 12% of children severely underweight (z-score < -3)
- Strong positive gradient with maternal education (most promising predictor)
- Moderate positive relationship with household wealth
- Urban children have better nutritional outcomes than rural on average
- Substantial regional variation exists
- Wealth effects may be stronger in rural areas (interaction worth testing)

**Implications for analysis**:
- Formal regression analysis warranted to examine maternal education effects controlling for confounders
- Include region fixed effects to account for regional variation
- Consider urban/rural interaction with wealth
- Weight distribution close to normal -- standard methods appropriate
- Report results separately for boys and girls (not shown here but recommended)
- Acknowledge limitation of age heaping in discussion

**Questions for further investigation**:
- Why does maternal education matter so much? (Potential mechanisms: better health knowledge, higher income, better access to services)
- What explains regional variation? (Agricultural productivity? Health infrastructure? Disease environment?)
- Why might wealth matter more in rural areas? (Market access? Service availability?)

This documented understanding guides your next steps. You know which relationships to test formally, which controls to include, and what limitations to acknowledge. Without this EDA, you might have missed the strong education gradient, failed to account for regional differences, or not recognized the age heaping issue.

## General principles for effective EDA

While the specific sequence varies by dataset and research question, several principles apply universally:

**Start simple**: Begin with univariate distributions before examining relationships. You can't interpret a scatter plot if you don't understand the individual variables.

**Create many graphs**: During EDA, quantity matters more than quality. Make rough graphs quickly to explore ideas. Polish only the graphs you'll present to others.

**Question everything**: If a pattern seems too good to be true, investigate. If values seem unusual, check them. Trust but verify.

**Document as you go**: Keep notes on what you find. You'll forget why you created a particular graph or what surprised you. Write it down.

**Iterate**: EDA is not linear. Finding something in a bivariate plot may send you back to check univariate distributions. Follow your curiosity.

**Know what's plausible**: Domain knowledge is essential. A z-score of -10 is implausible because you know biological limits. Develop this knowledge for your policy area.

**Use visualization and numbers together**: Graphs reveal patterns; summary statistics quantify them. Use both. A histogram shows skewness; summary statistics tell you the mean and median.

**Remember your purpose**: EDA serves your analysis, not vice versa. When you've answered your questions about data structure, patterns, and quality, move on to formal analysis. Don't get lost in endless exploration.

## EDA in the policy research workflow

Exploratory data analysis is not optional preliminary work -- it's essential to producing credible policy research. In the workflow from data to policy recommendations, EDA plays several critical roles:

Before EDA, you have data and research questions. After EDA, you have understanding of what the data can tell you, which analytical approaches are appropriate, and what limitations exist. This prevents the common mistake of applying sophisticated methods to data you don't understand, producing precise answers to questions the data cannot address.

Moreover, EDA often reveals unexpected findings that reframe your analysis. You might discover heterogeneity you hadn't anticipated, relationships that contradict assumptions, or data quality issues that require different methods. Finding these during exploration allows you to adapt your approach. Discovering them after publishing is much more costly.

For policy audiences, the graphs you polish and present are the end product of EDA. But those polished graphs rest on the foundation of exploratory work -- the many rough visualizations that helped you understand the story the data tell. Without that foundation, you risk presenting misleading or incomplete evidence to policymakers.

