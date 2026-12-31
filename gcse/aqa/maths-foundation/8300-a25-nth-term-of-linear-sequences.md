**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** A25 nth term of linear sequences · **Tier:** Foundation

## What you need to know

A **linear sequence** goes up or down by the same amount each time. It is also called an **arithmetic sequence**. Because the pattern is the same at every step, we can write a formula for the **$n$th term**: the value of the term in position $n$.

For a linear sequence the formula always has the form

$$T_n = dn + c$$

where $d$ is the **common difference** and $c$ is a constant number.

### Method: finding the nth term

**Example.** Find the $n$th term of $7, 11, 15, 19, \ldots$

1. Find the common difference: $11 - 7 = 4$, $15 - 11 = 4$, so the sequence goes up by $4$ each time.
2. The formula starts "$4n$". Write out $4n$: for $n = 1, 2, 3, 4$ this gives $4, 8, 12, 16$.
3. Compare $4n$ with the sequence:
   - sequence: $7, 11, 15, 19$
   - $4n$: $4, 8, 12, 16$
   - difference: $+3$ each time.
4. So $T_n = 4n + 3$.

Check: $n = 1$: $4(1) + 3 = 7$ ✓; $n = 3$: $4(3) + 3 = 15$ ✓.

### Decreasing sequences

If the sequence goes down, the common difference is negative. For $20, 17, 14, 11, \ldots$ the common difference is $-3$, so the formula starts with $-3n$.

Write out $-3n$: for $n = 1, 2, 3, 4$ this gives $-3, -6, -9, -12$.
To get from $-3$ to $20$, add $23$. So $T_n = -3n + 23$, which can also be written $23 - 3n$.

Check: $n = 2$: $23 - 3(2) = 17$ ✓.

### Using the nth term to find a term

Substitute the position number for $n$. For $T_n = 5n - 2$:

- 10th term: $5(10) - 2 = 48$;
- 100th term: $5(100) - 2 = 498$.

### Finding the term number from a value

To find which position a number is in, solve $T_n = \text{value}$.

For $T_n = 4n + 3$, is $51$ in the sequence? Solve $4n + 3 = 51$, so $4n = 48$ and $n = 12$. Yes, $51$ is the 12th term.

If the solution for $n$ is not a positive whole number, the number is not in the sequence.

### Finding the common difference from the formula

If you are given the formula $T_n = 6n - 5$, the common difference is the coefficient of $n$, which is $6$. The first term is found by substituting $n = 1$: $6(1) - 5 = 1$.

### Sequences with a zero or negative first term

The method is the same. For $T_n = 3n - 7$, the terms are:

- $n = 1$: $-4$
- $n = 2$: $-1$
- $n = 3$: $2$
- $n = 4$: $5$

So the sequence is $-4, -1, 2, 5, \ldots$ with common difference $3$.

### Higher tier note

Finding the $n$th term of a quadratic sequence is **Higher tier only**. At Foundation tier you only need the $n$th term of linear sequences.

## Key terms

| Term | Meaning |
| --- | --- |
| Linear sequence | A sequence with a constant common difference |
| Arithmetic sequence | Another name for a linear sequence |
| $n$th term | The formula that gives the term in position $n$ |
| Common difference | The amount added each time (can be negative) |
| Term | One number in the sequence |
| Position | Which place a term has in the sequence, e.g. $n = 3$ is third |
| Formula | An expression in $n$, e.g. $4n + 3$ |
| Coefficient | The number in front of $n$, e.g. $4$ in $4n + 3$ |
| Substitute | Put a number in place of $n$ |
| Check | Substitute back to test the formula works |

## Worked examples

**Worked example 1 (2 marks).** Find the $n$th term of the sequence $5, 9, 13, 17, \ldots$

The common difference is $4$, so try $4n$: $4, 8, 12, 16$ ($M1$).
Comparing with $5, 9, 13, 17$ gives $+1$ each time, so $T_n = 4n + 1$ ($A1$).

**Worked example 2 (2 marks).** Find the $n$th term of $30, 26, 22, 18, \ldots$

The common difference is $-4$, so the formula begins $-4n$ ($M1$).
$-4n$ gives $-4, -8, -12, -16$. To get $30$, add $34$. So $T_n = -4n + 34$ or $34 - 4n$ ($A1$).

**Worked example 3 (2 marks).** The $n$th term of a sequence is $T_n = 6n - 3$. Find the 20th term.

Substitute $n = 20$: $6(20) - 3 = 120 - 3 = 117$ ($M1$; $A1$).

**Worked example 4 (3 marks).** The $n$th term of a sequence is $T_n = 7n + 2$. Is $58$ a term of the sequence?

