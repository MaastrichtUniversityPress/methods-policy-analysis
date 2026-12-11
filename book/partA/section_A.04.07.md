# Quality in research

Throughout this chapter, we have introduced quality criteria for different research designs and strategies. You have seen that experimental designs must address control group equivalence, that case studies must justify case selection, and that comparative research must ensure data comparability across contexts. These specific requirements all stem from fundamental quality principles that apply to all research, whether quantitative or qualitative.

This section brings together these quality criteria into a coherent framework. Understanding quality is not just about evaluating others' research -- it is essential for designing and conducting your own research. When you plan a study, quality considerations should guide every decision, from sampling strategy to data collection procedures to analysis approaches. When you encounter challenges during fieldwork, understanding quality principles helps you make informed trade-offs rather than arbitrary choices.

The good news is that quality criteria are not mysterious or arbitrary. They address fundamental questions that any critical reader would ask: Are your findings credible? Can they apply beyond your specific study? Are your procedures consistent? Are your interpretations grounded in data rather than preconceptions? These questions apply universally, but the strategies for addressing them differ between quantitative and qualitative research.

## A comparative framework for quality

Research quality concerns four fundamental dimensions, regardless of whether you are conducting quantitative or qualitative research {cite:p}`lincoln1985naturalistic`. These dimensions address: the truth value of your findings, their applicability beyond your study, the consistency of your procedures, and the neutrality of your process. However, quantitative and qualitative research pursue these goals through different strategies, reflecting their different epistemological foundations (recall the discussion in Chapter A.2).

:::{table} Quality dimensions in quantitative and qualitative research
:name: A.04.07.1

| Quality Dimension | Quantitative Research | Qualitative Research |
|------------------|----------------------|---------------------|
| **Truth value**: Are findings credible? | Internal validity<br>Construct validity | Credibility |
| **Applicability**: Can findings apply elsewhere? | External validity | Transferability |
| **Consistency**: Are procedures reliable? | Reliability | Dependability |
| **Neutrality**: Is the process unbiased? | Objectivity | Confirmability |
:::

This framework shows that quantitative and qualitative researchers care about the same underlying concerns but address them differently {cite:p}`guba1981criteria`. A quantitative researcher establishes truth value through internal validity -- ruling out alternative explanations for observed relationships through experimental control or statistical techniques. A qualitative researcher establishes truth value through credibility -- spending extended time in the field, triangulating multiple data sources, and checking interpretations with participants. Both aim to produce trustworthy findings, but their paths differ.

Understanding this parallel structure helps in three ways. First, it prevents false hierarchies where one approach is deemed inherently more rigorous than the other. Second, it clarifies what quality means for mixed methods research: you apply the appropriate criteria to each component. Third, it helps you identify which strategies are available for your research design and constraints.

Let us examine each approach in detail, starting with quantitative research quality.

## Quality in quantitative research

Quantitative research quality centers on validity and reliability. **Validity** concerns whether you are measuring and testing what you intend to measure and test. **Reliability** concerns whether your measurements and procedures are consistent. Together, these determine whether your findings are trustworthy and meaningful.

### Construct validity

**Construct validity** addresses a deceptively simple question: does your measurement actually capture the concept you claim to measure? This links directly to the operationalization process discussed in Chapter A.2. When you translate an abstract concept like "poverty," "social capital," or "policy support" into something measurable, how confident can you be that your measure reflects the concept rather than something else?

Consider a policy researcher measuring "program satisfaction" through a survey question asking participants to rate the program from one to five. Does this rating capture satisfaction, or does it capture participants' reluctance to criticize a program they depend on? Does it reflect overall satisfaction or just satisfaction with the most recent interaction? If the question is asked immediately after receiving a benefit, does it capture enduring satisfaction or momentary gratitude? These are construct validity questions.

Several threats can undermine construct validity. Your measure might be too narrow, capturing only one aspect of a multidimensional concept. A test score might measure test-taking ability rather than learning. A survey about environmental perceptions might capture exposure to environmental messaging rather than direct experience of environmental change. When {cite:t}`koubi2016environmental` measured environmental perceptions in five developing countries, they carefully distinguished between perceptions of sudden environmental events (floods, storms) and gradual environmental changes (soil degradation, deforestation) because these represent conceptually distinct phenomena that might influence migration differently.

You can strengthen construct validity through several strategies:

**Triangulate measures**: Use multiple indicators of the same concept. If you are measuring poverty, combine income thresholds with asset ownership and access to services. Convergence across measures increases confidence.

