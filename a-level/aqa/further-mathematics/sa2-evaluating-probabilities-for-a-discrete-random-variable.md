**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SA2.

## What you need to know

A **discrete random variable** (DRV) $X$ takes separate values $x_1,x_2,\dots$ with probabilities that add to 1. **Evaluating probabilities** means finding the chance of an event such as $X=2$, $X\le2$, $X\ge3$ or $1<X\le3$ from the table or formula for the distribution. Start from zero: a probability is a number from 0 to 1, and an event is a set of values of $X$.

**Analogy:** the distribution is like a set of labelled envelopes that hold the whole probability 1, split between them. The chance of "2 or more" is the total contents of the envelopes labelled 2, 3, 4, and so on.

### 1. Reading a probability table

| $x$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| $P(X=x)$ | 0.1 | 0.25 | 0.35 | 0.3 |

1. Check the probabilities add to 1: $0.1+0.25+0.35+0.3=1$.
2. Pick out the values that match the event.
3. Add their probabilities. For example $P(X\ge2)=0.35+0.3=0.65$.

### 2. The five standard probability phrases

| Event | How to find it |
| --- | --- |
| $P(X=a)$ | the single probability in the table |
| $P(X\le a)$ | add all probabilities for values up to and including $a$ |
| $P(X\ge a)$ | add all probabilities for $a$ and above |
| $P(X>a)$ | $1-P(X\le a)$ — easiest when the complement has fewer values |
| $P(a<X\le b)$ | $P(X\le b)-P(X\le a)$; add the probabilities for $a<x\le b$ |

Key point: the words "at least" ($\ge$) and "more than" ($>$) differ. $P(X\ge2)$ includes 2; $P(X>2)$ does not.

### 3. Using the complement

Since the probabilities total 1:
$$P(X<a)=1-P(X\ge a),\qquad P(X>a)=1-P(X\le a).$$
For a table with many values this saves adding several probabilities. For "X is not 1": $P(X\ne1)=1-P(X=1)$.

### 4. Events with no probability: impossible and certain

- If a value is outside the support, its probability is 0. For $P(X=r)=kr$ with $r=1,\dots,4$, $P(X=5)=0$.
- $P(4\le X\le6)=P(X=4)+P(X=5)+P(X=6)=P(X=4)$ when $X$ only takes values up to 4.
- The total probability is 1, so $P(X\ge1)=1$ when 1 is the smallest possible value.

### 5. From a formula with a constant

Numbered method:

1. Find $k$ from $\sum P(X=x)=1$.
2. List the values that fit the event.
3. Substitute each into the formula with $k$ and add.
4. If the event is "≥" and there are many terms, use 1 minus the complement instead.

Example: $P(X=r)=k(r+1)$ for $r=1,2,3,4$. Sum: $2k+3k+4k+5k=14k=1$, so $k=\frac1{14}$. Then
$$P(X\le2)=\frac{2}{14}+\frac{3}{14}=\frac{5}{14},\qquad P(X\ge3)=1-\frac{5}{14}=\frac{9}{14}.$$

### 6. Events from a worded model

1. Define the DRV and its possible values.
2. Check whether draws are with or without replacement; with replacement keeps the same probabilities on each draw.
3. List the outcomes in the event and add their probabilities, or find the complement.
4. State the answer as a fraction or decimal; give it to 3 significant figures only if asked, or exactly when the question says "exact".

## Key terms

| Term | Meaning |
| --- | --- |
| Discrete random variable | A quantity taking separate values with probabilities adding to 1 |
| Probability distribution | The table or formula of $P(X=x)$ |
| Support | The list of values $X$ can take |
| Event | A set of values of $X$ |
| Complement | Everything other than the event; probability $1-P(\text{event})$ |
| At least | $\ge$, includes the value named |
| More than | $>$, excludes the value named |
| At most | $\le$, includes the value named |
| Impossible event | Probability 0; a value outside the support |
| Certain event | Probability 1; all of the support included |
| With replacement | Probabilities do not change from one draw to the next |
| Without replacement | The probabilities change after each draw |
| Exact probability | A fraction or surd, not a rounded decimal |

## Worked examples

### Example 1: reading probabilities from a table (4 marks)

The DRV $X$ has the distribution below. Find $P(X\ge2)$, $P(X>2)$ and $P(1\le X\le2)$.

| $x$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| $P(X=x)$ | 0.1 | 0.25 | 0.35 | 0.3 |

1. $P(X\ge2)=P(X=2)+P(X=3)=0.35+0.3=0.65$. (B1)
2. $P(X>2)=P(X=3)=0.3$. (B1)
3. $P(1\le X\le2)=P(X=1)+P(X=2)=0.25+0.35=0.6$. (M1, A1)

### Example 2: using the complement (3 marks)

Using the same table, find $P(X\ne1)$ and $P(X>0)$.

1. $P(X\ne1)=1-P(X=1)=1-0.25=0.75$. (M1, A1)
2. $P(X>0)=1-P(X=0)=1-0.1=0.9$. Or add $0.25+0.35+0.3=0.9$. (A1)

### Example 3: probabilities from a formula (5 marks)

The DRV $X$ has $P(X=r)=k(r+1)$ for $r=1,2,3,4$. Find $k$, then $P(X\le2)$ and $P(X\ge3)$.

