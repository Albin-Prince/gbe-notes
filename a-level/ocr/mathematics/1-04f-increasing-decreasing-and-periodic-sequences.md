**Specification:** OCR A Level Mathematics A H240 — 1.04f Increasing, decreasing and periodic sequences (Sequences and series).

## What you need to know

A sequence is an ordered list of terms $u_1, u_2, u_3, \dots$ (see note 1.04e). Some sequences climb, some fall, some settle, and some repeat. The words below describe that behaviour for every term, not just the first few.

**Analogy:** a sequence is a step of a staircase. Increasing means every step goes up or stays level; decreasing means every step goes down or stays level; periodic means after a fixed number of steps you are back at the same height.

### 1. Increasing and decreasing sequences

For every whole number $n$:

- **Increasing**: $u_{n+1} \ge u_n$ for all $n$. (Strictly increasing if $u_{n+1} > u_n$.)
- **Decreasing**: $u_{n+1} \le u_n$ for all $n$. (Strictly decreasing if $u_{n+1} < u_n$.)
- A sequence that is increasing or decreasing is **monotonic**.
- A sequence is **non-monotonic** if it goes up and then down (or down then up).

"Periodic" is not the same as monotonic; a periodic sequence is not increasing (unless it is constant).

### 2. How to prove a sequence is increasing or decreasing

Let $D_n = u_{n+1} - u_n$. This is the difference between neighbouring terms.

1. Write $u_{n+1}$ and $u_n$ using the given formula.
2. Simplify $D_n$ algebraically.
3. Show $D_n \ge 0$ for every allowed $n$ to prove increasing, or $D_n \le 0$ to prove decreasing.
4. For a linear sequence $u_n = a + (n-1)d$, $D_n = d$, so the sign of $d$ settles the question at once.
5. For a fraction, put over a common denominator and check the sign of the numerator for all $n \ge 1$.

Useful facts: $n^2 \ge 0$, and for positive integers $n$, $n + 1 > n$.

### 3. Periodic sequences

A sequence is **periodic** with **period** $k$ if $u_{n+k} = u_n$ for all $n$. The smallest such $k$ is the **fundamental period** (often just "the period"). A sequence that repeats has order/period equal to the number of terms in one repeating block.

1. Work out terms from the rule, one at a time.
2. Stop when the pattern of values (or the value of $u_n$) returns to its starting value.
3. Count how many steps were needed to return: that is the period.
4. Write the next terms to show the repeat, e.g. "$2, -1, \tfrac12, 2, \dots$ has period 3".

Example: the sequence $3, 7, 3, 7, 3, 7, \dots$ is periodic with period 2.

An **alternating** sequence swaps sign, e.g. $1, -2, 4, -8, \dots$; it is not periodic unless the sizes also repeat.

### 4. A periodic sequence from a recurrence

Some recurrence relations produce cycles. Work through the algebra carefully:

Example: $u_1 = 2$, $u_{n+1} = \dfrac{1}{1 - u_n}$.

1. $u_2 = \dfrac{1}{1 - 2} = -1$.
2. $u_3 = \dfrac{1}{1 - (-1)} = \dfrac{1}{2}$.
3. $u_4 = \dfrac{1}{1 - \tfrac12} = 2$, which is $u_1$.
4. Since the recurrence depends only on the previous term, the cycle repeats: $2, -1, \tfrac12, 2, \dots$ has period 3.

## Key terms

| Term | Meaning |
| --- | --- |
| Increasing | $u_{n+1} \ge u_n$ for every $n$ |
| Strictly increasing | $u_{n+1} > u_n$ for every $n$ |
| Decreasing | $u_{n+1} \le u_n$ for every $n$ |
| Strictly decreasing | $u_{n+1} < u_n$ for every $n$ |
| Monotonic | Increasing or decreasing (never changes direction) |
| Periodic sequence | A sequence where $u_{n+k} = u_n$ for all $n$ for some fixed $k$ |
| Period | The number $k$ of terms in the repeating block |
| Alternating sequence | Signs alternate between positive and negative |
| Recurrence relation | Rule giving each term from the previous one |
| Constant sequence | Every term is the same, e.g. $u_n = 5$ |

## Worked examples

### Example 1: proving a linear sequence is increasing (2 marks)

Show that $u_n = 4n - 9$ is increasing.

1. $u_{n+1} - u_n = (4(n+1) - 9) - (4n - 9) = 4n - 5 - 4n + 9 = 4$. (M1)
2. Since $4 > 0$ for every $n$, $u_{n+1} > u_n$ and the sequence is strictly increasing. (A1)

