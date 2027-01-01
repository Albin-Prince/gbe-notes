**Specification:** OCR A Level Mathematics A H240 — 1.04g Sigma notation (Sequences and series).

## What you need to know

**Sigma notation** is a shortcut for writing a sum of many terms. The capital Greek letter $\Sigma$ (sigma) means "add up". A sum written with sigma is a **series**, because it adds the terms of a sequence.

$$\sum_{r=1}^{n} u_r = u_1 + u_2 + u_3 + \dots + u_n$$

Read it as: "sum the terms $u_r$, as $r$ runs from $1$ up to $n$."

**Analogy:** sigma notation is like a recipe that says "repeat until the timer ends". It tells you where to start ($r = 1$), where to stop ($r = n$) and what to do each time (the expression in the sum). The letter $r$ is only a counter.

### 1. The parts of the notation

- **Limits**: the bottom value is the starting value of the index, the top value is the ending value. Both are included.
- **Index (dummy variable)**: the letter that counts, usually $r$, $i$ or $k$. It is a **dummy** because the letter has no meaning outside the sum; $\sum_{r=1}^{4} r$ and $\sum_{k=1}^{4} k$ are the same number.
- **Summand**: the expression being added, e.g. $2r + 1$.

### 2. Writing out and evaluating a sum

1. Substitute the first value of the index into the summand; that is the first term.
2. Increase the index by $1$ each time and substitute again, until the top value.
3. Add the terms. The number of terms is (top $-$ bottom $+ 1$).

Example: $\sum_{r=1}^{4}(2r+1) = 3 + 5 + 7 + 9 = 24$.

### 3. Rules for sums

For any constant $c$ and any finite sums:

- $\sum_{r=1}^{n} c u_r = c\sum_{r=1}^{n} u_r$ (take a constant factor outside),
- $\sum_{r=1}^{n}(u_r + v_r) = \sum_{r=1}^{n} u_r + \sum_{r=1}^{n} v_r$ (split a sum or difference),
- $\sum_{r=1}^{n} c = nc$ (adding the same constant $n$ times).

These rules let you split a complicated summand into standard sums that you know.

### 4. Standard sums you should know

For a positive integer $n$:

$$\sum_{r=1}^{n} 1 = n$$

$$\sum_{r=1}^{n} r = \frac{n(n+1)}{2}$$

$$\sum_{r=1}^{n} r^2 = \frac{n(n+1)(2n+1)}{6}$$

The first is obvious (add $n$ ones). The second is the sum of the first $n$ integers; pairing the first and last terms ($1 + n$, $2 + (n-1)$, and so on) gives $n$ pairs each adding to $n+1$, and halving removes the double count.

### 5. Sums with a different starting index

If the lower limit is not $1$, either write the terms out or subtract:

$$\sum_{r=m}^{n} u_r = \sum_{r=1}^{n} u_r - \sum_{r=1}^{m-1} u_r.$$

Also, the number of terms from $r = m$ to $r = n$ inclusive is $n - m + 1$. Watch this in sums like $\sum_{r=5}^{20} 3$.

## Key terms

| Term | Meaning |
| --- | --- |
| Sigma notation | Compact notation $\sum$ for adding a list of terms |
| Series | The sum of the terms of a sequence |
| Index (counter) | The variable that counts through the sum, e.g. $r$ |
| Dummy variable | Index letter that has no meaning outside the sum |
| Summand | The expression being added at each step |
| Lower limit | Starting value of the index, included in the sum |
| Upper limit | Final value of the index, included in the sum |
| Finite sum | A sum with a last term |
| Constant factor | A multiplier that can be taken outside the $\sum$ sign |
| Standard result | Known formula such as $\sum r = \frac{n(n+1)}{2}$ |

## Worked examples

### Example 1: evaluating a small sum (2 marks)

Evaluate $\sum_{r=1}^{4}(2r+1)$.

1. Terms: $r=1$: $3$; $r=2$: $5$; $r=3$: $7$; $r=4$: $9$. (M1)
2. Sum $= 3 + 5 + 7 + 9 = 24$. (A1)

### Example 2: using the standard results (3 marks)

Evaluate $\sum_{r=1}^{20}(3r - 2)$.

