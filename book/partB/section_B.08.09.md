# Formulating hypotheses

Before we can test whether an effect exists, we must articulate precisely what we mean by "effect" and what we mean by "no effect." This formalization is the first step in hypothesis testing, and getting it right determines whether our analysis answers the question we actually care about.

## The null hypothesis ($H_0$)

The **null hypothesis** (denoted $H_0$, pronounced "H-naught") represents the status quo -- the assumption of "no effect," "no difference," or "business as usual." In hypothesis testing, the null hypothesis receives the benefit of the doubt. We assume it is true unless we find strong evidence to the contrary {cite:p}`diez2019openintro,caffo2015statistical`.

This may seem backwards at first. Why assume there is no effect when we are trying to demonstrate that an effect exists? The logic mirrors the presumption of innocence in criminal justice: just as a defendant is presumed innocent until proven guilty beyond reasonable doubt, the null hypothesis is presumed true until the data provide sufficient evidence to reject it {cite:p}`diez2019openintro`. The burden of proof falls on those claiming an effect exists, not on those skeptical of the claim.

### What the null hypothesis claims

In most cases, the null hypothesis asserts that:
- A parameter equals a specific value (often zero)
- Two groups have identical parameters
- A treatment has no effect
- An observed pattern occurred by chance alone

**Common formulations:**
- $H_0: \mu = 0$ (the population mean equals zero)
- $H_0: \mu_1 = \mu_2$ (two population means are equal)
- $H_0: \mu_{\text{treatment}} = \mu_{\text{control}}$ (treatment and control groups have the same outcome)
- $H_0: p = 0.50$ (the population proportion equals 50%)

Notice that each formulation specifies a precise value or relationship. The null hypothesis is always an equality ($=$, $\geq$, or $\leq$), never a range. This precision is essential because we need a specific claim to test against the data.

### Why "no effect" gets the benefit of the doubt

Science proceeds by attempting to falsify claims, not by proving them true. We can never prove that a treatment works in all contexts for all people. But we can demonstrate that assuming "no effect" leads to outcomes so improbable that we reject that assumption. This is the logic of falsification that underlies hypothesis testing {cite:p}`popper1959logic`.

Consider a policy proposal to implement school feeding programs to improve student attendance. The skeptical position -- and the one that requires less evidence -- is that feeding programs make no difference. The reformer advocating for the program must demonstrate that the data are inconsistent with "no difference." Only after such demonstration does the burden shift.

This conservative approach protects against wasting resources on ineffective programs, overreacting to random fluctuations, or implementing policies based on insufficient evidence. It is not cynicism; it is scientific caution.

## The alternative hypothesis ($H_a$)

The **alternative hypothesis** (denoted $H_a$ or $H_1$) represents the research claim -- what we want to demonstrate. This is the hypothesis that an effect exists, that groups differ, that a relationship holds {cite:p}`diez2019openintro,caffo2015statistical`.

The alternative hypothesis requires strong evidence before we accept it. Where the null hypothesis assumes continuity with existing knowledge, the alternative hypothesis asserts something new that demands justification.

### Directional vs non-directional alternatives

Alternative hypotheses come in two forms, depending on whether we specify the direction of the effect.

**Two-tailed (non-directional) alternatives** claim that a difference exists without specifying its sign:
- $H_a: \mu \neq 0$ (the mean is not zero, but we do not specify whether positive or negative)
- $H_a: \mu_1 \neq \mu_2$ (the two means differ, but we do not specify which is larger)

Two-tailed tests are more conservative. They require stronger evidence to reject the null because we must guard against effects in either direction.

**One-tailed (directional) alternatives** specify the direction of the effect:
- $H_a: \mu > 0$ (the mean is positive)
- $H_a: \mu_1 > \mu_2$ (the first mean exceeds the second)
- $H_a: \mu_{\text{treatment}} < \mu_{\text{control}}$ (treatment reduces the outcome relative to control)

One-tailed tests are more powerful for detecting effects in the hypothesized direction, but they cannot detect effects in the opposite direction. Use them only when you have strong theoretical or practical reasons to care about effects in one direction only.

**When to use each:**

Use a **two-tailed test** (the default) when:
- You care about differences in either direction
- The research question is exploratory
- Theory does not predict a specific direction
- You want to be conservative

Use a **one-tailed test** only when:
- Theory strongly predicts a specific direction
- Effects in one direction are meaningful while effects in the other direction are not
- You can justify ignoring effects in the opposite direction

For example, if testing whether a new vaccine is more effective than an existing one, a one-tailed test makes sense: we only adopt the new vaccine if it is better, not if it is worse. But if testing whether a microfinance program affects household income, a two-tailed test is appropriate because both positive effects (income gains) and negative effects (debt burdens reducing income) are policy-relevant.

### From research questions to formal hypotheses

Formulating good hypotheses requires translating policy questions into testable statistical claims. This translation involves three steps:

**Step 1: Identify the parameter of interest**
What population characteristic answers your research question? Common parameters include means ($\mu$), proportions ($p$), differences between means $(\mu_1 - \mu_2)$, and differences between proportions $(p_1 - p_2)$.

