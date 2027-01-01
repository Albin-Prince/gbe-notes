**Specification:** OCR A Level Mathematics A H240 — 2.01a Population and sample (Statistical sampling).

## What you need to know

Statistics is about learning a fact about a whole group of things when you can never check every single one of them. Instead you measure a small part of the group and argue carefully from it. This note sets up the exact words for that argument, because almost every mark in Section 2 depends on using them correctly.

**Analogy:** imagine a huge pot of soup. You cannot drink the whole pot to check the seasoning, so you stir it well and taste one spoonful. The pot is the **population**, the spoonful is the **sample**, and "the soup is a bit salty" is your **inference**. If you did not stir first, your spoonful would be a biased sample.

### 1. The six words you must be able to define in context

- **Population:** the whole set of items, people or measurements you want information about. It must be described in context, not just called "the population": for example "all 800 students at Oakwood School in September 2026".
- **Sample:** the subset of the population whose members you actually measure or ask. For example "the 50 students chosen for the weigh-in".
- **Census:** a survey that measures every member of the population. It removes sampling error but is expensive, slow and sometimes impossible.
- **Sampling frame:** the list or database from which the sample is actually drawn, such as the school's list of 800 student names. If the frame is incomplete or out of date, the sample cannot represent the whole population.
- **Parameter:** a numerical fact about the population, such as the population mean height $\mu$ or the population proportion $p$.
- **Statistic:** a numerical fact about the sample, such as the sample mean $\bar x$ or the sample proportion $\hat p$. A statistic is an estimate of the matching parameter.

The **sampling units** are the individual members of the population being sampled (here, students). A **sampling fraction** is the proportion of the population that is sampled: $\frac{n}{N}$, where $n$ is the sample size and $N$ is the population size.

### 2. Census or sample?

| | Census | Sample |
| --- | --- | --- |
| Covers | Every member | Part of the population |
| Accuracy | No sampling error (still may have measurement and non-response errors) | Sampling variability: different samples give different estimates |
| Cost and time | High | Usually much lower |
| When to use | Small population, or every member is needed (a class test) | Large population, or testing destroys the item (fuses, biscuits) |

A census still has error if people lie, if measuring instruments are inaccurate or if some people cannot be reached. A sample is cheaper and quicker, and is the only sensible option when measuring every item would be impossible or destructive.

### 3. Estimating population quantities from a sample

Three standard estimates appear again and again. Each one is a formula, then a substitution, then an answer with the right unit or context.

1. **Estimate the population mean** from the sample mean: $\mu \approx \bar x = \dfrac{\sum x}{n}$.
2. **Estimate the population proportion** from the sample proportion: $p \approx \hat p = \dfrac{r}{n}$, where $r$ is the count of sample members with the property.
3. **Estimate the population total** by scaling up: estimated total $= N \times (\text{estimate of the mean or proportion})$.

### 4. Why different samples give different answers: sampling variability

If you choose another sample using the same method, you get a different set of members and almost always a slightly different statistic. This spread is called **sampling variability** (or sampling error). It is not a mistake by the sampler; it is unavoidable.

- A **larger sample** gives a statistic that tends to vary less from sample to sample, so estimates are more reliable.
- A larger sample does **not** remove **bias**. Bias is a systematic tendency to over- or under-represent part of the population (for example, asking only students in the canteen about school meals). Taking a bigger biased sample just gives you a more confident wrong answer.

The answer to "why might the estimate be wrong?" therefore has two separate strands: **sampling variability** (the sample is only part of the population) and **bias** (the sample is not representative).

## Key terms

| Term | Meaning |
| --- | --- |
| Population | The whole set of items or people of interest |
| Sample | A subset of the population that is measured |
| Census | Measurement of every member of the population |
| Sampling frame | The list from which the sample is selected |
| Parameter | A numerical measure of the whole population ($\mu$, $p$) |
| Statistic | A numerical measure of a sample, used to estimate a parameter ($\bar x$, $\hat p$) |
| Sampling fraction | Sample size divided by population size, $\frac{n}{N}$ |
| Sampling variability | The natural spread between statistics from different samples |
| Bias | A systematic tendency of a sample to not represent the population |
| Inference | A conclusion about the population drawn from the sample |
| Representative sample | A sample whose makeup reflects the population |
| Sampling units | The individual members of the population that are sampled |

## Worked examples

### Example 1: identify the population, sample, parameter and statistic (4 marks)

A school has 800 students. The school selects 50 students at random and records how many own a bicycle. Of the 50, 31 own a bicycle. State the population, the sample, the parameter and the statistic in context.

