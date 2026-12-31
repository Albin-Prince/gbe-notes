**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** P4 Exhaustive and mutually exclusive events · **Tier:** Higher

## What you need to know

**Probability** is a number between 0 and 1 that measures how likely an event is. A probability of 0 means the event is impossible. A probability of 1 means it is certain. Every other probability sits between them.

Some words help us reason about probability with precision.

### Exhaustive events

A set of events is **exhaustive** when it covers every possible outcome — nothing is left out.

Think of a fair six-sided dice. The events "roll a 1", "roll a 2", "roll a 3", "roll a 4", "roll a 5" and "roll a 6" together are exhaustive: one of them must happen. Because the outcomes cover everything and are equally likely,

$$P(1) + P(2) + P(3) + P(4) + P(5) + P(6) = 1.$$

If a list of outcomes is not exhaustive, the probabilities do **not** add to 1. For example, the events "roll a 1 or 2" and "roll a 3 or 4" leave out 5 and 6, so their probabilities add to $\frac{4}{6}$, not 1.

### Mutually exclusive events

Two events are **mutually exclusive** if they cannot happen at the same time.

- On one dice roll you cannot get a 3 **and** a 5. So "get a 3" and "get a 5" are mutually exclusive.
- On one dice roll you **can** get an even number and a multiple of 3, because 6 is both. So those two events are **not** mutually exclusive.

If events are mutually exclusive, the probability that one of them happens is the sum of their probabilities:

$$P(A \text{ or } B) = P(A) + P(B).$$

### The key property: probabilities sum to 1

The specification says you must:

> apply the property that the probabilities of an exhaustive set of outcomes sum to 1.

> apply the property that the probabilities of an exhaustive set of mutually exclusive events sum to 1.

Put simply: if a set of outcomes is **exhaustive** and **mutually exclusive**, then their probabilities add up to exactly 1.

This is the most useful fact in GCSE probability. It lets you find a missing probability by subtracting everything else from 1:

$$\text{missing probability} = 1 - (\text{sum of all the other probabilities}).$$

### Complementary events

An event and its complement ("not the event") are mutually exclusive and exhaustive, so

$$P(\text{not } A) = 1 - P(A).$$

For example, if a bag has 3 red counters and 7 other counters out of 10, then $P(\text{red}) = \frac{3}{10}$ and $P(\text{not red}) = 1 - \frac{3}{10} = \frac{7}{10}$.

### Tables of probabilities

An exam table can list several outcomes with some probabilities missing. To fill in a gap, add the given probabilities and subtract the total from 1. Check that your answer is between 0 and 1.

| Outcome | Probability |
| --- | --- |
| Red | 0.35 |
| Blue | 0.20 |
| Green | 0.15 |
| Yellow | ? |

The four outcomes are exhaustive and mutually exclusive, so the missing value is $1 - (0.35 + 0.20 + 0.15) = 1 - 0.70 = 0.30$.

### Checking whether events are mutually exclusive

Before you add two probabilities, check for an overlap. If the same outcome can be true for both events, they are **not** mutually exclusive, and simply adding over-counts the overlap.

Example: on a fair dice, let $E$ be "an even number" and $M$ be "a multiple of 3". The outcome 6 is in both. So

- the outcomes satisfying $E$ or $M$ are 2, 3, 4 and 6;
- $P(E \text{ or } M) = \frac{4}{6} = \frac{2}{3} \neq P(E) + P(M) = \frac{1}{2} + \frac{1}{3}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Outcome | One possible result of an experiment or event, such as rolling a 4 |
| Event | A set of outcomes, such as "roll an even number" |
| Exhaustive | Every possible outcome is covered; nothing is left out |
| Mutually exclusive | Events that cannot happen at the same time |
| Complementary event | The event "not A"; its probability is $1 - P(A)$ |
| Probability | A number from 0 to 1 measuring how likely an event is |
| Equally likely | Outcomes with the same probability, such as the six faces of a fair dice |
| Sample space | The full set of possible outcomes |
| Overlap | An outcome that belongs to two events at once |
| Sum to 1 | The total of the probabilities of an exhaustive set of mutually exclusive outcomes is exactly 1 |

