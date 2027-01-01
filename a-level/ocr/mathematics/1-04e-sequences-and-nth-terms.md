**Specification:** OCR A Level Mathematics A H240 — 1.04e Sequences and nth terms (Sequences and series).

## What you need to know

A **sequence** is an ordered list of numbers called **terms**, written $u_1, u_2, u_3, \dots$. The letter $u$ is the name of the sequence, and the small number is the **position** (or **index**): $u_n$ is the term in position $n$. The term $u_1$ is the **first term**.

**Analogy:** a sequence is like a row of numbered lockers. The rule for $u_n$ is a label that says what is inside locker number $n$. Locker 10 always holds the same thing, no matter how you walk along the row.

A sequence can be **finite** (it stops) or **infinite** (it carries on for ever). The **nth term** (also called the **general term** or **closed form**) is a formula that gives $u_n$ directly from $n$. Finding it means spotting the rule and writing it in algebra.

### 1. Finding the next terms from the pattern

1. Write the terms with their position numbers underneath.
2. Find the difference between neighbouring terms. If the difference is always the same, the sequence is **linear** (the differences are constant).
3. Add that difference to get each new term, or use the position numbers to predict any term.

Example: for $5, 8, 11, 14, \dots$ the differences are $3, 3, 3$, so the rule is "add 3".

### 2. Finding the nth term of a linear sequence

For a sequence with constant difference $d$:

$$u_n = a + (n-1)d = dn + c$$

where $a = u_1$ is the first term and $c = a - d$.

1. Find the common difference $d$; it is the coefficient of $n$.
2. Subtract $dn$ from each term to find the constant $c$.
3. Write $u_n = dn + c$ and check it with $n = 1$.

Example: $5, 8, 11, 14, \dots$ has $d = 3$. Subtracting $3n$ from the terms gives $2, 2, 2, 2$, so $c = 2$ and $u_n = 3n + 2$.

### 3. Finding the nth term of a quadratic sequence

If the differences are not constant, look at the **second differences** (the differences of the differences). If the second differences are constant, the sequence is **quadratic** and has the form:

$$u_n = an^2 + bn + c$$

where $a$ is half the second difference.

1. Compute the first differences, then the second differences. The second difference is $2a$.
2. Subtract $an^2$ from each term. What is left forms a linear sequence, giving $bn + c$.
3. Write $u_n = an^2 + bn + c$ and check two terms, especially $n = 1$.

Example: for $3, 8, 17, 30, \dots$ the first differences are $5, 9, 13$ and the second difference is $4$. So $2a = 4$, $a = 2$. Subtracting $2n^2$ gives $1, 0, -1, -2$, which has $bn + c = -n + 2$. Hence $u_n = 2n^2 - n + 2$.

### 4. Recurrence relations

A **recurrence relation** defines each term from the one before, together with a starting value. It has the form

$$u_{n+1} = f(u_n), \qquad u_1 \text{ given.}$$

1. Write down $u_1$.
2. Put $n = 1$ into the rule to get $u_2$, then $n = 2$ to get $u_3$, and so on.
3. Never use a term before it has been found. A recurrence is not a formula for $u_n$ in terms of $n$, unless you are asked to find one.

Example: $u_1 = 2$, $u_{n+1} = 3u_n - 1$ gives $u_2 = 3(2) - 1 = 5$, $u_3 = 3(5) - 1 = 14$, $u_4 = 3(14) - 1 = 41$.

### 5. Sequence or series?

A **series** is the sum of the terms of a sequence: $u_1 + u_2 + \dots + u_n$. The symbol $S_n$ means the sum of the first $n$ terms. A term $u_n$ is one number; a sum $S_n$ adds numbers together. Sigma notation for sums is in note 1.04g.

## Key terms

| Term | Meaning |
| --- | --- |
| Sequence | An ordered list of terms, $u_1, u_2, u_3, \dots$ |
| Term | One number in a sequence, written $u_n$ for position $n$ |
| Position (index) | The number $n$ that says which term you are looking at |
| First term | $u_1$, the starting value of the sequence |
| nth term (general term) | A formula giving $u_n$ directly in terms of $n$ |
| Recurrence relation | Rule giving each term from the previous one, with a starting value |
| Linear sequence | Sequence with constant first difference, $u_n = dn + c$ |
| Common difference | The constant difference between neighbouring terms of a linear sequence |
| Quadratic sequence | Sequence whose second differences are constant, $u_n = an^2 + bn + c$ |
| Second difference | Difference between consecutive first differences |
| Series | The sum of the terms of a sequence |
| $S_n$ | The sum of the first $n$ terms |

## Worked examples

### Example 1: nth term of a linear sequence (2 marks)

Find an expression for the $n$th term of $7, 11, 15, 19, \dots$

1. The common difference is $d = 11 - 7 = 4$, so the formula contains $4n$. (M1)
2. Subtracting $4n$ gives $7 - 4 = 3$ for every term, so $u_n = 4n + 3$. (A1) Check: $n = 1$ gives $4 + 3 = 7$.

