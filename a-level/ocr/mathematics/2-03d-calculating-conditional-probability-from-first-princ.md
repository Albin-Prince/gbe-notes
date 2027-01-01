**Specification:** OCR A Level Mathematics A H240 — 2.03d Calculating conditional probability from first principles (Probability).

## What you need to know

**Analogy:** imagine a list of 30 students, one line each. "Given that the student walks to college" means taking a highlighter and crossing out every line that does not say "walks". You now count only the lines that are left. The condition is a filter on the list.

### The idea: a reduced sample space

A conditional probability asks for the chance of $A$ inside the smaller world where $B$ has already happened. When all outcomes are equally likely, you do not need a formula: count.

$$P(A\mid B)=\frac{\text{number of outcomes where }A\text{ and }B\text{ both happen}}{\text{number of outcomes where }B\text{ happens}}$$

In symbols, $P(A\mid B)=\dfrac{n(A\cap B)}{n(B)}$, where $n$ means "number of". The numerator is always contained in the denominator, so the answer is never more than $1$.

The same count works with a probability form: if a table or Venn diagram holds probabilities instead of counts, divide the overlap by the condition probability.

### First principles from a two-way table

1. Circle or highlight the row (or column) that matches the condition. Its total is the denominator.
2. Inside that row, find the cell (or cells) that also match the event you want. That is the numerator.
3. Divide and simplify. Do not use the grand total at all.
4. To reverse the condition, highlight the other attribute instead; the denominator changes.

### First principles from a list of equally likely outcomes

1. Write the full sample space, for example the $6\times 6$ grid for two dice, or $\{GG,GB,BG,BB\}$ for two children.
2. Cross out every outcome that does not satisfy the condition.
3. Count what is left: that is the denominator.
4. Count how many of those also satisfy the wanted event: that is the numerator.
5. Divide.

This is safer than guessing with a formula when the wording is tricky, because the crossed-out list shows exactly what is still possible.

### First principles from a tree diagram

The tree already holds the conditionals on its second branches. A probability written after a first-stage outcome is "given that outcome happened". To go the other way, for $P(\text{first}\mid\text{second})$:

1. Find the probability of the path where both happen: multiply along.
2. Find the total probability of the second event by adding all paths that end with it.
3. Divide the first by the second.

### Common "given" wordings

- "Given that at least one is a boy" keeps every outcome with one or more boys: $GB$, $BG$, $BB$, so $P(\text{both boys}\mid\text{at least one boy})=\frac{1}{3}$.
- "Given that the elder is a boy" keeps only outcomes starting with $B$: $BG$, $BB$, so $P(\text{both boys})=\frac{1}{2}$.
- The difference is the reduced sample space. Words like "at least one" keep more outcomes than "the first one".

### Independence seen from first principles

Compare the conditional with the plain probability. If $P(A\mid B)$ equals $P(A)$, then knowing $B$ did not change anything, so $A$ and $B$ are independent. If the highlight changes the fraction, they are not.

## Key terms

