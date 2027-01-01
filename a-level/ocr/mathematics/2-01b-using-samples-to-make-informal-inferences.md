**Specification:** OCR A Level Mathematics A H240 — 2.01b Using samples to make informal inferences (Statistical sampling).

## What you need to know

You have taken a sample and calculated a statistic, such as a sample mean or a sample proportion. Now you have to say something sensible about the population from those numbers, without pretending to be more certain than the data allow. That careful conclusion is called an **informal inference**. The formal version, with significance levels, comes later in section 2.05; here the language stays plain but the logic is the same.

**Analogy:** a sample estimate is like reading the temperature with a room thermometer that you look at for a few seconds. You get a useful number straight away, but you would not claim to know the average temperature to one hundredth of a degree. You report the reading and say roughly how trustworthy it is.

### 1. From sample statistic to population claim

The statistic is the best single estimate of the parameter available from that sample:

- Estimate of population mean: $\mu \approx \bar x = \dfrac{\sum x}{n}$.
- Estimate of population proportion: $p \approx \hat p = \dfrac{r}{n}$.
- Estimate of a population count or total: multiply by the population size, $N\hat p$ or $N\bar x$.

The symbol $\approx$ is the honest part: the sample gives an estimate, not the exact truth. The number of decimal places you quote should match the data (usually the same number of significant figures as the sample statistic, or one more).

### 2. What makes an inference "informal"?

An informal inference has four features, and good exam answers show all four:

1. **The population is stated in context** (all Year 12 students at a named school, all bulbs in the batch).
2. **The statistic is quoted** together with the sample size, e.g. "in a sample of 60, 0.62 owned a bicycle".
3. **The claim is cautious**: "the proportion is likely to be near 0.62", not "the proportion is 0.62".
4. **A reason is given** why the estimate could be wrong: sampling variability, or bias from the sampling method or non-response.

### 3. How sample size affects the inference

Suppose the true population proportion who walk to school is 0.40. Two different samples will rarely give exactly 0.40.

| Sample size | Typical sample proportions | Spread of estimates |
| --- | --- | --- |
| $n=10$ | anything from 0.2 to 0.6 is common | wide |
| $n=100$ | about 0.30 to 0.50 | moderate |
| $n=1000$ | about 0.37 to 0.43 | narrow |

The rule to remember: **larger samples give less variable estimates**. You cannot predict the direction of the error from one sample; a small sample might accidentally be too high or too low. The spread is a property of the sample size, not of luck on the day.

### 4. Comparing two samples or two groups

If two groups are sampled and the estimates differ, the difference may simply be sampling variability, or it may be a real difference. Informally:

1. Give both estimates with their sample sizes.
2. State the size of the gap.
3. Ask whether the gap is large compared with the spread you would expect from samples that size. Big samples with a small gap suggest little difference; small samples with a large gap are weak evidence of a difference.
4. Never conclude "there is a difference" from a small sample when the gap is a few percentage points.

Formal hypothesis tests in 2.05 replace this rule of thumb with a decision rule based on a significance level.

### 5. Bias and valid inference

An inference is only as good as the sample it comes from. Check:

- **Was the sample random?** If not, the sample proportion may be biased in an unknown direction.
- **Who did not respond?** A 90% non-response rate can make a large sample useless, because the people who answer may differ from those who do not.
- **Was the population the one claimed?** A survey of people leaving a gym says nothing about the population of the town.
- **Sampling frame:** does the list miss anyone (people not on the register)?

If bias is present, the honest conclusion is "this sample cannot support an inference about the whole population", not a numeric estimate.

### 6. Informal inference from quantitative data

For measurements (mass, time, height) the same structure applies: quote the sample mean and the spread, and say whether the sample is big enough and unbiassed enough to describe the population. A sample mean of 152 g from 80 apples says the average apple is about 152 g; it does not say every apple weighs 152 g. Mention the **range** or **standard deviation** to show the variation between individual apples.

## Key terms

| Term | Meaning |
| --- | --- |
| Informal inference | A cautious conclusion about a population from sample data, without a formal test |
| Estimate | A value calculated from a sample, used as a best guess for the population value |
| Sample proportion $\hat p$ | The fraction of the sample with a property, $\frac{r}{n}$ |
| Sample mean $\bar x$ | The mean of the sample values |
| Sampling variability | The chance variation between statistics from different samples |
| Statistically significant | A formal term from 2.05; do not use it for an informal judgement |
| Non-response bias | Bias caused when people who fail to respond differ from those who do |
| Representative | The sample's mix matches the population |
| Spread | How far individual data values vary (range or standard deviation) |
| Extrapolation | Using a sample result outside the population or range it came from |

## Worked examples

### Example 1: make an informal inference (3 marks)

A random sample of 60 voters from a town of 30 000 was asked whether they support a new bus lane. 18 said yes. Make an informal inference about support among all voters in the town, quoting a value.

1. Sample proportion $\hat p = \frac{18}{60} = 0.30$. (M1)
2. The proportion of all voters supporting the lane is likely to be near 0.30, i.e. about 30%. (A1)
3. The estimate is informal because it comes from one sample of 60; another sample would give a slightly different value, so the exact percentage is not certain to 1 d.p. (A1)
4. Equivalently, about $0.30 \times 30\,000 = 9000$ voters. (A1)

