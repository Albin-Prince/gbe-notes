**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** P2 Randomness, fairness and expected outcomes · **Tier:** Higher

## What you need to know

Probability is a way of measuring how likely something is. It is a number between 0 and 1, where 0 means impossible and 1 means certain. You can write a probability as a fraction, a decimal or a percentage.

An **experiment** is something that can happen with several possible results. Each possible result is an **outcome**. For example, rolling a fair six-sided dice is an experiment, and the outcomes are 1, 2, 3, 4, 5 and 6.

### Randomness and equally likely events

Something is **random** when you cannot predict which outcome will happen. A **fair** dice or a **fair** coin gives every outcome the same chance. When every outcome has the same chance, we say the outcomes are **equally likely**.

For equally likely outcomes:

$$\text{Probability of an outcome} = \frac{\text{number of outcomes you want}}{\text{total number of equally likely outcomes}}$$

Think of a fair dice as six identical doors. You can only open one door, and every door is just as likely as any other. So the probability of rolling a 4 is $\frac{1}{6}$.

- A fair coin has two equally likely outcomes (heads, tails), so $P(\text{heads}) = \frac{1}{2}$.
- A fair six-sided dice has six equally likely outcomes, so $P(\text{rolling a 3}) = \frac{1}{6}$ and $P(\text{rolling an even number}) = \frac{3}{6} = \frac{1}{2}$.
- A fair spinner with sections of equal size has probability $\frac{\text{number of sections you want}}{\text{total number of sections}}$.

If a spinner is **not** fair, the sections are not equally likely. You cannot use the simple counting formula. Instead you must use evidence, such as the relative frequencies from an experiment.

### The probability scale and words of probability

Probabilities always sit on a scale from 0 to 1.

| Word | Meaning | Probability |
| --- | --- | --- |
| Impossible | It can never happen | 0 |
| Unlikely | It has a small chance | Between 0 and 0.5 |
| Even chance (evens) | Equally likely to happen or not | 0.5 |
| Likely | It has a good chance | Between 0.5 and 1 |
| Certain | It must happen | 1 |

The probabilities of **all the outcomes of an experiment add up to 1**. This is very useful: if you know the probability of something happening, the probability of it **not** happening is

$$P(\text{not } A) = 1 - P(A)$$

For example, if the probability that it rains tomorrow is 0.3, the probability that it does not rain is $1 - 0.3 = 0.7$.

### Expected outcomes for multiple future experiments

The word **expected** means "what we would expect on average", not "what will definitely happen".

If an event has probability $p$, and you repeat the experiment $n$ times, the **expected number** of times the event happens is

$$\text{Expected number} = p \times n$$

For example, a fair dice has $P(\text{rolling a 6}) = \frac{1}{6}$. If you roll the dice 60 times, you expect

$$\frac{1}{6} \times 60 = 10 \text{ sixes}$$

This is an average over many repeats. In one run of 60 rolls you might get 8 sixes or 13 sixes. That is normal random variation.

### Several future experiments together

A question may describe more than one experiment, for example:

- Roll a fair dice 30 times **and** flip a fair coin 20 times.
- Spin a spinner twice, then roll a dice once.
- Pick from a bag, replace the counter, and pick again.

Treat each experiment on its own and find its expected number, then add or combine them.

**Example.** A fair dice is rolled 90 times and a fair coin is tossed 40 times. How many sixes and how many heads do you expect in total?

- Expected sixes $= \frac{1}{6} \times 90 = 15$.
- Expected heads $= \frac{1}{2} \times 40 = 20$.
- Total expected successes $= 15 + 20 = 35$.

**Example with two plausible outcomes.** A spinner has 10 equal sections: 3 red and 7 blue. It is spun 50 times. How many times do you expect red, and how many times blue?

- Expected red $= \frac{3}{10} \times 50 = 15$.
- Expected blue $= \frac{7}{10} \times 50 = 35$.
- Check: $15 + 35 = 50$, the total number of spins.

### Randomness does not mean "no pattern"

Random events can look surprisingly streaky. If you toss a fair coin 10 times, getting 7 heads or 7 tails is not unusual. This does **not** mean the coin is unfair. With only a few trials, random variation is large. With many trials, the relative frequency usually settles closer to the theoretical probability.

### Fairness and bias

A game or spinner is **fair** if every player or outcome has the same chance. It is **biased** if some outcomes are more likely than others.

