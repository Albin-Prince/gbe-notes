**Specification:** OCR A Level Mathematics A H240 — 1.04h Arithmetic sequences and series (Sequences and series).

## What you need to know

An **arithmetic sequence** (or arithmetic progression, AP) is a sequence where you add the same number each time. That fixed number is the **common difference** $d$.

Example: $5, 8, 11, 14, \dots$ has $d = 3$; $20, 17, 14, 11, \dots$ has $d = -3$.

**Analogy:** an AP is a savings plan where you put the same amount into the pot each week. The pot grows by a fixed step every week, not by a fixed percentage.

Write the sequence with **first term** $a = u_1$ and common difference $d$:

$$a, \quad a + d, \quad a + 2d, \quad a + 3d, \quad \dots$$

### 1. The nth term

The $n$th term adds $d$ exactly $n - 1$ times (not $n$ times, because the first term has no $d$ added yet):

$$u_n = a + (n - 1)d$$

Rearranged: $d = \dfrac{u_n - a}{n - 1}$. The number of terms from $a$ to a last term $l$ is

$$n = \frac{l - a}{d} + 1.$$

### 2. Finding $a$ and $d$ from two terms

Two terms give two equations in $a$ and $d$. Subtract them to eliminate $a$:

1. Write $u_p = a + (p-1)d$ and $u_q = a + (q-1)d$.
2. Subtract: $u_q - u_p = (q - p)d$.
3. Solve for $d$, then substitute back for $a$.

Example: $u_5 = 17$ and $u_9 = 29$ give $4d = 12$, so $d = 3$ and $a = 17 - 4(3) = 5$.

### 3. The sum of the first $n$ terms

Let $S_n = u_1 + u_2 + \dots + u_n$. Write the sum forwards and backwards and add:

$$S_n = a + (a + d) + \cdots + \bigl(a + (n-1)d\bigr)$$

$$S_n = \bigl(a + (n-1)d\bigr) + \cdots + (a + d) + a$$

Each of the $n$ columns adds to $2a + (n-1)d = a + l$, so:

$$2S_n = n(a + l)$$

$$S_n = \frac{n}{2}(a + l) = \frac{n}{2}\bigl(2a + (n - 1)d\bigr)$$

where $l = u_n = a + (n-1)d$ is the last term. Use $S_n = \frac n2(a+l)$ when you know the first and last terms; use $S_n = \frac n2(2a + (n-1)d)$ when you know $a$ and $d$.

### 4. Solving "how many terms" problems

When $n$ appears in a quadratic, set up $S_n$ or $u_n$ as an inequality or equation:

1. Write the expression in $n$, clear fractions.
2. Form a quadratic $an^2 + bn + c = 0$ (or $> 0$).
3. Solve by factorising or the quadratic formula.
4. Reject negative or non-integer roots; for "at least" or "exceeds", check the nearest integers.

## Key terms

| Term | Meaning |
| --- | --- |
| Arithmetic sequence (AP) | Sequence with a constant common difference |
| Common difference $d$ | The amount added to each term to get the next |
| First term $a$ | The starting term $u_1$ |
| nth term $u_n$ | $a + (n-1)d$, the term in position $n$ |
| Last term $l$ | The final term in a finite sum, $l = a + (n-1)d$ |
| Arithmetic series | The sum of the terms of an AP |
| Sum $S_n$ | Sum of the first $n$ terms: $\frac n2(a+l) = \frac n2(2a+(n-1)d)$ |
| Number of terms $n$ | $\frac{l-a}{d} + 1$ for a list from $a$ to $l$ |
| Simultaneous equations | Two term equations solved together for $a$ and $d$ |
| Linear growth | Amount increases by the same absolute amount each step |

## Worked examples

### Example 1: nth term and sum (3 marks)

An arithmetic sequence has $u_5 = 17$ and $u_9 = 29$. Find $a$, $d$ and the sum of the first 20 terms.

1. $u_9 - u_5 = 4d = 12$, so $d = 3$. (M1)
2. $a = 17 - 4(3) = 5$. (M1)
3. $S_{20} = \frac{20}{2}\bigl(2(5) + 19(3)\bigr) = 10(10 + 57) = 670$. (A1)

### Example 2: sum from a list (2 marks)

Find the sum of $3 + 8 + 13 + \dots + 148$.

1. $a = 3$, $d = 5$, $l = 148$, so $n = \frac{148-3}{5} + 1 = 30$. (M1)
2. $S_{30} = \frac{30}{2}(3 + 148) = 15 \times 151 = 2265$. (A1)

### Example 3: how many terms are needed? (4 marks)

The series $5 + 8 + 11 + \dots$ has $a = 5$, $d = 3$. Find the least number of terms needed for the sum to exceed $300$.

