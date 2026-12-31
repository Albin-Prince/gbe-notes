**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** P8 Independent and dependent combined events · **Tier:** Higher

## What you need to know

A **combined event** is when you look at two or more things happening together, one after the other. For example: flipping two coins, rolling two dice, or taking two counters from a bag without putting them back.

To work out the probability of a combined event, you need to know whether the events are **independent** or **dependent**. That single question decides which method you use.

### Independent events

Two events are **independent** if one event does not change the probability of the other. The outcome of the first event has no effect on the second.

Think of it like two separate friends each flipping their own coin. What one friend gets tells you nothing about what the other friend will get.

For independent events:

$$P(A \text{ and } B) = P(A) \times P(B)$$

**Example.** A fair coin is flipped twice. What is the probability of two heads?

- $P(\text{H}) = \frac{1}{2}$ on the first flip.
- The coin does not remember the first flip, so $P(\text{H}) = \frac{1}{2}$ on the second flip too.
- $P(\text{HH}) = \frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$.

Other examples of independent events:

- Rolling a die and flipping a coin.
- Spinning a spinner twice (when the spinner has no memory, of course!).
- Picking a counter, putting it **back**, and picking again. This is called **with replacement**.

### Dependent events

Two events are **dependent** if one event changes the probability of the other. The first outcome changes the situation for the second.

Think of picking sweets from a bag. If you eat the first sweet instead of putting it back, there are fewer sweets left, so the probabilities change.

The most common case is **without replacement**: you take an item out and keep it out.

For dependent events:

$$P(A \text{ then } B) = P(A) \times P(B \text{ after } A)$$

**Example.** A bag has 5 red and 3 blue counters. Two counters are taken without replacement. What is the probability that both are red?

- First counter: 5 red out of 8 in total, so $P(\text{red}) = \frac{5}{8}$.
- After a red is removed, there are 4 red left out of 7 counters, so the second probability is $\frac{4}{7}$.
- $P(\text{red then red}) = \frac{5}{8} \times \frac{4}{7} = \frac{20}{56} = \frac{5}{14}$.

### Tree diagrams

A **tree diagram** shows the stages of a combined event as branches. Each branch is labelled with its probability. It is the clearest way to handle both independent and dependent problems.

Rules for tree diagrams:

- **Multiply along a branch** to find the probability of that path (for example red then blue).
- **Add between branches** to find the probability of several favourable paths (for example "one red and one blue").
- At each split, the probabilities on the branches **must add to 1**. This is a built-in check.

For two picks without replacement from a bag with 5 red and 3 blue counters, the first branch is $\frac{5}{8}$ (red) and $\frac{3}{8}$ (blue). On the red branch the second split is $\frac{4}{7}$ and $\frac{3}{7}$; on the blue branch it is $\frac{5}{7}$ and $\frac{2}{7}$.

To find $P(\text{different colours})$: add $P(\text{red then blue})$ and $P(\text{blue then red})$:

$$\frac{5}{8} \times \frac{3}{7} + \frac{3}{8} \times \frac{5}{7} = \frac{15}{56} + \frac{15}{56} = \frac{30}{56} = \frac{15}{28}$$

For a bag **with** replacement, the second split is the same as the first ($\frac{5}{8}$ and $\frac{3}{8}$), because the item is put back. Then the events are independent.

### Spotting independent vs dependent questions

| Wording in the question | Type | What happens to the second probability |
| --- | --- | --- |
| Two dice, two coins, two spinners | Independent | Stays the same |
| One of each of two different things | Independent | Stays the same |
| "With replacement" / "put back" | Independent | Stays the same |
| "Without replacement" / "kept" / "eaten" | Dependent | The numerator and/or denominator changes |
| "Given that…" | Conditional | Use the reduced total after the condition |

### The assumptions behind the numbers

A mark-scheme answer uses **underlying assumptions** even when the question does not say them aloud:

- A **fair** coin has $P(\text{heads}) = \frac{1}{2}$; a **fair** die has $P(\text{each face}) = \frac{1}{6}$.
- A spinner's sections are equally likely only if they are the same size.
- "Randomly chosen" means every item has the same chance of being picked.
- Two events are treated as independent unless the question says one affects the other.
- In a real experiment, results can differ from the theoretical probability because of chance. A small difference does not prove bias.

