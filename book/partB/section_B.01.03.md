# How LSMS surveys work

Understanding how LSMS surveys are structured and what information they collect is essential for working with this data effectively. This section examines the survey instruments, the multi-level structure of data collection, and the key modules that capture different dimensions of household welfare.

## Survey structure overview

LSMS surveys employ a multi-instrument approach to capture not just household characteristics in isolation, but also the broader context in which households make decisions and experience outcomes. This design reflects a fundamental insight: household welfare depends not only on internal characteristics like income and education, but also on external factors like available services, market prices, and infrastructure quality {cite:p}`grosh2000designing`.

Most LSMS surveys use **four distinct survey instruments**, each targeting a different unit of observation and capturing complementary information:

:::{table} LSMS Survey Instruments
:name: B.01.03.1

| Instrument | Administered To | Key Information |
|------------|-----------------|-----------------|
| Household Questionnaire | Households (primary instrument) | Demographics, consumption, education, health, employment, assets, agricultural production, enterprises |
| Community Questionnaire | Communities or enumeration areas | Local services, infrastructure, market access, prices, economic activities, social organizations |
| Price Questionnaire | Local markets in survey areas | Prices for common food and non-food items, seasonal price variation, cost of living differences |
| Facility Questionnaires | Schools, health facilities, other service providers | Services available, quality indicators, fees and costs, accessibility, staffing and resources |
:::

The use of multiple instruments matters for policy analysis. Consider a question like "Why do some children attend school while others do not?" A household questionnaire can tell us about the child's age, the household's economic status, and whether the child is enrolled. But to fully understand enrollment decisions, we also need to know: How far is the nearest school? What are the fees? Is the school adequately staffed? What is the quality of instruction? The facility questionnaire and community questionnaire provide this crucial context {cite:p}`unsd2005lsms`.

Similarly, when measuring poverty through consumption expenditure, we need to account for the fact that the same amount of money buys different quantities of goods in different locations. The price questionnaire enables researchers to adjust consumption measures for local price differences, producing more accurate comparisons across regions.

## The household questionnaire (core)

The household questionnaire is the primary LSMS instrument and typically the most extensive. What makes LSMS household data particularly rich is that information is collected at **three distinct levels**, each serving different analytical purposes.

### Three levels of data collection

**Individual level**: Information collected for each person who is a usual member of the household. This includes demographic characteristics (age, sex, relationship to household head), education status and attainment, health status and care-seeking behavior, employment and labor market participation, and time use. In a household of five people, the dataset will have five individual-level observations from this household.

**Household level**: Information that applies collectively to the household as a whole. This includes housing characteristics (materials, number of rooms, tenure), access to utilities (electricity, water, sanitation), ownership of durable goods, total consumption expenditure, exposure to shocks (droughts, floods, illness, job loss), and participation in social programs. There is one household-level observation per household surveyed.

**Household activities level**: Information about economic activities undertaken by the household as a unit. This includes agricultural production (crops grown, inputs used, harvest quantities), household enterprises (small businesses operated by household members), and livestock ownership and management. The number of observations depends on how many activities the household engages in. For example, a household might have three agricultural plots and one small business, generating four activity-level observations.

### Why this structure matters

The multi-level structure reflects how households actually function and make decisions. Consider a concrete example from Nigeria's LSMS. A household might consist of six people: a married couple (both age 35), three children (ages 12, 8, and 4), and the husband's elderly mother (age 68). At the **individual level**, we would learn that the 12-year-old is enrolled in primary school, the 8-year-old is not enrolled, and the 68-year-old suffers from hypertension. At the **household level**, we would learn that the family lives in a three-room dwelling with electricity but no piped water, owns a radio and a bicycle but no television, and spent ₦450,000 on consumption last year. At the **activities level**, we might learn that the household farms two plots (one growing maize, one growing cassava) and operates a small retail shop.