1. $2k+3k+4k+5k=14k=1$, so $k=\frac1{14}$. (M1, A1)
2. $P(X=1)=\frac{2}{14}$, $P(X=2)=\frac{3}{14}$. (B1)
3. $P(X\le2)=\frac{2}{14}+\frac{3}{14}=\frac{5}{14}\approx0.357$. (M1, A1)
4. $P(X\ge3)=1-P(X\le2)=1-\frac{5}{14}=\frac{9}{14}\approx0.643$.

### Example 4: three independent trials (4 marks)

A biased coin shows heads with probability 0.4. It is tossed three times, and $X$ is the number of heads. Find $P(X\ge2)$ and $P(X=0)$.

1. Tosses are independent, so $P(X=3)=0.4^3=0.064$. (M1)
2. $P(X=2)=3\times0.4^2\times0.6=0.288$ (three orders: HHT, HTH, THH). (M1)
3. $P(X\ge2)=0.288+0.064=0.352$. (A1)
4. $P(X=0)=0.6^3=0.216$. (A1)

## Exam technique and mark-scheme wording

- "Find the probability that" — write the event in symbols first, for example $P(X\ge2)=P(X=2)+P(X=3)$. That line is usually the method mark (M1).
- "Exact probability" means a fraction or surd. A rounded decimal can lose the accuracy mark (A1).
- Read "at least", "more than", "fewer than", "between" carefully: "between 1 and 3 inclusive" is $1\le X\le3$; "between 1 and 3" in maths means $1<X<3$.
- If you use a complement, write $1-P(\dots)$ so the method is visible.
- For "hence" parts, use the $k$ or probability from the previous part; a fresh method may lose marks.
- When the answer is a probability, check it lies between 0 and 1.
- Mark-scheme wording often allows equivalent fractions: "allow $\frac{5}{14}$, $0.357$, $35.7\%$ unless exact requested".
- For repeated trials, state independence and, for "2 heads in 3 tosses", show the factor 3 (or $\binom32$) for the orders; a missing factor of 3 loses the answer mark.

## Common examiner mistakes

1. Mixing up $P(X\ge2)$ and $P(X>2)$: the first includes 2, the second does not.
2. Using the complement wrongly: $P(X>2)=1-P(X\le2)$, not $1-P(X\le3)$.
3. Adding probabilities of values outside the support: their probability is 0, so nothing is added.
4. Rounding $k$ to 2 significant figures before using it, so later answers drift.
5. Forgetting the number of orders in a repeated-trial event (missing $\binom32$ or the factor 3).
6. Writing a probability above 1 or below 0: check the answer.
7. Using the table for a "without replacement" question as if draws were independent.
8. Giving only a decimal when the question says "exact".

## Self-check quiz

1. The DRV $X$ has $P(X=0)=0.15$, $P(X=1)=0.45$, $P(X=2)=0.4$. Find $P(X\ge1)$.
2. For the same $X$, find $P(X>0)$ and $P(X\ne2)$.
3. The DRV $Y$ has $P(Y=r)=kr$ for $r=1,2,3,4$. Find $k$.
4. For $Y$ in question 3, find $P(Y\ge3)$ and $P(Y<3)$.
5. The DRV $Z$ has $P(Z=r)=k(r+2)$ for $r=0,1,2,3$. Find $k$ and $P(Z\le1)$.
6. A fair die is rolled twice and $X$ is the number of sixes. Find $P(X\ge1)$.
7. The DRV $W$ takes the values 1, 2, 3, 4, 5 with equal probability. Find $P(2\le W\le4)$.
8. The DRV $X$ has $P(X=r)=k\binom{3}{r}$ for $r=0,1,2,3$. Find $k$ and $P(X\ge2)$.

```youtube
id: 4Z9fsSEN3Mw
title: A-Level Maths: N1-02 [DRV: Tabular Example 1]
channel: TLMaths
```

```youtube
id: lpn7Z9G9M3A
title: A-Level Maths: N1-08 [DRV: Alegbraic Function Example 1]
channel: TLMaths
```

## Self-check answers

1. $P(X\ge1)=1-P(X=0)=1-0.15=0.85$. (M1, A1)
2. $P(X>0)=0.85$ (values 1 and 2; same as $1-P(X=0)$). $P(X\ne2)=1-0.4=0.6$. (A1 each)
3. $k+2k+3k+4k=10k=1$, so $k=0.1$. (M1, A1)
4. $P(Y\ge3)=0.3+0.4=0.7$. $P(Y<3)=P(Y=1)+P(Y=2)=0.1+0.2=0.3$. (A1 each)
5. $2k+3k+4k+5k=14k=1$, so $k=\frac1{14}$. $P(Z\le1)=\frac{2}{14}+\frac{3}{14}=\frac{5}{14}$. (M1A1, M1A1)
6. $P(\text{no six})=(\frac56)^2=\frac{25}{36}$, so $P(X\ge1)=1-\frac{25}{36}=\frac{11}{36}\approx0.306$. (M1A1, A1)
7. Each probability is $\frac15$. $P(2\le W\le4)=\frac15+\frac15+\frac15=\frac35$. (B2)
8. $\sum\binom{3}{r}=2^3=8$, so $k=\frac18$. $P(X\ge2)=\frac{3}{8}+\frac18=\frac{4}{8}=\frac12$. (M1A1, M1A1)
