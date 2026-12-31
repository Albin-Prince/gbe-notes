**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** A23 Generating sequences · **Tier:** Foundation

## What you need to know

A **sequence** is an ordered list of numbers that follows a rule, for example $2, 5, 8, 11, \ldots$. Each number in the list is called a **term**. The first term is called $T_1$ (or the 1st term), the second $T_2$, and so on. The general term is called the $n$th term, $T_n$.

You need to be able to **generate** terms of a sequence from two kinds of rule:

1. a **term-to-term rule** — tells you how to get the next term from the previous one;
2. a **position-to-term rule** (an $n$th term formula) — tells you how to work out a term from its position $n$.

### Term-to-term rules

A term-to-term rule describes the pattern between each term and the next. For example, "start at $7$ and add $6$ each time":

$$7, 13, 19, 25, 31, 37, \ldots$$

The rule is "$+6$". Other examples:

- "start at $20$ and subtract $3$ each time": $20, 17, 14, 11, 8, \ldots$
- "start at $2$ and multiply by $3$ each time": $2, 6, 18, 54, \ldots$
- "start at $1$ and add consecutive odd numbers": $1, 4, 9, 16, 25, \ldots$ (square numbers)

To generate terms, apply the rule again and again. To find a missing term, work out the rule from the terms on either side.

### Position-to-term rules

A position-to-term rule is a formula for the $n$th term, $T_n$. To generate terms, substitute $n = 1, 2, 3, \ldots$ into the formula.

For $T_n = 5n - 3$:

- $n = 1$: $T_1 = 5(1) - 3 = 2$
- $n = 2$: $T_2 = 5(2) - 3 = 7$
- $n = 3$: $T_3 = 5(3) - 3 = 12$
- $n = 4$: $T_4 = 5(4) - 3 = 17$

So the sequence starts $2, 7, 12, 17, \ldots$

For $T_n = n^2 + 2$:

- $n = 1$: $T_1 = 1^2 + 2 = 3$
- $n = 2$: $T_2 = 2^2 + 2 = 6$
- $n = 3$: $T_3 = 3^2 + 2 = 11$
- $n = 4$: $T_4 = 4^2 + 2 = 18$

So the sequence is $3, 6, 11, 18, 27, \ldots$

### Sequences from patterns and diagrams

Many questions show a pattern of matchsticks, dots or shapes and ask for the next term or a rule. Count the number of items in the first few diagrams, write the sequence, then find the pattern.

For example, a pattern of squares that uses $4, 7, 10, 13, \ldots$ sticks has term-to-term rule "$+3$". The number in the $n$th diagram is $3n + 1$.

A helpful structure is to make a table:

| Position $n$ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Term $T_n$ | 4 | 7 | 10 | 13 |

The common difference is $3$, so the rule is $3n + 1$.

### Using a rule to check a term

If you are given a formula, you can test whether a number is in the sequence by solving $T_n = \text{number}$ and checking that $n$ is a whole number. For example, is $50$ in the sequence $4n + 2$? Solve $4n + 2 = 50$, so $4n = 48$, $n = 12$. Yes, it is the 12th term.

## Key terms

| Term | Meaning |
| --- | --- |
| Sequence | An ordered list of numbers following a rule |
| Term | One number in a sequence |
| $T_n$ | The $n$th term (the general term) |
| Term-to-term rule | A rule for getting the next term from the previous one |
| Position-to-term rule | A formula giving a term from its position $n$ |
| Common difference | The amount added each time in an arithmetic sequence |
| Generate | Work out the terms of a sequence from a rule |
| Pattern | A repeating or growing arrangement of shapes or numbers |
| Substitute | Put a number in place of $n$ in a formula |
| Arithmetic sequence | A sequence where you add the same amount each time |

## Worked examples

**Worked example 1 (2 marks).** Generate the first five terms of the sequence with term-to-term rule "start at $11$ and subtract $4$ each time".

$11$ ($M1$), then $7, 3, -1, -5$ ($A1$ for all terms correct).

Sequence: $11, 7, 3, -1, -5$.

**Worked example 2 (2 marks).** Find the first four terms of the sequence $T_n = 4n - 1$.

$n = 1$: $T_1 = 4(1) - 1 = 3$.
$n = 2$: $T_2 = 4(2) - 1 = 7$.
$n = 3$: $T_3 = 4(3) - 1 = 11$.
$n = 4$: $T_4 = 4(4) - 1 = 15$.

Sequence: $3, 7, 11, 15$. ($M1$ substituting; $A1$ all four terms.)

