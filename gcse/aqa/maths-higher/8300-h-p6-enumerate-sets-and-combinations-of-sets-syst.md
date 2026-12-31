**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** P6 Enumerating sets and combinations systematically · **Tier:** Higher

## What you need to know

**Systematic listing** means writing down all the possible outcomes of an event in a fixed order, so that you cannot miss any and cannot count the same one twice. A **set** is just a collection of outcomes. When you combine two sets, every pair of one choice from each set is one possible result.

A student who has never listed outcomes before should start with the idea of a **set** and an **outcome**:

- An **outcome** is one possible result of an experiment, for example rolling a 2 or picking a red counter.
- A **set** is a list of outcomes, written inside curly brackets, for example $\{1, 2, 3, 4, 5, 6\}$.
- The **universal set** $\xi$ is the set of all possible outcomes you are considering.

### Listing systematically

There are several organised ways to list outcomes. All of them are the same idea: make a place for every possibility, then fill it in a fixed order.

**1. A list in order.** Flip two coins. Write the results in order of the first coin:

- $HH$, $HT$, $TH$, $TT$.

**2. A table or grid.** Roll two dice. Draw a 6-by-6 grid with the first dice down the side and the second dice along the top. Each cell is one outcome. There are $6 \times 6 = 36$ cells.

**3. A tree diagram.** A tree diagram has branches for each stage. For two coins:

```
          ┌── H ── HH
     ┌── H┤
     │    └── T ── HT
Start┤
     │    ┌── H ── TH
     └── T┤
          └── T ── TT
```

Read each path from left to right to get one outcome. The four outcomes are $HH$, $HT$, $TH$, $TT$.

**4. A Venn diagram.** A Venn diagram shows sets as circles inside a rectangle that represents $\xi$. It helps you sort outcomes into groups and count what is in each region.

### The product rule for counting

If there are $m$ choices for the first thing and $n$ choices for the second thing, in a fixed order, there are $m \times n$ combinations. This is called the **product rule for counting**.

Example: a café has 3 sandwich fillings and 4 drinks. The number of different lunches is $3 \times 4 = 12$.

The rule extends to more stages: if there are 3 choices, then 4 choices, then 2 choices, the total is $3 \times 4 \times 2 = 24$.

The product rule only works when the choices are **independent**: each choice in one stage is possible no matter which option was chosen before. If choices are taken **without replacement**, later options shrink:

- 5 cards, choose two without replacement: the first choice has 5 options, then 4 remain, so $5 \times 4 = 20$ ordered pairs.
- If the order of the two cards does not matter, divide by 2: $20 \div 2 = 10$ pairs.

### Sets and Venn diagrams

For two sets $A$ and $B$ inside a universal set $\xi$:

| Notation | Meaning |
| --- | --- |
| $A \cup B$ | A **or** B (everything in $A$ or $B$ or both) |
| $A \cap B$ | A **and** B (only what is in both) |
| $A'$ | **not** A (everything outside $A$) |
| $\in$ | is an element of |
| $\xi$ | the universal set (all outcomes being considered) |

In a Venn diagram the two circles overlap. Write the number in each region, then use the total to check. Every outcome goes in exactly one region. If the question gives a total number and the numbers in the regions add up to less than the total, the missing number goes outside the circles, but still inside $\xi$.

### Tree diagrams

A **tree diagram** shows two or more stages of an experiment. On each branch write the probability of that branch, not the number of outcomes. For each end of the tree, the probability of that path is the product of the probabilities along it.

Example: a bag has 3 red and 2 blue counters. One is picked and not replaced, then another is picked. Draw fully labelled branches with probabilities. The two-stage outcomes are $RR$, $RB$, $BR$, $BB$.

## Key terms

