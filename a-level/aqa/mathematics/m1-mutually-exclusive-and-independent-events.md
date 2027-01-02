**Specification:** AQA A-Level Mathematics 7357 — 3.12–3.16, 3.21 Statistics and use of data, M1.

## What you need to know

**Analogy:** mutually exclusive events are like two numbers on a die: if you roll one, the other cannot happen. Independent events are like two different dice thrown across the room: the result on one die does not change the chances for the other. Two events can be one or the other; with non-zero probabilities they cannot be both.

### 1. Events, sample space and basic rules

An **event** is a set of outcomes of an experiment, for example "the die shows an even number". The **sample space** is the set of all outcomes. For any event $A$:

- $0\le P(A)\le 1$; $P(\text{impossible})=0$; $P(\text{certain})=1$.
- The **complement** $A'$ is "not $A$", and $P(A')=1-P(A)$.
- $A\cap B$ means "$A$ and $B$ together"; $A\cup B$ means "$A$ or $B$ (or both)".
- **Addition rule:** $P(A\cup B)=P(A)+P(B)-P(A\cap B)$, because the overlap is counted twice in $P(A)+P(B)$.

Useful in Venn diagrams: fill the intersection first, put $P(A)-P(A\cap B)$ in the $A$-only region, and the whole rectangle is $1$.

### 2. Mutually exclusive events

Two events are **mutually exclusive** if they cannot both happen at the same time. Then $P(A\cap B)=0$ and the addition rule simplifies to

$$ P(A\cup B)=P(A)+P(B). $$

Example: on one roll of a fair die, "an even number" and "an odd number" are mutually exclusive. "An even number" and "a multiple of $3$" are **not** mutually exclusive, because $6$ is both.

**Consequence to remember:** if $A$ and $B$ are mutually exclusive, then knowing $A$ happened means $B$ cannot happen ($P(B\mid A)=0$), so they are **not independent** when both have non-zero probability.

### 3. Independent events

Two events are **independent** if one happening does not change the probability of the other in any way. For independent events

$$ P(A\cap B)=P(A)\,P(B), $$

and also $P(A\mid B)=P(A)$ and $P(B\mid A)=P(B)$.

**Tests for independence** (both are valid):

1. Multiply the two probabilities and compare with $P(A\cap B)$. Equal means independent.
2. Compute a conditional probability, for example $P(A\mid B)=\frac{P(A\cap B)}{P(B)}$, and compare with $P(A)$. Equal means independent.

**Example:** roll a fair die and toss a fair coin. $P(\text{six and head})=\frac16\times\frac12=\frac1{12}$ because the two experiments do not affect each other.

### 4. "At least one" and the complement

For independent events, the quickest route to "at least one" goes through the complement:

$$ P(\text{at least one of } A,B)=1-P(\text{neither } A\text{ nor } B)=1-P(A')\,P(B'). $$

This works because, when $A$ and $B$ are independent, $A'$ and $B'$ are also independent.

### 5. Using a table to test independence

For a two-way table of two events:

1. Find the total number of items $n$.
2. Compute $P(A)=\frac{\text{number in }A}{n}$, $P(B)=\frac{\text{number in }B}{n}$ and $P(A\cap B)=\frac{\text{number in both}}{n}$.
3. Compare $P(A\cap B)$ with $P(A)P(B)$. Equal means independent; different means not independent.
4. Say what the answer means in context.

## Key terms

| Term | Meaning |
| --- | --- |
| Event | A set of outcomes of an experiment |
| Sample space | All possible outcomes |
| Complement $A'$ | The event that $A$ does not happen; $P(A')=1-P(A)$ |
| Intersection $A\cap B$ | Both $A$ and $B$ happen |
| Union $A\cup B$ | $A$ or $B$ or both happen |
| Mutually exclusive | Cannot happen together: $P(A\cap B)=0$ |
| Addition rule | $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ |
| Independent events | One event does not change the probability of the other |
| Multiplication rule | For independent events, $P(A\cap B)=P(A)P(B)$ |
| Conditional probability | $P(A\mid B)=P(A\cap B)/P(B)$ |
| Venn diagram | Rectangle showing events as overlapping regions |
| "At least one" | One or more of the events happen; use $1-P(\text{none})$ |