## Worked examples

### Worked example 1 — finding a missing probability

A spinner has four sectors. The probabilities of landing on red, blue and green are 0.35, 0.20 and 0.15. The only other colour is yellow. Work out the probability of yellow.

The four colours are exhaustive and mutually exclusive, so their probabilities add to 1.

$$P(\text{yellow}) = 1 - (0.35 + 0.20 + 0.15) = 1 - 0.70 = 0.30.$$

**M1** for subtracting the known probabilities from 1; **A1** for 0.30.

### Worked example 2 — using the complement

A bag contains 3 red, 5 blue and 2 green counters. One counter is chosen at random. Find the probability that it is not red.

There are $3 + 5 + 2 = 10$ counters.

$$P(\text{red}) = \frac{3}{10}, \qquad P(\text{not red}) = 1 - \frac{3}{10} = \frac{7}{10}.$$

**M1** for $1 - \frac{3}{10}$; **A1** for $\frac{7}{10}$ (or 0.7 or 70%).

### Worked example 3 — mutually exclusive or not?

On a fair dice, $E$ is "an even number" and $M$ is "a multiple of 3". Are $E$ and $M$ mutually exclusive? Find $P(E \text{ or } M)$.

They are **not** mutually exclusive, because 6 is both even and a multiple of 3. List the outcomes in $E$ or $M$: 2, 3, 4 and 6.

$$P(E \text{ or } M) = \frac{4}{6} = \frac{2}{3}.$$

**B1** for "not mutually exclusive" with the reason that 6 is in both; **M1** for listing the outcomes; **A1** for $\frac{2}{3}$.

### Worked example 4 — algebra with the sum-to-1 property

A bag contains 4 red, $x$ blue and 3 green counters. $P(\text{red}) = \frac{1}{3}$. Find $x$ and $P(\text{blue})$.

Total counters $= 4 + x + 3 = x + 7$.

$$P(\text{red}) = \frac{4}{x + 7} = \frac{1}{3}.$$

Cross-multiply: $4 \times 3 = 1 \times (x + 7)$, so $12 = x + 7$ and $x = 5$.

Then $P(\text{blue}) = \frac{5}{12}$. Check: $\frac{4}{12} + \frac{5}{12} + \frac{3}{12} = 1$. ✓

**M1** for forming $\frac{4}{x+7} = \frac{1}{3}$; **M1** for solving to $x = 5$; **A1** for $\frac{5}{12}$ or 0.417 (to 3 s.f.).

## Exam technique and mark-scheme wording

- **Always state whether events are exhaustive and/or mutually exclusive** when you use the sum-to-1 property. A common exam phrase is "The events are exhaustive and mutually exclusive, so the probabilities add to 1."
- **To find a missing probability**, show the subtraction: $1 - (\text{sum})$. This earns the method mark even if the arithmetic slips.
- **"Give your answer as a fraction in its simplest form"**: cancel fully, for example $\frac{4}{6} = \frac{2}{3}$. Leaving $\frac{4}{6}$ loses the accuracy mark.
- **Command words**: "work out", "find" and "calculate" need working; "explain" needs a reason; "complete the table" means use the sum-to-1 property.
- **Check for overlap** before adding two events. If an outcome is in both, list the outcomes instead of adding. If you add overlapping events, you have counted the overlap twice.
- Use **1 − P(A)** for "not A" and write the answer in the form the question asks for (fraction, decimal or percentage).
- If a question says "the events are mutually exclusive", then $P(A \text{ and } B) = 0$. Do not assume they are mutually exclusive unless the question says so or you can see that they share no outcomes.
- A probability greater than 1 or less than 0 is impossible — if you get one, re-read the question.

## Common examiner mistakes

