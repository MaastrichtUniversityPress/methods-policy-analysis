# Confidence intervals: the uncertainty problem

## Real-world high stakes

In 2019, Tanzania's government faced a critical decision: should they expand the Productive Social Safety Net program to additional regions? The program provided cash transfers to approximately 1.1 million extremely poor households, but survey data suggested poverty rates had changed since the program's design. The National Bureau of Statistics reported that 26.4% of the population lived below the national poverty line based on their Household Budget Survey, a sample of roughly 9'000 households representing a nation of over 60 million people {cite:p}`worldbank2019tanzania`.

The policy stakes were enormous. Expanding coverage too broadly would strain the national budget, diverting resources from other development priorities. Expanding too narrowly would leave vulnerable households without support, potentially violating the government's commitment to leaving no one behind. The difference between a poverty rate of 24% and 28% -- a seemingly small range -- translated to approximately 2.4 million people and billions of Tanzanian shillings in program costs.

But here was the problem: the reported poverty rate of 26.4% came from a sample, not a complete count of every household in Tanzania. The government statisticians knew the true poverty rate was probably close to 26.4%, but it was almost certainly not exactly 26.4%. How much uncertainty surrounded this estimate? Was the true rate more likely 25% or 30%? Could it be as low as 22% or as high as 31%? Without quantifying this uncertainty, policymakers had no way to assess the risk of their decisions.

This scenario illustrates the central challenge of statistical inference in policy work: we have sample data and need to draw conclusions about populations, but every estimate carries uncertainty. A single number -- a **point estimate** like "26.4% poverty rate" -- tells us our best guess but reveals nothing about how confident we should be in that guess. For policymakers allocating scarce resources, this missing information about uncertainty can mean the difference between effective targeting and costly mistakes.

:::{figure} /_static/figures/B.08.01.1.png
---
align: center
---
:::

## The core challenge

The Tanzania poverty example reveals a problem that pervades all quantitative policy analysis: we rarely observe entire populations. Instead, we collect data from samples and use those samples to estimate population parameters. A sample mean ($\bar{x}$) gives us our best single estimate of the population mean ($\mu$), but it is just that -- a single estimate from one particular sample.

If Tanzanian statisticians drew a different random sample of 9'000 households, they would almost certainly get a different poverty rate. Perhaps 26.1%, or 26.8%, or 25.9%. This is not because anyone made mistakes or because the surveys are unreliable. It is simply the nature of sampling: different samples from the same population will produce different statistics. We explored this phenomenon in Chapter B.5 when we introduced sampling distributions and the Central Limit Theorem.

The question we now face is: **how do we express and communicate the uncertainty in our estimates?**

This chapter introduces two complementary approaches to answering this question:

**Confidence intervals** provide a range of plausible values for the population parameter. Instead of saying "the poverty rate is 26.4%," we might say "we are 95% confident the poverty rate is between 25.1% and 27.7%." This range acknowledges our uncertainty while still providing useful information for policy decisions.

**Hypothesis tests** help us make formal decisions about specific claims. If the government wanted to know whether poverty had declined since the previous survey (which found 28.2%), hypothesis testing provides a framework for deciding whether the observed difference represents a real change or merely sampling variation.

Both approaches rely on the same statistical foundations we developed in Chapter B.5: the sampling distribution, the standard error (SE), and the t-distribution. Both acknowledge a fundamental truth of statistical inference: we can never be completely certain about population parameters based on sample data, but we can quantify our uncertainty and make informed decisions despite it.

