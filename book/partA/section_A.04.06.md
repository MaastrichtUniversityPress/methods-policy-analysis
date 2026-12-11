# Sampling strategies

Every researcher faces a fundamental constraint: you cannot study everyone or everything. When Kenya's government wants to understand youth unemployment, they cannot interview all 12 million young people. When evaluating a health program across 500 villages in Cambodia, researchers cannot collect detailed data from every household. When studying how farmers in Uganda respond to climate variability, practical limits force choices about which farmers to include.

These constraints make sampling not a weakness but a necessity. The critical question is not whether to sample -- you almost always must -- but how to sample strategically so you can still make meaningful claims about the broader population or phenomenon you care about. Good sampling decisions determine what you can conclude from your research. Poor sampling decisions can render even the most rigorous analysis meaningless.

This section examines how to make these sampling decisions. We'll explore different sampling strategies, when each is appropriate, and how to match sampling approaches to your research design and questions. Throughout, we'll emphasize a key principle: transparency about your sampling decisions and their limitations builds credibility more than claiming representativeness you don't have.

## Sampling fundamentals

Before exploring specific sampling strategies, we need to establish core concepts that apply across all approaches.

### Defining what you're sampling

Three related but distinct concepts organize sampling decisions:

**Unit of analysis**: This is what or who you are studying -- the "case" your research examines. Units can be individuals (students, farmers, patients), households, organizations (schools, clinics, businesses), geographic units (villages, districts, countries), time periods, policies, or events. Your research question determines your unit of analysis.

If you ask "Do conditional cash transfers improve children's school attendance?", your unit of analysis might be individual children. If you ask "How do schools implement new curricula?", your unit is schools. If you ask "What factors explain cross-country variation in poverty reduction?", your unit is countries.

**Level of analysis**: This describes where your unit sits on a scale from micro to macro. Micro-level analysis focuses on individuals. Meso-level examines organizations, communities, or institutions. Macro-level analyzes countries, regions, or systems. Research questions often span multiple levels -- you might study individual health outcomes while also considering community-level and national-level factors.

**Population**: This is the complete set of all cases you want to make claims about. If you want to understand migration decisions among rural households in Malawi, your population is all rural households in Malawi. If you want to understand how ministries of health across Sub-Saharan Africa respond to disease outbreaks, your population is all health ministries in that region.

**Sample**: These are the cases you actually study. Your sample is always a subset of your population (except in the rare situations when you can study the entire population, called a census).

The relationship between these concepts shapes what you can claim. You collect data from your sample, but you want to make inferences about your population. Whether those inferences are valid depends on how well your sample represents your population -- and this depends fundamentally on your sampling strategy.

:::{figure} /_static/figures/A.04.06.1.png
---
align: center
---
:::

### The central challenge

Every sampling strategy addresses the same challenge: How do I select cases from my population so I can say something meaningful about that population, or about the phenomenon I'm studying, based on analyzing only the selected cases?

Different research questions require different answers to this challenge. When your question is "What percentage of rural households in Kenya have access to clean water?", you need a sample that lets you estimate this percentage for all rural households -- this requires probability sampling that gives every household a known chance of selection. When your question is "How do community water committees navigate conflicts over water access?", you need a sample of committees facing such conflicts where you can study the process in depth -- this requires purposive sampling that deliberately selects information-rich cases.

The sampling strategy that works for one research question may be completely inappropriate for another. This is why sampling decisions must flow from research questions, not from convenience or habit.

### Generalization: Statistical versus analytical

Understanding two different types of generalization helps clarify why different sampling strategies exist.

**Statistical generalization** means inferring characteristics of a population from characteristics of a sample, with quantifiable precision and confidence. When a survey of 1,000 randomly selected Ugandan households finds that 45% use improved sanitation facilities, you can calculate confidence intervals (perhaps 42% to 48%) and state with known confidence (perhaps 95%) that the true population percentage falls within this range. Statistical generalization requires probability sampling -- every member of the population must have a known chance of selection.

**Analytical generalization** means developing or testing theoretical propositions that apply beyond your specific cases. When an in-depth case study of a successful community health program in rural Peru identifies how trust between health workers and community leaders enabled program success, this theoretical insight about the importance of trust may help understand programs in other contexts -- even though you cannot statistically generalize from one case to all programs. Analytical generalization relies on the logic connecting your cases to broader concepts and processes, not on the statistical representativeness of your cases {cite:p}`yin2003case`.

Most policy research involves both types of generalization. Surveys provide statistical generalizations about prevalence and patterns. Case studies and qualitative research provide analytical generalizations about processes and mechanisms. Mixed methods research can combine both, using statistical generalization to identify patterns and analytical generalization to explain them.

Understanding which type of generalization your research question requires helps determine which sampling strategy is appropriate. If you need to estimate how many or how much for a population, you need probability sampling for statistical generalization. If you need to understand how or why processes work, purposive sampling for analytical generalization often serves better.

## Probability sampling

Probability sampling is the foundation of statistical generalization. Its defining characteristic is simple but powerful: every member of the population has a known, non-zero chance of being selected. Usually this means equal probability -- every case has the same chance -- but some probability sampling designs intentionally give different cases different chances of selection while keeping these probabilities known.

This known-probability feature is what makes statistical inference possible. When selection is random, the sample will -- on average, with quantifiable uncertainty -- reflect the population. This doesn't mean any single random sample perfectly represents its population, but it means we can calculate how likely the sample is to differ from the population by any given amount.

### Simple random sampling

The conceptually simplest probability sampling approach gives every case an exactly equal chance of selection, like drawing names from a hat.

**How it works**: Number every case in your population from 1 to N. Use a random number generator to select n cases. Every case has probability n/N of selection.

**Example**: Researchers evaluating a nutrition program need a representative sample of program participants. They obtain a list of all 5,000 registered participants, assign each a number, and use random number generation to select 500 participants for detailed surveys. Each participant has a 10% chance (500/5,000) of selection.

**Practical requirements**: Simple random sampling sounds simple but requires:
- A **sampling frame** -- a complete, accurate list of all population members
- Unique identifiers for each case (numbers, names, IDs)
- Ability to contact and collect data from selected cases

The sampling frame requirement often proves challenging. Complete population lists don't exist for many groups policy researchers want to study. Who has a list of all informal sector workers? All migrant laborers? All households in slums lacking official addresses? When sampling frames have gaps, the resulting sample represents only those in the frame, not the broader population you care about.

**Strengths**:
- Conceptually straightforward
- Eliminates researcher selection bias
- Enables statistical inference with simple formulas
- Equal probability gives every case equal weight

**Limitations**:
- Requires sampling frame (often unavailable)
- May miss rare subgroups by chance if they're small
- Can be inefficient for geographically dispersed populations
- Treats population as homogeneous when it may have important subgroups

### Stratified random sampling

Stratified sampling addresses a key limitation of simple random sampling: when your population has important subgroups (strata), simple random sampling might by chance include too few members of small but important groups.

**How it works**: First, divide your population into mutually exclusive strata based on characteristics you know before sampling. Then randomly sample from within each stratum. You can sample proportionately (each stratum contributes to the sample in proportion to its size in the population) or disproportionately (oversample small strata to ensure adequate numbers for analysis, then weight results when estimating population parameters) {cite:p}`matthews2010research`.

