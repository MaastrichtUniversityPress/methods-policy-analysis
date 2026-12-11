# Foundations of probability

Before we can fully understand how sampling distributions enable statistical inference, we need to establish some essential concepts from probability theory. This section provides the foundation you'll need to grasp why the Central Limit Theorem works and how we can make confident statements about populations based on samples. While probability theory is a vast field with many applications, we focus here on the specific concepts most relevant to understanding sampling distributions and statistical inference.

:::{admonition}
:class: note
This section can be read as an integrated part of the chapter or consulted as needed if you already have familiarity with basic probability concepts. If you want more depth on any topic, {cite:t}`smith2015essential` Chapter 4 provides comprehensive treatment with additional examples and exercises.
:::

## Why probability matters for policy research

The French mathematician Pierre-Simon Laplace wrote in the early 1800s: "The most important questions of life are, for the most part, really only problems of probability" {cite:p}`laplace1814essai`. For policy researchers and practitioners, this observation rings especially true. Policy decisions are rarely made with complete certainty -- they require acting under uncertainty, weighing risks, and making the best choice given incomplete information.

Consider some common policy applications where probability plays a central role:

**Risk assessment and insurance**. Governments and international organizations must assess risks to design social protection programs. What is the probability a smallholder farmer in Tanzania will experience a drought severe enough to threaten food security? How should agricultural insurance programs set premiums and payouts? These questions require translating uncertainty into specific probabilities.

**Program evaluation**. When assessing whether a skills training program reduces youth unemployment, we cannot be absolutely certain about the program's effect. Instead, we estimate the probability that any observed reduction in unemployment is due to the program rather than chance or other factors.

**Medical and public health decisions**. A positive malaria rapid diagnostic test does not guarantee a patient has malaria. A negative result does not guarantee they do not. Understanding the probabilities -- how often tests correctly identify cases, how often they produce false results -- is essential for effective treatment protocols and resource allocation.

**Infrastructure planning**. Engineers designing flood protection systems in Bangladesh cannot prevent all floods. Instead, they design for specific probability levels -- protecting against floods expected once every 20 years, or once every 100 years, depending on resources and risk tolerance.

Probabilities do more than quantify uncertainty. They provide a common language that prevents dangerous miscommunication. When a doctor tells a patient a treatment is "likely" to work, what does that mean? Research has shown that when physicians were asked to assign a numerical probability to the word "likely," their answers ranged from 20% to 95% {cite:p}`smith2015essential`. Using explicit probabilities -- "this treatment has a 75% success rate" -- eliminates this ambiguity.

For policy researchers, probability serves another crucial function: it is the foundation for understanding how we can learn about entire populations from limited samples. The rest of this chapter builds on probability concepts to show why statistical inference is possible at all.

## Three approaches to probability

There is not one single way to determine probabilities. Different situations call for different approaches. Understanding when to use each approach is essential for sound policy analysis.

### Equally likely outcomes

When outcomes have physical symmetry or are defined to be fair, we can calculate probabilities by counting equally likely possibilities.

**When to use this approach**: Games of chance (fair coins, dice, lottery draws) or situations designed to ensure equal probabilities (random number generators, simple random sampling from a list).

**How it works**: If there are $n$ equally likely outcomes and we are interested in $m$ of them, the probability is $m/n$.

**Example**: A fair six-sided die has six equally likely outcomes. The probability of rolling a four is $1/6 \approx 0.167$. The probability of rolling an even number (two, four, or six) is 3/6 = 0.5.

**Policy example**: In a lottery to allocate limited agricultural extension services to villages, if all 100 villages have equal probability of selection and 20 will be chosen, each village has a 20/100 = 0.20 probability of selection.

**Important tool**: Probability trees help count complex outcomes correctly. They are especially useful when outcomes occur in sequence -- for example, drawing cards without replacement or multi-stage sampling designs.

**Caution**: Outcomes are not always equally likely even when they seem like they should be. In the 18th century, the mathematician Jean d'Alembert incorrectly argued that when flipping two coins, there are three equally likely outcomes: zero heads, one head, or two heads. In fact, "one head" is twice as likely as the others because it can happen two ways (head-tail or tail-head) {cite:p}`smith2015essential`.

### Long-run frequencies

When we have historical data on repeated events, we can estimate probabilities from observed frequencies.

**When to use this approach**: Events that occur repeatedly and can be tracked over time -- insurance claims, equipment failures, disease incidence, weather patterns.

**How it works**: If an outcome occurred $m$ times in $n$ observations, we estimate the probability as approximately $m/n$ (when $n$ is large).