## Worked examples

### Example 1: mutually exclusive events (4 marks)

$A$ and $B$ are mutually exclusive with $P(A)=0.45$ and $P(B)=0.35$.

1. Find $P(A\cup B)$. (M1)(A1)
2. Find the probability that neither $A$ nor $B$ happens. (A1)
3. State the value of $P(A\cap B)$ and explain why. (A1)

**Solution:** 1. Since the events are mutually exclusive, $P(A\cup B)=P(A)+P(B)=0.45+0.35=0.80$. (M1)(A1) 2. $P(\text{neither})=1-0.80=0.20$. (A1) 3. $P(A\cap B)=0$, because mutually exclusive events cannot happen at the same time. (A1)

### Example 2: testing independence from a table (4 marks)

In a class of 100 students, 60 study Maths, 25 study Physics and 15 study both.

1. Find $P(\text{Maths})$, $P(\text{Physics})$ and $P(\text{Maths}\cap\text{Physics})$. (A1)(A1)
2. Determine whether studying Maths and studying Physics are independent. (M1)(A1)

**Solution:** 1. $P(\text{M})=\frac{60}{100}=0.6$; $P(\text{P})=\frac{25}{100}=0.25$; $P(\text{M}\cap\text{P})=\frac{15}{100}=0.15$. (A1)(A1) 2. $P(\text{M})\times P(\text{P})=0.6\times0.25=0.15=P(\text{M}\cap\text{P})$. (M1) The product equals the intersection probability, so studying Maths and studying Physics are independent in this class. (A1)

### Example 3: testing independence from probabilities (4 marks)

$P(A)=0.3$, $P(B)=0.5$ and $P(A\cup B)=0.65$.

1. Find $P(A\cap B)$.
2. Determine whether $A$ and $B$ are independent.

**Solution:** 1. $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ gives $0.65=0.3+0.5-P(A\cap B)$, so $P(A\cap B)=0.3+0.5-0.65=0.15$. (M1)(A1) 2. $P(A)P(B)=0.3\times0.5=0.15=P(A\cap B)$. (M1) Since the product equals $P(A\cap B)$, the events are independent. (A1)

### Example 4: "at least one" with independent events (5 marks)

$A$ and $B$ are independent with $P(A)=0.4$ and $P(B)=0.3$.

1. Find $P(\text{neither } A \text{ nor } B)$.
2. Find $P(\text{at least one of } A,B)$.
3. State the assumption used.

**Solution:** 1. $P(A')=0.6$ and $P(B')=0.7$, so $P(\text{neither})=0.6\times0.7=0.42$. (M1)(A1) 2. $P(\text{at least one})=1-0.42=0.58$. (M1)(A1) 3. Independence is used: the complement events are independent, so their probabilities multiply. (B1)

## Exam technique and mark-scheme wording

- **State the rule you use:** "mutually exclusive, so $P(A\cap B)=0$" or "independent, so $P(A\cap B)=P(A)P(B)$". This earns the method mark even if the arithmetic slips.
- In independence tests, **compare the two numbers explicitly**: "$0.15=0.15$, so independent" or "$0.16\ne0.15$, so not independent". Never just write "yes" or "no".
- For "at least one", use the complement: "$P(\text{at least one})=1-P(\text{none})$" earns the method mark.
- Watch for "**or**" (union) against "**and**" (intersection).
- **"Do not accept"**: assuming independence without a reason; treating mutually exclusive events as independent; using $P(A)+P(B)$ when the events overlap.
- Context questions (AO2) expect a sentence: "the events are not independent, because the probability a student takes Physics changes when we already know they take Maths".
- Draw a Venn diagram or two-way table early when the information is given in words or as counts.

