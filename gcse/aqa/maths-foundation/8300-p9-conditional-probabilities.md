**Specification:** AQA GCSE Mathematics 8300 · **Sub-point:** P9 Conditional probabilities · **Tier:** Higher tier only

## What you need to know

> **Higher tier only.** AQA 8300 P9 (conditional probability) is Higher tier content only. Foundation tier students are **not** assessed on this sub-point. It is included here for reference so the Foundation course list is complete.

**Conditional probability** means finding the probability of an event **given that** another event has already happened. The words "given that" are the clue. When you know something has happened, the set of possible outcomes shrinks, so the denominator changes.

For example, roll a fair die and you are told the score is even. What is the probability it is a $6$?

- Without the information: $P(6) = \frac{1}{6}$ (6 possible outcomes).
- Given it is even: the only possibilities are $2, 4, 6$ (3 outcomes). So $P(6 \mid \text{even}) = \frac{1}{3}$.

The vertical line $\mid$ is read as "given that". The sample space has changed from $\{1, 2, 3, 4, 5, 6\}$ to $\{2, 4, 6\}$.

### Using a two-way table

Two-way tables are the most common way AQA tests conditional probability. Read the question to find which row or column is the "given" group. Then the denominator is the total of that row or column, not the grand total.

Example: 100 students were asked whether they own a phone.

| | Phone | No phone | Total |
| --- | --- | --- | --- |
| Year 10 | 42 | 8 | 50 |
| Year 11 | 45 | 5 | 50 |
| **Total** | **87** | **13** | **100** |

- $P(\text{owns a phone}) = \frac{87}{100}$ (from the grand total).
- $P(\text{owns a phone} \mid \text{Year 10}) = \frac{42}{50} = \frac{21}{25}$ (denominator is the Year 10 total, 50).
- $P(\text{Year 11} \mid \text{owns a phone}) = \frac{45}{87} = \frac{15}{29}$ (denominator is the phone total, 87).

### Using a Venn diagram

For a Venn diagram, the "given" set becomes the new universal set. Suppose in a class of 30, 18 play football, 12 play tennis and 7 play both.

- $P(\text{tennis} \mid \text{football}) = \frac{n(\text{football and tennis})}{n(\text{football})} = \frac{7}{18}$.
- $P(\text{football} \mid \text{tennis}) = \frac{7}{12}$.

Only count inside the given circle, and write the number in the overlap on top.

### Using a tree diagram

For a two-stage experiment, the second-stage probability depends on the first-stage outcome. You read the probability straight off the second branch, for that already-chosen first branch.

Example: a bag has 4 red and 6 blue counters. Two counters are taken without replacement.

- $P(\text{red first}) = \frac{4}{10}$.
- $P(\text{red second} \mid \text{red first}) = \frac{3}{9}$.

The conditional probability is the probability on the second branch.

### The formula (Higher tier)

For two events $A$ and $B$:

$$P(B \mid A) = \frac{P(A \text{ and } B)}{P(A)}$$

For example, if $P(A) = 0.5$, $P(B) = 0.4$ and $P(A \text{ and } B) = 0.2$, then $P(B \mid A) = \frac{0.2}{0.5} = 0.4$. This also shows the events are independent because $P(B \mid A) = P(B)$.

### Using expected frequencies

Sometimes a question describes expected frequencies in a large group and asks what you would expect in a subgroup. Treat the subgroup total as the new denominator. For example, "Of 200 people, 120 own a car; 30 of those who own a car cycle to work." Then $P(\text{cycles} \mid \text{owns a car}) = \frac{30}{120} = \frac{1}{4}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Conditional probability | The probability of an event given that another event has happened |
| Given that | The condition; the group you are choosing from |
| $P(B \mid A)$ | The probability of $B$ given that $A$ has happened |
| Two-way table | A table sorting data by two categories, with totals |
| Venn diagram | A diagram showing sets and their overlap |
| Tree diagram | A diagram showing stages of a combined event with probabilities |
| Sample space | All possible outcomes of an experiment |
| Without replacement | The first item is not put back, so later probabilities change |
| Independent events | Events where one does not change the probability of the other |
| Expected frequency | Probability × number of trials |

## Worked examples

**Worked example 1 (2 marks).** A fair die is rolled. Given that the score is greater than $3$, work out the probability that the score is $5$.

The given group is $\{4, 5, 6\}$ (3 outcomes). *(B1 for identifying the group)*
$P(5 \mid >3) = \frac{1}{3}$. *(A1)*

**Worked example 2 (3 marks).** The table shows 80 students' travel to school.

| | Bus | Walk | Total |
| --- | --- | --- | --- |
| Boys | 18 | 22 | 40 |
| Girls | 12 | 28 | 40 |
| **Total** | **30** | **50** | **80** |

One student is chosen at random. Work out the probability that the student is a boy, given that the student walks to school.

