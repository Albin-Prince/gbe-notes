**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** P6 Enumerating sets and combinations · **Tier:** Foundation

## What you need to know

**Enumerating** means listing every possible outcome in an organised, systematic way. If you list outcomes at random you will miss some or write some twice. AQA often asks you to "list all the possible outcomes" or "write down all the combinations", and the marks are for being complete and for not repeating yourself.

The word **systematic** means you follow an order. The simplest order is to **fix one item and change the other**, then move to the next item. This guarantees every outcome appears exactly once.

### Listing systematically

Suppose you spin a spinner with sectors labelled $1, 2, 3$ and flip a coin ($H$ or $T$). Put the spinner first and fix it at $1$:

- $1H$, $1T$ (spinner $1$, coin $H$ or $T$)

Then fix the spinner at $2$:

- $2H$, $2T$

Then fix it at $3$:

- $3H$, $3T$

That gives all $3 \times 2 = 6$ outcomes, each written once. Notice the pattern: for each spinner value we listed the coin outcomes in the order $H$ then $T$. Any fixed order is fine as long as you stick to it.

### Tables and grids (sample space diagrams)

A **sample space diagram** is a table or grid that shows every outcome of two events. Put one event down the side and the other across the top. Each cell is one outcome. For two fair dice, there are $6 \times 6 = 36$ cells.

| $+$ | 1 | 2 | 3 |
| --- | --- | --- | --- |
| **1** | 2 | 3 | 4 |
| **2** | 3 | 4 | 5 |
| **3** | 4 | 5 | 6 |

This grid shows the totals of two fair 3-sided spinners. Reading the grid: total $2$ appears once, $3$ twice, $4$ three times, $5$ twice, $6$ once. You can use the grid to find probabilities, for example $P(\text{total } 4) = \frac{3}{9} = \frac{1}{3}$.

### Venn diagrams

A **Venn diagram** shows sets as circles inside a rectangle. The rectangle is the **universal set** $\xi$ (everything we are interested in). It is a way of sorting data into groups and their overlaps.

For 25 students: 12 play football, 9 play tennis, and 4 play both.

- Football only $= 12 - 4 = 8$
- Tennis only $= 9 - 4 = 5$
- Both $= 4$
- Neither $= 25 - (8 + 4 + 5) = 8$

Set notation you need:

- $A \cap B$ means **intersection**: in both $A$ and $B$ ("and").
- $A \cup B$ means **union**: in $A$ or $B$ or both ("or").
- $A'$ means the **complement**: not in $A$.
- $n(A)$ means the **number of elements** in set $A$.

For a student picked at random: $P(\text{football}) = \frac{12}{25}$, $P(\text{neither}) = \frac{8}{25}$, $P(\text{football or tennis}) = \frac{12 + 9 - 4}{25} = \frac{17}{25}$ (subtract $4$ because the "both" students were counted twice).

### Two-way tables

A **two-way table** sorts data using two categories, one across the top and one down the side. The row totals and column totals usually go in a "Total" row and column. Fill in the missing numbers using the totals: every row and every column must add up.

### Tree diagrams

A **tree diagram** shows the stages of a combined event as branches. For two coin flips:

- First flip: branches $H$ and $T$, each with probability $\frac{1}{2}$.
- From each branch, second flip: branches $H$ and $T$ again, each with probability $\frac{1}{2}$.

Multiply along a branch to find the probability of an outcome. There are $2 \times 2 = 4$ outcomes: $HH, HT, TH, TT$. Each has probability $\frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$, so the four probabilities add to $1$.

## Key terms

