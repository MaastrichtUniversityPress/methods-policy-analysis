# Data types and structures

Before we can analyze data, we must understand how it is organized. The structure of our data -- how observations and variables are arranged -- determines what questions we can answer and which analytical methods we can use. In this section, we explore the fundamental ways data can be organized and what each structure enables us to learn.

## Tabular data structure

Most quantitative data in policy analysis follows a standard rectangular format: a table where rows represent observations (also called units or cases) and columns represent variables (characteristics we measure). This tabular structure is intuitive and powerful {cite:p}`smith2015essential`.

Consider a simple example: if we collect data on primary schools in Kenya, each row would represent one school, and each column would capture a different characteristic -- enrollment, number of teachers, test scores, budget, location. The intersection of a row and column gives us a specific value: the enrollment at a particular school.

:::{figure} /_static/figures/B.03.02.1.png
---
align: center
---
Tabular data structure: rows represent observations (schools), columns represent variables (characteristics).
:::

This structure is not merely a convenient format -- it reflects how we conceptualize research. Each row is an entity we want to study; each column is an aspect of that entity we want to measure. The rectangular format ensures that we measure the same variables for all units, allowing systematic comparison.

### Working with tabular data in STATA

STATA organizes data in exactly this tabular format. When you load a dataset, each observation occupies one row, and each variable occupies one column. Three basic commands help you understand your data structure:

```stata
// Display information about variables in the dataset
describe

// View the first 10 observations
list in 1/10

// Count total number of observations
count
```

The `describe` command shows how many observations (rows) and variables (columns) your dataset contains, along with the type and label of each variable. The `list` command displays actual values, helping you see what your data looks like. The `count` command simply tells you the number of observations.

:::{tip}
**Why structure matters**

The tabular structure determines what software you can use and what analyses are possible. Most statistical software expects data in this format. If your data arrives in a different form -- such as summary tables or narrative reports -- you must first convert it to this rectangular structure before analysis can begin.
:::

## Cross-sectional data

The simplest data structure captures multiple subjects at a single point in time. This is **cross-sectional data**: a snapshot of many units observed once.

Imagine conducting a survey of household poverty across 50 districts in Uganda in 2023. You visit each district once, record poverty rates, income levels, and access to services. Each district appears once in your dataset; the timing is the same for all. This is cross-sectional data.

**Structure**: Each row represents a different subject (district, household, individual) at the same moment in time. There is no time dimension -- we observe many units once rather than one unit many times.

:::{figure} /_static/figures/B.03.02.2.png
---
align: center
---
Cross-sectional data: multiple subjects, one time point.
:::

### Policy applications

Cross-sectional data excels at revealing differences between groups at a particular moment:

- **Identifying disparities**: Which regions have the lowest vaccination rates? Which schools serve the most disadvantaged students? Cross-sectional data shows us where problems are concentrated right now.

- **Comparing groups**: Do urban households have better access to clean water than rural households? Are women-headed households more vulnerable to food insecurity? Cross-sectional comparisons reveal current inequalities.

- **Baseline assessments**: Before implementing a policy intervention, we need to know the starting point. A cross-sectional survey provides this baseline snapshot.

Consider a practical example: Indonesia's Ministry of Health conducts an annual cross-sectional survey of health facilities. In 2022, they surveyed 2,000 clinics across the archipelago, recording staffing levels, equipment availability, and patient volumes. This snapshot revealed that facilities in Papua had 40% fewer trained midwives than the national average -- identifying a clear policy priority.

### Limitations

What cross-sectional data cannot tell us is equally important:

**Cannot assess change over time**: If we find that poverty is high in certain districts, we cannot know whether it is increasing, decreasing, or stable. The snapshot freezes one moment but reveals nothing about trends.

**Cannot separate age effects from cohort effects**: Suppose we observe that older individuals report lower life satisfaction. Is this because people become less satisfied as they age (an age effect)? Or because older cohorts grew up in more difficult circumstances (a cohort effect)? Cross-sectional data cannot distinguish between these explanations -- both older individuals and older cohorts differ from younger ones in our snapshot.

**Single moment may be unusual**: If we survey agricultural income in July, we might capture post-harvest abundance or pre-harvest scarcity, depending on local growing seasons. Our snapshot might not represent typical conditions. Timing matters, and cross-sectional data gives us no way to assess whether our observation point is representative.

### Working with cross-sectional data in STATA

STATA treats cross-sectional data as the default structure -- each observation is independent, with no time or grouping structure assumed:

```stata
// Summarize a variable across all observations
summarize poverty_rate

// Compare means across groups
tabulate region
by region: summarize poverty_rate

// Create a simple visualization
histogram poverty_rate, by(region)
```

These commands analyze all observations as independent units. The `by` prefix tells STATA to repeat an analysis for each value of a grouping variable (such as region), but it does not assume any connection between groups -- it simply produces separate results.

## Time series data

