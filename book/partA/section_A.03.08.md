# From questions to hypotheses

Not all research requires hypotheses. Exploratory research, much descriptive work, and many qualitative studies frame their investigations as open-ended questions rather than testable predictions. But when your research aims to test theoretical predictions about relationships between variables -- particularly in quantitative, deductive studies -- hypotheses provide a systematic way to translate your research question into testable assertions. This section shows you how to develop hypotheses from research questions, how to ground them in theory and evidence, and how to ensure they are feasible to test in practice.

## What are research hypotheses?

A **research hypothesis** is a testable assertion about a relationship or relationships between two or more concepts. Unlike research questions, which ask what you want to know, hypotheses state what you expect to find based on theory, prior evidence, or logical reasoning.

Hypotheses typically take an "if-then" format: "If a student attends more lectures, then their comprehension of material will increase." This format makes the predicted relationship explicit -- it identifies which variable is expected to influence another and in what direction.

**Characteristics of good hypotheses**:

- **Declarative**: Stated as assertions, not questions
- **Testable**: Can be supported or refuted with data
- **Directional**: Specify the expected direction of relationship (positive, negative, increase, decrease)
- **Grounded**: Based on theory, existing evidence, or logical reasoning
- **Specific**: Identify the variables involved and the nature of their relationship

Consider the difference between a research question and a hypothesis:

**Research question**: "What is the relationship between fiscal decentralization and primary education outcomes in sub-Saharan African countries?"

**Hypothesis**: "Fiscal decentralization has a positive relationship with primary education outcomes in sub-Saharan African countries."

The question asks whether a relationship exists and what form it takes. The hypothesis predicts a specific type of relationship. Both are valuable, but they serve different purposes. The question guides your inquiry; the hypothesis provides a specific prediction to test.

Not all research questions require hypotheses. Purely exploratory questions ("What are the experiences of climate migrants in Pacific Island nations?") or descriptive questions ("What are the characteristics of conditional cash transfer programs in Latin America?") typically do not generate hypotheses. They aim to document and understand, not to test predictions. Hypotheses are most common in explanatory research where you are testing relationships between variables, particularly in quantitative studies using deductive reasoning.

## Origins and purpose of hypotheses

Hypotheses do not emerge from nowhere. They should be **derived from** theory, existing empirical evidence, or conceptual frameworks that suggest how and why variables might be related.

In **deductive research**, you typically start with a theoretical framework that explains a phenomenon. The theory suggests mechanisms through which one factor influences another. Your hypotheses translate these theoretical expectations into testable predictions about specific variables in your study context {cite:p}`creswell2018research`.

For example, **principal-agent theory** suggests that when agents (such as local government officials) have better information than principals (such as national governments), and when their interests diverge, performance suffers. This theory would lead you to hypothesize that decentralization reforms that include strong accountability mechanisms will produce better service delivery outcomes than reforms without such mechanisms.

Hypotheses can also emerge from **existing empirical evidence**. If multiple studies in Latin American contexts have found that conditional cash transfers increase school attendance, you might hypothesize that similar programs will have similar effects in Southeast Asian contexts -- while recognizing that cultural and institutional differences may moderate the relationship.

The **purpose of hypotheses** is to test theory. When you test a hypothesis, you are not simply asking "is there a relationship?" but rather "does the relationship work in the way that theory predicts?" This is why hypotheses must specify direction and, often, mechanism.

### The null hypothesis

In statistical hypothesis testing, researchers work with two complementary hypotheses:

**Null hypothesis (H_0)**: States that no relationship exists between the variables, or that any observed relationship is due to chance.
- Example: "Fiscal decentralization has no effect on primary education outcomes."

**Alternative hypothesis (H_1 or H_a)**: States that a relationship does exist.
- Example: "Fiscal decentralization has a positive effect on primary education outcomes."

The logic of statistical testing is to evaluate the evidence **against** the null hypothesis. If your data provide strong evidence that the null hypothesis is unlikely to be true, you reject it in favor of the alternative hypothesis. If the evidence is weak, you fail to reject the null hypothesis -- though this does not prove it is true, only that you lack sufficient evidence to conclude otherwise.

This may seem backwards -- why not just test whether your prediction is true? The reason lies in the logic of scientific inference. It is easier to demonstrate that something is false than to prove it is true. By assuming no relationship exists (the null) and then showing this assumption is incompatible with your data, you build a stronger case for the alternative.

We will return to the statistical procedures for hypothesis testing in Chapter B.6. For now, what matters is understanding that when you formulate a hypothesis, you are implicitly setting up both a prediction (your hypothesis) and a benchmark of "no effect" (the null) against which to evaluate your evidence.

### Hypotheses and conceptual frameworks

In many studies, particularly deductive quantitative research, hypotheses are presented as part of a **conceptual framework** -- a diagram or narrative that shows the expected relationships between your key variables. The conceptual framework translates your theoretical framework into the specific variables you will measure and the relationships you will test.

