**Specification:** OCR A Level Mathematics A H240 — 1.04i Geometric sequences and series (Sequences and series).

## What you need to know

A **geometric sequence** (or geometric progression, GP) is a sequence where you multiply by the same number each time. That fixed multiplier is the **common ratio** $r$.

Examples: $3, 6, 12, 24, \dots$ has $r = 2$; $80, 20, 5, 1.25, \dots$ has $r = \tfrac14$; $2, -6, 18, -54, \dots$ has $r = -3$.

**Analogy:** a GP is like money in a savings account with compound interest. Each year the account is multiplied by the same growth factor, so the increase gets bigger as the balance grows.

Write the sequence with **first term** $a$ and common ratio $r$:

$$a, \quad ar, \quad ar^2, \quad ar^3, \quad \dots$$

### 1. The nth term

Each step multiplies by $r$, and you step $n - 1$ times from the first term:

$$u_n = a r^{\,n-1}$$

Rearranged: $r^{\,n-1} = \dfrac{u_n}{a}$. Check whether $r$ can be negative: if terms alternate in sign, $r < 0$.

### 2. Finding $a$ and $r$ from two terms

1. Write $u_p = a r^{p-1}$ and $u_q = a r^{q-1}$.
2. Divide the larger-index equation by the smaller: $\dfrac{u_q}{u_p} = r^{\,q-p}$.
3. Take the root to find $r$. If $q - p$ is even, $r$ could be positive or negative; the signs of the terms decide which.
4. Substitute back to find $a$.

Example: $u_2 = 6$ and $u_5 = 48$ give $r^3 = 8$, so $r = 2$ and $a = 6/2 = 3$.

### 3. Sum of the first $n$ terms

Write $S_n$ and multiply by $r$:

$$S_n = a + ar + ar^2 + \cdots + ar^{n-1}$$

$$rS_n = ar + ar^2 + \cdots + ar^{n-1} + ar^{n}$$

Subtract: $S_n(1 - r) = a - ar^n$, so for $r \ne 1$:

$$S_n = \frac{a(1 - r^{\,n})}{1 - r} = \frac{a(r^{\,n} - 1)}{r - 1}$$

The two forms are identical; use the first when $r < 1$ and the second when $r > 1$ (both numerators are then positive).

If $r = 1$ the sequence is constant ($a, a, a, \dots$) and $S_n = na$.

### 4. Solving for the number of terms $n$

When $n$ is the unknown, the equation has $r^{\,n}$ in it, so use logarithms:

1. Rearrange to make $r^{\,n}$ the subject.
2. Take $\ln$ of both sides and use $\ln(r^{\,n}) = n\ln r$.
3. Divide by $\ln r$ (valid because $r > 0$).
4. Round carefully: for "needed for the sum to exceed", take the next whole number and check it.

## Key terms

| Term | Meaning |
| --- | --- |
| Geometric sequence (GP) | Sequence with a constant common ratio |
| Common ratio $r$ | The multiplier from one term to the next, $r = u_{n+1}/u_n$ |
| First term $a$ | The starting term $u_1$ |
| nth term $u_n$ | $a r^{n-1}$ |
| Geometric series | The sum of the terms of a GP |
| Sum $S_n$ | $\frac{a(1-r^n)}{1-r} = \frac{a(r^n-1)}{r-1}$ for $r \ne 1$ |
| Divergence | The sum grows without limit, e.g. when $r > 1$ |
| Alternating GP | GP with negative $r$; terms change sign |
| Exponential growth | Increase by a constant factor each step |
| Exponential decay | Decrease by a constant factor each step ($0 < r < 1$) |

## Worked examples

### Example 1: nth term and sum (3 marks)

A GP has first term 3 and common ratio 2. Find $u_8$ and $S_{10}$.

1. $u_8 = 3 \times 2^7 = 3 \times 128 = 384$. (M1 A1)
2. $S_{10} = \dfrac{3(2^{10} - 1)}{2 - 1} = 3(1024 - 1) = 3069$. (M1 A1)

### Example 2: finding $r$ and $a$ (3 marks)

In a GP, $u_2 = 6$ and $u_5 = 48$. Find $a$ and $r$, and the sum of the first 6 terms.

1. $\dfrac{u_5}{u_2} = r^3 = \dfrac{48}{6} = 8$, so $r = 2$. (M1)
2. $a = u_2/r = 6/2 = 3$. (M1)
3. $S_6 = \dfrac{3(2^6 - 1)}{2 - 1} = 3(64 - 1) = 189$. (A1)

### Example 3: how many terms are needed? (4 marks)

The series $5 + 15 + 45 + \dots$ has $a = 5$, $r = 3$. Find the least number of terms needed for the sum to exceed $5000$.

