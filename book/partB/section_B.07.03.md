# Representativity: the foundation of valid inference

In the previous section, we established that sampling is often the only feasible approach for gathering policy-relevant evidence. But not all samples are created equal. A poorly designed sample -- no matter how large -- can lead policymakers astray, while a well-designed sample of modest size can provide reliable guidance. The difference lies in a concept called representativity.

## What makes a sample representative?

When we say a sample is **representative**, we mean something quite specific: the sample reflects the characteristics of the population in such a way that findings from the sample can be generalized to the population with known and quantifiable uncertainty. This is not the same as saying the sample "looks like" the population in some vague sense. Representativity has a precise technical meaning grounded in probability theory.

The foundation of a representative sample is **random sampling** -- a process where every member of the population has a known, non-zero probability of being selected. In the simplest case, every member has an equal probability of selection. This might seem like a minor technical detail, but it is absolutely fundamental: random sampling is what allows us to use the laws of probability (the Law of Large Numbers and Central Limit Theorem from later in this chapter) to make inferences about the population.

Consider an example from public health policy. Suppose a ministry of health in Tanzania wants to estimate the vaccination coverage rate for children under five. They could visit ten easily accessible health clinics in Dar es Salaam and survey families who attend. This sample would be easy to collect and might include hundreds of children. But would it be representative of all Tanzanian children? Almost certainly not. Families who attend urban health clinics likely differ systematically from rural families, from families in remote areas, and from families who do not seek health services. The sample would systematically overestimate vaccination coverage.

Contrast this with the approach used in Tanzania's Demographic and Health Survey, which employs a probability sampling design. Every household in Tanzania has a known probability of being selected (though not necessarily an equal probability -- we'll return to this shortly). The resulting sample, while more costly and complex to collect, provides a sound basis for inference about the entire population.

:::{admonition} Representative does not mean "typical"
:class: warning

A common misconception is that a representative sample must contain "typical" or "average" members of the population. This is incorrect. A representative sample will naturally include diversity -- some observations far above the mean, some far below. What matters is that the selection process gives each member of the population a known probability of inclusion. A sample of unusual observations selected through proper random sampling is more valuable for inference than a sample of "typical" observations selected through convenience.
:::

:::{figure} /_static/figures/B.07.03.1.png
---
align: center
---
:::

## Sampling methods

Understanding what makes a sample representative requires familiarity with different sampling methods. We can divide these methods into two broad categories: probability sampling methods, which provide a basis for statistical inference, and non-probability sampling methods, which do not.

### Probability sampling methods

**Simple random sampling** is the most straightforward probability sampling method. Every member of the population has an equal probability of selection, and selections are independent of one another. Imagine placing every member of the population on an equally-sized slip of paper in a hat, mixing thoroughly, and drawing slips blindly. While conceptually simple, pure simple random sampling is rare in large-scale policy research because it requires a complete list of the population (a sampling frame) and can be logistically challenging when the population is geographically dispersed.

Example: A researcher studying small business owners in Kigali, Rwanda might obtain a complete registry of licensed businesses from the city government, assign each a number, and use a random number generator to select 300 businesses for a survey. This would be simple random sampling.

**Stratified sampling** divides the population into mutually exclusive subgroups (strata) based on characteristics that matter for the research question, then draws a random sample from each stratum. Stratification serves two purposes: it ensures adequate representation of important subgroups, and it can improve precision by reducing sampling variability.

Example: In estimating agricultural productivity across India, researchers might stratify by agro-ecological zones (such as arid regions, coastal areas, and high-rainfall zones), recognizing that farming practices and yields vary dramatically across these contexts. Drawing random samples within each zone ensures that the national estimate reflects this geographic diversity and allows for separate analysis of each zone.

**Cluster sampling** divides the population into clusters (often geographic units like villages or census blocks), randomly selects some clusters, and surveys all members within selected clusters (or a random sample within clusters, called two-stage cluster sampling). Cluster sampling is common in household surveys because it dramatically reduces travel costs and logistical complexity.

