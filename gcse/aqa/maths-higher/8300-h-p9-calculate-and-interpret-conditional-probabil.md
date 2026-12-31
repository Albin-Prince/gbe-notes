**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** P9 Conditional probability using expected frequencies with two-way tables, tree diagrams and Venn diagrams · **Tier:** Higher

## What you need to know

A **conditional probability** is the probability of something happening **when we already know something else has happened**. The clue in a question is usually the phrase "**given that**", "**if we know**", or "**of the boys**", "**out of the girls**".

For example: "A student is chosen at random. Work out the probability that they walk to school, **given that** they are in Year 10." We already know the student is in Year 11's classmate's year group — Year 10 — so we only look inside the Year 10 group. The rest of the school is ignored.

The big idea: **the condition shrinks the sample space**. Instead of dividing by everyone, you divide only by the people in the condition group.

In symbols, the probability of B given A is written $P(B \mid A)$ and

$$P(B \mid A) = \frac{P(A \text{ and } B)}{P(A)}$$

But you rarely need the formula. It is usually easier to **count** the group the condition names and divide the favourable part by that group's total. This count-based version is what AQA calls using **expected frequencies**: imagine the data as a number of people or items, and count.

### Two-way tables

A **two-way table** sorts data by two categories. The key skill is finding the **totals** first.

| Year | Walk | Bus | Total |
| --- | --- | --- | --- |
| Year 10 | 24 | 16 | 40 |
| Year 11 | 12 | 28 | 40 |
| **Total** | **36** | **44** | **80** |

- $P(\text{walks} \mid \text{Year 10}) = \frac{24}{40} = 0.6$. (Look only along the Year 10 row.)
- $P(\text{Year 11} \mid \text{bus}) = \frac{28}{44} = \frac{7}{11}$. (Look only down the Bus column.)
- $P(\text{does not walk} \mid \text{Year 11}) = \frac{28}{40} = 0.7$.

Notice how the denominator changes every time. The condition tells you which **row total or column total** to divide by.

### Venn diagrams

A **Venn diagram** shows two (or more) sets as circles inside a rectangle. The overlap is the **intersection** (in both sets). Everything outside the circles is **neither**.

Example: in a survey of 200 people, 120 own a car, 70 own a bike and 40 own both.

- Car only $= 120 - 40 = 80$.
- Bike only $= 70 - 40 = 30$.
- Neither $= 200 - (80 + 40 + 30) = 50$.

Now ask conditional questions:

- $P(\text{car} \mid \text{bike}) = \frac{40}{70} = \frac{4}{7}$. (Restrict to the bike circle, which has 70 people.)
- $P(\text{bike} \mid \text{car}) = \frac{40}{120} = \frac{1}{3}$. (Restrict to the car circle, which has 120 people.)
- $P(\text{neither} \mid \text{no car}) = \frac{50}{80} = \frac{5}{8}$. (No car = 30 + 50 = 80 people.)

Remember: the condition can name a set that is **not** a circle (such as "no car" or "not in Year 10"). Work out that group's total first.

### Tree diagrams

A **tree diagram** shows the stages of a combined event. In a conditional question, the probability of a second-stage event depends on the first branch.

Example: a bag has 5 red and 3 blue counters. Two counters are taken without replacement.

- First pick: $\frac{5}{8}$ red, $\frac{3}{8}$ blue.
- After a red is removed: $\frac{4}{7}$ red, $\frac{3}{7}$ blue.
- After a blue is removed: $\frac{5}{7}$ red, $\frac{2}{7}$ blue.

So $P(\text{second red} \mid \text{first red}) = \frac{4}{7}$ and $P(\text{second red} \mid \text{first blue}) = \frac{5}{7}$.

For a harder "given at least one" question, use expected frequencies or ratio counts:

$P(\text{both red} \mid \text{at least one red}) = \frac{P(\text{both red})}{P(\text{at least one red})} = \frac{5/14}{25/28} = \frac{2}{5}$.

The bottom line: when the condition is "at least one red", the new total is only the paths with at least one red, not all 56 paths.

### Expected frequencies

The phrase **expected frequencies** means: instead of probabilities, work with counts in a large imaginary group. For example, "In 1000 spins, how many would you expect…?" Then conditional probability = favourable count ÷ count in the condition group.

