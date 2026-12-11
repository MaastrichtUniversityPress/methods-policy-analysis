# Research designs

Choosing a research design is one of the most consequential decisions you will make as a policy researcher. Your design shapes what questions you can answer, what claims you can make, and what evidence you can provide to policymakers. This section examines four fundamental research designs -- experimental, cross-sectional, longitudinal, and case study -- exploring how each works, when to use it, and what quality standards apply.

Remember: research design is the overall strategy connecting your questions to your conclusions. It is the architecture of your study. The specific methods you use -- surveys, interviews, statistical analysis -- are the tools you employ within that architecture.

## Experimental design

Experimental design is distinguished by a single defining feature: the researcher actively manipulates conditions to observe what happens. Rather than simply observing the world as it is, experimental researchers create controlled situations to test cause and effect {cite:p}`matthews2010research`.

**Core elements**

Every experimental study contains four essential components:

1. **Experimental group**: Participants who receive the intervention being tested
2. **Control group**: Participants who do not receive the intervention (or receive an alternative)
3. **Intervention**: The treatment, program, or policy that the researcher introduces
4. **Measurement**: The outcomes of interest that the researcher assesses

The power of experimental design lies in comparison. By observing what happens to similar groups under different conditions, researchers can draw conclusions about causality that other designs cannot support.

**Randomized controlled trials**

The strongest form of experimental design is the randomized controlled trial (RCT). In an RCT, researchers use random assignment to determine who receives the intervention and who does not. This randomization is not a convenience -- it is the methodological foundation that makes strong causal claims possible.

When assignment to treatment and control is truly random, the two groups should be equivalent on average across all characteristics -- measured and unmeasured, observed and unobserved. Any differences that emerge after the intervention can therefore be attributed to the intervention itself, rather than to pre-existing differences between groups.

Consider a prominent example from Southeast Asia. In Indonesia, the government introduced a large-scale conditional cash transfer program called Program Keluarga Harapan (PKH) in 2007. To evaluate its impact, researchers worked with the government to randomly assign eligibility across subdistricts {cite:p}`alatas2012targeting`. Some communities received the program immediately; others served as controls and received it later. By comparing education, health, and consumption outcomes between treatment and control areas, researchers could isolate the causal effects of cash transfers on household welfare.

The scale of policy RCTs typically requires large samples -- often more than 1,000 participants -- to detect meaningful effects with statistical confidence. Researchers also employ blind testing when feasible, keeping participants, program implementers, or outcome evaluators unaware of who received which treatment to prevent bias from influencing behavior or assessment.

**Quasi-experimental design**

Not all research questions permit random assignment. Ethical considerations, political constraints, or practical realities often make randomization impossible. In these situations, researchers turn to quasi-experimental designs.

Quasi-experiments involve deliberate interventions or comparisons, but the assignment to groups is not random. Instead, researchers work with pre-existing groups or naturally occurring variation. For example, when the Philippine government expanded its Pantawid Pamilyang Pilipino Program (4Ps) conditional cash transfer scheme, it rolled out the program in waves across municipalities {cite:p}`chaudhury2013impact`. Researchers could compare outcomes in municipalities that received the program early with those that received it later, treating the staggered rollout as a quasi-experiment.

The critical challenge in quasi-experimental designs is that groups may differ systematically in ways that affect outcomes. Early-recipient municipalities might have been selected based on poverty levels, political considerations, or administrative capacity. These pre-existing differences -- not the program itself -- could explain observed outcomes. Researchers must carefully consider and address these threats to validity.

:::{admonition} Quality checks for experimental designs
:class: tip

When evaluating or designing experimental research, ask these questions {cite:p}`matthews2010research`:

- **Equivalence**: Are the control and experimental groups equivalent? For RCTs, was randomization properly implemented? For quasi-experiments, how similar are the groups?
- **Causality**: Are causal claims justified given the design? What alternative explanations remain plausible?
- **Replicability**: Could another researcher repeat this study? Are procedures transparent and well-documented?
- **Generalizability**: Can findings extend beyond the study sample? To what populations and contexts?
- **Ecological validity**: Does the study reflect real-world conditions, or are conditions so artificial that relevance is limited?
- **Measurement reliability**: Are outcome measures consistent and accurate?
- **Ethics**: Were participants protected? Was withholding treatment from the control group justified?
:::

**Strengths of experimental designs**

Experimental designs offer unique advantages for policy research:

- **Strongest causal claims**: Properly conducted RCTs provide the most defensible evidence that an intervention caused observed outcomes
- **Clear counterfactual**: The control group directly represents what would have happened without the intervention
- **Reduced selection bias**: Random assignment eliminates systematic differences between groups
- **Statistical clarity**: Effect sizes can be estimated with known levels of uncertainty

These strengths explain why experimental evidence has become the gold standard for program evaluation. When policymakers ask "Does this program work?", experimental designs provide the most convincing answers.

**Limitations and challenges**

Despite their strengths, experimental designs face significant limitations in policy contexts:

**Cost and time**: RCTs are expensive and time-consuming. They require substantial resources for implementation, data collection, and follow-up measurement. Large samples inflate costs further. For researchers and policymakers working under tight budgets and deadlines, these demands can be prohibitive.

**Ethical constraints**: Randomly denying potentially beneficial programs raises ethical concerns. If a program is expected to improve health, education, or livelihoods, is it ethical to withhold it from a control group? The World Bank guidelines emphasize that researchers should never deny known benefits solely for evaluation purposes {cite:p}`gertler2016impact`. When resources are limited and cannot reach everyone immediately, however, random allocation may be more ethical than arbitrary or politically motivated distribution.

**Political and practical feasibility**: Governments may resist randomization for political reasons. Program administrators may be unwilling to exclude eligible populations. Logistical challenges -- maintaining treatment fidelity, preventing spillovers between groups, tracking participants over time -- can undermine even well-designed experiments.

**External validity questions**: Experiments answer whether a program worked in a specific place, at a specific time, with specific people. They do not automatically tell us whether the program will work elsewhere or at scale. The controlled conditions that strengthen internal validity may limit generalizability.

**Mechanisms remain unclear**: Experiments reveal whether an intervention worked (the average treatment effect) but not necessarily why it worked or for whom it worked best. Understanding mechanisms -- the processes through which programs create change -- often requires additional qualitative or quantitative investigation.

:::{admonition} Policy maker's perspective: when randomization is not feasible
:class: note

Random assignment represents an ideal that is not always achievable. Political realities, urgent needs, and ethical considerations often preclude randomization. This does not mean rigorous evaluation is impossible.

Quasi-experimental methods -- difference-in-differences, regression discontinuity, instrumental variables, matching approaches -- can provide credible causal evidence when randomization is not an option. The key is transparency about limitations and careful attention to alternative explanations. A well-conducted quasi-experiment with honest acknowledgment of its constraints is more valuable than an RCT that claims certainty it cannot deliver.
:::

**Prospective versus retrospective designs**

The timing of design decisions matters. **Prospective designs** are planned before a program is implemented. Researchers work with implementers to build evaluation into program rollout, ensuring appropriate comparison groups and data collection from the start. This approach is ideal for RCTs and produces the strongest evidence.

**Retrospective designs** use data that already exist, attempting to reconstruct a quasi-experimental comparison after implementation. While more feasible and less costly, retrospective approaches limit what can be learned. Available data may not include key variables, comparison groups may be poorly matched, and threats to validity are harder to address.

**Efficacy versus effectiveness**

A final distinction matters for policy relevance. **Efficacy trials** ask whether a program works under ideal conditions -- with strong implementation, careful monitoring, and motivated participants. **Effectiveness trials** ask whether a program works at scale in normal conditions -- with typical implementation capacity, variable quality, and real-world challenges.

Both questions matter, but they require different designs and lead to different conclusions. A program might be efficacious in a pilot but ineffective when scaled up. Understanding this distinction helps policymakers set realistic expectations and make informed decisions about program expansion.

## Cross-sectional design

Cross-sectional research takes a snapshot of the world at a single point in time. Unlike experimental designs that manipulate conditions or longitudinal designs that track change, cross-sectional studies describe patterns and relationships as they exist in a particular moment {cite:p}`matthews2010research`.

**Core features**

Three features define cross-sectional designs:

1. **Multiple cases**: The study includes more than one person, organization, community, or other unit
2. **Single time point**: All data are collected at essentially the same time
3. **Comparable groups**: Cases are selected to enable meaningful comparison

The focus of cross-sectional research is on relationships between variables and patterns across cases. Researchers ask questions like: How do education levels relate to employment outcomes? Do communities with different resource access show different health indicators? What factors are associated with program participation?

**What cross-sectional designs can and cannot tell us**