### Example 2: compare two samples (3 marks)

In a sample of 20 bulbs, 16 lasted more than 1000 hours. In a sample of 500 bulbs, 380 lasted more than 1000 hours. Which gives the more reliable estimate of the population proportion, and why?

1. Proportions: $\frac{16}{20} = 0.80$ and $\frac{380}{500} = 0.76$. (B1)
2. The sample of 500 is much larger, so its estimate is more reliable (less sampling variability). (B1)
3. The estimate from 20 bulbs is not wrong in principle, but it could easily be 15 percentage points out by chance; one bulb changes the estimate by 5 percentage points. (B1)

### Example 3: spot the invalid inference (2 marks)

"All 30 students in a Year 12 maths class said they planned to go to university, so nearly all students in the college plan to go to university." Give two reasons why this inference is invalid.

1. The sample is not a random sample of the whole college: one maths class is likely to be unrepresentative (bias). (1 mark)
2. The sample is small (30) compared with the college population, so its estimate would vary a lot even if it were random. (1 mark)

## Exam technique and mark-scheme wording

- OCR asks for "an estimate for the proportion" or "how many people in the town might…". Give the probability/percentage and the scaled count where asked: $N\hat p$.
- "Interpret" and "comment on" mean write the answer in context: "the sample suggests about 30% of voters support the scheme", not "0.30".
- "Why is this an informal inference?" or "give one limitation": award for sampling variability, small sample or bias. Do not accept "it is only an estimate" without a reason.
- Do not write "this proves" or "statistically significant" in an informal question; use "suggests", "is likely to be near", "gives an estimate of".
- For a comparison, compare the gap with the sample sizes, and state what would make the comparison stronger (larger random samples).
- In context questions, AO2 marks reward linking the sampling method to the size and direction of any likely bias.

## Common examiner mistakes

1. Presenting the sample proportion as the exact population proportion. Correct: say "an estimate is about 0.30" and note the uncertainty.
2. Assuming a small sample is always wrong and a large one always right. Correct: a representative small sample can be useful, but its estimates vary more; a large biased sample is still biased.
3. Using "statistically significant" as a synonym for "noticeably different". Correct: significance needs a formal hypothesis test with a stated level.
4. Scaling up wrongly: dividing by $N$ instead of multiplying. Correct: estimated total $= N \times \hat p$ or $N\bar x$.
5. Quoting an estimate to too many decimal places from a sample of 20. Correct: round to sensible significant figures (e.g. 0.80, about 80%).
6. Forgetting to state the population in context when commenting. Correct: always name the population the claim refers to.
7. Ignoring non-response bias in a postal survey. Correct: mention that people who reply may not be typical of all those asked.

## Self-check quiz

1. A random sample of 150 phone chargers from a factory's monthly output of 12 000 was tested; 9 failed. Estimate the number of faulty chargers in the month's output.
2. A sample of 40 eggs had a mean mass of 58.5 g. State the best estimate of the population mean and say why it is not exactly the population mean.
3. A random sample of 10 customers gave a mean waiting time of 4.1 min; a second sample of 10 gave 6.4 min. What does this tell you about the spread of estimates from small samples?
4. A sample of 400 emails gave $\hat p = 0.25$ for phishing spam; for the whole mail server. What is the population proportion estimated to be, and how reliable is it compared with a sample of 40?
5. Give one reason why a sample of 60 volunteers who replied to an online survey may not support an inference about the whole school.
6. State the four features of a good informal inference.
7. A sample of 45 penguins had a mean weight of 12.4 kg. Estimate the total mass of the colony if it has 220 penguins.
8. A school says "in a sample of 12, 10 pupils liked the new timetable, so 83% of the school likes it". Explain two weaknesses of this claim.

```youtube
id: n4lyeQAacOU
title: Using Samples - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\hat p = \frac{9}{150} = 0.06$. Estimated faulty $= 12\,000 \times 0.06 = 720$ chargers. (M1, A1)
2. Best estimate: 58.5 g. It is a sample mean, and a different random sample of 40 would give a slightly different value (sampling variability). (2 marks)
3. The two estimates differ by 2.5 min with samples of only 10, showing that small samples give highly variable estimates. (1 mark)
4. Estimated population proportion $p \approx 0.25$; the sample of 400 is more reliable than 40 because its estimates vary less. (2 marks)
5. Volunteers are self-selected: those with the strongest views are most likely to respond, so the sample is biased and not representative. (1 mark)
6. Population stated in context; statistic quoted with sample size; cautious claim, not certainty; a reason the estimate could be wrong (variability or bias). (2 marks)
7. Estimated total $= 220 \times 12.4 = 2728$ kg (about 2700 kg). (M1, A1)
8. Sample is not random (pupils who were asked, $n=12$, likely favourable); $n=12$ is very small, so the estimate 83% is imprecise; no population (whole school) sampled, so generalising is unjustified. (2 marks)
