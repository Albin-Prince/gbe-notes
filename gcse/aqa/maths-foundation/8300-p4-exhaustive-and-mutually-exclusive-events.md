**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** P4 Exhaustive and mutually exclusive events · **Tier:** Foundation

## What you need to know

Probability is always between $0$ and $1$ inclusive:

$$ 0 \le P(A) \le 1 $$

A probability of $0$ means the event is impossible. A probability of $1$ means the event is certain.

### The complement

For any event $A$, the event "not $A$" is called the **complement** of $A$. The two probabilities always add to $1$:

$$ P(\text{not } A) = 1 - P(A) $$

For example, if the probability that it rains is $0.3$, the probability that it does not rain is $1 - 0.3 = 0.7$.

This is useful whenever a question asks for the probability of something not happening, or says "at least one" or "does not".

### Mutually exclusive events

Two events are **mutually exclusive** if they cannot happen at the same time. For example:

- Rolling a 2 and rolling a 5 on one roll of a die are mutually exclusive.
- Choosing a red counter and choosing a blue counter in one pick are mutually exclusive.
- It raining and it not raining are mutually exclusive.

For mutually exclusive events, the probability that one **or** the other happens is the sum of their probabilities:

$$ P(A \text{ or } B) = P(A) + P(B) $$

For example, if $P(\text{rain}) = 0.3$ and $P(\text{snow}) = 0.1$, and rain and snow cannot happen together, then $P(\text{rain or snow}) = 0.3 + 0.1 = 0.4$.

Warning: this rule only works for **mutually exclusive** events. If two events can happen at the same time, you cannot just add their probabilities. For example, being in Year 11 and being left-handed can both happen, so you cannot simply add those probabilities.

### Exhaustive events

A set of events is **exhaustive** if together they cover every possible outcome. The probabilities of an exhaustive set of mutually exclusive events add up to $1$.

For example, a fair six-sided die has six outcomes: 1, 2, 3, 4, 5 and 6. These are mutually exclusive and exhaustive:

$$ \frac{1}{6} + \frac{1}{6} + \frac{1}{6} + \frac{1}{6} + \frac{1}{6} + \frac{1}{6} = 1 $$

If a list of outcomes is not exhaustive, the remaining probability belongs to the missing outcomes.

### Using these rules together

Worked example: A spinner has four colours. The probabilities of three colours are $P(\text{red}) = 0.25$, $P(\text{blue}) = 0.35$ and $P(\text{green}) = 0.2$. The spinner must land on red, blue, green or yellow.

$$ P(\text{yellow}) = 1 - (0.25 + 0.35 + 0.2) = 1 - 0.8 = 0.2 $$

The outcomes are mutually exclusive (the spinner can only land on one colour at a time) and exhaustive (the four colours cover every outcome).

## Key terms

| Term | Meaning |
| --- | --- |
| Mutually exclusive | Events that cannot happen at the same time |
| Exhaustive | A set of events that covers every possible outcome |
| Complement | The event "not A" |
| Probability scale | The scale from $0$ (impossible) to $1$ (certain) |
| Impossible | A probability of $0$ |
| Certain | A probability of $1$ |
| Outcome | One possible result of an experiment |
| Event | A set of one or more outcomes |
| Sum to 1 | The rule that probabilities of all mutually exclusive outcomes add to $1$ |

## Worked examples

**Worked example 1 (2 marks).** A spinner has four colours: red, blue, green and yellow. $P(\text{red}) = 0.25$, $P(\text{blue}) = 0.35$ and $P(\text{green}) = 0.2$. Work out $P(\text{yellow})$.

$0.25 + 0.35 + 0.2 = 0.8$. $P(\text{yellow}) = 1 - 0.8 = 0.2$. *(M1 for subtraction, A1 for 0.2)*

**Worked example 2 (2 marks).** Events $A$ and $B$ are mutually exclusive. $P(A) = 0.35$ and $P(B) = 0.25$. Work out $P(A \text{ or } B)$.

$P(A \text{ or } B) = 0.35 + 0.25 = 0.6$. *(M1 for adding, A1 for 0.6)*

**Worked example 3 (2 marks).** The probability that a bus is late is 0.18. Work out the probability that the bus is not late.

$P(\text{not late}) = 1 - 0.18 = 0.82$. *(M1 for $1 - 0.18$, A1 for 0.82)*

**Worked example 4 (2 marks).** A bag contains only red, blue and green counters. $P(\text{red}) = \frac{1}{4}$ and $P(\text{blue}) = \frac{1}{3}$. Work out $P(\text{green})$.

