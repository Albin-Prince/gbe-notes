**Specification:** AQA A-Level Mathematics 7357 — 3.12–3.16, 3.21 Statistics and use of data, M2.

## What you need to know

**Analogy:** a conditional probability is a zoom lens. Instead of looking at everyone, you zoom in on one group ("people who already passed the test") and ask a question only about that group. The bottom of the fraction is the size of the group you zoomed in on.

### 1. What "given that" means

$P(A\mid B)$ is the probability that $A$ happens **given that** $B$ has already happened. The event $B$ becomes the new, smaller sample space (the "universe"). Knowing $B$ can change the probability of $A$.

### 2. The conditional probability formula

For events $A$ and $B$ with $P(B)>0$:

$$ P(A\mid B)=\frac{P(A\cap B)}{P(B)}. $$

In words: out of the cases where $B$ happened, what fraction also had $A$?

Rearranging gives the **multiplication rule**:

$$ P(A\cap B)=P(B)\,P(A\mid B)=P(A)\,P(B\mid A). $$

The second version, $P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}$, is useful when the conditional probability is given the "wrong way round".

### 3. Reading a two-way table

A two-way table is the easiest place to handle conditional probability:

1. Find the "given" total: the row total or column total for the condition $B$. This is the denominator.
2. Find the number in the table that satisfies **both** $A$ and $B$ (the cell where the row and column meet). This is the numerator.
3. Divide and give the answer as a fraction or a decimal. **Do not divide by the grand total** for a conditional probability.
4. Check: a conditional probability is a number between $0$ and $1$.

On a Venn diagram, "$A$ given $B$" means: look only at the region inside $B$, and find the part of it that is also inside $A$.

### 4. Conditional probability on a tree diagram

For a two-stage experiment:

1. The first branches carry unconditional probabilities (they add to $1$).
2. The second branches carry **conditional** probabilities: they depend on which first branch was taken. For example, without replacement the denominators drop by one after the first pick.
3. Multiply along a branch for an and event (intersection).
4. Add across branches for an or event.

The **total probability** of a later event is the sum over all routes to it:

