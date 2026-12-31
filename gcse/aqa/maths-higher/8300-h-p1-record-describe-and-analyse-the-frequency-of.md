**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** P1 Recording, describing and analysing probability experiments · **Tier:** Higher

## What you need to know

An **experiment** (or **trial**) is something that can happen with several possible results — for example, rolling a dice, spinning a spinner or picking a counter from a bag. Each possible result is an **outcome**.

Probability is a number between 0 and 1 that measures how likely an outcome is. We can write it as a fraction, a decimal or a percentage:

- 0 means impossible.
- 1 means certain.
- 0.5 (or $\frac{1}{2}$ or 50%) means equally likely to happen or not happen.

$$\text{Probability} = \frac{\text{number of favourable outcomes}}{\text{total number of equally likely outcomes}}$$

### Recording outcomes in a frequency table

When you do an experiment many times, you record each result. A **frequency table** lists the outcomes and how many times each one happened (its **frequency**). The **total frequency** is the number of trials.

| Outcome | Tally | Frequency |
| --- | --- | --- |
| Red | |||| | 4 |
| Blue | |||| ||| | 8 |
| Green | ||| | 3 |
| **Total** | | **15** |

From this table you can **describe** the results: for example, "blue was the most common outcome" or "green happened least often".

### Relative frequency

**Relative frequency** is the frequency divided by the total number of trials:

$$\text{Relative frequency} = \frac{\text{frequency of outcome}}{\text{total number of trials}}$$

For the table above:

- Relative frequency of blue $= \frac{8}{15} \approx 0.533$.
- Relative frequency of red $= \frac{4}{15} \approx 0.267$.

Relative frequency is an **estimate of the probability**, based on what actually happened. It can be written as a fraction, decimal or percentage. The probabilities of all the outcomes in a frequency table add up to 1.

As the number of trials **increases**, the relative frequency usually gets **closer to the true theoretical probability**. That is why a large number of trials gives a more reliable estimate.

### Frequency trees

A **frequency tree** shows the results of a survey or experiment as a branching diagram. It starts with the total number of people or trials. Each branch splits into two (or more) groups, and the numbers on the end of each branch add up to the number at the start.

Example: in a year group of 100 students, 60 are girls and 40 are boys. Of the girls, 35 walk to school and 25 go by bus. Of the boys, 25 walk to school and 15 go by bus.

```
                  ┌── Walk 35 ── Girls 60 ──┐
Total 100 ────────┤                          ├── ...
                  └── Bus 25 ──             │
                  ┌── Walk 25 ── Boys 40 ───┤
                  └── Bus 15 ──             │
```

To find a probability from a frequency tree, use the number of people in the outcome you want over the total number:

- $P(\text{girl who walks}) = \frac{35}{100} = 0.35$.
- $P(\text{walks to school}) = \frac{35 + 25}{100} = \frac{60}{100} = 0.6$.
- $P(\text{walks}, \text{given that the student is a boy}) = \frac{25}{40} = 0.625$.

The last one is a **conditional probability**: we only look inside the "boys" branch, so the total is 40, not 100.

### Two-way tables

A **two-way table** sorts data by two categories at once. It has **row totals** and **column totals**, and the grand total in the bottom-right.

| Year | Walk | Bus | Total |
| --- | --- | --- | --- |
| Year 10 | 30 | 15 | 45 |
| Year 11 | 25 | 20 | 45 |
| **Total** | **55** | **35** | **90** |

You can **include totals** and use them to find missing values: each row and column must add up to its total, and all the totals must add to the grand total.

From a two-way table:

- $P(\text{Year 10 walks}) = \frac{30}{90} = \frac{1}{3}$.
- $P(\text{walks}, \text{given Year 11}) = \frac{25}{45} = \frac{5}{9}$.

### Describing and analysing results

When a question says **describe** or **comment on** the results, use the numbers you have calculated:

- Say which outcome is **most likely** or **least likely**.
- Compare a relative frequency with the **theoretical probability**.
- Say whether the evidence suggests the spinner or dice is **fair** or **biased**.
- Remember sampling variation: small samples can be misleading. The more trials you do, the more reliable the estimate.

For a fair spinner with 4 equal sections, each section should have theoretical probability $\frac{1}{4} = 0.25$. If 200 spins give relative frequencies 0.26, 0.24, 0.25 and 0.25, the spinner looks fair. If one section has relative frequency 0.5 after 200 spins, the spinner looks biased.

### Expected frequency

If you know the probability, the number of times you **expect** it to happen in $n$ trials is