**Example**: {cite:t}`koubi2016environmental` studied environmental perceptions and migration across five countries. Within each country, they needed to compare migrants with non-migrants. Migrants were a small fraction of the population. Simple random sampling might yield too few migrants for meaningful analysis. Instead, they used stratified sampling: within each country, they separately sampled migrants and non-migrants. For non-migrants, random sampling from the general population worked well. For migrants, they had to use different approaches (including snowball sampling) due to lack of sampling frames, illustrating how real research often adapts strategies to practical constraints.

**Example**: A study of agricultural extension programs in Kenya wants to ensure all four major ecological zones (highlands, lowlands, coastal, arid) are represented. Rather than simple random sampling that might underrepresent small zones by chance, researchers:
1. Divide the sampling frame of all farming households by ecological zone
2. Randomly select 200 households from each zone (proportionate would give more to larger zones, but equal numbers per zone helps comparison)
3. Weight results when estimating national statistics (since zones contribute equally to sample but not to population)

**When to stratify**: Stratify when:
- Subgroups differ systematically on outcomes you're studying
- You want to ensure all subgroups are adequately represented
- You plan subgroup analysis and need sufficient numbers in each group
- Stratifying variables are known before sampling (you must be able to divide the sampling frame into strata)

Common stratifying variables in policy research include geography (region, urban/rural), program participation status, institutional type (public/private schools), or demographic characteristics (if available in sampling frame).

**Strengths**:
- Ensures representation of all strata
- Maintains randomness within strata (enabling statistical inference)
- Enables precise subgroup analysis
- Can increase statistical efficiency (smaller standard errors) if strata are internally homogeneous
- Can be combined with cluster sampling (stratified cluster design)

**Limitations**:
- Requires information about stratifying variables for entire population (must know which stratum each case belongs to)
- Analysis becomes more complex (need to account for sampling design)
- Oversampling small strata requires weighting for population estimates
- Choice of stratifying variables requires judgment

### Cluster sampling

When your population is geographically dispersed and you lack a complete sampling frame of individuals, cluster sampling offers a practical alternative. Instead of selecting individuals directly, you select geographic clusters (areas), then sample within selected clusters.

**How it works**: Divide your population into geographic clusters (districts, villages, neighborhoods, schools). Randomly select a subset of clusters. Within selected clusters, either study all members (one-stage cluster sampling) or randomly sample members (two-stage cluster sampling). Multi-stage designs can add more levels (select regions, then districts within regions, then villages within districts, then households within villages) {cite:p}`matthews2010research`.

**Example**: {cite:t}`suckall2017reduced` studied migration aspirations in rural Malawi. Rather than trying to create a sampling frame of all rural households in Malawi, they:
1. Selected two rural villages as primary sampling units (clusters)
2. Within these villages, randomly sampled households
3. Additionally sampled an urban area to study migrants from rural areas

This cluster approach was feasible and cost-effective, though it meant the sample represented these particular villages rather than all of rural Malawi.

**Example**: A government evaluating a national school feeding program wants to survey students but cannot afford to visit all 10,000 primary schools. They:
1. Randomly select 100 districts (first-stage clusters)
2. Within each selected district, randomly select 5 schools (second-stage clusters)
3. Within each selected school, randomly select 30 students (third stage)

This three-stage cluster design yields 15,000 students (100 × 5 × 30) while requiring visits to only 500 schools instead of 10,000.

**Why use cluster sampling**:
- **Cost reduction**: Traveling to 100 villages across a country costs far more than traveling to 10 villages and sampling more households in each
- **No individual sampling frame needed**: You need a list of clusters (villages, schools), not a list of every individual
- **Logistically feasible**: Easier to organize data collection in selected areas than scattered individuals

**Important trade-off**: People within clusters tend to be more similar to each other than to people in other clusters (neighborhoods have shared characteristics, schools draw from local areas). This **design effect** means cluster samples provide less statistical information per person than simple random samples. You need a larger cluster sample than a simple random sample to achieve the same precision. Statistical analysis must account for clustering to avoid underestimating uncertainty.

**Strengths**:
- Dramatically reduces costs for dispersed populations
- Feasible when individual sampling frames don't exist
- Enables face-to-face data collection across large areas
- Can be combined with stratification (select clusters within strata)

**Limitations**:
- Design effects reduce statistical efficiency (need larger samples)
- Analysis more complex (must account for clustering)
- If clusters poorly chosen, can miss important variation
- Greater risk of implementation problems (if a selected cluster becomes inaccessible, you lose all cases from that cluster)

### Sample size considerations

A question researchers always face: How many cases do I need? For probability sampling, the answer depends on several factors:

**Population variance**: More homogeneous populations need smaller samples. If 95% of a population shares a characteristic, a small sample will likely capture it. If the population divides evenly on something you're measuring, you need larger samples to estimate this division precisely.

**Desired precision**: How precisely do you need to estimate population parameters? Estimating within ±10 percentage points requires fewer cases than estimating within ±2 percentage points.

**Subgroup analysis**: If you plan to analyze subgroups separately, you need enough cases in each subgroup. A sample of 400 might work for overall estimates but provide too few cases (perhaps only 40) in a subgroup comprising 10% of the population.

**Expected response rate**: If you expect only 60% of selected cases to participate, you need to sample more to reach your target. Selecting 500 cases with 60% response yields 300 completed surveys.

**Statistical power for experiments**: When testing whether an intervention has effects, you need enough cases to detect effects of the size you care about with acceptable confidence. Smaller expected effects require larger samples. Online calculators can help, but consulting a statistician is wise for complex designs.

For policy research using randomized controlled trials, samples of several thousand participants are common. The World Bank notes that impact evaluations often need samples exceeding 1,000 to detect policy-relevant effect sizes {cite:p}`gertler2016impact`.

**Practical guidance**: For student projects conducting surveys:
- 200-400 cases often suffices for descriptive statistics and simple analysis
- 400+ cases enables more robust regression analysis
- Add more if analyzing multiple subgroups
- Always justify your sample size with reference to precision needs and practical constraints

### Bias and non-response

Even with perfect probability sampling, three sources of bias can undermine representativeness:

**Sampling frame bias**: When your list of the population doesn't match the actual population. Common examples:
- Phone directories miss people without landlines (increasingly everyone in many countries)
- Voter registration lists miss unregistered residents
- School enrollment lists miss out-of-school children
- Property registries miss informal settlements

**Selection bias**: When some population members are systematically harder to contact or sample. Mobile populations, wealthy households in gated communities, and people working multiple jobs all may be underrepresented even in theoretically random samples.

**Non-response bias**: When people who participate differ systematically from those who don't. This is particularly serious because it occurs after sampling. If your random sample of 1,000 yields only 400 responses, and responders differ systematically from non-responders (perhaps more educated people respond more readily, or people who benefited from a program are more willing to discuss it), your 400 responses may not represent your original population.

**Response rates**: Document who responded and who didn't. Response rates above 60% are generally good; below 40% raises serious concerns. More important than the rate itself is understanding whether non-response is random or systematic. Compare your achieved sample to known population characteristics (from census data, for example) to assess whether respondents differ from non-respondents.

**Addressing non-response**: Strategies include:
- Multiple contact attempts (people may be away initially)
- Flexible scheduling (evenings, weekends)
- Clear explanation of research purpose and value
- Guarantees of confidentiality
- Modest incentives where ethical
- Weighting responses if non-response follows known patterns