Example: Rather than visiting randomly selected households scattered across all 36 states of Nigeria, the Nigeria Living Standards Measurement Study first randomly selects local government areas (primary sampling units), then enumeration areas within those local governments (secondary sampling units), and finally households within those enumeration areas. Interviewers then visit geographically concentrated clusters of households rather than traveling across the entire country {cite:p}`worldbank2019nigeria`.

**Systematic sampling** selects every kth member from a list, after a random start. If you need a sample of 500 from a list of 5,000, you would randomly select a starting point between 1 and 10, then select every 10th person thereafter. Systematic sampling is often easier to implement than simple random sampling and can provide similar results, though care must be taken if the list has any periodic patterns.

Example: A hospital administrator studying patient wait times might systematically sample every 15th patient arriving during a specified week, capturing variation across different times of day and days of the week.

### Non-probability sampling methods

While probability sampling provides the foundation for statistical inference, non-probability methods have legitimate uses in policy research, particularly in exploratory or qualitative work.

**Convenience sampling** selects individuals who are easiest to reach. The urban health clinic example above is a convenience sample. While inexpensive and quick, convenience sampling provides no basis for generalization because the probability of selection is unknown and almost certainly unequal.

**Purposive sampling** (also called judgment sampling) deliberately selects individuals with specific characteristics relevant to the research question. An evaluator studying an innovative agricultural extension program might purposively select villages that adopted different aspects of the program to understand how implementation varied.

**Quota sampling** sets targets for different subgroups (similar to stratification), but fills these quotas through non-random selection. A pollster might set quotas to match the population's age and gender distribution but allow interviewers to choose respondents who meet these criteria. Quota sampling was once common in opinion polling but has largely been replaced by probability methods because it can introduce selection bias {cite:p}`groves2009survey`.

:::{admonition} When are non-probability methods appropriate?
:class: tip

Non-probability sampling methods can be appropriate when:
- The goal is exploration or hypothesis generation rather than population estimation
- The research is qualitative and uses analytic rather than statistical generalization (see Part C)
- Resource constraints make probability sampling infeasible for a preliminary study
- The population has no sampling frame and is difficult to enumerate

However, non-probability samples should never be used to calculate population estimates with confidence intervals or standard errors, as the mathematical foundations of statistical inference do not apply.
:::

[**Placeholder for Table 3.1**: Comparison table with columns for: Sampling Method | Description | Advantages | Limitations | Common Applications. Rows for simple random, stratified, cluster, systematic, convenience, purposive, and quota sampling. Include icons or visual markers to distinguish probability from non-probability methods.]

### Probability sampling in practice: the Nigeria LSMS example

Large-scale household surveys used for policy planning typically employ complex probability sampling designs that combine multiple methods. The Nigeria General Household Survey, part of the Living Standards Measurement Study, provides an instructive example {cite:p}`worldbank2019nigeria`.

Nigeria has a population exceeding 200 million people living across diverse geographic, economic, and cultural contexts. A simple random sample of households would require a complete list of all households in Nigeria (which does not exist) and would likely result in selected households scattered across vast distances, making data collection prohibitively expensive.

Instead, the survey uses a stratified, multistage cluster design:

**First, stratification**: Nigeria is divided into 36 states plus the Federal Capital Territory. Each state is further divided into urban and rural areas, creating 74 strata. This ensures representation of all states and both urban and rural populations.

**Then, multistage cluster sampling**:
- **Stage 1**: Within each stratum, enumeration areas (small geographic units from the census) are randomly selected with probability proportional to size. Larger enumeration areas have a higher chance of selection.
- **Stage 2**: Within each selected enumeration area, households are randomly selected from a complete listing.

This design has several important features:

1. **It is a probability sample**: Every household in Nigeria has a known, non-zero probability of selection (though these probabilities differ by design).