Conceptual frameworks serve several purposes. They force you to think precisely about which variables matter and how they relate to each other. They help you identify **mediating variables** (variables that transmit an effect from independent to dependent variable) and **moderating variables** (variables that change the strength or direction of a relationship). They provide a visual summary that readers can grasp quickly. And they generate multiple specific hypotheses from a single overarching research question.

The example in the next section illustrates how a conceptual framework generates a set of related hypotheses.

## Example: decentralization and education outcomes

Imagine you are interested in whether fiscal decentralization improves educational outcomes in developing countries. Your research question might be: "How does fiscal decentralization affect primary education outcomes in Sub-Saharan Africa?"

Based on your review of theory and evidence, you develop the following reasoning:

**Theoretical foundation**: Decentralization theory suggests that when decision-making authority and resources are devolved to lower levels of government, services can be tailored to local needs and preferences, and local officials can be held more directly accountable to citizens. However, the effectiveness of decentralization depends on whether local governments have the **capacity** to use their authority and resources effectively. Without adequate capacity -- including trained personnel, management systems, and technical expertise -- decentralized resources may be wasted or misused {cite:p}`smoke2015rethinking, bardhan2002decentralization`.

**Empirical foundation**: Studies of decentralization in education have found mixed results. Some find improved outcomes; others find no effect or even negative effects. A key difference appears to be the level of local government capacity {cite:p}`galiani2008school, faguet2012decentralization`. Where capacity is strong, decentralization improves outcomes. Where capacity is weak, decentralization may worsen outcomes by overwhelming local officials.

**Conceptual framework**: Based on this theoretical and empirical foundation, you develop a conceptual framework with three key variables:

- **Independent variable (IV)**: Fiscal decentralization (measured by the percentage of education spending controlled by district rather than national government)
- **Mediating variable (M)**: Local government capacity (measured by indicators such as staff qualifications, management systems, technical support)
- **Dependent variable (DV)**: Primary education outcomes (measured by test scores, enrollment rates, completion rates)

:::{figure} /_static/figures/A.03.08.1.png
---
name: A.03.08.1
align: center
---
Linking fiscal decentralization to education outcomes.
:::

This conceptual framework generates **four specific hypotheses**:

**H1**: Fiscal decentralization has a positive direct relationship with primary education outcomes.
- This hypothesis tests whether decentralization improves outcomes independent of capacity effects.

**H2**: Fiscal decentralization has a positive relationship with local government capacity.
- This hypothesis tests whether decentralization itself builds capacity (through learning-by-doing, for example).

**H3**: Local government capacity has a positive relationship with primary education outcomes.
- This hypothesis tests whether capacity matters for outcomes, regardless of the level of decentralization.

**H4**: Local government capacity mediates the relationship between fiscal decentralization and primary education outcomes.
- This hypothesis tests whether the effect of decentralization on outcomes operates **through** capacity -- that is, whether decentralization improves outcomes primarily by building capacity, which in turn improves outcomes.

Notice how these four hypotheses work together. H1 tests the direct effect. H2 and H3 test the components of the mediation pathway. H4 tests the full mediation model. By testing all four, you can determine not just whether decentralization works, but **how** it works.

Also notice that these hypotheses are **based on review of theoretical and empirical literature**. You did not simply guess that these relationships might exist. You drew on decentralization theory and on empirical studies to develop plausible, grounded predictions.

Finally, notice that to test these hypotheses, you need **operational definitions** for each variable (as discussed in Section 6). "Fiscal decentralization" must become a measurable indicator -- perhaps the percentage of education budget controlled at district level. "Local government capacity" must become a composite measure of staff qualifications, systems, and resources. "Primary education outcomes" must be specified -- which outcomes, measured how? The movement from hypothesis to data collection requires operationalization.

:::{admonition} Multiple hypotheses from single question
:class: tip

A single research question often generates multiple related hypotheses. This is particularly true when you theorize that relationships involve mediating or moderating variables. Do not feel you must limit yourself to one hypothesis. Two to four related hypotheses are common in policy research. More than four may suggest your research question is too broad or your framework too complex for a single study.
:::

## Practice-based hypothesis development

The previous example illustrated hypothesis development from theory and literature. But many policy researchers work in organizational or program settings where research questions emerge from practice rather than academic literature. How do you develop hypotheses in such contexts?

{cite:t}`lipowski2008developing` offers practical guidance for **practitioner-researchers** -- people conducting research within organizations to solve real problems and improve programs. His approach recognizes that practice-based research faces different constraints and opportunities than purely academic research.

### Step 1: Ask interesting questions

Begin with your practice experience, not with data. If you are an experienced practitioner, identify aspects of your work that are unwieldy, problematic, or puzzling. Why do some programs work better than others? Why does implementation vary across sites? What factors explain differences in outcomes?

If you are new to the practice setting, question existing policies and procedures. "Why do we do it that way?" is often the start of valuable research. Good questions challenge perspectives rather than simply confirming them.

**Sources of interesting practice-based questions** include:

**Program evaluation**: Is the program reaching its intended population? Is it effective? Are there unintended consequences? Will effects be maintained after the program ends?

**Case studies and paradoxes**: How can we clarify relationships between factors? How can we reconcile conflicting findings? How do we explain exceptions to general patterns?

**Diagnostic strategies**: What is the frequency, intensity, and duration of the problem? What patterns, trends, or outliers do we observe?

**Quality improvement**: What creative approaches might improve processes or outcomes?

### Step 2: Select the best question

Not all interesting questions are researchable, at least not in your current context. {cite:t}`lipowski2008developing` recommends evaluating potential questions using the **"Four S's"**:

**Size (effect size)**: Will addressing this question have a meaningful impact? Is the potential effect large enough to matter?

**Scope (extent affected)**: How many people, sites, or units will be affected? Is the scope sufficient to justify the research effort?

**Scalability (expansion potential)**: If the research identifies an effective approach, can it be scaled up or replicated in other settings?

**Sustainability (long-term support)**: Will there be ongoing support and resources to implement findings? Are stakeholders committed to acting on results?

These criteria are particularly important for organizational research. You may be personally interested in a question, but if it fails the Four S's test, it may not be worth pursuing in a practice context. Research requires resources -- staff time, funding, stakeholder cooperation. Those resources should be invested where they can make a meaningful difference.

Additionally, **organizational buy-in is essential** for practice-based research to lead to change. This means:

- Holding formal meetings with decision-makers to discuss the research
- Identifying who will benefit from the findings
- Agreeing on logistics (data access, timelines, resources)
- Having administrators propose how they might respond to different possible findings

Without this groundwork, even the best research may gather dust on a shelf.

### Step 3: Transform the question into testable hypotheses

Once you have selected a question that is interesting, feasible, and organizationally supported, transform it into specific testable hypotheses.

**Practice-based hypotheses** should:

- Be **declarative predictions** based on your knowledge and experience
- Specify **variable relationships** clearly
- Be **operationalized** so you know how to measure each variable
- Be **limited in number** (Lipowski recommends maximum three hypotheses)

For example, suppose your question is: "Why do some refugee employment programs have higher job placement rates than others?" Through your practice experience and preliminary investigation, you identify peer mentoring as a potentially important factor. Your hypothesis might be:

**H1**: Refugee employment programs that include peer mentoring from previously resettled refugees have higher job placement rates than programs without peer mentoring.

To test this, you need to operationalize:
- "Peer mentoring": What counts as peer mentoring? How much mentoring? What qualifications for mentors?
- "Job placement rates": Placement in any job or sustainable employment? Measured at what time point?
- "Programs": Which programs will you compare? How will you ensure they are comparable except for mentoring component?

This operationalization process (covered in detail in Section 6) is essential for transforming hypotheses into research designs.

### When NOT to research

Importantly, {cite:t}`lipowski2008developing` identifies situations when you should **not** conduct research:

- **Inadequate resources**: If you lack time, funding, or access to necessary data
- **Low credibility or relevance**: If stakeholders do not see the question as important or do not trust the research process
- **Answer already known**: If existing evidence already answers your question adequately

In such situations, **it is better not to start than to produce poor quality research**. Poor research wastes resources, may mislead decision-making, and can damage the credibility of future research efforts. Sometimes the most responsible decision is to acknowledge that a question, however interesting, is not researchable in your current context.

### Fostering creativity in hypothesis development

How do you generate novel, interesting hypotheses rather than simply restating conventional wisdom? {cite:t}`lipowski2008developing` suggests that creativity in research requires:

- **Avoiding over-preparation**: Sometimes extensive reading can suppress fresh approaches. While you should review existing evidence, do not let it constrain your thinking about what might be possible in your specific context.

- **Seeking diverse influences**: Engage with sabbaticals, diverse interests outside your immediate field, introspection, and maintaining an open mind.

- **Applying disciplined thinking**: "Discoveries rely on solid logic, comparison talent, and disciplined mind" -- not luck or genius. Creativity in hypothesis development comes from systematic comparison and careful reasoning about mechanisms, not from random inspiration.

Finally, maintain a learning orientation. Hypotheses are predictions, not commitments. If your data do not support your hypotheses, this is not failure -- it is learning. **Unexpected results** create opportunities to revise theory, identify confounding factors, and deepen understanding. The goal is not to be proven right, but to learn what is true.

:::{admonition} Cannot prove hypotheses conclusively
:class: warning

An important principle in hypothesis testing: you can never **prove** a hypothesis conclusively. You can only demonstrate its utility in explaining your data in your specific context. Different contexts, different measures, different time periods may yield different results. This is why replication across multiple studies is important, and why you should be cautious about generalizing from single studies.
:::

:::{admonition} Your feedback is welcome!
:class: seealso no-audio
If you have criticism or advice after reading this section, please [share them with us](https://maastrichteducation.qualtrics.com/jfe/form/SV_1F97hKQXH0hamua?loc=Section%20A.03.08). All feedback is collected anonymously and is shared with the authors confidentially.
:::