**Pilot test instruments**: Test your measures with a small group before full data collection. Do participants interpret questions as you intended? Do responses show sufficient variation? Piloting reveals measurement problems when you can still fix them.

**Use validated instruments**: When available, use measures that other researchers have already tested and refined. Validated scales for common concepts (life satisfaction, institutional trust, health status) have known properties and enable comparison with other studies.

**Check with experts**: Have researchers or practitioners familiar with your context review your measures. They can identify cultural assumptions, inappropriate language, or missing dimensions that you might overlook.

**Conduct factor analysis**: Statistical techniques like factor analysis can reveal whether items you intended to measure one concept actually cluster together or measure multiple distinct concepts.

Construct validity matters for policy research because policies target specific outcomes. If your measures do not validly capture those outcomes, your evaluation misleads decision-makers. A program might improve actual learning while test scores stagnate, or improve test scores while failing to build usable skills. Valid measurement is not a technical nicety -- it determines whether policy conclusions reflect reality.

### Internal validity

**Internal validity** is central to causal inference. When you claim that X causes Y, internal validity concerns whether you can rule out alternative explanations for the relationship you observe. This is particularly important for impact evaluations (recall Section A.4.5.2) but applies to any research making causal claims.

Perfect internal validity is rare in social science research. As discussed in Section A.4.1.3, social phenomena involve multiple interacting factors, limited and often incomparable cases, and subjects with agency who respond to interventions. However, understanding threats to internal validity helps you design studies that minimize these threats and interpret findings appropriately.

 Threats to internal validity

{cite:t}`shadish2002experimental` identify several categories of threats to internal validity. Recognizing these threats in your own and others' research is essential.

**Time-related threats** arise because things change during the course of research:

- **History**: External events occur during your study that affect outcomes. Imagine evaluating a job training program when a factory closes in the area, or assessing an agricultural extension program when drought strikes. The outcome you observe reflects both your intervention and these external events. The longer your study, the greater the risk of history effects.

- **Maturation**: Participants change naturally over time, independent of your intervention. Children develop cognitive abilities, communities recover from shocks, economies cycle through expansions and contractions. If you measure outcomes months or years after baseline, observed changes might reflect maturation rather than your intervention.

- **Regression to the mean**: Extreme scores tend to move toward average upon retesting, a purely statistical phenomenon. Programs often target the poorest households, worst-performing schools, or most crime-affected neighborhoods -- precisely the groups most subject to regression effects. Subsequent improvements might reflect this statistical tendency rather than program impact.

**Selection and attrition threats** concern who participates and who remains in your study:

- **Selection**: The groups you compare may differ in ways that predispose different outcomes. If program participants are volunteers, they likely differ in motivation from non-participants. If you compare regions that adopted a policy with those that did not, early adopters probably differ systematically from late or non-adopters. These pre-existing differences, not the program or policy, might explain outcome differences.

- **Mortality or attrition**: Participants drop out of studies, and dropout is rarely random. In a job training program evaluation, discouraged participants might leave before completion while motivated participants remain. Comparing completers to a control group conflates program effects with selection effects. {cite:t}`poulton2002association` tracked children from baseline (when none had tried smoking) to follow-up, but some participants were lost to attrition. If children who tried smoking were more likely to drop out, their analysis would underestimate smoking prevalence.

- **Diffusion of treatment**: In community-based interventions, control group members may learn from treatment group members. If a health education program reaches control villages through social networks, your comparison no longer reflects treated versus untreated but rather directly treated versus indirectly treated.

**Group dynamics threats** arise from the social context of research:

- **Compensatory equalization**: When control groups receive nothing while treatment groups receive benefits, administrators may feel compelled to provide alternative benefits to control groups. This reduces the contrast you intended to measure.

- **Resentful demoralization**: Control group members, aware they are not receiving benefits, may become discouraged and perform worse than they would absent the study. You observe not the absence of treatment effects but the presence of demoralization effects.

- **Compensatory rivalry**: Conversely, control groups may try harder to prove themselves, performing better than usual. This masks genuine treatment effects.

**Measurement threats** concern how you collect data:

- **Testing effects**: Familiarity with an outcome measure can improve performance. If you administer the same knowledge test before and after a training program, improvement might reflect test familiarity rather than learning.

- **Instrumentation**: If your measurement instrument or procedures change between pre-test and pos*t*-test, observed changes might reflect measurement changes rather than actual changes. This includes changes in data collectors (new interviewers), changes in interpretation (coders become stricter), or changes in instruments (questions revised).

 Addressing threats to internal validity