To decide whether an experiment looks fair, compare the **relative frequency** (what actually happened) with the **theoretical probability** (what should happen if it is fair).

- Theoretical probability for a fair 4-section spinner: $\frac{1}{4} = 0.25$ for each section.
- If 400 spins give relative frequencies 0.26, 0.24, 0.25, 0.25, the spinner looks fair.
- If 400 spins give 0.50, 0.17, 0.17, 0.16, the spinner looks biased.

Small samples can mislead. Always look at the number of trials before deciding. A result from 10 spins is weak evidence; a result from 1000 spins is strong evidence.

## Key terms

| Term | Meaning |
| --- | --- |
| Probability | A number from 0 to 1 that measures how likely an event is |
| Outcome | One possible result of an experiment |
| Trial | One run of an experiment (one roll, one spin, one toss) |
| Random | Unpredictable; any outcome could happen |
| Fair | Every outcome is equally likely |
| Equally likely | Every outcome has the same probability |
| Biased | Some outcomes are more likely than others |
| Expected number | Probability × number of trials |
| Theoretical probability | The probability calculated by assuming equally likely outcomes |
| Relative frequency | Frequency ÷ total number of trials (an estimate of probability) |
| Even chance | Probability of 0.5 |
| Sample size | The number of trials carried out |

## Worked examples

**Worked example 1 (expected outcomes).** A fair six-sided dice is rolled 120 times. (a) How many times would you expect to roll a 4? (b) How many times would you expect to roll a number greater than 2?

1. (a) There are 6 equally likely outcomes and one is a 4, so $P(4) = \frac{1}{6}$. Expected number $= \frac{1}{6} \times 120 = 20$. (M1 for $\frac{1}{6} \times 120$, A1 for 20)
2. (b) Numbers greater than 2 are 3, 4, 5, 6, so 4 outcomes out of 6. $P(\text{>2}) = \frac{4}{6} = \frac{2}{3}$. Expected number $= \frac{2}{3} \times 120 = 80$. (M1 for $\frac{4}{6} \times 120$, A1 for 80)

**Worked example 2 (multiple experiments).** A spinner has 5 equal sections: 2 green and 3 yellow. It is spun 80 times. A fair coin is tossed 60 times. (a) How many green spins do you expect? (b) How many heads do you expect? (c) What is the total number of expected "successes" (green spins plus heads)?

1. (a) $P(\text{green}) = \frac{2}{5}$. Expected green $= \frac{2}{5} \times 80 = 32$. (M1, A1)
2. (b) $P(\text{heads}) = \frac{1}{2}$. Expected heads $= \frac{1}{2} \times 60 = 30$. (M1, A1)
3. (c) $32 + 30 = 62$. (A1 ft from parts (a) and (b))

**Worked example 3 (fairness with a spinner).** A spinner has 4 equal sections labelled A, B, C and D. It is spun 300 times and some results are shown: A 78, B 71, C 75, D 76. (a) Explain what the results suggest about the spinner. (b) How many times would you expect A if the spinner is fair?

1. (a) For a fair spinner each section should have probability $\frac{1}{4} = 0.25$. The relative frequencies are $78/300 = 0.26$, $71/300 \approx 0.237$, $75/300 = 0.25$, $76/300 \approx 0.253$. They are all very close to 0.25, so the spinner looks fair. (2 marks: 1 for comparing the relative frequencies with 0.25, 1 for a conclusion of "fair")
2. (b) Expected A $= \frac{1}{4} \times 300 = 75$. (1 mark)

**Worked example 4 (using the complement).** The probability that a biased dice lands on red is 0.35. The dice is rolled 200 times. (a) Work out the probability that it does not land on red. (b) How many times would you expect it to land on red? (c) Explain why you would not be surprised to get exactly 70 reds in 200 rolls.

1. (a) $P(\text{not red}) = 1 - 0.35 = 0.65$. (1 mark)
2. (b) Expected red $= 0.35 \times 200 = 70$. (M1, A1)
3. (c) 70 is the expected number, not a guarantee. Random variation means the actual number could be different, so getting 70 is possible but not certain. (1 mark)

## Exam technique and mark-scheme wording