$$ P(B)=P(A\cap B)+P(A'\cap B)=P(A)P(B\mid A)+P(A')P(B\mid A'). $$

### 5. Testing independence with conditional probability

Events $A$ and $B$ are independent if and only if

$$ P(A\mid B)=P(A), $$

that is, knowing $B$ does not change the probability of $A$. Equivalently, $P(A\cap B)=P(A)P(B)$, or $P(B\mid A)=P(B)$.

To decide an independence question: compute one conditional probability and compare it with the unconditional probability. State both numbers and the conclusion in context.

### 6. With and without replacement

- **With replacement** (or picking from a large population): the second pick is independent of the first. Multiply the same probabilities.
- **Without replacement:** the item is not returned, so the totals change. The second pick is conditional on the first: multiply by a reduced fraction.

Always read the question to check which case applies.

## Key terms

| Term | Meaning |
| --- | --- |
| Conditional probability $P(A\mid B)$ | Probability of $A$ given that $B$ has happened |
| "Given that" | The condition that reduces the sample space |
| Reduced sample space | Only the outcomes satisfying the condition |
| Multiplication rule | $P(A\cap B)=P(B)P(A\mid B)$ |
| Two-way table | Table of counts classified by two variables |
| Total probability rule | $P(B)=P(A)P(B\mid A)+P(A')P(B\mid A')$ |
| Tree diagram | Branching diagram of multi-stage events |
| With replacement | The item is put back, so later probabilities are unchanged |
| Without replacement | The item is not put back, so totals and probabilities change |
| Independent events | $P(A\mid B)=P(A)$ and $P(A\cap B)=P(A)P(B)$ |
| Reverse conditional | $P(B\mid A)$ compared with $P(A\mid B)$; they are usually different |
| Denominator | The total of the "given" group |

## Worked examples

### Example 1: counters without replacement (4 marks)

A bag has 3 red and 5 blue counters. Two counters are taken without replacement.

1. Find the probability that both are red. (M1)(A1)
2. Find the probability that the second counter is red. (M1)(A1)

**Solution:** 1. $P(\text{RR})=\frac38\times\frac27=\frac6{56}=\frac3{28}$. (M1)(A1) 2. $P(\text{second red})=P(\text{RR})+P(\text{BR})=\frac38\times\frac27+\frac58\times\frac37=\frac6{56}+\frac{15}{56}=\frac{21}{56}=\frac38$. (M1)(A1) The second counter is red with probability $\frac38$, the same as the first, even though the picks are dependent.

### Example 2: conditional probability from a table (5 marks)

A survey of 200 adults records whether they smoke and whether they have a chest condition.

| | Condition | No condition | Total |
| --- | --- | --- | --- |
| Smoker | 18 | 42 | 60 |
| Non-smoker | 14 | 126 | 140 |
| Total | 32 | 168 | 200 |

1. Find the probability that a smoker has the condition. (M1)(A1)
2. Find the probability that a person with the condition is a smoker. (M1)(A1)
3. Explain why the two answers are different. (A1)

**Solution:** 1. $P(\text{condition}\mid\text{smoker})=\frac{18}{60}=0.3$. (M1)(A1) 2. $P(\text{smoker}\mid\text{condition})=\frac{18}{32}=\frac9{16}=0.5625$. (M1)(A1) 3. The denominators differ: the first zooms in on the 60 smokers, the second zooms in on the 32 people with the condition. A large group of non-smokers means a smoker is a big share of the small condition group. (A1)

### Example 3: total probability on a tree (4 marks)

Machine A makes 60% of a factory's output and 3% of its items are defective. Machine B makes the rest and 5% of its items are defective.

1. Find the probability that a randomly chosen item is defective. (M1)(A1)
2. Given that an item is defective, find the probability it came from machine A. (M1)(A1)

**Solution:** 1. $P(\text{D})=0.6(0.03)+0.4(0.05)=0.018+0.020=0.038$. (M1)(A1) 2. $P(A\mid\text{D})=\frac{P(A\cap\text{D})}{P(\text{D})}=\frac{0.018}{0.038}=\frac9{19}=0.474$ (3 s.f.). (M1)(A1)

### Example 4: independence test using conditional probability (4 marks)

$P(A)=0.5$, $P(B)=0.4$ and $P(A\cap B)=0.25$.

1. Find $P(A\mid B)$.
2. Decide whether $A$ and $B$ are independent, explaining your answer.

**Solution:** 1. $P(A\mid B)=\frac{P(A\cap B)}{P(B)}=\frac{0.25}{0.4}=0.625$. (M1)(A1) 2. $P(A\mid B)=0.625\ne0.5=P(A)$, so knowing $B$ happened increases the probability of $A$. (A1) The events are therefore not independent. (A1)

## Exam technique and mark-scheme wording

- **Always identify the "given" group first.** Write "$P(\cdot\mid B)$: denominator $P(B)$" or circle the row/column total. This earns the method mark.
- **The denominator must match the condition.** For "given that the student is in Year 12", divide by the Year 12 total, not the school total.
- **State the formula** $P(A\mid B)=\frac{P(A\cap B)}{P(B)}$ or the tree multiplication before substituting.
- **Do not cancel the wrong things:** $P(A\mid B)$ is not $P(B\mid A)$. If the question asks for "the probability a defective item came from A", that is $P(A\mid\text{D})$.
- **Independence conclusions** must quote both values: "$0.625\ne0.5$, so not independent". In context: "a person with the condition is more likely to be a smoker than a person chosen at random".
- **"Without replacement"** signals changing probabilities. Show the second fraction with the reduced denominator.
- **"Do not accept"**: dividing by the grand total in a "given that" question; saying "it is conditional" without computing; leaving a conditional probability greater than $1$ (a sign of a wrong denominator).

## Common examiner mistakes

1. **Using the grand total as the denominator** when the question says "given that". Correct: divide by the total of the condition group.
2. **Swapping $P(A\mid B)$ and $P(B\mid A)$.** They are different: $P(\text{smoker}\mid\text{condition})=\frac9{16}$ but $P(\text{condition}\mid\text{smoker})=0.3$.
3. **Forgetting to reduce the totals without replacement.** Correct: after one counter is removed, the second denominator is $7$, not $8$.
4. **Assuming independence because there are two outcomes**, or without checking $P(A\mid B)=P(A)$.
5. **Multiplying along the wrong branches on a tree**, or forgetting to add all routes to the event.
6. **Conditional probabilities that add to more than $1$** or exceed $1$: a sign that the denominator is wrong. Check $0\le P\le1$.
7. **Mixing with and without replacement** in one calculation.
8. **Not answering in context** for an interpretation mark: state what the probability means for the people or items in the question.

## Self-check quiz

1. State the formula for $P(A\mid B)$.
2. $P(A)=0.5$, $P(B)=0.4$ and $P(A\cap B)=0.15$. Find $P(A\mid B)$ and $P(B\mid A)$.
3. Are the events in question 2 independent? Explain.
4. A bag has 4 red and 6 blue counters. Two are taken without replacement. Find the probability both are red.
5. A year group has 120 students; 72 study a language. The school choir has 48 members, all of whom study a language. A choir member is chosen at random. Find the probability that this student studies a language.
6. $P(A)=0.6$, $P(B\mid A)=0.2$ and $P(B\mid A')=0.5$. Find $P(B)$.
7. $P(D)=0.02$ and $P(T\mid D)=0.95$, $P(T\mid D')=0.05$. Find $P(D\mid T)$.
8. Rain is forecast with probability $0.3$. If it rains, a match is cancelled with probability $0.8$; if it does not rain, it is cancelled with probability $0.1$. Find the probability the match is cancelled.

```youtube
id: gRL9FFOS8f8
title: Conditional Probability
channel: Maths Genie
```

## Self-check answers

1. $P(A\mid B)=\frac{P(A\cap B)}{P(B)}$, for $P(B)>0$. (1 mark)
2. $P(A\mid B)=\frac{0.15}{0.4}=0.375$; $P(B\mid A)=\frac{0.15}{0.5}=0.3$. (2 marks)
3. $P(A\mid B)=0.375\ne0.5=P(A)$ (or $P(A)P(B)=0.2\ne0.15$), so they are not independent. (2 marks)
4. $\frac4{10}\times\frac39=\frac{12}{90}=\frac2{15}$. (2 marks)
5. All 48 choir members study a language, so $P(\text{language}\mid\text{choir})=\frac{48}{48}=1$. (1 mark)
6. $P(B)=P(A)P(B\mid A)+P(A')P(B\mid A')=0.6(0.2)+0.4(0.5)=0.12+0.20=0.32$. (2 marks)
7. $P(T)=0.02(0.95)+0.98(0.05)=0.019+0.049=0.068$; $P(D\mid T)=\frac{0.019}{0.068}=0.279$ (3 s.f.). (2 marks)
8. $P(\text{cancelled})=0.3(0.8)+0.7(0.1)=0.24+0.07=0.31$. (2 marks)
