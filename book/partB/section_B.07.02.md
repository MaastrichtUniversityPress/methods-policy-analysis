# Why we sample

Policy makers face a fundamental challenge: they need reliable information about entire populations to design effective interventions, but collecting data from every single person is rarely feasible. A minister of health needs to know vaccination coverage rates for children under five, but cannot visit every household in the country. An education planner must understand literacy rates across different regions, but cannot test every adult. A poverty reduction program requires accurate estimates of household income, but cannot survey every family.

This tension between the need for complete information and the practical constraints of data collection leads us to one of the most powerful tools in policy research: sampling. By carefully selecting and studying a subset of the population, we can draw reliable conclusions about the whole while using only a fraction of the resources that complete enumeration would require.

## Census versus sample

When policy researchers need information about a population, they face a fundamental choice: should they attempt to collect data from everyone, or from a carefully selected subset?

**Complete enumeration**, commonly called a **census**, involves surveying every member of a specified population. National population censuses, conducted in most countries every ten years, exemplify this approach. In Nigeria's 2006 census, enumerators attempted to count every person in the country -- a massive undertaking involving thousands of field workers, extensive logistics, and years of planning {cite:p}`npc2009population`. The advantage of a census is clear: when executed successfully, it provides exhaustive information about the entire population, leaving no uncertainty about population characteristics.

However, censuses come with substantial disadvantages that make them impractical for most policy research needs:

- **Prohibitive cost**: The financial burden of reaching every household in a country can be enormous. Tanzania's 2022 census cost approximately \$175 million {cite:p}`nbstz2022census`, a significant expense even spread over the decade between censuses.

- **Time-intensive**: Planning, executing, and processing a national census typically takes years. By the time final results are published, the information may already be outdated for rapidly changing policy priorities.

- **Often impossible**: For many research questions, complete enumeration simply cannot be achieved. Measuring unemployment rates requires regular, frequent data collection -- waiting ten years between observations would make the data useless for policy making.

- **Data quality concerns**: The sheer scale of census operations can paradoxically reduce data quality, as training thousands of temporary enumerators consistently proves difficult and supervision becomes challenging.

**Partial enumeration**, or **sampling**, involves surveying only a subset of the population, selected through careful methods we will explore in section 3. Uganda's National Panel Survey, part of the Living Standards Measurement Study (LSMS) program, illustrates this approach {cite:p}`worldbank2024ugandanps`. Rather than surveying all Ugandan households, the survey collects detailed information from approximately 3'000 households selected to represent the national population. These households answer extensive questions about income, consumption, education, health, agriculture, and employment -- far more detailed information than a census could feasibly collect.

Sampling offers several compelling advantages:

- **Feasibility**: Surveying 3'000 households is logistically manageable in ways that surveying millions is not.

- **Timeliness**: Sample surveys can be conducted frequently. Labor force surveys in many countries run quarterly, providing policy makers with up-to-date employment statistics.

- **Cost-effectiveness**: The resources saved by surveying a fraction of the population can be redirected toward improving data quality, training enumerators more thoroughly, or asking more detailed questions.

- **Depth of inquiry**: The LSMS surveys ask hundreds of questions that would be impractical in a census. Detailed consumption modules, time-use diaries, and agricultural production data require substantial interview time that only sample surveys can accommodate.

The primary disadvantage of sampling is **uncertainty**: because we observe only a portion of the population, our estimates will not exactly match the true population values. A sample of 3'000 Ugandan households will not produce exactly the same average income as surveying all 10 million households in the country. This uncertainty, however, can be quantified and managed -- indeed, the remainder of this chapter develops the tools for doing precisely that.

:::{figure} /_static/figures/B.07.02.1.png
---
align: center
---
:::

:::{admonition} Policy maker's perspective: When is a census necessary?
:class: tip

For most policy research questions, well-designed sample surveys provide sufficient information at a fraction of the cost of complete enumeration. Censuses remain essential for specific purposes:

- **Constitutional requirements**: Many countries legally mandate population counts for electoral districting and resource allocation.
- **Small area estimates**: When policy makers need precise information about small geographic units (individual villages or city neighborhoods), sample surveys may not include enough observations from each area.
- **Rare populations**: Studying very small groups (for example, speakers of endangered languages) may require screening entire populations to find enough cases.
- **Political legitimacy**: Some interventions benefit from the perception of universal participation, even if a sample would be technically sufficient.