1. $S_n = \dfrac{5(3^n - 1)}{3 - 1} = \dfrac{5(3^n - 1)}{2}$. (M1)
2. $\dfrac{5(3^n - 1)}{2} > 5000 \Rightarrow 3^n - 1 > 2000 \Rightarrow 3^n > 2001$. (M1)
3. $n\ln 3 > \ln 2001$, so $n > \dfrac{\ln 2001}{\ln 3} \approx 6.91$. (M1)
4. $n$ must be a whole number, so $n = 7$. Check: $S_6 = \frac{5(729-1)}{2} = 1820$, $S_7 = \frac{5(2187-1)}{2} = 5465$. So 7 terms. (A1)

### Example 4: a GP with negative ratio (2 marks)

Find the 6th term of the GP $2, -6, 18, \dots$

1. $r = \dfrac{-6}{2} = -3$ and $a = 2$. (M1)
2. $u_6 = 2(-3)^5 = 2(-243) = -486$. (A1)

## Exam technique and mark-scheme wording

- Write down $a$ and $r$ explicitly before using the sum formula. A common method mark is for identifying $r$ correctly, including its sign.
- Use $r = \frac{u_{n+1}}{u_n}$ and check with a second pair of terms; if the ratios are not equal, it is not a GP.
- When solving for $n$, show the logarithm step. Do not accept a rounded-down integer without checking the inequality in the original sum.
- If a question says "the sum to infinity", check $|r| < 1$ first (see note 1.04j).
- Use brackets when $r$ is negative: $ar^{n-1}$, not $ar^{n-1}$ with a sign lost.
- For a "show that" sum, substitute $n = 1$ and $n = 2$ as a quick check: $S_1 = a$ and $S_2 = a(1 + r)$.

## Common examiner mistakes

1. Using the arithmetic nth term $a + (n-1)d$ for a GP. Correct: $u_n = a r^{n-1}$.
2. Missing a negative common ratio. Correct: if signs alternate, $r < 0$.
3. Mixing up the two sum forms and getting a negative sum from sign slips. Correct: $S_n = \frac{a(1-r^n)}{1-r}$; both forms give the same value.
4. Taking a positive root when $r$ must be negative. Correct: use the signs of the terms to choose the root.
5. Rounding $n$ down when the sum must exceed a value. Correct: take the next integer and check.
6. Forgetting that $S_n = na$ when $r = 1$ (the formula has $1 - r = 0$ on the bottom).
7. Treating a percentage increase as an AP. Correct: a repeated percentage change is a GP with $r = 1 + \text{rate}$.

## Self-check quiz

1. For the GP $4, 12, 36, \dots$ write down $r$, $u_6$ and $S_5$.
2. A GP has $a = 2$, $r = -3$. Find $u_4$ and $S_4$.
3. In a GP $u_3 = 12$ and $u_6 = 96$. Find $r$, $a$ and $u_{10}$.
4. Find the sum of the first 8 terms of $1 + \tfrac12 + \tfrac14 + \dots$
5. How many terms of $3 + 6 + 12 + \dots$ are needed for the sum to exceed $700$?
6. The 3rd term of a GP is 20 and the 5th is 80. Find the possible values of $r$.
7. A GP has $a = 5$, $r = \tfrac23$. Show that $S_3 = \tfrac{95}{9}$.

```youtube
id: iNEE2ghW19A
title: Geometric Sequences
channel: Maths Genie
```

## Self-check answers

1. $r = 3$; $u_6 = 4(3^5) = 972$; $S_5 = \frac{4(3^5-1)}{3-1} = 2(242) = 484$. (3 marks)
2. $u_4 = 2(-3)^3 = -54$; $S_4 = \frac{2(1 - (-3)^4)}{1 - (-3)} = \frac{2(1-81)}{4} = -40$. (3 marks)
3. $r^3 = \frac{96}{12} = 8 \Rightarrow r = 2$; $a = \frac{12}{4} = 3$; $u_{10} = 3(2^9) = 1536$. (3 marks)
4. $S_8 = \frac{1(1 - (\frac12)^8)}{1 - \frac12} = 2\left(1 - \frac{1}{256}\right) = \frac{255}{128}$. (2 marks)
5. $S_n = \frac{3(2^n-1)}{1} = 3(2^n - 1) > 700 \Rightarrow 2^n > 234.33 \Rightarrow n > 7.87$, so $n = 8$. Check: $S_7 = 381$, $S_8 = 765$. (4 marks)
6. $r^2 = \frac{80}{20} = 4$, so $r = 2$ or $r = -2$; both fit $u_3 = 20$. (2 marks)
7. $S_3 = \frac{5\left(1 - (\frac23)^3\right)}{1 - \frac23} = \frac{5 \cdot \frac{19}{27}}{\frac13} = \frac{5 \cdot 19}{9} = \frac{95}{9}$. (2 marks)
