**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SA1.

## What you need to know

A **random variable** is a numerical quantity whose value depends on chance. A **discrete** random variable (DRV) takes values that can be listed, such as number of heads, number of customers or a score. The formal symbol is $X$, and a typical value is $x$.

**Analogy:** a DRV is like a prize draw with a known list of prizes (the values), plus a list of how often each prize turns up in the long run (the probabilities). The probability function is that second list.

### 1. What a probability distribution must satisfy

A DRV $X$ has a **probability function** (or probability distribution) that gives $P(X=x)$ for every possible value $x$.

1. Every probability is at least 0: $P(X=x)\ge0$ for every $x$.
2. The probabilities add up to 1: $\sum P(X=x)=1$.
3. Only the listed values have non-zero probability; every other value has probability 0.

If a rule has an unknown constant (such as $k$), use rule 2 to find it. Never find $k$ by setting a single probability equal to 1.

### 2. Given by a table

| $x$ | 0 | 1 | 2 |
| --- | --- | --- | --- |
| $P(X=x)$ | 0.2 | 0.5 | 0.3 |

To use a table: check the probabilities add to 1 (0.2 + 0.5 + 0.3 = 1), then read or add probabilities for the events you need. If the table has a letter, still use the sum of all the probabilities equal to 1 first.

### 3. Given by a function

The probabilities may come from a formula, for example $P(X=r)=kr$ for $r=1,2,3,4$, or $P(X=r)=k\binom{3}{r}$.

Numbered method for a function with an unknown $k$:

1. Write the list of allowed values of $r$.
2. Evaluate the formula at each value in terms of $k$.
3. Add the results and set the total equal to 1.
4. Solve for $k$.
5. Check every resulting probability is between 0 and 1, and that they sum to 1.

Example: $P(X=r)=kr$ for $r=1,2,3,4$ gives $k+2k+3k+4k=10k=1$, so $k=0.1$ and the probabilities are 0.1, 0.2, 0.3, 0.4. The probabilities are all valid and sum to 1.

If the formula contains a sum, use the standard sums:
$$\sum_{r=1}^{n} r=\frac{n(n+1)}{2},\qquad \sum_{r=1}^{n} r^2=\frac{n(n+1)(2n+1)}{6},\qquad \sum_{r=0}^{n}\binom{n}{r}=2^n.$$

For example, $P(X=r)=kr$ for $r=1,\dots,5$ has $\sum r=15$, so $k=\frac1{15}$.

### 4. Mode and median of a DRV

- The **mode** is the value with the largest probability. A DRV can have two modes (if two values tie for the largest probability).
- The **median** is the smallest value $m$ with $P(X\le m)\ge\frac12$. Add the probabilities in increasing order of $x$ until you reach at least 0.5.

Example with probabilities 0.1, 0.2, 0.3, 0.4 at $x=1,2,3,4$: the mode is 4. Running totals: $P(X\le1)=0.1$, $P(X\le2)=0.3$, $P(X\le3)=0.6\ge0.5$, so the median is 3.

### 5. Cumulative distribution function

The **cumulative distribution function** (CDF) is $F(x)=P(X\le x)$. For a DRV it is a step function: it stays flat between values and jumps by $P(X=x)$ at each value.

- $F(x)=1$ for all $x\ge$ the largest value.
- $F(x)=P(X\le x)$ is non-decreasing.
- $P(X=x)=F(x)-F(x^{-})$, where $F(x^{-})$ is the value of $F$ just below $x$ (the cumulative total before $x$).

Numbered method to build a CDF from a table: list the values in order, keep a running total, write $F(x)$ as the running total at each value, and state that $F(x)=0$ below the smallest value and 1 from the largest value onwards.

## Key terms