For questions about national poverty rates, average educational attainment, health outcomes, or labor market conditions, sample surveys offer better value. They can be conducted more frequently, collect richer data, and maintain higher quality standards than censuses while providing estimates that are "good enough" for informed policy decisions.
:::

## The cost-precision tradeoff

Sample size fundamentally shapes both the cost of data collection and the precision of the estimates we obtain. This creates a central tradeoff in research design that policy makers must navigate.

Larger samples provide more precise estimates -- an intuition we will formalize later in this chapter. If we survey 5'000 Nigerian households about their income, our estimate of average national income will be closer to the true value than if we survey only 500 households. With 50'000 households, we would be closer still. The uncertainty in our estimates decreases as sample size increases, making our conclusions more reliable.

But larger samples cost more. Each additional household surveyed requires time, transportation, enumerator wages, data processing, and supervision. The LSMS surveys balance these considerations carefully. Nigeria's LSMS-Integrated Surveys in Agriculture (LSMS-ISA) surveys approximately 5'000 households {cite:p}`worldbank2024nigeriaghs`. Expanding to 10'000 households would improve precision, but would it improve precision enough to justify doubling the budget? Conversely, surveying only 2'500 households would save money, but would the resulting uncertainty make the data less useful for policy decisions?

Different surveys make different choices along this cost-precision frontier, depending on their purposes and resources:

- **Demographic and Health Surveys (DHS)** typically sample 5'000 to 30'000 households, with larger samples in bigger countries or when detailed regional estimates are needed {cite:p}`dhs2024methodology`.

- **Multiple Indicator Cluster Surveys (MICS)**, designed to be less expensive alternatives, often use smaller samples of around 10'000 to 15'000 households {cite:p}`unicef2024mics`.

- **Labor force surveys** vary widely by country, with some collecting data from fewer than 10'000 households quarterly while others survey more than 100'000 households annually.

- **LSMS surveys** typically range from 3'000 to 6'000 households, prioritizing depth of data collection over breadth of coverage.

These choices reflect explicit decisions about the cost-precision tradeoff. A quarterly labor force survey might accept somewhat less precision in exchange for timeliness and frequency. A DHS survey might invest in a larger sample to produce reliable estimates for individual provinces. An LSMS survey might use a smaller sample to preserve budget for extensive questionnaires and repeated visits to the same households over time.

Understanding that this tradeoff exists -- and that it can be managed systematically -- represents a crucial insight for policy research. We cannot eliminate uncertainty by wishing it away, but we can choose how much uncertainty we are willing to accept given our budget constraints and policy needs. The tools developed in the rest of this chapter provide the mathematical foundation for making these choices rigorously.

Later in this chapter, we will see that precision does not increase linearly with sample size. Doubling the sample does not double the precision; the relationship involves square roots in ways we will explore in section 9. This mathematical reality shapes optimal survey design: very small samples provide insufficient precision, very large samples provide diminishing returns, and the "right" size depends on available resources and required precision for the policy question at hand.

## Real-world sampling in policy

Sample surveys form the empirical foundation for many of the most important statistics that guide policy decisions around the world. Understanding where these numbers come from -- and recognizing that they come from samples, not censuses -- helps policy makers interpret evidence appropriately.

**Labor market statistics** illustrate sampling in action. When international organizations report that youth unemployment in a country stands at 18.3 percent, that figure typically comes from a sample survey. The International Labour Organization (ILO) has developed standardized methodologies for labor force surveys that most countries follow {cite:p}`ilo2013resolution`. These surveys typically collect data from 10'000 to 100'000 households, asking detailed questions about employment status, hours worked, job search activities, and earnings. The estimates are then used to calculate national unemployment rates, labor force participation, and sectoral employment patterns -- all from samples representing tiny fractions of the national workforce.

**Poverty measurement** provides another critical example. When the World Bank reports that 40 percent of Malawians live below the national poverty line, this statistic derives from household consumption data collected in sample surveys {cite:p}`worldbank2024poverty`. National statistical offices conduct periodic household budget surveys, often with World Bank technical support, that ask detailed questions about food consumption, non-food expenditures, and household assets. The LSMS surveys have proven especially valuable for poverty analysis because they collect comprehensive consumption data. In Tanzania, the LSMS sample of approximately 3'000 households provides the foundation for national poverty estimates, regional poverty comparisons, and analysis of poverty dynamics over time {cite:p}`worldbank2024tanzanianps`.