Each threat has potential remedies, though no design eliminates all threats perfectly:

**Randomization** addresses selection threats by ensuring that groups differ only by chance. With sufficiently large samples, random assignment makes groups statistically equivalent on both measured and unmeasured characteristics. This is why randomized controlled trials (Section A.4.4.1) are considered the gold standard for causal inference.

**Control groups** help rule out history and maturation. If treatment and control groups experience the same external events and natural maturation, differences between them reflect treatment rather than these time-related factors.

**Blinding** reduces compensatory behaviors and testing effects. When participants do not know whether they receive treatment or control conditions, they cannot adjust their behavior accordingly. When data collectors do not know participants' group assignment, they cannot unconsciously bias their measurements. However, blinding is often impossible in policy interventions -- participants know whether they receive cash transfers or attend training programs.

**Consistent instrumentation** prevents measurement threats. Use identical procedures, instruments, and data collectors across time points and groups. Train data collectors thoroughly and monitor quality continuously.

**Statistical controls** can partially address selection when randomization is impossible. If you measure confounding variables, you can adjust for them analytically. However, this works only for measured confounders -- unmeasured differences remain problematic.

**Pre-analysis plans** combat selective reporting of results. By specifying your hypotheses and analysis approach before seeing the data, you prevent the temptation to search for significant findings or adjust your approach to produce desired results.

Consider how {cite:t}`koubi2016environmental` addressed these threats in their cross-sectional study of environmental perceptions and migration. Without experimental manipulation, they faced substantial selection threats -- migrants and non-migrants likely differ in many ways beyond environmental perceptions. They addressed this through statistical controls for multiple potential confounders (education, assets, social networks) and sophisticated multi-level analysis accounting for nesting of individuals in households, communities, and countries. This does not achieve the internal validity of a randomized experiment, but it represents a reasonable approach given practical and ethical constraints. Importantly, the authors acknowledge these limitations rather than overclaiming causal certainty.

### External validity

**External validity** concerns generalization: do findings from your study apply to other people, places, or times? This is particularly important for policy research, where decision-makers want to know whether an intervention that worked in one context will work in theirs.

Three types of generalization questions arise:

- **Population generalization**: Do findings apply to people beyond your sample? If a conditional cash transfer program works for rural households in one region, will it work for rural households nationwide or in other countries?

- **Setting generalization**: Do findings apply in different contexts? If a community policing intervention succeeds in middle-income neighborhoods, will it succeed in low-income neighborhoods with different police-community dynamics?

- **Temporal generalization**: Do findings apply at different times? If a labor market intervention works during economic expansion, will it work during recession?

Several threats can limit external validity:

- **Interaction of selection and treatment**: Findings may depend on participant characteristics. A literacy program effective for motivated volunteers may fail when scaled to all eligible households. Results from university students (a common convenience sample) may not apply to general populations or policy-relevant groups.

- **Interaction of setting and treatment**: Findings may depend on implementation context. A well-resourced pilot program with committed staff may succeed while a scaled-up program with typical resources and variable implementation fidelity fails. {cite:t}`suckall2017reduced` studied migration decisions in rural Malawi with explicit attention to context -- social norms around mobility, attachment to land, perceptions of urban hardship. Their findings may not apply directly to contexts with different migration histories or rural-urban dynamics.

- **Interaction of history and treatment**: Findings may be time-bound. What works during crisis may not work during stability. What worked before widespread mobile phone adoption may not work now.

External validity involves a fundamental tension. **Tight experimental control** improves internal validity but often reduces external validity -- controlled conditions differ from real-world implementation. **Naturalistic settings** improve external validity but complicate internal validity -- you cannot control confounding factors as effectively. This is one reason why program evaluations increasingly combine efficacy trials (controlled conditions, high internal validity) with effectiveness trials (real-world conditions, higher external validity).

You can improve external validity through several strategies:

**Sample diversity**: Include diverse participants, settings, or time periods. Stratified sampling (Section A.4.6.2) can ensure representation of important groups.

**Replication**: Conduct the same study in multiple contexts. Convergent findings across contexts suggest broader applicability. {cite:t}`koubi2016environmental` strengthened external validity by including five countries across Asia, Africa, and Latin America rather than studying a single country.

**Theoretical grounding**: Connect findings to theory. Well-developed theory specifies scope conditions -- the circumstances under which relationships should hold. If your findings align with theoretical predictions and you understand mechanisms, you can make informed judgments about where else they might apply.

