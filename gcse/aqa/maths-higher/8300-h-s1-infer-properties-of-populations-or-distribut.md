**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** S1 Sampling and inferring population properties · **Tier:** Higher

## What you need to know

Statistics is about learning facts about a **whole group** of people or things (a population) without measuring every single one. You measure a small part (a sample), then use that to make a smart guess about the whole. This note teaches how samples are chosen, what can go wrong, and how to make an estimate from a sample.

### Population, census and sample

- A **population** is the whole group you want to find out about. It could be all students in a school, all cars made in a factory, or all fish in a lake.
- A **census** measures every member of the population. It gives exact results, but it is slow, expensive and sometimes impossible (you cannot catch every fish in a lake).
- A **sample** measures only part of the population. It is faster, cheaper and easier, but it can be wrong. So you must say how reliable the sample is.

The aim of a good sample is to be **representative**: it should have the same mix of features as the full population (same split of ages, boys and girls, rich and poor, etc.).

### How to choose a sample

There are several sampling methods. At Higher tier you need to know the main ones and their strengths and weaknesses.

| Method | How it works | Strength | Weakness |
| --- | --- | --- | --- |
| Random sampling | Every member has an equal chance of being picked, for example choose names from a hat or use a random number generator on a numbered list | No personal bias; avoids favouritism | May not be representative if the sample is very small; can be hard to do if the full list does not exist |
| Systematic sampling | Pick every $n$th member from a list, for example every 10th name | Quick and covers the whole list | Can match a pattern in the list (for example every 10th name is a girl if names alternate) |
| Stratified sampling | Split the population into groups (strata) such as year groups, then pick a random sample from each group in proportion to the size of that group | Guarantees each group is represented in the right proportions | Needs a reliable list of the population with the groups known |
| Opportunity (convenience) sampling | Pick whoever is nearby or easy to reach, for example the first 20 people you meet | Very quick | Often biased; may not represent the population |
| Self-selected (volunteer) sampling | People put themselves forward, for example a reply form online | Cheap and easy | People who volunteer are often different from everyone else (only those who feel strongly reply) |

**Stratified sampling formula.** If a stratum has $n$ people in a population of $N$ and you want a total sample of $s$, then

$$ \text{number from the stratum} = \frac{n}{N} \times s $$

This gives a fair share of the sample to each group.

### Limitations of sampling (what can go wrong)

Every sample has limitations. You should name them clearly:

- **Bias.** If the sample is not chosen fairly, the results lean one way. Opportunity and self-selected samples are usually biased.
- **Sample size.** A small sample is less reliable. A larger sample gives a better estimate, as long as it is chosen fairly.
- **Representativeness.** If the sample misses a group (for example only asks boys), the estimate will not match the population.
- **Sampling frame.** The list you pick from may be out of date, incomplete or duplicated.
- **Non-response.** In a survey, some people do not reply. Those who reply may differ from those who do not.
- **Measurement error.** People may lie, guess, or give rounded answers, especially about sensitive topics.
- **Sampling variation.** Two different random samples from the same population give slightly different results. This is normal and not a mistake.

A good answer says: "The sample is random so it is less likely to be biased, but the sample is small so the estimate may not be reliable."

### Inferring (estimating) properties of the population

You can use a sample to estimate a population property in two main ways.

**1. Using a sample proportion.** If $\frac{r}{n}$ of a sample have a feature, then the best estimate for the number in the whole population of size $N$ is

$$ \text{estimated number} = \frac{r}{n} \times N $$

For example, if 18 of 60 sampled apples are bruised, the proportion is $\frac{18}{60} = 0.3$, so out of 500 apples you estimate $0.3 \times 500 = 150$ bruised.

**2. Using the mean.** The mean of a sample is the best estimate of the mean of the population. For example, if a sample of 20 bulbs lasts a mean of 1 200 hours, you estimate that the mean life of all bulbs is about 1 200 hours.

**Capture–recapture (estimating a total population).** Suppose you want to estimate the number of fish $N$ in a lake.

1. Catch a sample, mark them, and release them. Say you mark 40 fish.
2. Later catch a second sample. Say you catch 60 fish and find 12 of them are marked.

The proportion marked in the second sample, $\frac{12}{60}$, is assumed to equal the proportion marked in the whole lake, $\frac{40}{N}$:

$$ \frac{40}{N} = \frac{12}{60} \quad \Rightarrow \quad N = \frac{40 \times 60}{12} = 200 $$

So the estimate is 200 fish. Capture–recapture assumes the marked fish mix fully back into the population and are just as likely to be caught again.

## Key terms

| Term | Meaning |
| --- | --- |
| Population | The whole group you want to find out about |
| Sample | A smaller part of the population that you measure |
| Census | A survey of every member of the population |
| Representative | A sample with the same mix of features as the population |
| Bias | A result that leans one way because the sample is not fair |
| Random sample | A sample where every member has an equal chance of being chosen |
| Stratified sample | A sample made by picking randomly from each group in proportion to its size |
| Sampling frame | The list of the population that the sample is chosen from |
| Sampling variation | Differences between samples caused by chance |
| Estimate | A value worked out from sample data that approximates the population value |
| Capture–recapture | A method to estimate the size of a population by marking and recapturing |

## Worked examples

