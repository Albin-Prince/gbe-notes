**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** A23 Generate terms of a sequence · **Tier:** Higher

## What you need to know

A **sequence** is an ordered list of numbers or terms that follows a rule. For example, $4, 7, 10, 13, \ldots$ is a sequence with a clear pattern: you add $3$ each time.

Each number in a sequence is called a **term**. The **position** of a term is its place in the list: the first term is position $1$, written $T_1$ or $u_1$, the second is position $2$, and so on. The general position is written $n$, and the rule that gives a term from its position is called the **position-to-term rule** (or the **$n$th term** formula).

There are two ways to describe a sequence:

- **Term-to-term rule:** tells you how to get from one term to the next, for example "start at $4$ and add $3$ each time".
- **Position-to-term rule:** tells you the term directly from its position $n$, for example $T_n = 3n + 1$.

### Generating terms from a term-to-term rule

Example: a sequence starts at $5$ and adds $4$ each time.

$$5,\; 9,\; 13,\; 17,\; 21,\; \ldots$$

Example: a sequence starts at $2$ and multiplies by $3$ each time.

$$2,\; 6,\; 18,\; 54,\; \ldots$$

Always read the rule carefully: "add" means a changing difference, "multiply" means a ratio between terms.

### Generating terms from a position-to-term rule

Substitute $n = 1, 2, 3, \ldots$ into the rule.

Example: $T_n = 3n + 1$.

- $n = 1$: $T_1 = 3(1) + 1 = 4$
- $n = 2$: $T_2 = 3(2) + 1 = 7$
- $n = 3$: $T_3 = 3(3) + 1 = 10$
- $n = 4$: $T_4 = 3(4) + 1 = 13$

So the first four terms are $4, 7, 10, 13$. This builds a sequence by "multiply the position by 3 and add 1".

Example: $T_n = n^2 + 1$ gives $2, 5, 10, 17$.

### Special sequences to know

| Sequence | First terms | Rule | Position-to-term rule |
| --- | --- | --- | --- |
| Square numbers | $1, 4, 9, 16, 25$ | Multiply $n$ by itself | $T_n = n^2$ |
| Cube numbers | $1, 8, 27, 64$ | $n^3$ | $T_n = n^3$ |
| Triangular numbers | $1, 3, 6, 10, 15$ | Add $2, 3, 4, 5, \ldots$ | $T_n = \frac{n(n+1)}{2}$ |
| Fibonacci sequence | $1, 1, 2, 3, 5, 8$ | Add the last two terms | (described by a term-to-term rule) |

### Finding the $n$th term of a linear sequence

A **linear** (or arithmetic) sequence goes up or down by the same amount each time. That amount is the **common difference**.

Example: $4, 7, 10, 13$. The common difference is $+3$, so the $n$th term starts with $3n$. Check $n = 1$: $3(1) = 3$, but the first term is $4$, so add $1$. The rule is **$T_n = 3n + 1$**.

Method:

1. Find the common difference $d$. The $n$th term is $dn + \text{something}$.
2. Work out what to add or subtract to match the first term.
3. Check with the second term.

Example: $11, 8, 5, 2$. The common difference is $-3$, so the rule starts with $-3n$. For $n = 1$, $-3(1) = -3$; to get $11$ we add $14$. So $T_n = -3n + 14$, or $14 - 3n$.

### Finding the $n$th term of a quadratic sequence

In a **quadratic sequence** the differences go up by the same amount each time; the **second differences** are constant.

Example: $3, 8, 15, 24, 35, \ldots$

- First differences: $5, 7, 9, 11$ (not constant)
- Second differences: $2, 2, 2$ (constant)

The constant second difference is $2a$, so $2a = 2$ and $a = 1$. The $n$th term contains $1n^2 = n^2$. Subtract the square numbers:

| $n$ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Term | 3 | 8 | 15 | 24 |
| $n^2$ | 1 | 4 | 9 | 16 |
| Term $-$ $n^2$ | 2 | 4 | 6 | 8 |

The remaining sequence $2, 4, 6, 8$ is linear with common difference $2$, so it is $2n$. The rule is **$T_n = n^2 + 2n$**.

Method:

1. Find the second difference. It equals $2a$, so $a = \frac{\text{second difference}}{2}$.
2. Write $an^2$, then subtract $an^2$ from each term.
3. The remaining sequence is linear. Find its $n$th term and add it to $an^2$.

### Geometric sequences (Higher tier)

A **geometric sequence** multiplies by the same number each time. That number is the **common ratio**.

Example: $3, 6, 12, 24$. Each term is multiplied by $2$, so the common ratio is $2$. The term-to-term rule is "multiply by $2$".

If the common ratio is between $0$ and $1$, the terms get smaller, for example $80, 40, 20, 10$ has ratio $\frac{1}{2}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Sequence | An ordered list of numbers that follows a rule |
| Term | One number in a sequence |
| Position | Where a term sits in the sequence: 1st, 2nd, 3rd, ... |
| Term-to-term rule | A rule that tells you how to get from one term to the next |
| Position-to-term rule | A rule that gives a term directly from its position $n$; also called the $n$th term |
| Common difference | The amount added each time in a linear sequence |
| Linear sequence | A sequence that goes up or down by the same amount each time |
| Quadratic sequence | A sequence whose second differences are constant |
| Second difference | The difference between consecutive first differences |
| Geometric sequence | A sequence where each term is multiplied by the same number |
| Common ratio | The number each term is multiplied by in a geometric sequence |
| Fibonacci sequence | A sequence where each term is the sum of the two before it |

## Worked examples

**Worked example 1 (2 marks).** The term-to-term rule of a sequence is "start at $7$ and add $5$ each time". Write the first four terms.

- $7$ (B1)
- $12, 17, 22$ (M1, then A1 for all three)