2. **It balances precision and cost**: Clustering reduces travel costs and makes the survey feasible, while stratification ensures adequate representation of important subgroups.

3. **It requires sampling weights**: Because selection probabilities differ, analysis must account for this through weights. A household in a small, rural enumeration area might represent more households in the population than one in a large, urban area. STATA and other statistical software can incorporate these weights in analysis (we will see how in later chapters).

4. **Clustering affects standard errors**: Because households in the same cluster are more similar to each other than to randomly selected households across the country, the effective sample size is smaller than the number of households surveyed. This is accounted for through design effects in variance estimation.

The resulting survey of approximately 5,000 households provides representative estimates for Nigeria as a whole, for urban and rural areas separately, and for each of the six geopolitical zones, even though these 5,000 households are a tiny fraction (roughly 0.01%) of Nigeria's 40 million households. Representativity comes from the probability sampling design, not from sampling a large percentage of the population.

## Common threats to representativity

Even well-designed probability samples can fail to be representative if certain problems arise during implementation. Three threats deserve particular attention.

### Selection bias

**Selection bias** occurs when certain members of the population are systematically excluded from the sample or have a lower probability of selection than the sampling design intends. The gap between the intended sampling frame and the actual population is a common source of selection bias.

Consider a survey on mobile phone usage and access to information in Bangladesh. The sampling frame consists of households listed in the most recent census. However, several groups may be systematically excluded:

- Households that formed after the census (newly married couples, recent migrants)
- Informal settlements not captured in official enumerations
- Mobile populations such as seasonal agricultural workers
- Homeless individuals

If these excluded groups differ from the included population in their mobile phone usage, estimates from the sample will be biased. In this case, newer households and urban migrants might actually have higher mobile phone penetration than established households, so the survey would underestimate access {cite:p}`gibson2017mobile`.

Selection bias is particularly concerning because it cannot be corrected through statistical techniques. A biased sample of 10,000 observations is less useful for population inference than an unbiased sample of 500.

### Nonresponse bias

**Nonresponse bias** occurs when selected individuals refuse to participate or cannot be reached, and these nonrespondents differ systematically from respondents. Some nonresponse is inevitable in any survey, but high nonresponse rates or systematic patterns of nonresponse threaten representativity.

In a study of household expenditure in urban Tanzania, researchers may successfully interview 85% of selected households. This might seem acceptable, but consider who the 15% of nonrespondents might be:

- Wealthy households in gated communities with restricted access
- Households where all adults work long hours outside the home
- Households that refuse due to concerns about taxation or government scrutiny

If these nonrespondents have systematically different expenditure patterns than respondents, the survey will produce biased estimates. Wealthy households and dual-income households likely spend differently than the households included in the sample, potentially leading to underestimates of urban consumption {cite:p}`groves2009survey`.

Good survey practice includes multiple attempts to contact nonrespondents, incentives for participation, and statistical adjustments for nonresponse patterns. However, high-quality probability sampling from the start provides the best protection.

### Coverage bias

**Coverage bias** is closely related to selection bias but specifically refers to the gap between the population of interest (target population) and the population that can actually be sampled (sampling frame).

Phone surveys have become increasingly common in policy research due to their lower cost compared to face-to-face interviews. During the COVID-19 pandemic, many statistical agencies shifted to phone surveys when in-person data collection became impossible. However, phone surveys suffer from coverage bias in many contexts.

In Malawi, mobile phone penetration is approximately 50% of the adult population, with much lower rates in rural areas and among the poorest households {cite:p}`worldbank2020individuals`. A phone survey to assess the economic impacts of COVID-19 would systematically exclude the poorer, more rural half of the population -- precisely the groups most vulnerable to economic shocks. Any population estimates from such a survey would be biased, overrepresenting urban, wealthier, more connected Malawians.