**Worked example 1 (stratified sampling, 3 marks).** A school has 420 students in Years 7–9 and 280 students in Years 10–11. A stratified sample of 50 students is chosen. How many students should come from Years 7–9?

1. Find the total population: $420 + 280 = 700$ (M1).
2. Find the fraction in Years 7–9: $\frac{420}{700}$.
3. Multiply by the sample size: $\frac{420}{700} \times 50 = 30$ (M1).
4. Answer: **30 students** (A1).

**Worked example 2 (estimate from a sample, 2 marks).** A random sample of 80 light bulbs finds 4 that are faulty. The factory makes 5 000 bulbs a day. Estimate how many are faulty each day.

1. Faulty proportion in the sample: $\frac{4}{80} = 0.05$ (M1).
2. Estimate: $0.05 \times 5000 = 250$ (A1).
3. Answer: about **250 faulty bulbs**.

**Worked example 3 (capture–recapture, 3 marks).** Joe catches 35 woodlice in his garden, marks them, and releases them. The next day he catches 40 woodlice and 14 are marked. Estimate the total number of woodlice in the garden.

1. Use the proportion marked in the second sample: $\frac{14}{40}$ (M1).
2. Set it equal to the proportion marked in the population: $\frac{35}{N} = \frac{14}{40}$ (M1).
3. Solve: $N = \frac{35 \times 40}{14} = 100$ (A1).
4. Answer: about **100 woodlice**.

**Worked example 4 (explaining limitations, 2 marks).** A student surveys 10 students in her own maths class about school lunches. Give one reason why this sample may not represent the whole school.

- The sample is an **opportunity sample** from one class, so other year groups are not represented (B1).
- It is also very **small** (10 students), so it may not be reliable (B1).
- A better answer: "It is biased because she only asked her own class, so it may not represent the whole school (B1)."

## Exam technique and mark-scheme wording

- **Command words.** "Give one reason why the sample may not be representative" needs a reason tied to the sample: bias, size, missing groups or sampling method. "Estimate the number..." needs a calculation with working.
- **Show the fraction.** In estimate questions, write the proportion as a fraction or decimal first: $\frac{r}{n}$. This often earns an M1 mark even if the final answer is wrong.
- **Use the right population total.** Check whether the question asks about the whole population or one group. Multiply by the total the question gives.
- **Limitations answers.** Name the problem (bias, small sample, not representative) and link it to the population. "The sample is biased because it only includes Year 11 boys, so it may not represent the whole school."
- **Capture–recapture wording.** State the assumption: "assumes the marked woodlice mix back in and can be caught again." This can earn a mark.
- **Rounding.** Round to a sensible whole number for a count of people or animals. Never write "about 250.4 bulbs".
- **Stratified sampling.** Show the share calculation clearly. Always check that the shares add up to the sample size.

## Common examiner mistakes

- **Saying a random sample is always representative.** Random samples can still be small or unlucky. Say "less likely to be biased", not "always representative".
- **Confusing a sample with the population.** The population is the whole group; the sample is the group you measure.
- **Using the sample size as the population.** When estimating totals, multiply by the full population size, not by the number in the sample.
- **Forgetting a method for an estimate.** For capture–recapture, write the proportion equation, not just an answer with no working.
- **Ignoring bias in the question.** If the sample is from one class or self-selected, say it is biased and explain why.
- **Not rounding to a whole number** for a population or count of people or objects.
- **Forgetting to state the limitation** when asked "give one reason". A reason must be a limitation, not "the results were wrong".
- **Mixing up stratified sampling weights.** You must divide by the total population $N$, not just the stratum size.

## Self-check quiz

1. State the difference between a population and a sample.
2. A council has 600 people in Area A and 400 in Area B. A stratified sample of 40 is chosen. How many should come from Area A?
3. A random sample of 50 car seats is tested and 2 are faulty. Estimate how many faulty seats are expected in 4 000.
4. Thandi catches 24 snails, marks them and releases them. Next day she catches 30 snails and 8 are marked. Estimate the number of snails.
5. Give one reason why a self-selected survey may be biased.
6. A student picks every 5th name from a list. Name one way this sampling could be biased.
7. In a sample of 80 students, 36 walk to school. Estimate the number of students who walk to school in a school of 1 200.
8. Explain the difference between sampling variation and measurement error.

```youtube
id: n4lyeQAacOU
title: Using Samples - Corbettmaths
channel: corbettmaths
```
```youtube
id: fEaP-3ocMnQ
title: Stratified Sampling - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. A population is the whole group of interest; a sample is part of the population that is measured. (2 marks)
2. Total $= 600 + 400 = 1000$ (M1). $\frac{600}{1000} \times 40 = 24$ students (A1).
3. Faulty fraction $= \frac{2}{50} = 0.04$ (M1). $0.04 \times 4000 = 160$ (A1).
4. $\frac{24}{N} = \frac{8}{30}$ (M1), so $N = \frac{24 \times 30}{8} = 90$ snails (A1).
5. Only people who choose to reply are counted; these are often people with strong views (B1).
6. The list may have a repeating pattern (for example groups of different types of student), so picking every 5th name may hit the same type each time (B1).
7. Fraction $= \frac{36}{80} = 0.45$ (M1). $0.45 \times 1200 = 540$ students (A1).
8. Sampling variation is the natural difference between two random samples from the same population. Measurement error is a mistake in recording or measuring the data. (2 marks)