- "**Work out the expected number**" means use $\text{probability} \times \text{number of trials}$. Show the multiplication, because AQA gives M1 for the method and A1 for the answer.
- "**How many times would you expect**" always uses the theoretical probability when the object is described as fair, and the given probability when it is not.
- When the question says "**give your answer as a fraction**", give it in its simplest form. When it says "as a decimal" or "as a percentage", convert and round as asked.
- For "**explain**" or "**comment on**" a fairness question, quote the relative frequency or expected number and compare it with the theoretical probability. Do not just say "it is fair".
- Use **cautious language**: "the results suggest the spinner is fair" or "the results suggest the coin is biased". Never say the results "prove" anything from a small experiment.
- Always check that probabilities of a full set of outcomes add to 1. If they do not, you have made an error.
- "**At random**" means every item has the same chance of being picked. Use it to decide that outcomes are equally likely.
- For multiple experiments, work out each expected number separately, then add them if the question asks for a total. Watch out for "and" (add) versus "or" (usually add probabilities only when events are mutually exclusive).
- A common instruction is "**with replacement**": the total number of items stays the same each time. "**Without replacement**": the total goes down after each pick.

## Common examiner mistakes

- **Multiplying the wrong way round.** Expected number is $\text{probability} \times \text{trials}$, not $\text{trials} \div \text{probability}$.
- **Treating the expected number as certain.** If you expect 20 sixes in 120 rolls, you may not get exactly 20. It is an average.
- **Using equally likely outcomes on an unfair object.** If the spinner or dice is biased, you cannot count sections or faces. Use the given probability or experimental data.
- **Forgetting the complement.** The probability of not happening is $1 - P(\text{happening})$, not the same value.
- **Not comparing with the theoretical probability when asked to comment.** AQA needs evidence from the numbers, not a guess.
- **Saying a few unusual results prove bias.** With a small number of trials, random variation is expected. Say "the results suggest" and mention the sample size.
- **Adding probabilities of overlapping events incorrectly.** For two separate experiments, add the expected numbers, not the individual outcome probabilities of a single trial.
- **Leaving the probability as a fraction when the question asks for a decimal or percentage.** Follow the form the question asks for.

## Self-check quiz

1. A fair six-sided dice is rolled 90 times. How many times would you expect to roll a 2?
2. A fair coin is tossed 70 times. How many heads would you expect?
3. A spinner has 8 equal sections: 6 blue and 2 red. It is spun 120 times. How many times would you expect it to land on red?
4. The probability that a biased spinner lands on green is 0.4. What is the probability that it does not land on green?
5. A bag contains 5 red, 3 blue and 2 green counters, all identical in size. One counter is picked at random. What is the probability that it is blue?
6. A fair dice is rolled 60 times and a fair coin is tossed 50 times. How many sixes and heads do you expect in total?
7. A coin is tossed 40 times and lands heads 26 times. Comment on whether the coin appears fair. Explain your answer.
8. A spinner with 4 equal sections is spun 400 times. The relative frequencies are A 0.51, B 0.17, C 0.16, D 0.16. What do the results suggest about the spinner? Give a reason.

```youtube
id: -RevYzm2PNk
title: The Probability Scale
channel: Maths Genie
```

```youtube
id: 2iosRT6knXY
title: Listing Outcomes - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $P(2) = \frac{1}{6}$, so expected $= \frac{1}{6} \times 90 = 15$. (M1, A1)
2. $P(\text{heads}) = \frac{1}{2}$, so expected $= \frac{1}{2} \times 70 = 35$. (1 mark)
3. $P(\text{red}) = \frac{2}{8} = \frac{1}{4}$, so expected $= \frac{1}{4} \times 120 = 30$. (M1, A1)
4. $1 - 0.4 = 0.6$. (1 mark)
5. Total counters $= 5 + 3 + 2 = 10$. $P(\text{blue}) = \frac{3}{10}$. (1 mark)
6. Expected sixes $= \frac{1}{6} \times 60 = 10$. Expected heads $= \frac{1}{2} \times 50 = 25$. Total $= 10 + 25 = 35$. (M1, A1)
7. For a fair coin, the expected number of heads is $\frac{1}{2} \times 40 = 20$. The coin gave 26 heads, a relative frequency of $\frac{26}{40} = 0.65$. This is higher than 0.5, but with only 40 tosses this could be random variation. The results do not clearly show bias; a larger number of tosses would give better evidence. (2 marks)
8. For a fair 4-section spinner each relative frequency should be about 0.25. A is 0.51, much higher than 0.25, and B, C and D are about 0.16. The results suggest the spinner is biased towards A. (2 marks)

