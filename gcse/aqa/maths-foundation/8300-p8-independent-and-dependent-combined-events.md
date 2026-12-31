**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** P8 Independent and dependent combined events · **Tier:** Foundation

## What you need to know

A **combined event** is two or more things happening one after the other, such as flipping a coin and then rolling a die, or picking two counters from a bag. To find the probability of a sequence of events, you use a **tree diagram** or the **and/or rules**.

The key question is: does the first event change the chance of the second event?

- **Independent events**: the first event does **not** change the probability of the second. Rolling a die and then rolling it again are independent. Flipping a coin twice is independent.
- **Dependent events**: the first event **does** change the probability of the second. Picking a counter from a bag and **not replacing it** makes the second pick dependent, because there are fewer counters and the numbers have changed.

### The multiplication rule ("and")

When two events are independent, multiply their probabilities to find the probability that both happen:

$$P(A \text{ and } B) = P(A) \times P(B)$$

For two fair coins: $P(\text{heads and heads}) = \frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$.

### The addition rule ("or")

If two events cannot happen at the same time (**mutually exclusive**), add their probabilities:

$$P(A \text{ or } B) = P(A) + P(B)$$

For one fair die: $P(\text{a } 2 \text{ or a } 5) = \frac{1}{6} + \frac{1}{6} = \frac{2}{6} = \frac{1}{3}$. You cannot roll a 2 and a 5 at the same time, so the events are mutually exclusive.

For a combined event with several ways of happening, add the probabilities of the separate ways. For two coins, "exactly one head" can happen as HT or TH, so $P = \frac{1}{4} + \frac{1}{4} = \frac{1}{2}$.

### Tree diagrams

A **tree diagram** shows each stage as a pair of branches. Write the probability on each branch.

For two flips of a fair coin:

- First flip: branches $H$ and $T$, each $\frac{1}{2}$.
- From each branch, second flip: branches $H$ and $T$ again, each $\frac{1}{2}$.

**Multiply along a branch** to find the probability of that path. For example, the path $H$ then $T$ has probability $\frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$. The four path probabilities are $\frac{1}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4}$ and add up to $1$. If you need $P(\text{exactly one head})$, add the two paths $HT$ and $TH$: $\frac{1}{4} + \frac{1}{4} = \frac{1}{2}$.

### Dependent events (without replacement)

When you pick without replacement, the second set of branches changes because the first item is gone.

Example: a bag has 4 red and 3 blue counters (7 in total). Pick two counters without replacement.

- First pick: $P(R) = \frac{4}{7}$, $P(B) = \frac{3}{7}$.
- If the first was red, there are now 3 red and 3 blue (6 in total): $P(R) = \frac{3}{6}$, $P(B) = \frac{3}{6}$.
- If the first was blue, there are now 4 red and 2 blue: $P(R) = \frac{4}{6}$, $P(B) = \frac{2}{6}$.

Then:

- $P(\text{red then red}) = \frac{4}{7} \times \frac{3}{6} = \frac{12}{42} = \frac{2}{7}$.
- $P(\text{red then blue}) = \frac{4}{7} \times \frac{3}{6} = \frac{2}{7}$.
- $P(\text{blue then red}) = \frac{3}{7} \times \frac{4}{6} = \frac{2}{7}$.
- $P(\text{blue then blue}) = \frac{3}{7} \times \frac{2}{6} = \frac{1}{7}$.

Check: $\frac{2}{7} + \frac{2}{7} + \frac{2}{7} + \frac{1}{7} = 1$. A quick check like this catches most tree errors.

## Key terms

| Term | Meaning |
| --- | --- |
| Combined event | Two or more events happening in sequence or together |
| Independent | The first event does not change the probability of the second |
| Dependent | The first event changes the probability of the second |
| Without replacement | The first item is not put back, so the totals change |
| With replacement | The first item is put back, so the probabilities stay the same |
| Mutually exclusive | Events that cannot both happen at the same time |
| Tree diagram | Branches showing each stage of a combined event with probabilities |
| Multiplication rule | $P(A \text{ and } B) = P(A) \times P(B)$ for independent events |
| Addition rule | $P(A \text{ or } B) = P(A) + P(B)$ for mutually exclusive events |
| At least one | One or more; find it using $1 - P(\text{none})$ if that is easier |
| Path probability | The product of the probabilities along a branch of a tree |

## Worked examples

**Worked example 1 (2 marks).** A fair coin is flipped and a fair die is rolled. Work out the probability that the coin shows heads and the die shows a $4$.

The events are independent, so multiply. $P(H) = \frac{1}{2}$, $P(4) = \frac{1}{6}$. *(M1 for multiplying)*
$P(H \text{ and } 4) = \frac{1}{2} \times \frac{1}{6} = \frac{1}{12}$. *(A1)*

**Worked example 2 (3 marks).** Two fair coins are flipped. Work out the probability of exactly one tail.

Draw the tree diagram: the four paths are $HH, HT, TH, TT$, each with probability $\frac{1}{4}$. *(B2 for the tree)*
Exactly one tail can happen as $HT$ or $TH$: $\frac{1}{4} + \frac{1}{4} = \frac{1}{2}$. *(A1)*

**Worked example 3 (4 marks).** A bag has 5 red and 3 blue counters (8 in total). Two counters are picked at random without replacement. Work out the probability that both are red.

