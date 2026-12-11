# The Law of Large Numbers

We have established that different random samples from the same population yield different sample means. We have seen this sampling variation in the "axe murderer" thought experiment (section 5) and we understand that it is not a mistake but the natural consequence of random selection. This raises a fundamental question: If every sample gives a different answer, why should we trust any of them? How can we make inferences about a population from a single sample if that sample is just one possibility among many?

The answer lies in two profound mathematical theorems that form the foundation of statistical inference. The first, explored in this section, is the **law of large numbers**. The second, the central limit theorem, is the subject of section 8. Together, these laws explain why sampling -- despite its inherent variability -- can produce reliable knowledge about populations.

## Statement of the law

The law of large numbers can be stated in several equivalent ways, each emphasizing a different aspect of the same fundamental truth.

**Formal statement**: As sample size increases, the sample mean converges to the population mean. Mathematically, as $n \to \infty$, the sample mean $\bar{x}$ approaches the population mean $\mu$ {cite:p}`smith2015essential`.

**Intuitive statement**: With more observations, any single unusual observation has less impact on the sample mean. Extremely high or extremely low values get "averaged out" by the many more typical values in a large sample.

**Practical statement**: Larger samples produce estimates that cluster more tightly around the true population parameter. The amount of sampling variation -- how much sample means vary from one sample to another -- decreases as sample size increases.

This is not a statement about guarantees. The law does not say that a large sample *will* produce a mean equal to the population mean. Random variation means that any sample *could* be unusual. But the law tells us that with larger samples, unusual results become increasingly unlikely. The sample mean is *likely* to be *close* to the population mean, and the larger the sample, the closer we can expect it to be.

Consider a concrete example from Uganda's Living Standards Measurement Study. Researchers estimate the average household size in rural Uganda. The true population mean (if we could survey every rural household) might be 5.2 people per household. A small sample of 50 households might yield a sample mean of 4.8 or 5.6 -- noticeably different from the true value. But a larger sample of 500 households is much more likely to produce a sample mean close to 5.2, perhaps 5.1 or 5.3. A sample of 5,000 households would likely yield an even more precise estimate, perhaps 5.18 or 5.22.

The law of large numbers explains why national statistical offices invest in large-scale surveys. Tanzania's Household Budget Survey, for instance, samples over 10,000 households to estimate poverty rates and consumption patterns. This substantial sample size is not arbitrary -- it reflects the principle that larger samples reduce sampling variation and produce more reliable estimates for policy decisions.

## Visual demonstration

The law of large numbers is perhaps best understood visually. Imagine we could draw many random samples of different sizes from the same population and plot the sample mean from each.

**[Placeholder for Figure 7.1: Scatter plot demonstrating the law of large numbers. X-axis shows sample size $n$ (ranging from 10 to 1,000 on a log scale). Y-axis shows sample mean. Horizontal line at $\mu = 5.2$ represents the true population mean (average household size in rural Uganda). Points are scattered more widely for small $n$ and cluster tightly around $\mu$ as $n$ increases. Visually demonstrates convergence: at $n=10$, sample means range from 4.0 to 6.4; at $n=50$, range narrows to 4.6 to 5.8; at $n=200$, range narrows further to 4.9 to 5.5; at $n=1000$, all sample means fall between 5.1 and 5.3. Include reference line and shaded confidence band narrowing as $n$ increases. Source: Simulated data based on Uganda LSMS household size distribution.]**

This visualization reveals several important features:

**Wide scatter for small samples**: When sample size is small (say, $n = 10$ or 20), sample means are widely dispersed. Some samples produce means far from the population value. This reflects high sampling variation -- the luck of the draw matters greatly when few households are sampled.

**Narrowing scatter for larger samples**: As sample size increases to 100, 200, 500, the scatter visibly narrows. Sample means cluster more tightly around the true population mean. Extreme values become rarer.

**Convergence toward the population mean**: The trend is unmistakable. As we move from left to right -- from small to large samples -- the points converge toward the horizontal line representing $\mu$. With very large samples ($n = 1{,}000$ or more), nearly all sample means fall within a narrow band around the true value.

**No guarantees for individual samples**: Crucially, even with large samples, some points still fall away from $\mu$. The law of large numbers is a statement about what happens *on average* or *in probability*, not a guarantee for any particular sample. But the clustering pattern shows that being far from $\mu$ becomes increasingly unlikely as $n$ grows.

This pattern has been verified empirically countless times across different populations, variables, and sampling designs. The law of large numbers is not merely theoretical -- it describes how real samples actually behave.

## Why sample size matters

The law of large numbers has profound implications for research design and policy practice. Sample size is not just a technical detail -- it fundamentally determines the reliability of estimates and the confidence we can place in policy conclusions.

### The variance of the sample mean

The mathematical foundation for the law of large numbers lies in how the variance of the sample mean relates to sample size. The sample mean is a random variable (different samples produce different means), and like any random variable, it has a variance that measures its spread.