### Example 2: nth term of a quadratic sequence (3 marks)

The sequence $3, 8, 17, 30, \dots$ has second difference $4$. Find $u_n$.

1. First differences $5, 9, 13$; second difference $4$, so $2a = 4$ and $a = 2$. (M1)
2. $u_n - 2n^2$ gives $1, 0, -1, -2$, a linear sequence with difference $-1$ and nth term $-n + 2$. (M1)
3. Hence $u_n = 2n^2 - n + 2$. (A1)

### Example 3: recurrence relation (3 marks)

A sequence is defined by $u_1 = 3$, $u_{n+1} = 2u_n + 1$. Find $u_4$ and explain whether the sequence increases.

1. $u_2 = 2(3) + 1 = 7$, $u_3 = 2(7) + 1 = 15$, so $u_4 = 2(15) + 1 = 31$. (M1 M1 A1)
2. Each term is bigger than the one before ($3 < 7 < 15 < 31$), so the sequence is increasing. (1 mark)

### Example 4: finding a term number (2 marks)

The $n$th term of a sequence is $u_n = 5n - 3$. Which term equals $47$?

1. Solve $5n - 3 = 47$, so $5n = 50$ and $n = 10$. (M1)
2. So $47$ is the 10th term. (A1)

## Exam technique and mark-scheme wording

- "Write down the next two terms" needs no working, but "find an expression for the $n$th term" needs the difference shown for the method mark.
- For a quadratic sequence, always show the first and second differences in a table; the examiner needs to see where $a$ came from.
- "Show that" questions give the answer, so check your algebra reaches exactly that expression. Substitute $n = 1$ as a check, but a check alone is not a proof.
- For a recurrence, write each substitution: $u_3 = 2(7) + 1$, not just the answer. A wrong earlier term usually costs only the accuracy mark if the method is clear (error carried forward).
- If the question says "hence" or "deduce", use your previous part; do not start again.
- If a term number is asked for, it must be a positive integer. If you get $n = 10.4$, the term is not in the sequence.

## Common examiner mistakes

1. Assuming a sequence is linear when the differences change. Correct: test the second differences for a quadratic.
2. Writing the nth term with $n - 1$ when asked for $u_n$ directly: $u_n = dn + c$, not $a + (n-1)d$ left unsimplified (both are correct forms; the second is fine but simplify when asked to simplify).
3. Checking a quadratic formula with only one term. Correct: check at least two values of $n$.
4. Saying "the next term is $2n$" instead of a number. Correct: a term is a number, e.g. "next term $= 2(5) = 10$".
5. Mixing up $u_n$ (one term) with $S_n$ (the sum of the first $n$ terms).
6. Using the wrong value of $n$ in a recurrence, e.g. writing $u_{n+1} = 2u_n + 1$ as $u_2 = 2u_1 + 1$ but then using $n = 1$ twice.
7. Giving a non-integer term number. Correct: re-check the arithmetic; a term position must be a whole number.
8. Assuming a pattern continues because the first three terms fit. Correct: state the assumption or prove it from the formula.

## Self-check quiz

1. Find the $n$th term of $4, 9, 14, 19, \dots$
2. The $n$th term of a sequence is $u_n = 3n - 5$. Find $u_{12}$.
3. $u_1 = 4$, $u_{n+1} = 3u_n - 2$. Find $u_3$.
4. The sequence $2, 6, 12, 20, \dots$ has first differences $4, 6, 8$. Find $u_n$.

5. Write the first four terms of the sequence defined by $u_{n+1} = \frac{1}{2}u_n$, $u_1 = 16$.
6. Find the $n$th term of $11, 7, 3, -1, \dots$
7. The $n$th term is $u_n = 2n^2 + 3n$. Which term equals $65$?

```youtube
id: Tv9ObyQOGAc
title: Sequences and Finding the Nth Term
channel: Maths Genie
```

## Self-check answers

1. Common difference $5$, so $u_n = 5n + c$; $4 - 5 = -1$, so $u_n = 5n - 1$. (2 marks)
2. $u_{12} = 3(12) - 5 = 36 - 5 = 31$. (1 mark)
3. $u_2 = 3(4) - 2 = 10$, $u_3 = 3(10) - 2 = 28$. (2 marks)
4. Second difference $2$, so $2a = 2$, $a = 1$. Subtracting $n^2$ gives $1, 2, 3, 4$, so $b n + c = n$. Hence $u_n = n^2 + n$. (3 marks)
5. $u_1 = 16$, $u_2 = 8$, $u_3 = 4$, $u_4 = 2$. (1 mark)
6. Common difference $-4$, so $u_n = -4n + c$; $11 - (-4) = 15$, so $u_n = 15 - 4n$. (2 marks)
7. $2n^2 + 3n = 65$, so $2n^2 + 3n - 65 = 0$. The discriminant is $9 + 520 = 529 = 23^2$, giving $n = \frac{-3 + 23}{4} = 5$ (the other root is negative). So $65$ is the 5th term. (3 marks)