| Term | Meaning |
| --- | --- |
| Outcome | One possible result of an experiment |
| Enumerate | List all the possible outcomes systematically |
| Systematic | In a fixed order, so none are missed or repeated |
| Sample space diagram | A table or grid showing all outcomes of two events |
| Venn diagram | Circles inside a rectangle showing sets and overlaps |
| Universal set ($\xi$) | The rectangle in a Venn diagram; all the items being considered |
| Intersection ($A \cap B$) | Elements in both set $A$ and set $B$ |
| Union ($A \cup B$) | Elements in set $A$ or set $B$ or both |
| Complement ($A'$) | Elements not in set $A$ |
| Two-way table | A table sorting data by two categories, with totals |
| Tree diagram | Branches showing the stages of a combined event |
| Mutually exclusive | Events that cannot both happen at the same time |

## Worked examples

**Worked example 1 (2 marks).** A café sells a drink and a snack. The drinks are tea ($T$) or coffee ($C$). The snacks are cake ($K$), crisps ($P$) or fruit ($F$). List all the possible combinations of one drink and one snack.

Fix the drink and vary the snack:

- $TK$, $TP$, $TF$
- $CK$, $CP$, $CF$

There are $2 \times 3 = 6$ combinations. *(B2; lose a mark if one is missing or repeated)*

**Worked example 2 (3 marks).** Two fair spinners each have sectors labelled $1, 2, 3$. The total score is the sum of the two numbers.

(a) Complete the sample space diagram. *(B2)*
(b) Work out the probability that the total is $4$. *(A1)*

(a) The diagram is:

| $+$ | 1 | 2 | 3 |
| --- | --- | --- | --- |
| **1** | 2 | 3 | 4 |
| **2** | 3 | 4 | 5 |
| **3** | 4 | 5 | 6 |

(b) Total $4$ occurs in cells $(1,3)$, $(2,2)$ and $(3,1)$, so $3$ of the $9$ outcomes give $4$. $P(4) = \frac{3}{9} = \frac{1}{3}$. *(A1)*

**Worked example 3 (2 marks).** In a class of 30 students, 16 study French, 15 study Spanish and 6 study both. Draw a Venn diagram and find the probability that a student chosen at random studies French or Spanish.

French only $= 16 - 6 = 10$. Spanish only $= 15 - 6 = 9$. Both $= 6$. Neither $= 30 - (10 + 6 + 9) = 5$. *(M1 for the regions)*

$P(\text{French or Spanish}) = \frac{10 + 6 + 9}{30} = \frac{25}{30} = \frac{5}{6}$. *(A1)*

**Worked example 4 (3 marks).** A bag has 5 counters: 3 red and 2 blue. A counter is taken at random, replaced, and a second counter is taken. (a) Draw a tree diagram. (b) Work out the probability of two red counters.

(a) First pick: $P(R) = \frac{3}{5}$, $P(B) = \frac{2}{5}$. Because the counter is replaced, the second pick has the same probabilities. *(B2 for the tree)*

(b) The branch $R$ then $R$ has probability $\frac{3}{5} \times \frac{3}{5} = \frac{9}{25}$. *(M1 for multiplying, A1 for $\frac{9}{25}$)*

## Exam technique and mark-scheme wording

- The command word **list** means every outcome must appear once. Work in a fixed order and check the count: if there are $3$ of one thing and $4$ of another, there should be $3 \times 4 = 12$ outcomes.
- For **sample space diagrams**, complete the whole grid first, even if the question only asks for one probability. Most of the marks are for filling the grid correctly.
- Read the probability from the grid by counting cells: $P(\text{event}) = \frac{\text{number of cells for the event}}{\text{total number of cells}}$.
- In a **Venn diagram** question, write the number in the overlap first, then work outwards. The numbers in all regions must add up to the universal set total.
- Use the correct set notation: $\cap$ for "and" (intersection), $\cup$ for "or" (union), and a dash $'$ for "not" (complement).
- If the question says "chosen at random", the denominator is the total number of people or items, not the size of one circle.
- A **tree diagram** must show probabilities on every branch, and the branches from each point must add to $1$. Multiply along branches to find the probability of a sequence of outcomes.
- For a **two-way table**, use row and column totals to find missing values. Show the subtraction or addition you did.
- AQA maths mark scheme codes: **M** = method mark, **A** = accuracy mark, **B** = independent mark, **ft** = follow through, **cao** = correct answer only, **oe** = or equivalent.

## Common examiner mistakes

- **Listing outcomes in a random order.** This causes repeats and missing outcomes. Correct: fix one item and work through the others in order.
- **Forgetting some outcomes.** Check the total number: it should be the number of choices for the first thing multiplied by the number of choices for the second thing.
- **Putting a number in the overlap of a Venn diagram that already includes "both".** Work out "only" regions by subtracting the overlap: football only $= 12 - 4$, not $12$.
- **Forgetting to subtract the overlap when finding "A or B".** For $P(\text{French or Spanish})$, the "both" students must not be counted twice: $16 + 15 - 6$.
- **Writing probabilities on a frequency tree, or frequencies on a probability tree.** Read the diagram labels: probabilities are between $0$ and $1$; frequencies are counts.
- **Not making tree branches add to 1.** The probabilities leaving each point must sum to $1$.
- **Using the wrong denominator in a Venn diagram question.** The denominator is the total, including the group outside both circles.
- **Giving an answer as an unsimplified fraction when asked for simplest form.** For example, write $\frac{5}{6}$ rather than $\frac{25}{30}$ when the question says "in its simplest form".

## Self-check quiz

1. A sandwich shop offers white ($W$) or brown ($B$) bread with cheese ($C$), ham ($H$) or egg ($E$). List all the possible fillings and bread combinations.
2. Two fair coins are flipped. List all the possible outcomes.
3. In a class of 20, 10 play football and 8 play rugby and 3 play both. How many play neither?
4. In a school of 50 students, 30 walk and 20 cycle. How many students are counted if you add $30 + 20$? Explain why this is wrong if every student does one or the other.
5. A bag has 4 red and 6 blue counters. A counter is chosen and replaced. Write down the probability of red on each pick, and the probability of two reds.
6. A sample space grid for two fair spinners shows totals from 2 to 8 with 16 equally likely outcomes. How many outcomes give a total of 5? (List them.)
7. In a Venn diagram, $\xi$ has 40 members, $A$ has 18 members, $B$ has 22 members and $5$ are in both. How many are in neither?
8. A tree diagram has first branches with probability $\frac{2}{5}$ and $\frac{3}{5}$. What is the probability of the event with probability $\frac{2}{5}$ followed by another event with probability $\frac{2}{5}$?

```youtube
id: Xqno7W0OUtE
title: Sample Space Diagrams - Corbettmaths
channel: corbettmaths
```

```youtube
id: C6nIqYYmq38
title: Systematic Listing
channel: Maths Genie
```

## Self-check answers

1. $WC, WH, WE, BC, BH, BE$. *(B2; all six, no repeats)*
2. $HH, HT, TH, TT$. *(B2)*
3. Neither $= 20 - (10 + 8 - 3) = 20 - 15 = 5$. *(M1 for $10 + 8 - 3$, A1 for 5)*
4. $30 + 20 = 50$. This double-counts anyone who both walks and cycles. The correct total is $50 - \text{(both)}$ if some students do both, or use a Venn diagram. *(B1 for 50, B1 for the explanation)*
5. $P(\text{red}) = \frac{4}{10} = \frac{2}{5}$ on each pick. $P(\text{two reds}) = \frac{2}{5} \times \frac{2}{5} = \frac{4}{25}$. *(M1, A1)*
6. The total-5 outcomes are $(1,4), (2,3), (3,2), (4,1)$, so $4$ outcomes. *(B1 for the list, B1 for 4)*
7. Union $= 18 + 22 - 5 = 35$. Neither $= 40 - 35 = 5$. *(M1 for 35, A1 for 5)*
8. Multiply along the branches: $\frac{2}{5} \times \frac{2}{5} = \frac{4}{25}$. *(M1, A1)*
