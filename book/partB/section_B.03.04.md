# Data quality, sampling, and biases

Data often appears objective -- numbers in spreadsheets, percentages in reports, statistics in policy briefs. But every dataset emerges from human choices about who to include, what to measure, and how to record responses. Before trusting data to inform policy decisions, we must ask critical questions: Where did this come from? Who is missing? How accurate are the values?

This section establishes a framework for evaluating data quality through three critical questions:

1. **Sampling**: How were subjects selected?
2. **Completeness**: Who or what is excluded?
3. **Measurement**: How accurate are the values?

Understanding these issues transforms us from passive consumers of data into critical evaluators -- an essential skill for evidence-based policy work.

## Populations and samples

Most policy research relies on **samples** -- subsets of larger groups -- rather than complete counts. Understanding the relationship between samples and populations is fundamental to interpreting research findings.

**Population**: The entire group we want to study. The population defines the scope of our conclusions. For example:
- All 1.1 million immigrant women who gave birth to daughters in California between 1982 and 2007 {cite:p}`smith2015essential`
- All primary schools in Jordan
- All households affected by a new housing subsidy program in Morocco

**Sample**: A subset selected from the population. For example:
- Thirty women selected from the 1.1 million California mothers
- Two hundred schools from Jordan's thousands of primary schools
- One thousand households surveyed from all program beneficiaries

The fundamental challenge: we use samples to draw conclusions about populations. If the sample poorly represents the population, our conclusions will be flawed.

### Why we use samples

Complete population studies (censuses) are often impractical {cite:p}`smith2015essential`. Five reasons explain why researchers typically work with samples:

**Cost**: Studying every member of a large population requires enormous resources. A national education survey contacting every school would cost far more than sampling two hundred schools while still providing reliable estimates.

**Practicality**: Complete access may be impossible. Researchers studying refugee populations, informal workers, or people affected by conflict cannot reach everyone, even with unlimited budgets.

**Destructive testing**: Some measurements destroy what they measure. Testing the lifespan of solar panels for a rural electrification program requires running panels until they fail -- we cannot test every panel and still have panels to distribute.

**Timeliness**: Policy decisions often require fast answers. A sample survey can provide results in weeks; a complete census might take months or years.

**Accuracy**: Counterintuitively, well-designed samples can be more accurate than rushed complete counts. As Smith notes, "Studies have shown that estimates based on sample data can be more accurate than tabulations of population data" because complete counts are prone to errors from fatigue, data entry mistakes, and inadequate quality control {cite:p}`smith2015essential`.

The key principle: quality matters more than quantity. A carefully selected sample of one thousand can tell us more about a population than a poorly executed survey of ten thousand.

:::{admonition} Policy Application
:class: tip

When evaluating policy research, always identify the population of interest and the sample actually studied. Ask whether the sample plausibly represents the population. A study of "small business owners" that samples only registered businesses misses informal enterprises -- potentially the majority in many developing economies.
:::

## The power of random sampling

How should we select a sample from a population? Intuition suggests several approaches: choose people we know, select "typical" cases, or ask for volunteers. All seem reasonable. All introduce serious problems.

### Problems with non-random sampling

**Convenience samples** select subjects who are easy to reach. Interviewing people in a central marketplace during daytime seems efficient, but systematically excludes people at work, those who cannot travel to the market, and anyone unable or unwilling to visit that location. In rural Tunisia, a marketplace survey would miss agricultural workers in distant fields, women restricted from traveling alone, and elderly people unable to make the journey. The resulting sample reflects convenience, not the population.

**Handpicking "typical" cases** appears scientific -- choose people who seem representative of the population. Two problems doom this approach {cite:p}`smith2015essential`:

First, handpicking excludes unusual people, making samples less varied than populations. If we select "typical" teachers, we miss both the struggling teachers and the exceptional ones. The sample becomes homogeneous even when the population is diverse.

Second, the sample reflects the researcher's beliefs rather than reality. Smith provides a vivid historical example: a Chinese researcher estimated the emperor's height by collecting guesses from people who had never seen the emperor. The resulting "estimate" measured people's beliefs about imperial height, not the emperor's actual height {cite:p}`smith2015essential`. When we handpick cases, we unconsciously select people who match our preconceptions.

**Self-selection bias** occurs when people choose whether to participate, and those who choose differ systematically from those who decline.

Smith describes an airline that surveyed passengers on its own flights and found that 84% preferred that airline {cite:p}`smith2015essential`. Impressive! But only 8% of travelers on the New York to Chicago route actually used that airline. The survey sampled only people who had already chosen the airline -- of course they preferred it. The 16% who reported dissatisfaction provide the real finding: "Some wish they weren't on this plane!"