$$\text{Expected number} = \text{probability} \times n$$

For example, if the probability of a biased coin landing heads is 0.3, then in 250 tosses you expect $0.3 \times 250 = 75$ heads. This is an estimate; the actual number may be close but not exact.

## Key terms

| Term | Meaning |
| --- | --- |
| Outcome | One possible result of an experiment |
| Trial | One run of an experiment (one roll, one spin, one toss) |
| Frequency | The number of times an outcome happens |
| Total frequency | The total number of trials |
| Relative frequency | Frequency ÷ total number of trials |
| Theoretical probability | The probability calculated from equally likely outcomes |
| Frequency tree | A branching diagram that records two or more outcomes |
| Two-way table | A table that sorts data by two categories at once |
| Conditional probability | The probability of an outcome given that another condition holds |
| Expected number | Probability × number of trials |
| Fair | All outcomes are equally likely |
| Biased | Some outcomes are more likely than others |

## Worked examples

**Worked example 1 (frequency table and relative frequency).** A spinner has four sections labelled A, B, C and D. It is spun 50 times and the results are recorded.

| Outcome | A | B | C | D |
| --- | --- | --- | --- | --- |
| Frequency | 12 | 18 | 8 | 12 |

(a) How many times did the spinner land on B? (b) Work out the relative frequency of B. (c) The spinner is designed to be fair. Describe what the results suggest.

1. (a) The frequency of B is **18**. (1 mark)
2. (b) Total frequency $= 12 + 18 + 8 + 12 = 50$. Relative frequency of B $= \frac{18}{50} = 0.36$. (M1 for $\frac{18}{50}$, A1 for 0.36 or 36%)
3. (c) For a fair 4-section spinner each outcome should have probability $\frac{1}{4} = 0.25$. B had relative frequency 0.36, which is much higher, while C was only 0.16. The results suggest the spinner is **biased** towards B. (A1 for correct description with numbers)

**Worked example 2 (frequency tree).** In a school, 150 students were asked which fruit they prefer. 80 are girls and 70 are boys. Of the girls, 45 prefer apples and the rest prefer bananas. Of the boys, 30 prefer apples and the rest prefer bananas.

(a) Complete the frequency tree. (b) Find the probability that a student chosen at random is a boy who prefers bananas. (c) Given that a student prefers apples, find the probability the student is a girl.

1. (a) Girls: $80$, apples $45$, so bananas $80 - 45 = 35$. Boys: $70$, apples $30$, so bananas $70 - 30 = 40$. (M1 for subtracting to find the missing branches)
2. (b) Boys who prefer bananas $= 40$. Total $= 150$. $P = \frac{40}{150} = \frac{4}{15}$. (M1 for $\frac{40}{150}$, A1 for $\frac{4}{15}$)
3. (c) Total who prefer apples $= 45 + 30 = 75$. Girls who prefer apples $= 45$. $P(\text{girl} \mid \text{apples}) = \frac{45}{75} = \frac{3}{5}$. (M1 for $\frac{45}{75}$, A1 for $\frac{3}{5}$ or 0.6)

**Worked example 3 (two-way table with a missing value).** A two-way table shows whether 120 students travel by car or bus.

| | Car | Bus | Total |
| --- | --- | --- | --- |
| Boys | 28 | 32 | 60 |
| Girls | ? | 35 | 60 |
| Total | ? | 67 | 120 |

(a) Complete the table. (b) Find the probability that a randomly chosen student is a girl who travels by car. (c) Give a reason why the school should be cautious about using this survey to make a judgement about all students.

1. (a) Girls by car $= 60 - 35 = 25$. Total by car $= 28 + 25 = 53$. Check: $53 + 67 = 120$. (M1)
2. (b) $P(\text{girl by car}) = \frac{25}{120} = \frac{5}{24}$. (M1 for $\frac{25}{120}$, A1)
3. (c) The survey is only one sample of 120 students. The sample may not represent the whole school, so another survey could give different probabilities. (1 mark)

**Worked example 4 (analysing an experiment).** A coin is tossed 200 times and lands heads 112 times. (a) Work out the relative frequency of heads. (b) The coin is claimed to be fair. Comment on this claim.

1. (a) Relative frequency $= \frac{112}{200} = 0.56$. (M1 for $\frac{112}{200}$, A1 for 0.56)
2. (b) A fair coin should give a relative frequency close to 0.5. 0.56 after 200 tosses is close to 0.5 and could be due to random variation, so the coin may be fair. A larger number of tosses would give a better estimate. (1 mark)