The given group is the walkers: 50 students. *(B1)*
Boys who walk: 22. *(M1)*
$P(\text{boy} \mid \text{walk}) = \frac{22}{50} = \frac{11}{25}$. *(A1)*

**Worked example 3 (3 marks).** In a Venn diagram, 50 people were asked about tea and coffee. 30 drink tea, 25 drink coffee and 10 drink both. Work out the probability that a person chosen at random drinks coffee, given that they drink tea.

Given tea: 30 people. *(B1)*
Drink both tea and coffee: 10.
$P(\text{coffee} \mid \text{tea}) = \frac{10}{30} = \frac{1}{3}$. *(M1, A1)*

**Worked example 4 (3 marks).** A bag has 5 red and 3 blue counters. Two counters are taken without replacement. Work out the probability that the second counter is blue, given that the first was red.

After a red counter is removed, there are 4 red and 3 blue counters, 7 in total. *(B1 for the 7 total)*
$P(\text{blue second} \mid \text{red first}) = \frac{3}{7}$. *(A1)*

## Exam technique and mark-scheme wording

- The words **given that** or **if** tell you this is conditional probability. Underline them.
- Find the **given group** first. That group's total is your denominator. Do not use the grand total unless the given event is "everyone".
- In a two-way table, highlight the row or column named after "given that". Read the required count from inside that row or column.
- In a Venn diagram, shade the given circle or set. Count the overlap for the numerator and the whole given set for the denominator.
- On a tree diagram, the answer is the probability on the **second** branch under the given first outcome.
- Write the answer as a fraction in simplest form unless a decimal or percentage is asked for.
- Use the formula $P(B \mid A) = \frac{P(A \text{ and } B)}{P(A)}$ when probabilities are given rather than counts.
- AQA maths mark scheme codes: **M** = method mark, **A** = accuracy mark, **B** = independent mark, **ft** = follow through, **cao** = correct answer only, **oe** = or equivalent.

## Common examiner mistakes

- **Using the grand total as the denominator.** "Given that the student walks" means the denominator is the number of walkers, not all 80 students.
- **Swapping the condition.** $P(\text{boy} \mid \text{walk})$ and $P(\text{walk} \mid \text{boy})$ are different. Read which way round the condition goes.
- **Forgetting the overlap count.** In a Venn diagram, $P(\text{coffee} \mid \text{tea})$ uses the overlap (10), not the "coffee only" part.
- **Using the first-branch probability on a tree.** The conditional probability is on the second branch, after the first event is known.
- **Not changing the denominator without replacement.** After a counter is removed, the total is $7$, not $8$.
- **Confusing conditional probability with independence.** If $P(B \mid A) = P(B)$, the events are independent; otherwise they are not.
- **Rounding too early.** Keep exact fractions until the final answer.
- **Forgetting the condition can shrink the sample space.** Given even on a die, there are 3 outcomes, not 6.

## Self-check quiz

1. A fair die is rolled. Given that the score is even, work out $P(\text{the score is } 4)$.
2. A fair die is rolled. Given that the score is prime, work out $P(\text{the score is } 2)$.
3. In a class of 60, 25 play football, 20 play tennis and 8 play both. Work out $P(\text{tennis} \mid \text{football})$.
4. Use the same class. Work out $P(\text{football} \mid \text{tennis})$.
5. 100 people were surveyed. 40 are men and 60 are women. 18 of the men wear glasses. Work out $P(\text{wears glasses} \mid \text{man})$.
6. A bag has 4 red and 6 blue counters. Two are taken without replacement. Work out $P(\text{red second} \mid \text{blue first})$.
7. $P(A) = 0.6$, $P(B) = 0.5$, $P(A \text{ and } B) = 0.3$. Work out $P(B \mid A)$.
8. Two fair coins are flipped. Given that at least one is a head, work out $P(\text{both are heads})$.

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

1. Even outcomes: $\{2, 4, 6\}$, so $P(4 \mid \text{even}) = \frac{1}{3}$. *(B1)*
2. Prime outcomes: $\{2, 3, 5\}$, so $P(2 \mid \text{prime}) = \frac{1}{3}$. *(B1)*
3. Given football: 25 students. Overlap: 8. $P = \frac{8}{25}$. *(M1 for 25, A1 for $\frac{8}{25}$)*
4. Given tennis: 20. Overlap: 8. $P = \frac{8}{20} = \frac{2}{5}$. *(M1, A1)*
5. Given men: 40. Glasses among men: 18. $P = \frac{18}{40} = \frac{9}{20}$. *(M1, A1)*
6. After a blue counter is removed, 4 red and 5 blue remain, 9 in total: $P = \frac{4}{9}$. *(M1 for 9, A1)*
7. $P(B \mid A) = \frac{P(A \text{ and } B)}{P(A)} = \frac{0.3}{0.6} = 0.5$. *(M1, A1)*
8. Given at least one head: outcomes $\{HH, HT, TH\}$ (3). Both heads: $HH$ (1). $P = \frac{1}{3}$. *(M1 for 3 outcomes, A1)*