The variance of the sample mean decreases as sample size increases. Specifically, the standard deviation of the sample mean -- often called the **standard error** -- is given by:

$$\text{SE}(\bar{x}) = \frac{\sigma}{\sqrt{n}}$$

where $\sigma$ is the population standard deviation and $n$ is the sample size {cite:p}`smith2015essential`.

Notice the square root relationship. To halve the standard error, we must quadruple the sample size. To reduce it to one-tenth, we need 100 times as many observations. This square root law has important practical consequences: improvements in precision require increasingly large sample sizes, and there are diminishing returns to simply adding more observations.

But the principle is clear: **larger samples produce less variable estimates**. With a small sample, the estimate might be far from the true value. With a large sample, the estimate is likely to be close.

### Policy example: estimating youth unemployment

Consider a Ministry of Labor planning a youth employment program. The ministry needs to estimate the youth unemployment rate in urban areas to size the program appropriately and allocate resources. How large a sample is needed?

Suppose the true youth unemployment rate is 18% (unknown to the ministry), and the standard deviation of employment status (a binary variable) is approximately 0.38. The ministry considers two survey designs:

**Small survey ($n = 500$ youth)**:
- Standard error: $\text{SE} = 0.38/\sqrt{500} = 0.017 = 1.7\%$
- 95% of samples would yield estimates within about $\pm3.4$ percentage points of the true value
- Estimates might range from 14.6% to 21.4%
- Policy uncertainty: Is unemployment closer to 15% (manageable) or 21% (crisis)?

**Large survey ($n = 5{,}000$ youth)**:
- Standard error: $\text{SE} = 0.38/\sqrt{5000} = 0.0054 = 0.54\%$
- 95% of samples would yield estimates within about $\pm1.1$ percentage points of the true value
- Estimates likely between 16.9% and 19.1%
- Much tighter range allows more confident resource allocation

The larger survey costs more -- perhaps ten times as much in direct survey costs (though economies of scale mean it typically costs less than ten times as much). But it provides substantially more precise information. The standard error is reduced by a factor of three (from 1.7% to 0.54%), allowing the ministry to estimate unemployment to within about 1 percentage point rather than 3 to 4 percentage points.

Whether the additional precision is worth the additional cost depends on the policy context. If the employment program is large-scale with major budgetary implications, or if unemployment rates near certain thresholds trigger different policy responses, the precision may be worth the investment. If the program is small or decisions are relatively insensitive to the exact unemployment rate, a smaller sample may suffice.

This is the **cost-precision tradeoff** that pervades survey research. Larger samples reduce uncertainty but require more resources. Research design is partly about finding the right balance for the decision at hand {cite:p}`groves2009survey`.

### Sample size in practice: labor force surveys

Most countries conduct regular labor force surveys to track employment and unemployment. These surveys demonstrate how the law of large numbers guides practical survey design.

The International Labour Organization recommends minimum sample sizes based on desired precision and the size of the labor force {cite:p}`ilo2020household`. Kenya's Quarterly Labour Force Survey samples approximately 13,000 households per quarter, producing estimates of national unemployment rates with standard errors around 0.3 to 0.4 percentage points {cite:p}`knbs2021labour`. Nigeria's Labour Force Survey, covering a much larger population, samples around 33,000 households to achieve similar precision {cite:p}`nbs2020labour`.

These sample sizes reflect careful calculations balancing precision needs against resource constraints. They are large enough that sampling variation is small relative to the actual changes in unemployment rates that policymakers care about. The surveys can reliably detect whether unemployment has increased from 8% to 9% (a meaningful change for policy), rather than producing estimates so imprecise that an apparent increase might simply reflect sampling variation.

Notice what these examples reveal: **absolute sample size matters more than the proportion of the population sampled**. Kenya's population is roughly one-seventh that of Nigeria, yet the sample sizes differ by less than a factor of three, and both achieve similar precision. This reflects the mathematical reality that the standard error depends on $n$, not on the ratio n/N (sample size divided by population size). We return to this surprising result in section 9.

### Diminishing returns and practical limits

The square root relationship in the standard error formula has an important implication: gains from increasing sample size diminish as samples get larger. Moving from $n = 100$ to $n = 400$ cuts the standard error in half -- a substantial improvement. But moving from $n = 10{,}000$ to $n = 40{,}000$ also cuts it in half, requiring 30,000 additional observations for the same proportional gain in precision.

This creates natural practical limits to sample size. At some point, the marginal gain in precision from adding more observations is not worth the marginal cost. Survey designers typically aim for sample sizes that provide adequate precision for key indicators -- often standard errors of 1 to 2 percentage points for population proportions -- and then stop, rather than pursuing ever-greater precision at rapidly escalating cost.

There are also non-statistical reasons to limit sample size. Very large surveys take longer to complete, increasing the risk that conditions change during data collection. They may be more difficult to supervise and quality-control. And beyond a certain point, the primary limitation on estimate accuracy shifts from sampling variation to systematic measurement error (badly worded questions, interviewer effects, non-response bias) which cannot be overcome simply by adding more observations.