Self-selection pervades policy research. College graduates earn more than non-graduates -- but is this because of college, or because ambitious people both attend college and would have succeeded anyway? Married people report greater happiness -- but do marriages create happiness, or do happy people find it easier to marry? People who emigrate often thrive economically -- but would the same people have succeeded if they had stayed home?

In each case, people self-selected into the group we observe. Comparing them to people who made different choices confounds the effect we want to study with the characteristics that influenced the choice.

### Random sampling: the solution

**Simple random sampling** provides a powerful solution: each member of the population has an equal probability of selection, and every possible sample has an equal probability of being chosen {cite:p}`smith2015essential`. Like dealing cards from a well-shuffled deck, the process prevents the dealer's beliefs from affecting which cards appear.

Random sampling offers three crucial advantages:

**Eliminates researcher bias**: Selection is not influenced by personal beliefs, expectations, or preferences. We cannot consciously or unconsciously pick people who support our hypothesis. This ensures objectivity.

**Mathematical properties known**: Random sampling allows us to quantify uncertainty. We can state, for example, that we are "95% confident the sample mean is within three percentage points of the population mean." These calculations, covered in chapters B.5 and B.6, depend on random selection. Non-random samples lack this foundation.

**Defensible**: Random sampling provides a justification we can defend to skeptical audiences. Courts now accept random samples as reliable evidence, as we discuss below. Scientific standards demand it.

Random sampling does carry a risk: we might, by chance, select an unrepresentative sample. We could randomly select all science teachers from a mixed school, all wealthy households from a diverse neighborhood, or all young respondents from a population spanning all ages. But larger samples make this risk negligible, and this small chance of random error is preferable to the guaranteed systematic bias from non-random methods.

Smith emphasizes this trade-off: "This slight risk is needed to prevent the sample from being tainted by the researcher's subjective beliefs" {cite:p}`smith2015essential`.

### Practical random sampling methods

**Simple random sample**: Use a random number generator to select cases. For the 1.1 million California mothers, generate thirty random numbers between one and 1,111,533. The women corresponding to those numbers form the sample.

**Systematic random sample**: Choose one of the first $k$ items randomly, then select every kth item thereafter. To sample ten schools from a list of one hundred, randomly select a starting point between one and ten, then take every tenth school. Each school has an equal probability of selection, but the method is simpler than generating one hundred random numbers.

Caution: systematic sampling can create bias if the population has systematic ordering. Sampling every seventh day from a week risks selecting only Sundays. Sampling every tenth household from an alternating rich-poor pattern might select only rich or only poor households.

**Modern practice**: Computer random number generators make random sampling straightforward. STATA, R, Python, and even Excel provide functions to generate random numbers or select random samples directly.

```stata
// Take a random 10% sample
sample 10

// Or specify exact number
sample 200, count
```

The computer uses the system clock as a "seed" to generate sequences that, while technically predictable (pseudo-random), are unpredictable in practice and suitable for research purposes {cite:p}`smith2015essential`.

### Sampling evidence in the courtroom

The history of legal acceptance illustrates how random sampling gained credibility. Smith describes two landmark cases {cite:p}`smith2015essential`:

**1955 Sears case (Inglewood, California)**: Sears had overpaid sales tax and wanted a refund. The company took a random sample of thirty-three days from an 850-day period and estimated that 36.69% of sales went to non-residents, yielding a \$28,250 refund claim.

The court rejected the evidence. "Did you know for a FACT that exactly 36.69% of sales went to non-residents?" the judge asked. The statistician had to answer no -- it was an estimate. The court required examining all 850 days, which took more than three thousand hours.

The result? The actual percentage was 36.53%, yielding a \$27,527 refund. The sample had been within \$750, or 2.6% of the true value. But in 1955, courts did not accept sampling as evidence.

**1975 Illinois case (Medicaid fraud)**: Twenty years later, investigators used a sample of 353 claims to estimate the average overpayment by a physician. The doctor's lawyer argued that all claims should be examined individually.

The court accepted the sample: "Use of statistical samples has been recognized as valid basis for findings of fact." The judge noted that examining all claims would be "impractical and inefficient" {cite:p}`smith2015essential`.

Between 1955 and 1975, the legal system moved from skepticism to acceptance. Today, random sampling is widely accepted in courts, regulatory proceedings, and policy decisions. But the samples must be defensible -- random, adequately sized, and properly analyzed.

