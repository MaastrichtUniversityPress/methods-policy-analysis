# The inference puzzle

## Opening scenario: the minister's dilemma

In early 2023, Nigeria's Minister of Youth and Sports Development faced a familiar challenge. Youth unemployment had become a critical policy concern, with reports suggesting that millions of young Nigerians struggled to find work. The ministry needed reliable data to design an effective employment program -- but which intervention would work best depended on understanding the current situation. How many young people were actually unemployed? What were their educational backgrounds? Where were they concentrated geographically? What barriers did they face?

The ideal solution would be straightforward: count every young person in Nigeria, record their employment status, and analyze the results. With Nigeria's youth population exceeding 60 million people, this census approach would provide complete information. The ministry would know the exact unemployment rate, down to the last percentage point.

But the ministry's budget told a different story. A comprehensive youth census would cost hundreds of millions of naira and take years to complete. By the time results arrived, the political window for action would have closed, and the situation on the ground would have changed. Instead, the ministry's statisticians proposed an alternative: survey a carefully selected sample of 5,000 young people across the country's six geopolitical zones.

This proposal immediately raised questions. How could 5,000 people tell us anything meaningful about 60 million? The sample represented less than 0.01% of the youth population. Could such a tiny fraction possibly provide reliable information? And even if 5,000 respondents could somehow represent 60 million young people, wouldn't the specific 5,000 people we happened to choose determine our results? If we surveyed a different 5,000 people next week, wouldn't we get completely different answers?

These questions strike at the heart of a fundamental puzzle in policy research.

## The fundamental challenge

The minister's dilemma reveals a tension that runs through all empirical policy research. We face three stubborn facts:

**First, we only ever have ONE sample.** When the ministry conducts its youth employment survey, the statisticians will select 5,000 respondents, collect their data, and calculate an unemployment rate. That single number -- perhaps 23.4% or 31.2% or 18.7% -- will inform major policy decisions. The ministry will not conduct the survey twice, or ten times, or a thousand times. There will be one survey, producing one estimate.

**Second, we need to know about the ENTIRE population.** The ministry's employment program must serve all young Nigerians, not just the 5,000 people who happened to participate in the survey. Policy decisions affect millions of lives. A job training program calibrated for the wrong unemployment rate will be too large or too small, wasting resources or leaving needs unmet. The stakes demand that we understand the population, not merely describe our sample.

**Third, every different sample would give different results.** If we selected 5,000 different young Nigerians next week, we would almost certainly calculate a different unemployment rate. Not drastically different, perhaps, but different nonetheless. Some samples would include more university graduates, others more school leavers. Some would capture more urban youth, others more rural respondents. Each sample's unique composition would produce a unique estimate.

This creates an apparent paradox: How can we make confident statements about an entire population based on a single sample, when we know that sample is just one of countless possible samples, each of which would give us a different answer?

The paradox runs deeper still. We can never directly verify our sample-based conclusions. We cannot check whether our survey's estimate of 23.4% unemployment accurately reflects the true population rate, because if we could measure the true population rate, we would not need the sample in the first place. We are forced to make inferences about something we can never directly observe, based on data we know would change if we collected it again tomorrow.

This is the **inference puzzle** that this chapter sets out to solve. The solution is neither obvious nor intuitive. It requires understanding why some samples tell us about populations while others mislead us, and how the mathematical laws of probability allow us to quantify our uncertainty when generalizing from the particular to the universal.

## Why inference is possible: a roadmap

If you find the inference puzzle troubling, you are in good company. The challenge of learning about populations from samples has occupied statisticians and philosophers for centuries {cite:p}`stigler1986history`. The fact that we now routinely make reliable inferences from samples to populations represents a genuine intellectual achievement, built on several key insights that we will develop throughout this chapter.

