# From group comparisons to relationships

In the previous chapter, we learned how to test whether two groups differ from each other. For instance, we might ask: Do women who married before age 18 have different educational attainment than women who married at 18 or later? A *t*-test can answer this question by comparing the average years of schooling between these two groups. This approach is powerful when our research question focuses on categorical differences -- when we want to know if Group A is different from Group B.

But many policy questions require us to understand continuous relationships rather than categorical differences. We do not simply want to know whether early marriage is associated with lower education; we want to understand how much education changes as marriage age changes. Does delaying marriage by one year make a difference? By five years? And how large is that difference?

This chapter introduces **regression analysis**, a statistical method that allows us to examine and quantify relationships between variables. Regression moves beyond comparing groups to modeling how changes in one variable are associated with changes in another. This shift -- from difference to relationship -- opens new possibilities for policy analysis.

## An opening example: child marriage and education in Nepal

Consider a pressing policy challenge facing many countries: child marriage. The United Nations Sustainable Development Goals include a target to eliminate all forms of child marriage by 2030 as part of Goal 5 on achieving gender equality {cite:p}`un2015transforming`. To design effective policies, we need evidence about the consequences of child marriage. How does early marriage affect women's life outcomes?

Using data from Nepal's Multiple Indicator Cluster Survey, we can explore this question by examining 7,987 women and looking at the relationship between age at first marriage and educational attainment {cite:p}`unicef2019mics`. Each woman in this dataset can be represented as a single point on a graph, with her age at marriage on the horizontal axis and her years of completed education on the vertical axis.

==PLACEHOLDER: FIGURE B.9.1.1
Placeholder for scatter plot showing the relationship between age at first marriage (x-axis, ranging from approximately 10 to 30 years) and years of education completed (y-axis, ranging from 0 to approximately 16 years) for 7,987 women in Nepal. The plot should show a clear positive relationship: women who married later tend to have more years of education. Points should appear as a cloud trending upward from left to right, with considerable scatter around the general trend. The plot should be created using STATA's scatter plot functionality with appropriate axis labels and a title.

Looking at this visualization, we can see a pattern: women who married at older ages tend to have completed more years of education. But several questions immediately arise:

- How strong is this relationship?
- Can we quantify it precisely?
- For each additional year that marriage is delayed, how much more education do women complete, on average?
- Is this pattern statistically meaningful, or could it have occurred by chance?
- How confident can we be in our estimates?

These are questions that require more than visual inspection. We need a systematic method to draw a line through these points that best captures the relationship, and we need statistical tools to quantify our uncertainty about that relationship. This is exactly what regression analysis provides.

The policy relevance of this question is clear. If delaying marriage by even a few years is associated with substantially more education, this provides evidence for policies that raise the minimum age of marriage, improve girls' access to secondary schooling, and support families in keeping daughters in school longer. The strength and precision of the relationship matters for policy design.

## Limitations of previous methods

We already have tools that could help us explore this question. In Chapter B.6, we learned to compare groups using *t*-tests. We could divide the women in our Nepal data into two groups -- those who married before age 18 and those who married at 18 or later -- and test whether their average educational attainment differs. This approach would tell us whether early marriage is associated with lower education.

But this approach has important limitations. By creating two groups, we lose information. Consider three women: one married at age 17, one at age 18, and one at age 25. The *t*-test approach treats the first woman differently from the second (they are in different groups), but it treats the second and third women identically (both are in the "married at 18 or later" group). Yet we might expect that the woman who married at 25 had very different educational opportunities compared to the woman who married at 18.

More fundamentally, the *t*-test answers the question: "Are these two groups different?" But it cannot answer: "How much does the outcome change per unit change in the predictor?" This distinction is crucial. Relationship implies difference, but difference does not imply relationship {cite:p}`smith2015essential`. Two groups can differ without telling us anything about the continuous relationship between variables.

Another limitation emerges when we want to account for other factors. What if wealthier families both delay marriage and provide more education? A simple *t*-test cannot easily incorporate information about family wealth, parents' education, geographic location, or other potential confounding factors. We need a framework that can examine the relationship between marriage age and education while accounting for these other influences.

## What is regression analysis?

**Regression analysis** is a statistical method that examines relationships between variables. At its core, regression asks: How does the value of one variable change as another variable changes?

To discuss regression, we need to establish some terminology. The variable we are trying to understand or predict is called the **dependent variable** (often abbreviated DV). This is also called the outcome variable or regressand. In our Nepal example, educational attainment is the dependent variable -- it is what we are trying to explain.

The variable that we think might influence or predict the outcome is called the **independent variable** (abbreviated IV). This is also called the explanatory variable or regressor. In our example, age at first marriage is the independent variable -- we think it might influence educational attainment.

We often express this relationship using arrow notation: $X \to Y$, which we read as "$X$ influences $Y$" or "$Y$ depends on $X$." In our case: marriage age → education.

:::{note}
Different academic disciplines use different terminology for these concepts. Economists often use "regressor" and "regressand." Psychologists frequently use "predictor" and "outcome." Epidemiologists may use "exposure" and "response." All of these refer to the same fundamental concepts: the variable whose influence we are examining (independent variable) and the variable whose variation we are trying to explain (dependent variable). Throughout this chapter, we will primarily use "independent variable" and "dependent variable," but you should be comfortable with these alternative terms when reading research from different fields.
:::

It is crucial to understand that regression analysis examines associations between variables. Even when we find a strong statistical relationship between marriage age and education, we cannot automatically conclude that early marriage causes lower education. The relationship could run in the opposite direction: perhaps lower educational opportunities lead families to marry daughters earlier. Or both variables could be influenced by a third factor, such as poverty. We will return to this critical limitation -- the difference between association and causation -- repeatedly throughout this chapter.

## What this chapter covers

This chapter introduces you to regression analysis in two parts. In Part 1 (sections 1 through 10), we focus on **bi-variate regression** -- examining the relationship between one independent variable and one dependent variable. You will learn how to:

- Visualize relationships using scatter plots
- Quantify relationships using the least squares principle
- Estimate regression models using STATA
- Interpret regression coefficients correctly
- Make predictions based on regression equations
- Test hypotheses about relationships using statistical inference
- Assess how well a model fits the data
- Diagnose and address common problems like heteroskedasticity

In Part 2 (sections 11 through 17), we extend to **multiple regression** -- examining relationships while accounting for multiple independent variables simultaneously. You will learn how to:

- Control for confounding factors by including additional variables
- Interpret coefficients with the crucial "holding other factors constant" language
- Test whether groups of variables jointly influence the outcome
- Navigate common challenges like multicollinearity
- Make principled decisions about which variables to include in a model

Throughout both parts, we emphasize practical application. Each statistical concept is accompanied by examples using real policy data, and each technique is demonstrated with STATA code that you can use in your own analyses. By the end of this chapter, you will be able to estimate regression models, interpret results correctly, communicate findings to policy audiences, and critically evaluate regression analyses conducted by others.

We begin our journey by returning to the scatter plot of marriage age and education in Nepal, and asking: Where should the line go?