::::{admonition} International perspective: Sampling frames vary dramatically
:class: note

The availability and quality of sampling frames for probability sampling varies enormously across contexts:

In **high-income countries** with strong statistical infrastructure, researchers often access comprehensive population registers, detailed census data, electoral rolls, tax records, and administrative data that provide excellent sampling frames for many purposes.

In **middle-income countries**, census data may exist but be outdated, administrative systems may have substantial gaps, and comprehensive lists may exist only for formal sector workers or registered households, missing large informal populations.

In **low-income countries** and **fragile states**, recent census data may not exist, administrative systems may be paper-based with limited coverage, and reaching remote populations may face severe logistical challenges.

Even within countries, rural and urban areas, formal and informal sectors, and different population groups have vastly different data availability. This affects what sampling strategies are feasible, not just what's ideal.

Researchers must design sampling approaches that work in their specific context rather than applying textbook approaches developed in data-rich settings.
::::

## Non-probability sampling

When probability sampling proves impossible or inappropriate, researchers turn to non-probability sampling approaches. These methods don't give every population member a known chance of selection. This means statistical generalization to populations becomes invalid -- you cannot calculate confidence intervals or claim your sample represents the population in a statistical sense.

But statistical generalization is not the only valuable research goal. Exploratory research building understanding of new phenomena, qualitative research explaining processes and mechanisms, pilot studies testing instruments, and research with hard-to-reach populations often use non-probability sampling appropriately and productively. The key is being clear about what you can and cannot claim from such samples.

### Convenience sampling

The most straightforward non-probability approach selects cases based on ease of access.

**How it works**: Sample whoever or whatever is readily available. Survey students in your university. Interview farmers you can reach easily. Analyze documents you can access without special permissions.

**Example**: A researcher developing a survey instrument about climate change perceptions tests it with 50 university students before using it in a full study. Students are convenient, and the goal is testing the instrument, not representing any broader population.

**Example**: A pilot evaluation of agricultural training uses farmers who attend workshops at the district office. These farmers may differ from those who don't attend, but the pilot aims to test evaluation procedures, not estimate program impacts.

**When appropriate**:
- Pilot testing instruments or procedures
- Exploratory research generating hypotheses for later testing
- Demonstrating feasibility of methods
- Resource constraints make probability sampling impossible
- Research goal is understanding phenomena, not estimating population parameters

**Strengths**:
- Quick and inexpensive
- Feasible when other approaches aren't
- Useful for preliminary work
- Can still provide insights even if not representative

**Limitations**:
- Cannot generalize statistically
- Likely systematic biases (people easy to reach may differ from others)
- May miss entire groups
- Weak credibility for policy decisions unless clearly framed as exploratory

**Improving quality**: Even when using convenience sampling, you can increase credibility:
- Compare your sample's characteristics to known population data where possible (census statistics, administrative data)
- Acknowledge explicitly who is likely missing
- Be transparent about limitations
- Focus claims on exploring phenomena rather than estimating prevalence
- Use findings to generate hypotheses for more rigorous subsequent research

### Quota sampling

Quota sampling tries to improve on convenience sampling by ensuring different groups are represented in specified proportions.

**How it works**: Set target numbers (quotas) for different groups based on characteristics like gender, age, location, or occupation. Interviewers then recruit participants meeting these quotas. Unlike stratified random sampling, selection within quotas is non-random -- interviewers use whatever recruitment methods work until quotas are filled {cite:p}`matthews2010research`.

**Example**: A study of public opinion about education reform in Peru wants perspectives from urban and rural residents, men and women, and different age groups. Researchers set quotas:
- 100 urban women aged 18-35
- 100 urban women aged 36+
- 100 urban men aged 18-35
- 100 urban men aged 36+
- (Same four categories for rural, total n=800)

Interviewers recruit participants meeting these criteria until each quota is filled.

**Why use quota sampling**:
- Ensures important groups are represented
- More feasible than random sampling (no sampling frame needed)
- Faster than tracking down randomly selected specific individuals
- Less expensive than probability sampling
- Still captures diversity across key dimensions

**Critical limitation**: Despite ensuring group representation, quota sampling is NOT random within groups. The urban women aged 18-35 in your sample are those your interviewers could find and persuade to participate. They may differ systematically from other urban women in that age group. This means you cannot use statistical inference to generalize to populations.

**Common uses**: Market research, opinion polling (though polling for electoral prediction increasingly uses probability-based methods), exploratory policy research when quick feedback is needed.

**Strengths**:
- Ensures diversity across chosen dimensions
- More representative than simple convenience sampling
- Feasible without sampling frames
- Quicker and cheaper than probability sampling

**Limitations**:
- NOT probability sampling (despite superficial similarity to stratified sampling)
- Interviewer bias in selecting within quotas
- Cannot do statistical inference to populations
- May look more rigorous than it is, creating false confidence

### Snowball and chain-referral sampling

When studying populations that are hidden, dispersed, or lack sampling frames, snowball sampling offers a way to find cases by asking cases to refer others.

**How it works**: Start with a few members of the population you're trying to reach (called seeds). Ask them to identify or refer you to other potential participants. Those new participants refer others, and so on, like a snowball rolling downhill and gathering more snow {cite:p}`matthews2010research`.

**Example**: {cite:t}`koubi2016environmental` faced a challenge in their five-country study: how to sample migrants when no list of migrants exists? In each country, they used snowball sampling for the migrant sample:
1. Identified initial migrants through local contacts, community organizations, and referrals
2. Asked these migrants to refer other migrants they knew
3. Continued until reaching target sample sizes
4. Used quota controls to ensure diversity (by demographic characteristics, origin areas)

Simultaneously, they could use random sampling for non-migrants because household sampling frames existed.

**When appropriate**:
- **Hidden populations**: Undocumented immigrants, people engaged in stigmatized behaviors, informal sector workers, members of persecuted groups
- **Dispersed networks**: Diaspora communities, professional networks spanning countries, members of social movements
- **Lack of sampling frames**: Any population for which no comprehensive list exists and creating one is infeasible

**Advantages**:
- Accesses otherwise unreachable populations
- Builds trust through referrals (people more willing to participate when contacted through someone they know)
- Cost-effective for hard-to-find populations

**Disadvantages**:
- Highly non-random (depends on network structure)
- Overrepresents well-connected members
- May miss isolated individuals or separate network clusters
- Can amplify characteristics of initial seeds throughout sample
- No basis for statistical generalization

**Improving quality**: Researchers have developed refinements:
- **Multiple seeds**: Start from diverse initial contacts to reduce bias from any single seed
- **Multiple referral chains**: Don't rely on just one chain of referrals
- **Quota controls**: Set targets for different subgroups to ensure diversity
- **Respondent-driven sampling**: More structured variant that weights cases by network size and tracks recruitment chains to adjust for network bias
- **Document selection**: Record who referred whom to understand network structure and potential biases

Snowball sampling serves best when combined with transparency: clearly explain that your sample represents accessible members of a network, not a representative sample of the population. Claims should focus on exploring phenomena, identifying patterns to investigate further, or generating hypotheses -- not estimating population parameters.

::::{admonition} Common pitfall: Confusing snowball sampling with random sampling
:class: warning