| Term | Meaning |
| --- | --- |
| Random variable | A numerical outcome of a chance situation |
| Discrete random variable (DRV) | A random variable that takes a list of separate values |
| Probability distribution | The list or formula giving $P(X=x)$ for every value |
| Probability function | Another name for the distribution when it is given by a formula |
| Support | The set of values that $X$ can take |
| Unknown constant | A letter such as $k$ in a formula, found from $\sum P(X=x)=1$ |
| Mode | The value with the largest probability |
| Median | The smallest $m$ with $P(X\le m)\ge\frac12$ |
| Cumulative distribution function | $F(x)=P(X\le x)$, the running total of probabilities |
| Step function | A graph that is flat between values and jumps at each value |
| Valid distribution | Every probability is at least 0 and the total is 1 |
| $\sum P(X=x)=1$ | The condition used to find $k$ and to check a table |

## Worked examples

### Example 1: finding $k$ from a linear function (4 marks)

The DRV $X$ has $P(X=r)=kr$ for $r=1,2,3,4$. Find $k$, the mode and the median.

1. The probabilities are $k,\,2k,\,3k,\,4k$. (B1)
2. Sum to 1: $k+2k+3k+4k=10k=1$, so $k=0.1$. (M1)
3. Probabilities: 0.1, 0.2, 0.3, 0.4 (all valid, total 1). (A1)
4. The mode is 4 (largest probability 0.4). Running totals: $P(X\le2)=0.3$ and $P(X\le3)=0.6\ge0.5$, so the median is 3. (A1)

### Example 2: finding $k$ from a quadratic function (5 marks)

The DRV $X$ can take the values 3, 4 and 5, with $P(X=r)=kr^2$ for $r=3,4,5$. Find $k$, and the mode and median of $X$.

1. Probabilities: $P(X=3)=9k$, $P(X=4)=16k$, $P(X=5)=25k$. (M1)
2. $9k+16k+25k=50k=1$, so $k=\frac1{50}=0.02$. (M1, A1)
3. Probabilities: 0.18, 0.32, 0.5. Mode: the largest is 0.5, so the mode is 5. (B1)
4. $P(X\le3)=0.18<0.5$; $P(X\le4)=0.18+0.32=0.5\ge0.5$, so the median is 4. (A1)

### Example 3: completing a table and finding the median (4 marks)

The random variable $X$ has the distribution below. Find $a$, the mode and $P(X\le2)$.

| $x$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| $P(X=x)$ | 0.05 | $a$ | 0.35 | $2a$ |

1. Sum to 1: $0.05+a+0.35+2a=1$, so $0.4+3a=1$ and $a=0.2$. (M1, A1)
2. Probabilities: 0.05, 0.2, 0.35, 0.4. The largest is 0.4, so the mode is 3. (B1)
3. $P(X\le2)=P(X=0)+P(X=1)+P(X=2)=0.05+0.2+0.35=0.6$. (B1)

### Example 4: writing down a CDF (4 marks)

The DRV $X$ takes the values 1, 2, 3 with probabilities 0.2, 0.5 and 0.3. Write down $F(x)$ for all $x$, and use it to find $P(1<X\le2)$.

1. Running totals: $F(1)=0.2$, $F(2)=0.2+0.5=0.7$, $F(3)=1$. (M1)
2. So $F(x)=0$ for $x<1$; $F(x)=0.2$ for $1\le x<2$; $F(x)=0.7$ for $2\le x<3$; $F(x)=1$ for $x\ge3$. (A1)
3. $P(1<X\le2)=F(2)-F(1)=0.7-0.2=0.5$. (M1, A1)

## Exam technique and mark-scheme wording

- "Show that $k=\dots$" needs the equation $\sum P(X=x)=1$ written out with the terms in $k$. Setting one probability equal to 1 scores no marks.
- "State the mode" is usually a single mark; give the value of $x$, not the probability (unless asked for the greatest probability too).
- "Find the median" needs the cumulative check: state $P(X\le m)\ge\frac12$ and that it fails for the value below $m$. The exam answer is the value $m$.
- "Write down the probability distribution" means a full table with all values and probabilities, valid probabilities, total 1.
- "Write down $F(x)$" needs every interval: a piecewise answer is expected, not just the values at the points.
- Where a question gives a formula with $k$ and asks for a probability, use the value of $k$ you found, rounded only at the end.
- Check the mark total: a three-step finding-$k$ question is usually 3–4 marks, one for the sum equation, one for solving, one for the final probabilities.
- Common wording in mark schemes: "allow $k=0.1$ or $\frac{1}{10}$"; "do not accept just the words 'mode 4' with no probability check when the question says verify".

