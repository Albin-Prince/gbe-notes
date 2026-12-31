**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** P7 Possibility spaces and theoretical probability · **Tier:** Foundation

## What you need to know

**Probability** is a number between $0$ and $1$ that tells you how likely an event is. A probability of $0$ means impossible, and a probability of $1$ means certain. Everything else sits in between. You can write a probability as a fraction, a decimal or a percentage, and the question tells you which form to use.

The **probability scale** runs from $0$ to $1$. Halfway is $0.5 = \frac{1}{2}$. Events that are more likely than not are greater than $0.5$; events that are less likely than not are less than $0.5$.

### Theoretical probability

**Theoretical probability** is found by reasoning, without doing an experiment. It works when every outcome is **equally likely** (fair). The rule is:

$$P(\text{event}) = \frac{\text{number of favourable outcomes}}{\text{total number of possible outcomes}}$$

For example, for a fair six-sided die:

- $P(\text{a } 4) = \frac{1}{6}$ (one favourable outcome, six possible).
- $P(\text{an even number}) = \frac{3}{6} = \frac{1}{2}$ (three favourable: $2, 4, 6$).
- $P(\text{more than } 4) = \frac{2}{6} = \frac{1}{3}$ (favourable: $5, 6$).

The denominator is the **total** number of outcomes. The numerator is the count of outcomes that match the event.

### Possibility spaces

A **possibility space** (also called a **sample space**) is the list or table of every possible outcome of an experiment. For two events it is often a grid.

Two fair coins: $HH, HT, TH, TT$. Each has probability $\frac{1}{4}$, so:

- $P(\text{two heads}) = \frac{1}{4}$.
- $P(\text{exactly one head}) = \frac{2}{4} = \frac{1}{2}$ (HT and TH).
- $P(\text{at least one head}) = \frac{3}{4}$ (everything except TT).

One die and one coin: the die has $6$ outcomes and the coin has $2$, so the possibility space has $6 \times 2 = 12$ equally likely outcomes.

### The complement

The **complement** of an event is "not that event". The probabilities of an event and its complement add to $1$:

$$P(\text{not } A) = 1 - P(A)$$

For example, if the probability that it rains is $0.3$, the probability that it does not rain is $1 - 0.3 = 0.7$. If $P(\text{win}) = \frac{2}{7}$, then $P(\text{not win}) = \frac{5}{7}$.

### Expected frequency

**Expected frequency** is the number of times you would expect an outcome in a given number of trials:

$$\text{expected frequency} = P(\text{event}) \times \text{number of trials}$$

For example, roll a fair die $60$ times. The expected number of $6$s is $\frac{1}{6} \times 60 = 10$. Expected frequency is an average over many trials; in a real experiment you might get $8$, $9$, $12$ or similar.

### Probabilities must be between 0 and 1

A probability can never be negative and never more than $1$. If your answer is $1.2$ or $\frac{7}{6}$, you have made a mistake. A probability of $0.5$ can be written $\frac{1}{2}$ or $50\%$.

## Key terms

| Term | Meaning |
| --- | --- |
| Probability | A number from 0 to 1 measuring how likely an event is |
| Event | A set of outcomes we are interested in, such as "rolling an even number" |
| Outcome | One possible result of an experiment |
| Equally likely | Every outcome has the same chance, as with a fair die or fair coin |
| Theoretical probability | Probability worked out by counting equally likely outcomes |
| Possibility space | The list or table of all possible outcomes of an experiment |
| Sample space diagram | A grid showing all outcomes of two events |
| Complement | The event "not A"; $P(\text{not } A) = 1 - P(A)$ |
| Expected frequency | Probability × number of trials |
| Trial | One repeat of an experiment |
| Fair | Unbiased; every outcome is equally likely |

## Worked examples

**Worked example 1 (2 marks).** A bag contains 5 red, 3 blue and 2 green counters. A counter is chosen at random. Work out the probability that it is blue. Give your answer as a fraction in its simplest form.

Total counters $= 5 + 3 + 2 = 10$. *(B1)*
$P(\text{blue}) = \frac{3}{10}$. *(A1)*

**Worked example 2 (2 marks).** A fair six-sided die is rolled. Work out the probability that the score is a prime number.

Prime scores on a die are $2, 3$ and $5$, so there are $3$ favourable outcomes. *(M1 for identifying the primes)*
$P(\text{prime}) = \frac{3}{6} = \frac{1}{2}$. *(A1)*

**Worked example 3 (2 marks).** The probability that a biased spinner lands on red is $0.35$. Work out the probability that it does not land on red.

$P(\text{not red}) = 1 - 0.35 = 0.65$. *(M1 for $1 - 0.35$, A1 for $0.65$)*

**Worked example 4 (3 marks).** Two fair spinners each have sectors labelled $1, 2, 3$. The total score is the sum of the two numbers. (a) Complete the possibility space. (b) Work out the probability that the total is $5$.

(a)

| $+$ | 1 | 2 | 3 |
| --- | --- | --- | --- |
| **1** | 2 | 3 | 4 |
| **2** | 3 | 4 | 5 |
| **3** | 4 | 5 | 6 |