The law of large numbers tells us that larger samples improve precision, but it does not tell us that all samples should be as large as possible. Optimal sample size is a policy decision balancing precision, cost, and the stakes of the decisions to be made.

## Common misunderstandings

The law of large numbers is sometimes misunderstood in ways that can lead to incorrect reasoning about sampling and inference. Three misconceptions merit explicit attention.

### Misconception 1: Large samples guarantee accurate estimates

**The error**: "With a large enough sample, our sample mean will equal the population mean."

**The reality**: Large samples make the sample mean *likely* to be *close* to the population mean, but do not guarantee accuracy. Random variation never disappears entirely. A sample of $n = 10{,}000$ might, purely by chance, yield a mean farther from $\mu$ than a sample of $n = 100$, though this is unlikely.

More importantly, **large samples cannot overcome systematic bias**. If the sampling design is flawed -- for instance, if the survey only reaches households with mobile phones in a country where phone ownership correlates with income -- then even a very large sample will produce biased estimates. The law of large numbers says that sample means cluster around the *mean of the sampled population*, not necessarily the mean of the *target population*.

A large, biased sample can produce precise estimates of the wrong thing. This is why representativeness (section 3) is at least as important as sample size, and sometimes more so. A representative sample of $n = 500$ may be more trustworthy than a biased sample of $n = 5{,}000$.

### Misconception 2: The law of averages

The law of large numbers is sometimes confused with the fallacious "law of averages" -- the mistaken belief that if something happens more frequently than normal during one period, it will happen less frequently in the future to "balance out."

**Example of fallacious thinking**: A coin has come up heads seven times in a row. Some people reason that tails is now "due" -- that the law of averages requires outcomes to balance.

**The reality**: If the coin is fair, the probability of heads on the next flip is still 50%, regardless of past results. The law of large numbers says that over a very large number of flips, *the proportion* of heads will approach 50%, but it does not say that early imbalances will be "corrected" {cite:p}`smith2015essential`.

If we flip a coin 10 times and get 7 heads, the imbalance is 2 extra heads. If we flip 990 more times and get about 495 heads (as the law of large numbers suggests we likely will), we have 502 heads and 495 tails out of 1,000 flips -- very close to the expected 50-50 split. But we still have those 2 extra heads from the first 10 flips. They were not "corrected." The *percentage* became closer to 50% (50.2% rather than 70%) as the absolute imbalance (2 heads) became negligible relative to the total (1,000 flips).

This distinction matters for policy. The law of large numbers explains why large surveys produce reliable estimates, but it does not imply that small samples will be "corrected" by later samples or that unusual results in one sample make typical results more likely in the next sample.

### Misconception 3: Confusing variability of observations with variability of means

**The error**: Looking at the standard deviation of observations in a sample and concluding that the sample mean could easily be far from the population mean.

**Example**: A sample of $n = 400$ households has mean monthly expenditure of 150,000 shillings with standard deviation $s = 80{,}000$ shillings. Some people reason: "The standard deviation is more than half the mean! Our sample mean could easily be way off."

**The reality**: The standard deviation (80,000) measures how much individual households vary from one another. Some households spend very little, others spend a lot. But the **standard error** -- which measures uncertainty about the sample mean -- is $s/\sqrt{n} = 80,000/\sqrt{400} = 80,000/20 = 4,000$ shillings.

The sample mean is likely to be within about 8,000 shillings of the population mean (two standard errors), even though individual households vary by tens of thousands of shillings from the mean. This is because in a sample of 400, the unusually high expenditures of some households are balanced by the unusually low expenditures of others. The variation among individuals does not disappear, but its effect on the sample mean diminishes as sample size increases.

The law of large numbers explains this phenomenon. As $n$ grows, individual deviations from the mean increasingly cancel out, and the sample mean becomes more stable. The confusion between SD (variability of individuals) and SE (variability of means) is common and consequential -- we return to this distinction in section 9 when discussing the sampling distribution.

## The law of large numbers and the road ahead

The law of large numbers provides one half of the foundation for statistical inference. It tells us that larger samples produce more precise estimates -- that sample means cluster more tightly around the population mean as sample size increases.

But something is still missing from our account. We have said that the sample mean "converges" to the population mean, that estimates "cluster" around the true value. But how can we quantify this? When we have one sample with one sample mean, how do we describe how close it is likely to be to the population mean? How do we construct an interval around our estimate and say "we are 95% confident the population mean is in this range"?

To answer these questions, we need more than the law of large numbers. We need to know the shape of the distribution of sample means -- the sampling distribution. And we need a remarkable theorem that tells us that regardless of the shape of the population distribution, the sampling distribution of the sample mean approaches a normal distribution as sample size increases.

That theorem is the central limit theorem, and it is the subject of section 8. Together with the law of large numbers, it completes the theoretical foundation for the confidence intervals and hypothesis tests that are the workhorses of applied policy research.