**Detailed context description**: Provide rich information about your setting, participants, implementation, and circumstances. This enables readers to assess similarity to their contexts. Even if you cannot claim broad generalization, you enable analytical generalization -- informed judgment about transferability.

**Consider mechanisms**: Understanding why an intervention works helps predict where else it might work. If a cash transfer program works by relaxing credit constraints, it should work in other credit-constrained populations but not in populations with ready credit access.

For policy research, external validity trade-offs are unavoidable. Decision-makers want to know whether evidence from elsewhere applies to their context, but evidence strong enough to trust (high internal validity) often comes from contexts different enough to raise applicability concerns. This is why systematic evidence reviews increasingly emphasize mechanisms and context alongside average treatment effects.

### Reliability

**Reliability** concerns consistency of measurement. If you measure the same thing multiple times under the same conditions, do you get the same result? Unreliable measurement introduces random error that obscures genuine patterns and weakens statistical power.

Several forms of reliability matter:

**Test-retest reliability**: Does the same measure yield similar results when administered at different times (absent actual change)? If you survey households about asset ownership in January and again in February with no actual asset changes, you should get nearly identical responses. Large discrepancies suggest measurement unreliability.

**Inter-rater reliability**: When multiple observers or coders evaluate the same data, do they agree? If three researchers code interview transcripts for themes, high inter-rater reliability means they largely agree on which themes appear in which passages. Low agreement suggests either ambiguous coding rules or subjective interpretation overwhelming systematic coding.

**Internal consistency**: For multi-item scales (multiple questions measuring one concept), do items correlate with each other? If you ask five questions all meant to measure "trust in government," responses should correlate -- people who express high trust on one item should express high trust on others. Statistical measures like Cronbach's alpha quantify internal consistency.

**Parallel forms reliability**: Do different versions of the same measure yield similar results? This matters when you cannot use identical measures (perhaps because of testing effects) but need comparable data.

You can improve reliability through:

**Clear protocols**: Detailed, unambiguous procedures reduce variability. Instead of asking interviewers to "probe for details," specify when and how to probe. Instead of telling coders to identify "important themes," define importance criteria.

**Training**: Ensure all data collectors interpret procedures identically. Have them practice together, compare results, discuss discrepancies, and refine shared understanding before actual data collection.

**Standardization**: Minimize unnecessary variation. Use the same interview questions, survey instruments, observation protocols, and coding schemes across all cases.

**Pilot testing**: Test instruments and procedures before full implementation. Calculate inter-rater reliability during pilots and refine procedures to improve agreement.

**Quality monitoring**: Check reliability during data collection, not just after. If inter-rater reliability degrades over time (coder drift), intervene with retraining. If interviewers begin skipping questions or probing inconsistently, address it immediately.

### Objectivity

**Objectivity** in quantitative research concerns whether procedures are unbiased -- free from systematic distortion by researcher expectations or preferences. This does not mean researchers have no perspectives (impossible), but that procedures prevent those perspectives from determining results.

Threats to objectivity include:

**Confirmation bias**: Selectively noticing, collecting, or analyzing data that confirms expectations while overlooking disconfirming evidence.

**Selective reporting**: Analyzing data multiple ways but reporting only the analyses that produce desired or significant results.

**Post-hoc hypothesizing**: Forming hypotheses after seeing the data, then presenting them as if they were specified beforehand.

**Demand characteristics**: Participants discern what researchers expect and modify behavior to comply or rebel.

You can improve objectivity through:

**Pre-registration**: Specify hypotheses, measures, and analysis plans before data collection or analysis. Pre-registration does not prevent exploratory analysis, but it clearly distinguishes confirmatory tests (specified in advance) from exploratory findings (discovered in data). Many journals and funders now expect or require pre-registration for impact evaluations.

**Blinding**: When possible, keep data collectors and analysts unaware of hypotheses or group assignments. This prevents unconscious bias in measurement or analysis decisions.

**Transparent procedures**: Document all decisions, including those that did not work out. Report all planned analyses, not just significant ones. Make data and code available for verification.

**Independent verification**: Have someone not invested in particular results verify coding, calculations, or analysis.

**Peer review**: Subject research to external critique before, during, and after the study.

## Quality in qualitative research

Qualitative research quality rests on different foundations than quantitative quality, reflecting different epistemological commitments (Chapter A.2). Where quantitative researchers seek to control variables and measure relationships precisely, qualitative researchers seek to understand meanings, processes, and contexts deeply. Quality criteria must match these different purposes {cite:p}`lincoln1985naturalistic,guba1981criteria`.