:::{admonition} Lesson for Policy
:class: note

Random sampling is now a scientific standard, but it was not always trusted. This historical perspective reminds us that statistical methods have consequences -- money in legal cases, justice in criminal proceedings, resources in policy allocation. The responsibility to use rigorous methods is not merely technical but ethical.
:::

## Selection bias

Even with good intentions, samples often systematically exclude or underrepresent parts of the population. **Selection bias** occurs when this exclusion distorts results, making the sample unrepresentative of the population we claim to study.

### Convenience sampling

The most common form of selection bias comes from selecting easily accessible subjects. Consider these examples:

**Online survey about internet access**: Surveying people online about their internet usage automatically excludes people without internet access -- precisely the population most relevant for understanding digital divides. In Egypt, where internet penetration varies dramatically between urban and rural areas, between wealthy and poor, and between young and old, an online survey would systematically miss those most affected by lack of access.

**Street interviews during daytime**: Conducting interviews in public spaces during working hours systematically excludes people at their jobs, overrepresenting students, unemployed people, retirees, and those with flexible schedules. Policy questions about employment, working conditions, or work-life balance would receive biased responses.

The policy danger: decisions based on biased samples may not serve the entire population. A digital services initiative designed based on online survey feedback might overlook the barriers facing those without internet access. Employment policies informed by daytime street interviews might miss the experiences of full-time workers.

### Self-selection bias

When people choose whether to participate, those who choose often differ systematically from those who decline. We encountered this earlier with the airline survey. Smith provides additional compelling examples {cite:p}`smith2015essential`:

**College education and income**: College graduates earn substantially more than non-graduates. Policymakers often cite this as evidence that expanding higher education will increase incomes. But more ambitious and motivated people are more likely both to attend college and to succeed economically regardless of college attendance. We cannot attribute all the income difference to college itself -- some reflects the self-selection of ambitious people into college.

**The Ypsilanti preschool experiment**: How can we separate the effect of an intervention from self-selection? Random assignment provides the answer.

In the 1960s, researchers in Ypsilanti, Michigan, studied whether preschool helps children. Rather than comparing children whose parents chose preschool with those whose parents did not, they used a coin flip to determine who attended {cite:p}`smith2015essential`. This random assignment ensured that the groups were comparable except for preschool attendance.

The results showed that children who attended preschool were more likely to complete high school, less likely to be arrested, and more likely to be employed as adults. Because assignment was random, these differences cannot be attributed to pre-existing differences between families who would and would not choose preschool. The experiment demonstrated the program's value without the self-selection confound.

This illustrates why randomized controlled trials (RCTs) are considered the gold standard for program evaluation. Random assignment solves the self-selection problem. However, ethical and practical constraints limit when RCTs are feasible, as we discuss in chapters A.5 and later sections of Part B.

**Voluntary program participation**: When evaluating programs with voluntary participation, comparing participants to non-participants is problematic. Those who volunteer may be more motivated, better informed, or have more flexible schedules. Success might reflect these characteristics rather than the program itself.

Better evaluation designs compare volunteers who received the program to volunteers who wanted to participate but could not (perhaps placed on a waiting list). This controls for the motivation that led people to volunteer.

### Imprecise populations

Sometimes the target population is not clearly defined, and the sample is drawn from a different population than we claim to study {cite:p}`smith2015essential`.

Smith describes a study of Texas Hold 'Em poker players. The researchers wanted to understand "experienced high-stakes players" -- presumably meaning skilled players worldwide, across all time periods. But the actual sample consisted of players at one online site, during January through May 2008, who played at least one hundred hands {cite:p}`smith2015essential`.

Critical questions arise:
- **Why this time period?** Early 2008 was when the financial crisis began. Were players different during this unusual economic moment?
- **Why this site?** Different sites might attract players of different ages, nationalities, skill levels, or playing styles.
- **Why one hundred hands?** Eighty-three hands would be arbitrary; one hundred seems reasonable but remains somewhat arbitrary. How do players with ninety-nine hands differ from those with one hundred?

Smith notes that plausible choices need justification, while implausible choices undermine credibility {cite:p}`smith2015essential`. Researchers must be explicit about who they actually studied and honest about how this limits generalizability.

**Policy application**: Define target populations precisely. If studying "the impact of a housing policy on low-income families," specify which families qualify as low-income (what threshold?), in which locations (urban? rural? specific cities?), during which period (before? during? after implementation?). Mismatches between the target population and sampled population limit what we can conclude.

