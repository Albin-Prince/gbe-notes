**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** P7 Theoretical possibility spaces and probability · **Tier:** Higher

## What you need to know

A **possibility space** (also called a **sample space**) is the set of every possible outcome of an experiment. Once you have written the whole possibility space, you can work out probabilities by counting:

$$P(\text{event}) = \frac{\text{number of outcomes in the event}}{\text{total number of outcomes in the possibility space}}$$

This rule only works when every outcome is **equally likely**. A fair dice and a fair coin are equally likely. A biased spinner is not.

### Single experiments

For one simple experiment, list the outcomes in order:

- One fair coin: $H$, $T$. There are 2 outcomes and each has probability $\frac{1}{2}$.
- One fair dice: $1, 2, 3, 4, 5, 6$. Each has probability $\frac{1}{6}$.
- A spinner with 4 equal sectors labelled A, B, C, D: each outcome has probability $\frac{1}{4}$.

### Combined experiments: possibility spaces

For two things happening, for example rolling two dice, the possibilities are **pairs**. The clearest way to show them all is a **possibility space diagram**: a grid with one experiment down the side and the other along the top.

Roll two fair dice. Write the first dice down the side and the second dice across the top, then fill each cell with the total:

|  | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | 2 | 3 | 4 | 5 | 6 | 7 |
| **2** | 3 | 4 | 5 | 6 | 7 | 8 |
| **3** | 4 | 5 | 6 | 7 | 8 | 9 |
| **4** | 5 | 6 | 7 | 8 | 9 | 10 |
| **5** | 6 | 7 | 8 | 9 | 10 | 11 |
| **6** | 7 | 8 | 9 | 10 | 11 | 12 |

There are $6 \times 6 = 36$ equally likely cells. Now you can read off any probability by counting cells.

- $P(\text{total } 7) = \frac{6}{36} = \frac{1}{6}$ (the six 7s in the grid).
- $P(\text{total } 12) = \frac{1}{36}$ (one cell).
- $P(\text{total more than } 9) = \frac{6}{36} = \frac{1}{6}$ (the cells 10, 11 and 12: 3, 2 and 1 cells).

Some questions use **two spinners** with different numbers of sectors, for example a 4-sector spinner and a 3-sector spinner. The possibility space is still a grid, with $4 \times 3 = 12$ cells.

### Listing outcomes and counting

If the question asks for outcomes rather than totals, write the pairs themselves, for example $H1, H2, \dots$ for a coin and a dice. A table, grid or tree diagram keeps the list organised. A two-way table is simply a possibility space where the rows and columns are the two outcomes.

### Finding probabilities from a possibility space

1. Draw and complete the possibility space.
2. Count the total number of equally likely outcomes.
3. Count how many outcomes match the event.
4. Write the probability as a fraction and simplify if you can.

Example: two fair coins. The possibility space is $HH, HT, TH, TT$ (4 outcomes). $P(\text{two heads}) = \frac{1}{4}$; $P(\text{one head}) = \frac{2}{4} = \frac{1}{2}$ because both $HT$ and $TH$ count; $P(\text{at least one head}) = \frac{3}{4}$.

### Considering the experiment carefully

Always check what you are told is equally likely:

- Two **fair** dice means all 36 cells are equally likely.
- If the dice is **biased**, the cells are not equally likely and you must use given probabilities instead of counting cells.
- If a spinner has unequal sectors, the area of each sector decides the probability, not the number of labels.

### Using the possibility space with conditions

You can use the possibility space to answer "given that..." questions. For example, "two dice are rolled and the total is more than 9. What is the probability the total is 12?" Count the cells where the total is more than 9 (there are 6) and see how many of those are 12 (one). So the answer is $\frac{1}{6}$. This is the idea of conditional probability: you narrow the possibility space to the condition first.

## Key terms

| Term | Meaning |
| --- | --- |
| Possibility space | The set of all possible outcomes of an experiment |
| Sample space | Another name for the possibility space |
| Equally likely | Every outcome has the same chance of happening |
| Outcome | One possible result of an experiment |
| Event | A set of outcomes we are interested in |
| Theoretical probability | Probability worked out from equally likely outcomes, not from an experiment |
| Bias | When outcomes are not equally likely |
| Grid | A table with one experiment down the side and the other across the top |
| Conditional probability | The probability of an event given that something else has happened |

## Worked examples

**Worked example 1 (2 marks).** Two fair spinners are spun. One has 4 equal sectors numbered 1 to 4, the other has 3 equal sectors numbered 1 to 3. Draw a possibility space for the total and find the probability that the total is 4.

The possibility space has $4 \times 3 = 12$ equally likely outcomes (M1). The totals are:

|  | 1 | 2 | 3 |
| --- | --- | --- | --- |
| **1** | 2 | 3 | 4 |
| **2** | 3 | 4 | 5 |
| **3** | 4 | 5 | 6 |
| **4** | 5 | 6 | 7 |

The 4 appears in 3 cells, so $P(\text{total } 4) = \frac{3}{12} = \frac{1}{4}$ (A1).

**Worked example 2 (3 marks).** Two fair dice are rolled. Find the probability that the total is 8 or more.