### Credibility

**Credibility** parallels internal validity -- it establishes that findings are believable and well-grounded. However, credibility does not rest on experimental control or statistical significance. Instead, it emerges from prolonged engagement, systematic investigation, and transparent interpretation. You demonstrate credibility by showing that your interpretations are faithful to the data rather than imposed on it.

Eight strategies build credibility:

**Prolonged engagement and persistent observation**: Spend sufficient time in the field to build trust, understand the context, and move beyond superficial or performative responses. Initial interviews often yield what participants think you want to hear or socially desirable responses. Extended engagement allows you to observe actual practices, hear repeated themes, and build relationships where participants share more fully. {cite:t}`suckall2017reduced` conducted focus groups, interviews, and surveys over multiple field seasons, allowing them to build understanding of how environmental stresses and migration decisions interacted with social norms and livelihood strategies in rural Malawi.

**Rich, thick description**: Provide detailed accounts of settings, participants, interactions, and interpretations. Rich description serves multiple purposes: it enables readers to assess your interpretations, it supports transferability (discussed below), and it demonstrates that interpretations are grounded in specific observations rather than vague impressions. When you claim that participants "felt attached to their land," thick description shows what attachment looked like -- specific stories told, emotions expressed, decisions made.

**Negative case analysis**: Actively seek and examine evidence that contradicts your emerging interpretations. When you notice a pattern, deliberately look for cases that do not fit. If most non-migrants in your study express attachment to rural life, find and understand the non-migrants who express desire to leave. Negative cases either refine your interpretation (attachment matters, but not universally or not in the way you initially thought) or reveal important contingencies (attachment prevents migration except when...). {cite:t}`suckall2017reduced` found that some rural Malawians desired migration despite environmental stresses -- negative case analysis helped explain why aspirations did not translate to action for some while others never developed migration aspirations.

**Researcher reflexivity**: Acknowledge your own position, assumptions, and potential biases, and reflect on how they may influence data collection and interpretation. Reflexivity is not navel-gazing but systematic consideration of how your identity, experiences, and expectations shape research. A foreign researcher in a rural community has different access and elicits different responses than a local researcher. Awareness of this does not eliminate the influence but allows you to account for it in interpretation.

**Triangulation**: Use multiple data sources, methods, or investigators to cross-check findings. When interview data, observation data, and document data converge on the same interpretation, credibility increases. When findings diverge, investigation of why enriches understanding. {cite:t}`suckall2017reduced` triangulated survey data (showing 70 percent of rural respondents did not want to migrate), focus group discussions (revealing social norms and collective perceptions), and individual interviews (exploring personal histories and decision-making). Convergence across methods strengthened confidence that low migration aspirations reflected genuine patterns, not artifacts of one method.

**Member checking**: Share interpretations with participants and invite their feedback. Do they recognize their experiences in your account? Do your interpretations ring true to them? This does not mean participants must agree with all interpretations -- researchers may see patterns participants do not recognize, or participants may have strategic reasons to contest findings. But systematic disagreement suggests misunderstanding or misrepresentation.

**Peer debriefing**: Discuss emerging findings and interpretations with colleagues who can offer alternative perspectives, question assumptions, and identify blind spots. Peers not immersed in your data bring fresh eyes and critical distance.

**External audit**: Have an independent researcher review your process and conclusions. An auditor examines whether interpretations are supported by data, whether your process was systematic, and whether conclusions are warranted. This parallels external verification in quantitative research but focuses on interpretive rather than computational validity.

No study employs all eight strategies -- resource and time constraints require choices. However, employing multiple strategies builds cumulative credibility. A study with prolonged engagement, triangulation, and negative case analysis is more credible than one based on brief interviews analyzed without systematic cross-checking.

### Transferability

**Transferability** parallels external validity but with an important difference. Quantitative researchers often seek **statistical generalization** -- findings from a representative sample apply to the population. Qualitative researchers typically seek **analytical generalization** or **transferability** -- findings illuminate theoretical concepts or processes that may operate in other contexts, though specific manifestations differ.

Context-specificity in qualitative research is a strength, not a weakness. The goal is not to strip away context to find universal laws but to understand how general processes work in specific contexts. When {cite:t}`suckall2017reduced` found that environmental stresses reduced migration aspirations in rural Malawi (contrary to common assumptions), they did not claim this would occur identically elsewhere. Instead, they developed theoretical understanding of how stresses interact with capabilities and cultural contexts to shape mobility. This theoretical insight has **transferability** -- it can inform thinking about environmental migration in other contexts even though specific patterns might differ.