1. $S_n = \frac n2\bigl(10 + 3(n-1)\bigr) = \frac n2(3n + 7)$. (M1)
2. Solve $\frac n2(3n+7) = 300$: $3n^2 + 7n - 600 = 0$. (M1)
3. $n = \dfrac{-7 + \sqrt{49 + 7200}}{6} = \dfrac{-7 + 85.14}{6} \approx 13.02$. (M1)
4. Check integers: $S_{13} = \frac{13}{2}(46) = 299$, $S_{14} = \frac{14}{2}(49) = 343$. So the least number is $14$ terms. (A1)

### Example 4: finding a term (2 marks)

The $n$th term of an AP is $u_n = 3n + 2$. Find the sum of the first 10 terms.

1. $a = u_1 = 5$, $d = 3$, so $S_{10} = \frac{10}{2}\bigl(2(5) + 9(3)\bigr) = 5(10 + 27)$. (M1)
2. $S_{10} = 5 \times 37 = 185$. (A1)

## Exam technique and mark-scheme wording

- Always state $a$ and $d$ before substituting. Writing "$a = 5$, $d = 3$" makes the method mark secure.
- Use the right sum formula: $\frac n2(a+l)$ needs the last term, $\frac n2(2a+(n-1)d)$ needs $d$.
- "Show that" questions with a given $S_n$ can be checked by substituting $n = 1$: $S_1$ must equal $a$.
- In "how many terms" questions, solve the equation and then test the two integers either side of the root; the context decides which to accept.
- For "greatest number of terms with sum less than $k$", the answer is the integer just below the root, so check it.
- If the question says "another" or "hence", use your previous $a$ and $d$ and check they satisfy any extra condition.

## Common examiner mistakes

1. Using $n$ instead of $n - 1$ in the nth term: $u_n = a + nd$ is wrong. Correct: $u_n = a + (n-1)d$.
2. Forgetting to halve in the sum formula. Correct: $S_n = \frac n2(a+l)$.
3. Using $u_n$ when the question asks for $S_n$, or the reverse. Correct: read whether it says "term" or "sum".
4. Getting the number of terms wrong: for $3, 8, \dots, 148$ it is $30$, not $29$ or $148/5$.
5. Accepting a fractional number of terms. Correct: $n$ must be a positive integer.
6. Finding $a$ using the wrong term, e.g. $a = u_5 - 5d$. Correct: $a = u_5 - 4d$.
7. Sign errors when $d$ is negative. Correct: keep brackets, e.g. $u_9 = a + 8(-3)$.

## Self-check quiz

1. For the AP $6, 10, 14, \dots$ write down $a$, $d$ and $u_{15}$.
2. Find the sum of the first 12 terms of $7 + 11 + 15 + \dots$
3. An AP has $u_3 = 13$ and $u_7 = 25$. Find $a$, $d$ and $u_{20}$.
4. Find the sum of $2 + 9 + 16 + \dots + 100$.
5. How many terms of $4 + 9 + 14 + \dots$ are needed for the sum to exceed $300$?
6. The sum of the first $n$ terms of an AP is $S_n = \frac{n}{2}(5n + 1)$. Find $a$ and $d$.
7. The $n$th term of two APs are $2n + 5$ and $4n - 1$. Show that their 3rd terms are equal.

```youtube
id: 7zDVw3DHXOA
title: A-Level Maths: D4-06 Arithmetic Sequences: Introducing Arithmetic Series
channel: TLMaths
```

## Self-check answers

1. $a = 6$, $d = 4$, $u_{15} = 6 + 14(4) = 62$. (2 marks)
2. $S_{12} = 6(2(7) + 11(4)) = 6(14 + 44) = 348$. (2 marks)
3. $4d = 12$, so $d = 3$; $a = 13 - 2(3) = 7$; $u_{20} = 7 + 19(3) = 64$. (3 marks)
4. $a = 2$, $d = 7$, $l = 100$: $n = \frac{100-2}{7} + 1 = 15$; $S_{15} = \frac{15}{2}(102) = 765$. (3 marks)
5. $S_n = \frac n2\bigl(2(4) + (n-1)5\bigr) = \frac n2(5n + 3)$. Solve $\frac n2(5n + 3) = 300$: $5n^2 + 3n - 600 = 0$, so $n = \dfrac{-3 + \sqrt{9 + 12000}}{10} \approx 10.66$. Check: $S_{10} = 5(53) = 265$ and $S_{11} = \frac{11}{2}(58) = 319$. So $11$ terms are needed. (3 marks)
6. $S_1 = a = \frac12(6) = 3$; $S_2 = a + (a+d) = \frac22(11) = 11$, so $d = 11 - 6 = 5$. (3 marks)
7. 3rd term of first: $2(3) + 5 = 11$; 3rd term of second: $4(3) - 1 = 11$; equal. (2 marks)
