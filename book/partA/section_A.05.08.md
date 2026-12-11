# Humanitarian and emergency contexts

Research in humanitarian and emergency contexts presents some of the most challenging ethical dilemmas in policy research. When populations face displacement, conflict, natural disasters, or other crises, the urgency of the situation intensifies both the need for evidence and the risks to vulnerable participants. This section examines how to conduct ethical research when time is short, resources are limited, and the stakes for participants are extraordinarily high.

## Special challenges in humanitarian research

Humanitarian contexts differ from routine policy research in several fundamental ways that demand additional ethical consideration. First, the populations involved are typically experiencing acute vulnerability -- they may be displaced from their homes, separated from family members, lacking basic necessities, or living under threat of violence. The power imbalance between researchers (often representing international organizations with resources) and participants (often dependent on humanitarian assistance) becomes especially pronounced {cite:p}`dodgson2020framework`.

Second, humanitarian research operates under intense time pressure. When populations are in crisis, decision-makers need evidence quickly to allocate resources, design interventions, and coordinate responses. This urgency can create pressure to cut corners in the research process, potentially compromising participant protection or data quality. The tension between speed and rigor becomes an ethical issue when hasty research produces misleading evidence that informs inadequate or harmful responses {cite:p}`dodgson2020framework`.

Third, humanitarian contexts often involve multiple layers of gatekeepers and complex political dynamics. Researchers may need permission from host governments, local authorities, camp administrators, and community leaders -- each with their own interests and agendas. Navigating these relationships while maintaining research independence and protecting participant confidentiality requires careful ethical deliberation.

Fourth, the cultural distance between researchers and participants is often substantial. International humanitarian responses frequently involve researchers from high-income countries studying populations in low-income settings, with limited understanding of local languages, customs, and social structures. This creates risks of misunderstanding, inappropriate methods, and extractive research practices that benefit outsiders while providing little value to affected communities {cite:p}`dodgson2020framework`.

Finally, humanitarian contexts raise difficult questions about consent. When people are desperate for assistance, can they truly give voluntary consent to participate in research? When researchers are associated with organizations providing aid, do participants feel pressured to cooperate? When people have been traumatized or are in acute crisis, do they have the mental capacity to fully understand what participation involves? These questions have no easy answers, but they must be confronted honestly in research design.

:::{admonition} Common pitfall
:class: warning

Researchers sometimes assume that because a situation is urgent and the research is intended to help, normal ethical standards can be relaxed. This is incorrect. Humanitarian contexts require *additional* ethical protections, not fewer. The vulnerability of participants and the power dynamics at play mean we must be even more careful, not less.
:::

## The risk of "techno-solutionism"

One particular ethical concern in contemporary humanitarian research is the tendency toward "techno-solutionism" -- the belief that advanced technology, particularly artificial intelligence and machine learning, can solve complex humanitarian problems. While data science tools can be valuable, the humanitarian sector has sometimes embraced them without adequate consideration of their limitations, biases, or potential harms {cite:p}`dodgson2020framework`.

Techno-solutionism becomes an ethical problem when it leads researchers to start with a technology (for example, a machine learning algorithm or mobile phone application) and then look for problems it might solve, rather than starting with the actual needs of affected populations and selecting the most appropriate method. This approach risks imposing solutions that are poorly suited to local contexts, that require technical infrastructure unavailable in crisis settings, or that introduce new risks to already vulnerable populations.

The alternative is a needs-based approach: begin by understanding what affected populations actually need, then select research methods -- whether traditional or innovative -- that can address those needs effectively. Sometimes the most appropriate method is a simple survey or focus group discussion, not an algorithmic analysis. Ethical research requires what philosophers call "Occam's razor": the simplest solution is often the best, and unnecessary complexity should be avoided {cite:p}`dodgson2020framework`.