:::{admonition} Research Practice
:class: tip

Before collecting data, write a precise definition of your target population. After data collection, write an equally precise description of who was actually sampled. The gap between these descriptions reveals the limits of generalizability.
:::

## Survivor bias

**Survivor bias** occurs when we select from the current population to study the past, thereby excluding those who did not survive to the present {cite:p}`smith2015essential`. This creates a subtle but serious distortion.

### Prospective versus retrospective studies

**Prospective studies** select a sample now and monitor them forward in time. This captures all outcomes -- both successes and failures, both survivors and non-survivors.

**Retrospective studies** select a sample now and examine their history. This automatically excludes those who did not survive to the present, whether "survival" means being alive, remaining in business, staying in a program, or continuing to reside in an area.

The problem: if the factor we study affects who survives, retrospective studies give us a biased picture.

### Examples of survivor bias

Smith provides several compelling examples {cite:p}`smith2015essential`:

**Medical studies of elderly people**: Studies of eighty-year-olds examining what behaviors promote health overlook everyone who died before age eighty. If the behavior being studied actually increases mortality at younger ages, only the unusual people who survived despite this behavior remain in the sample at age eighty. The study might conclude the behavior is healthy when in fact it is deadly for most people.

**Company performance studies**: Studying companies that existed in 2010, tracing back to 1990, excludes all companies that went bankrupt between 1990 and 2010. The survivors appear successful because we only see the successes -- the failures disappeared from our sample. Any patterns we identify might reflect luck rather than good management.

**Harvard SAT preparation courses**: A study found that Harvard freshmen who had taken SAT preparation courses scored sixty-three points lower than those who had not. Should we conclude that preparation hurts performance?

No. Students with lower initial scores are more likely to take preparation courses trying to improve. Both groups ultimately made it to Harvard, but they started from different positions. The preparation may have helped students with lower initial scores reach the threshold for admission. The study suffers from selection bias (students self-selected into preparation courses) combined with implicit survivor bias (we only observe students who made it to Harvard, not those who took preparation courses but still did not qualify) {cite:p}`smith2015essential`.

### A critical case: anger and heart attacks

Smith describes a particularly instructive example of how survivor bias can reverse conclusions {cite:p}`smith2015essential`. Researchers studied 1,623 heart attack survivors, finding that thirty-six had been angry two hours before their heart attack, compared to only nine who had been angry the day before. The researchers concluded that "anger doubles heart attack risk."

The fatal flaw: the study excluded both people who died from heart attacks and people who never had heart attacks.

If anger causes severe heart attacks that lead to death, then angry people would be *more* likely to die and thus be excluded from the sample of survivors. The study would systematically undercount anger among heart attack victims.

Furthermore, to assess whether anger increases heart attack risk, we need complete data:
- Angry → Heart attack: $X$ people
- Angry → No heart attack: $Y$ people
- Not angry → Heart attack: $Z$ people
- Not angry → No heart attack: W people

Only with all four numbers can we compare heart attack rates among angry versus non-angry people. A study of only heart attack survivors gives us incomplete information about $X$ and $Z$, and no information about $Y$ and W.

The lesson: survivor bias can lead to conclusions opposite to the truth.

### Policy applications

**Evaluating program success**: Surveying people who completed a job training program while ignoring dropouts overestimates program effectiveness. If people dropped out because they found jobs independently, ignoring them understates the program's comparison group. If they dropped out because the program was not helping them, ignoring them overstates success rates.

**Studying successful policies**: Examining countries that currently have a particular policy misses countries that tried the policy but repealed it due to failure. This creates a false picture of the policy's effectiveness -- we see only the places where it survived, not where it failed.

**Migration and development**: Studying people who successfully emigrated and comparing them to people who stayed home ignores those who tried to emigrate but failed, died in transit, or returned home after negative experiences. The observed success of emigrants may reflect survivor bias rather than the true average outcome of migration attempts.

### Prevention strategies

The solution to survivor bias is designing prospective studies when possible:
1. Identify the population *before* outcomes occur
2. Track both successes and failures
3. Account for attrition in analysis
4. For retrospective studies, acknowledge what groups are missing

:::{admonition} Critical Question
:class: warning

When reading research, always ask: "Who is missing from this sample?" Survivors, completers, and successes are more visible than those who failed, died, dropped out, or disappeared. The missing people may be the most important for understanding the phenomenon.
:::

## Experimental versus observational data

Policy research relies on two fundamentally different types of data, each with distinct strengths and limitations.

### Experimental data