1. Split: $3\sum_{r=1}^{20} r - \sum_{r=1}^{20} 2 = 3\cdot\dfrac{20 \times 21}{2} - 2 \times 20$. (M1)
2. $3 \times 210 - 40$. (M1)
3. $= 630 - 40 = 590$. (A1) Check: this is an arithmetic series with $a = 1$, $d = 3$, $n = 20$, so $S_{20} = 10(2 + 57) = 590$.

### Example 3: a sum in terms of $n$ (3 marks)

Show that $\sum_{r=1}^{n}(r^2 + 2r) = \dfrac{n(n+1)(2n+7)}{6}$.

1. Split: $\sum r^2 + 2\sum r = \dfrac{n(n+1)(2n+1)}{6} + 2\cdot\dfrac{n(n+1)}{2}$. (M1)
2. $= \dfrac{n(n+1)(2n+1)}{6} + \dfrac{6n(n+1)}{6}$. (M1)
3. Factorise: $\dfrac{n(n+1)\bigl((2n+1) + 6\bigr)}{6} = \dfrac{n(n+1)(2n+7)}{6}$. (A1)

### Example 4: counting terms (2 marks)

Evaluate $\sum_{r=5}^{20} 3$.

1. Number of terms $= 20 - 5 + 1 = 16$. (M1)
2. Sum $= 16 \times 3 = 48$. (A1)

## Exam technique and mark-scheme wording

- "Write in sigma notation" needs the index, the limits and the summand; any dummy letter is allowed, but the limits must match the terms.
- For "evaluate", writing out a few terms is fine for small sums; for large sums use the standard results and show the substitution.
- "Show that" with an $n$ answer: factorise fully and keep the denominator. The examiner checks the final form matches.
- When the summand has two parts, split the sum first; this earns the method mark even if arithmetic slips later.
- If the lower limit is not $1$, show how you count the terms. A common method mark is for $n - m + 1$.
- Keep brackets around a summand with more than one term: $\sum (3r - 2)$, not $\sum 3r - 2$.

## Common examiner mistakes

1. Adding an extra term or missing the last term. Correct: both limits are included; count as top $-$ bottom $+ 1$.
2. Writing $\sum_{r=1}^{n} 2r$ as $2 + \sum r$. Correct: the $2$ multiplies every term, so $2\sum r$.
3. Using the formula for $\sum r$ when the summand is $r^2$ (or the reverse). Correct: match the power to the formula.
4. Confusing the index letter with a fixed number. Correct: $r$ is a dummy counter; the answer does not contain $r$.
5. Forgetting the constant sum rule: $\sum_{r=1}^{n} c = nc$, not $c$.
6. Getting the number of terms wrong when the index starts at $0$ or another value. Correct: count = top $-$ bottom $+ 1$.
7. Leaving a sum unsimplified when asked for a value. Correct: give the numerical total.

## Self-check quiz

1. Evaluate $\sum_{r=1}^{5}(3r - 1)$.
2. Write $2 + 4 + 6 + 8 + 10$ in sigma notation.
3. Evaluate $\sum_{r=1}^{10} r^2$.
4. Evaluate $\sum_{r=1}^{n} (4r + 1)$ in terms of $n$.
5. How many terms are in $\sum_{r=3}^{15} 7$? What is the sum?
6. Evaluate $\sum_{r=1}^{6}(r^2 + r)$.
7. Given $\sum_{r=1}^{n} r = 210$, find $n$.

```youtube
id: wkdMcYfknw8
title: A-Level Maths: D3-01 Sigma Notation: Introducing Sigma Notation
channel: TLMaths
```

## Self-check answers

1. Terms $2, 5, 8, 11, 14$; sum $= 40$. (2 marks)
2. $\sum_{r=1}^{5} 2r$ (or $\sum_{r=0}^{4}(2r+2)$). (1 mark)
3. $\dfrac{10 \times 11 \times 21}{6} = 385$. (2 marks)
4. $4\cdot\dfrac{n(n+1)}{2} + n = 2n(n+1) + n = 2n^2 + 3n = n(2n+3)$. (3 marks)
5. $15 - 3 + 1 = 13$ terms; sum $= 13 \times 7 = 91$. (2 marks)
6. $\sum r^2 = \dfrac{6 \times 7 \times 13}{6} = 91$; $\sum r = 21$; total $= 112$. (2 marks)
7. $\dfrac{n(n+1)}{2} = 210$, so $n(n+1) = 420 = 20 \times 21$, giving $n = 20$. (2 marks)