Consider, for example, a humanitarian organization seeking to understand whether displaced families feel safe returning to their home communities. A techno-solutionist approach might propose using satellite imagery analysis combined with machine learning to predict security conditions. While technically sophisticated, this approach tells us nothing about how *people* perceive safety -- which cultural factors shape their sense of security, which specific threats worry them most, or what conditions would enable them to feel confident returning. A needs-based approach would likely rely on direct engagement with displaced families through surveys or interviews, possibly supplemented by key informant discussions with community leaders and local authorities.

This is not to say that advanced analytical methods have no place in humanitarian research. The question is whether they genuinely serve the needs of affected populations or primarily serve the interests of researchers and organizations seeking to demonstrate innovation.

## The Data Science Ethics in Government (DSEG) framework

To help navigate the ethical challenges of data science in humanitarian contexts, researchers at the International Organization for Migration (IOM) developed the Data Science Ethics in Government (DSEG) framework. This practical, process-oriented approach structures ethical deliberation around five stages of the data science life cycle, with an additional foundational stage that underpins all others {cite:p}`dodgson2020framework`.

:::{figure} /_static/figures/A.05.08.1.png
---
align: center
---
:::

### Stage 0: Fundamentals

The foundation of ethical data science in humanitarian contexts rests on four pillars that must inform work at every other stage:

**Humanitarian principles**: The core principles of humanitarian action -- humanity (alleviating suffering), neutrality (not taking sides), impartiality (acting based on need alone), and independence (autonomy from political, economic, or military objectives) -- constrain what research questions can be asked and how methods can be deployed. Research that would compromise these principles should not be undertaken, regardless of its potential scientific value {cite:p}`dodgson2020framework`.

**AI ethics**: When using artificial intelligence or machine learning, researchers must attend to transparency (making methods understandable), accountability (accepting responsibility for outcomes), and fairness (ensuring algorithms do not discriminate). These principles apply whether working with sophisticated neural networks or simple decision trees.

**Human rights**: Humanitarian research must respect fundamental human rights, particularly dignity, non-discrimination, and privacy. These are not optional considerations to be weighed against research benefits; they are minimum standards that cannot be violated {cite:p}`dodgson2020framework`.

**Data management**: Humanitarian data is often extraordinarily sensitive, containing information about vulnerable people that could endanger them if disclosed. Rigorous attention to data security, quality control, and appropriate retention and disposal is both an ethical and practical necessity.

These four pillars are not a one-time checklist but ongoing reference points. At each stage of research, we should ask: Does this decision align with humanitarian principles? Does it respect human rights? If using AI, are we being transparent, accountable, and fair? Are we managing data appropriately?

### Stage 1: Problem and solution recognition

The first active stage of the DSEG framework asks researchers to clearly define the problem they are addressing and justify why their proposed solution is appropriate. This stage is designed to mitigate techno-solutionism by forcing deliberation about whether advanced methods are genuinely necessary {cite:p}`dodgson2020framework`.

Three core questions guide this stage:

**What is the actual problem, and for whom?** This requires moving beyond abstract problem statements to understand specific harms experienced by specific people. "Understanding displacement patterns" is too vague; "understanding whether displaced families in northern Nigeria feel it is safe to return home, and what factors shape their perceptions of safety" is concrete and actionable.

**How would a solution help?** This question forces researchers to articulate the pathway from research findings to improved outcomes for affected populations. If findings will sit in a report without influencing programming or policy, the research may not be justified given the burdens it places on participants.

**Is advanced technology necessary, or would simpler methods suffice?** Ethical research embraces Occam's razor -- the simplest adequate method is preferable to more complex approaches. If a survey can answer the question, do not deploy machine learning. If qualitative interviews can provide the needed understanding, do not design an elaborate quantitative model.

This stage should also identify the design goals for the research: it should be ethically sound (respecting principles from Stage 0), pragmatic (feasible given time, resource, and capacity constraints), and methodologically robust (capable of producing valid findings). If all three cannot be achieved simultaneously, the research may need to be redesigned or abandoned {cite:p}`dodgson2020framework`.

:::{admonition} Try it yourself
:class: tip