**Worked example 3 (2 marks).** A sequence begins $5, 9, 13, 17, \ldots$. Write down the term-to-term rule and the next two terms.

The difference is $+4$ each time ($M1$), so the rule is "add $4$". The next terms are $21$ and $25$ ($A1$).

**Worked example 4 (3 marks).** A pattern uses $6, 10, 14, 18, \ldots$ tiles. Find a formula for the number of tiles in the $n$th pattern.

The common difference is $4$, so the formula is based on $4n$ ($M1$).
For $n = 1$, $4n = 4$, but the first term is $6$, so add $2$ ($M1$).
The formula is $T_n = 4n + 2$ ($A1$). Check $n = 3$: $4(3) + 2 = 14$. ✓

**Worked example 5 (2 marks).** Is $35$ a term of the sequence $T_n = 6n - 1$?

Solve $6n - 1 = 35$ ($M1$), so $6n = 36$ and $n = 6$. Yes, $35$ is the 6th term ($A1$).

## Exam technique and mark-scheme wording

- **Command words:** "Generate" or "Write down the first ... terms" means list the terms. "Find a rule" means describe the pattern. "Find a formula for the $n$th term" means write an expression in $n$.
- **Write the terms in order,** separated by commas, and show the position if asked (e.g. $n = 1, 2, 3, \ldots$).
- **Check the difference.** If the sequence goes up by different amounts, it is not arithmetic; look at the rule again.
- **Show your substitution** when generating from a formula: $T_1 = 4(1) - 1 = 3$. This earns method marks if a term is wrong.
- **Marks:** $M1$ for the correct method or rule, $A1$ for the correct terms. For a formula question, $M1$ for the common difference, $A1$ for the final formula.
- **For pattern questions,** state the term-to-term rule in words before trying to write the formula.

## Common examiner mistakes

- **Using the term number instead of the term value.** $n$ is the position, not the term. For $T_n = 4n - 1$, $n = 3$ gives $T_3 = 11$. Correct version: substitute $n$ carefully.
- **Adding instead of subtracting when the sequence decreases.** $20, 17, 14, \ldots$ has rule "$-3$", not "$+3$". Correct version: check the change in each step.
- **Starting from $n = 0$.** Sequences begin at $n = 1$. Correct version: substitute $n = 1$ for the first term.
- **Forgetting a constant term.** If the common difference is $4$ and the first term is $6$, the formula is $4n + 2$, not just $4n$. Correct version: check the formula with $n = 1$.
- **Writing terms without checking.** Check the last term by substituting its position back into the formula.
- **Confusing the position with the term.** "The 5th term" means $n = 5$, not $T_n = 5$. Correct version: read the question carefully.
- **Missing negative terms.** If a sequence decreases below zero, include the negative numbers. For $11, 7, 3, -1, -5$, $-1$ and $-5$ are valid terms.

## Self-check quiz

1. Generate the first four terms of the sequence with term-to-term rule "start at $3$, add $5$".
2. Generate the first five terms of $T_n = 3n + 2$.
3. Generate the first four terms of $T_n = n^2 - 1$.
4. A sequence is $8, 14, 20, 26, \ldots$. Write down the rule and the next two terms.
5. A pattern has $5, 8, 11, 14, \ldots$ squares. Find a formula for the $n$th pattern.
6. Is $40$ a term of the sequence $T_n = 7n - 2$?
7. Write the term-to-term rule for $100, 90, 80, 70, \ldots$ and the next two terms.
8. A sequence has term-to-term rule "multiply by $2$" and starts at $3$. Write its first five terms.

```youtube
id: EpkI-qOudPY
title: Generating Sequences - GCSE Maths
channel: 1st Class Maths
```

## Self-check answers

1. $3, 8, 13, 18$. ($M1$; $A1$)
2. $5, 8, 11, 14, 17$. ($M1$ substituting; $A1$)
3. $0, 3, 8, 15$. ($M1$; $A1$)
4. Rule "add $6$"; next terms $32$ and $38$. ($M1$ rule; $A1$ terms)
5. Common difference $3$, so start with $3n$; $3(1) = 3$ and the first term is $5$, so add $2$. $T_n = 3n + 2$. ($M1$; $M1$; $A1$)
6. Solve $7n - 2 = 40$: $7n = 42$, $n = 6$. Yes, $40$ is the 6th term. ($M1$; $A1$)
7. Rule "subtract $10$"; next terms $60$ and $50$. ($M1$; $A1$)
8. $3, 6, 12, 24, 48$. ($M1$; $A1$)