This is exactly the counting method, and it works for two-way tables, frequency trees and Venn diagrams. It is often the safest way to avoid dividing by the wrong total.

### Checking independence

A neat test: if $P(B \mid A) = P(B)$, then A has not changed the chance of B, so the events are **independent**. If the two conditional probabilities are different, the events are **dependent**.

For example, if $P(\text{walks} \mid \text{Year 10}) = 0.6$ and $P(\text{walks} \mid \text{Year 11}) = 0.3$, year group and walking are not independent because the probabilities differ.

## Key terms

| Term | Meaning |
| --- | --- |
| Conditional probability | The probability of an event given that another event is known to have happened |
| Condition | The information we already know; it becomes the new total |
| Sample space | All possible outcomes |
| Two-way table | A table sorting data by two categories, with row and column totals |
| Venn diagram | Circles inside a rectangle showing sets and their overlap |
| Intersection | The overlap: elements in both sets |
| Complement | Everything not in the set (for example "not car") |
| Expected frequency | A count worked out as probability × number of trials (or people) |
| Frequency tree | A branching diagram of counts rather than probabilities |
| Independent | One event does not change the probability of the other |

## Worked examples

**Worked example 1 (2 marks).** Using the table below, work out $P(\text{walks} \mid \text{Year 10})$.

| Year | Walk | Bus | Total |
| --- | --- | --- | --- |
| Year 10 | 24 | 16 | 40 |
| Year 11 | 12 | 28 | 40 |
| Total | 36 | 44 | 80 |

- The condition is Year 10, so the denominator is the Year 10 total: 40.
- For example, 24 Year 10 students walk.
- $P(\text{walks} \mid \text{Year 10}) = \frac{24}{40} = \frac{3}{5}$ or $0.6$. (M1 for $\frac{24}{40}$, A1)

**Worked example 2 (3 marks).** In a Venn diagram, 120 people own a car, 70 own a bike and 40 own both. What is the probability that a person chosen at random owns a bike, given that they do not own a car?

- Neither $= 200 - (80 + 40 + 30) = 50$, so "no car" $= 30 + 50 = 80$.
- Of those 80 people, 30 own a bike (bike only).
- $P(\text{bike} \mid \text{no car}) = \frac{30}{80} = \frac{3}{8}$. (M1 for the group total 80, M1 for $\frac{30}{80}$, A1)

**Worked example 3 (2 marks).** A bag has 5 red and 3 blue counters. Two counters are taken without replacement. Work out the probability that the second counter is red, given that the first was blue.

- After a blue is removed, there are 5 red and 2 blue left: 7 counters in total.
- $P(\text{second red} \mid \text{first blue}) = \frac{5}{7}$. (M1 for the new total 7, A1 for $\frac{5}{7}$)

**Worked example 4 (3 marks).** A company has 400 employees: 240 full-time and 160 part-time. 90 of the full-time employees work from home, and 72 of the part-time employees work from home. Are working from home and working full-time or part-time independent? Show your reasoning.

- $P(\text{home} \mid \text{full-time}) = \frac{90}{240} = 0.375$.
- $P(\text{home} \mid \text{part-time}) = \frac{72}{160} = 0.45$.
- The probabilities are different, so the events are not independent. (1 mark for each conditional probability, 1 mark for the conclusion)

## Exam technique and mark-scheme wording

- **Highlight the condition words** before you start: "given that", "of the", "if". Write down the denominator that the condition gives you. This is where most marks are won or lost.
- "**Given that**" means you use a **reduced total**, not the original total. For example, "given that the first is red" leaves one fewer item.
- On a two-way table, the condition "given that the student is in Year 10" means divide by the **row total**. "Given that they take the bus" means divide by the **column total**.
- In a Venn diagram, if the condition is "not A", first add up everything **outside** circle A, then use that as the denominator.
- "**At least one**" conditions need care. Find the total of all outcomes in the condition (often $1 - P(\text{none})$), and use that as the denominator.
- When asked whether two events are **independent**, compare $P(B \mid A)$ with $P(B)$. If they are equal the events are independent; if not, they are dependent.
- Mark scales are usually: **M1** for the correct numerator and denominator, **A1** for the final simplified answer. Show the fraction before simplifying.
- For "expected frequency" questions, write the count clearly: "in 100 people, 35 would…". Use that count in the conditional probability.
- Leave the answer as a fraction in simplest form unless the question asks for a decimal or percentage.
- Answer in context: "the probability that a Year 10 student walks is 0.6".

