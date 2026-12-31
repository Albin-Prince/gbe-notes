**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** P5 Empirical samples tend to theoretical probability · **Tier:** Higher

## What you need to know

Probability answers the question "how likely is this?". There are two ways to get a probability, and this sub-point is about how they are connected.

### Theoretical probability

**Theoretical probability** comes from reasoning about equally likely outcomes, without doing any experiment.

$$P(\text{event}) = \frac{\text{number of favourable outcomes}}{\text{total number of equally likely outcomes}}$$

For a fair coin, there are 2 equally likely outcomes and 1 is heads, so $P(\text{heads}) = \frac{1}{2} = 0.5$. For a fair six-sided dice, $P(6) = \frac{1}{6}$.

### Empirical probability (relative frequency)

**Empirical probability** comes from doing an experiment and counting what actually happens. It is also called **relative frequency**:

$$\text{Relative frequency} = \frac{\text{number of times the event happened}}{\text{total number of trials}}$$

If you toss a coin 50 times and get 28 heads, the relative frequency of heads is $\frac{28}{50} = 0.56$.

### The big idea: more trials means a better estimate

A small experiment can give a surprising result. Ten tosses of a fair coin might give 8 heads (relative frequency 0.8) — that does not mean the coin is biased. It is just chance.

As the number of trials **increases**, the relative frequency usually gets **closer to the theoretical probability**. This is what the specification means by:

> understand that empirical unbiased samples tend towards theoretical probability distributions, with increasing sample size.

So:

| Trials | What you expect to see |
| --- | --- |
| 10 | Relative frequency may be far from 0.5, for example 0.8 |
| 100 | Usually closer to 0.5, for example 0.54 |
| 1 000 | Very close to 0.5, for example 0.506 |
| 10 000 | Extremely close to 0.5 |

You can picture this on a graph: plot relative frequency against the number of trials. Early on the graph jumps about; as the number of trials grows it settles down towards the theoretical probability line.

### Unbiased samples

An **unbiased sample** is one where every member of the population has a fair chance of being chosen — for example, names picked at random from a complete list. An unbiased sample represents the population fairly.

A **biased sample** is not representative. For example, asking only the students in the maths club whether the school should have more maths lessons gives a biased result.

With an unbiased sample and a large sample size, the relative frequencies settle close to the theoretical probabilities. With a biased sample, more trials will not fix the problem — the estimate is still skewed.

### Expected frequency

**Expected frequency** is how many times you expect an outcome in a given number of trials:

$$\text{expected frequency} = P(\text{outcome}) \times \text{number of trials}.$$

For 300 rolls of a fair dice, the expected number of 6s is $\frac{1}{6} \times 300 = 50$.

You can use expected frequency to judge whether results look fair. If 300 rolls gave only 15 sixes, that is much lower than 50 and might suggest the dice is biased (though random variation is possible).

### Describing and comparing results

When you compare an observed relative frequency with a theoretical probability:

- A **small sample** gives a rough estimate. Do not make a strong conclusion from it.
- A **large sample** gives a reliable estimate. If it is still far from the theoretical probability, there is evidence of bias.
- Saying "the probability changed" is wrong. The **theoretical probability** stays fixed (for a fair coin, 0.5). Only the **estimate** (the relative frequency) changes with the sample.

## Key terms

| Term | Meaning |
| --- | --- |
| Theoretical probability | The probability worked out from equally likely outcomes, e.g. $\frac{1}{2}$ for a fair coin |
| Empirical probability | A probability estimated from the results of an experiment |
| Relative frequency | Frequency of an outcome ÷ total number of trials |
| Trial | One repeat of an experiment, such as one coin toss |
| Sample size | The number of trials or observations in the sample |
| Unbiased sample | A sample in which every member of the population has a fair chance of being chosen |
| Biased sample | A sample that does not fairly represent the population |
| Expected frequency | Probability × number of trials |
| Fair | All outcomes are equally likely |
| Tend towards | Get closer to as the number of trials increases |

## Worked examples

### Worked example 1 — relative frequency and expected frequency

A coin is tossed 200 times and lands on heads 96 times. The coin is claimed to be fair. Work out the relative frequency of heads. How does this support the claim?

$$\text{Relative frequency} = \frac{96}{200} = 0.48.$$

The theoretical probability for a fair coin is $0.5$. $0.48$ is very close to $0.5$, so the result is consistent with the coin being fair.

**M1** for $\frac{96}{200}$; **A1** for 0.48; **B1** for saying it is close to 0.5, so it supports the claim.

### Worked example 2 — judging a dice

A dice is rolled 600 times. The number of sixes is 140. Work out the relative frequency of a six. Comment on whether the dice might be biased.

$$\text{Relative frequency} = \frac{140}{600} \approx 0.233.$$

The theoretical probability is $\frac{1}{6} \approx 0.167$. The observed relative frequency is higher than expected. This is some evidence that the dice may be biased towards six, but 600 rolls can still vary by chance, so more trials would be needed to be sure.

**M1** for $\frac{140}{600}$; **A1** for 0.233 (or $\frac{7}{30}$); **B1** for comparing with $\frac{1}{6}$, and **B1** for saying more trials are needed before concluding bias.

### Worked example 3 — sample size matters

A spinner has 4 equal sections: red, blue, green and yellow. In 20 spins, blue comes up 8 times. In 1 000 spins, blue comes up 257 times. Compare the two estimates of $P(\text{blue})$.