Cross-sectional designs excel at describing patterns and identifying correlations. They can reveal that two variables are related and estimate the strength of that relationship. They are efficient tools for mapping the landscape of a policy problem.

What cross-sectional designs cannot do is establish causality with confidence. The fundamental limitation is temporal ambiguity: when everything is measured at the same moment, we cannot determine what came first. Does education lead to better employment, or do people with better employment prospects invest more in education? Does social capital strengthen community resilience, or do resilient communities develop more social capital? Cross-sectional data alone cannot answer these questions.

**Example: Environmental perceptions and migration**

A sophisticated cross-sectional study by Koubi and colleagues illustrates both the power and the limitations of this design {cite:p}`koubi2016environmental`. The researchers surveyed 3,689 people across five countries -- Vietnam, Cambodia, Uganda, Nicaragua, and Peru -- to examine whether environmental perceptions influence migration decisions.

At a single point in time, they collected data on current migration status (migrant or non-migrant), perceptions of environmental stressors, and various demographic and economic characteristics. The cross-sectional design allowed them to compare migrants and non-migrants across diverse contexts, identifying patterns between environmental perceptions and mobility.

Statistical analysis revealed associations between perceiving sudden environmental shocks and migration. The large sample and comparative design enabled the researchers to test whether these patterns held across very different national contexts -- from Southeast Asian river deltas to East African highlands to Central American agricultural regions.

Yet the researchers were appropriately cautious about causal claims. Does perceiving environmental stress cause migration, or do people who have already decided to migrate become more attentive to environmental problems? The cross-sectional design cannot definitively answer this question. The study provides valuable descriptive evidence about patterns but leaves causal mechanisms partially uncertain.

**Comparative elements in cross-sectional designs**

Cross-sectional designs often incorporate comparative elements -- comparing across regions, demographic groups, or organizational types. These comparisons strengthen the research by revealing whether relationships are consistent or vary by context.

The Koubi study's five-country design exemplifies this approach. By examining the same relationships across different environmental, economic, and cultural contexts, the researchers could assess whether findings were specific to particular settings or represented more general patterns. This comparative dimension adds analytical leverage to the cross-sectional snapshot.

:::{admonition} Quality checks for cross-sectional designs
:class: tip

When evaluating or designing cross-sectional research, consider {cite:p}`matthews2010research`:

- **Appropriate causal claims**: Are claims about causality overstated? Is language careful to distinguish correlation from causation?
- **Sample representativeness**: Does the sample adequately represent the population of interest? How was it selected?
- **Replicability**: Are procedures clearly documented? Could the study be repeated?
- **Generalizability**: What populations and contexts do findings apply to?
- **Construct validity**: Do measures capture the intended concepts?
- **Measurement reliability**: Are measurements consistent and accurate?
- **Ecological validity**: Does the study reflect real-world conditions?
- **Ethics**: Were participants protected? Was consent properly obtained?
:::

**Strengths of cross-sectional designs**

Cross-sectional research offers several practical advantages:

- **Efficiency**: Data collection at a single time point is faster and less expensive than tracking participants over time
- **Descriptive power**: These designs excel at mapping patterns and describing relationships
- **Scale**: Researchers can study many cases, enabling statistical analysis and generalization
- **Accessibility**: For hard-to-reach or mobile populations, a single contact may be more feasible than repeated follow-up

For policy researchers, cross-sectional surveys provide a practical way to assess needs, describe populations, and identify associations that merit further investigation. They are particularly valuable in the exploratory phases of policy development, when understanding the scope and nature of a problem is the priority.

**Limitations and cautions**

The limitations of cross-sectional designs stem directly from their snapshot nature:

**Temporal sequence unclear**: Without multiple time points, researchers cannot establish which variables came first. This makes causal inference tentative at best. The correlation-causation trap is a constant risk.

**No individual change data**: Cross-sectional designs can compare groups but cannot track how individuals change over time. They might show that older people have different attitudes than younger people, but they cannot reveal whether attitudes change as people age or whether different generations have always differed.

**Dynamics and processes missed**: Social and policy processes unfold over time. Cross-sectional snapshots may miss important dynamics -- how crises emerge, how programs are implemented, how behaviors evolve.

:::{admonition} Common pitfall: the correlation-causation trap
:class: warning

Cross-sectional studies frequently overreach in their causal claims. A study finds that program participants have better outcomes than non-participants and concludes that the program is effective. But this logic fails: perhaps people with better prospects were more likely to participate in the first place.