## Common examiner mistakes

- **Using the whole total instead of the condition total.** "Given that the student is in Year 10" means divide by 40, not 80. Always re-read the condition before dividing.
- **Dividing by the wrong group.** $P(B \mid A)$ uses $A$ as the denominator; $P(A \mid B)$ uses $B$ as the denominator. The "given" group is the bottom.
- **Forgetting to subtract the overlap in a Venn diagram.** "Car only" is 80, not 120. Add the categories inside each circle only once.
- **Missing the "neither" group.** The number outside both circles still counts in the overall total and in "not A" conditions.
- **For "at least one", dividing by the original total.** If the condition says "given at least one is red", the total is only the outcomes with at least one red, not all outcomes.
- **Treating "without replacement" as independent.** After a counter is taken, both the numerator and denominator change. For example, after removing a red from 5 red and 3 blue, the red probability is $\frac{4}{7}$, not $\frac{5}{8}$.
- **Saying the events are independent without comparing probabilities.** You must show $P(B \mid A) = P(B)$, or that the two conditional probabilities are equal, before concluding.
- **Mixing up the condition direction.** "Given that the first was blue, the probability the second is red" is not the same as "given the second is red, the probability the first was blue". Write the fraction using the order in the question.
- **Not simplifying the fraction.** $\frac{24}{40}$ should be written as $\frac{3}{5}$ (or 0.6).

## Self-check quiz

1. Using the two-way table in Worked example 1, work out $P(\text{Year 11} \mid \text{bus})$.
2. Using the same table, work out $P(\text{does not walk} \mid \text{Year 11})$.
3. In a survey of 150 students, 80 study French, 55 study Spanish and 30 study both. Work out $P(\text{Spanish} \mid \text{French})$.
4. Using the same Venn diagram, work out $P(\text{neither} \mid \text{not French})$.
5. A bag has 4 red and 6 green counters. Two are taken without replacement. Work out $P(\text{second green} \mid \text{first red})$.
6. Using the same bag, work out $P(\text{both green} \mid \text{at least one green})$.
7. In a class of 30, 18 are girls. 6 of the girls and 4 of the boys play football. Work out $P(\text{plays football} \mid \text{girl})$.
8. A spinner is spun twice. $P(\text{red} \mid \text{first spin red}) = 0.4$ and $P(\text{red} \mid \text{first spin blue}) = 0.4$. What does this tell you about the two spins?

```youtube
id: nIeMiayWVvw
title: Conditional Probability - GCSE Higher Maths
channel: 1st Class Maths
```

```youtube
id: xhFDlmQUAZo
title: Conditional Probability - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\frac{28}{44} = \frac{7}{11}$. (M1 for $\frac{28}{44}$, A1)
2. $\frac{28}{40} = \frac{7}{10}$ or $0.7$. (M1 for the Year 11 total 40, A1)
3. The overlap is 30 and the French circle is 80, so $\frac{30}{80} = \frac{3}{8}$. (M1 for $\frac{30}{80}$, A1)
4. French only $= 80 - 30 = 50$, Spanish only $= 55 - 30 = 25$, so neither $= 150 - (50 + 30 + 25) = 45$. Not French $= 150 - 80 = 70$. $P(\text{neither} \mid \text{not French}) = \frac{45}{70} = \frac{9}{14}$. (M1 for 45, M1 for 70, A1)
5. After a red is removed there are 3 red and 6 green left, 9 in total: $\frac{6}{9} = \frac{2}{3}$. (M1 for the new total 9, A1)
6. $P(\text{both green}) = \frac{6}{10} \times \frac{5}{9} = \frac{1}{3}$. $P(\text{at least one green}) = 1 - P(\text{both red}) = 1 - \frac{4}{10} \times \frac{3}{9} = 1 - \frac{2}{15} = \frac{13}{15}$. So the answer is $\frac{1/3}{13/15} = \frac{1}{3} \times \frac{15}{13} = \frac{5}{13}$. (M1 for both green, M1 for at least one green, A1)
7. $\frac{6}{18} = \frac{1}{3}$. (M1 for $\frac{6}{18}$, A1)
8. Both conditional probabilities are 0.4, the same. So the second spin is not affected by the first spin: the two spins are independent. (1 mark)