Similarly, online surveys suffer severe coverage bias in many policy contexts. While internet penetration is high in urban India, it drops dramatically in rural areas and varies by age, education, and gender. An online survey about agricultural practices would miss most small-scale farmers.

:::{warning}
**Large sample size does not guarantee representativeness**

One of the most persistent misconceptions in policy research is that a large sample is automatically representative. Sample size affects **precision** -- how narrow the confidence interval is -- but does nothing to fix **bias** resulting from poor sampling design.

A convenience sample of 10,000 urban residents reached through social media will not provide representative estimates for a national population, no matter how many people respond. The selection process, not the sample size, determines representativity.

Conversely, a well-designed probability sample of 1,000 carefully selected respondents provides a much better foundation for inference about a population of millions than a poorly designed sample ten times larger.
:::

## Generalization and external validity

Understanding representativity helps clarify when and how we can generalize from sample to population. This connects directly to the concept of external validity introduced in Chapter A.1 {cite:p}`shadish2002experimental`.

### From sample to population: when is generalization justified?

Statistical generalization from sample to population is justified when three conditions are met:

1. **The sample was drawn using probability sampling methods** from a well-defined sampling frame
2. **Threats to representativity** (selection bias, nonresponse bias, coverage bias) are minimal or have been addressed through weighting or other adjustments
3. **The population of interest matches the sampled population** -- that is, there is no significant coverage gap

When these conditions are met, we can use the statistical methods developed in the rest of this chapter to quantify uncertainty and make inferences about population parameters.

### Target population versus sampled population

The **target population** is the group about which we want to draw conclusions. The **sampled population** is the group from which our sample was actually drawn. These may differ, and the difference limits generalization.

Example: A researcher wants to understand child nutrition across all of Pakistan (target population). However, the survey can only access households in areas controlled by the government and where security permits data collection (sampled population). Conflict-affected areas and some remote regions are excluded. Any conclusions drawn from the sample apply strictly to the sampled population -- children in accessible areas of Pakistan -- and generalizing to the full target population requires assumptions about how excluded areas differ from included ones.

This is not a failure of the survey design, but rather an honest acknowledgment of constraints. Good research practice involves clearly defining both target and sampled populations and being explicit about the limits of generalization.

### Limits of generalization

Several factors limit how far we can generalize from our sample:

**Time**: Estimates from a sample collected in 2020 describe the population in 2020. Generalizing to 2025 requires assuming stability or modeling trends.

**Space**: A representative sample for Tanzania does not tell us about Kenya, even though the countries are neighbors. Regional estimates may not generalize within countries (what is true for coastal regions may not hold in the interior).

**Subgroups**: A nationally representative sample may be too small to make precise inferences about small subgroups. A survey that provides good estimates for a country as a whole might have too few respondents in any single district to estimate district-level parameters precisely.

**Conditions**: Samples collected under normal conditions may not represent populations under stress. A survey conducted in peacetime may not generalize to the same population during conflict.

These limitations do not invalidate sample-based research. Rather, they encourage careful thought about the scope of our claims and appropriate humility about what our evidence can and cannot tell us.

### A brief note on ethics and exclusion

Who is included in samples, and who is excluded, is not just a technical question -- it is an ethical one. Sampling frames based on property ownership exclude landless populations. Household surveys can undercount mobile populations, homeless individuals, and those living in informal settlements. Language barriers and accessibility issues may exclude people with disabilities.

When policy decisions rest on sample-based evidence, excluded populations are rendered invisible. Their needs, experiences, and circumstances do not inform policy. This is particularly concerning because excluded groups are often the most marginalized and vulnerable -- precisely those whom policy should serve.

Good sampling practice strives for inclusion and acknowledges limitations. When complete inclusion is not feasible, researchers should explicitly state who is excluded and, where possible, employ supplementary methods to understand the excluded populations' circumstances. We will return to questions of research ethics and equity in greater detail in Chapter A.5.