The opposite structure follows a single subject across many time points. This is **time series data**: tracking one unit over time.

Consider Brazil's national unemployment rate, recorded monthly from 2010 to 2020. We have 120 observations (10 years × 12 months), but only one subject: Brazil as a whole. Each row in our dataset represents Brazil at a different month.

**Structure**: Each row represents the same subject at a different moment in time. The subject is constant; time varies.

:::{figure} /_static/figures/B.03.02.3.png
---
align: center
---
Time series data: one subject, multiple time points.
:::

### Policy applications

Time series data reveals patterns over time for a single entity:

- **Tracking trends**: Is unemployment rising or falling? Has infant mortality declined over the past decade? Time series data shows us the direction and pace of change.

- **Identifying turning points**: When did a trend reverse? Did the introduction of a minimum wage policy coincide with changes in employment? Time series helps us locate moments of change.

- **Forecasting**: If current trends continue, what should we expect next year? Time series methods allow extrapolation (though with appropriate caution -- recall the discussion of incautious extrapolation in Section 5.3).

- **Detecting cycles and seasonality**: Agricultural production, tourism revenue, and disease incidence often follow seasonal patterns. Time series data reveals these regular fluctuations, helping policymakers plan for predictable variation.

For example, Bangladesh tracks rice production monthly. The time series reveals clear seasonal peaks after harvest periods, but also shows that the 2020 season had 15% higher yields than 2019 -- suggesting successful agricultural policy interventions. Without time series data, we would only know current production levels, not whether they represent improvement or decline.

### Limitations

The singular focus on one subject creates corresponding blind spots:

**Cannot make comparisons across subjects**: Time series data on Brazil's unemployment tells us nothing about how Brazil compares to Argentina or Peru. We see Brazil's trajectory but cannot benchmark it against others.

**Changes could reflect global trends**: If we observe economic growth in Thailand from 2010 to 2019, is this due to Thailand's policies, or did all Southeast Asian economies grow during this period due to global economic conditions? Time series on a single country cannot separate unit-specific changes from global trends.

**Historical events may not repeat**: Forecasting assumes patterns will continue. But if a 2020 pandemic disrupts all historical patterns, forecasts based on pre-2020 data become unreliable. The future may not resemble the past.

### Working with time series data in STATA

STATA includes specialized commands for time series data. First, you must declare the time structure:

```stata
// Declare the time variable
tsset time_variable

// Create a line graph showing change over time
tsline unemployment_rate

// Calculate year-over-year growth rates
generate growth_rate = (gdp - L12.gdp) / L12.gdp * 100
```

The `tsset` command tells STATA which variable represents time and orders observations chronologically. The `L` operator refers to lagged values (earlier time points) -- `L12.gdp` means GDP twelve periods earlier, useful for calculating annual growth from monthly data.

## Panel (longitudinal) data

The most information-rich structure combines both approaches: tracking multiple subjects over multiple time points. This is **panel data** (also called longitudinal data): the same subjects observed repeatedly over time.

Imagine tracking 500 schools in Ghana annually from 2015 to 2020. Each school appears six times in the dataset -- once per year. We can observe how individual schools change over time while also comparing schools to each other at any given moment.

**Structure**: Each subject appears multiple times -- once per time period. We have both cross-sectional variation (differences between subjects) and time-series variation (changes within subjects over time).

:::{figure} /_static/figures/B.03.02.4.png
---
align: center
---
Panel data: multiple subjects, multiple time points. Each subject appears once per time period.
:::

### Policy advantages

Panel data enables analyses impossible with either cross-sectional or time series data alone:

**Assess both individual change and population patterns**: We can ask "Did test scores improve in schools that received additional funding?" while simultaneously asking "How much do test scores vary across schools?" Panel data answers both questions.

**Separate age effects from cohort effects**: By following the same individuals over time, we observe aging within people (age effect) while also comparing different birth cohorts at the same age (cohort effect). Cross-sectional data conflates these; panel data separates them.

**Control for unobserved individual characteristics**: Schools differ in many ways we cannot measure -- leadership quality, community engagement, teacher motivation. Panel data allows us to compare each school to itself over time, automatically controlling for all fixed characteristics of that school (whether measured or not). This dramatically strengthens causal inference.

**Study transitions and dynamics**: Who moves in and out of poverty? Which students drop out of school? Panel data reveals flows and transitions, not just static states.

Consider the Indonesia Family Life Survey, which tracked 13,000 households from 1993 to 2014. This panel revealed that 60% of households poor in 1993 had exited poverty by 2014 -- but 30% of households not poor in 1993 had fallen into poverty. The panel showed that poverty is dynamic, not static. Cross-sectional data would only show poverty rates at each moment, missing this crucial churning {cite:p}`frankenberg2000indonesian`.

### Practical challenges

These advantages come at a cost:

**More complex to collect**: Following the same subjects over years is logistically difficult. Contact information changes, people move, organizations close. Tracking requires sustained funding and careful record-keeping.