This multi-level structure is critical for analysis. If we want to understand what determines school enrollment, we need individual-level data (each child's enrollment status) combined with household-level data (the family's economic resources) and potentially activities-level data (whether agricultural labor demands keep children out of school during planting and harvest seasons).

:::{admonition} Understanding household vs. individual variables
:class: tip

When working with LSMS data, always identify the level of each variable. Age and education are individual-level: each household member has their own values. Access to electricity is household-level: the entire household either has electricity or does not. Crop yield is activities-level: it varies by agricultural plot. Matching the unit of analysis to the research question is essential for correct interpretation.
:::

## Key modules

The LSMS household questionnaire is organized into modules, each focusing on a specific dimension of household welfare. While the exact modules vary somewhat across countries and survey waves, most LSMS surveys include a common core of modules that enable comprehensive welfare analysis and international comparability.

:::{table} Essential LSMS Modules
:name: B.01.03.2

| Module | Example Variables | Policy Applications |
|--------|-------------------|---------------------|
| **Demographics & Household Composition** | Age, sex, household size, relationship to head, marital status, migration history | Population demographics, dependency ratios, household structure analysis, migration patterns |
| **Education** | School enrollment status, educational attainment (highest grade completed), literacy, school expenditures (fees, uniforms, books, transportation), distance to school, reasons for non-enrollment | Education access and equity analysis, returns to education, education pricing policies, determinants of school participation, school quality assessment |
| **Health & Anthropometry** | Illness episodes, healthcare utilization (consultations, hospitalizations), health expenditures, anthropometric measurements (height, weight for children), self-reported health status, immunizations, disabilities | Health policy design, nutrition interventions targeting, healthcare pricing and access, understanding health determinants, child malnutrition analysis |
| **Employment & Labor** | Labor force status (employed, unemployed, not active), hours worked, occupation, sector (agriculture, industry, services, public/private), wages and earnings, multiple job holding, job search, informal employment | Labor market analysis, unemployment patterns, wage determination, returns to human capital, informal sector policies, employment program targeting |
| **Consumption & Expenditure** | Food expenditure (100+ items, both purchased and home-produced), non-food expenditure (clothing, transport, housing, utilities, personal care), durable goods, different recall periods by item type | **Primary welfare measure** for poverty analysis, inequality measurement, consumption smoothing analysis, targeting of social programs, subsidy incidence |
| **Agriculture** | Plot characteristics (size, location, tenure), crops planted by plot, agricultural inputs (seeds, fertilizer, pesticides, labor), harvest quantities, crop sales, livestock ownership and production, agricultural equipment, access to extension services | Agricultural productivity analysis, food security assessment, land policy, agricultural input subsidies, extension service effectiveness, rural livelihoods analysis |
| **Assets & Housing** | Housing characteristics (walls, roof, floor materials, number of rooms, tenure), ownership of durable goods (radio, television, bicycle, motorcycle, car, phone, computer, refrigerator), access to utilities (electricity, piped water, improved sanitation, internet), estimated dwelling value | Wealth measurement and asset indices, living conditions assessment, infrastructure planning, measuring inequality, asset accumulation over time |
| **Income & Transfers** | Remittances received (domestic and international), government transfer programs (pensions, social assistance), private transfers (from family, friends, NGOs), rental income, interest and dividends, asset sales | Understanding income diversification, role of remittances in household budgets, social protection effectiveness, non-labor income sources |
| **Savings, Credit & Financial Access** | Savings behavior, bank account ownership, mobile money use, access to credit, credit sources (formal banks, microfinance, informal lenders), outstanding loans, reasons for credit constraints, lending and borrowing patterns | Financial inclusion policies, credit market analysis, barriers to formal financial services, household financial strategies, effectiveness of microfinance |
| **Household Enterprises** | Non-farm business ownership and operation, type of business, inputs and costs, revenues and profits, enterprise employment, months of operation, location of business (home vs. separate premises) | Small business policies, non-farm income diversification, entrepreneurship barriers, enterprise formalization policies, urban vs. rural enterprise differences |
| **Shocks & Coping Strategies** | Types of shocks experienced (weather, health, economic, conflict, death of household member), shock severity, impacts on household welfare, coping mechanisms employed (selling assets, borrowing, reducing consumption, migration), access to safety nets | Social protection system design, disaster response planning, resilience building, identifying vulnerable populations, effectiveness of safety nets |
| **Time Use** | Time spent on different activities (work, childcare, household chores, education, leisure), gendered division of labor within households, seasonal variation in time allocation | Gender analysis of unpaid work, understanding household production, time poverty measurement, work-life balance policies |
| **Fertility & Family Planning** | Number of children ever born, birth histories, child mortality, desired family size, contraceptive knowledge and use, prenatal and postnatal care | Population policies, family planning program design and effectiveness, maternal health policies, understanding demographic transitions |
:::