**Worked example 2 (2 marks).** A sequence has position-to-term rule $T_n = 4n - 3$. Write the first three terms.

- $n = 1$: $4(1) - 3 = 1$; $n = 2$: $4(2) - 3 = 5$; $n = 3$: $4(3) - 3 = 9$ (M1 for substitution)
- First three terms: $1, 5, 9$ (A1)

**Worked example 3 (2 marks).** Find the $n$th term of the sequence $5, 9, 13, 17, \ldots$

- Common difference is $4$, so the rule is $4n + \ldots$ (M1)
- $4(1) = 4$, so add $1$ to get $5$: **$T_n = 4n + 1$** (A1)

Check: $n = 2$ gives $4(2) + 1 = 9$. ✓

**Worked example 4 (3 marks).** Find the $n$th term of the sequence $2, 7, 14, 23, 34, \ldots$

- First differences: $5, 7, 9, 11$. Second differences: $2, 2, 2$ (M1)
- Second difference $2 = 2a$, so $a = 1$ and the term starts with $n^2$ (M1)
- Subtract $n^2$: $2-1=1$, $7-4=3$, $14-9=5$, $23-16=7$, giving $1, 3, 5, 7$, which is $2n - 1$
- So **$T_n = n^2 + 2n - 1$** (A1)

Check $n = 3$: $9 + 6 - 1 = 14$. ✓

**Worked example 5 (1 mark).** A geometric sequence is $4, 12, 36, 108, \ldots$ Find the common ratio.

- Divide a term by the term before it: $12 \div 4 = 3$ (B1)

The common ratio is $3$.

## Exam technique and mark-scheme wording

- **"Write down the first four terms"** means substitute $n = 1, 2, 3, 4$ and list the values in order.
- **"Find the $n$th term"** must give a formula in terms of $n$, for example $T_n = 4n + 1$. Giving just the next term loses the accuracy mark.
- For a **linear** sequence, find the common difference first. It becomes the coefficient of $n$.
- For a **quadratic** sequence, show the first and second differences. A clear table earns the method marks and avoids errors.
- **Check your rule** by substituting $n = 1$ and $n = 2$ and comparing with the given terms.
- Typical tariffs: **1 to 2 marks** for generating terms, **2 to 3 marks** for finding the $n$th term, and **3 to 4 marks** for a quadratic sequence.
- For a **term-to-term rule** question, state the start value and the operation clearly, for example "start at 7 and add 5".
- For a **geometric** sequence, state the common ratio and whether it is a multiplier (for example "multiply by 3", not "add 3").
- If a question says **"explain how you got your answer"**, write the rule in words and show one check.

## Common examiner mistakes

- **Confusing term-to-term and position-to-term rules.** "Add 4" is a term-to-term rule; $4n + 1$ is a position-to-term rule.
- **Giving the next term instead of the $n$th term.** The answer must be an expression in $n$, not a number.
- **Using the wrong coefficient for $n$.** The coefficient of $n$ equals the common difference, not the first term.
- **Forgetting the constant term.** For $5, 9, 13, \ldots$ the rule is $4n + 1$, not just $4n$.
- **Getting the sign wrong for a decreasing sequence.** For $11, 8, 5, 2$, the rule is $14 - 3n$ (or $-3n + 14$), not $3n + 8$.
- **After subtracting $an^2$ in a quadratic sequence, forgetting to add the linear part back.**
- **Mixing up geometric and arithmetic sequences.** A geometric sequence multiplies by a constant; an arithmetic (linear) sequence adds a constant.
- **Making a substitution error.** Check $n = 1$ carefully: $3(1) + 1 = 4$, not $31 + 1$.

## Self-check quiz

1. A sequence starts at $6$ and adds $7$ each time. Write the first four terms.
2. A sequence has rule $T_n = 5n - 2$. Write the first three terms.
3. Find the $n$th term of $3, 7, 11, 15, \ldots$
4. Find the $n$th term of $9, 6, 3, 0, -3, \ldots$
5. Find the $n$th term of $3, 9, 19, 33, 51, \ldots$
6. Find the $n$th term of $1, 4, 9, 16, \ldots$ using a quadratic method.
7. Find the common ratio of the geometric sequence $5, 15, 45, 135, \ldots$
8. A sequence has term-to-term rule "multiply by $2$, then add $1$", starting at $1$. Write the first four terms.

```youtube
id: 0vOwE2NHAEk
title: nth term of a Linear Sequence - GCSE Maths
channel: 1st Class Maths
```

```youtube
id: 5Qgu15NaqIw
title: Sequences: Describing Rules - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $6, 13, 20, 27$ (B1 for all four).
2. $n = 1$: $3$; $n = 2$: $8$; $n = 3$: $13$ (M1 for substitution), so $3, 8, 13$ (A1).
3. Common difference $4$ (M1), $4(1) = 4$ so add $-1$: $T_n = 4n - 1$ (A1).
4. Common difference $-3$ (M1), $-3(1) = -3$ so add $12$: $T_n = 12 - 3n$ (A1).
5. First differences $6, 10, 14, 18$; second differences $4, 4, 4$ (M1), so $2a = 4$ and $a = 2$ (M1). Subtract $2n^2$: $3-2=1$, $9-8=1$, $19-18=1$, so the remainder is $1$. $T_n = 2n^2 + 1$ (A1).
6. This is the square numbers, $T_n = n^2$ (first differences $3, 5, 7$; second difference $2$, so $a = 1$; remainder $0$) (A1).
7. $15 \div 5 = 3$ (B1). Common ratio $3$.
8. $1 \to 2(1)+1 = 3 \to 2(3)+1 = 7 \to 2(7)+1 = 15$, so $1, 3, 7, 15$ (B1 for all four).