When reading or conducting cross-sectional research, maintain skepticism about causal language. Phrases like "is associated with," "is related to," or "predicts" are more appropriate than "causes," "leads to," or "impacts." The difference is not pedantic -- it reflects genuine uncertainty about causality that the design cannot resolve.

Strong cross-sectional research acknowledges these limitations explicitly and appropriately qualifies its claims.
:::

## Longitudinal design

Longitudinal research follows the same cases over time, collecting data at multiple points. This temporal dimension distinguishes longitudinal designs from cross-sectional snapshots and gives them unique analytical power {cite:p}`matthews2010research`.

**Types of longitudinal designs**

Longitudinal research takes several forms, each suited to different questions:

**Prospective longitudinal designs** follow cases forward in time. Researchers identify participants and then track them through subsequent measurements:

- **Cohort studies** follow a group of people who share a common characteristic or experience -- people born in the same year, students entering university together, or communities affected by the same policy change
- **Panel studies** follow the same individuals through repeated measurements, collecting data on the same variables at each wave

An example from the Philippines illustrates prospective design. The Cebu Longitudinal Health and Nutrition Survey has followed a cohort of children since birth in 1983, collecting data through adolescence and into adulthood {cite:p}`adair2011cohort`. This decades-long study has generated insights about how early childhood nutrition affects educational attainment, labor market outcomes, and adult health -- questions that only longitudinal data can answer.

**Retrospective longitudinal designs** look backward, using existing records or asking participants to recall past experiences:

- **Life history interviews** ask people to reconstruct their trajectories over time
- **Administrative records** capture events that have already occurred -- employment histories, health records, or school enrollment

**Short-term longitudinal designs** focus on specific events or periods, measuring outcomes before, during, and after:

- A study might collect data before a policy is implemented, immediately after implementation, and at follow-up intervals to track short-term and medium-term effects

**Advantages of longitudinal designs**

Longitudinal data enable types of analysis that cross-sectional data cannot support:

**Track individual change**: Rather than comparing different people at one moment, longitudinal designs follow the same people as they change. This reveals individual trajectories -- who improves, who declines, who remains stable -- rather than just group averages.

**Establish temporal sequence**: By measuring variables at multiple time points, researchers can determine what came first. If attitudes are measured at Time 1 and behavior at Time 2, and attitudes predict subsequent behavior, the temporal order strengthens causal inference. X must precede Y if X causes Y.

**Identify processes and trajectories**: Social and economic processes unfold over time. Longitudinal designs capture these dynamics -- how poverty persists or people escape it, how careers develop, how communities respond to shocks.

**Capture turning points**: Life course research identifies critical moments when trajectories shift -- policy changes, economic shocks, life events. Longitudinal data reveal both the turning points and what preceded and followed them.

A study of children's smoking illustrates these advantages {cite:p}`poulton2002association`. Researchers measured attitudes toward smoking when children had never smoked, then followed them over time to see who tried smoking. Because attitudes were measured before behavior, the study could establish that negative attitudes predicted lower likelihood of trying cigarettes. The temporal sequence strengthened the argument for causality in a way that cross-sectional comparison could not.

**Challenges in longitudinal research**

The power of longitudinal designs comes at a cost:

**Attrition**: People drop out over time. They move, lose interest, become unreachable, or die. Attrition is not random -- who leaves the study affects findings. If struggling families are more likely to drop out of a poverty study, the remaining sample increasingly represents more stable households, biasing results.

Researchers must track attrition carefully, compare those who stay with those who leave, and address attrition analytically through techniques like inverse probability weighting or multiple imputation. Complete follow-up of all participants is rare; managing incomplete data becomes essential.

**Resource intensity**: Following the same people over months or years requires sustained resources -- funding, staff, institutional support. Maintaining contact information, conducting repeated data collection, and ensuring consistency across waves all demand time and money. Many research contexts cannot support these requirements.

**Maintaining consistency**: Keeping measurements consistent across time points is technically challenging but methodologically essential. If a question is asked differently at Time 2 than at Time 1, observed changes might reflect measurement variation rather than real change. Teams must maintain detailed documentation, preserve institutional memory as staff turn over, and balance consistency with necessary adaptations.

**Long wait for results**: Prospective longitudinal studies take time -- sometimes many years -- before they yield findings. Policymakers often need answers more quickly. This tension between rigorous evidence and timely decisions is inherent to longitudinal research.