| Term | Meaning |
|---|---|
| Reduced sample space | The outcomes that remain possible once the condition is applied |
| Equally likely outcomes | Each outcome in the sample space has the same probability |
| Condition | The information given ("given that...", "if..."), which becomes the denominator |
| Numerator of $P(A\mid B)$ | Count or probability of the overlap $A\cap B$ |
| Denominator of $P(A\mid B)$ | Count or probability of the condition event $B$ |
| Two-way table | Counts of people or items classified by two attributes |
| Sample-space grid | Table of all outcomes of two experiments, such as two dice |
| "At least one" | One or more; keeps every outcome except the all-failure case |
| Reversing the condition | Using the other attribute of the table, or the other event, as denominator |
| Tree path probability | Product of the probabilities along one path |
| Conditional complement | $P(A'\mid B)=1-P(A\mid B)$ |
| Independence check | Compare $P(A\mid B)$ with $P(A)$ |

## Worked examples

### Example 1 (two-way table from first principles)

In a class of 30 students, 12 walk to college and 18 travel by bus. Of the walkers, 5 study French; of the bus travellers, 6 study French. Find $P(\text{French}\mid\text{walk})$, $P(\text{walk}\mid\text{French})$ and decide whether walking and studying French are independent.

1. Fill the table: walkers with French $=5$, walkers without $=7$; bus with French $=6$, bus without $=12$; French total $=11$ (M1, A1).
2. Condition "walk": highlight the 12 walkers. Of these, 5 study French. So $P(\text{French}\mid\text{walk})=\dfrac{5}{12}$ (M1, A1).
3. Condition "French": highlight the 11 French students. Of these, 5 walk. So $P(\text{walk}\mid\text{French})=\dfrac{5}{11}$ (M1, A1). The two answers differ, so the condition matters.
4. Plain probability $P(\text{French})=\dfrac{11}{30}=0.3667\ldots$ and $P(\text{French}\mid\text{walk})=\dfrac{5}{12}=0.4167\ldots$. They are not equal, so the events are not independent (M1, A1).

### Example 2 (two dice, listed outcomes)

Two fair dice are rolled. Find (a) $P(\text{first die is }6\mid\text{total}>9)$ and (b) $P(\text{total}\ge 10\mid\text{at least one die is }6)$.

1. Outcomes with total $>9$: $(4,6),(5,5),(5,6),(6,4),(6,5),(6,6)$, which is $6$ outcomes (B1).
2. Of these, first die is $6$: $(6,4),(6,5),(6,6)$, which is $3$. So the answer is $\dfrac{3}{6}=\dfrac{1}{2}$ (M1, A1).
3. (b) Outcomes with at least one $6$: $(6,1),(6,2),(6,3),(6,4),(6,5),(6,6),(1,6),(2,6),(3,6),(4,6),(5,6)$, which is $11$ outcomes (M1, A1).
4. Of these, total $\ge 10$: $(4,6),(5,6),(6,4),(6,5),(6,6)$, which is $5$. So the answer is $\dfrac{5}{11}$ (M1, A1).
5. Notice: counting the listed outcomes in each part avoids the classic error of using $36$ as the denominator.

### Example 3 (two children: order matters)

A family has two children. Assume each child is equally likely to be a boy or a girl, independently. Find $P(\text{both boys}\mid\text{at least one boy})$ and $P(\text{both boys}\mid\text{the elder is a boy})$.

1. List the four equally likely outcomes in order (elder first): $GG$, $GB$, $BG$, $BB$ (B1).
2. "At least one boy" removes $GG$, leaving $GB$, $BG$, $BB$: $3$ outcomes (M1).
3. Only $BB$ is both boys, so $P=\dfrac{1}{3}$ (A1).
4. "The elder is a boy" keeps only $BG$ and $BB$: $2$ outcomes (M1), and only $BB$ works, so $P=\dfrac{1}{2}$ (A1).
5. Reason: the second condition keeps fewer outcomes, so the same wanted event has a bigger share.

### Example 4 (tree diagram, reversing the condition)

A factory has two machines. Machine $A$ makes 60% of the items and machine $B$ makes 40%. 5% of $A$'s items and 10% of $B$'s items are faulty. An item is chosen at random and found faulty. Find the probability that it came from machine $A$.

1. Tree: $P(A)=0.6$, $P(B)=0.4$; $P(\text{faulty}\mid A)=0.05$, $P(\text{faulty}\mid B)=0.10$ (B1).
2. Both happen ($A$ and faulty): $0.6\times 0.05=0.03$ (M1).
3. Both happen ($B$ and faulty): $0.4\times 0.10=0.04$ (M1).
4. Total probability of faulty: $P(F)=0.03+0.04=0.07$ (A1).
5. So $P(A\mid F)=\dfrac{P(A\cap F)}{P(F)}=\dfrac{0.03}{0.07}=\dfrac{3}{7}\approx 0.429$ (M1, A1).

## Exam technique and mark-scheme wording

- Counts from a table or list are accepted in full: write $\dfrac{5}{12}$ with the numbers named, for example "5 of the 12 walkers study French".
- "Given that..." questions often carry 2 or 3 marks: 1 for the denominator, 1 for the numerator, 1 for the answer in simplest form.
- "Are the events independent?" needs the comparison shown. Say "since $P(\text{French}\mid\text{walk})=\frac{5}{12}\ne\frac{11}{30}=P(\text{French})$, not independent".
- "At least one" questions: list the outcomes or use the complement $1-P(\text{none})$, but do not leave outcomes out. Order matters for two children or two dice.
- If a probability looks bigger than the plain probability of the event, check you have not swapped the condition to the wrong attribute.
- In tree questions, a "reversed" conditional is worth full marks only when the total probability of the condition is shown.

## Common examiner mistakes

1. Dividing by the grand total when a condition is given. Correct: divide by the total of the condition group.
2. Swapping $A\mid B$ with $B\mid A$: using the 12 walkers instead of the 11 French students. Correct: read which group the question says to "zoom in" on.
3. Forgetting $GG$ and treating "at least one boy" as $GB$ only. Correct: list ordered outcomes $GG,GB,BG,BB$; keep $GB,BG,BB$.
4. Forgetting that the two children are ordered, so $GB$ and $BG$ are separate equally likely outcomes.
5. Writing the conditional with the probability as a numerator but the count as a denominator (a mix of scales). Correct: use counts with counts, or probabilities with probabilities.
6. Forgetting to simplify a fraction or rounding a probability too early, causing a wrong independence decision.
7. In tree questions, forgetting one of the two paths to the condition and so getting the total probability wrong. Correct: add every path that ends with the condition event.

## Self-check quiz

1. 40 students: 16 walk and 10 of those walk and study French. Find $P(\text{French}\mid\text{walk})$ and $P(\text{walk}\mid\text{French})$, given that 20 students in total study French.
2. Two fair dice are rolled. Find $P(\text{total is }10\mid\text{first die is a }4)$.
3. A family has two children, equally likely boy or girl. Find $P(\text{one boy and one girl}\mid\text{at least one child is a girl})$.
4. In a school of 200 pupils, 120 are girls. 45 girls and 38 boys walk to school. Find $P(\text{walks}\mid\text{girl})$ and $P(\text{girl}\mid\text{walks})$.
5. $P(A\cap B)=0.12$ and $P(B)=0.4$. Find $P(A\mid B)$ and hence find $P(A'\mid B)$.
6. A bag contains 6 green and 4 yellow counters. Two are taken without replacement. Find $P(\text{second is green}\mid\text{first is yellow})$.
7. Machine $X$ makes 70% of bulbs and 3% are faulty; machine $Y$ makes 30% and 8% are faulty. Find $P(\text{faulty}\mid X)$ and $P(\text{faulty}\mid Y)$, then find $P(X\mid\text{faulty})$.

```youtube
id: -Q3NCPW5mlA
title: Calculating Conditional Probability in tree diagrams : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $P(\text{French}\mid\text{walk})=\dfrac{10}{16}=\dfrac{5}{8}$ (M1, A1). $P(\text{walk}\mid\text{French})=\dfrac{10}{20}=\dfrac{1}{2}$ (M1, A1).
2. Given first die is $4$, the total is $10$ only when the second is $6$: $1$ outcome out of $6$, so $P=\dfrac{1}{6}$ (M1, A1).
3. Outcomes: $GG$, $GB$, $BG$ remain after removing $BB$. One boy and one girl covers $GB, BG$: $2$ of $3$, so $P=\dfrac{2}{3}$ (M1, A1).
4. $P(\text{walks}\mid\text{girl})=\dfrac{45}{120}=\dfrac{3}{8}$ (M1, A1). Walkers total $=45+38=83$, so $P(\text{girl}\mid\text{walks})=\dfrac{45}{83}$ (M1, A1).
5. $P(A\mid B)=\dfrac{0.12}{0.4}=0.3$ (M1, A1). $P(A'\mid B)=1-0.3=0.7$ (A1).
6. After a yellow is removed, 9 counters remain with all 6 green: $P=\dfrac{6}{9}=\dfrac{2}{3}$ (M1, A1).
7. $P(F\mid X)=0.03$ and $P(F\mid Y)=0.08$ (A1). $P(F)=0.7\times 0.03+0.3\times 0.08=0.021+0.024=0.045$ (M1, A1). $P(X\mid F)=\dfrac{0.021}{0.045}=\dfrac{7}{15}\approx 0.467$ (M1, A1).