**Experimental data** comes from studies where researchers control conditions, particularly through random assignment to treatment and control groups.

**Advantages**:
- Can establish causation (if properly randomized)
- Controls for both observed and unobserved confounding factors
- Provides clearest evidence for policy decisions

**Limitations**:
- Often unethical with human subjects (cannot randomly assign people to poverty or disease)
- Frequently impractical (cannot control all relevant factors in complex social settings)
- May not reflect real-world conditions (people behave differently in experiments)
- Expensive and time-consuming

The Ypsilanti preschool experiment discussed earlier exemplifies experimental data -- random assignment allowed clear causal conclusions about preschool effects {cite:p}`smith2015essential`.

### Observational data

**Observational data** comes from studying the world as it is, without researcher control over conditions or treatment assignment.

**Advantages**:
- Studies real-world situations with all their complexity
- Feasible for questions where experiments would be unethical or impossible
- Can examine rare events or long-term processes
- Often less expensive and faster than experiments

**Limitations**:
- Confounding factors limit causal inference
- Cannot be certain which factors drive observed relationships
- Selection bias and other biases common
- Requires sophisticated methods to approach experimental quality

Most policy research uses observational data. We observe which countries adopt which policies, which people participate in which programs, and which communities experience which outcomes. The challenge is drawing valid inferences from observations we did not control.

### John Snow's cholera investigation (1854)

Sometimes clever observational designs can approach experimental quality. Smith describes one of history's most important examples {cite:p}`smith2015essential`.

During London's 1854 cholera epidemic, the cause remained unknown. The dominant theory blamed "miasma" -- bad air. John Snow suspected contaminated water.

Snow observed that two water companies served the same London area:
- **Southwark** company drew water from the contaminated downstream Thames
- **Lambeth** company drew water from the clean upstream Thames

Because the companies' service areas overlapped, adjacent houses received water from different suppliers. This created a natural experiment:
- **Southwark**: 1,263 deaths per 40,046 houses
- **Lambeth**: 98 deaths per 26,107 houses

Why this evidence proved compelling: houses supplied by different companies were in the same neighborhoods, suggesting similar wealth, sanitation practices, air quality, and other potential confounding factors. The systematic difference was water supplier. This provided strong evidence for water contamination without unethical experimentation.

### Natural experiments in policy

Snow's insight applies to modern policy research. When policies are implemented in some regions but not others, or at different times, or to randomly determined eligible groups, researchers can exploit this variation as a "natural experiment."

Examples:
- A scholarship program with more applicants than spaces, assigning spots by lottery
- A policy implemented in some provinces but not others due to local autonomy
- Program eligibility determined by arbitrary cutoffs (age, income, family size)

These situations allow comparisons approaching experimental quality, even with observational data. Chapters B.4 and B.7 cover methods for strengthening causal inference from observational data.

:::{admonition} Lesson from John Snow
:class: tip

Observational research can be rigorous. The key is finding situations where treatment and control groups are as similar as possible on all factors except the one we want to study. Look for "natural experiments" in policy contexts.
:::

## Confounding factors

**Confounding** occurs when effects of interest are mixed with extraneous factors, preventing us from separating their influences {cite:p}`smith2015essential`.

### The pendulum example

Smith uses a physics example to illustrate the concept clearly. To test whether weight affects a pendulum's cycle time, we might attach weights of different masses and time the swings. But if we also change the string length or the angle from which we drop the weight, we confound the weight effect with length and angle effects. Only when we control these confounds -- keeping string length and drop angle constant while varying only weight -- does the answer become clear: weight has no effect on cycle time {cite:p}`smith2015essential`.

In policy research, confounds are everywhere and harder to control.

### Coffee and bladder cancer

Smith describes a classic case of confounding in health research {cite:p}`smith2015essential`. A 1971 study found a link between coffee drinking and bladder cancer. Should public health agencies warn against coffee consumption?

A problem was identified: coffee drinkers were more likely to smoke. Smoking is a known cancer cause and was correlated with coffee drinking. The original study confounded coffee effects with smoking effects.

A 1993 re-analysis examined thirty-five studies and controlled for smoking status. The result: no coffee-cancer link when smoking was controlled. The apparent relationship disappeared once the confound was addressed {cite:p}`smith2015essential`.

### Strategies for dealing with confounds

Three main approaches help address confounding:

**1. Control confounds by studying subgroups**

Examine groups where the confound is constant. For the coffee example, analyze coffee's relationship with cancer separately among non-smokers (eliminating the smoking confound). Or analyze men and women separately to control for gender, or analyze separate age groups to control for age.