### Other representations

You can also show a combined event with:

- A **sample-space diagram** (a grid of all outcomes). For two dice there are $6 \times 6 = 36$ equally likely outcomes.
- A **two-way table** (e.g. boys/girls vs walks/bus).
- A **Venn diagram** (sets of outcomes with the overlap in the middle).

All of these give the same probabilities: count the favourable outcomes and divide by the total number of equally likely outcomes.

## Key terms

| Term | Meaning |
| --- | --- |
| Combined event | Two or more events happening together or one after another |
| Independent event | An event whose probability is not affected by another event |
| Dependent event | An event whose probability changes after another event |
| With replacement | The item is put back, so the totals stay the same (independent) |
| Without replacement | The item is kept out, so the totals change (dependent) |
| Tree diagram | A branching diagram showing the probability of each stage |
| Sample space | The set of all possible outcomes of an experiment |
| Fair | All outcomes are equally likely |
| Conditional probability | The probability of B when we already know A happened |

## Worked examples

**Worked example 1 (2 marks).** A fair 6-sided die is rolled and a fair coin is flipped. Work out the probability of getting a 4 and a head.

- The die and the coin are independent.
- $P(4) = \frac{1}{6}$ and $P(\text{head}) = \frac{1}{2}$.
- $P(4 \text{ and head}) = \frac{1}{6} \times \frac{1}{2} = \frac{1}{12}$. (M1 for $\frac{1}{6} \times \frac{1}{2}$, A1 for $\frac{1}{12}$)

**Worked example 2 (3 marks).** A bag has 4 red and 6 blue counters. Two counters are taken without replacement. Work out the probability that both counters are blue.

- First counter: 6 blue out of 10, so $\frac{6}{10}$.
- After a blue is removed: 5 blue left out of 9, so $\frac{5}{9}$.
- $P(\text{BB}) = \frac{6}{10} \times \frac{5}{9} = \frac{30}{90} = \frac{1}{3}$. (M1 for the first probability, M1 for the second, A1 for $\frac{1}{3}$)

**Worked example 3 (4 marks).** A spinner has 3 equal sections labelled A, B and C. It is spun twice. Work out the probability of getting one A and one B (in any order).

- Each outcome on one spin has probability $\frac{1}{3}$.
- There are two favourable paths: A then B, and B then A.
- $P(\text{AB}) = \frac{1}{3} \times \frac{1}{3} = \frac{1}{9}$.
- $P(\text{BA}) = \frac{1}{3} \times \frac{1}{3} = \frac{1}{9}$.
- $P(\text{one A and one B}) = \frac{1}{9} + \frac{1}{9} = \frac{2}{9}$. (M1 for finding one path, M1 for both paths, A1 for adding, A1 for $\frac{2}{9}$)

**Worked example 4 (3 marks).** In a class of 30 students, 18 are girls. A student is chosen at random, then a second student is chosen from the remaining students. Explain why these events are not independent, and work out the probability that both are girls (to 3 significant figures).

- After the first student is chosen, one girl has gone and there are 29 students left, so the probability for the second student changes. That makes the events dependent.
- $P(\text{first is a girl}) = \frac{18}{30}$.
- If the first is a girl, $P(\text{second is a girl}) = \frac{17}{29}$.
- $P(\text{both girls}) = \frac{18}{30} \times \frac{17}{29} = \frac{51}{145} \approx 0.352$ (to 3 significant figures). (1 mark for the explanation, M1 for the product, A1 for the answer)

## Exam technique and mark-scheme wording

- **Always state whether the events are independent or dependent** before you calculate, and say why. For "without replacement" write "the probability changes because one counter is removed."
- For an "and" question on independent events, multiply the two probabilities. Mark schemes usually give **M1** for the product $\frac{a}{b} \times \frac{c}{d}$ and **A1** for the simplified answer.
- Use **tree diagrams** for two or more stages. On the diagram, label every branch with a probability. To find the final probability: **multiply along, then add across**.
- When the question says "**one of each**" or "**one of each colour**", remember there are **two orders**. Add both paths. A very common mark is lost by only finding one path.
- Check the answer is between 0 and 1, and give it as a **fraction in its simplest form** unless the question asks for a decimal or percentage.
- "**Given that**" means the sample space has shrunk. Use the reduced total, not the original total.
- "**With replacement**" means the probabilities do not change on the second pick. "**Without replacement**" means they do.
- If asked to "**comment on whether the events are independent**", compare $P(B)$ with $P(B \text{ given } A)$. If they are equal, the events are independent.
- For "**how many would you expect**" in 100 trials, multiply the probability by 100.
- Write a final sentence that answers the question in context (for example "the probability that both counters are blue is $\frac{1}{3}$"), so the examiner can see the answer clearly.

