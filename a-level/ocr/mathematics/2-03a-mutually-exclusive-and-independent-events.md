**Specification:** OCR A Level Mathematics A H240 — 2.03a Mutually exclusive and independent events (Probability).

## What you need to know

**Analogy:** mutually exclusive events are two bus routes that share no stop: one bus cannot be on both routes. Independent events are two separate clocks in two different towns: finding that one has stopped tells you nothing about the other. Shared stops are overlap. Connected clocks are dependence.

An **event** is a set of outcomes you care about. The **sample space** $S$ is the list of all possible outcomes. The probability $P(A)$ of an event $A$ is a number from $0$ to $1$, and $P(S)=1$. The **complement** $A'$ is "not $A$", the rest of the sample space.

The set $A\cap B$ means "$A$ and $B$ both happen" (the **intersection**). The set $A\cup B$ means "$A$ or $B$ (or both) happen" (the **union**).

### The addition rule

$$P(A\cup B)=P(A)+P(B)-P(A\cap B)$$

**Why:** adding $P(A)$ and $P(B)$ counts the outcomes in the overlap $A\cap B$ twice, so subtract it once. Rearranged, this gives $P(A\cap B)=P(A)+P(B)-P(A\cup B)$ and $P(A\cap B')=P(A)-P(A\cap B)$ (the part of $A$ outside $B$).

For three events, add the singles, subtract the pairwise overlaps, then add back the triple overlap:

$$P(A\cup B\cup C)=P(A)+P(B)+P(C)-P(A\cap B)-P(A\cap C)-P(B\cap C)+P(A\cap B\cap C)$$

### Mutually exclusive events

Two events are **mutually exclusive** if they cannot happen at the same time. Then $A\cap B$ is impossible, so

$$P(A\cap B)=0 \quad\text{and}\quad P(A\cup B)=P(A)+P(B)$$

Consequences for mutually exclusive $A$ and $B$:

- $P(A)+P(B)\le 1$, because a probability can never exceed $1$.
- $P(A'\cap B')=1-P(A)-P(B)$.
- $P(A\cap B')=P(A)$ and $P(A'\cap B)=P(B)$, because $A$ and $B$ never overlap.
- Three events are mutually exclusive if every pair has $P=0$. They are **exhaustive** if their union is the whole sample space, so their probabilities add to $1$.

### Independent events

Two events are **independent** if one happening does not change the chance of the other. The test is

$$P(A\cap B)=P(A)\times P(B)$$

Equivalently, $P(A\mid B)=P(A)$ (see note 2.03c), where $P(A\mid B)$ means "the probability of $A$ given $B$".

If $A$ and $B$ are independent, then $A$ and $B'$, $A'$ and $B$, and $A'$ and $B'$ are all independent too, so

$$P(A'\cap B)=P(A')\times P(B)=(1-P(A))P(B)$$

$$P(A'\cap B')=P(A')\times P(B')=(1-P(A))(1-P(B))$$

### Mutually exclusive or independent? Not the same

| | Mutually exclusive | Independent |
|---|---|---|
| Meaning | cannot both happen | one does not affect the other |
| Key formula | $P(A\cap B)=0$ | $P(A\cap B)=P(A)P(B)$ |
| Effect on $P(A\cup B)$ | $P(A)+P(B)$ | $P(A)+P(B)-P(A)P(B)$ |

If $P(A)>0$ and $P(B)>0$, the two ideas cannot both hold: mutually exclusive forces $P(A\cap B)=0$, but independence forces $P(A\cap B)=P(A)P(B)>0$. So two events with a real chance each cannot be both.

### Method for a worded question

1. Name each event in words and with a letter, for example $A=$ "the student plays football".
2. Write down the probabilities you are given. Use $P(A')=1-P(A)$ when the complement is easier.
3. Deciding "mutually exclusive" or "independent" comes from the words of the question or from a test on the numbers, never from a guess.
4. Apply the addition rule or the multiplication rule. Do not mix them up.
5. Check your answer: every probability must lie between $0$ and $1$.

## Key terms

| Term | Meaning |
|---|---|
| Event | A set of outcomes of an experiment, written $A$, $B$, and so on |
| Sample space $S$ | All possible outcomes together; $P(S)=1$ |
| Complement $A'$ | The event "not $A$"; $P(A')=1-P(A)$ |
| Intersection $A\cap B$ | Both $A$ and $B$ happen |
| Union $A\cup B$ | At least one of $A$ and $B$ happens |
| Mutually exclusive | Cannot happen together; $P(A\cap B)=0$ |
| Addition rule | $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ |
| Independent | One event does not change the probability of the other; $P(A\cap B)=P(A)P(B)$ |
| Multiplication rule | $P(A\cap B)=P(A\mid B)P(B)$; becomes $P(A)P(B)$ when independent |
| Exhaustive events | Together they cover all outcomes, so their probabilities sum to 1 |
| Pairwise mutually exclusive | Every pair of the events has no overlap |
| Test for independence | Compare $P(A\cap B)$ with $P(A)\times P(B)$: equal means independent |

## Worked examples

### Example 1 (addition rule and independence test)

Given $P(A)=0.45$, $P(B)=0.30$ and $P(A\cap B)=0.12$, find $P(A\cup B)$, $P(A'\cap B')$, $P(A\mid B)$, and decide whether $A$ and $B$ are independent.

1. Addition rule: $P(A\cup B)=P(A)+P(B)-P(A\cap B)=0.45+0.30-0.12=0.63$ (M1 substituting, A1).
2. Complement: $P(A'\cap B')=1-P(A\cup B)=1-0.63=0.37$ (M1, A1).
3. Conditional: $P(A\mid B)=\dfrac{P(A\cap B)}{P(B)}=\dfrac{0.12}{0.30}=0.4$ (M1, A1).
4. Test independence: $P(A)\times P(B)=0.45\times 0.30=0.135$. This is not equal to $P(A\cap B)=0.12$, so $A$ and $B$ are **not independent** (M1 comparing, A1 conclusion).

### Example 2 (mutually exclusive)

$A$ and $B$ are mutually exclusive with $P(A)=0.35$ and $P(A\cup B)=0.8$. Find $P(B)$, $P(A'\cap B')$ and $P(A'\cap B)$.

1. Mutually exclusive, so $P(A\cup B)=P(A)+P(B)$: $0.8=0.35+P(B)$, giving $P(B)=0.45$ (M1, A1).
2. $P(A'\cap B')=1-P(A\cup B)=1-0.8=0.2$ (A1).
3. Because the events do not overlap, $A'\cap B$ is just $B$: $P(A'\cap B)=P(B)=0.45$ (M1, A1).

### Example 3 (independent events)

$A$ and $B$ are independent with $P(A)=0.6$ and $P(B)=0.5$. Find $P(A\cap B)$, $P(A\cup B)$, $P(\text{exactly one})$ and $P(\text{neither})$.

1. $P(A\cap B)=P(A)P(B)=0.6\times 0.5=0.3$ (M1, A1).
2. $P(A\cup B)=P(A)+P(B)-P(A\cap B)=0.6+0.5-0.3=0.8$ (M1, A1).
3. $P(\text{exactly one})=P(A\cap B')+P(A'\cap B)=0.6\times 0.5+0.4\times 0.5=0.3+0.2=0.5$ (M1, A1).
4. $P(\text{neither})=P(A'\cap B')=0.4\times 0.5=0.2$ (A1). Check: $0.3+0.5+0.2=1$.

### Example 4 (same data, two cases)

$P(A)=0.5$ and $P(A\cup B)=0.8$. Find $P(B)$ if (i) $A$ and $B$ are mutually exclusive, (ii) $A$ and $B$ are independent.

1. (i) Mutually exclusive: $0.8=0.5+P(B)$, so $P(B)=0.3$ (M1, A1).
2. (ii) Independent: $P(A\cap B)=0.5P(B)$. Use the addition rule: $0.8=0.5+P(B)-0.5P(B)$ (M1).
3. Simplify: $0.8=0.5+0.5P(B)$, so $0.5P(B)=0.3$ and $P(B)=0.6$ (M1, A1). Check: $0.5\times 0.6=0.3$ and $0.5+0.6-0.3=0.8$.

## Exam technique and mark-scheme wording

- "State, with a reason, whether $A$ and $B$ are independent" needs a calculation: show $P(A)\times P(B)$ and compare it with $P(A\cap B)$, then write "since $0.135\ne 0.12$, not independent" (or "equal, so independent"). The mark is for the comparison and the conclusion, not for the word alone.
- "Given that $A$ and $B$ are mutually exclusive..." means you may write $P(A\cap B)=0$ straight away; quote it as a reason (B1).
- "The events are exhaustive" means their union is $S$, so add the probabilities and set them to $1$.
- In "show that" questions, do not round early. Keep fractions or full decimals until the final line.
- When asked for "the probability that at least one happens", use $P(A\cup B)=1-P(A'\cap B')$. This is often faster than the addition rule.
- A reasoning question ("criticise the assumption of independence", AO3) is usually worth 2 marks: one for saying the assumption fails, one for saying why (shared cause, no replacement, changing conditions).

## Common examiner mistakes

1. Adding probabilities for independent events to find $P(A\cap B)$. Correct: multiply, $P(A\cap B)=P(A)P(B)$.
2. Forgetting to subtract the overlap: writing $P(A\cup B)=P(A)+P(B)$ when the events are not mutually exclusive. Correct: subtract $P(A\cap B)$.
3. Treating "mutually exclusive" and "independent" as the same thing. Correct: exclusive gives $P(A\cap B)=0$; independent gives $P(A\cap B)=P(A)P(B)$.
4. Claiming two events with $P(A)=0.3$ and $P(B)=0.6$ are independent because they are mutually exclusive. Correct: $P(A)P(B)=0.18\ne 0$, so not independent.
5. Checking independence against $P(A)+P(B)$ instead of $P(A)P(B)$.
6. Using a probability such as $0.35+0.8=1.15$ without noticing it is impossible. Correct: check $P(A\cup B)\le 1$ and adjust the method.
7. Forgetting that $A'\cap B$ is not the same as $A\cap B'$. The first is "$B$ only", the second is "$A$ only".

## Self-check quiz

1. $P(A)=0.5$, $P(B)=0.4$ and $P(A\cap B)=0.2$. Find $P(A\cup B)$ and state, with a reason, whether $A$ and $B$ are independent.
2. $P(C)=0.25$ and $P(D)=0.4$, and $C$ and $D$ are mutually exclusive. Find $P(C\cup D)$ and $P(C'\cap D')$.
3. $A$ and $B$ are independent with $P(A)=0.7$ and $P(B)=0.3$. Find $P(A\cap B)$, $P(\text{neither})$ and $P(\text{exactly one})$.
4. True or false: mutually exclusive events with $P(A)=0.3$ and $P(B)=0.6$ are independent. Give a reason.
5. $P(A)=0.6$, $P(B)=0.45$ and $P(A\cup B)=0.75$. Find $P(A\cap B)$, $P(A\mid B)$ and decide whether $A$ and $B$ are independent.
6. Three mutually exclusive events $A$, $B$, $C$ have $P(A)=0.2$, $P(B)=3k$, $P(C)=k$ and $P(A\cup B\cup C)=0.6$. Find $k$ and $P(B)$.
7. $P(A)=0.4$, $P(B)=0.5$, and $A$ and $B$ are independent. Find $P(A'\cap B')$.

```youtube
id: sMh8tsW_b_I
title: Mutually Exclusive and Independent Events
channel: Maths Genie
```

## Self-check answers

1. $P(A\cup B)=0.5+0.4-0.2=0.7$ (M1, A1). $P(A)P(B)=0.5\times 0.4=0.2=P(A\cap B)$, so independent (M1, A1).
2. $P(C\cup D)=0.25+0.4=0.65$ (A1). $P(C'\cap D')=1-0.65=0.35$ (M1, A1).
3. $P(A\cap B)=0.7\times 0.3=0.21$ (A1). $P(\text{neither})=0.3\times 0.7=0.21$ (M1, A1). $P(\text{exactly one})=0.7\times 0.7+0.3\times 0.3=0.49+0.09=0.58$ (M1, A1).
4. False (B1). $P(A\cap B)=0$ (mutually exclusive) but $P(A)P(B)=0.3\times 0.6=0.18\ne 0$ (M1), so they are not independent (A1).
5. $P(A\cap B)=0.6+0.45-0.75=0.3$ (M1, A1). $P(A\mid B)=0.3/0.45=\frac{2}{3}$ (M1, A1). $P(A)P(B)=0.6\times 0.45=0.27\ne 0.3$, so not independent (M1, A1).
6. $0.2+3k+k=0.6$, so $4k=0.4$ and $k=0.1$ (M1, A1). $P(B)=0.3$ (A1).
7. $P(A\cap B)=0.4\times 0.5=0.2$ (M1). $P(A'\cap B')=1-P(A\cup B)=1-(0.4+0.5-0.2)=0.3$ (M1, A1).