Limitation: this only works for confounds we can measure and for which we have adequate subgroup sample sizes.

**2. Multiple regression**

Statistical techniques, particularly multiple regression, estimate one variable's effect while holding other factors constant. This allows simultaneous control of multiple confounds.

Chapter B.7 covers these methods in detail. For now, understand that regression extends the subgroup logic: instead of analyzing non-smokers separately, regression estimates coffee's effect "controlling for" smoking status, along with age, gender, and other measured factors.

Limitation: regression only controls for measured confounds. Unmeasured factors can still distort results.

**3. Randomized controlled trials**

Random assignment to treatment and control groups creates groups that, in expectation, are balanced on all factors -- both measured and unmeasured. This is the only approach that controls for confounds we cannot measure or do not know exist.

Limitation: as discussed earlier, RCTs are often unethical or impractical in policy contexts.

### Policy implications

The fundamental lesson: **correlation does not equal causation**. When we observe that two variables are related, many explanations are possible:
- Variable A causes variable B
- Variable B causes variable A
- A third variable (confound) causes both A and B
- The relationship is coincidental

Observational data usually contains confounds. Causal claims require careful research design, explicit consideration of alternative explanations, or statistical control for measured confounds.

Later chapters (B.4 on causal inference and B.7 on regression) provide tools for strengthening causal claims from observational data. For now, develop the habit of asking: "What else might explain this relationship?"

:::{admonition} Exercise: Identifying Confounds
:class: tip

For each observed relationship, list potential confounds:
1. Countries with higher education spending have higher GDP growth
2. Neighborhoods with more police have more crime
3. Students who attend office hours get better grades
4. Regions that adopted a new agricultural policy have higher crop yields

In each case, what factors might create the observed relationship without one variable causing the other?
:::

## Data response biases

Even when sampling is rigorous and confounds are controlled, data values themselves may be inaccurate because of how people respond to questions or measurements.

### Under-reporting

People systematically under-report sensitive topics, particularly:
- **Income and wealth**: Especially relevant for tax evasion concerns
- **Illegal activities**: Drug use, informal economic activity, corruption
- **Stigmatized behaviors**: Domestic violence, mental health problems, discrimination
- **Sexual behavior**: Culturally sensitive topics vary by context

**Mechanisms**: Social desirability (wanting to appear good), fear of consequences (legal, social, or economic), privacy concerns, shame, and distrust of surveyors all lead people to minimize or hide sensitive information.

**Magnitude**: Under-reporting can be substantial. Self-reported income often falls significantly below tax records or expenditure-based estimates. Illicit drug use rates from surveys almost certainly underestimate true prevalence.

**Policy implications**: Official statistics based on self-reports may substantially underestimate social problems. Domestic violence rates from survey questions likely represent lower bounds on true prevalence. Corruption measures based on self-reporting capture only what people are willing to admit.

**Example from the Middle East and North Africa**: Surveys about informal economic activity in countries like Egypt or Morocco face severe under-reporting. Workers in the informal sector may fear tax authorities, worry about losing benefits, or distrust data collectors. Estimates of informal sector size based on surveys typically fall well below estimates based on indirect methods (comparing GDP to electricity consumption, analyzing currency demand, or examining discrepancies between income and expenditure).

### Over-reporting

People systematically over-report socially desirable behaviors:
- **Voting and civic participation**: Post-election surveys consistently show more people claiming to have voted than actually did
- **Charitable giving**: Self-reported donations exceed amounts recorded by charities
- **Healthy behaviors**: Exercise, healthy eating, mask-wearing during pandemics
- **Compliance with policies**: People claim to follow regulations more than they actually do

**Mechanism**: People want to appear good to interviewers and to themselves. This desire leads to exaggerating positive behaviors and minimizing negative ones.

**Example**: Post-election surveys regularly show that self-reported voting rates exceed actual turnout rates documented in administrative records. The gap reveals over-reporting -- people claim to have voted when they did not, presumably to avoid appearing as poor citizens.

### Mitigation strategies

Several approaches can reduce response biases:

**Careful survey design**:
- Use non-judgmental wording
- Avoid leading questions
- Emphasize confidentiality
- Train interviewers to maintain neutral demeanor

**Anonymous versus identified responses**:
- Anonymous surveys generally receive more honest responses on sensitive topics
- Trade-off: cannot link responses to other data about the same individuals

**Validation with administrative data**:
- Compare self-reports to official records when possible
- Voting, income, program participation can sometimes be verified
- Identifies extent of bias even if it cannot eliminate it