Students sometimes report using "random snowball sampling" or claim snowball samples are representative. This misunderstands both methods. Snowball sampling is fundamentally non-random -- each referral depends on who knows whom, creating systematic network-based selection. It can never produce statistical representativeness.

This doesn't make snowball sampling bad -- it's an appropriate and valuable method for specific situations. But it requires different claims. Say "we used snowball sampling to identify migrants in the capital city" not "we randomly sampled migrants." Say "these findings suggest patterns worth investigating further" not "these findings represent all migrants."
::::

## Purposive sampling

All the non-probability approaches discussed so far -- convenience, quota, snowball -- try to approximate representative samples despite lacking random selection. Purposive sampling takes a fundamentally different approach: it deliberately seeks non-representative cases selected for their information richness or ability to illuminate the research question {cite:p}`matthews2010research`.

The logic is entirely different from probability sampling. Instead of asking "Does my sample statistically represent my population?", purposive sampling asks "Do my selected cases provide the information I need to address my research question?" Instead of seeking typicality, purposive sampling often seeks extreme cases, critical cases, or maximum variation. Instead of aiming for statistical generalization, purposive sampling aims for analytical generalization -- developing theoretical insights that apply beyond the specific cases studied.

Purposive sampling is the primary sampling approach for qualitative research, case study research, and theory development. Understanding its logic and variants helps you design qualitative components of mixed methods studies and understand when different sampling logics serve different research goals.

### Key purposive sampling strategies

Different types of purposive sampling serve different analytical purposes. {cite:t}`ritchie2003qualitative` identify several key variants:

**Homogeneous sampling**: Deliberately select cases that are similar on key characteristics. This reduces variation so you can study a particular subgroup in depth without confounding differences.

**Example**: To understand how successful community health programs operate, select only communities where programs demonstrably worked well. Studying only successful cases lets you identify commonalities across success cases without variation from failures confusing the picture. (In a subsequent study, you might then study only failures to understand barriers.)

**Example**: To understand rural women's experiences with agricultural extension services in Nicaragua, sample only rural women farmers, excluding men and urban farmers. This homogeneity helps focus on within-group variation rather than obvious between-group differences.

**When useful**: Exploring phenomena in a specific subgroup, understanding best practices, developing detailed understanding of particular types of cases.

**Heterogeneous or maximum variation sampling**: Deliberately select cases that differ as much as possible on characteristics of interest. The goal is capturing diversity and identifying themes that emerge despite variation.

**Example**: Studying climate adaptation strategies across Kenyan communities, select communities that differ on rainfall patterns (arid, semi-arid, high rainfall), livelihood systems (pastoral, agricultural, mixed), market access (remote, near roads, peri-urban), and governance quality (strong local leadership, weak leadership). Patterns that hold across this diverse set of communities likely represent robust insights.

**When useful**: Exploratory research where you don't know in advance what matters, identifying core elements despite variation, ensuring findings aren't specific to one type of case.

**Stratified purposive sampling**: The most common purposive approach for student projects. Create a matrix crossing important characteristics, then purposively select cases from each cell.

**Example**: Studying school feeding programs, create a 2×2 matrix:
- Rural/Urban × High-performing schools/Low-performing schools
- Select 2 schools in each of the four cells (8 schools total)
- This ensures variation on two dimensions you theorize might matter

This resembles stratified random sampling but selection within strata is purposive (choosing information-rich schools) rather than random {cite:p}`matthews2010research`.

**When useful**: Most student research projects; ensuring variation on theoretically important dimensions; managing complexity by limiting dimensions while ensuring variation on key ones.

**Extreme or deviant case sampling**: Select unusual, outlier cases that deviate from the norm.

**Example**: Most districts implementing a decentralization policy show modest improvements in service delivery. One district shows dramatic improvement while another shows serious deterioration. Study these extreme cases to understand what conditions enable success or cause failure.

**When useful**: Testing whether theories apply to extreme situations, identifying boundary conditions, understanding what's possible (best-case) or what can go wrong (worst-case).

**Intensity sampling**: Select cases that manifest the phenomenon of interest intensely but not extremely.

**Example**: To understand community mobilization, select communities that are very active (intense) but not so exceptional that their lessons don't apply elsewhere. Extremely high-performing communities might have unique characteristics (charismatic leaders, unusual resources) while intensely active but not extreme communities might offer more transferable insights.

**Typical case sampling**: Select normal, average, ordinary cases to understand common experiences.

**Example**: To understand how a national program operates in practice, select regions with average demographics, average resources, and average implementation quality -- not the best or worst sites but typical ones.

**When useful**: Illustrating common patterns, developing understanding of normal operations, identifying what typical experiences are like.

**Critical case sampling**: Select cases where "if it's true here, it's true everywhere" or "if it's not true here, it's not true anywhere."

**Example**: Testing whether a intensive literacy intervention can improve reading outcomes, implement it first in well-resourced schools with trained teachers and supportive administrations. If the intervention fails in these favorable conditions (a critical case), it will likely fail in more challenging contexts. If it succeeds in favorable conditions, the next question becomes whether it works in more typical conditions.

**Example**: If a transparency reform fails to reduce corruption in a country with free press, active civil society, and functioning courts (favorable conditions for transparency), it likely won't work in more restrictive environments.

**When useful**: Making arguments about feasibility, testing theories in most-likely or least-likely cases, allocating limited evaluation resources strategically {cite:p}`yin2003case`.

### Theoretical sampling in grounded theory

Theoretical sampling deserves special mention as it represents a fundamentally different temporal logic from other sampling approaches {cite:p}`glaser1967discovery`.

**How it works**: In most research, you select your sample before data collection. In theoretical sampling, sample selection, data collection, and analysis happen concurrently and iteratively. You:
1. Start with initial cases chosen for relevance to your research topic
2. Collect and analyze data from these cases
3. Identify emerging themes, concepts, or theoretical ideas
4. Select next cases specifically to explore, elaborate, or test these emerging ideas
5. Continue this cycle until reaching **data saturation** -- the point where new cases yield no new insights

**Example**: A researcher studying community responses to natural disasters might:
1. Begin with a community that experienced flooding, conducting interviews and identifying the theme "pre-existing social networks crucial for recovery"
2. Next select a community with strong social networks and one with weak networks to explore this theme
3. Through analysis, notice "trust in local leaders" emerging as important
4. Select cases varying in leadership trust to understand this dimension
5. Continue until new cases confirm patterns but reveal no new themes

**Negative case analysis**: A critical element of theoretical sampling involves deliberately seeking cases that might contradict emerging theory -- cases where your developing explanation shouldn't work. If you find negative cases, either your theory needs revision or you need to understand boundary conditions (when does it apply?).

**When appropriate**: True theoretical sampling is demanding and requires experience. It's most appropriate for:
- Doctoral research developing new theory
- Experienced researchers with strong supervision
- Studies where theory development is the primary goal
- Research questions where existing theory is inadequate

For student projects, modified versions are more realistic: identify likely important dimensions in advance (informed by literature and theory), create a sampling matrix, but remain open to adjusting case selection if early data reveals your initial dimensions missed something crucial.

### How many cases?

Unlike probability sampling where sample size calculations can determine needed numbers, purposive sampling involves judgment about sufficiency. {cite:t}`matthews2010research` provide practical guidance:

**For individual interviews**:
- Student projects: 10-20 interviews often sufficient
- Master's thesis: 20-30 interviews
- Doctoral research: 30-50+ interviews
- Depends heavily on: homogeneity vs. heterogeneity of participants, depth of interviews, number of comparison groups

**For focus groups**:
- Student projects: 3-6 groups
- Larger studies: 8-12+ groups
- Each group typically 6-10 participants

**Key considerations**:
- **Depth vs. breadth**: Fewer cases with deeper investigation or more cases with less depth per case?
- **Number of dimensions**: Sampling across multiple dimensions (gender × location × age) requires more cases than single dimension
- **Saturation**: Have you reached the point where new cases repeat patterns without adding new insights?
- **Practical constraints**: Time, access, resources always constrain possibilities

### Creating a sampling matrix

A practical tool for purposive sampling is creating an explicit sampling matrix showing how cases vary on theoretically important dimensions.

**Example**: Studying farmer adoption of climate-smart agriculture in Uganda, you theorize that farm size and access to extension services matter. Create a 2×2 matrix:

|                          | Small farms (<2 hectares) | Large farms (>5 hectares) |
|--------------------------|---------------------------|---------------------------|
| **High extension access** | 3 farmers                 | 3 farmers                 |
| **Low extension access**  | 3 farmers                 | 3 farmers                 |

This matrix ensures variation on both dimensions with 12 total farmers. You might add a third dimension (gender: male/female heads of household) creating a 2×2×2 matrix requiring 24 farmers (3 per cell).