## Common examiner mistakes

1. Finding $k$ from one probability: wrong. Use $\sum P(X=x)=1$.
2. Forgetting to check $0\le P(X=x)\le1$: a negative $k$ or a probability above 1 means an error.
3. Giving the probability of the mode as the mode: the mode is the value $x$.
4. Using $P(X\le m)>\frac12$ instead of $\ge\frac12$: if the running total equals 0.5 exactly, that value is the median.
5. Writing the median as the average of two values: for a DRV the median is always one of the values of $X$.
6. Writing the CDF only at the points: $F(x)$ must be defined for every real $x$, with flat pieces between values.
7. Treating a continuous-looking rule as valid for values outside its support: only the stated values have those probabilities.
8. Rounding $k$ too early: keep the fraction or a full decimal through the later parts.

## Self-check quiz

1. The DRV $X$ has $P(X=r)=kr$ for $r=1,2,3$. Find $k$ and write out the distribution.
2. For the distribution in question 1, state the mode and the median.
3. The DRV $Y$ takes the values 2, 3, 5 with $P(Y=r)=kr^2$. Find $k$.
4. For $Y$ in question 3, find $P(Y\le3)$.
5. A DRV has probabilities $0.1$, $b$, $0.3$, $2b$ at $x=1,2,3,4$. Find $b$ and the mode.
6. A DRV $X$ takes values 0, 1, 2 with probabilities $0.2$, $0.5$, $0.3$. Write down $F(x)$ for $x\ge0$ and find $P(X>1)$.
7. The DRV $X$ has $P(X=r)=k\binom{4}{r}$ for $r=0,1,2,3,4$. Find $k$ and the mode.
8. A DRV takes values 1, 2, 3 with probabilities $2k$, $k$, $3k$. Find $k$ and the median.

```youtube
id: GKE_IIEO8sE
title: A-Level Maths: N1-01 [DRV: Introducing Discrete Random Variables]
channel: TLMaths
```

## Self-check answers

1. $k+2k+3k=6k=1$, so $k=\frac16$. Distribution: $P(X=1)=\frac16$, $P(X=2)=\frac13$, $P(X=3)=\frac12$. (M1 sum, A1 values)
2. Mode 3 (probability $\frac12$). Running totals: $P(X\le1)=\frac16$, $P(X\le2)=\frac16+\frac13=\frac12\ge\frac12$, so the median is 2. (A1)
3. $P(Y=2)=4k$, $P(Y=3)=9k$, $P(Y=5)=25k$; $38k=1$, so $k=\frac1{38}$. (M1, A1)
4. $P(Y\le3)=4k+9k=13k=\frac{13}{38}\approx0.342$. (A1)
5. $0.4+3b=1$, so $b=0.2$. Probabilities 0.1, 0.2, 0.3, 0.4; the mode is 4. (M1A1, B1)
6. $F(x)=0.2$ for $0\le x<1$; $F(x)=0.7$ for $1\le x<2$; $F(x)=1$ for $x\ge2$. $P(X>1)=1-P(X\le1)=1-0.7=0.3$. (A1, M1A1)
7. $\sum\binom{4}{r}=2^4=16$, so $k=\frac1{16}$. The probabilities are $\frac1{16},\frac4{16},\frac6{16},\frac4{16},\frac1{16}$; the mode is $r=2$. (M1A1, B1)
8. $2k+k+3k=6k=1$, so $k=\frac16$. Probabilities $\frac13,\frac16,\frac12$. $P(X\le1)=\frac13<\frac12$; $P(X\le2)=\frac13+\frac16=\frac12\ge\frac12$, so the median is 2. (M1A1, A1)