**Step 2: Specify the null value**
What value of this parameter represents "no effect" or the status quo? Often this is zero (no difference) or a specific benchmark value.

**Step 3: Determine directionality**
Do you care about effects in one direction only, or in both directions?

Let's apply these steps to policy-relevant questions:

**Research question:** Does conditional cash transfer participation increase primary school completion rates in rural Uganda?

- Parameter: p_CCT - p_control (difference in completion proportions)
- Null value: 0 (no difference)
- Direction: Increase only (one-tailed right)
- **Hypotheses:**
  - $H_0: p_{\text{CCT}} \leq p_{\text{control}}$ (CCT completion rate no higher than control)
  - $H_a: p_{\text{CCT}} > p_{\text{control}}$ (CCT increases completion rate)

**Research question:** Do vaccination rates differ between urban and rural areas in Nigeria?

- Parameter: p_urban - p_rural (difference in vaccination proportions)
- Null value: 0 (no difference)
- Direction: Either (two-tailed)
- **Hypotheses:**
  - $H_0: p_{\text{urban}} = p_{\text{rural}}$ (vaccination rates are equal)
  - $H_a: p_{\text{urban}} \neq p_{\text{rural}}$ (vaccination rates differ)

**Research question:** Is mean household expenditure in Tanzania below the poverty line threshold of 50,000 Tanzanian shillings per month?

- Parameter: $\mu$ (mean monthly household expenditure)
- Null value: 50,000 (poverty threshold)
- Direction: Below only (one-tailed left)
- **Hypotheses:**
  - $H_0: \mu \geq 50{,}000$ (mean expenditure at or above threshold)
  - $H_a: \mu < 50{,}000$ (mean expenditure below poverty line)

Notice that in each case, the null hypothesis includes an equality. This is required because hypothesis testing calculates probabilities under the assumption that $H_0$ is exactly true, not approximately true.

## Application: formulating hypotheses for the Remdesivir trial

Let's return to the motivating example from section 8: the clinical trial testing whether Remdesivir reduces recovery time for COVID-19 patients {cite:p}`beigel2020remdesivir`.

**Research context:** During the COVID-19 pandemic, researchers urgently needed treatments to reduce disease severity. Remdesivir, an antiviral medication, showed promise in early studies. A randomized controlled trial compared recovery times between patients receiving Remdesivir (treatment group) and those receiving a placebo (control group).

**Research question:** Does Remdesivir reduce recovery time compared to placebo?

The outcome of interest is recovery time (days). Let $\mu_{\text{treatment}}$ represent mean recovery time for patients receiving Remdesivir, and $\mu_{\text{control}}$ represent mean recovery time for the placebo group.

**Directional consideration:** The researchers care specifically about whether Remdesivir improves outcomes (reduces recovery time). They are not interested in whether it worsens outcomes -- if the drug makes patients worse, they would not use it regardless of statistical significance. This suggests a one-tailed test.

**Formal hypotheses:**
- $H_0: \mu_{\text{treatment}} \geq \mu_{\text{control}}$ (Remdesivir recovery time is no shorter than placebo)
- $H_a: \mu_{\text{treatment}} < \mu_{\text{control}}$ (Remdesivir reduces recovery time)

Equivalently, we could formulate this in terms of the difference:
- $H_0: \mu_{\text{treatment}} - \mu_{\text{control}} \geq 0$ (difference is zero or positive)
- $H_a: \mu_{\text{treatment}} - \mu_{\text{control}} < 0$ (difference is negative, meaning shorter recovery)

**Observed data:** The trial found that the treatment group had a median recovery time of 10 days compared to 15 days in the placebo group. The test yielded $p < 0.001$, leading researchers to reject $H_0$ and conclude that Remdesivir significantly reduces recovery time.

**Policy consequence:** Based on this statistical evidence, the U.S. Food and Drug Administration issued emergency use authorization for Remdesivir, making it available to hospitalized COVID-19 patients. The hypothesis test informed a high-stakes policy decision affecting millions of patients.

### A critical nuance: "no difference" is rarely literally true

Here is a subtle but important point: the null hypothesis of "no effect" is rarely, if ever, exactly true in the real world. Consider the Remdesivir example. Is it plausible that an antiviral medication has literally zero effect on recovery time -- not shortening it by even 0.001 days, on average?

Almost certainly not. If we had infinite sample size and perfect measurement, we would detect some difference, even if trivial. The medication has some biological effect, however small.

So what are we really testing? We are testing whether the effect is **large enough** to be detected above the noise of sampling variability, given our sample size. A non-significant result does not mean "no effect exists." It means "we lack sufficient evidence to conclude an effect exists, given our data."

This is why precise language matters:
- ✓ "We reject the null hypothesis of no difference"
- ✓ "The data provide insufficient evidence to reject the null hypothesis"
- ❌ "We accept the null hypothesis"
- ❌ "We proved there is no effect"