Several features of this modular structure deserve emphasis. First, the **consumption and expenditure module** is typically the most detailed and time-consuming, reflecting its role as the primary measure of household welfare in developing country contexts. Where income is difficult to measure due to informal employment, self-employment, and agricultural production, consumption provides a more reliable indicator of living standards {cite:p}`deaton2000consumption`.

Second, many modules collect information at **multiple levels simultaneously**. The education module, for example, includes individual-level data (each person's enrollment and attainment), household-level data (total education expenditure), and community-level data from the facility questionnaire (characteristics of nearby schools). This enables analysis of how individual outcomes, household resources, and service availability interact.

Third, the **reference periods** vary strategically across modules and even within modules. Food consumption might use a seven-day recall period (what did you consume last week?), while durable goods purchases might use a twelve-month period (what did you buy in the past year?). These differences reflect extensive methodological research on how recall accuracy varies with item frequency and respondent memory {cite:p}`grosh2000designing`. Frequently purchased items need shorter recall periods; infrequent purchases can use longer periods.

Finally, while Table 2 presents modules separately for clarity, **household welfare is inherently multidimensional and interconnected**. A household's health outcomes depend partly on its consumption levels (nutrition), education (health knowledge), employment (occupational hazards), and housing (sanitation and living conditions). The modular structure of LSMS questionnaires enables researchers to analyze these complex interdependencies.

## Special feature: LSMS-ISA

In 2008, the World Bank launched the **Living Standards Measurement Study - Integrated Surveys on Agriculture (LSMS-ISA)**, a specialized variant of LSMS designed for Sub-Saharan African countries where agriculture remains central to livelihoods and food security {cite:p}`worldbank2024lsmsisa`. While LSMS-ISA surveys include all the standard LSMS modules, they feature significantly enhanced agricultural modules and methodological innovations.

The key innovations of LSMS-ISA include **panel survey design** (the same households are surveyed multiple times over several years, enabling analysis of changes and dynamics), **GPS technology** for georeferencing households and agricultural plots (allowing linkage to climate data, market locations, and other spatial information), **objective plot measurement** using GPS-based area measurement rather than relying solely on farmer reports (which often contain substantial measurement error), and **gender-disaggregated agricultural data** capturing who makes decisions about each plot, who works on it, and who controls crop revenues.

Eight partner countries currently participate in the LSMS-ISA program: Burkina Faso, Ethiopia, Malawi, Mali, Niger, Nigeria, Tanzania, and Uganda. These countries receive technical and financial support for implementing enhanced agricultural surveys that meet international quality standards while building domestic statistical capacity. The resulting datasets have proven particularly valuable for agricultural policy analysis, food security research, and understanding rural poverty dynamics in contexts where most households derive at least part of their livelihood from farming.

For students planning to work on agricultural policy, rural development, or food security issues in Sub-Saharan Africa, LSMS-ISA datasets offer exceptionally detailed information. However, for students focused on other policy domains or regions, the standard LSMS surveys provide the necessary data for most quantitative policy analysis.

