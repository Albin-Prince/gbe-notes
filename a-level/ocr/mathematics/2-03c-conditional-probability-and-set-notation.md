**Specification:** OCR A Level Mathematics A H240 — 2.03c Conditional probability and set notation (Probability).

## What you need to know

**Analogy:** a conditional probability is a zoom lens. At first you see the whole photo (the whole sample space). The condition "given $B$" zooms in on the part of the photo labelled $B$ and rescales it to fill the frame, so only what lies in $B$ now counts.

### Set notation

The sample space is $S$. For two events $A$ and $B$:

| Notation | Read as | Meaning |
|---|---|---|
| $A'$ | "$A$ complement" or "not $A$" | $A$ does not happen |
| $A\cap B$ | "$A$ intersection $B$" | both $A$ and $B$ happen |
| $A\cup B$ | "$A$ union $B$" | $A$ or $B$ or both happen |
| $A\mid B$ | "$A$ given $B$" | $A$ happens when we already know $B$ happened |
| $A\subseteq B$ | "$A$ is a subset of $B$" | every outcome in $A$ is also in $B$ |
| $n(A)$ | the count of $A$ | number of outcomes in $A$ |

Two basic identities link the set symbols to probability:

$$P(A\cup B)=P(A)+P(B)-P(A\cap B)$$