Solve $7n + 2 = 58$ ($M1$): $7n = 56$ ($M1$), so $n = 8$.
Since $8$ is a positive whole number, $58$ is the 8th term ($A1$).

**Worked example 5 (3 marks).** A sequence has common difference $5$ and first term $12$.

(a) Write down the first three terms. They are $12, 17, 22$ ($M1$).
(b) Find the $n$th term. Formula starts $5n$: $5, 10, 15$ compared with $12, 17, 22$ gives $+7$. So $T_n = 5n + 7$ ($M1$; $A1$).

## Exam technique and mark-scheme wording

- **Always find the common difference first.** This gives the coefficient of $n$ (the "$dn$" part) and earns the method mark.
- **Command words:** "Find the $n$th term" means write an expression in $n$. "Find the 20th term" means substitute $n = 20$ into the formula. "Is ... a term of the sequence?" means solve for $n$ and check it is a positive whole number.
- **Write the formula in the form $dn + c$** and check with $n = 1$ and $n = 2$.
- **Marks:** $M1$ for the common difference or correct $dn$; $M1$ for adjusting the constant; $A1$ for the correct formula. A correct method with an arithmetic slip can still earn the method mark.
- **Do not confuse the common difference with the constant term.** For $4n + 3$ the common difference is $4$, not $3$.
- **Negative common differences:** keep the sign. For $20, 17, 14$, the difference is $-3$, not $3$.

## Common examiner mistakes

- **Using the first term as the constant.** For $7, 11, 15, \ldots$ the formula is $4n + 3$, not $4n + 7$. Correct version: compare $4n$ ($4, 8, 12$) with the sequence ($7, 11, 15$) and add $3$.
- **Forgetting the negative sign.** For $20, 17, 14, 11$, the common difference is $-3$, so the formula is $-3n + 23$ or $23 - 3n$. Correct version: a decreasing sequence has a negative $n$ term.
- **Answering with the term number instead of the term value.** "Find the 10th term" means substitute $n = 10$; the answer is the value of that term, not $10$.
- **Saying a negative number is "not a term" only because it is negative.** Terms can be negative; the position $n$ must be a positive whole number.
- **Not checking the formula.** Always substitute $n = 1$ and $n = 2$ to confirm the first two terms. Correct version: $4(1) + 3 = 7$, $4(2) + 3 = 11$.
- **Mixing up "position" and "value".** In $T_n = 4n + 3$, $n$ is the position, not the term. Correct version: substitute the position into the formula.
- **Dropping brackets with negatives.** For $T_n = -3n + 23$ and $n = 4$, $-3(4) + 23 = -12 + 23 = 11$. Correct version: keep the negative sign with the $3$.

## Self-check quiz

1. Find the $n$th term of $3, 7, 11, 15, \ldots$
2. Find the $n$th term of $10, 16, 22, 28, \ldots$
3. Find the $n$th term of $25, 21, 17, 13, \ldots$
4. The $n$th term is $T_n = 5n - 2$. Find the 12th term.
5. The $n$th term is $T_n = 8n + 1$. Is $65$ a term of the sequence?
6. A sequence has first term $9$ and common difference $4$. Find its $n$th term.
7. The $n$th term is $T_n = 3n - 7$. Write the first four terms.
8. Find the $n$th term of $-2, 3, 8, 13, \ldots$

```youtube
id: 0vOwE2NHAEk
title: nth term of a Linear Sequence - GCSE Maths
channel: 1st Class Maths
```

```youtube
id: qnVVTBAfNu4
title: The nth Term - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. Common difference $4$, compare with $4n$: $4, 8, 12, 16$; subtract $1$. $T_n = 4n - 1$. ($M1$; $A1$)
2. Common difference $6$, $T_n = 6n + 4$. Check $n = 1$: $10$. ✓ ($M1$; $A1$)
3. Common difference $-4$, compare with $-4n$: add $29$. $T_n = -4n + 29$ or $29 - 4n$. ($M1$; $A1$)
4. $5(12) - 2 = 60 - 2 = 58$. ($M1$; $A1$)
5. Solve $8n + 1 = 65$: $8n = 64$, $n = 8$. Yes, $65$ is the 8th term. ($M1$; $M1$; $A1$)
6. Starts $4n$; $4(1) = 4$ and first term is $9$, so add $5$. $T_n = 4n + 5$. ($M1$; $A1$)
7. $-4, -1, 2, 5$. ($M1$ substituting; $A1$)
8. Common difference $5$, compare with $5n$: $5, 10, 15, 20$; subtract $7$. $T_n = 5n - 7$. ($M1$; $A1$)