| Term | Meaning |
| --- | --- |
| Outcome | One possible result of an experiment |
| Set | A collection of outcomes, written inside curly brackets |
| Universal set | The set of all outcomes being considered, written $\xi$ |
| Systematic listing | Writing every outcome in a fixed, organised order so none are missed or repeated |
| Sample space | The set of all possible outcomes of an experiment |
| Product rule for counting | If there are $m$ choices then $n$ choices, there are $m \times n$ combinations |
| Without replacement | One item is chosen and not put back, so later choices have fewer options |
| Venn diagram | Circles inside a rectangle used to sort outcomes into sets |
| Union ($A \cup B$) | Everything in $A$ or $B$ or both |
| Intersection ($A \cap B$) | Only what is in both $A$ and $B$ |
| Complement ($A'$) | Everything not in $A$ |
| Tree diagram | A branching diagram showing the outcomes of two or more stages |

## Worked examples

**Worked example 1 (2 marks).** A coin is flipped and a dice is rolled. List all the possible outcomes.

There are 2 choices for the coin and 6 for the dice, so $2 \times 6 = 12$ outcomes (M1). List them in order so none are missed:

$$H1, H2, H3, H4, H5, H6, T1, T2, T3, T4, T5, T6$$

An organised list earns A1 for all 12 with no omissions or repeats.

**Worked example 2 (2 marks).** A password is made of one letter from A, B, C, D and one digit from 0 to 9. How many different passwords are possible?

There are 4 choices for the letter (M1). There are 10 choices for the digit. By the product rule the total is

$$4 \times 10 = 40$$

A1 for 40.

**Worked example 3 (3 marks).** In a class of 30 students, 18 play football ($F$), 14 play rugby ($R$) and 6 play both. Draw a Venn diagram and find how many play neither.

Start with the overlap: 6 play both (M1). Football only $= 18 - 6 = 12$; rugby only $= 14 - 6 = 8$. The total in the circles is $12 + 6 + 8 = 26$. So neither $= 30 - 26 = 4$ (A1).

Check: $12 + 6 + 8 + 4 = 30$. (A1)

**Worked example 4 (3 marks).** A bag has 3 red and 2 blue counters. Two counters are taken at random without replacement. Use a tree diagram to list the outcomes and find the probability that the two counters are different colours.

First pick: $P(R) = \frac{3}{5}$, $P(B) = \frac{2}{5}$.

Second pick: after red, 2 red and 2 blue remain, so $P(R|R)=\frac{2}{4}$, $P(B|R)=\frac{2}{4}$. After blue, 3 red and 1 blue remain, so $P(R|B)=\frac{3}{4}$, $P(B|B)=\frac{1}{4}$ (M1 for the correct second-pick probabilities).

The different-colour outcomes are $RB$ and $BR$:

$$P(RB) = \frac{3}{5}\times\frac{2}{4} = \frac{6}{20}, \qquad P(BR) = \frac{2}{5}\times\frac{3}{4} = \frac{6}{20}$$

$$P(\text{different}) = \frac{6}{20} + \frac{6}{20} = \frac{12}{20} = \frac{3}{5}$$

(A1 for both products, A1 for the final answer).

## Exam technique and mark-scheme wording

- **Command words.** "List all the possible outcomes" means write every one out. "How many combinations" needs a number, usually from the product rule. "Shade the Venn diagram" or "write the numbers in the Venn diagram" tests set notation.
- **Show the structure.** Draw the grid, table, tree or Venn diagram. A clear diagram earns method marks even if you then make an arithmetic slip.
- **Use the product rule when choices multiply.** Write the multiplication clearly: $4 \times 10 = 40$. A bare answer with no working may still get the mark if correct, but working earns method marks.
- **Without replacement means shrinking totals.** Write the new total after the first pick. The most common lost mark is forgetting to reduce the number of items.
- **Check the total.** In a Venn diagram the numbers inside the circles plus the number outside the circles must equal the universal total.
- **Exact values.** Probabilities from a sample space are usually left as fractions in simplest form, with `oe` (or equivalent) allowed for decimals.
- **Typical tariffs.** Listing outcomes: 1–2 marks. Product rule: 1–2 marks. Venn diagram: 2–3 marks. A tree diagram question on this sub-point is usually worth 2–4 marks.

## Common examiner mistakes

- **Listing in a random order.** If you list outcomes randomly, you easily miss one or count one twice. List them in a fixed order, for example all $H$ outcomes first, then all $T$ outcomes.
- **Using the product rule when choices are not independent.** With "without replacement" the second choice has fewer options. The product rule with fixed numbers does not apply.
- **Forgetting to subtract the overlap in a Venn diagram.** Write the overlap first. Football only is $18-6$, not 18.
- **Putting a middle number in the wrong region.** The number in the overlap is the number in **both**, not a total.
- **Using a tree diagram but not changing the second-stage probabilities.** With no replacement, the denominators decrease and the numerators change.
- **Mixing up union and intersection.** $\cup$ is OR (everything in either circle); $\cap$ is AND (only the overlap).
- **Using a probability as a count of outcomes.** On a tree diagram the branches carry probabilities. On a sample-space grid each cell is one equally likely outcome.
- **Forgetting the universal set when filling in a Venn diagram.** Outcomes that fit neither circle still go inside the rectangle, outside the circles.

## Self-check quiz

1. A coin is flipped twice. List all possible outcomes in a systematic order.
2. A menu has 4 starters and 5 main courses. How many different two-course meals are possible?
3. Two dice are rolled. How many outcomes are in the sample space?
4. In a school of 50 students, 30 play netball ($N$), 22 play hockey ($H$) and 10 play both. Using a Venn diagram, find how many play neither.
5. For two sets $A$ and $B$, what does $A \cap B$ mean?
6. A bag contains 4 green and 2 yellow counters. Two are picked without replacement. How many ordered pairs of counters are possible?
7. A code is two letters chosen from A, B, C, D, E with repetition allowed. How many codes are possible?
8. On a tree diagram, the probability of going along a branch is $\frac{2}{5}$. A second branch from that point is $\frac{1}{3}$. What is the probability of following both branches?

```youtube
id: C6nIqYYmq38
title: Systematic Listing
channel: Maths Genie
```

```youtube
id: QeT1T3QIe1s
title: Product Rule for Counting
channel: 1st Class Maths
```

## Self-check answers

1. $HH, HT, TH, TT$. (1 mark)
2. $4 \times 5 = 20$ meals. (1 mark)
3. $6 \times 6 = 36$ outcomes. (1 mark)
4. Overlap $= 10$. Netball only $= 20$, hockey only $= 12$. Total in circles $= 20 + 10 + 12 = 42$. Neither $= 50 - 42 = 8$. (2 marks)
5. $A \cap B$ is the intersection: outcomes that are in both $A$ and $B$. (1 mark)
6. $6 \times 5 = 30$ ordered pairs (the second choice has 5 options left). (1 mark)
7. $5 \times 5 = 25$ codes. (1 mark)
8. $\frac{2}{5} \times \frac{1}{3} = \frac{2}{15}$. (1 mark)