:::{admonition} Quality checks for longitudinal designs
:class: tip

When evaluating or designing longitudinal research {cite:p}`matthews2010research`:

- **Consistency over time**: Are variables measured the same way at each time point? Are instruments standardized?
- **Sample maintenance**: What proportion of the original sample remains at each wave? How does attrition vary by participant characteristics?
- **Attrition handling**: How are missing data addressed analytically? Are results robust to different assumptions about attrition?
- **Replicability**: Are procedures documented? Can others understand and potentially replicate the study?
- **Ecological validity**: Do study conditions reflect real-world settings?
- **Reliability**: Are measurements consistent and accurate across waves?
- **Ethics**: Do participants understand the long-term commitment? How is consent renewed over time?
:::

**Panel data in policy research**

Large-scale panel surveys provide crucial infrastructure for policy research. The Living Standards Measurement Study (LSMS) surveys conducted by the World Bank include panel components in many countries, following households over time to track poverty dynamics, consumption patterns, and program impacts. These data enable researchers and policymakers to distinguish chronic poverty from transient shocks, assess whether programs reach the persistently poor, and understand how households cope with economic changes.

Similarly, panels like the Indonesia Family Life Survey have followed thousands of households since 1993, creating an extraordinary resource for understanding development processes {cite:p}`frankenberg2000indonesian`. Such panels make possible analyses that no single-time-point survey could support.

**Strengthening causal inference**

While longitudinal designs do not eliminate all threats to causal inference, they substantially strengthen it. Establishing that X precedes Y is necessary (though not sufficient) for claiming that X causes Y. Longitudinal data also enable researchers to control for time-invariant unobserved characteristics through fixed-effects models and to examine whether changes in X predict changes in Y.

The temporal dimension moves researchers from correlation toward causation -- not to certainty, but to greater confidence than cross-sectional designs allow.

## Case study design

Case study research involves the in-depth investigation of a single case or small number of cases. Rather than sampling broadly to enable generalization, case studies seek rich understanding of specific instances {cite:p}`matthews2010research`.

**What constitutes a case?**

A case can be many things:

- A person (a policy entrepreneur, a community leader)
- An organization (a ministry, a NGO, a firm)
- A situation or event (a policy crisis, an implementation process)
- A place (a city, a region, a country)
- A program or policy (an intervention, a reform)

The defining feature is boundedness -- the case has clear limits that distinguish it from other cases. Understanding where one case ends and another begins is essential for coherent analysis.

**Case selection: choosing strategically**

Because case studies invest intensive resources in few cases, selection is crucial. Robert Yin identifies five strategic approaches to case selection {cite:p}`yin2003case`:

**Critical cases** test a theory or hypothesis. The logic is: if the theory does not work here, it will not work anywhere (or conversely, if it works here despite unfavorable conditions, it is probably robust). For example, studying whether community-based resource management works in a community with strong social cohesion and clear boundaries tests the approach under favorable conditions. Failure would cast doubt on the approach generally.

**Extreme or unique cases** differ dramatically from all others. They are valuable precisely because they are unusual. Consider studying the only country that implemented a particular policy approach, or the single organization that succeeded where all others failed. These cases may reveal possibilities or dynamics that typical cases obscure.

**Representative or typical cases** are selected because they exemplify many similar cases. Studying an average-sized city with typical demographics and middle-range outcomes can provide insights applicable to many other places. The case is not special -- that is the point.

**Revelatory cases** provide access to phenomena that were previously inaccessible. They shed light on situations that researchers could not examine before -- perhaps the first opportunity to study a closed institution, or rare access to a decision-making process. The research value comes from the revelation itself.

**Longitudinal cases** examine the same case at different time points, tracking change or response to events. Following policy implementation in a single district over several years can reveal how processes unfold, what challenges emerge, and how actors adapt.

A powerful example comes from Thailand, where researchers conducted an in-depth case study of community forest management in a single sub-district over multiple years. <!-- citation needed --> This longitudinal case study revealed how local institutions evolved, how conflicts were negotiated, and how external interventions interacted with local practices. The detailed understanding could not have emerged from a survey of many communities at one time point.

**Flexibility within case studies**

Case study design is inherently flexible. Within a single case, researchers might incorporate:

- Cross-sectional elements (comparing different villages within a district)
- Longitudinal elements (tracking changes over time)
- Quasi-experimental elements (comparing communities that adopted a practice with those that did not)