First pick: $P(R) = \frac{5}{8}$. After one red is removed, 4 red and 3 blue remain (7 total): $P(R) = \frac{4}{7}$. *(M1 for the second denominator being 7, M1 for $\frac{4}{7}$)*
$P(\text{both red}) = \frac{5}{8} \times \frac{4}{7} = \frac{20}{56} = \frac{5}{14}$. *(A1 for $\frac{20}{56}$, A1 for $\frac{5}{14}$)*

**Worked example 4 (3 marks).** The probability that a student passes maths is $0.7$ and the probability that they pass English is $0.8$. Assume the events are independent. Work out the probability that the student passes both.

$P(\text{both}) = 0.7 \times 0.8 = 0.56$. *(M1, A1)*
(Because the two passes are independent, we can multiply.) *(B1)*

## Exam technique and mark-scheme wording

- Decide first: **with replacement** (independent, same probabilities) or **without replacement** (dependent, totals change). The question will usually say "replaced" or "not replaced".
- On a tree diagram, write a probability on **every** branch. The pair of branches at each point must add to $1$. The probabilities at the ends of all branches must add up to $1$.
- Use **multiply along, add across**: multiply probabilities along a path to get the outcome; add the probabilities of different paths that both count.
- For **without replacement**, always write the new total on the second set of branches. This is where most marks are lost.
- Questions often ask for **at least one**. It is easier to use $P(\text{at least one}) = 1 - P(\text{none})$ when there is only one "none" path.
- Before calculating, ask: can both things happen at once? If not, add. If one follows the other, multiply (checking for independence).
- AQA maths mark scheme codes: **M** = method mark, **A** = accuracy mark, **B** = independent mark, **ft** = follow through, **cao** = correct answer only, **oe** = or equivalent.

## Common examiner mistakes

- **Multiplying when the events are mutually exclusive.** "Rolling a 2 or a 5" is add, not multiply. "Rolling a 2 and then a 5" is multiply.
- **Forgetting to change the denominator without replacement.** After one item is removed, the total drops by $1$. $P(\text{both red})$ from 5 red of 8 is $\frac{5}{8} \times \frac{4}{7}$, not $\frac{5}{8} \times \frac{5}{8}$.
- **Leaving the branch pair not adding to 1.** If one branch is $\frac{3}{7}$, the other must be $\frac{4}{7}$.
- **Adding along a branch or multiplying across paths.** Multiply along the branch for one outcome; add the separate paths for the event you want.
- **Calling all combined events independent.** Without replacement events are dependent.
- **Not simplifying fractions.** $\frac{20}{56} = \frac{5}{14}$.
- **Using probabilities greater than 1 or forgetting a path.** The total of all end-of-branch probabilities must be $1$.
- **Forgetting the "at least one" shortcut.** "At least one head in two flips" is $1 - P(TT) = 1 - \frac{1}{4} = \frac{3}{4}$.

## Self-check quiz

1. A fair coin is flipped twice. Work out $P(\text{heads then tails})$.
2. A fair die is rolled twice. Work out $P(\text{a } 3 \text{ then a } 3)$.
3. A bag has 3 red and 5 blue counters. A counter is chosen and replaced. Work out $P(\text{red twice})$.
4. Use the same bag (3 red, 5 blue). A counter is chosen and not replaced. Work out $P(\text{red then blue})$.
5. Two fair coins are flipped. Work out $P(\text{at least one head})$.
6. A fair spinner has sectors $A, A, B$ and each sector is equally likely. It is spun twice. Work out $P(\text{two } A\text{s})$.
7. A bag has 4 yellow and 2 green counters. Two counters are taken without replacement. Work out $P(\text{both yellow})$.
8. A fair coin is flipped three times. Work out $P(\text{exactly two heads})$.

```youtube
id: Z5BX-LbG7mI
title: Probability Tree Diagrams - GCSE Maths
channel: 1st Class Maths
```

```youtube
id: mUDqgCe-PAo
title: Independent Events - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$. *(M1, A1)*
2. $\frac{1}{6} \times \frac{1}{6} = \frac{1}{36}$. *(M1, A1)*
3. $P(\text{red}) = \frac{3}{8}$, replaced so same again: $\frac{3}{8} \times \frac{3}{8} = \frac{9}{64}$. *(M1, A1)*
4. First pick red $= \frac{3}{8}$. Then 2 red and 5 blue remain (7 total), so $P(\text{blue}) = \frac{5}{7}$. $P = \frac{3}{8} \times \frac{5}{7} = \frac{15}{56}$. *(M1 for $\frac{5}{7}$, A1 for $\frac{15}{56}$)*
5. $P(\text{at least one head}) = 1 - P(TT) = 1 - \frac{1}{4} = \frac{3}{4}$. *(M1, A1)*
6. $P(A) = \frac{2}{3}$ each time: $\frac{2}{3} \times \frac{2}{3} = \frac{4}{9}$. *(M1, A1)*
7. $\frac{4}{6} \times \frac{3}{5} = \frac{12}{30} = \frac{2}{5}$. *(M1 for $\frac{3}{5}$, A1 for $\frac{2}{5}$)*
8. The ways are $HHT$, $HTH$, $THH$, each with probability $\frac{1}{8}$. $P = 3 \times \frac{1}{8} = \frac{3}{8}$. *(M1 for listing, A1 for $\frac{3}{8}$)*