**Guidance**: For student projects, keep matrices simple:
- 2-3 dimensions maximum (more becomes unmanageable)
- 2-3 values per dimension (don't over-categorize)
- 2-4 cases per cell (depending on total feasible sample)
- Result: typically 8-24 total cases for interview studies

### Quality in purposive sampling

Because purposive sampling deliberately avoids statistical representativeness, quality criteria differ from probability sampling:

**Theoretical justification**: Clear logic linking your sampling strategy to your research question. Why are these the right cases to answer your question?

**Sufficient variation**: Have you included enough variation on dimensions that matter? If you theorize that program success depends on local leadership and resource availability, have you sampled cases varying on these dimensions?

**Saturation evidence**: For exploratory research, can you demonstrate that additional cases would likely add little new information?

**Transparent documentation**: Detailed description of:
- Selection criteria and rationale
- How you identified potential cases
- Why you selected these specific cases from potential cases
- How achieved sample compares to intended sample (who did you want but couldn't access?)

**Appropriate claims**: Conclusions that acknowledge the sampling approach. "These findings suggest..." rather than "This represents all...". "Across diverse cases, we observed..." rather than "The percentage of programs that...".

::::{admonition} Try it yourself: Creating a sampling matrix
:class: tip

Think of a policy issue you might research (education quality, health service delivery, agricultural productivity, urban planning, etc.).

1. Identify your research question
2. Identify 2-3 dimensions you theorize might matter (urban/rural? program participation? leadership quality? resource levels?)
3. Create a matrix crossing these dimensions
4. Identify how many cases you could realistically study in each cell
5. Consider: Would this sampling provide the variation you need? What would you learn? What couldn't you claim?

This exercise reveals how sampling decisions flow from theoretical thinking about what matters.
::::

## Matching sampling to design

Research design and sampling strategy must align. Different designs call for different sampling approaches, and the same sampling approach can serve different designs. Understanding these connections helps you choose sampling strategies that support your research goals.

### Sampling in experimental designs

Experimental designs involve two distinct sampling questions: sampling from populations and assigning cases to experimental conditions.

**Sampling from populations**: Experiments don't necessarily require random samples from populations. Many experiments use convenience samples (university students, program volunteers, accessible communities). What matters for the experiment is random assignment to conditions, not representativeness of the sample.

**Random assignment to treatment and control**: This is crucial. Random assignment ensures that treatment and control groups are equivalent on average, enabling causal inference. Even if your sample is non-representative, random assignment supports causal claims about the effect of the treatment for the people in your study.

**Example**: A randomized controlled trial tests whether providing farmers with weather information improves agricultural outcomes. The study works with 60 villages accessible to implementing organizations (a convenience sample, not random from all villages). Within these 60 villages, researchers randomly assign 30 to receive weather information (treatment) and 30 to continue current practices (control). Random assignment enables causal inference about weather information effects, even though the 60 villages aren't a random sample of all villages.

**When broader representativeness matters**: If you want to generalize beyond your study sample, you need both random sampling from the population and random assignment to conditions. This is ideal but often infeasible. More commonly, researchers conduct experiments with accessible samples, establish causal effects clearly, then theorize about and test whether effects apply more broadly.

**Implications**: For experimental and quasi-experimental designs:
- Random assignment to conditions is essential for causal claims
- Random sampling from populations is desirable but often not feasible
- Be clear about what you can claim: effects for participants vs. effects for broader populations
- Consider heterogeneity -- does the treatment work differently for different subgroups?

### Sampling in cross-sectional designs

Cross-sectional survey research typically aims to describe populations or relationships between variables at one time point. This calls for probability sampling when possible.

**Ideal approach**: Stratified random sampling ensures representation while enabling subgroup analysis. Cluster sampling makes large-scale surveys feasible.

**Student adaptations**: When probability sampling isn't feasible:
- Use quota sampling to ensure group representation
- Use convenience sampling but compare sample to known population characteristics
- Be transparent about limitations
- Focus on exploring relationships rather than estimating population parameters precisely

**Example**: A student studying youth perspectives on employment policies in Kampala, Uganda cannot afford random sampling across the city. Instead:
- Use quota sampling: 50 employed youth, 50 unemployed youth, ensuring gender balance and covering multiple neighborhoods
- Compare sample demographics (age, education) to census data for Kampala youth
- Frame findings as "among youth in this study" not "among all Kampala youth"
- Emphasize insights about how youth reason about employment issues (analytical) rather than precise estimates of opinion percentages (statistical)

### Sampling in longitudinal designs

Longitudinal designs track the same cases over time. Initial sampling can use probability or purposive approaches depending on research goals. The distinctive challenge is attrition -- cases dropping out over time.

**Sampling considerations**:
- **Initial sample**: Must be large enough to accommodate expected attrition and still yield adequate final sample
- **Attrition tracking**: Document who drops out and why
- **Attrition analysis**: Compare characteristics of those who remain vs. those who leave
- **Analytic approaches**: Use statistical methods that handle missing data or weight to correct for differential attrition

**Example**: A study following youth from secondary school into employment initially samples 500 youth using stratified random sampling. After three years, 350 remain in the study (70% retention). Analysis reveals that youth from wealthier households are more likely to drop out (they move for university). Statistical analysis weights remaining cases to correct for this systematic attrition.

### Sampling in case study designs

Case study research uses purposive sampling at two levels: selecting cases and selecting data sources within cases.

**Case selection**: Follow the critical case, typical case, extreme case, or revelatory case logic discussed in Section 6.4. Your choice depends on analytical purpose {cite:p}`yin2003case`.

**Within-case sampling**: Once you've selected your case (community, organization, program, policy), you still must sample within it:
- Which documents to analyze from thousands available?
- Which staff members to interview from dozens working in an organization?
- Which households to survey in a community?
- Which events or time periods to observe?

These within-case sampling decisions can use probability approaches (random sample of documents, households) or purposive approaches (interview staff with different roles, observe critical events). The choice depends on your within-case research questions.

**Example**: {cite:t}`suckall2017reduced` conducted case study research in rural Malawi. Case selection was purposive (selecting two rural villages and one urban area based on migration patterns and accessibility). Within cases, they combined probability sampling (random sampling of rural households for surveys) with purposive sampling (selecting focus group participants to ensure representation of those aspiring to migrate vs. not aspiring to migrate).

### Sampling in comparative designs

Comparative research involves purposive selection of comparison cases (countries, regions, organizations) and sampling within each comparison case.

**Between-case sampling**: Selection of which cases to compare is purposive based on analytical goals:
- Most similar cases (holding many factors constant to isolate differences)
- Most different cases (maximum variation to identify robust patterns)
- Theoretical sampling (cases representing different theoretical conditions)

**Within-case sampling**: Each case may use probability sampling to ensure representativeness within that case, enabling valid comparison.

**Example**: {cite:t}`koubi2016environmental` compared five countries: Vietnam, Cambodia, Uganda, Nicaragua, Peru. Country selection was purposive (countries with environmental pressures and migration, accessible to researchers, representing different regions). Within each country, sampling aimed for representativeness: random sampling for non-migrants, snowball sampling for migrants (adapting to data constraints).

**Challenge**: Ensuring comparability. Are you measuring the same constructs the same way across cases? Translation, cultural adaptation, and conceptual equivalence all require attention.

### Sampling in ethnographic research

Ethnographic research involves purposive selection of research sites followed by emergent sampling of people, events, and activities to observe and engage with.

**Site selection**: Purposive based on research questions. Choose settings where the phenomena you want to understand occur. Accessibility and ability to negotiate entry matter practically.

**Within-site sampling**: Theoretical sampling logic often applies. Initially observe broadly, then focus observation on emerging themes. Select key informants based on developing understanding of who knows what. This emergent sampling is appropriate for ethnography's iterative, prolonged engagement {cite:p}`matthews2010research`.

**Student adaptations**: Full ethnography requires months to years in field. Student projects can use ethnographic elements (participant observation, field notes) over weeks in more accessible settings (organizations, local communities, familiar institutions).

### Summary table: Matching sampling to design

| Research Design | Typical Sampling Approach | Student Adaptation |
|----------------|---------------------------|-------------------|
| Experimental / RCT | Random assignment to treatment/control (ideally from probability sample of population, often from convenience sample) | Same principle, smaller scale; random assignment crucial |
| Cross-sectional survey | Stratified random or cluster sampling | Quota sampling or structured convenience sampling with population comparison |
| Longitudinal / Panel | Probability sampling with attrition tracking and correction | Same principles; carefully document who drops out |
| Case study | Purposive case selection (critical, typical, extreme, revelatory); probability or purposive within-case | Same; emphasize clear justification for case selection |
| Comparative | Purposive case selection; probability within cases | Same; ensure measurement comparability across cases |
| Ethnographic | Purposive site selection; theoretical sampling within | Shorter duration, more accessible sites, focused questions |
| Grounded theory | Theoretical sampling (concurrent with analysis) | Requires strong supervision; consider modified versions |

## Practical sampling issues

Even well-designed sampling strategies face practical challenges in implementation. Understanding common obstacles and strategies to address them helps you anticipate problems and design more realistic research.

### Access and gatekeepers

To sample from many populations, you need permission from gatekeepers -- people who control access to the cases you want to study.

**Common gatekeepers in policy research**:
- School principals and district education officials (for school-based research)
- Hospital administrators and health ministry officials (for health facility research)
- Company managers (for workplace research)
- Community leaders (for community-based research)
- Government officials (for administrative data or access to program participants)

**Why gatekeepers matter**: Even if you have a perfect sampling frame and sampling strategy, gatekeepers can:
- Deny permission entirely
- Grant permission with conditions that constrain your research
- Delay approvals beyond your timeline
- Selectively grant access (to some schools but not others, some records but not all)
- Influence how participants respond (if they make participation feel mandatory or risky)

**Strategies for negotiating access** {cite:p}`matthews2010research`:

**Emphasize benefits**: What will the organization or community gain? Useful findings for improving programs? Student training? Contribution to knowledge about important issues? Be honest -- don't overpromise benefits you can't deliver.

**Demonstrate ethics approval**: Show that an ethical review board has approved your research. This signals credibility and protects gatekeepers (they can say "an ethics committee reviewed this").

**Minimize disruption**: Design data collection to impose minimum burden. Brief interviews during slow periods. Efficient surveys. Flexible scheduling. The easier you make participation, the more likely gatekeepers approve.

**Formal processes**: Understand what gatekeepers need. Official letters on university letterhead? Meetings with multiple stakeholders? Written proposals? Lead time? Follow proper channels rather than trying shortcuts.

**Build relationships**: Start early. Meet in person when possible. Listen to concerns and adapt where you can without compromising core research goals. Gatekeepers who understand and trust you are more likely to help.

**Be prepared for rejection**: Always have backup options. If school district A denies access, can you approach district B? If organization X refuses, is organization Y similar enough? Flexibility in implementation while maintaining sampling logic matters.

**Recognize power dynamics**: Gatekeepers have legitimate interests. Their concern about how research might portray them, disrupt operations, or burden staff is reasonable. Negotiating access is about finding arrangements that serve both research quality and institutional interests.

### Response rates and non-response

After sampling cases, you face the challenge of persuading them to participate. Non-response threatens representativeness even when initial sampling was random.

**Types of non-response**:
- **Non-contact**: Cannot reach selected cases (moved, wrong contact information, never home)
- **Refusal**: Selected cases decline to participate
- **Unable to participate**: Selected cases are incapacitated, don't speak research language, or face other participation barriers
- **Partial response**: Complete some but not all components (answer some survey questions but not others, participate in first interview but not follow-up)

**Strategies to minimize non-response**:

**Clear, compelling invitations**: Explain research purpose and value clearly. Why does this matter? How will findings be used? What happens to their information? Generic requests get lower response than personalized, meaningful invitations.

**Flexibility**: Accommodate participants' schedules and preferences. Evening or weekend data collection. Location choices. Multiple contact methods (phone, text, in-person). The more you adapt to participants, the higher your response rate.

**Multiple contact attempts**: Don't give up after one non-response. People may be traveling, busy, or initially wary. Three to five contact attempts are standard. But avoid harassment -- there's a line between persistence and pestering.

**Trusted intermediaries**: Contact through people participants trust (community organizations, local leaders, professional associations) when appropriate. Introductions build confidence.

**Incentives**: Small compensation for time can increase response rates. But navigate ethics carefully:
- Must not be coercive (too large an incentive for vulnerable populations may feel like they cannot refuse)
- Must be culturally appropriate
- Should compensate for time/inconvenience, not be payment for data
- Common approaches: mobile phone credit, transportation reimbursement, modest cash

**Following up**: Contact non-responders to understand why. Are there systematic patterns? Time constraints? Distrust? Language barriers? Understanding non-response helps you assess potential bias and sometimes reveals fixable problems.

### Non-response bias

Even with good response rates, assess whether responders differ from non-responders.

**Comparison strategies**:
- Compare your sample to census or administrative data on known population characteristics (age, gender, location, education)
- If you have sampling frame data (characteristics of everyone sampled), compare responders to non-responders
- Interview small sample of non-responders to understand differences
- Look for patterns: Do refusals cluster in certain subgroups?

**Addressing non-response bias**:
- **Weighting**: If non-response follows known patterns (fewer men respond, for example), weight responses to match population proportions
- **Sensitivity analysis**: Analyze results under different assumptions about non-responders (best-case: they're like responders; worst-case: they're systematically different)
- **Transparency**: Report non-response rates and patterns; discuss potential bias; acknowledge limitations

### Sample size justification

Reviewers, supervisors, and ethics committees will ask: Why this sample size? Your justification depends on sampling approach.

**For probability sampling (quantitative research)**:
- **Statistical power calculations**: For experiments and hypothesis testing, calculate minimum sample needed to detect expected effect sizes with acceptable power (typically 80%) and significance (typically 5%)
- **Precision requirements**: For descriptive research, specify desired precision (e.g., estimate within ±3 percentage points) and calculate needed sample
- **Subgroup analysis**: Add cases to ensure adequate numbers in subgroups
- **Expected response rates**: Inflate initial sample to accommodate non-response
- **Resources**: Acknowledge when statistical ideal exceeds resources; explain compromise

**For purposive sampling (qualitative research)**:
- **Saturation argument**: Justify that sampling plan includes enough variation to reach saturation
- **Precedent**: Cite similar studies with similar sample sizes
- **Depth vs. breadth**: Explain how many cases balances deep understanding with variation
- **Comparison requirements**: Justify cases per comparison group
- **Practical constraints**: Acknowledge limits while arguing adequacy for research goals

**Example justifications**:

*Quantitative*: "Power analysis indicates that 800 households (400 treatment, 400 control) provides 80% power to detect a 5 percentage point difference in school enrollment at 5% significance level, assuming baseline enrollment of 65% and accounting for 20% attrition over two years."

*Qualitative*: "We will conduct 24 semi-structured interviews (12 program participants, 12 non-participants) stratified by gender and rural/urban location (6 cases per cell). Similar studies of program experiences have found saturation with 20-30 interviews when using maximum variation sampling {cite:p}`ritchie2003qualitative`. This sample enables comparison across theoretically relevant dimensions while maintaining depth of engagement."

### Sampling beyond people

Not all sampling involves selecting people. Policy research also samples documents, time periods, events, locations, and observations.

**Document sampling**: When analyzing documents (policies, news articles, reports, social media posts), you often face thousands of potential items. Sampling strategies:
- **Probability**: Random sample or systematic sample (every nth item) when comprehensive list exists
- **Purposive**: Select key documents (landmark policies, peak periods, representative outlets)
- **Stratified**: Sample across time periods, sources, or document types
- **Saturation**: For qualitative analysis, sample until themes saturate

**Temporal sampling**: When can you observe the phenomenon you're studying?
- **Continuous**: Observe continuously (rarely feasible for long periods)
- **Systematic time sampling**: Observe at regular intervals (every Tuesday, first week of each month)
- **Event sampling**: Observe when specific events occur (crisis responses, policy debates, implementation activities)
- **Critical periods**: Sample times when phenomenon is likely most visible

**Spatial sampling**: Where to observe or collect data?
- **Probability**: Random selection of locations from comprehensive list
- **Purposive**: Select information-rich or theoretically relevant locations
- **Systematic**: Sample geographic grid points or fixed distances
- **Stratified**: Sample across geographic regions or location types

**Example**: Observational research on classroom teaching cannot observe all teachers all day. Instead:
- Purposively select 10 schools (stratified by urban/rural, performance levels)
- Randomly select 3 teachers per school (30 teachers)
- Observe each teacher 6 times across the school year (temporal sampling)
- Each observation covers one complete lesson (event sampling)

Same sampling logic applies whether sampling people, documents, times, or places: be clear about population, transparent about selection process, appropriate about claims.

::::{admonition} International perspective: Practical challenges vary across contexts
:class: note

Practical sampling challenges differ substantially across settings:

**In rural or remote areas**:
- Dispersed populations increase travel costs and time
- Seasonal access (roads impassable in rainy season)
- Limited communication infrastructure (may need in-person contact)
- Sampling frames may be outdated or inaccurate
→ Implications: Cluster sampling more practical; longer field periods; coordination with local partners essential

**In urban informal settlements**:
- Lack of official addresses or maps
- Rapid population turnover
- Security concerns for researchers
- Suspicion of outsiders (especially if authorities survey informally)
→ Implications: Community mapping; trusted intermediaries; snowball sampling; careful attention to safety

**In conflict or post-conflict settings**:
- Population displacement and mobility
- Security risks limiting access
- Distrust of researchers (associations with authorities or combatants)
- Ethical concerns about re-traumatization
→ Implications: Flexibility in sampling; strong local partnerships; extra ethical precautions; acceptance that some populations unreachable

**In high-income, urban settings**:
- Non-response from busy, privacy-conscious populations
- Gated communities and security systems limiting access
- Saturation with survey requests (respondent fatigue)
→ Implications: Emphasis on convenience and incentives; online options; official endorsements

Understanding context-specific challenges helps you design realistic sampling strategies rather than textbook-ideal but infeasible ones.
::::

## Reporting sampling

How you report sampling profoundly affects credibility. Transparent, detailed reporting enables readers to assess the quality of your sampling and appropriateness of your claims. Vague or incomplete reporting raises suspicions and undermines confidence in findings.

### Essential elements for research reports

Every research report should clearly address these sampling dimensions:

**1. Population definition**

Precisely define the population your research addresses:
- **Who or what**: Individuals? Households? Organizations? Documents? Which specific group?
- **Geographic scope**: City? District? Country? Region?
- **Temporal scope**: Current status? Specific time period?
- **Inclusion and exclusion criteria**: What makes someone/something part of your population? What explicitly excludes them?

**Weak example**: "We studied farmers in Uganda."

**Strong example**: "We defined our population as household heads engaged in crop cultivation on farms of less than 5 hectares in Kasese District, Uganda, as of March 2024. We excluded households practicing only livestock farming and those leasing land they did not operate themselves."

**2. Sampling approach and rationale**

Clearly name your sampling approach and explain why it's appropriate:
- **What approach**: Simple random? Stratified? Cluster? Quota? Snowball? Purposive?
- **Why this approach**: How does it align with your research question and design?
- **What alternatives did you consider**: Why didn't they work?

**Example**: "We used two-stage cluster sampling. First, we randomly selected 20 of 85 villages in the district (clusters), with selection probability proportional to village size. Second, within each selected village, we randomly sampled 30 households from village household lists. We chose cluster sampling because no district-wide household sampling frame existed, and cluster sampling reduced costs for our geographically dispersed population while maintaining probability sampling within selected villages."

**3. Selection process details**

Describe exactly how you implemented sampling:
- **Sampling frame**: What list did you sample from? How recent? How complete? What was missing?
- **Selection mechanism**: Random number generator? Physical lottery? Systematic selection? Referrals? What specific procedures?
- **Stratification**: What variables? How defined? How many strata?
- **Stages**: For multi-stage sampling, detail each stage
- **Dates**: When did sampling and data collection occur?

**Example**: "The village household lists were compiled by local council chairpersons in February 2024 and contained 2,450 households across the 20 selected villages (ranging from 45 to 198 households per village). These lists likely undercount newly arrived households and may miss households whose members were all temporarily absent during enumeration. Within each village, we numbered households 1 to N and used R software's random number generator to select 30 households. If selected households had moved or could not be located, we randomly selected replacement households."

**4. Achieved sample characteristics**

Report who actually participated, not just who you selected:
- **Final sample size**: How many cases completed data collection?
- **Response rate**: What proportion of selected cases participated?
- **Sample characteristics**: Demographics or key characteristics of achieved sample
- **Comparison to population**: How does achieved sample compare to known population characteristics?

**Example**: "Of 600 households selected (20 villages × 30 households), we completed surveys with 487 households (81% response rate). Non-response was due to: household members all absent during three visits (45 cases), household moved since enumeration (32 cases), and refusal (36 cases). Our achieved sample was 53% female household heads (vs. 48% in 2020 district census), mean household size 5.2 (vs. 5.4 in census), and 68% engaged in coffee farming as primary crop (vs. 71% district-wide in agricultural census)."

**5. Limitations and biases**

Honestly discuss sampling limitations:
- **Coverage limitations**: Who's missing from your sampling frame?
- **Non-response bias**: Do non-responders differ systematically?
- **Selection bias**: Did your process systematically favor or exclude certain cases?
- **Practical constraints**: What did you want to do but couldn't?

**Example**: "Our sampling has three main limitations. First, village household lists likely miss mobile populations and recently arrived households. Second, our requirement for interview in English or Luganda excluded non-Luganda-speaking households (approximately 15% of district population based on census language data). Third, non-response was higher in peri-urban villages nearest the district capital (65% response rate vs. 85% in more remote villages), possibly reflecting busier household schedules or greater survey fatigue in areas more accessible to researchers."

**6. Implications for analysis and claims**

Explicitly connect sampling to what you can and cannot claim:
- **Generalization scope**: To whom or what do findings apply?
- **Statistical inference**: Can you do it? With what qualifications?
- **Analytical generalization**: What theoretical or practical insights extend beyond your sample?
- **Cautions**: What should readers not conclude from your research?

**Example**: "Given our probability sampling within Kasese District, our findings support statistical generalization to rural households in this district with the caveats noted regarding non-Luganda speakers and recent arrivals. Generalization to other districts should be treated as tentative analytical generalization, requiring attention to contextual differences in crop types, market access, and climate patterns. Our findings about mechanisms linking climate information to farmer decision-making may inform theory applicable beyond Kasese, but quantitative estimates of effect sizes should not be assumed to transfer to other contexts."

### Examples of good versus poor reporting

**Poor sampling description** (too common in student work):

> "We used random sampling to select participants. We surveyed 200 farmers about their experiences with the agricultural extension program."

**Problems**: What population? How defined? What sampling frame? How was "random sampling" implemented? Where and when? What response rate? What can be claimed?

**Good sampling description**:

> "We defined our population as farmers participating in the Smallholder Irrigation Program in Machakos County, Kenya, during 2023-2024 (N=2,847 registered participants according to program records). We used stratified random sampling with two strata: participants who had received training (n=1,623) and those enrolled but not yet trained (n=1,224). We randomly selected 150 farmers from each stratum using a random number generator applied to program registration lists. We contacted selected farmers between March and May 2024, achieving completed surveys with 124 trained farmers (83% response rate) and 118 not-yet-trained farmers (79% response rate). Non-response was primarily due to farmers being unreachable during three contact attempts (seasonal migration for work) and incorrect phone numbers in program records. Our achieved sample had similar gender distribution (36% women) to the program population (34% women), slightly higher education levels (58% completed primary vs. 51% program-wide), and similar average farm sizes (2.1 hectares vs. 2.0 hectares program-wide). Given this sampling approach, our findings support statistical inference to program participants in Machakos County in 2023-2024, with minor overrepresentation of more educated farmers. Generalization to non-participants or to other counties requires careful attention to contextual differences."

**Why this is better**: Readers can assess whether the sampling supports the study's claims, understand limitations, and judge applicability to their own contexts.

### Reporting purposive sampling

Purposive sampling reporting emphasizes logic and transparency rather than statistical representativeness:

**Essential elements**:
- **Selection criteria**: What characteristics defined information-rich cases?
- **Selection process**: How did you identify and select cases meeting criteria?
- **Variation**: What dimensions vary across your sample? What's held constant?
- **Saturation**: For exploratory research, evidence that sampling was sufficient?
- **Limitations**: Who or what is not represented?

**Example of good purposive sampling reporting**:

> "We used maximum variation sampling to select six community health programs for in-depth case studies. We created a sampling matrix crossing two dimensions: program setting (urban/rural) and program performance based on 2023 ministry evaluations (high-performing/average-performing/struggling). We selected one program in each of the six cells from a list of 47 programs nationwide that met basic criteria (operating for at least three years, serving populations over 5,000, willing to participate). Within each cell, we chose programs recommended by ministry officials as information-rich cases and accessible for research.
>
> This sampling ensures variation on dimensions our theoretical framework identifies as potentially important (urban-rural differences in social structures and health needs; performance variation to understand success factors and barriers). It does not ensure statistical representativeness -- we deliberately excluded newly established programs and very small programs. Our findings support analytical generalization about mechanisms and processes across diverse program contexts, but quantitative estimates (e.g., percentage of health workers who report specific challenges) should not be treated as population estimates."

### Transparency builds credibility

Students sometimes worry that acknowledging sampling limitations will undermine their work. The opposite is true. Readers expect sampling to be imperfect -- social research always involves compromises. Transparent reporting about limitations builds credibility by demonstrating:
- You understand research design principles
- You made thoughtful decisions balancing ideals with constraints
- You know what your evidence can and cannot support
- You're not overstating claims

Vague sampling descriptions or silence about obvious limitations makes readers suspicious: What are they hiding? Do they not understand sampling? Are they naïve about their claims? Did they just sample whoever was easiest and call it "random"?

Detailed, honest reporting positions you as a thoughtful researcher making the best decisions possible given real-world constraints. This enhances rather than undermines confidence in your findings.

### Summary: From sampling decisions to credible claims

Sampling decisions ripple through your entire research project. They determine:
- What data you can collect
- What analysis is appropriate
- What claims you can make
- How confident others can be in your findings
- Whether your research provides actionable evidence for policy

Good sampling is not about achieving perfection -- resource constraints, access limitations, and the complexities of social research make perfect sampling impossible. Good sampling is about:

**Strategic choices**: Matching sampling approach to research questions and design

**Realistic implementation**: Designing sampling you can actually execute given constraints

**Honest documentation**: Transparently reporting what you did and why

**Appropriate claims**: Connecting sampling limitations to proper scope of conclusions

The goal is producing credible, useful evidence despite inherent imperfections. When you're transparent about sampling decisions and their implications, readers can assess whether your evidence supports your claims and whether your findings apply to their contexts. This transparency is what transforms necessarily imperfect sampling into trustworthy research.

:::{figure} /_static/figures/A.04.06.2.png
---
align: center
---
:::

:::{admonition} Your feedback is welcome!
:class: seealso no-audio
If you have criticism or advice after reading this section, please [share them with us](https://maastrichteducation.qualtrics.com/jfe/form/SV_1F97hKQXH0hamua?loc=Section%20A.04.06). All feedback is collected anonymously and is shared with the authors confidentially.
:::