**Indirect questioning techniques**:
- List experiments (respondents report how many items from a list apply, without saying which)
- Randomized response (random mechanism determines whether respondent answers sensitive question or innocuous question)
- These specialized methods covered in advanced survey research courses

**Multiple data sources**:
- Triangulate findings across different measurement approaches
- Combine surveys with administrative records, direct observation, and qualitative interviews

:::{admonition} Connection to Ethics
:class: note

Response biases connect to research ethics (chapter A.5). Informed consent and privacy protections make participants more willing to answer honestly. But promises of confidentiality are meaningless if data can be traced to individuals. Ethical research design must balance transparency with protection, honesty with privacy.

The measurement process itself is not neutral -- the act of measuring affects what is measured. This fundamental challenge of social science appears repeatedly in policy research.
:::

## Fraudulent data

Beyond biases, sometimes data is deliberately falsified. While less common than other quality issues, fraud deserves brief attention.

### Sources of fraud

**Respondent fraud**:
- Providing false information to obtain benefits or services
- Completing surveys carelessly for payment
- Systematic misrepresentation to influence results

**Data collector fraud**:
- Fabricating survey responses rather than conducting interviews
- Filling quotas with invented data
- Falsifying measurements or observations

**Researcher fraud**:
- Manipulating data to support hypotheses
- Selectively reporting results
- Inventing entire datasets (rare but documented)

### Detection methods

Several techniques can identify fraudulent data:

**Checking for impossible patterns**:
- All responses identical across many questions
- Patterns too regular (alternating responses, arithmetic sequences)
- Impossible combinations (male respondents reporting pregnancy)

**Statistical anomalies**:
- Distributions that are too perfect (fabricated data often looks "more normal" than real data)
- Identical responses from supposedly different sources
- Numbers that are too round (people inventing data favor round numbers)

**Validation questions**:
- Asking the same information in different ways
- Consistent answers suggest accuracy; inconsistencies suggest problems
- Can distinguish carelessness from fraud

**External verification**:
- Comparing with administrative records or other data sources
- GPS tracking of interviewer locations
- Re-contacting sampled respondents