1. Population: all 800 students at the school. (1 mark)
2. Sample: the 50 students chosen. (1 mark)
3. Parameter: the proportion of all 800 students who own a bicycle. (1 mark)
4. Statistic: $\hat p = \frac{31}{50} = 0.62$, the proportion in the sample who own a bicycle. (1 mark)

### Example 2: estimate a population total (3 marks)

In the survey above, a second sample of 40 students found a mean daily journey distance of 3.2 km. Estimate the total distance travelled to school by all 800 students each day.

1. Population total $= N \bar x = 800 \times 3.2$. (M1)
2. $= 2560$. (A1)
3. The estimate is about 2560 km per day, to the nearest 10 km. (A1: interpretation and sensible rounding)

### Example 3: explain why two samples give different estimates (2 marks)

Two samples of 50 students gave $\hat p = 0.62$ and $\hat p = 0.54$. Explain why the estimates differ.

1. Different students are selected, so the sample is only part of the population. This natural sampling variability is expected. (1 mark)
2. Both estimates are based on small samples, so they are imprecise; a larger sample would reduce the variability. (1 mark)

## Exam technique and mark-scheme wording

- "State the population" means a description in context with the number and the group; "the students" alone is too vague. "The parameter is the population proportion who own a bicycle" (not $0.62$) is the correct kind of wording.
- Command word "estimate": calculate from the sample, then usually round sensibly. If the question asks for a proportion give it as a decimal or fraction; if a percentage, say %.
- "Explain why the estimate may be unreliable": name bias or sampling variability and tie it to the sampling method in the question. Two separate marks are usually given: one for the type of problem, one for linking it to the context.
- "Give one advantage of using a sample rather than a census": award for cheaper, faster, easier, or less destructive, ideally with the context. "More accurate" is not acceptable.
- Show marks: M1 for the correct formula or scaling, A1 for the numerical answer, B1 for interpreting it in context. A bare number with no context loses the interpretation mark.

## Common examiner mistakes

1. Writing "the population is the students" with no number or context. Correct: name the group, the place and the time.
2. Calling the sample proportion the parameter. Correct: the parameter belongs to the population; the sample proportion is the statistic.
3. Saying "a larger sample makes the estimate accurate". Correct: a larger sample reduces sampling variability, but a biased method stays biased.
4. Forgetting to scale to the whole population in a "total" estimate. Correct: multiply the sample mean or proportion by the population size $N$.
5. Thinking a census has no error at all. Correct: a census avoids sampling error but still has measurement, non-response and recording errors.
6. Defining the sampling frame as "the population". Correct: the frame is the list from which the sample is drawn, and it may be incomplete.
7. Treating the sample statistic as proof of the exact population value. Correct: say "estimate", "suggests" or "is likely to be close to".

## Self-check quiz

1. Define the terms population, sample and sampling frame for a survey of screen time among 1200 students at a college.
2. State one advantage and one disadvantage of a census compared with a sample.
3. A sample of 80 apples from a crate of 500 has a mean mass of 152 g. Estimate the total mass of the apples in the crate.
4. In a school of 950 students, 24 of a random sample of 60 walk to school. Estimate the proportion of all students who walk to school.
5. Explain why two different random samples from the same population give different values of the sample mean.
6. Explain why taking a larger sample does not remove bias.
7. A quality inspector tests the lifetime of 20 batteries chosen at random from a batch of 4000. Explain why testing a sample is preferable to a census here.
8. State what is meant by a sampling fraction and give its value when 25 items are sampled from 250.

```youtube
id: xQCV5SGMDKs
title: Sampling Methods - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. Population: all 1200 students at the college. Sample: the group of students chosen for the survey. Sampling frame: the list from which the sample is drawn, such as the college register. (3 marks)
2. Advantage: a census covers everyone and has no sampling error. Disadvantage: a census is costly, slow and can be impossible for large or destructive tests. (2 marks)
3. Estimated total $= N\bar x = 500 \times 152 = 76\,000$ g $= 76$ kg. (M1, A1)
4. $\hat p = \frac{24}{60} = 0.4$, so about 40% of students walk. (M1, A1)
5. The sample is only part of the population; each sample contains different students, so the values differ by chance. This is sampling variability. (1 mark)
6. Bias comes from the method of selection, not from the number chosen. A larger biased sample still over- or under-represents the same group, giving a more confident but still wrong result. (1 mark)
7. The test destroys each battery, so testing all 4000 would leave none to sell; a sample gives information while leaving the rest usable. (1 mark)
8. The sampling fraction is $\frac{n}{N} = \frac{25}{250} = 0.1$ (one tenth of the population). (2 marks)
