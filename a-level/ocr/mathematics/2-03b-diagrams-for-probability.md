**Specification:** OCR A Level Mathematics A H240 — 2.03b Diagrams for probability (Probability).

## What you need to know

**Analogy:** a probability diagram is a map of all the ways an experiment can end. A list of outcomes is a street map of one-lane roads. A tree is a motorway junction: at each fork you must take one branch, so the branch probabilities at a fork add to 1.

Four diagram types are examined. Pick the one that matches the structure of the question.

### Sample-space diagrams

For two experiments in a row (two dice, two spinners, coin then die), draw a grid: one experiment labels the rows, the other labels the columns. Each cell is one outcome. If all cells are equally likely,

$$P(\text{event})=\frac{\text{number of cells in the event}}{\text{total number of cells}}$$

For two fair six-sided dice there are $6\times 6=36$ cells. The totals range from $2$ to $12$, and the cells for a total of $8$ are $(2,6),(3,5),(4,4),(5,3),(6,2)$, that is $5$ cells, so $P(\text{total }8)=\frac{5}{36}$.

### Two-way tables

A two-way table classifies each member of a group in two ways, for example sex against how they travel to college. To use it:

1. Fill in any missing cells using the row totals and column totals. Every row and column adds to its total; the grand total is the number of people.
2. For a probability, divide the count in the wanted cell (or row) by the appropriate total.
3. For "given" questions, the denominator is the total for the condition (row or column), not the grand total.

### Venn diagrams

A rectangle is the sample space; circles inside are events. The four regions for two events are $A\cap B$ (both), $A\cap B'$ ($A$ only), $A'\cap B$ ($B$ only) and $A'\cap B'$ (neither). Put numbers or probabilities in each region so that the circle for $A$ adds to $P(A)$, the circle for $B$ adds to $P(B)$, and all four regions add to $1$. Every region must be filled before you read a probability from it.

### Tree diagrams

A tree shows events in order. A **branch** is one outcome of one stage. Two rules run every tree:

- **Multiply along a branch path** for the probability of one combination of outcomes (the AND rule).
- **Add across paths** for the probability of a set of combinations that cannot overlap (the OR rule).
- The branches from any one point add to $1$.

For **independent** stages the probabilities on the second set of branches are the same on every branch (for example a fair coin). For **sampling without replacement** the second-stage probabilities change: after one item is removed the total drops by $1$ and the number of that type drops by $1$ if it was picked.

When two orders give the same event ("exactly one red" can be R then B, or B then R), add the two path probabilities, or draw the symmetric tree and write $2\times$ one path.

### Choosing the diagram

| Question structure | Best diagram |
|---|---|
| Two outcomes in a row, equally likely | Sample-space grid |
| Group of people or items counted two ways | Two-way table |
| Overlap between events, given probabilities | Venn diagram |
| Successive events, with or without replacement | Tree diagram |

## Key terms

| Term | Meaning |
|---|---|
| Sample space | List or grid of all possible outcomes |
| Sample-space diagram | Grid with one experiment on rows and one on columns |
| Two-way table | Counts classified by two attributes; every row and column has a total |
| Venn diagram | Rectangle for the sample space with circles for events |
| Region | One separate part of a Venn diagram, such as $A\cap B'$ |
| Tree diagram | Branches for successive stages, with a probability on each branch |
| Branch | One outcome of one stage of a tree |
| Path | A route from the first fork to the end of a tree; its probability is the product of its branches |
| Without replacement | An item is not put back, so later probabilities change |
| With replacement | An item is put back, so later probabilities stay the same (independent stages) |
| Symmetric tree | A tree where two mirrored paths have equal probability, so $P=2\times$ one path |
| Overlap | The intersection of two events; subtract it once when adding |

## Worked examples

### Example 1 (sample-space grid)

Two fair dice are rolled. Find the probability that (a) the total is $8$, (b) the total is at least $10$, (c) the total is even or greater than $9$.