You support transferability through:

**Rich contextual description**: Provide detailed information about your setting, participants, and circumstances. Readers can then assess similarity to their own contexts and make informed judgments about transferability. What works in a matrilineal society with customary land tenure may not transfer directly to a patrilineal society with land markets, but understanding how gender norms and land access interact with migration decisions has broader relevance.

**Theoretical connections**: Link findings to theoretical frameworks. Theory specifies mechanisms and scope conditions -- when and why relationships should hold. If your findings support, extend, or refine theory, they contribute to generalizable knowledge even if the specific case is unique.

**Variation within the study**: Include diverse sub-cases or comparison groups. {cite:t}`suckall2017reduced` compared rural and urban sites and examined variation within rural sites by gender, wealth, and migration aspiration status. This within-study variation begins to map scope conditions.

**Cumulative research**: Position your study relative to others. If findings align with studies in different contexts, transferability increases. If findings diverge, exploring why enriches understanding of scope conditions.

Importantly, **you as researcher do not determine transferability** -- readers do. Your responsibility is to provide sufficient contextual detail and theoretical grounding that readers can make informed transferability judgments for their purposes.

### Dependability

**Dependability** parallels reliability but focuses on consistency and transparency of the research process rather than consistency of measurement. Qualitative research is inherently interpretive -- different researchers might develop somewhat different interpretations of the same data. Dependability concerns whether your process is systematic and documented enough that others could follow your reasoning even if they might interpret differently.

Two interpretations of dependability exist in the literature:

**Interpretation 1: Meaningful variation**: Variability in data can be plausibly identified and explained {cite:p}`tobin2004methodological`. Unlike quantitative research where unexplained variability is problematic "error," qualitative research expects and values variation. Dependability means distinguishing meaningful variation (reflecting genuine differences in experience, perspective, or context) from random inconsistency.

**Interpretation 2: Process consistency**: Research procedures are consistent and transparent {cite:p}`lincoln1985naturalistic`. This includes using all data systematically rather than selectively, making analysis decisions transparent, and maintaining an **audit trail** -- documentation sufficient to reconstruct your analytical process.

You demonstrate dependability through:

**Systematic data collection**: Follow consistent procedures. If you ask certain questions in early interviews, ask them in later interviews. If you code some transcripts for particular themes, code all transcripts for those themes. Consistency does not mean rigidity -- you can adapt interview guides as understanding develops -- but it means documenting and justifying adaptations.

**Comprehensive data use**: Include all data in analysis, not just striking quotations or confirming cases. When you present quotations, indicate whether they represent common views, minority perspectives, or unique cases.

**Transparent decision-making**: Document analytical decisions and reasoning. How did you identify themes? What criteria determined theme boundaries? When did you stop data collection and why?

**Audit trail**: Maintain records enabling an external auditor to trace your process: field notes, interview transcripts, coding decisions, analytic memos, reflexive journals. The auditor should be able to follow how you moved from raw data to interpretations to conclusions.

**Iterative analysis**: In qualitative research, data collection and analysis typically occur concurrently. New data inform evolving interpretations, which guide subsequent data collection. This is not circular reasoning but iterative refinement. Dependability requires documenting this iteration -- how interpretations developed and how they were tested against accumulating data.

### Confirmability

**Confirmability** parallels objectivity -- it establishes that interpretations are grounded in data rather than researcher imagination or bias. However, qualitative research acknowledges that pure objectivity is impossible -- all observation and interpretation involve perspective. Confirmability thus means demonstrating that findings are **intersubjective** -- others examining the same data could see how you reached your interpretations even if they might interpret somewhat differently.

Confirmability emerges from credibility and transferability. If you have employed multiple credibility strategies (triangulation, negative case analysis, member checking, peer review), and if you have provided rich description and transparent process (supporting transferability and dependability), you have established confirmability.

Additional strategies include:

**Clear chain of evidence**: Show connections between raw data, analysis, and conclusions. When you make a claim, reference the data supporting it. When you present a theme, show example data illustrating it and note how prevalent it is.

**Alternative interpretations**: Consider and discuss alternative ways of interpreting your data. Why did you choose one interpretation over another? What evidence supports your interpretation more strongly?

**Reflexive awareness**: Acknowledge how your position and assumptions may have influenced interpretation, and show how you accounted for this in analysis.

### Quality in mixed methods research

