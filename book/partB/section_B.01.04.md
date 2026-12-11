# Working with LSMS data

One of the most valuable features of the LSMS program is that its data are publicly available to researchers, students, and policy makers. This openness reflects the program's core mission: bridging the gap between data producers, analysts, and policy makers. In this section, we walk through the practical steps of accessing LSMS data, understanding how the data are organized, navigating the documentation, and identifying commonly used variables.


## Accessing LSMS data

LSMS datasets are freely available through the **World Bank Microdata Catalog**, the primary repository for household survey data collected or supported by the World Bank. The catalog provides access to hundreds of surveys from countries around the world, with LSMS surveys representing some of the highest-quality household data available for low- and middle-income countries.


### The World Bank Microdata Catalog

To access LSMS data, visit the World Bank Microdata Catalog at [https://microdata.worldbank.org](https://microdata.worldbank.org). The catalog organizes surveys by country, year, and survey type, making it relatively straightforward to locate the data you need. Most LSMS datasets are classified as "direct access" or "public use files," meaning they can be downloaded immediately after a simple registration process. A small number of surveys may require additional permissions from national statistical offices, but the vast majority are available without restrictions {cite:p}`worldbank2024microdata`.


### Registration and download

Registration is free and takes only a few minutes. The World Bank uses registration to track who is using the data and for what purposes -- information that helps demonstrate the value of continued investment in household surveys. Once registered, you can browse the catalog, select a survey, and download both the data files and accompanying documentation.


:::{admonition} Getting started with LSMS
:class: tip

**Step 1: Create an account**

Navigate to [https://microdata.worldbank.org](https://microdata.worldbank.org) and click "Login/Register" in the upper right corner. Complete the registration form with your name, email, organization, and intended use of the data. Activation is typically immediate.

**Step 2: Browse or search for surveys**

Use the search function to find surveys by country name (for example, "Nigeria") or browse by region. Filter results by "LSMS" in the survey series to see only Living Standards Measurement Study surveys.

**Step 3: Select a survey**

Click on a survey title to view its details page. Here you will find essential information including the survey year, sample size, geographic coverage, data collection dates, and a brief description of the survey content.

**Step 4: Review the documentation**

Before downloading data, review the available documentation. Most LSMS surveys provide:
- Questionnaires (showing the exact questions asked)
- Basic information document (survey methodology and implementation)
- Data dictionary or codebook (variable names and descriptions)
- Technical notes (sampling design, weights, known issues)
- Reports (analytical findings from the survey)

**Step 5: Download the data**

Click "Get Microdata" and select your preferred format. LSMS data are typically available in multiple formats including STATA (.dta), SPSS (.sav), and CSV (.csv). For this textbook, we recommend downloading STATA format files as they preserve variable labels and value labels.

**Step 6: Download the documentation**

Return to the survey page and download the documentation package. At minimum, download the questionnaire and codebook -- you will refer to these constantly when working with the data.

:::


### What you receive

When you download an LSMS dataset, you typically receive a compressed folder containing multiple data files and documentation. Do not expect a single file. LSMS surveys collect information at multiple levels (individuals, households, plots, communities), and each level is stored in a separate file. We discuss this structure in detail in the next subsection.


## Understanding data structure

LSMS data differ from simple datasets you may have encountered in introductory statistics courses. Rather than a single spreadsheet with one row per observation, LSMS surveys generate multiple interconnected files, each organized at a different **unit of analysis**. Understanding this multi-file structure is essential for working effectively with LSMS data.


### Multiple files, multiple units

LSMS datasets are organized hierarchically. A typical LSMS survey includes:

- **Household-level files**: One row per household, containing information that applies to the household as a whole (for example, dwelling characteristics, total consumption expenditure, geographic location)

- **Individual-level files**: One row per person, containing information about individual household members (for example, age, sex, education, employment status, health)

- **Activity-level files**: One row per activity or item (for example, one row per agricultural plot, one row per household enterprise, one row per food item consumed)

- **Community-level files**: One row per community, containing information about the environment in which households are located (for example, presence of schools, health facilities, markets, infrastructure)

This structure reflects how data are actually collected. Interviewers visit a household and ask some questions that apply to the household as a whole, other questions about each individual member, and still other questions about specific activities the household engages in. Each type of information is stored in the file structure that makes most sense for that level of observation.


### Common identifiers enable merging

The key to working with multi-file data is understanding **identifiers**. Each file contains one or more identifier variables that allow you to link information across files. The most important identifier is the **household ID**, a unique code assigned to each household in the survey. This identifier appears in every file, allowing you to merge household-level information with individual-level information, or to combine data from multiple modules.

Some files also include additional identifiers. Individual-level files typically include both a household ID and an **individual ID** (often called a person ID or line number). Plot-level files in agricultural surveys include a household ID and a **plot ID**. These nested identifiers reflect the hierarchical structure: individuals are nested within households, plots are nested within households.


### Nigeria LSMS example

To make this concrete, consider the structure of the Nigeria General Household Survey-Panel, a flagship LSMS-ISA survey {cite:p}`worldbank2019nigeria`. When you download this survey, you receive dozens of data files organized into folders. Key files include:

**Household roster** (`sect1_harvestw4.dta`):
- Unit of analysis: Individual household members
- One row per person
- Variables: Age, sex, relationship to household head, marital status
- Key identifiers: Household ID (`hhid`), individual ID (`indiv`)

**Consumption aggregate** (`cons_agg_w4.dta`):
- Unit of analysis: Households
- One row per household
- Variables: Total consumption expenditure, food expenditure, non-food expenditure, per capita consumption
- Key identifier: Household ID (`hhid`)

**Education** (`sect2_harvestw4.dta`):
- Unit of analysis: School-age children
- One row per child (subset of household members)
- Variables: School enrollment, educational attainment, school expenditures, distance to school
- Key identifiers: Household ID (`hhid`), individual ID (`indiv`)

**Post-planting agriculture** (`secta3_harvestw4.dta`):
- Unit of analysis: Agricultural plots
- One row per plot
- Variables: Plot size, crops planted, labor use, input use
- Key identifiers: Household ID (`hhid`), plot ID (`plotid`)

To analyze the relationship between household consumption and education, you would need to **merge** the consumption aggregate file (household-level) with the education file (individual-level) using the household ID. To examine how plot size relates to household welfare, you would merge the agriculture file with the consumption file. We cover merging in detail in Chapter B.2, but for now, the important point is understanding why LSMS data come in multiple files and how those files relate to each other.

:::{figure} /_static/figures/B.01.04.1.png
---
align: center
---
LSMS data structure
:::

### Practical implications

This multi-file structure has important implications for your analysis:

**First**, you must identify the correct unit of analysis for your research question. If you want to know "What is the average household size?", you need a household-level file. If you want to know "What percentage of children are enrolled in school?", you need an individual-level file that includes all children.

**Second**, you will frequently need to merge files to bring together the variables you need. Very few research questions can be answered using a single LSMS file in isolation.

**Third**, you must be careful about matching the level of your data to the level of your analysis. You cannot directly merge a household-level file with an individual-level file without thinking carefully about what the merge means. We explore these issues in depth in Chapter B.2 when we discuss data management in STATA.


## Navigating the codebook

LSMS documentation can seem overwhelming at first. A comprehensive household survey may include questionnaires totaling over one hundred pages and codebooks listing hundreds or even thousands of variables. Learning to navigate this documentation efficiently is a critical skill for working with survey data.


### What is a codebook?

A **codebook** (sometimes called a data dictionary) is a reference document that describes every variable in a dataset. For each variable, the codebook typically provides:

- **Variable name**: The abbreviated name used in the data file (for example, `s2q2`)
- **Variable label**: A longer, descriptive label explaining what the variable measures (for example, "Highest education level completed")
- **Value labels**: For categorical variables, the meaning of each numeric code (for example, 1 = "No education", 2 = "Primary incomplete", 3 = "Primary complete")
- **Variable type**: Whether the variable is numeric or string
- **Summary statistics**: Sometimes the codebook includes basic statistics like mean, minimum, and maximum values

Some codebooks also document **skip patterns** (which respondents were asked which questions) and **missing data codes** (how different types of missing responses are recorded).


### Finding variables

With hundreds of variables to choose from, how do you find what you need? Here are practical strategies:

**Start with the questionnaire**: Before opening the codebook, review the survey questionnaire. This shows you the actual questions asked and how the survey is organized into modules. Once you know which module covers your topic of interest (for example, the education module, the health module), you can focus on variables from that section.

**Use the variable label**: In STATA, you can view variable labels without opening a separate codebook by using the `describe` command. Variable labels are usually more informative than variable names.

**Search strategically**: Most PDF codebooks are searchable. Use keywords related to your concept of interest. Searching for "school" will help you locate education variables, searching for "sick" or "illness" will help you locate health variables.

**Look for patterns**: LSMS variable names often follow conventions. Variables from the same module may share a common prefix (for example, all education variables might start with `s2q` if education is section two of the questionnaire). Understanding these patterns helps you navigate more efficiently.


### Understanding variable names

LSMS variable names can appear cryptic at first glance. A variable named `s3aq2` tells you very little without context. However, these names usually follow a logic:

- `s3a` likely means "Section 3a" of the questionnaire
- `q2` likely means "Question 2"

So `s3aq2` is the response to question two in section 3a. The variable label will tell you what that question actually asks.

Some surveys use more descriptive variable names. For example, you might see `age_years`, `school_enrolled`, or `total_consumption`. These are more intuitive but less common in LSMS surveys, where variable names are often tied directly to questionnaire structure.


### Value labels and missing data

For categorical variables, understanding **value labels** is essential. Consider a variable indicating employment status. In the data file, you might see values of 1, 2, 3, 4. Without value labels, these numbers are meaningless. The codebook tells you:

- 1 = "Employed"
- 2 = "Unemployed, looking for work"
- 3 = "Unemployed, not looking for work"
- 4 = "Not in labor force"

Similarly, you must understand how **missing data** are coded. Common conventions include:

- A blank or period (`.`) for truly missing information
- Specific numeric codes for different types of missingness (for example, 99 = "Don't know", 98 = "Refused to answer", 97 = "Not applicable")

Failing to account for these codes can seriously distort your analysis. If you calculate the average value of a variable without realizing that 99 means "Don't know," your results will be nonsensical.


:::{admonition} Reading a codebook entry
:class: tip

Let us walk through a real example from an LSMS codebook. Here is how education information might be documented:

---

**Variable name**: `s2q4`

**Variable label**: "What is the highest level of education [NAME] has completed?"

**Question source**: Section 2 (Education), Question 4

**Variable type**: Numeric

**Valid range**: 0–8

**Value labels**:
```
0 = "No education"
1 = "Primary incomplete"
2 = "Primary complete"
3 = "Junior secondary incomplete"
4 = "Junior secondary complete"
5 = "Senior secondary incomplete"
6 = "Senior secondary complete"
7 = "Post-secondary, non-university"
8 = "University"
98 = "Don't know"
99 = "Not stated"
```

**Skip pattern**: Asked only for household members age 5 and older

**Missing data**: `.` (not asked due to skip pattern)

---

From this entry, we learn several important facts:

1. This variable measures completed education level, not current enrollment
2. The response categories reflect the education system structure (in this case, likely an African country with separate junior and senior secondary levels)
3. Values of 98 and 99 are not actual education levels -- they indicate missing responses and should be excluded from most analyses
4. The variable was only asked for household members age 5 and above, so it will be missing for younger children

When you encounter a variable in your analysis, always check its codebook entry. Do not assume you understand what a variable measures based on its name alone.

:::


### Cross-referencing with the questionnaire

The codebook describes variables, but the **questionnaire** shows you the actual survey questions and response options as they were presented to respondents. Cross-referencing between codebook and questionnaire helps you understand:

- The exact wording of questions (important for interpreting responses)
- Skip logic (which respondents were asked which questions)
- Response options (whether open-ended or from a fixed list)
- Context (what other questions were asked nearby)

For example, if you see a variable about school expenditures, the questionnaire will tell you what reference period was used ("in the past year" versus "in the past term") and what types of expenditures were included (fees only, or fees plus uniforms and books). These details matter for accurate interpretation.


## Common LSMS variables

While each LSMS survey is unique and reflects the specific context of the country where it was conducted, certain variables appear across nearly all surveys. Becoming familiar with these commonly used variables will help you get started with LSMS analysis more quickly.


### Core demographic and welfare variables

Table B.1.4.1 presents variables that appear in virtually every LSMS survey, though the exact variable names will differ across countries and waves. These variables form the foundation for most policy-relevant analyses.


**Table B.1.4.1: Frequently used LSMS variables**

| Concept | Typical variable name(s) | Description | Example values |
|---------|-------------------------|-------------|----------------|
| Household size | `hhsize`, `hh_size` | Number of usual household members | 1, 2, 3, ... |
| Per capita consumption | `pcexp`, `pce`, `totcons_pc` | Total household consumption divided by household size | Continuous, in local currency |
| Rural/urban | `urbrur`, `urban`, `sector` | Geographic classification of residence | 1 = Rural, 2 = Urban |
| Region | `region`, `state`, `province` | Administrative division (state, province, district) | Varies by country |
| Gender of head | `sex_head`, `hh_head_sex` | Sex of household head | 1 = Male, 2 = Female |
| Age | `age`, `age_years` | Age in completed years | 0, 1, 2, ..., 100+ |
| Years of education | `educ`, `educ_yrs`, `yrs_school` | Completed years of formal schooling | 0, 1, 2, ..., 16+ |
| School enrollment | `enrolled`, `attend_school` | Currently attending school | 0 = No, 1 = Yes |
| Employment status | `empstat`, `work` | Labor force participation | Varies (see value labels) |
| Sex | `sex`, `gender` | Biological sex | 1 = Male, 2 = Female |


### Working with these variables in STATA

Once you have opened an LSMS dataset in STATA, you can examine these variables using basic commands. For example, to see all variables related to education in a dataset, you might use:

```stata
describe *educ*
```

This command shows all variables whose names contain "educ". To see both the variable name and its label (which is usually more informative), use:

```stata
describe, simple
describe *school*
```

To understand how a categorical variable is coded, use the `codebook` command:

```stata
codebook region
```

This displays the variable label, value labels, and summary statistics, helping you understand both what the variable measures and how responses are distributed in your sample.

To see value labels for a specific variable:

```stata
label list region_label
```

(Replace `region_label` with the actual label name shown in the `codebook` output.)


### Important caveats

Several important considerations apply when working with these common variables:

**Variable names are not standardized**: While the concepts are similar across surveys, variable names differ. A variable called `hhsize` in one survey might be called `hh_members` or `household_size` in another. Always check your specific survey's codebook.

**Definitions may vary**: Even when measuring the same concept, surveys may use slightly different definitions. "Household size" in one survey might count only usual residents, while another might include temporary visitors. "Employment" might be defined as working for pay, or it might include unpaid family work. Read the questionnaire to understand exact definitions.

**Be critical of default variables**: Some common variables reflect problematic assumptions. "Gender of household head" assumes a clear, single household head (often male), which may not reflect actual household decision-making structures. When using such variables, acknowledge these limitations in your analysis.

**Missing values matter**: Demographic variables like age and sex typically have very few missing values, but economic variables like income or consumption may have more substantial missingness. Always check for missing data before conducting analysis.

**Context-specific variables are often more interesting**: While these common variables are useful starting points, the most policy-relevant insights often come from context-specific variables. Agricultural surveys include detailed crop and input data. Health surveys include anthropometric measurements. Education surveys include test scores and school quality indicators. Do not limit yourself to the "common" variables -- explore the full richness of the data.


### From variables to analysis

Understanding individual variables is only the first step. Policy questions rarely involve single variables in isolation. Instead, you will typically need to:

- Combine multiple variables (for example, creating age groups from continuous age)
- Merge variables from different files (for example, linking individual education to household consumption)
- Calculate derived measures (for example, consumption per capita, dependency ratios)
- Disaggregate by subgroups (for example, comparing rural and urban patterns)

We cover these data manipulation tasks in Chapter B.2. For now, the goal is simply to become comfortable locating variables, understanding their documentation, and examining their distributions. This foundational data literacy will serve you throughout your work with LSMS and other survey datasets.