**Understanding what makes samples valid.** Not all samples are created equal. A survey of 5,000 young people who happen to live near the ministry's regional offices will not tell us about the population of all Nigerian youth. A poll of 5,000 people who voluntarily respond to a website questionnaire will not represent the broader population. The first requirement for inference is understanding **representativity** -- the properties that allow a sample to stand in for a population. We will see that representativity depends not on the sample being large, but on the sample being selected in a particular way: randomly, with known probabilities. This insight transforms sampling from an art into a science.

**Recognizing the laws that make inference possible.** The solution to the inference puzzle rests on two remarkable mathematical theorems. The **Law of Large Numbers** tells us that as we collect more data, our sample estimates get closer to the true population values. The **Central Limit Theorem** tells us that the distribution of sample means follows a predictable pattern -- specifically, a normal distribution -- even when the underlying data do not. These laws do not eliminate uncertainty, but they make uncertainty predictable and quantifiable. They allow us to say not merely "our estimate might be wrong," but "there is a 95% probability that our estimate is within 2.3 percentage points of the true value."

**Understanding sampling distributions.** The key conceptual leap is recognizing that our sample statistic -- the unemployment rate we calculate from our 5,000 respondents -- is itself a random variable. If we could conduct our survey many times, each time selecting a different random sample of 5,000 people, we would generate a distribution of unemployment rates. This theoretical distribution -- the **sampling distribution** -- has known mathematical properties. These properties allow us to reason from our single sample to the population, because we can determine how likely our particular sample result is under different assumptions about the population.

**Applying these insights to build confidence intervals and test hypotheses.** The concepts in this chapter provide the foundation for the practical statistical techniques we will explore in Chapters B.6 and B.7. **Confidence intervals** quantify the uncertainty in our estimates, allowing us to say "we estimate youth unemployment at 23.4%, with a 95% confidence interval from 21.1% to 25.7%." **Hypothesis tests** allow us to evaluate claims about populations, assessing whether observed sample differences likely reflect real population differences or merely chance variation. Both techniques depend entirely on understanding sampling distributions.

The path from puzzle to solution requires patience. We will build understanding step by step, moving from concrete examples to general principles, from intuition to formalization. By the end of this chapter, you will understand not merely how to calculate a confidence interval or interpret a *p*-value, but why these techniques work -- why inference from samples to populations is possible at all.

## The stakes for policy

The inference puzzle is not merely an abstract statistical concern. It lies at the heart of evidence-based policymaking.

Consider the decisions that depend on sample-based estimates. A health ministry designs a vaccination campaign based on disease prevalence estimates from sentinel surveillance sites, not comprehensive testing of every citizen. A central bank adjusts interest rates based on inflation rates calculated from a sample of prices in selected outlets, not every transaction in the economy. An education ministry allocates teacher training resources based on student performance data from a sample of schools, not universal testing in every classroom. A social protection program sets benefit levels based on poverty estimates from household surveys, not a census of every household's income.

In each case, policymakers must act on incomplete information. They cannot wait for perfect certainty -- the census that surveys everyone, the surveillance system that tests everyone. By the time such complete enumeration becomes available, the moment for action has passed. Effective policy requires making good decisions with limited information.

But "limited information" is not the same as "unreliable information." The challenge is distinguishing between estimates we can trust and estimates we cannot, between uncertainty we can quantify and uncertainty that makes conclusions impossible. A sample of 5,000 that accurately represents 60 million can provide a solid foundation for policy. A sample of 50,000 that systematically excludes certain groups can mislead catastrophically.

The concepts in this chapter equip you to make these distinctions. They allow you to evaluate whether a study's sample provides credible evidence for policy, to understand what confidence intervals tell us and what they hide, to recognize when sample size matters and when it does not. These are not merely technical skills. They are the core competencies that separate policy analysis based on wishful thinking from policy analysis grounded in honest engagement with evidence and uncertainty.

We begin by examining why we sample at all, and what alternatives exist.

:::{figure} /_static/figures/B.07.01.1.png
---
align: center
---
:::