## Common examiner mistakes

1. **Confusing "mutually exclusive" with "independent".** Mutually exclusive events cannot happen together; independent events do not affect each other's probabilities.
2. **Using $P(A\cup B)=P(A)+P(B)$ for events that overlap.** Correct: subtract $P(A\cap B)$.
3. **Multiplying probabilities without checking independence.** Correct: multiply only when independence is stated or shown.
4. **Forgetting to subtract $P(A\cap B)$ in the addition rule**, so the overlap is counted twice.
5. **Using the wrong denominator in a conditional probability.** $P(A\mid B)$ divides by $P(B)$, the probability of the "given" event.
6. **Assuming two events with non-zero probabilities that are mutually exclusive are independent.** Correct: $P(A\cap B)=0$ but $P(A)P(B)>0$, so they are not independent.
7. **For "at least one", adding the probabilities directly** ($0.4+0.3=0.7$ in Example 4). Correct: use $1-P(\text{none})=0.58$.
8. **Concluding independence from one event having probability $\frac12$ by luck** without the product test; always compare $P(A\cap B)$ with $P(A)P(B)$.

## Self-check quiz

1. $A$ and $B$ are mutually exclusive with $P(A)=0.4$ and $P(B)=0.3$. Find $P(A\cup B)$ and $P(\text{neither})$.
2. $C$ and $D$ are independent with $P(C)=0.6$ and $P(D)=0.5$. Find $P(C\cap D)$ and $P(C\cup D)$.
3. Two mutually exclusive events each have probability $0.6$. Is this possible? Explain.
4. $P(A)=0.5$, $P(B)=0.4$ and $P(A\cap B)=0.2$. Are $A$ and $B$ independent?
5. $P(E)=0.7$, $P(F)=0.2$ and $P(E\cap F)=0.14$. Are $E$ and $F$ independent?
6. $A$ and $B$ are mutually exclusive with $P(A)=0.3$ and $P(B)=0.4$. Are they independent? Explain.
7. $P(A)=0.35$, $P(B)=0.45$ and $P(A\cup B)=0.6$. Find $P(A\cap B)$ and decide whether $A$ and $B$ are independent.
8. A fair die is rolled twice. Find the probability of at least one six.

```youtube
id: oYZ_m86leYs
title: A-Level Maths: M1-08 [Probability: Independent or Mutually Exclusive?]
channel: TLMaths
```

```youtube
id: sMh8tsW_b_I
title: Mutually Exclusive and Independent Events
channel: Maths Genie
```

## Self-check answers

1. $P(A\cup B)=0.4+0.3=0.7$ (mutually exclusive); $P(\text{neither})=1-0.7=0.3$. (2 marks)
2. $P(C\cap D)=0.6\times0.5=0.3$; $P(C\cup D)=0.6+0.5-0.3=0.8$. (2 marks)
3. No: mutually exclusive means $P(A\cup B)=P(A)+P(B)=1.2>1$, which is impossible. (1 mark)
4. Yes: $P(A)P(B)=0.5\times0.4=0.2=P(A\cap B)$. (1 mark)
5. Yes: $P(E)P(F)=0.7\times0.2=0.14=P(E\cap F)$. (1 mark)
6. No: $P(A\cap B)=0$ (mutually exclusive) but $P(A)P(B)=0.12\ne0$; since $P(A\mid B)=0\ne0.3=P(A)$, the events are not independent. (2 marks)
7. $P(A\cap B)=0.35+0.45-0.6=0.2$; $P(A)P(B)=0.35\times0.45=0.1575\ne0.2$, so not independent. (2 marks)
8. Rolls are independent: $P(\text{no six})=\left(\frac56\right)^2=\frac{25}{36}$, so $P(\text{at least one six})=1-\frac{25}{36}=\frac{11}{36}$. (2 marks)