Think about a humanitarian research question you might encounter. Write down: (1) Who experiences this problem? (2) How would evidence about it improve their situation? (3) What is the simplest method that could generate the needed evidence? If you found yourself proposing an advanced method, revisit whether simpler approaches might work equally well.
:::

### Stage 2: Data journey

The second stage addresses how data will be collected, processed, and protected throughout its lifecycle. In humanitarian contexts, this stage is particularly critical because data quality problems and biases can lead to policies that fail to serve -- or actively harm -- vulnerable populations {cite:p}`dodgson2020framework`.

Three types of bias deserve special attention:

**Response and representation bias** occurs when data does not accurately represent the population of interest because certain groups are systematically excluded from or underrepresented in data collection. In humanitarian contexts, this might happen if surveys rely on smartphone technology in settings where women, elderly people, and low-income families have limited phone access. The result is that findings reflect the experiences of more connected, typically more privileged subgroups while missing the most vulnerable.

For example, in displacement contexts, mobile phone-based surveys might over-represent men (who are more likely to own phones in many settings) and under-represent women, whose perspectives on safety, movement, and return might differ substantially. Policies based on such biased data risk addressing male priorities while neglecting concerns specific to women and girls.

**Language bias** affects research in multilingual settings when translation is inconsistent across enumerators, regions, or time periods. Consider a survey about perceptions of security that is administered in three different languages by different teams. If "security" is translated inconsistently -- perhaps rendered as "physical safety" by one team, "economic stability" by another, and "freedom from threats" by a third -- the resulting data will be incomparable across groups. What appears to be variation in security perceptions may actually be variation in how the question was understood {cite:p}`dodgson2020framework`.

The Nigeria Stability Index project, discussed in detail below, encountered exactly this problem and responded by developing standardized translation protocols to ensure consistency across enumerators and languages.

**Historical bias** enters data when patterns of discrimination or inequality in the past are encoded in training data and then amplified by algorithms. While this is primarily a concern in machine learning applications (discussed in Section 8 of this chapter), it can affect humanitarian research whenever secondary data sources reflect biased selection or treatment of groups.

Beyond bias, the data journey stage requires careful attention to data protection. Humanitarian data is often extraordinarily sensitive: it may reveal people's locations, family structures, political opinions, ethnic identities, or experiences of violence. If such data were to be disclosed -- through a security breach, through careless reporting that allows re-identification, or through pressure from governments or armed groups -- participants could face serious harm {cite:p}`dodgson2020framework`.

Data protection is therefore both a technical and moral issue. Secure storage, access controls, encryption, and careful management of who can see what data are ethical requirements, not optional enhancements. Researchers must also plan for data retention (how long will data be kept?) and disposal (how will it be destroyed when no longer needed?), as indefinite retention creates indefinite risk.

### Stage 3: Algorithm

When research involves algorithmic analysis -- whether simple regression models or complex machine learning -- the third stage of the DSEG framework requires careful ethical review before deployment. The framework specifies that algorithms should only be used when they constitute "humanitarian information activities" that are needs-based, directly benefit affected populations, operate independently of state or private interests, and maintain neutrality and impartiality {cite:p}`dodgson2020framework`.

This stage addresses three categories of ethical issues:

**Technical rigor** encompasses the standard requirements of good quantitative analysis: appropriate model selection for the question at hand, proper validation procedures to assess model performance, systematic identification and mitigation of bias, and honest quantification of uncertainty. In humanitarian contexts, where decisions based on analysis can have life-or-death consequences, technical sloppiness is an ethical failure.

**Context and control** raises questions about power and governance: Who controls the algorithm, the data it uses, and the outputs it produces? Who has access to these resources? Could the algorithm be transferred to other contexts, and would such transfer be appropriate? Will the research leave behind capacity in the affected community, or will all expertise depart with the researchers? These questions reflect the broader ethical imperative to avoid extractive research that takes information from communities while leaving nothing of value behind {cite:p}`dodgson2020framework`.

**Communication**, addressed in more detail in Stage 4, concerns how algorithmic methods and findings will be explained to stakeholders with varying levels of technical expertise.