- 20 spins: relative frequency $= \frac{8}{20} = 0.4$.
- 1 000 spins: relative frequency $= \frac{257}{1000} = 0.257$.

The theoretical probability is $\frac{1}{4} = 0.25$. The 20-spin estimate (0.4) is far from 0.25, but this is expected with a small sample. The 1 000-spin estimate (0.257) is very close to 0.25. The larger sample gives the more reliable estimate, and the results are consistent with a fair spinner.

**M1** for both relative frequencies; **A1** for 0.4 and 0.257; **B1** for saying the larger sample is more reliable and closer to 0.25.

### Worked example 4 — explaining with mark-scheme wording

Explain why a larger number of trials gives a better estimate of the probability.

With more trials, random variation has less effect, so the relative frequency gets closer to the theoretical probability. The estimate is therefore more reliable.

**B1** for "as the number of trials increases, the relative frequency gets closer to the theoretical probability"; **B1** for "the estimate is more reliable" (or "random effects are smaller").

## Exam technique and mark-scheme wording

- **Learn the key sentence:** "As the number of trials increases, the relative frequency gets closer to the theoretical probability." This earns the mark in most "explain" questions. Do not write "the probability gets closer" — the theoretical probability does not change.
- **Show the fraction** $\frac{\text{count}}{\text{trials}}$ before writing a decimal or percentage. This earns the method mark.
- **Use expected frequency** $= P \times \text{trials}$ when asked "how many times would you expect...".
- **Comment on bias carefully.** Say "this suggests the dice may be biased" or "there is evidence of bias", and mention that more trials would make the conclusion stronger. Never say "the dice is definitely biased" from a small sample.
- **Typical mark tariffs**: 1 mark for a relative frequency, 1–2 marks for a comparison, 2–3 marks for an explanation.
- **Rounding**: give decimals to 3 significant figures unless told otherwise; keep the fraction exact where possible.
- If the question gives a table of results, add a totals row and check that relative frequencies sum to 1.

## Common examiner mistakes

1. **Saying the probability changes as you do more trials.** The theoretical probability stays the same; only the relative frequency (the estimate) gets closer to it.
2. **Thinking more trials prove an outcome is certain.** However many trials you do, a fair coin can still give tails next; relative frequency only tends towards 0.5.
3. **Concluding bias from a small sample.** Ten tosses with 8 heads is normal variation. Say that more trials are needed.
4. **Writing "the more trials, the more fair".** Fairness is a property of the coin or dice; more trials give a more reliable estimate, not a fairer object.
5. **Saying the results "must" match the theoretical probability exactly.** They get close, not necessarily equal.
6. **Forgetting to divide by the number of trials.** The relative frequency is a fraction, not a raw count.
7. **Computing expected frequency wrongly.** Use $P \times \text{trials}$: for 300 rolls, sixes $= \frac{1}{6} \times 300 = 50$, not 300 ÷ 6 written as 1800.
8. **Ignoring a biased sample method.** If the sample was not chosen fairly, a large sample does not fix the bias; say so when asked to criticise a survey.

## Self-check quiz

1. A coin is tossed 100 times and lands heads 54 times. Find the relative frequency of heads.
2. A fair dice is rolled 300 times. How many sixes would you expect?
3. A spinner is spun 400 times and red appears 150 times. Find the relative frequency of red.
4. A coin is tossed 10 times and gives 8 heads. Explain why you cannot conclude that the coin is biased.
5. A spinner theoretically has $P(\text{green}) = 0.25$. After 1 000 spins, green appears 248 times. Find the relative frequency and comment.
6. A dice has faces 1 to 6. In 60 rolls the frequencies are 1: 12, 2: 9, 3: 11, 4: 8, 5: 10, 6: 10. Comment on whether the dice is likely fair.
7. "As the number of trials increases, the relative frequency will always equal the theoretical probability." True or false? Explain.
8. A bag has 3 red counters and 2 blue counters. Find the theoretical probability of red. In 50 trials, 32 reds appear. Find the relative frequency and compare.

```youtube
id: MS6lnCTgTSw
title: Relative Frequency - Corbettmaths
channel: corbettmaths
```

```youtube
id: QDnDtxDEHWg
title: Probability and Relative Frequency
channel: Maths Genie
```

## Self-check answers

1. $\frac{54}{100} = 0.54$ (1 mark).
2. $\frac{1}{6} \times 300 = 50$ sixes (1 mark).
3. $\frac{150}{400} = \frac{3}{8} = 0.375$ (1 mark).
4. The sample is small, and with a fair coin 8 heads in 10 tosses can happen by chance (1 mark). More trials are needed before concluding the coin is biased (1 mark).
5. $\frac{248}{1000} = 0.248$ (1 mark). This is very close to 0.25, so the results are consistent with a fair spinner; the large sample gives a reliable estimate (1 mark).
6. Each outcome has expected frequency $\frac{60}{6} = 10$ (1 mark). The observed frequencies are close to 10, so the dice is likely fair; random variation explains the small differences (1 mark).
7. False (1 mark). The relative frequency gets closer to the theoretical probability, but it will not necessarily equal it exactly (1 mark).
8. Theoretical: $\frac{3}{5} = 0.6$ (1 mark). Relative frequency: $\frac{32}{50} = 0.64$ (1 mark). The two are close; the small difference can be explained by random variation in 50 trials (1 mark).