**Attrition creates bias**: Subjects drop out of panel studies. If dropout is non-random -- for example, if the poorest households are most likely to move and lose contact -- our remaining panel becomes unrepresentative. Attrition is a form of selection bias (see Section 4.3) that can severely distort conclusions.

**More complex to analyze**: Panel data requires specialized statistical methods that account for repeated observations of the same subjects. Simple techniques used for cross-sectional data can produce misleading results when applied to panel data. These specialized methods are introduced in Chapter B.7.

**More expensive**: Following subjects over time costs more than a one-time survey. Panel studies require sustained funding commitments that may be difficult to secure in policy environments where priorities shift rapidly.

Despite these challenges, panel data is often considered the gold standard for policy evaluation. When we need to understand change, establish causation, or study dynamics, the advantages of panel data often justify the additional cost and complexity.

### Working with panel data in STATA

STATA recognizes panel structure through the `xtset` command:

```stata
// Declare panel structure: subject identifier and time variable
xtset school_id year

// Summarize a variable, decomposing variation within and between subjects
xtsum test_scores

// Describe the panel structure
xtdescribe
```

The `xtset` command tells STATA both the subject identifier (`school_id` -- which observation belongs to which school) and the time variable (`year` -- when was this observation recorded). Once declared, STATA's panel data commands (prefixed with `xt`) become available. The `xtsum` command is particularly useful: it shows how much variation exists between subjects (some schools always score high, others always low) versus within subjects over time (schools improve or decline).

## Linking data types to research design

Data structure is not an abstract classification -- it flows directly from your research question and determines what you can learn. Choosing data structure means choosing what kinds of questions you can answer.

Consider three variations on a policy question about education quality:

**Question 1**: "Do schools in rural areas have lower test scores than schools in urban areas?"

This is a comparison between groups at one point in time. You need **cross-sectional data** -- survey all schools in 2023, recording location and test scores. Analyze differences between rural and urban schools.

**Question 2**: "Are national test scores improving over time?"

This is a trend question about one entity (the nation as a whole). You need **time series data** -- the national average test score from 2000 to 2020. Analyze the trend line.

**Question 3**: "Do students who attend school more regularly learn more?"

This is about individual change and requires comparing students to themselves over time. You need **panel data** -- track the same students for several years, recording attendance and learning. Analyze whether changes in attendance within students correspond to changes in learning.

The table below formalizes this connection:

:::{container} placeholder
**Table** showing research questions, required data types, and examples.
:::

### Data availability shapes feasible questions

This relationship runs both ways. Just as research questions determine data needs, data availability constrains research questions. If only cross-sectional data exists, you cannot answer questions about change over time. If you have time series on national aggregates but no individual-level data, you cannot study variation within the population.

Pragmatic policy research often begins by asking: "What data exists or can be collected?" The answer shapes which questions can be addressed. This is not a limitation to apologize for -- it is a realistic constraint to acknowledge. Better to answer an important question imperfectly with available data than to answer a perfect question with data that does not exist (recall the discussion of research design feasibility in Chapter A.3).

Consider a researcher wanting to evaluate a scholarship program for girls' education in Nigeria. The ideal design would be panel data: track scholarship recipients and non-recipients over time, observing how their educational trajectories diverge. But suppose only cross-sectional data exists -- a single survey comparing recipients to non-recipients two years after the program. This is less than ideal (self-selection into program participation complicates causal inference), but it may still provide valuable evidence. The researcher proceeds with cross-sectional analysis while acknowledging limitations.

### Moving between data types

Sometimes data collected in one structure can be transformed:

- **Panel data contains cross-sections**: If you have panel data, you can analyze any single time point as a cross-section, ignoring the time dimension.

- **Panel data contains time series**: If you focus on one subject in panel data, you extract a time series for that unit.

- **Time series can be combined into pseudo-panel data**: If you have time series for multiple countries, you can stack them to create a panel (though this is distinct from true panel data where you track the same individuals within countries).

- **Cross-sections cannot become panel data**: But repeated cross-sections -- surveying different people at different times -- can sometimes approximate panel data for population-level questions, though not for individual-level change.

The key lesson: start with the richest data structure feasible (usually panel data if resources permit), knowing you can always simplify. You cannot add dimensions that were never collected.

:::{tip} Section summary

Data structure -- how observations and variables are organized -- fundamentally shapes what we can learn:

- **Cross-sectional data** (multiple subjects, one time) reveals differences between groups at a point in time but cannot track change.

- **Time series data** (one subject, multiple times) reveals trends and seasonality but cannot compare subjects.

- **Panel data** (multiple subjects, multiple times) combines both strengths, enabling analysis of change, dynamics, and causation, but requires more resources and sophisticated methods.

Research questions determine data structure needs; data availability constrains research questions. Effective policy research navigates this interplay thoughtfully.
:::