This stage also requires two distinct types of review. **Statistical review** by quantitative experts asks whether the algorithm is technically sound. **Conceptual review** by people with deep contextual knowledge asks whether the algorithm makes sense given local realities -- whether its assumptions are reasonable, whether its outputs are plausible, and whether its use could create unintended harms. Both reviews are necessary; neither alone is sufficient.

Finally, researchers must conduct **failure analysis**: What would happen if the algorithm produces false positives (incorrectly identifying something as present)? What would happen if it produces false negatives (incorrectly identifying something as absent)? Which type of error would be more harmful in this specific context? In some cases, false negatives are worse (missing vulnerable families who need assistance), while in other cases false positives are worse (wrongly identifying people as security threats). Ethical algorithm design must grapple honestly with these trade-offs {cite:p}`dodgson2020framework`.

### Stage 4: Reliance on outputs

The final stage addresses how research outputs will be communicated, validated, and used. Even technically excellent analysis can fail ethically if its limitations are not honestly communicated or if affected populations have no recourse when decisions based on the analysis harm them {cite:p}`dodgson2020framework`.

Five questions guide this stage:

**Are outputs actionable and relevant to the community?** Research findings should address questions that matter to affected populations and inform decisions that will improve their situations. Findings that are merely interesting to researchers, or that serve organizational interests without benefiting communities, do not justify the burdens research places on participants.

**Is communication clear about who is included and excluded?** When research findings are reported, stakeholders must understand whose experiences are reflected in the data and whose are not. If a survey of displaced families excludes those living outside camps, this limitation must be stated clearly so that decision-makers do not assume findings apply universally.

**Are findings replicable?** Other researchers should be able to verify results by accessing data (when compatible with confidentiality) and code. While humanitarian data cannot always be shared publicly due to sensitivity, processes should be documented well enough that informed observers can assess their soundness.

**Is code coherent and sharable?** Analysis code should be well-documented and understandable to others. Poor documentation creates barriers to verification and reduces the value of capacity-building efforts.

**Can affected populations appeal decisions based on the research?** When research informs policies or programming decisions that affect people's lives, those people should have some mechanism to challenge decisions, ask questions, or seek review. Research that feeds into "black box" decision-making with no accountability mechanism fails to respect people's agency and dignity {cite:p}`dodgson2020framework`.

Two concepts are particularly important at this stage: **legibility** and **ground-truthing**.

**Legibility** refers to the understandability of methods and findings for audiences with limited technical capacity. While technical rigor is essential, research serves humanitarian objectives only if decision-makers, local partners, and affected populations can understand what was done and what it means. This is not about "dumbing down" analysis but about effective communication that balances precision with accessibility. Explaining that "we used logistic regression to model the probability of return as a function of security perceptions, economic conditions, and family situation" may be accurate but incomprehensible to most stakeholders. Explaining that "we used statistical analysis to understand which factors are most strongly associated with families deciding to return home" communicates the same essential information more accessibly {cite:p}`dodgson2020framework`.

**Ground-truthing** means verifying that analytical outputs match reality as understood by people with direct knowledge of the context. After completing analysis, researchers should check findings with local actors, field staff, community representatives, and affected populations themselves. Do the results seem plausible to people who know the situation intimately? If not, this may indicate problems with data quality, model specification, or interpretation {cite:p}`dodgson2020framework`.

Ground-truthing serves two purposes. First, it catches errors that purely technical review might miss -- for example, findings that are statistically valid but contextually nonsensical. Second, it demonstrates respect for local knowledge and creates opportunities for participatory interpretation of findings.

## Case study: Nigeria Stability Index

The DSEG framework came into practice during IOM's development of a Stability Index for the Lake Chad Basin region of Nigeria in 2019. This case study illustrates how the framework's principles can guide ethical research in an extremely challenging humanitarian context {cite:p}`dodgson2020framework`.

### Context and problem recognition

By 2019, conflict in northeastern Nigeria had displaced approximately 1.7 million people. As security conditions evolved, some displaced persons began returning to their communities of origin, but the durability and sustainability of these returns remained uncertain. Humanitarian organizations and government agencies needed to understand where returns were most stable and what factors enabled or threatened return sustainability.