1. **Adding probabilities when the events overlap.** For "even or multiple of 3", 6 is counted twice if you just add. List the unique outcomes or subtract the overlap instead.
2. **Thinking "exhaustive" and "mutually exclusive" mean the same thing.** Exhaustive means nothing is left out; mutually exclusive means no two events happen together. You often need both for the probabilities to sum to 1.
3. **Assuming a list is exhaustive without checking.** "Roll a 1 or a 2" and "roll a 3 or a 4" do not cover 5 or 6, so their probabilities do not add to 1.
4. **Forgetting to subtract from 1 for "not".** If $P(\text{red}) = 0.4$, then $P(\text{not red}) = 0.6$, not 0.4.
5. **Rounding too early.** Round each probability only at the end, so the probabilities still add to 1.
6. **Giving a probability above 1 or below 0.** A probability must be between 0 and 1. An answer such as 1.2 shows an error.
7. **Mixing units of probability carelessly.** $0.3 = 30\% = \frac{3}{10}$. Do not add a decimal to a percentage without converting first.
8. **Writing a fraction that is not in simplest form** when the question asks for simplest form.

## Self-check quiz

1. The four outcomes A, B, C and D are exhaustive and mutually exclusive, with $P(A) = 0.25$, $P(B) = 0.35$ and $P(C) = 0.15$. Find $P(D)$.
2. A fair six-sided dice is rolled once. Find $P(\text{a prime number})$ and $P(\text{not a prime number})$.
3. A bag has 7 red, 5 blue and 8 green counters. Find $P(\text{green})$ and $P(\text{not green})$.
4. Events A and B are mutually exclusive with $P(A) = \frac{2}{5}$ and $P(B) = \frac{1}{4}$. Find $P(A \text{ or } B)$ and $P(\text{neither A nor B})$.
5. On a fair dice, are "rolling an even number" and "rolling a prime number" mutually exclusive? Explain your answer.
6. A fair 5-sided spinner is numbered 1 to 5. Find $P(\text{a multiple of 2 or a multiple of 3})$.
7. A biased coin has $P(\text{head}) = 3x$ and $P(\text{tail}) = x$. Find $x$ and $P(\text{head})$.
8. In a game, the probabilities of winning, drawing and losing are $\frac{2}{9}$, $\frac{1}{3}$ and $\frac{4}{9}$. Show that these events are exhaustive, and state any assumption you make.

```youtube
id: sMh8tsW_b_I
title: Mutually Exclusive and Independent Events
channel: Maths Genie
```

```youtube
id: MhQBJ_rX7NQ
title: Probability: Probability of Mutually Exclusive Events - Probability Table (Grade 3) - GCSE Maths
channel: onmaths
```

## Self-check answers

1. $P(D) = 1 - (0.25 + 0.35 + 0.15) = 1 - 0.75 = 0.25$ (1 mark).
2. The prime numbers on a dice are 2, 3 and 5, so $P(\text{prime}) = \frac{3}{6} = \frac{1}{2}$ (1 mark). $P(\text{not prime}) = 1 - \frac{1}{2} = \frac{1}{2}$ (1 mark).
3. Total counters $= 7 + 5 + 8 = 20$. $P(\text{green}) = \frac{8}{20} = \frac{2}{5}$ (1 mark). $P(\text{not green}) = 1 - \frac{2}{5} = \frac{3}{5}$ (1 mark).
4. $P(A \text{ or } B) = \frac{2}{5} + \frac{1}{4} = \frac{8}{20} + \frac{5}{20} = \frac{13}{20}$ (1 mark). $P(\text{neither}) = 1 - \frac{13}{20} = \frac{7}{20}$ (1 mark).
5. No, because 2 is both even and prime (1 mark). The events share an outcome, so they can happen together (1 mark).
6. Outcomes in "multiple of 2" are 2 and 4; in "multiple of 3" is 3. The unique outcomes are 2, 3 and 4, so $P = \frac{3}{5}$ (2 marks: 1 for listing the outcomes, 1 for the answer).
7. The events are exhaustive and mutually exclusive, so $3x + x = 1$, $4x = 1$, $x = \frac{1}{4}$ (1 mark). $P(\text{head}) = 3 \times \frac{1}{4} = \frac{3}{4}$ (1 mark).
8. $\frac{2}{9} + \frac{1}{3} + \frac{4}{9} = \frac{2}{9} + \frac{3}{9} + \frac{4}{9} = \frac{9}{9} = 1$ (1 mark). Assumption: the three events are mutually exclusive (only one can happen in a game) (1 mark).