### Example 2: a fractional sequence (3 marks)

Show that $u_n = \dfrac{2n + 3}{n + 1}$ is decreasing for $n \ge 1$.

1. $D_n = \dfrac{2(n+1) + 3}{(n+1) + 1} - \dfrac{2n+3}{n+1} = \dfrac{2n+5}{n+2} - \dfrac{2n+3}{n+1}$. (M1)
2. Common denominator $(n+1)(n+2)$: numerator $= (2n+5)(n+1) - (2n+3)(n+2)$.
3. Expand: $(2n^2 + 7n + 5) - (2n^2 + 7n + 6) = -1$. So $D_n = \dfrac{-1}{(n+1)(n+2)}$. (M1)
4. For $n \ge 1$, $(n+1)(n+2) > 0$, so $D_n < 0$ and the sequence is strictly decreasing. (A1)

### Example 3: a recurrence that repeats (3 marks)

The sequence is defined by $u_1 = 2$, $u_{n+1} = \dfrac{1}{1 - u_n}$. Find the period of the sequence.

1. $u_2 = -1$, $u_3 = \tfrac12$, $u_4 = 2 = u_1$. (M1 M1)
2. Since each term depends only on the previous term, the cycle $2, -1, \tfrac12$ repeats for ever. (1 mark)
3. The period is 3. (A1)

## Exam technique and mark-scheme wording

- "Show that the sequence is increasing" needs algebra for the general term, not just a list of the first few terms. Listing terms alone may earn no marks.
- Use the difference $u_{n+1} - u_n$ (or the ratio if asked, for positive terms). State the sign of the simplified expression and say "for all $n$".
- "State the period" only needs the number; "give a reason" needs the returning value, e.g. "$u_4 = u_1$ so the cycle repeats".
- For "give an example of a decreasing sequence", any correct example with a clear formula is accepted, e.g. $u_n = 10 - n$ for $n \ge 1$.
- Explain answers in words: "the numerator is always positive and the denominator is positive, so $D_n > 0$".

## Common examiner mistakes

1. Testing only the first three terms and calling a sequence increasing. Correct: prove it for all $n$ with algebra.
2. Confusing "increasing" with "positive": a sequence can be negative and increasing, e.g. $-10, -8, -6, \dots$
3. Saying a constant sequence is neither increasing nor decreasing. Correct: it is both non-decreasing and non-increasing, because $\ge$ and $\le$ both hold.
4. Giving the repeating block as the period. Correct: the period is the number of terms in the block.
5. Thinking an alternating sequence is periodic. Correct: it is periodic only if the size pattern also repeats.
6. Missing a sign in a fractional difference. Correct: keep brackets around each numerator and expand carefully.
7. Stopping before the recurrence returns to its starting value. Correct: continue until $u_{n+k} = u_n$.

## Self-check quiz

1. State whether $u_n = 7 - 3n$ is increasing or decreasing.
2. Show that $u_n = n^2 + n$ is increasing for $n \ge 1$.
3. Find the period of $4, 9, 4, 9, 4, 9, \dots$
4. The sequence has $u_1 = 3$, $u_{n+1} = 6 - u_n$. Find $u_2, u_3, u_4$ and state the period.
5. Is the sequence $u_n = \dfrac{n}{n+2}$ increasing or decreasing? Justify your answer.
6. Give an example of a periodic sequence with period 4.
7. A sequence has $u_n = (-1)^n n$. Is it periodic? Explain.

```youtube
id: rMo4xnjJ-Eo
title: Increasing and decreasing sequences - Proof | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. Difference is $-3 < 0$, so the sequence is decreasing (strictly). (1 mark)
2. $u_{n+1} - u_n = (n+1)^2 + (n+1) - n^2 - n = 2n + 2 > 0$ for $n \ge 1$, so it is increasing. (2 marks)
3. The block has 2 terms, so the period is 2. (1 mark)
4. $u_2 = 3$, $u_3 = 3$, $u_4 = 3$: a constant sequence, period 1. (2 marks)
5. $u_{n+1} - u_n = \dfrac{n+1}{n+3} - \dfrac{n}{n+2} = \dfrac{(n+1)(n+2) - n(n+3)}{(n+3)(n+2)} = \dfrac{2}{(n+3)(n+2)} > 0$, so the sequence is increasing. (3 marks)
6. Any four-term repeating block, e.g. $1, 5, 2, 8, 1, 5, 2, 8, \dots$ (1 mark)
7. Not periodic: the magnitude grows, so no block ever repeats. The signs alternate, but periodicity needs $u_{n+k} = u_n$ for all $n$. (2 marks)