The research team needed to assess stability and return durability across a large geographic area with limited time and in a context of ongoing insecurity. They identified machine learning as genuinely necessary (not techno-solutionism) because they needed to reduce noise in complex data while preserving relationships between variables, and to condense large amounts of information into a digestible index value that could inform programming decisions {cite:p}`dodgson2020framework`.

Critically, the team demonstrated why simpler methods would not suffice: the relationships between security, economic opportunity, social cohesion, and return decisions were too complex to capture with simple averages or counts, and the geographic variation required methods that could handle spatial patterns. This justification -- explaining why the proposed method was the simplest adequate approach, not just the most sophisticated available approach -- exemplifies the anti-techno-solutionism principle.

### Data collection and bias mitigation

Developing the Stability Index required survey data on perceptions of security, economic conditions, social cohesion, and intentions to remain or move. The team encountered several challenges that required ethical attention {cite:p}`dodgson2020framework`.

First, **perception surveys are highly sensitive to question phrasing and translation**. How security questions are worded can substantially influence responses, and in multilingual contexts, inconsistent translation across enumerators created comparability problems. The team addressed this by developing standardized translation protocols to ensure that all enumerators were asking equivalent questions in different languages.

Second, the team recognized **key informant selection bias**: community leaders or camp administrators might not represent the perspectives of all displaced persons, particularly women, youth, or minority groups. To mitigate this, the team ensured diverse representation in sampling and used female enumerators in contexts where cultural norms meant that women might be more comfortable discussing sensitive topics with other women.

Third, the team attended carefully to **data protection**. Given the conflict context, information about individuals' locations, political opinions, or experiences of violence could potentially endanger them if disclosed. The team implemented rigorous data security protocols and carefully managed who had access to sensitive information.

### Algorithm deployment and failure analysis

The team's algorithmic approach involved statistical modeling to identify factors most strongly associated with stability and return durability, and to generate index scores for different locations. Before deployment, they conducted both statistical review (was the model technically sound?) and conceptual review (did it make sense given contextual knowledge?) {cite:p}`dodgson2020framework`.

Critically, they performed **failure analysis** to assess the consequences of different types of errors. False negatives (failing to identify locations where return was unstable) would mean missing vulnerable communities who needed assistance, potentially allowing humanitarian needs to go unaddressed. False positives (incorrectly identifying stable locations as unstable) would mean allocating resources to areas with less acute need, representing inefficiency but not acute harm. Given this asymmetry, the team prioritized avoiding false negatives, accepting that this might produce some false positives.

The algorithm was also explicitly linked to programmatic decisions -- the index would directly inform resource allocation and programming choices. This linkage ensured that the research served humanitarian objectives rather than only academic or organizational interests.

### Ground-truthing and capacity building

After generating initial results, the team conducted extensive ground-truthing, checking findings with local actors, field staff, and community representatives. Did the stability assessments match local knowledge? Were there locations where the index results seemed inconsistent with conditions on the ground? This process led to refinements in the model and increased confidence in the final results {cite:p}`dodgson2020framework`.

Importantly, the team also invested in local capacity building, ensuring that IOM staff and local partners could replicate the analysis without the lead data scientist. This avoided creating dependency on external expertise and left behind skills that could support ongoing monitoring and assessment.

The Nigeria case demonstrates that rigorous ethical frameworks need not impede urgent humanitarian research. By working systematically through the DSEG stages, the team produced methodologically sound findings while respecting humanitarian principles, protecting vulnerable participants, and building local capacity.

## Informed consent in humanitarian contexts

The standard requirements for informed consent -- that it must be freely given, based on clear and adequate information, and provided by someone competent to consent -- become especially challenging in humanitarian contexts {cite:p}`dodgson2020framework`.