There are $6 \times 6 = 36$ equally likely outcomes (M1). From the grid, totals of 8 or more occur in: 8 appears 5 times, 9 appears 4 times, 10 appears 3 times, 11 appears 2 times and 12 appears once. Total $= 5 + 4 + 3 + 2 + 1 = 15$ (M1).

$$P(\text{total } 8 \text{ or more}) = \frac{15}{36} = \frac{5}{12}$$

(A1)

**Worked example 3 (2 marks).** A fair coin is flipped and a fair dice is rolled. List the outcomes where the coin shows heads and the dice shows an even number, and find the probability.

The possibility space is all pairs $H1$ to $T6$, giving $2 \times 6 = 12$ equally likely outcomes (M1). The outcomes are $H2$, $H4$ and $H6$, so

$$P(\text{heads and even}) = \frac{3}{12} = \frac{1}{4}$$

(A1)

**Worked example 4 (3 marks).** Two fair dice are rolled. The total is known to be more than 10. What is the probability that the total is 12?

The cells with total more than 10 are: 11 appears twice ($5+6$, $6+5$) and 12 appears once ($6+6$), so there are 3 outcomes (M1). Of those, 1 gives 12 (M1).

$$P(12 \mid \text{more than } 10) = \frac{1}{3}$$

(A1)

## Exam technique and mark-scheme wording

- **Draw the possibility space unless it is small enough to list.** A clear grid is worth method marks. Label the rows and columns clearly.
- **Check the number of cells.** Write the multiplication, for example $6 \times 6 = 36$, so the marker sees the total.
- **Count carefully after the grid is filled.** Tick or circle the cells that match the event. "At least" includes the boundary value; "more than" does not.
- **Simplify the final fraction** unless the question says otherwise. A decimal or percentage is usually accepted `oe`.
- **Watch for bias.** If the question says "biased", do not count equally likely cells. Use the probabilities given.
- **"Given that" questions.** Narrow the possibility space to the condition first, then count within it. The denominator is the number of outcomes matching the condition, not the whole space.
- **Typical tariffs.** Drawing a possibility space: 1–2 marks. One probability from it: 1–2 marks. A conditional question: 2–3 marks.

## Common examiner mistakes

- **Assuming all outcomes are equally likely when the dice or spinner is biased.** Equal counting only works for equally likely outcomes.
- **Counting outcomes instead of pairs.** Two dice give 36 outcomes, not 12. Each cell of the grid is one outcome.
- **Missing repeats.** $HT$ and $TH$ are different outcomes even though they look the same. Count both.
- **Misreading "at least".** "At least 10" includes 10, 11 and 12. "More than 10" includes only 11 and 12.
- **Forgetting a cell when reading the grid.** Count the cells in a row or column and check against the grid size.
- **Using the whole sample space for a "given that" question.** The denominator must be the number of outcomes in the condition.
- **Forgetting that a total space and an outcome list are different.** Listing outcomes is fine, but the probability calculation needs the total number of equally likely outcomes.
- **Leaving a probability greater than 1 or with a wrong denominator.** Check your answer is between 0 and 1.

## Self-check quiz

1. A fair coin is flipped twice. Write the possibility space and find the probability of getting two tails.
2. Two fair dice are rolled. What is the probability of a total of 5?
3. A fair spinner has 5 equal sectors numbered 1 to 5. It is spun twice. How many equally likely outcomes are there?
4. Two fair dice are rolled. Find the probability that the total is 9 or more.
5. A bag contains 3 red and 2 blue counters. A counter is chosen and returned, then a second is chosen. Write the possibility space for the colours.
6. Two fair dice are rolled and the total is 6. What is the probability that one of the dice shows a 5?
7. A fair coin is flipped and a fair dice is rolled. What is the probability of a head and a number less than 3?
8. A spinner is biased so that $P(\text{red}) = 0.4$, $P(\text{blue}) = 0.35$ and $P(\text{green}) = x$. Find $x$.

```youtube
id: Xqno7W0OUtE
title: Sample Space Diagrams - Corbettmaths
channel: corbettmaths
```

```youtube
id: 2iosRT6knXY
title: Listing Outcomes - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $HH, HT, TH, TT$; $P(TT) = \frac{1}{4}$. (1 mark)
2. $P(5) = \frac{4}{36} = \frac{1}{9}$ (the 4 cells adding to 5). (1 mark)
3. $5 \times 5 = 25$ outcomes. (1 mark)
4. 9 appears 4 times, 10 appears 3, 11 appears 2, 12 appears 1: $\frac{10}{36} = \frac{5}{18}$. (2 marks)
5. $RR, RB, BR, BB$. (1 mark)
6. The ways to make 6 are $1+5, 2+4, 3+3, 4+2, 5+1$ (5 outcomes); 2 of them include a 5, so $\frac{2}{5}$. (2 marks)
7. Outcomes are $H1, \dots, T6$ (12 total); heads with 1 or 2 gives 2 outcomes, so $\frac{2}{12} = \frac{1}{6}$. (1 mark)
8. Probabilities sum to 1, so $x = 1 - 0.4 - 0.35 = 0.25$. (1 mark)