**Pattern analysis**:
- Interviewer-level comparisons (one interviewer's data looks different)
- Time patterns (implausibly fast completion times)
- Response patterns specific to certain data collectors

### Policy context

Fraud risk increases with:
- High stakes (benefits eligibility, compliance monitoring, performance metrics)
- Payment per completed survey (incentivizes fabrication)
- Weak supervision of data collectors
- Funding or recognition tied to particular results

Development organizations and evaluation researchers have developed extensive protocols for detecting and preventing fraud. GPS verification of interview locations, random quality checks, and statistical monitoring have become standard in high-quality survey work.

While fraud deserves awareness, more common quality issues -- sampling problems, selection bias, survivor bias, confounding, and response biases -- pose greater threats to most policy research.

## Algorithmic discrimination

An emerging data quality issue involves biases embedded in algorithms used for data collection, analysis, or decision-making.

### The problem

Algorithms and artificial intelligence systems increasingly support policy decisions in hiring, lending, policing, social service allocation, and program targeting. These systems appear objective -- numbers, not human judgment. But algorithms reflect the data used to train them, and biased data produces biased algorithms.

### Examples

**Facial recognition technology**:
- Less accurate for certain ethnic groups
- Training data predominantly featured one demographic
- Result: differential error rates that disadvantage underrepresented groups
- Policy concern: use in law enforcement, border control, benefit verification

**Risk assessment algorithms**:
- Used in criminal justice (bail, sentencing, parole decisions)
- Used in credit decisions (loan approval, interest rates)
- Historical data reflects historical discrimination
- Algorithms can perpetuate or amplify these biases
- People from disadvantaged groups systematically scored as higher risk

**Search and recommendation systems**:
- Image search results reinforce stereotypes
- Job advertisements shown differentially by demographic group
- News and information personalization creates filter bubbles
- Feedback loops strengthen biases over time

### Connection to sampling

Algorithmic bias directly relates to sampling issues. If algorithms are trained on non-representative samples, they perform poorly for underrepresented groups. An algorithm trained primarily on urban middle-class data may fail when applied to rural populations or informal settlements.

The problem compounds: algorithmic decisions create new data, which trains future algorithms. If a lending algorithm denies loans to a demographic group, that group cannot build credit history, reinforcing the pattern. Biased data → biased algorithm → biased decisions → more biased data.

### Growing policy concern

As governments and organizations deploy algorithmic systems for:
- Benefit eligibility determination
- Fraud detection
- Risk assessment
- Resource allocation
- Program targeting
- Performance evaluation

The potential for algorithmic discrimination increases. Systems that seem objective can encode historical injustices, amplify human biases present in training data, or create new forms of discrimination.

### Ethical imperative

Awareness and mitigation of algorithmic biases represents an ethical responsibility for policy researchers and practitioners. This connects to research ethics principles (chapter A.5):
- **Justice**: Algorithmic systems should not systematically disadvantage particular groups
- **Beneficence**: Do no harm through biased automated systems
- **Respect for persons**: People deserve transparent, fair treatment, not opaque algorithmic judgment

This brief introduction plants seeds for critical thinking about algorithmic fairness. Technical details of algorithmic bias detection and mitigation go beyond this textbook's scope, but policy analysts must understand that algorithms are not neutral and require the same critical evaluation as any data source.

:::{admonition} Looking Forward
:class: note

As AI and machine learning become more prevalent in policy applications, questions about algorithmic fairness, transparency, and accountability will only grow more urgent. Policy analysts need not become AI experts, but must maintain critical skepticism about all data sources and analytical tools, including those that appear "objective" because they are algorithmic.
:::

## Data quality framework

This section has covered many potential data quality problems. How can policy researchers systematically evaluate data before using it for analysis or decisions?

### Data quality checklist

Before analyzing any dataset, work through these five questions:

**1. Sampling: How were subjects selected?**
- Random sampling or non-random?
- If non-random, what biases might this introduce?
- Does the sample represent the target population?
- What is the sampling frame (list from which sample drawn)?
- What is the response rate (percentage of selected subjects who participated)?

**2. Completeness: Who or what is excluded?**
- Are there systematic exclusions from the sampling frame?
- Is there survivor bias (studying only those who made it to present)?
- What are the patterns of missing data?
- Are missingness patterns related to variables of interest?
- Who declined to participate, and how might they differ from participants?

**3. Measurement: How accurate are the values?**
- Are there potential under-reporting or over-reporting biases?
- How sensitive are the topics?
- Is validation with external sources available?
- What quality control procedures were used?
- Are there signs of fraudulent data?

**4. Study design: Observational or experimental?**
- If experimental: Was assignment truly random? Were groups balanced?
- If observational: What confounds might exist?
- Prospective or retrospective design?
- What alternative explanations exist for observed patterns?

**5. Context: Appropriate time, place, and population?**
- Is the time period appropriate (not cherry-picked)?
- Is the population precisely defined?
- Can results generalize beyond the specific sample?
- Are there algorithmic systems involved, and might they introduce bias?
- What are the limitations and appropriate scope of conclusions?

### Application in practice

Pause before analyzing to evaluate quality. Critical thinking before technical work prevents "garbage in, garbage out." Five minutes with this checklist can save hours of analysis that produces misleading results.

This framework applies to:
- Datasets you collect yourself
- Secondary data from other researchers
- Administrative data from government agencies
- Data presented in policy reports
- Published research you read

### Exercise: Evaluating data quality

Consider three common policy data sources. For each, identify potential quality issues using the checklist:

**World Bank household survey data from a developing country**:
- Sampling: Multi-stage cluster sampling with urban oversampling
- Completeness: Conflict zones excluded for safety; nomadic populations difficult to include
- Measurement: Income likely under-reported; consumption may be more reliable
- Design: Cross-sectional; cannot assess change at individual level
- Context: Covers defined geographic area at specific time

**Administrative education records from all schools**:
- Sampling: Complete census, not sample (but only of formal schools)
- Completeness: Excludes informal schools, homeschooling, out-of-school children
- Measurement: Attendance and test scores recorded by teachers (potential inflation)
- Design: Observational; selection into schools not random
- Context: Valid for formal education system; cannot generalize to all learning

**Online petition signatures on policy reform**:
- Sampling: Self-selected participation; no random sampling
- Completeness: Excludes people without internet access, people unaware of petition
- Measurement: Email addresses may be fake; signatures may not represent real people
- Design: Observational; extreme self-selection
- Context: Shows intensity of some supporters' feelings; does not represent general population

Each source has value for certain purposes but serious limitations for others. The checklist helps identify what conclusions are and are not justified.

:::{figure} /_static/figures/B.03.04.1.png
---
align: center
---
Data Quality Decision Tree
:::

:::{container} placeholder
**Summary table** listing the type of bias, how it occurs, provides an example and mitigation strategy for each major quality issue discussed in this section.
:::