**Example**: Health records show that among 10'000 patients tested at rural clinics in Uganda, 1'200 tested positive for malaria. We estimate the probability that a patient at these clinics has malaria at approximately 1'200/10'000 = 0.12 or 12%.

**Policy example**: Traffic accident data show that a particular rural road in Malawi experienced 45 serious accidents over the past five years (260 weeks). A transport ministry might estimate the probability of a serious accident in any given week as approximately $45/260 \approx 0.173$. This estimate could inform decisions about road improvements or increased traffic enforcement.

**Historical note**: In the 1870s, an English engineer named William Jaggers used long-run frequency observation to identify biased roulette wheels at Monte Carlo casino. By tracking thousands of spins, he identified wheels where certain numbers came up more often than the expected 1/37 probability. He won the equivalent of six million US dollars in today's currency before the casino replaced the wheels {cite:p}`smith2015essential`.

The long-run frequency approach is especially common in public health and social policy research, where we often have extensive historical data but cannot assume outcomes are equally likely.

### Subjective probabilities

Some important events cannot be analyzed through symmetry or long-run frequencies. They are essentially unique -- they happen only once, or circumstances change too much to treat historical frequencies as reliable guides to the future.

**When to use this approach**: Unique policy decisions, unprecedented events, or situations where the context is changing too rapidly for historical data to be reliable.

**How it works**: Experts assess probability based on available information, relevant comparisons, and informed judgment. Different experts may arrive at different probabilities, reflecting different information or interpretations.

**Examples**: What is the probability a new peace agreement will hold for five years? What is the probability a proposed constitutional amendment will pass? What is the probability a pilot microcredit program will scale successfully nationwide?

**Value for policy**: Even when we cannot calculate exact probabilities, systematic probability assessment forces clearer thinking than vague language. Comparing "there is a 30% chance this policy succeeds" with "there is a 70% chance this policy fails" can sharpen decision-making, even if the numbers are subjective estimates.

**Bayesian methods**: Subjective probabilities can be updated systematically as new information arrives. If expert judgment initially assigns 40% probability to program success, but early pilot results are positive, Bayesian methods provide a formal way to update this to a higher probability. This approach is increasingly used in policy evaluation and adaptive program management {cite:p}`gelman2013bayesian`.

**Important note**: All three approaches can be valid. Sound policy analysis requires recognizing which approach fits the situation at hand. We will use all three as we build toward understanding sampling distributions.

## Essential probability rules

Several fundamental rules govern how probabilities combine and relate to each other. We present the rules most essential for understanding sampling distributions, with brief examples. For comprehensive treatment with additional examples and exercises, see {cite:t}`smith2015essential` Chapter 4.

### Conditional probability

Often we want to know the probability of one event given that another event has occurred. This is called **conditional probability**.

**Notation and definition**: We write P[B|A] as "the probability of B given A" or "the probability of B conditional on A." The formal definition is:

$$P[B|A] = \frac{P[A \text{ and } B]}{P[A]}$$

**Critical insight**: P[B|A] is generally not equal to P[A|B]. Confusing these two is one of the most common and consequential errors in interpreting evidence.

### The medical testing paradox

The difference between P[B|A] and P[A|B] is not just a mathematical technicality -- it has profound practical implications. Consider diagnostic testing for tuberculosis (TB), a major public health challenge in many LSMS countries.

**Scenario**: A patient in Nigeria visits a clinic with a persistent cough. The doctor orders a rapid TB test. The test has good accuracy:

- If a patient truly has TB, the test correctly returns positive 85% of the time (we say the test has 85% *sensitivity*)
- If a patient does not have TB, the test correctly returns negative 90% of the time (we say the test has 90% *specificity*)

Based on local disease surveillance, approximately 2% of patients with persistent cough who visit this clinic actually have TB.

The test comes back positive. What is the probability the patient actually has TB?

**Common error**: Most people, including many medical professionals, answer approximately 80% to 85% -- similar to the test's accuracy rates. After all, the test is 85% accurate for TB patients, so a positive result should mean about 85% chance of TB.

**The correct answer**: Only about 15%.

How can this be? The error lies in confusing P[positive test | has TB] with P[has TB | positive test]. What we know is:

- P[positive test | has TB] = 0.85 (the sensitivity)
- P[negative test | no TB] = 0.90 (the specificity)

What we want is: P[has TB | positive test]

These are not the same probability. To find the correct answer, we can use a **contingency table** (sometimes called a cross-tabulation or two-way table). This approach is often clearer than applying formulas.