## Exam technique and mark-scheme wording

- "**Work out**" or "**calculate**" a probability: show the fraction (fraction over total), then simplify or convert as asked.
- If the question says "**give your answer as a fraction**", give it in simplest form. If it says "as a decimal" or "as a percentage", convert and round as requested.
- For relative frequency questions, always find the **total frequency** first. AQA mark schemes give M1 for the correct fraction (frequency ÷ total) and A1 for the answer.
- "**Estimate the probability**" means use the **relative frequency** from the experiment, not the theoretical probability.
- "**How many times would you expect**" means use $\text{probability} \times \text{number of trials}$. Do not just report the probability.
- For frequency trees, remember that all branches at each level add to the same total. Fill in the missing branches by subtraction before you calculate any probabilities.
- For two-way tables, use the row total when the question says "**given that** the student is a boy" and the grand total when it does not. Write the condition in words before choosing the denominator.
- When asked to "**describe**" or "**comment on**" a claim (for example, whether a spinner is fair), quote relevant relative frequencies and compare them with the expected value. Do not just say "it is fair" or "it is biased" without numbers.
- A common instruction is "**you may assume the coin is fair**" — that means use theoretical probability $\frac{1}{2}$ for each toss. Never change the theoretical probability to match the results.
- "**With replacement**" means the total stays the same for each pick. "**Without replacement**" means the total goes down after each pick.

## Common examiner mistakes

- **Using the frequency instead of the relative frequency.** The relative frequency is frequency ÷ total trials. $\frac{18}{50} = 0.36$, not 18.
- **Dividing by the wrong total.** In a conditional question ("given that the student is a boy"), use the boys' total, not the grand total.
- **Not finding the total frequency first.** Adding the frequencies wrongly or leaving out a row makes every probability wrong.
- **Forgetting a branch in a frequency tree.** Each pair of branches must add to the number before the split. Check every subtraction.
- **Saying the results "prove" a spinner is fair or biased.** Use cautious language: "the results **suggest** the spinner is biased".
- **Believing a single small experiment is reliable.** Small samples can be misleading; more trials give a better estimate.
- **Thinking relative frequency must equal theoretical probability.** In an experiment the results can be close but not exactly the same; this is random variation.
- **Not comparing with the theoretical probability when asked to comment.** For a fair 6-sided dice, the expected relative frequency is $\frac{1}{6} \approx 0.167$; compare with the observed value.

## Self-check quiz

1. A dice is rolled 80 times. The number 6 comes up 12 times. Write the relative frequency of 6 as a fraction in its simplest form.
2. A frequency table shows outcomes A, B, C with frequencies 9, 14 and 7. What is the total frequency?
3. Using the table in question 2, work out the relative frequency of C as a decimal to 2 decimal places.
4. A biased coin lands heads with probability 0.4. In 150 tosses, how many heads would you expect?
5. A frequency tree: 200 people, 120 are right-handed and 80 are left-handed. Of the right-handed people, 45 play a musical instrument. How many right-handed people do not play an instrument?
6. Using the frequency tree in question 5, find the probability that a randomly chosen person is right-handed and plays an instrument. Give your answer as a fraction in its simplest form.
7. A spinner has 3 equal sections. After 300 spins the relative frequencies of the three outcomes are 0.42, 0.33 and 0.25. What does this suggest about the spinner?
8. In a two-way table, 90 students are surveyed. 50 are boys. 20 boys and 18 girls walk to school. How many students in total walk to school, and what is the probability that a randomly chosen student walks to school?

```youtube
id: E3rVM0OgyJE
title: Frequency Trees - Corbettmaths
channel: corbettmaths
```

```youtube
id: U785Y-QI-K8
title: Two Way Tables - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\frac{12}{80} = \frac{3}{20}$. (1 mark)
2. $9 + 14 + 7 = 30$. (1 mark)
3. $\frac{7}{30} = 0.233\ldots \approx 0.23$. (1 mark)
4. $0.4 \times 150 = 60$ heads. (1 mark)
5. $120 - 45 = 75$ right-handed people do not play an instrument. (1 mark)
6. $\frac{45}{200} = \frac{9}{40}$. (1 mark)
7. The theoretical probability for each section is $\frac{1}{3} \approx 0.33$. The first section has 0.42, which is higher than expected, so the spinner looks biased towards that section (but more spins would give a better estimate). (1 mark)
8. Walk to school $= 20 + 18 = 38$. $P(\text{walks}) = \frac{38}{90} = \frac{19}{45}$. (M1 for $\frac{38}{90}$, A1)