There are $9$ equally likely outcomes, and the total $5$ appears in $2$ cells: $(2,3)$ and $(3,2)$. *(B2 for the grid)*
(b) $P(\text{total } 5) = \frac{2}{9}$. *(A1)*

**Worked example 5 (2 marks).** A fair coin is flipped 80 times. Work out the expected number of heads.

Expected number $= \frac{1}{2} \times 80 = 40$. *(M1 for $\frac{1}{2} \times 80$, A1 for 40)*

## Exam technique and mark-scheme wording

- The command word **calculate** or **work out** means show the working: write the fraction $\frac{\text{favourable}}{\text{total}}$ before giving the answer.
- Give the answer in the form asked: "as a fraction in its simplest form", "as a decimal" or "as a percentage". If no form is asked, a simplified fraction or a sensible decimal is fine.
- If a question says **at random**, it means every outcome is equally likely, so you can use the basic rule.
- Read the wording carefully: **at least one** means one or more; **exactly one** means one and no more; **not** means the complement, so use $1 - P(A)$.
- For a **possibility space**, complete the whole grid first. Count the number of cells for the event and divide by the total number of cells. Most marks are for the grid.
- For **expected frequency**, show the multiplication $P \times \text{number of trials}$. Correct to a whole number if the context is a count (you cannot get $9.5$ heads).
- Never write a probability as greater than $1$ or less than $0$. Check your answer is sensible before you finish.
- AQA maths mark scheme codes: **M** = method mark, **A** = accuracy mark, **B** = independent mark, **ft** = follow through, **cao** = correct answer only, **oe** = or equivalent.

## Common examiner mistakes

- **Counting outcomes wrongly.** Make sure the denominator is the total number of equally likely outcomes, not just the ones mentioned in the question.
- **Forgetting a probability cannot exceed 1.** If you get $\frac{7}{6}$ or $1.5$, go back and check the numerator and denominator.
- **Using $1 - P(A)$ when $A$ is not the complement.** "Not red" is the complement of "red"; "blue" is not, unless there are only red and blue.
- **Saying two coins give three outcomes ($HH$, $HT$, $TT$).** There are four: $HH$, $HT$, $TH$, $TT$. HT and TH are different outcomes.
- **Treating expected frequency as exact.** In 60 rolls of a die you might get 8 sixes, not exactly 10. Expected means the average over many trials.
- **Not simplifying fractions.** $\frac{3}{6}$ should be written as $\frac{1}{2}$ when asked for simplest form.
- **Using a coin or die that is not fair as if it were fair.** A biased spinner does not have equal probabilities; use the probabilities given in the question.
- **Not converting a percentage or decimal.** $30\% = 0.3 = \frac{3}{10}$. Convert so you can add, subtract or compare with $1$.

## Self-check quiz

1. A bag has 4 red, 5 blue and 1 green counter. One counter is chosen at random. Work out $P(\text{green})$.
2. A fair die is rolled once. Work out the probability of getting a number greater than $2$.
3. The probability that it snows tomorrow is $0.15$. Work out the probability that it does not snow.
4. Two fair coins are flipped. Work out the probability of getting exactly one tail.
5. A fair spinner has 8 equal sectors numbered $1$ to $8$. Work out the probability of landing on a multiple of $3$.
6. A fair die is rolled 120 times. Work out the expected number of $4$s.
7. A quality check finds that $3\%$ of tiles are faulty. How many faulty tiles would you expect in a batch of 200?
8. A probability is given as $0.4$. Write it as a fraction in its simplest form and as a percentage.

```youtube
id: Xqno7W0OUtE
title: Sample Space Diagrams - Corbettmaths
channel: corbettmaths
```

```youtube
id: WqpwuIsBqWs
title: Probability
channel: Maths Genie
```

## Self-check answers

1. Total $= 10$. $P(\text{green}) = \frac{1}{10}$. *(M1 for 10, A1 for $\frac{1}{10}$)*
2. Outcomes greater than $2$: $3, 4, 5, 6$ (four of them). $P = \frac{4}{6} = \frac{2}{3}$. *(B1 for 4, A1 for $\frac{2}{3}$)*
3. $P(\text{not snow}) = 1 - 0.15 = 0.85$. *(B1)*
4. Outcomes with exactly one tail: $HT$ and $TH$ (two of four). $P = \frac{2}{4} = \frac{1}{2}$. *(M1 for 2 outcomes, A1 for $\frac{1}{2}$)*
5. Multiples of $3$ are $3$ and $6$, so $P = \frac{2}{8} = \frac{1}{4}$. *(B1 for $\frac{2}{8}$, A1 for $\frac{1}{4}$)*
6. $\frac{1}{6} \times 120 = 20$. *(M1, A1)*
7. $0.03 \times 200 = 6$. *(M1, A1)*
8. $0.4 = \frac{2}{5} = 40\%$. *(B1 for $\frac{2}{5}$, B1 for $40\%$)*