The question of whether consent is truly "freely given" is complicated by extreme power imbalances. When researchers are associated with organizations providing food, shelter, medical care, or other essential assistance, displaced persons may feel that refusing to participate could jeopardize their access to aid. Even if researchers explicitly state that participation is voluntary and will not affect assistance, the perception of dependency may persist.

This does not mean that research in humanitarian contexts is impossible or unethical. It means that extra care is needed to ensure voluntariness. Strategies include:

- Clearly separating research activities from assistance delivery, ideally with different personnel
- Repeatedly emphasizing that non-participation will not affect access to services
- Providing multiple opportunities to decline or withdraw
- Being alert to signs of reluctant participation
- Creating conditions where saying "no" feels genuinely acceptable

The question of **competence to consent** is also complicated in crisis settings. People experiencing acute trauma, extreme stress, or displacement may have diminished capacity to process complex information and make considered decisions about research participation. This does not mean they lack competence entirely, but it may require simplified consent processes, shorter and clearer information sheets, and ongoing assessment of whether participants continue to understand and agree.

For particularly vulnerable groups -- unaccompanied children, people with disabilities, those with severe mental health conditions -- proxy consent from guardians or representatives may be appropriate, supplemented where possible by assent from the individual themselves.

## Data access, control, and benefit-sharing

A recurring ethical concern in humanitarian research is the question of who owns data, who controls it, and who benefits from it. Too often, humanitarian research has been extractive: international organizations and researchers collect information from affected communities, analyze it, publish findings in international journals, and use it to advance organizational or academic interests, while communities receive little tangible benefit {cite:p}`dodgson2020framework`.

Ethical humanitarian research requires attention to benefit-sharing and local ownership. This might include:

- Involving community members and local organizations in research design, not just data collection
- Sharing findings with affected communities in accessible formats before or alongside international dissemination
- Supporting local capacity to use data for their own advocacy and decision-making
- Archiving data in ways that support local access while protecting individual privacy
- Acknowledging community contributions in research outputs
- Designing research to address questions communities identify as important, not only questions that interest researchers or organizations

Some humanitarian organizations have developed data access agreements that specify how data can be used, who can access it, and what protections are required. These agreements can help ensure that data serves the interests of affected populations rather than only external actors.

## Automation, algorithms, and human judgment

While algorithms and machine learning can be valuable tools in humanitarian research, some decisions should remain with human beings who can exercise judgment, discretion, and moral reasoning. The question of which decisions should or should not be automated is fundamentally ethical {cite:p}`dodgson2020framework`.

Decisions that directly affect individual people's access to assistance, their safety, or their fundamental rights should generally not be fully automated. Even when algorithms inform such decisions, human review is essential to catch errors, consider exceptional circumstances, and maintain accountability. Humanitarian principles require that someone can be held accountable for decisions -- and algorithms cannot be held accountable in the way people can.

When algorithms are used, transparency about their role is essential. People affected by decisions should know that an algorithm was involved, should have access to meaningful information about how it works (at least at a conceptual level), and should have ways to challenge decisions if they believe errors occurred.

## Documenting ethical deliberations in rapid response

Humanitarian research often occurs under time pressure that can feel incompatible with careful ethical deliberation. When people are in acute need, spending time on documentation or review processes may seem like an unaffordable luxury.

However, documentation becomes more important under time pressure, not less. When decisions must be made quickly, clear records of what was decided and why become essential for learning, accountability, and quality control. Documentation need not be lengthy or formal -- brief notes explaining key ethical decisions, trade-offs considered, and stakeholders consulted can serve the purpose.

Some humanitarian organizations use rapid ethical assessment tools -- brief checklists or decision frameworks that prompt consideration of key ethical dimensions without requiring extensive review processes. While these cannot replace full ethical review for major projects, they can help ensure that even rapid-response research attends to core ethical requirements.

:::{admonition} Your feedback is welcome!
:class: seealso no-audio
If you have criticism or advice after reading this section, please [share them with us](https://maastrichteducation.qualtrics.com/jfe/form/SV_1F97hKQXH0hamua?loc=Section%20A.05.08). All feedback is collected anonymously and is shared with the authors confidentially.
:::