Mixed methods research must meet quality standards for both quantitative and qualitative components. However, an additional quality criterion emerges: **integration quality** {cite:p}`creswell2018research`. Do the methods actually inform each other, or are they simply parallel studies presented together?

High-quality integration means:

**Purposeful design**: Each method addresses specific aspects of the research question. The combination should provide understanding neither method alone could achieve.

**Genuine dialogue**: Quantitative findings inform qualitative investigation or vice versa. Survey results might identify puzzling patterns that interviews explain. Qualitative themes might suggest hypotheses that statistical analysis tests.

**Integrated analysis**: Analysis combines methods rather than keeping them separate. You do not simply present quantitative results in one chapter and qualitative results in another, but rather use both to address integrated research questions.

**Reconciliation of divergent findings**: When quantitative and qualitative components yield different conclusions, this is not necessarily a problem but an opportunity. Investigating why methods diverge often yields insights -- perhaps they tap different aspects of a phenomenon, or perhaps one reveals limitations in the other.

{cite:t}`suckall2017reduced` demonstrate strong integration. Their surveys quantified migration aspirations and environmental stress exposure. Their focus groups and interviews explained the mechanisms behind statistical patterns -- why people without migration aspirations remain despite stress (attachment, normalized hardship, negative urban perceptions), and how stress erodes capabilities for those who do aspire to migrate. Neither method alone would have provided this understanding.

## Practical quality assurance

Quality is not something you assess after research is complete -- it must be built into every stage of the research process. This section provides actionable guidance for ensuring quality throughout your study.

### Planning stage

Quality assurance begins during research design:

**Pilot test everything**: Before full data collection, test your instruments and procedures with a small group. For surveys, do participants interpret questions as intended? Are response categories appropriate? For interviews, do your questions elicit useful responses? Are there sensitive topics requiring different approaches? For observation, can you record what you need to record? Piloting reveals problems when you can still fix them.

**Calculate sample size or justify purposive sampling**: For quantitative studies, use power calculations to determine minimum sample size needed to detect meaningful effects. Online calculators and statistical software can help. For qualitative studies, justify your sampling strategy with reference to depth needed, comparison groups, and saturation expectations (Section A.4.6.4).

**Pre-register when appropriate**: For impact evaluations and other confirmatory research, pre-registration increases transparency and prevents selective reporting. Pre-registration involves publicly documenting your research questions, hypotheses, measures, sampling strategy, and analysis plan before beginning data collection or analysis. Major pre-registration platforms include the AEA RCT Registry for randomized trials, OSF Registries for various study types, and RIDIE for development research. Your host organization or funder can advise on which platform is appropriate and whether pre-registration is expected for your study.

**Develop quality protocols**: Document procedures for data collection, entry, cleaning, and analysis. These protocols guide your team and provide transparency for others reviewing your work.

**Plan for ethics**: Obtain necessary approvals before beginning fieldwork (Chapter A.5). Ethical research and quality research are inseparable -- exploitation or harm undermine both moral legitimacy and scientific validity.

### Data collection stage

Quality requires active monitoring during fieldwork:

**Train data collectors thoroughly**: Whether you are training interviewers, survey enumerators, or observation coders, invest in comprehensive training. Have them practice together, compare results, discuss discrepancies, and develop shared understanding. Calculate inter-rater reliability during training and continue until it reaches acceptable levels (typically 80 percent agreement or higher, though standards vary by field).

**Monitor quality continuously**: Do not wait until data collection is complete to check quality. Review completed surveys or interview transcripts regularly. Are questions being asked correctly? Are all items completed? Do responses make sense? For coded data, periodically check inter-rater reliability to detect coder drift.

**Document deviations**: When procedures must change (an interviewer leaves, a planned observation site becomes inaccessible, a survey question proves confusing), document the deviation and your response. These notes are essential for interpreting results and maintaining an audit trail.

**Maintain reflexive journals**: For qualitative research, keep field notes recording not just observations but also your reactions, evolving interpretations, and methodological decisions. These notes support reflexivity and provide context for later analysis.

**Secure data properly**: Protect participant confidentiality through secure storage, careful handling, and limited access. Data security is both an ethical requirement and a quality issue -- lost or breached data cannot produce trustworthy findings.

### Analysis stage

Quality during analysis requires systematic, transparent procedures:

**Follow analysis plans**: If you pre-registered an analysis plan, follow it. When you need to deviate (perhaps because data violate assumptions you made), document deviations and justify them. Distinguish between confirmatory analyses (testing pre-specified hypotheses) and exploratory analyses (investigating unexpected patterns).