**Imagine 10'000 patients with persistent cough:**

- 2% (200 patients) actually have TB
- 98% (9'800 patients) do not have TB

**Among the 200 who have TB:**

- 85% (170 patients) test positive (true positives)
- 15% (30 patients) test negative (false negatives)

**Among the 9'800 who do not have TB:**

- 10% (980 patients) test positive (false positives)
- 90% (8'820 patients) test negative (true negatives)

We can organize this in a contingency table:

|                  | Has TB | No TB  | Total   |
|------------------|--------|--------|---------|
| Test positive    | 170    | 980    | 1'150   |
| Test negative    | 30     | 8'820  | 8'850   |
| **Total**        | **200**| **9'800**| **10'000** |

**Placeholder for Figure 4.1**: Contingency table for TB testing example, formatted as a visual with shaded cells highlighting the key numbers (170 true positives and 980 false positives among the 1'150 total positive tests).

Now the answer becomes clear. There are 1'150 positive tests total. Of these, only 170 are true positives (patients who actually have TB). Therefore:

$$P[\text{has TB | positive test}] = \frac{170}{1{,}150} \approx 0.148 \text{ or } 15\%$$

Despite the test's good accuracy, a positive result means only about 15% probability the patient has TB. The other 85% of positive tests are false alarms.

**Why this happens**: TB is relatively rare (only 2% prevalence). Even though the test rarely gives false positives (only 10% of healthy patients), there are so many healthy patients that the absolute number of false positives (980) swamps the true positives (170).

**Policy implications**: This is not an argument against testing -- the test does provide valuable information. Before the test, we estimated 2% probability the patient has TB. After a positive test, we update this to 15% -- a substantial increase that might warrant further testing or precautionary treatment. The key is understanding what the test result actually tells us.

This pattern appears throughout policy analysis:

- Fraud detection systems with 95% accuracy can still produce mostly false alarms if fraud is rare
- Early warning systems for drought or famine face similar challenges
- Background checks for security screening must account for base rates of actual threats

**The general lesson**: When interpreting any diagnostic test, screening tool, or predictive model, we must consider not just the tool's accuracy but also the baseline probability (the *prior probability* or *base rate*) of what we are trying to detect.

### Independence

Two events are **independent** if knowing one occurred does not change the probability of the other. Formally, A and B are independent if:

$$P[B|A] = P[B]$$

In other words, learning that A happened does not change our assessment of how likely B is.

**Examples of independent events**:
- Successive coin flips (assuming a fair coin)
- Random sampling with replacement from a large population
- Whether it rains in Nairobi today and whether it rains in Bangkok today (for the most part)

**Examples of non-independent events**:
- A student's score on a midterm exam and their score on the final exam (both are influenced by the student's ability and study habits)
- Whether a household is poor and whether children in that household are malnourished (poverty and malnutrition are correlated)
- Whether it rains today and whether it rains tomorrow in the same location (weather patterns persist)

### The law of averages fallacy

A common misunderstanding of independence leads to the **law of averages fallacy** -- the mistaken belief that random outcomes must "balance out" to produce exactly equal frequencies.

**The fallacy**: Thinking that after a string of unusual outcomes, the opposite outcome becomes more likely to restore balance.

**Why it is wrong**: If events are truly independent, past outcomes do not affect future probabilities. The Law of Large Numbers says that the *percentage* approaches the true probability, not that imbalances are somehow "corrected."

**Famous example**: On August 18, 1913, at the Monte Carlo casino in Monaco, the roulette ball landed on black 26 times in a row {cite:p}`smith2015essential`. Bettors lost millions betting on red, convinced that red was "due" because black had come up so many times. But each spin of a fair wheel is independent -- the probability of red remained approximately 18/37 on every spin, regardless of what had come before.

**Sports fallacies**: Coaches sometimes rest players who are "on a hot streak," believing the streak cannot continue. Conversely, commentators say a player who has not scored recently is "due for a hit." If performance on each play is independent (a debatable assumption in sports), both beliefs are wrong {cite:p}`smith2015essential`.

**Policy applications**: Similar fallacious reasoning can affect policy decisions. For example, "We have had three years of good rains, so drought is now more likely" confuses long-run frequencies with short-run patterns. If annual rainfall is approximately independent from year to year (often a reasonable approximation), past years do not make drought more or less likely this year.

**The key insight**: In independent trials, the Law of Large Numbers says percentages converge to probabilities. It does not say that an unusual run of outcomes will be "balanced" by opposite outcomes. After 26 blacks on a roulette wheel, the expected number of blacks in the next 26 spins is still $26 \times (18/37) \approx 13$, not zero.

### Other essential rules

We briefly note other probability rules that will be useful for understanding sampling distributions:

**The multiplication rule**: For independent events A and B,
$$P[A \text{ and } B] = P[A] \times P[B]$$

This extends to multiple independent events. For example, the probability of three successive heads when flipping a fair coin is $(1/2) \times (1/2) \times (1/2) = 1/8$.

**The addition rule**: For any events A and B,
$$P[A \text{ or } B] = P[A] + P[B] - P[A \text{ and } B]$$

The subtraction is necessary to avoid double-counting cases where both A and B occur. If A and B are mutually exclusive (they cannot both happen), then P[A and B] = 0, and the formula simplifies to P[A or B] = P[A] + P[B].

**The subtraction rule**:
$$P[\text{not } A] = 1 - P[A]$$

This is often the easiest way to calculate probabilities. For example, to find the probability of at least one head in four coin flips, it is easier to calculate $1 - P[\text{no heads}] = 1 - (1/2)^4 = 1 - 1/16 = 15/16$.

## Expected value and variance

The final probability concepts we need are **expected value** and **variance**. These connect probability distributions to the sample means and standard deviations we have been working with in earlier chapters.

### Expected value

The **expected value** (also called the *expectation* or *mean*) of a random variable $X$ is the long-run average value we would observe if we repeated an experiment many times.

**For a discrete random variable**, if $X$ can take values $X_1$, $X_2$, ..., $X_k$ with probabilities $P[X_1]$, $P[X_2]$, ..., $P[X_k]$, then:

$$E[X] = \mu = \sum_{i=1}^{k} X_i \cdot P[X_i]$$

We multiply each possible value by its probability and sum the results.

**Simple example**: Roll a fair six-sided die. The expected value is:

$$E[X] = 1 \cdot \frac{1}{6} + 2 \cdot \frac{1}{6} + 3 \cdot \frac{1}{6} + 4 \cdot \frac{1}{6} + 5 \cdot \frac{1}{6} + 6 \cdot \frac{1}{6} = 3.5$$

Notice that 3.5 is not a possible outcome. The expected value is not the "expected" result in the everyday sense of the word -- it is the long-run average.

**Important clarification**: The expected value is not necessarily the most likely value. Consider flipping three fair coins and counting heads. The expected value is E[heads] = 1.5, but 1.5 heads is impossible. The most likely outcomes are one head or two heads (each with probability 3/8 = 0.375), while zero and three heads are less likely (each with probability 1/8 = 0.125).

**Policy example**: An agricultural development program is considering whether to provide drought insurance to smallholder farmers. Based on historical data, there is a 20% probability of drought severe enough to destroy crops. If drought occurs, a farmer loses 50'000 shillings in crop value. The expected loss is:

$$E[\text{loss}] = 50{,}000 \times 0.20 + 0 \times 0.80 = 10{,}000 \text{ shillings}$$

This expected value helps determine a fair insurance premium. Over many farmers and many years, the insurance program would expect to pay out approximately 10'000 shillings per farmer per year on average.

### Variance and standard deviation

Expected value tells us the center of a probability distribution. **Variance** tells us how spread out the distribution is.

**For a discrete random variable**, the variance is:

$$\sigma^2 = \text{Var}[X] = E[(X - \mu)^2] = \sum_{i=1}^{k} (X_i - \mu)^2 \cdot P[X_i]$$

This is the expected value of the squared deviations from the mean. We square the deviations to prevent positive and negative deviations from canceling out.

The **standard deviation** is simply:

$$\sigma = \sqrt{\sigma^2}$$

Taking the square root returns us to the original units of measurement, making the standard deviation easier to interpret.

**Connection to sampling**: These population parameters ($\mu$ and $\sigma$) are exactly what we estimate when we calculate sample statistics ($\bar{x}$ and $s$) from data. The key difference:

- $\mu$ and $\sigma$ describe the entire population's probability distribution (usually unknown)
- $\bar{x}$ and $s$ are calculated from a sample (what we actually observe)

This distinction between population parameters and sample statistics is fundamental to statistical inference. In the coming sections, we will see how the sample mean $\bar{x}$ has its own probability distribution (the sampling distribution), which has mean $\mu$ and standard deviation $\sigma/\sqrt{n}$. Understanding expected value and variance at the population level prepares us to understand the behavior of sample statistics.

