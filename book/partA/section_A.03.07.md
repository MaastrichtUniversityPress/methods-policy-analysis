# Variables and relationships

Having learned to operationalize abstract concepts into measurable phenomena (section 6), we now examine how these operationalized concepts -- **variables** -- relate to one another in research questions. Understanding variables and their relationships is essential for moving from well-formed research questions to research designs that can answer them.

This section focuses on explanatory and evaluative research, where the goal is to understand relationships between factors. As you'll see, the language of variables connects directly to Panke's decision tree (section 5), where variation is the key criterion for good explanatory questions, and to the research frameworks discussed earlier in this chapter.

## What are variables?

**Variables** are "characteristic[s] or attribute[s] of an individual or organization that can be measured or observed and that **vary** among the people or organizations being studied" {cite:p}`creswell2018research`. The key word here is *varies* -- echoing Panke's emphasis on variation as essential for explanatory research.

Consider these examples:

- **Gender** varies across individuals (male, female, non-binary)
- **Age** varies continuously (18, 25, 47, 65 years old)
- **Income** varies across households (₦50'000, ₦200'000, ₦1'500'000 per month)
- **Population density** varies across cities (Lagos: ~20'000 per km², Nairobi: ~4'500 per km², Manila: ~43'000 per km²)
- **Policy adoption** varies across countries (implemented, not implemented) or in timing (year of adoption)
- **Leadership style** varies across organizations (democratic, authoritarian, laissez-faire)

These examples illustrate an important point: variables are the measurable manifestations of abstract concepts. Through the operationalization process described in section 6, we transform concepts like "poverty," "health," or "democratic governance" into variables like "household income level," "infant mortality rate," or "Freedom House democracy score."

:::{figure} /_static/figures/A.03.07.1.png
---
name: A.03.07.1
align: center
---
The giraffe-to-tortoise journey: from abstract ideas to measurable phenomena.
:::

This connection between concepts and variables reinforces why careful operationalization matters. A poorly defined concept becomes a poorly measured variable, which undermines any subsequent analysis. Remember from section 6 the "giraffe and tortoise" approach -- we cannot stay at the abstract level (giraffe) when conducting research; we must move to specific, measurable indicators (tortoise).

**Why variation matters**: Recall from Panke's decision tree (section 5) that explanatory research requires variation. If everyone in your sample has the same income level, you cannot study factors that explain income variation. If all municipalities in your study adopted the same policy at the same time, you cannot explain variation in policy adoption timing. The concept of variables is intimately tied to variation -- something that doesn't vary across your cases is not a variable (it's a constant) and cannot be explained or used to explain other phenomena.

This insight shapes how we formulate research questions. When we ask "Why is corruption high in Country X?" but examine only cases within Country X where corruption is uniformly high, we have no variation in our dependent variable. As Panke's tree showed us, we must either expand our sample to include cases where corruption varies, change the timeframe to capture variation over time, or reframe the question as descriptive rather than explanatory.

## Types of relationships between variables

Social science research investigates how variables relate to one another. Understanding the type of relationship you are studying -- or claiming to study -- is crucial for appropriate research design and honest interpretation of findings. {cite:t}`matthews2010research` distinguish two main types of relationships, each with different implications.

### Causal relationships

A **causal relationship** exists when a change in variable A causes a change in variable B. This is the gold standard for policy-relevant research because policies typically aim to cause outcomes: vaccination programs aim to cause reductions in disease, cash transfer programs aim to cause improvements in educational attendance, anti-corruption campaigns aim to cause reductions in bribery.

Examples of causal relationships include:

- Completion of secondary school **leads to** higher income at age 30
- Medication counseling **increases** patient adherence to treatment protocols
- Air pollution exposure **causes** respiratory illness in children

:::{figure} /_static/figures/A.03.07.2.png
---
name: A.03.07.2
align: center
---
Simple causal relationship: A causes B.
:::

Establishing causation requires meeting several conditions (which we will explore in detail in Chapter A.4 on research design):

1. **Association**: A and B must be statistically related
2. **Temporal ordering**: A must occur before B
3. **Non-spuriousness**: The relationship cannot be explained by a third variable

These conditions are easier to establish in experimental settings than in observational research, which is why evaluative research often employs experimental or quasi-experimental designs.

### Associative relationships

An **associative relationship** exists when two variables are related but the relationship is not necessarily causal. Variables may be associated for several reasons beyond one causing the other.

Consider this example: "Students who study abroad for part of their degree are more likely to live abroad post-graduation." This is an observed association -- the two variables (study abroad participation and later international residence) are related. But does studying abroad *cause* later international migration? Not necessarily.

:::{figure} /_static/figures/A.03.07.3.png
---
name: A.03.07.3
align: center
---
Example of alternative explanations for an associative relationship.
:::

**Reason 1: Reverse causation**. Perhaps students who already intend to migrate internationally are more likely to study abroad as preparation. The causal arrow runs from future migration plans to study abroad participation, not the reverse.

**Reason 2: Reciprocal causation**. Study abroad experience may increase likelihood of later migration, *and* students planning migration may seek study abroad opportunities. Both processes operate simultaneously, creating a bidirectional relationship.

**Reason 3: Third variable (confounding)**. A third factor may influence both study abroad participation and later international residence. Students from internationally-oriented families, those with strong foreign language skills, or those high in openness to experience may be both more likely to study abroad *and* more likely to migrate later, independent of the study abroad experience itself.

{cite:t}`matthews2010research` illustrate this problem with the relationship between "focused reading" and "exam marks" (pp. 59-60). Students who do more focused reading tend to receive higher marks. But this association could reflect:

- Focused reading causing better understanding and thus higher marks (causation)
- Students who receive good marks being motivated to read more (reverse causation)
- A third factor, such as having an instructor who expects regular reading *and* teaches effectively, driving both focused reading and high marks (confounding)

:::{figure} /_static/figures/A.03.07.4.png
---
name: A.03.07.4
align: center
---
Mapping out causal relationships.
:::

**Why this matters for research design**. {cite:t}`matthews2010research` emphasize that thinking about possible relationships at the early stage helps ensure you gather data on all relationships that may be relevant. If you only collect data on focused reading hours and exam marks, you can establish whether an association exists, but you cannot explore possible reasons for the association. To investigate whether an effective instructor confounds the relationship, you must collect data on instructor characteristics from the start.

The implication: when formulating research questions and planning research (Chapter A.4), anticipate potential confounding variables and alternative explanations. This foresight shapes your data collection strategy. In quantitative research, it determines which variables you measure; in qualitative research, it shapes which questions you ask in interviews and which documents you examine.

**Moving from association to causation**. Establishing a statistical relationship between two variables is not the endpoint of research -- it is the starting point for developing explanations {cite:p}`matthews2010research`. When you find an association, the research task becomes:

- Establishing the temporal order (which came first?)
- Testing alternative causal directions (does A cause B, B cause A, or both?)
- Identifying and accounting for potential confounding variables
- Articulating and testing the mechanism (how does A affect B?)

This is why Chapters B.6 and B.7 on statistical analysis emphasize controlling for confounding variables through multiple regression and related techniques. Finding an association is easy; understanding what it means is the real work of research.

**Connection to problem definition**. Remember from section 1, where we applied Bacchi's WPR framework, that how we define problems shapes which variables we examine and which relationships we investigate. If we define poverty as an individual "state of mind," we might investigate associations between psychological variables and economic outcomes. If we define poverty as structural inequality, we investigate relationships between institutional variables and economic outcomes. Problem representation shapes which associations we look for and how we interpret them. Throughout your research, remain attentive to how your assumptions about causation may reflect particular problem framings.

## Independent and dependent variables

In explanatory and evaluative research -- where the goal is to understand or test causal relationships -- we typically organize variables into two key categories: independent and dependent variables. This language appears throughout quantitative research and increasingly in mixed-methods and some qualitative research as well.

The **independent variable** (IV) is the variable that is expected to influence or affect an outcome. Independent variables are also called "explanatory variables," "predictor variables," or in experimental research, "treatment variables" or "manipulated variables." In a causal relationship diagram, the independent variable is the cause -- the A in "A causes B."

The **dependent variable** (DV) is the variable that depends on the independent variable. It is the expected outcome, result, or effect. Dependent variables are also called "outcome variables" or "response variables." In a causal relationship, the dependent variable is the effect -- the B in "A causes B." In statistical notation (which you'll see throughout Part B), the dependent variable is typically represented as Y, while independent variables are represented as X (or X_1, X_2, X_3 when there are multiple independent variables).

### Policy-relevant examples

Consider these research questions and how they organize variables:

**Example 1**: "What is the impact of peer counseling interventions on labor market participation rates among refugees in Ethiopia?"

- **Independent variable**: Peer counseling intervention (present or absent; or dosage if measured continuously)
- **Dependent variable**: Labor market participation rate (percentage employed or actively seeking employment)

This is an evaluative research question typical of program evaluation. The intervention is something that varies (some refugees receive it, others do not), and we want to know whether it affects the outcome.

**Example 2**: "What is the effect of remote working arrangements on job satisfaction among public sector employees in Indonesia?"

- **Independent variable**: Remote working arrangement (fully remote, hybrid, fully in-office)
- **Dependent variable**: Job satisfaction (measured through validated scales)

This question investigates a policy-relevant employment practice. Work arrangement varies across individuals or organizations, and the research asks whether this variation associates with (or causes) variation in satisfaction.

**Example 3**: "How does participation in Mexico's *Progresa* conditional cash transfer program influence school attendance among children ages 6-14?"

- **Independent variable**: Program participation (participant household vs. non-participant household)
- **Dependent variable**: School attendance (days attended, or binary enrolled/not enrolled)

This is a classic policy evaluation question. Program exposure is the independent variable, and the outcome of interest (school attendance) is the dependent variable.

**Example 4**: "What factors explain variation in vaccination rates across African countries?"

- **Dependent variable**: Vaccination rate (percentage of target population vaccinated)
- **Independent variables**: Multiple factors such as healthcare infrastructure, per capita income, rural-urban distribution, government capacity, vaccine hesitancy, access to information

This is an explanatory question with one dependent variable and multiple potential independent variables. The goal is to understand which factors account for the observed variation in vaccination rates.

:::{figure} /_static/figures/A.03.07.5.png
---
name: A.03.07.5
align: center
---
Identifying independent and dependent variables in research questions
:::

### Connection to Panke's decision tree

The IV/DV distinction connects directly to Panke's decision tree from section 5. Recall that Panke distinguishes between:

**DV-centered questions**, which focus on an outcome that varies and ask what explains this variation:
- "Why are some countries poor?" (poverty is the DV)
- "What explains variation in corruption across municipalities?" (corruption is the DV)
- "What factors account for different policy adoption rates?" (policy adoption is the DV)

In DV-centered questions, you begin with an observed outcome that varies, and your research task is to identify which independent variables explain this variation. The research question explicitly names the dependent variable and implicitly asks "what IVs matter?"

**IV-centered questions**, which focus on a factor that varies and ask what its effects are:
- "Does fiscal decentralization improve service delivery?" (decentralization is the IV, service delivery is the DV)
- "What is the impact of community policing on crime rates?" (community policing is the IV, crime is the DV)
- "How does education affect poverty?" (education is the IV, poverty is the DV)

In IV-centered questions, you begin with a factor of interest (often a policy intervention or institutional characteristic) that varies, and your research task is to determine its effects on one or more outcomes.

As Panke emphasizes, both types of questions are valid, but they lead to somewhat different research designs. DV-centered questions are particularly well-suited to systematic exploration of multiple potential causes, while IV-centered questions are common in policy evaluation where you want to know the effects of a specific intervention or policy.

Critically, Panke's decision tree requires that whichever variable you center -- whether DV or IV -- must vary in your sample. If you ask "What factors explain high corruption in Country X?" but examine only cases within Country X where corruption is uniformly high, you have no variation in your dependent variable and cannot conduct explanatory research. Similarly, if you ask "Does decentralization improve services?" but study only fully decentralized systems, you have no variation in your independent variable and cannot test the relationship.

### Multiple independent variables

Most social phenomena are multiply determined -- they result from many factors operating simultaneously. Therefore, explanatory research typically involves multiple independent variables and one (or sometimes several) dependent variables.

Consider the question: "What factors explain variation in maternal mortality rates across low- and middle-income countries?" The dependent variable is clear -- maternal mortality rate. But many independent variables might matter:

- Healthcare infrastructure (number of skilled birth attendants per capita, clinic accessibility)
- Economic resources (GDP per capita, household income distribution)
- Educational factors (female literacy rate, health education coverage)
- Cultural factors (norms around childbirth practices, gender equity)
- Policy factors (maternity leave policies, universal healthcare coverage)

Your research question might name several of these as IVs of interest, or it might leave the question open ("what factors...") and then specify IVs during literature review and operationalization.

When you have multiple IVs, your conceptual framework becomes especially important. The framework visualizes which IVs you expect to matter, in what direction (positive or negative effect), and potentially how they interact with one another. This framework then guides your data collection and analysis strategy.

:::{figure} /_static/figures/A.03.07.7.png
---
name: A.03.07.7
align: center
---
Conceptual framework.
:::

In Part B, you will learn quantitative techniques (particularly multiple regression in Chapter B.7) that allow you to estimate the effect of each independent variable while controlling for the others. This addresses the confounding problem discussed in section 7.2 -- if household income and parental education are correlated, how do we know which one (or both) affects enrollment? Multiple regression provides tools to disentangle these relationships.

## When IVs and DVs are not central

The IV/DV framework is most useful -- indeed, essential -- for explanatory and evaluative research that investigates causal relationships. However, not all research centers on causation, and in some research traditions, the IV/DV language may be less prominent even when causal relationships are being explored.

### Descriptive and exploratory research

In purely **descriptive** or **exploratory research** (recall the four types of research questions from section 3), you are not testing causal relationships. Instead, you are documenting characteristics, patterns, or experiences. Variables exist in such research, but they are not organized as independent and dependent.

Examples:

- **Census studies**: "What is the age distribution of urban populations in South Asia?" Variables include age, location, and various demographic characteristics, but there is no causal claim about which variable affects which.

- **Trend analysis**: "How have carbon emissions changed in Latin American countries over the past two decades?" Carbon emissions is a variable that changes over time, but this is descriptive documentation rather than causal explanation.

- **Exploratory phenomenology**: "What are the experiences of climate migrants in Pacific Island nations?" This qualitative research explores experiences and meanings without organizing them into cause-and-effect relationships.

In these cases, you still operationalize concepts and measure or observe variables, but you do not need to label them as independent or dependent because you are not making causal claims.

### Qualitative research traditions

Some qualitative research examines causality but frames questions differently than quantitative research does. Even when investigating "why" or "how" questions, qualitative researchers may not explicitly use IV/DV terminology.

However, the underlying logic often applies. Consider these qualitative research questions:

**Example 1** (DV-focused): "Why do some communities in rural Nigeria successfully maintain community water systems while others fail?"

Although not framed in IV/DV language, this question implicitly focuses on a dependent variable -- success or failure in maintaining water systems. The research explores potential explanatory factors (community leadership, local ownership, external support, technical capacity), which function as independent variables even if not labeled as such.

**Example 2** (IV-focused): "What are the effects of land tenure reform on smallholder farming practices in Kenya?"

This question focuses on land tenure reform (the IV) and explores its effects on farming practices (the DV). A qualitative study might investigate this through in-depth interviews and case studies rather than statistical analysis, but the causal logic remains.

The point: **IV/DV framework is most explicit in quantitative explanatory research, but the underlying distinction applies broadly** to any research investigating what causes what or what affects what. Qualitative researchers might instead speak of "phenomena of interest," "factors," "influences," or "conditions," but similar conceptual organization often underlies the research design.

{cite:t}`matthews2010research` note that hypotheses about causal and associative relationships are not only used in research where data can be statistically tested. In qualitative research, possible relationships can be identified in interview data or documents, traced through cases, and tested by analyzing additional cases -- a process of pattern-matching and case comparison rather than statistical hypothesis testing.

**When to use IV/DV language**: Use it when:
- Your research question is explanatory or evaluative
- You are investigating (potentially) causal relationships
- You need to communicate with quantitative researchers or in contexts where this language is standard
- You are planning regression analysis or other techniques that explicitly model IVs and DVs

You may downplay or avoid IV/DV language when:
- Your research is purely descriptive or exploratory
- Your qualitative tradition uses different terminology
- Your research question does not center on causation
- Using such language would misrepresent your research approach

The key is conceptual clarity about what you are trying to understand, not adherence to particular terminology.

## Mediating variables

Understanding *that* one variable affects another is valuable, but understanding *how* it does so is even more valuable -- especially for policy. **Mediating variables** (or mediators) explain the mechanism through which an independent variable affects a dependent variable.

A mediator "transmits" the effect of the IV to the DV. It lies on the causal pathway between the two. Visually:

:::{figure} /_static/figures/A.03.07.7.png
---
name: A.03.07.7
align: center
---
Mediation.
:::

Return to the peer counseling example from section 7.3. The research question asked: "What is the impact of peer counseling interventions on labor market participation rates among refugees in Ethiopia?"

- IV: Peer counseling intervention
- DV: Labor market participation

Now add a mediating variable: **self-efficacy** (the individual's belief in their capacity to succeed in employment-seeking activities).

The full causal story becomes:
1. Peer counseling intervention increases refugees' self-efficacy (IV → Mediator)
2. Higher self-efficacy increases likelihood of seeking and securing employment (Mediator → DV)
3. Therefore, peer counseling increases labor market participation *by increasing self-efficacy* (IV → Mediator → DV)

Self-efficacy is the mechanism through which the intervention works.

### Why mediators matter for policy

Understanding mediators has direct policy implications:

**Reason 1: Mechanism specificity**. If you know *how* an intervention works, you can design better interventions that target the mechanism directly. If peer counseling works through self-efficacy, you might develop other, potentially more efficient interventions that build self-efficacy.

**Reason 2: Explaining null effects**. If an intervention does not affect the outcome, understanding the expected mediator helps diagnose why. Perhaps peer counseling did not increase self-efficacy (pathway 1 failed), or perhaps it increased self-efficacy but self-efficacy did not affect employment (pathway 2 failed). These are different problems requiring different solutions.

**Reason 3: Generalizability**. Mechanisms help determine whether an intervention effective in one context will work in another. If peer counseling increases employment through self-efficacy in Context A, it should work in Context B *if the mechanism operates similarly*. But if cultural differences mean self-efficacy matters less for employment in Context B, the intervention may fail despite being well-implemented.

### Additional examples

**Example 1**: "How does participation in ERASMUS study abroad programs influence post-graduation international mobility?"

- IV: ERASMUS participation
- DV: Post-graduation international mobility
- **Potential mediators**:
  - Foreign language proficiency (ERASMUS → language skills → migration)
  - International social networks (ERASMUS → networks → migration)
  - Intercultural competence (ERASMUS → competence → migration)

This example illustrates that multiple mediators may operate simultaneously. ERASMUS might affect mobility through all three mechanisms (and others). Part of the research task is determining which mechanisms matter most.

**Example 2**: "What is the relationship between education and income?"

- IV: Education level
- DV: Income
- **Potential mediators**:
  - Skills and knowledge (education → skills → income)
  - Credentials and signaling (education → degree → income)
  - Social networks (education → networks → income)

Again, multiple mechanisms may operate. The strength of each mechanism might vary across contexts -- in labor markets where credentials are heavily weighted, the signaling mechanism may dominate, while in markets valuing demonstrated skills, the skills mechanism may matter more.

**Example 3**: "Does community participation in governance improve service delivery?"

- IV: Community participation (e.g., participatory budgeting)
- DV: Service delivery quality
- **Potential mediators**:
  - Local knowledge incorporation (participation → better information → better services)
  - Accountability mechanisms (participation → monitoring → better services)
  - Community ownership (participation → commitment → better services)

Understanding which mechanism operates has implications for how participatory processes should be designed. If accountability is the key mechanism, design should emphasize transparency and monitoring. If local knowledge matters most, design should ensure meaningful input opportunities.

### Testing mediation

In quantitative research (Part B, Chapter B.7), you can statistically test whether a mediator accounts for the relationship between IV and DV. The logic:

1. Establish that IV affects DV (total effect)
2. Establish that IV affects Mediator
3. Establish that Mediator affects DV (controlling for IV)
4. Show that the IV-DV relationship weakens or disappears when controlling for Mediator

If all four conditions hold, you have evidence for mediation.

In qualitative research, you can investigate mediation through process tracing, mechanism analysis, and within-case analysis. You would look for evidence that:
- The IV is present
- The mediator changes in response to IV
- The DV changes in response to mediator
- The sequence and timing are consistent with the mediation story

## Moderating variables

While mediators explain *how* an IV affects a DV, **moderating variables** (or moderators) affect *when*, *for whom*, or *under what conditions* an IV affects a DV. Moderators change the strength or direction of the relationship between independent and dependent variables.

A moderator "modifies" or "conditions" the IV-DV relationship. It acts in combination with the IV to influence the DV. Visually:

:::{figure} /_static/figures/A.03.07.8.png
---
name: A.03.07.8
align: center
---
Moderation.
:::

### Moderators affecting strength

Return again to the peer counseling example. Suppose research finds: "The positive impact of peer counseling intervention on labor market participation is much greater for female participants than for male participants."

- IV: Peer counseling intervention
- DV: Labor market participation
- **Moderator**: Gender

The intervention *works* for both groups (positive effect for both), but it works *better* for women. Gender moderates the strength of the relationship. In statistical terms (Part B, Chapter B.7), this is an "interaction effect" -- the effect of the intervention depends on (interacts with) gender.

**Policy implication**: If you have limited resources, you might prioritize female refugees for peer counseling because the intervention is more effective for this group. Or you might redesign the intervention for men to make it more effective, investigating why the effect differs by gender.

Another example: "The relationship between cash transfer amount and school enrollment is stronger in rural areas than in urban areas."

- IV: Cash transfer amount
- DV: School enrollment
- **Moderator**: Rural vs. urban location

Perhaps in urban areas, school access is not the binding constraint (schools are nearby and accessible), so cash transfers have modest effects. In rural areas, where distance and transportation costs matter more, cash transfers that help families afford transportation have larger effects on enrollment.

### Moderators affecting direction

Some moderators not only change the strength of a relationship but reverse its direction. Consider: "ERASMUS participation increases post-graduation international mobility among students with pre-existing foreign language proficiency, but *decreases* international mobility among those without such proficiency."

- IV: ERASMUS participation
- DV: Post-graduation international mobility
- **Moderator**: Pre-existing language proficiency

For students with language skills, ERASMUS builds on existing capacity, expands opportunities, and facilitates future migration. For students without language skills, perhaps ERASMUS is a frustrating experience that discourages further international engagement. Same intervention, opposite effects, depending on the moderator.

Another example from education research: "Increased class size reduces learning outcomes in well-resourced schools but has minimal effect (or even positive effect) in under-resourced schools where smaller classes mean fewer teachers and multi-grade groupings."

- IV: Class size
- DV: Learning outcomes
- **Moderator**: School resource level

The direction of the effect changes depending on context.

**Policy implication**: "One size fits all" policies often fail because they ignore moderators. An intervention effective in one context (e.g., for one population, in one setting, under one set of conditions) may fail or even backfire in another context where the moderator differs. Identifying moderators helps you understand boundary conditions -- when and where a relationship holds.

### Distinguishing mediators from moderators

Because both mediators and moderators involve three variables (IV, DV, and a third variable), students often confuse them. But they play fundamentally different roles:

::::{admonition} Distinguishing mediators from moderators
:class: tip

**Mediators** explain **how** (the mechanism)
- Part of the causal chain: IV → Mediator → DV
- The mediator *transmits* the effect
- Question: "Through what process does IV affect DV?"
- Example: Education → Skills → Income (skills transmit education's effect)

**Moderators** explain **when/for whom** (the conditions)
- Modify the relationship: IV × Moderator → DV
- The moderator *changes* the effect (strength or direction)
- Question: "Under what conditions or for whom does IV affect DV?"
- Example: Cash transfers → Enrollment, but effect is stronger in rural areas (location changes the strength)

**Key diagnostic question**: "Does it transmit the effect (mediator) or change the effect (moderator)?"

**Can't decide?** Draw the diagram:
- If the third variable sits *between* IV and DV on a causal path → mediator
- If the third variable sits *outside* the IV-DV relationship and points to it → moderator
::::

:::{figure} /_static/figures/A.03.07.9.png
---
name: A.03.07.9
align: center
---
Mediators vs. moderators.
:::

### Advanced consideration: Mediated moderation and moderated mediation

In complex research (beyond the scope of this introductory chapter but relevant for advanced work), mediators and moderators can operate together:

- **Mediated moderation**: A moderator effect operates through a mediator. Example: Gender moderates the peer counseling effect, and this moderation operates through differential effects on self-efficacy (counseling boosts self-efficacy more for women, and self-efficacy affects employment).

- **Moderated mediation**: A mediation pathway is moderated. Example: Peer counseling affects employment through self-efficacy, but this mediation pathway is stronger for women than men.

These concepts appear in advanced quantitative research and evaluation studies. For now, focus on understanding the basic distinction between mediation (mechanism) and moderation (conditions).

### Testing moderation

In quantitative research (Part B, Chapter B.7), moderators are tested through interaction terms in regression models. You include both the IV and the moderator as predictors, plus their interaction (IV × Moderator), and test whether the interaction is statistically significant.

In qualitative research, you investigate moderation through comparative case analysis. You might compare cases where the moderator takes different values and examine whether the IV-DV relationship differs across these cases. For example, compare rural and urban sites to see if cash transfers affect enrollment differently, or compare male and female participants to see if an intervention works differently by gender.

:::{admonition} Your feedback is welcome!
:class: seealso no-audio
If you have criticism or advice after reading this section, please [share them with us](https://maastrichteducation.qualtrics.com/jfe/form/SV_1F97hKQXH0hamua?loc=Section%20A.03.07). All feedback is collected anonymously and is shared with the authors confidentially.
:::