**Health surveillance and program evaluation** depend heavily on sample surveys. When health ministries need to know vaccination coverage rates, prevalence of malnutrition, or incidence of infectious diseases, they typically rely on specialized health surveys rather than attempting to examine every person in the country. The DHS and MICS programs have standardized questionnaires and sampling methods that enable comparison across countries and over time. These surveys collect biomarkers (measuring anemia, testing for HIV, recording anthropometric measurements) from sampled individuals, not from entire populations. A MICS survey in Nigeria might test 15'000 children for anemia -- a substantial undertaking, but far more feasible than testing all 40 million Nigerian children under age five.

**Educational assessments** increasingly use sophisticated sampling designs. The Programme for International Student Assessment (PISA), which compares educational outcomes across countries, does not test all 15-year-olds globally {cite:p}`oecd2024pisa`. Instead, it uses stratified random sampling to select approximately 5'000 to 7'000 students per country, ensuring representation across different school types, regions, and socioeconomic backgrounds. Similarly, the Trends in International Mathematics and Science Study (TIMSS) samples students within sampled schools to produce internationally comparable achievement data {cite:p}`iea2020timss`.

**Agricultural statistics** face unique sampling challenges. Measuring crop production requires not only surveying farm households but also, ideally, measuring actual plot sizes and crop yields directly. The LSMS-ISA surveys in countries including Nigeria, Tanzania, Uganda, Ethiopia, and Malawi pioneered the integration of agricultural measurements into household surveys {cite:p}`worldbank2024lsmsisa`. Enumerators visit sampled farm plots, use GPS devices to measure plot areas, conduct crop cuts to estimate yields, and interview farmers about inputs and outputs. This produces far more accurate agricultural data than farmers' own estimates would provide, but remains feasible only because of sampling -- attempting such detailed measurement on every farm plot in Nigeria would be impossible.

These examples share important characteristics:

- **Regular repetition**: Most policy-relevant surveys are conducted periodically (quarterly, annually, or every few years) rather than as one-time exercises. This allows monitoring of trends and evaluation of policy impacts over time.

- **Standardized methods**: Following consistent methodologies across time and space enables comparison. The ILO labor force survey guidelines ensure that unemployment rates measured in Uganda can be meaningfully compared to those measured in Vietnam.

- **Quality over coverage**: Sample surveys can invest more heavily in training enumerators, supervising data collection, validating responses, and ensuring data quality than censuses can achieve. The LSMS surveys are known for rigorous quality control.

- **Specialized content**: Because samples are smaller and more manageable, surveys can ask detailed questions that would be impractical in a census. This produces richer data for policy analysis.

:::{admonition} International perspective: Sampling across diverse contexts
:class: note

While the statistical principles of sampling apply universally, practical implementation varies across contexts. Researchers designing surveys in different settings face distinct challenges:

In **urban settings**, high population density makes household listing and sampling relatively straightforward, but high-rise buildings, gated communities, and security concerns can complicate enumeration. Sampling designs must account for these access challenges.

In **rural areas**, dispersed populations increase travel time and costs between sampled households. Survey budgets must account for longer fieldwork periods. The LSMS surveys in countries like Ethiopia and Malawi, with predominantly rural populations, cluster sampled households geographically to make data collection feasible.

In **mobile or nomadic populations**, standard household sampling frames break down. Alternative approaches, such as sampling at water points or markets, may be necessary. This affects what we can reliably measure.

**Rapidly growing urban areas** pose sampling frame challenges, as population registers and maps quickly become outdated. Survey teams may need to update listings shortly before fieldwork begins.

These practical realities shape what we can learn from samples and influence how we interpret survey estimates. While the mathematics of sampling distributions (covered later in this chapter) remains constant, successful survey implementation requires adapting methods to local contexts.
:::

Recognizing that major policy statistics come from samples rather than complete counts is essential for critical engagement with evidence. When a report states that poverty declined from 45 percent to 38 percent, we should ask: from what surveys do these estimates come? How large were the samples? Are the differences larger than the uncertainty in the estimates? The conceptual and mathematical tools developed throughout this chapter provide the foundation for answering these questions rigorously.