$P(\text{green}) = 1 - \left(\frac{1}{4} + \frac{1}{3}\right) = 1 - \frac{7}{12} = \frac{5}{12}$. *(M1 for $\frac{1}{4} + \frac{1}{3} = \frac{7}{12}$, A1 for $\frac{5}{12}$)*

## Exam technique and mark-scheme wording

- The command word **work out** means show the calculation. For "not happening", write $1 - P(A)$.
- When asked why events are mutually exclusive, say "they cannot happen at the same time".
- When asked why a set of events is exhaustive, say "they cover all possible outcomes".
- Show the sum of the known probabilities before subtracting from 1. This earns a method mark.
- Use the correct probability rule: add for "or" only when the events are mutually exclusive; multiply for "and" only when events are independent.
- Keep fractions with a common denominator when adding or subtracting. For example, $\frac{1}{4} + \frac{1}{3} = \frac{3}{12} + \frac{4}{12} = \frac{7}{12}$.
- Do not write a probability as a decimal and a fraction in one answer unless asked. Give the form the question asks for.
- AQA maths mark scheme codes: **M** = method mark, **A** = accuracy mark, **B** = independent mark, **ft** = follow through, **cao** = correct answer only, **oe** = or equivalent.

## Common examiner mistakes

- **Adding probabilities of events that are not mutually exclusive.** You can only add when the events cannot happen together.
- **Thinking mutually exclusive means exhaustive.** They are different ideas. Events can be mutually exclusive without covering every outcome.
- **Forgetting to subtract from 1.** $P(\text{not } A)$ is $1 - P(A)$, not $P(A)$.
- **Writing a probability above 1.** If you add probabilities and get more than 1, check whether the events can overlap.
- **Not checking all outcomes are included.** If there are four colours, the four probabilities must sum to 1.
- **Using percentages and decimals together without changing them.** $0.25 = 25\%$. Keep the same form.
- **Not simplifying a fraction.** $\frac{4}{12}$ should be written as $\frac{1}{3}$ if the question asks for simplest form.
- **Forgetting that "not A" always means everything else.** For a die, $P(\text{not a 6}) = 1 - \frac{1}{6} = \frac{5}{6}$.

## Self-check quiz

1. $P(A) = 0.62$. Work out $P(\text{not } A)$.
2. Events $A$ and $B$ are mutually exclusive. $P(A) = 0.28$ and $P(B) = 0.41$. Work out $P(A \text{ or } B)$.
3. A spinner has three colours. $P(\text{red}) = \frac{1}{3}$ and $P(\text{blue}) = \frac{1}{4}$. Work out $P(\text{green})$.
4. A fair die is rolled. Write down $P(\text{not a 4})$.
5. Explain why "rolling an even number" and "rolling a number greater than 4" are not mutually exclusive on a die.
6. A bag contains red, blue and yellow counters. $P(\text{red}) = 0.4$, $P(\text{blue}) = 0.35$. Work out $P(\text{yellow})$.
7. The probability that a team wins is 0.45 and the probability it draws is 0.25. There are only three results: win, draw or lose. Work out $P(\text{lose})$.
8. A and B are mutually exclusive and exhaustive. $P(A) = 2x$ and $P(B) = 3x$. Work out $x$ and $P(A)$.

```youtube
id: achhCbzYMdQ
title: The OR Rule - Corbettmaths
channel: corbettmaths
```

```youtube
id: y9T5ol65mSU
title: Probability of Not Happening - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $P(\text{not } A) = 1 - 0.62 = 0.38$. *(B1)*
2. $P(A \text{ or } B) = 0.28 + 0.41 = 0.69$. *(B1)*
3. $\frac{1}{3} + \frac{1}{4} = \frac{7}{12}$, so $P(\text{green}) = 1 - \frac{7}{12} = \frac{5}{12}$. *(M1 for $\frac{7}{12}$, A1 for $\frac{5}{12}$)*
4. $1 - \frac{1}{6} = \frac{5}{6}$. *(B1)*
5. Rolling a 6 is both even and greater than 4, so the events can happen together. They are not mutually exclusive. *(B1)*
6. $P(\text{yellow}) = 1 - (0.4 + 0.35) = 1 - 0.75 = 0.25$. *(B1)*
7. $P(\text{lose}) = 1 - (0.45 + 0.25) = 1 - 0.7 = 0.3$. *(B1)*
8. $2x + 3x = 1$, so $5x = 1$ and $x = 0.2$. $P(A) = 2 \times 0.2 = 0.4$. *(M1 for $5x = 1$, A1 for $x = 0.2$, A1 for $P(A) = 0.4$)*