This flexibility makes case studies adaptable to diverse research questions and contexts.

:::{admonition} Quality checks for case study designs
:class: tip

When evaluating or designing case studies {cite:p}`matthews2010research`:

- **Case appropriateness**: Is this case well-suited to the research question? What makes it worth studying?
- **Case type justification**: If claiming the case is critical, typical, or extreme, is that claim supported? How do we know?
- **Clear boundaries**: What is included in "the case" and what is context? Where does the case end?
- **Appropriate claims**: Are findings appropriately qualified? Is generalization overstated or understated?
- **Ecological validity**: Does the study reflect real-world conditions and complexity?
- **Reliability**: Are data collection and analysis transparent and systematic?
- **Ethics**: Are participants and communities protected? Is confidentiality maintained when promised?
:::

**Strengths of case studies**

Case study designs offer distinct advantages for policy research:

**Rich contextual understanding**: By studying cases in depth, researchers can grasp complexity that broad surveys miss -- how context shapes outcomes, how multiple factors interact, how processes unfold in practice.

**Capturing complexity**: Social and policy phenomena are often complex, with multiple causes, feedback loops, and contingent relationships. Case studies can embrace this complexity rather than reducing it to measurable variables.

**"How" and "why" questions**: When researchers need to understand mechanisms and processes -- not just outcomes but how they came about -- case studies excel.

**Studying rare events**: Some phenomena are too rare for large-sample studies. Policy failures, implementation breakthroughs, or unusual interventions may exist in only a few instances. Case studies make such research possible.

**Limitations and considerations**

The intensive focus of case studies creates corresponding limitations:

**Limited generalization**: Findings from one or a few cases may not apply to other contexts. Statistical generalization -- inferring from sample to population -- is not the goal. Instead, case studies offer analytical generalization -- using cases to refine theories or concepts that may apply elsewhere.

**Resource intensity**: Deep investigation takes time and resources. Studying multiple cases multiplies these demands. Resource constraints often limit case studies to small numbers.

**Selection bias risk**: Choosing cases based on outcomes (studying only successful programs, for instance) can create misleading patterns. Researchers must be deliberate and transparent about selection.

**Replication challenges**: The richness and specificity that make case studies powerful also make exact replication difficult. Other researchers may not have access to the same setting, relationships, or moment in time.

:::{admonition} Policy maker's perspective: when deep understanding matters more than breadth
:class: note

Policymakers sometimes dismiss case studies as "just one example" or "not generalizable." This critique misunderstands what case studies offer. When policy failures need explaining, when implementation processes need mapping, when complex interventions need untangling, breadth is not the answer -- depth is.

A careful case study of why a program failed in one place, examining the interactions between design flaws, implementation challenges, and contextual barriers, may teach more about what works and why than a survey showing that average effects were negative. The goal is not statistical generalization but deep understanding that can inform thinking about other situations.

Case studies are particularly valuable when programs are being piloted, when new approaches are being tested, or when failures need diagnosis. They complement rather than compete with large-scale quantitative evaluations.
:::

**Example: factory closure and community impacts**

A case study of factory closure in the United Kingdom illustrates the design's value {cite:p}`chapain2008impact`. When a major employer closed, researchers studied the single event in depth -- examining impacts on workers, families, local businesses, community organizations, and municipal finances. Multiple data sources -- interviews, documents, economic statistics -- were combined to build a comprehensive picture.

The case study revealed dynamics that aggregate employment statistics would miss: how skilled workers migrated while less-skilled remained; how closure rippled through local supply chains; how community organizations mobilized in response. The depth of understanding provided actionable insights for policymakers facing similar situations elsewhere.

While findings from one factory in one city cannot be statistically generalized to all closures, the case illuminates processes and relationships that may operate in other contexts. Policymakers in other regions facing closures can ask: Do we see similar patterns? Are the same mechanisms at work? What adaptations are needed for our context?

This is analytical generalization in practice -- using cases to develop concepts, identify mechanisms, and ask better questions, not to compute population parameters.

:::{admonition} Your feedback is welcome!
:class: seealso no-audio
If you have criticism or advice after reading this section, please [share them with us](https://maastrichteducation.qualtrics.com/jfe/form/SV_1F97hKQXH0hamua?loc=Section%20A.04.04). All feedback is collected anonymously and is shared with the authors confidentially.
:::