**Conduct sensitivity analyses**: Test whether conclusions depend on specific analytical choices. For quantitative analysis, try different model specifications, include or exclude certain control variables, use different statistical techniques. If conclusions are robust across reasonable specifications, confidence increases. For qualitative analysis, have multiple coders analyze the same data, or try organizing data differently to see if the same themes emerge.

**Use appropriate analysis techniques**: Match analytical techniques to data characteristics, sample design, and research questions. Clustered sampling requires accounting for design effects. Panel data enables different analyses than cross-sectional data. Your methods courses (Part B and Part C) will develop these skills, but the fundamental principle is that technique should match purpose and data structure.

**Document all decisions**: Maintain records of coding decisions, variable transformations, model specifications, and interpretations. For quantitative work, commented analysis code provides transparency. For qualitative work, coding manuals and analytic memos document interpretive decisions.

**Check for alternative explanations**: Before concluding that X causes Y, seriously consider other explanations. Could the relationship be spurious? Could causality run the opposite direction? Could a third variable explain both? For qualitative research, negative case analysis serves this function.

### Reporting stage

Quality in reporting means transparent, complete, and honest presentation:

**Follow reporting standards**: Many research types have established reporting standards specifying what information should be included. CONSORT (Consolidated Standards of Reporting Trials) provides guidelines for randomized trials. STROBE (Strengthening the Reporting of Observational Studies in Epidemiology) covers observational studies. COREQ (Consolidated Criteria for Reporting Qualitative Research) guides qualitative study reporting. Your host organization, journal, or supervisor can indicate which standards apply to your research. These standards are freely available online and provide checklists ensuring you report essential information.

**Report all relevant findings**: Present all planned analyses, not just statistically significant ones. For pre-registered studies, report results even if they contradict expectations. Null findings (no effect detected) are often as important as positive findings for policy decisions.

**Be transparent about limitations**: Every study has limitations -- acknowledge them honestly. Limited sample size, sampling bias, measurement limitations, threats to validity, alternative explanations -- discussing these demonstrates scientific maturity rather than weakness. Readers are sophisticated enough to recognize limitations anyway; transparency builds credibility.

**Distinguish strength of claims from strength of preferences**: You might strongly believe a policy should be implemented, but if your evidence provides only weak support, say so. Conversely, strong evidence for an effect you did not expect deserves honest reporting. Scientific integrity requires separating what data show from what you wish they showed.

**Make materials available**: When possible and appropriate, share data, code, instruments, and protocols. This enables verification, replication, and secondary analysis. Increasingly, journals and funders expect or require data sharing. However, participant confidentiality always takes precedence -- if you cannot share data without compromising confidentiality, document this constraint rather than sharing inappropriately.

**Provide implementation details**: Policy-relevant research should report enough detail that others could implement similar studies or interventions. What exactly did the intervention involve? How was it delivered? What did implementation cost? What challenges arose? These practical details are essential for transferability but often inadequately reported.

### When things go wrong

Quality assurance does not mean everything will go perfectly. Data collection encounters obstacles, response rates fall short, analyses reveal unexpected data problems, findings contradict expectations. How you respond determines research quality.

**Adjust transparently**: When plans must change, document changes and justify them. Explain why original plans proved infeasible and how you adapted.

**Maintain ethical standards**: When quality and ethics conflict, ethics take precedence. If continuing data collection would harm participants or communities, stop -- even if this compromises sample size or study power.

**Acknowledge problems**: If you discover data quality issues, survey administration errors, or measurement problems after data collection, acknowledge them in your reporting. Explain how they might affect findings and what you did to address them.

**Seek guidance**: When you encounter difficult methodological or ethical dilemmas, consult with supervisors, colleagues, or institutional review boards. Quality research often requires collective judgment, not just individual decisions.

**Learn for next time**: Honest reflection on what worked and what did not improves future research. Many researchers maintain personal methodological notes recording lessons learned from each study.

Quality research is not perfect research -- it is systematic, transparent, and honest research. It acknowledges constraints, addresses threats to validity within practical limits, and reports findings and limitations clearly. These standards apply equally to student projects and professional research. Your responsibility is not to produce flawless studies but to conduct rigorous research within your constraints and communicate findings truthfully.

:::{admonition} Your feedback is welcome!
:class: seealso no-audio
If you have criticism or advice after reading this section, please [share them with us](https://maastrichteducation.qualtrics.com/jfe/form/SV_1F97hKQXH0hamua?loc=Section%20A.04.07). All feedback is collected anonymously and is shared with the authors confidentially.
:::