$$P(A\cap B')=P(A)-P(A\cap B)$$

### The conditional probability formula

For $P(B)>0$:

$$P(A\mid B)=\frac{P(A\cap B)}{P(B)}$$

**Why it works:** knowing $B$ has happened throws away all outcomes outside $B$. The new sample space is $B$, and we measure how much of it is also in $A$. Dividing by $P(B)$ rescales the whole of $B$ to $1$.

The same formula in three useful rearrangements (the multiplication rule):

$$P(A\cap B)=P(A\mid B)\,P(B)$$

$$P(B)=\frac{P(A\cap B)}{P(A\mid B)}\quad (P(A\mid B)>0)$$

$$P(B\mid A)=\frac{P(A\cap B)}{P(A)}\quad (P(A)>0)$$

Note carefully: $P(A\mid B)$ and $P(B\mid A)$ have the same numerator $P(A\cap B)$ but different denominators. They are equal only when $P(A)=P(B)$.

### Complement rule under a condition

Because $A$ and $A'$ split $B$ into two non-overlapping parts,

$$P(A'\mid B)=1-P(A\mid B)$$

### Independence and conditional probability

$A$ and $B$ are independent exactly when the condition changes nothing:

$$P(A\mid B)=P(A)$$

If $P(A\mid B)\ne P(A)$, the events are not independent. This test is often easier than comparing $P(A\cap B)$ with $P(A)P(B)$, because the numbers are already in the question.

### Reading conditional probability from a diagram

- **Venn diagram:** $P(A\mid B)=\dfrac{\text{number (or probability) in the overlap}}{\text{total in the }B\text{ circle}}$.
- **Two-way table:** divide the count in the overlap cell by the count in the row or column named in the condition. For $P(A\mid B)$ the denominator is the "$B$" row or column total.
- **Tree diagram:** a probability written on a second-stage branch after $B$ is already $P(A\mid B)$.

### Method

1. Write the events in words: $A=$ "...", $B=$ "...".
2. Identify the condition: the words after "given", "if", or "knowing that".
3. Choose the denominator: the probability (or count) of the condition event only.
4. Divide the overlap by the condition.
5. Check that the answer is at most $P(A)$ and at most $1$; if it is bigger than $P(A)$, you may have swapped $A\mid B$ with $B\mid A$.

## Key terms

| Term | Meaning |
|---|---|
| Set notation | Symbols $\cap$, $\cup$, $'$, $\subseteq$ that describe events as sets of outcomes |
| Intersection $A\cap B$ | Outcomes where both $A$ and $B$ happen |
| Union $A\cup B$ | Outcomes where at least one of $A$, $B$ happens |
| Complement $A'$ | Outcomes where $A$ does not happen |
| Conditional probability | $P(A\mid B)$, the probability of $A$ once we know $B$ happened |
| Reduced sample space | The set of outcomes left possible by the condition |
| Multiplication rule | $P(A\cap B)=P(A\mid B)P(B)$ |
| Independence test | $A$ and $B$ are independent if $P(A\mid B)=P(A)$ |
| Conditional complement | $P(A'\mid B)=1-P(A\mid B)$ |
| Row total / column total | In a two-way table, the total for one value of one attribute |
| Dependence | When the condition changes the probability: $P(A\mid B)\ne P(A)$ |
| Reversing the condition | Replacing $P(A\mid B)$ by $P(B\mid A)$; different denominator, usually different value |

## Worked examples

### Example 1 (formula and its rearrangements)

$P(A\cap B)=0.2$, $P(B)=0.5$ and $P(A)=0.4$. Find $P(A\mid B)$, $P(A'\mid B)$, $P(B\mid A)$ and decide whether $A$ and $B$ are independent.

1. $P(A\mid B)=\dfrac{P(A\cap B)}{P(B)}=\dfrac{0.2}{0.5}=0.4$ (M1, A1).
2. $P(A'\mid B)=1-P(A\mid B)=1-0.4=0.6$ (A1).
3. $P(B\mid A)=\dfrac{P(A\cap B)}{P(A)}=\dfrac{0.2}{0.4}=0.5$ (M1, A1). Notice this is $P(B)$, not $P(A)$, because the denominators differ.
4. $P(A\mid B)=0.4=P(A)$, so $A$ and $B$ are independent (M1 comparison, A1 conclusion). Check: $P(A)P(B)=0.4\times 0.5=0.2=P(A\cap B)$.

### Example 2 (two-way table)

100 people were asked whether they like coffee. 45 are male and 55 female. 30 of the males and 25 of the females like coffee. Find $P(\text{female}\mid\text{likes coffee})$ and $P(\text{likes coffee}\mid\text{female})$, and test independence.

1. Coffee total $=30+25=55$; the condition "likes coffee" gives denominator $55$ (M1).
2. $P(\text{female}\mid\text{likes coffee})=\dfrac{25}{55}=\dfrac{5}{11}$ (M1, A1).
3. Condition "female" gives denominator $55$: $P(\text{likes coffee}\mid\text{female})=\dfrac{25}{55}=\dfrac{5}{11}$ (A1). Here the numbers happen to match, but the logic is different.
4. Independence: $P(\text{female})=\dfrac{55}{100}=0.55$, $P(\text{coffee})=\dfrac{55}{100}=0.55$, so $0.55\times 0.55=0.3025$. But $P(\text{female and coffee})=\dfrac{25}{100}=0.25$. Not equal, so the two attributes are not independent (M1, A1).

### Example 3 (without replacement)

A bag has 3 red and 7 blue counters. Two counters are taken without replacement. Find the probability that the second is red given that the first is red, given that the first is blue, and hence find $P(\text{both red})$.

1. If the first is red, 9 counters remain with 2 red: $P(\text{second red}\mid\text{first red})=\dfrac{2}{9}$ (A1).
2. If the first is blue, 9 remain with all 3 red: $P(\text{second red}\mid\text{first blue})=\dfrac{3}{9}=\dfrac{1}{3}$ (A1).
3. The condition changes the probability ($\frac{2}{9}\ne\frac{3}{10}$), so the draws are not independent (M1).
4. Multiplication rule: $P(\text{both red})=P(\text{second red}\mid\text{first red})\times P(\text{first red})=\dfrac{2}{9}\times\dfrac{3}{10}=\dfrac{6}{90}=\dfrac{1}{15}$ (M1, A1).

### Example 4 (reverse condition using total probability)

Given $P(A)=0.6$, $P(B\mid A)=0.5$ and $P(B\mid A')=0.25$, find $P(B)$ and $P(A\mid B)$.

1. $P(A')=1-0.6=0.4$ (B1).
2. $B$ happens either with $A$ or with $A'$, so $P(B)=P(B\mid A)P(A)+P(B\mid A')P(A')$ (M1).
3. Substitute: $P(B)=0.5\times 0.6+0.25\times 0.4=0.3+0.1=0.4$ (M1, A1).
4. $P(A\cap B)=P(B\mid A)P(A)=0.5\times 0.6=0.3$ (M1).
5. $P(A\mid B)=\dfrac{P(A\cap B)}{P(B)}=\dfrac{0.3}{0.4}=0.75$ (M1, A1). Check: $P(A\mid B)=0.75\ne P(A)=0.6$, so $A$ and $B$ are not independent.

## Exam technique and mark-scheme wording

- "Given that..." or "conditional on..." in the text almost always means a restricted denominator. Marks are lost by dividing by the grand total instead of the condition total.
- "Show that $P(A\mid B)=...$" needs the formula or the counts written down, then the division. Write the general formula first: it usually earns the method mark.
- "Determine whether the events are independent" needs a comparison shown: $P(A\mid B)$ with $P(A)$, or $P(A\cap B)$ with $P(A)P(B)$, then a sentence: "since $0.75\ne 0.6$, not independent" (A1, plus a B mark for the conclusion).
- Independence is never proved by checking whether $P(A\cap B)=0$; that would be mutual exclusivity.
- In two-way tables, draw the missing row and column totals first; an unlabelled total is a common lost mark.
- A conclusion must name the events, for example "the probability that a customer who likes coffee is female is $\frac{5}{11}$".

## Common examiner mistakes

1. Writing $P(A\mid B)=\dfrac{P(A\cap B)}{P(A)}$. Correct: the denominator is $P(B)$, the condition.
2. Thinking $P(A\mid B)$ and $P(B\mid A)$ are equal. Correct: they share the numerator but divide by different events.
3. Checking independence with $P(A)+P(B)$ or $P(A\cap B)=0$. Correct: compare $P(A\mid B)$ with $P(A)$, or $P(A\cap B)$ with $P(A)P(B)$.
4. Using the grand total as the denominator in a table question with a condition. Correct: divide by the row or column total of the condition.
5. Forgetting that $P(A\mid B)=0$ if $A$ and $B$ are mutually exclusive, and then calling them independent. Correct: independence requires $P(A\mid B)=P(A)$, which fails unless $P(A)=0$.
6. Reading a Venn diagram as fractions of the whole when the question asks given $B$. Correct: take only the numbers inside the $B$ circle for the denominator.
7. Leaving out "$P(B)>0$" when rearranging; if $P(B)=0$ the conditional probability is undefined.

## Self-check quiz

1. $P(A\cap B)=0.18$ and $P(B)=0.6$. Find $P(A\mid B)$.
2. $P(A\mid B)=0.3$ and $P(B)=0.5$. Find $P(A\cap B)$.
3. $P(R\mid S)=\frac{2}{5}$ and $P(S)=\frac{3}{4}$. Find $P(R\cap S)$.
4. $P(A)=0.5$, $P(B)=0.4$ and $P(A\mid B)=0.5$. Are $A$ and $B$ independent? Give a reason.
5. In a group of 50 students, 20 study economics and 12 study both economics and maths. Find $P(\text{maths}\mid\text{economics})$.
6. $P(A)=0.4$, $P(B\mid A)=0.7$ and $P(B\mid A')=0.2$. Find $P(B)$ and $P(A\mid B)$.
7. $P(A)=0.3$ and $P(B)=0.6$. (a) Given that $A$ and $B$ are mutually exclusive, find $P(A\mid B)$. (b) Given instead that they are independent, find $P(A\cup B)$.

```youtube
id: nIeMiayWVvw
title: Conditional Probability - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. $P(A\mid B)=\dfrac{0.18}{0.6}=0.3$ (M1, A1).
2. $P(A\cap B)=P(A\mid B)P(B)=0.3\times 0.5=0.15$ (M1, A1).
3. $P(R\cap S)=\frac{2}{5}\times\frac{3}{4}=\frac{6}{20}=\frac{3}{10}$ (M1, A1).
4. $P(A\mid B)=0.5=P(A)$, so independent (M1, A1). Equivalently $P(A\cap B)=0.2=0.5\times 0.4$.
5. Condition "economics" gives denominator 20: $P=\dfrac{12}{20}=\dfrac{3}{5}$ (M1, A1).
6. $P(A')=0.6$; $P(B)=0.7\times 0.4+0.2\times 0.6=0.28+0.12=0.4$ (M1, A1). $P(A\cap B)=0.28$; $P(A\mid B)=\dfrac{0.28}{0.4}=0.7$ (M1, A1).
7. (a) Mutually exclusive means $A\cap B$ is impossible, so $P(A\mid B)=0$ (A1). (b) Independent: $P(A\cap B)=0.3\times 0.6=0.18$ (M1); $P(A\cup B)=0.3+0.6-0.18=0.72$ (M1, A1).