1. Draw the $6\times 6$ grid: $36$ equally likely outcomes (B1).
2. (a) Total $8$: $(2,6),(3,5),(4,4),(5,3),(6,2)$, five outcomes. $P=\frac{5}{36}$ (A1).
3. (b) Total $\ge 10$: total $10$ has $3$ outcomes, $11$ has $2$, $12$ has $1$, so $6$ outcomes. $P=\frac{6}{36}=\frac{1}{6}$ (M1, A1).
4. (c) Even totals: half the grid, $18$ outcomes. Totals $>9$: $6$ outcomes. Overlap (even and $>9$): totals $10$ and $12$, giving $3+1=4$ outcomes (M1).
5. Count: $18+6-4=20$, so $P=\frac{20}{36}=\frac{5}{9}$ (M1, A1).

### Example 2 (two-way table)

In a college, 140 students travel to college. 80 are boys and 60 are girls. 30 boys and 20 girls walk; the rest travel by bus.

1. Fill the table: boys by bus $=80-30=50$; girls by bus $=60-20=40$; bus total $=90$; grand total $=140$ (M1).
2. $P(\text{girl}\mid\text{bus})=\frac{40}{90}=\frac{4}{9}$, because the condition "bus" restricts us to the $90$ bus students (M1, A1).
3. $P(\text{walk}\mid\text{boy})=\frac{30}{80}=\frac{3}{8}$ (A1).
4. Test independence of "girl" and "bus": $P(\text{girl})P(\text{bus})=\frac{60}{140}\times\frac{90}{140}=\frac{5400}{19600}=0.2755\ldots$, but $P(\text{girl}\cap\text{bus})=\frac{40}{140}=0.2857\ldots$. Not equal, so the events are not independent (M1, A1). (Alternatively compare $\frac{4}{9}$ with $\frac{60}{140}$.)

### Example 3 (tree diagram without replacement)

A bag holds 5 red and 3 blue counters. Two are taken without replacement. Find the probability that (a) both are red, (b) they are the same colour, (c) at least one is red.

1. First draw: $P(R)=\frac{5}{8}$, $P(B)=\frac{3}{8}$. After one counter is removed, 7 remain (M1).
2. Second draw: after R, $P(R)=\frac{4}{7}$ and $P(B)=\frac{3}{7}$; after B, $P(R)=\frac{5}{7}$ and $P(B)=\frac{2}{7}$ (A1).
3. (a) Multiply along the RR path: $P(RR)=\frac{5}{8}\times\frac{4}{7}=\frac{20}{56}=\frac{5}{14}$ (M1, A1).
4. (b) Same colour is RR or BB: $\frac{5}{14}+\frac{3}{8}\times\frac{2}{7}=\frac{5}{14}+\frac{6}{56}=\frac{20}{56}+\frac{6}{56}=\frac{26}{56}=\frac{13}{28}$ (M1, A1).
5. (c) At least one red is the complement of BB: $1-\frac{3}{8}\times\frac{2}{7}=1-\frac{3}{28}=\frac{25}{28}$ (M1, A1). Check: exactly one red $=2\times\frac{5}{8}\times\frac{3}{7}=\frac{15}{28}$, and $\frac{15}{28}+\frac{10}{28}=\frac{25}{28}$.

### Example 4 (Venn diagram)

In a class of 40 students, 25 study history, 20 study geography and 10 study both. A student is chosen at random. Find the probability that the student studies geography only, studies history but not geography, and studies geography given that they study history.