## Common examiner mistakes

- **Multiplying when the events are dependent.** For "without replacement" the second fraction changes. Do not repeat the first probability.
- **Forgetting to subtract from the total as well as the numerator.** After removing one counter from 8, there are 7 left, not 8. For example, $\frac{5}{8} \times \frac{4}{8}$ is wrong; the second fraction is $\frac{4}{7}$.
- **Only counting one order.** "One red and one blue" has two paths: red-blue and blue-red. Add both.
- **Adding along a branch instead of multiplying.** Along a branch you multiply; between branches you add. Mixing these up is the most common error.
- **Forgetting to simplify the fraction.** AQA usually asks for the answer in its simplest form, so $\frac{20}{56}$ should be written as $\frac{5}{14}$.
- **Treating "with replacement" as "without replacement".** If the item is put back, the probabilities do not change.
- **Using the wrong denominator in a "given that" question.** "Given that the first was red" leaves the total one smaller. Always recount the remaining items.
- **Assuming results from a small experiment prove bias.** A small difference from the theoretical probability can be chance. Say "this suggests" and mention that more trials give a better estimate.
- **Mixing up "independent" and "mutually exclusive".** Independent means one does not affect the other; mutually exclusive means they cannot both happen at once.

## Self-check quiz

1. A fair coin is flipped twice. Work out the probability of two tails.
2. A fair 6-sided die is rolled twice. Work out the probability of two 5s.
3. A bag has 3 red and 5 yellow counters. One counter is taken at random and then replaced. Another counter is taken. Work out the probability that both are red.
4. Using the same bag, two counters are taken **without replacement**. Work out the probability that both are yellow.
5. A bag has 4 green and 2 white counters. Two counters are taken without replacement. Work out the probability that they are different colours.
6. A spinner has 4 equal sections labelled 1, 2, 3 and 4. It is spun twice. Work out the probability of getting an even number on both spins.
7. Two events A and B have $P(A) = 0.4$, $P(B) = 0.3$ and $P(A \text{ and } B) = 0.12$. Are the events independent? Explain your answer.
8. A box has 10 pens: 4 blue and 6 black. Two pens are taken without replacement. Work out the probability that at least one pen is blue.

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

1. $\frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$. (1 mark)
2. $\frac{1}{6} \times \frac{1}{6} = \frac{1}{36}$. (1 mark)
3. With replacement, the probabilities stay the same: $\frac{3}{8} \times \frac{3}{8} = \frac{9}{64}$. (M1 for $\frac{3}{8} \times \frac{3}{8}$, A1)
4. $P(\text{Y}) = \frac{5}{8}$, then $\frac{4}{7}$. $\frac{5}{8} \times \frac{4}{7} = \frac{20}{56} = \frac{5}{14}$. (M1 for the first fraction, M1 for the second, A1)
5. There are two paths: green then white $\frac{4}{6} \times \frac{2}{5} = \frac{8}{30}$, white then green $\frac{2}{6} \times \frac{4}{5} = \frac{8}{30}$. Total $= \frac{16}{30} = \frac{8}{15}$. (M1 for one path, M1 for adding the two paths, A1)
6. Even sections are 2 and 4, so $P(\text{even}) = \frac{2}{4} = \frac{1}{2}$. Two spins: $\frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$. (M1 for $\frac{1}{2}$, A1)
7. $P(A) \times P(B) = 0.4 \times 0.3 = 0.12$, which equals $P(A \text{ and } B)$. So the events are independent. (1 mark for comparing the products, 1 mark for the conclusion)
8. $P(\text{neither blue}) = P(\text{black then black}) = \frac{6}{10} \times \frac{5}{9} = \frac{30}{90} = \frac{1}{3}$. So $P(\text{at least one blue}) = 1 - \frac{1}{3} = \frac{2}{3}$. (M1 for the complement, M1 for the black-black product, A1)