The null hypothesis serves as a benchmark for comparison, not as a claim we believe to be literally true. Keep this in mind as we proceed to calculate *p*-values and make decisions about rejecting or failing to reject $H_0$.

## Examples from policy evaluation

Let's practice formulating hypotheses for several policy-relevant scenarios. For each, identify the parameter, null value, directionality, and formal hypotheses.

### Example 1: Teacher training program in Kenya

**Context:** A program provides intensive pedagogical training to primary school teachers in Kenya. Evaluators compare student test scores in classrooms with trained teachers to scores in classrooms with untrained teachers.

**Research question:** Does teacher training improve student test scores?

**Parameter:** $\mu_{\text{trained}} - \mu_{\text{control}}$ (difference in mean test scores)

**Hypotheses:**
- $H_0: \mu_{\text{trained}} \leq \mu_{\text{control}}$ (training produces no improvement)
- $H_a: \mu_{\text{trained}} > \mu_{\text{control}}$ (training increases test scores)

**Directionality:** One-tailed right (we care whether training helps, not whether it harms)

### Example 2: Iron supplementation and anemia in Bangladesh

**Context:** Anemia prevalence among women of reproductive age is high in Bangladesh. Health officials want to know whether current anemia rates differ from the 40% prevalence documented five years ago, to assess whether recent interventions are having any impact.

**Research question:** Has anemia prevalence among women of reproductive age in Bangladesh changed from the 40% level documented five years ago?

**Parameter:** $p$ (current population proportion with anemia)

**Hypotheses:**
- $H_0: p = 0.40$ (prevalence unchanged)
- $H_a: p \neq 0.40$ (prevalence has changed)

**Directionality:** Two-tailed (change in either direction is policy-relevant; we want to know if interventions helped, but we also want to know if the situation worsened)

### Example 3: School feeding programs and attendance

**Context:** LSMS data from Tanzania include information on school attendance and household participation in school feeding programs. Analysts want to test whether children in households that participate in feeding programs have higher attendance rates.

**Research question:** Do children in households participating in school feeding programs attend school more regularly than children in non-participating households?

**Parameter:** $\mu_{\text{feeding}} - \mu_{\text{control}}$ (difference in mean days attended per month)

**Hypotheses:**
- $H_0: \mu_{\text{feeding}} \leq \mu_{\text{control}}$ (feeding programs do not increase attendance)
- $H_a: \mu_{\text{feeding}} > \mu_{\text{control}}$ (feeding programs increase attendance)

**Directionality:** One-tailed right (policy interest is in whether programs improve attendance)

**Note:** This is an observational comparison, not an experiment. Even if we reject $H_0$, we cannot conclude that feeding programs cause higher attendance without addressing potential confounding. Families who participate may differ systematically from those who do not. This limitation does not affect how we formulate hypotheses, but it profoundly affects how we interpret results. We will return to this in Part D when discussing causal inference.

### Example 4: Vaccine hesitancy across regions

**Context:** Public health officials in Ghana compare vaccine acceptance rates between the Greater Accra region and the Northern region to target communication campaigns.

**Research question:** Do vaccine acceptance rates differ between Greater Accra and Northern regions?

**Parameter:** p_Accra - p_Northern (difference in acceptance proportions)

**Hypotheses:**
- $H_0: p_{\text{Accra}} = p_{\text{Northern}}$ (acceptance rates are equal)
- $H_a: p_{\text{Accra}} \neq p_{\text{Northern}}$ (acceptance rates differ)

**Directionality:** Two-tailed (no theoretical reason to expect one region to be higher; we want to detect differences in either direction)

### Common patterns

Notice several patterns across these examples:

1. **Intervention evaluation** (teacher training, feeding programs): One-tailed tests, because policy interest is in whether programs improve outcomes
2. **Monitoring trends** (anemia prevalence): Two-tailed tests, because changes in either direction inform policy
3. **Group comparisons** (regional vaccine rates): Two-tailed tests, because we have no strong prior expectation about direction
4. **Threshold testing** (poverty line example earlier): One-tailed tests, because we care about falling above or below a specific value

The choice between one-tailed and two-tailed tests should follow from the research question and policy context, not from the desire to achieve statistical significance more easily. If you find yourself choosing a one-tailed test solely because it makes *p*-values smaller, stop and reconsider.

---

:::{figure} /_static/figures/B.08.09.1.png
---
align: center
---
:::

---

:::{admonition} Checklist: Formulating hypotheses
:class: warning

Before proceeding to data analysis, verify:

- [ ] You have identified the parameter that answers your research question
- [ ] The null hypothesis specifies an equality ($=$, $\geq$, or $\leq$)
- [ ] The alternative hypothesis reflects what you want to demonstrate
- [ ] Your choice of one-tailed vs two-tailed is justified by the research context
- [ ] Both hypotheses are stated using formal notation ($\mu$, $p$, etc.) with subscripts if comparing groups
- [ ] You can explain the hypotheses in plain language to a non-statistician
- [ ] You understand that rejecting $H_0$ does not prove $H_a$ true, only that the data are inconsistent with $H_0$
:::