1. Venn regions: both $=10$; history only $=25-10=15$; geography only $=20-10=10$; neither $=40-(15+10+10)=5$ (M1, A1).
2. $P(\text{geography only})=\frac{10}{40}=\frac{1}{4}$ (A1).
3. $P(\text{history}\cap\text{geography}')=\frac{15}{40}=\frac{3}{8}$ (A1).
4. $P(\text{geography}\mid\text{history})=\frac{10}{25}=\frac{2}{5}$: the condition restricts the class to the 25 history students (M1, A1).

## Exam technique and mark-scheme wording

- Most diagram questions give a method mark for a correct diagram or a filled table, even without any calculation. Always draw or complete it, and label branches with probabilities (not just events).
- Show branch probabilities as fractions or decimals consistently; the mark scheme usually accepts either, but not a mix that hides an error.
- "Given that" tells you the denominator: use the row or column total, or the condition event in the Venn diagram.
- On a tree, write the products on the paths, then add. Writing only a final answer rarely earns full marks if the paths are not shown.
- For "at least one" in a tree, use $1-P(\text{none})$. It is accepted and saves time.
- Read a Venn diagram question carefully: numbers outside the circles are often given, and "neither" is a marked region.

## Common examiner mistakes

1. Measuring branch probabilities from the root instead of from the fork, so the second branch does not add to $1$. Correct: the branches leaving each fork sum to $1$.
2. Forgetting to change the second-stage probabilities when sampling without replacement. Correct: subtract $1$ from the total and from the type drawn.
3. Forgetting the overlap when adding two sets from a Venn diagram. Correct: use $P(A\cup B)=P(A)+P(B)-P(A\cap B)$, or add the regions separately.
4. Using $36$ as the denominator for a "given total is even" question. Correct: restrict the sample space to the $18$ even outcomes.
5. Adding the two paths for "exactly one red" but multiplying them. Correct: multiply along each path, then add the paths.
6. Leaving out the "neither" region so the Venn regions do not sum to the total.
7. Treating a "both colours" tree path as one outcome when only one path was counted. Correct: check whether the event can happen in two orders and count both.

## Self-check quiz

1. Two fair dice are rolled. Find the probability that the total is $9$.
2. For two events, $P(A)=0.5$, $P(B)=0.4$ and $P(A\cap B)=0.15$. Find $P(A\cup B)$, $P(\text{neither})$ and $P(A\text{ only})$.
3. A bag has 4 white and 6 black counters. Two are taken without replacement. Find the probability that both are white, and that exactly one is white.
4. $P(A)=0.55$, $P(B)=0.4$, and $A$ and $B$ are independent. Find $P(A\cup B)$.
5. A tree has two branches from the first fork with probabilities $0.35$ and $x$. Find $x$.
6. In a group of 60 students, 36 are girls. 15 girls and 12 boys play a sport. Find the probability that a student is a girl given that they play a sport.
7. A fair coin is tossed three times. Use a tree diagram to find the probability of exactly two heads.

```youtube
id: Z5BX-LbG7mI
title: Probability Tree Diagrams - GCSE Maths
channel: 1st Class Maths
```

## Self-check answers

1. $P(\text{total }9)=\frac{4}{36}=\frac{1}{9}$ (outcomes $(3,6),(4,5),(5,4),(6,3)$) (A1).
2. $P(A\cup B)=0.5+0.4-0.15=0.75$ (M1, A1). $P(\text{neither})=1-0.75=0.25$ (A1). $P(A\text{ only})=0.5-0.15=0.35$ (A1).
3. $P(WW)=\frac{4}{10}\times\frac{3}{9}=\frac{12}{90}=\frac{2}{15}$ (M1, A1). $P(\text{exactly one }W)=2\times\frac{4}{10}\times\frac{6}{9}=\frac{48}{90}=\frac{8}{15}$ (M1, A1).
4. $P(A\cap B)=0.55\times 0.4=0.22$ (M1). $P(A\cup B)=0.55+0.4-0.22=0.73$ (M1, A1).
5. Branches from one fork sum to $1$: $x=1-0.35=0.65$ (A1).
6. $P(\text{girl}\mid\text{sport})=\frac{15}{15+12}=\frac{15}{27}=\frac{5}{9}$ (M1, A1).
7. Each outcome has probability $\frac18$. Exactly two heads has $3$ paths (HH T, H TH, THH), so $P=3\times\frac18=\frac38$ (M1, A1).
