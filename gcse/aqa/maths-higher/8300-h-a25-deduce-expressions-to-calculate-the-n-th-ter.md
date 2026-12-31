**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** A25 Finding the nth term of linear and quadratic sequences · **Tier:** Higher

## What you need to know

The **$n$th term** (or **position-to-term rule**) is a formula that lets you find any term of a sequence by substituting its position number $n$. For example, the sequence $5, 8, 11, 14, \dots$ has $n$th term $3n + 2$: put $n = 1$ and you get 5, put $n = 4$ and you get 14. "Deduce an expression" means find that formula in terms of $n$.

This is powerful: you do not need to list every term. You can jump straight to the 100th term, or decide whether a number like 200 is in the sequence.

### Linear (arithmetic) sequences

A linear sequence adds the same number each time. That number is the **common difference**, $d$. The $n$th term always has the form:

$$dn + c$$

where $c$ is a constant. Here is the method.

**Step 1:** Find the common difference $d$.
**Step 2:** Write $dn$ and compare it with the sequence.
**Step 3:** Add or subtract a number to make $dn$ match the sequence. That number is $c$.
**Step 4:** Check with the first term ($n = 1$) and one more term.

**Example.** Find the $n$th term of $6, 11, 16, 21, \dots$

- The common difference is $d = 5$, so the formula starts $5n$.
- $5n$ gives $5, 10, 15, 20$ for $n = 1, 2, 3, 4$.
- Compare with the sequence: $6, 11, 16, 21$. Each term is 1 more than $5n$.
- So the $n$th term is $5n + 1$.

Check: $n = 1$ gives $5 + 1 = 6$. $n = 4$ gives $20 + 1 = 21$. Correct.

**Example (decreasing).** Find the $n$th term of $40, 34, 28, 22, \dots$

- The common difference is $d = -6$, so start with $-6n$.
- $-6n$ gives $-6, -12, -18, -24$ for $n = 1, 2, 3, 4$.
- To get from $-6$ to $40$, add 46. Check: $-12 + 46 = 34$. So the $n$th term is $-6n + 46$, usually written $46 - 6n$.

Another way to write the formula is $a + (n-1)d$, where $a$ is the first term. Both versions simplify to the same answer: $40 + (n-1)(-6) = 46 - 6n$.

### Quadratic sequences

A **quadratic sequence** has a constant **second difference**. Its $n$th term has the form:

$$an^2 + bn + c$$

The key fact is that the second difference is always $2a$. So:

$$a = \frac{\text{second difference}}{2}$$

**Step 1:** Write the first differences and then the second differences.
**Step 2:** Halve the second difference to get $a$; the formula starts $an^2$.
**Step 3:** Subtract $an^2$ from each term. What is left is a linear sequence.
**Step 4:** Find the $n$th term of that linear sequence, $bn + c$.
**Step 5:** Add it to $an^2$. Check with $n = 1$ and $n = 2$.

**Example.** Find the $n$th term of $4, 9, 18, 31, 48, \dots$

| Position $n$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Term | 4 | 9 | 18 | 31 | 48 |
| First difference | | 5 | 9 | 13 | 17 |
| Second difference | | | 4 | 4 | 4 |

- The second difference is 4, so $a = \frac{4}{2} = 2$. The formula starts $2n^2$.
- $2n^2$ gives $2, 8, 18, 32, 50$.
- Subtract: $4 - 2 = 2$, $9 - 8 = 1$, $18 - 18 = 0$, $31 - 32 = -1$, $48 - 50 = -2$.
- That remainder is the linear sequence $2, 1, 0, -1, -2, \dots$ which has common difference $-1$ and $n$th term $3 - n$ (check: $n = 1$ gives 2).
- So the $n$th term is $2n^2 - n + 3$.

Check: $n = 3$ gives $2 \times 9 - 3 + 3 = 18$. $n = 5$ gives $50 - 5 + 3 = 48$. Correct.

**Example.** Find the $n$th term of $3, 8, 15, 24, 35, \dots$

- First differences: $5, 7, 9, 11$. Second differences: $2, 2, 2$.
- $a = \frac{2}{2} = 1$, so start with $n^2$: $1, 4, 9, 16, 25$.
- Subtract: $3 - 1 = 2$, $8 - 4 = 4$, $15 - 9 = 6$, $24 - 16 = 8$, $35 - 25 = 10$.
- That is $2, 4, 6, 8, 10$, the $n$th term of which is $2n$.
- So the $n$th term is $n^2 + 2n$ (or $n(n + 2)$).

Check: $n = 4$ gives $16 + 8 = 24$. Correct.

### Geometric sequences

For a **geometric progression** the first term is $a$ and the common ratio is $r$. The $n$th term is:

$$ar^{n-1}$$

**Example.** Find the $n$th term of $2, 6, 18, 54, \dots$

- First term $a = 2$, common ratio $r = 6 \div 2 = 3$.
- $n$th term $= 2 \times 3^{n-1}$.
- Check: $n = 3$ gives $2 \times 3^2 = 18$. Correct.

**Example with a surd ratio (Higher).** Find the $n$th term of $5, 5\sqrt{2}, 10, 10\sqrt{2}, \dots$

- First term $a = 5$, ratio $r = \sqrt{2}$.
- $n$th term $= 5(\sqrt{2})^{n-1}$.
- Check: $n = 3$ gives $5(\sqrt{2})^2 = 5 \times 2 = 10$. Correct.

Higher tier also includes geometric progressions where $r$ is a rational number (such as $\frac{1}{2}$ or $3$) or a surd. Leave surds in exact form.

### Using the $n$th term to answer other questions

- **Find a particular term:** substitute the position number into the formula.
- **Is a number a term of the sequence?** Set the formula equal to the number and solve for $n$. If $n$ is a positive whole number, yes. If not, no.
- **How many terms are less than a value?** Form an inequality and solve it.

**Example.** The $n$th term of a sequence is $5n + 1$. Is 186 a term of the sequence?

Set $5n + 1 = 186$, so $5n = 185$ and $n = 37$. Since 37 is a whole number, yes — 186 is the 37th term.

**Example.** Is 100 a term of the sequence with $n$th term $3n - 4$?

$3n - 4 = 100$ gives $3n = 104$ and $n = 34.6\ldots$ Not a whole number, so no.

## Key terms

| Term | Meaning |
| --- | --- |
| $n$th term | A formula in terms of $n$ that gives any term of a sequence |
| Position number ($n$) | The place of a term in the sequence: 1st, 2nd, 3rd, ... |
| Linear sequence | A sequence with a constant first difference (arithmetic) |
| Common difference ($d$) | The constant first difference of a linear sequence |
| Quadratic sequence | A sequence with a constant second difference |
| Second difference | The difference between consecutive first differences |
| Geometric progression | A sequence with a constant ratio between consecutive terms |
| Common ratio ($r$) | The number each term is multiplied by in a geometric progression |
| Surd | A root left in exact form, e.g. $\sqrt{2}$ |
| Constant term ($c$) | The number added or subtracted in $dn + c$ |
| Substitute | Put a number in place of a letter |

## Worked examples

**Worked example 1 (3 marks).** Find the $n$th term of the sequence $9, 13, 17, 21, \dots$

- First differences: $4, 4, 4$. The common difference is $d = 4$, so the formula starts $4n$ (M1, A1).
- $4n$ gives $4, 8, 12, 16$; each term in the sequence is 5 more, so the $n$th term is $4n + 5$ (A1).
- Check: $n = 1$ gives 9; $n = 3$ gives 17. Correct.

**Worked example 2 (4 marks).** Find the $n$th term of $11, 8, 5, 2, -1, \dots$

- First differences: $-3, -3, -3, -3$. So $d = -3$ and the formula starts $-3n$ (M1, A1).
- $-3n$ gives $-3, -6, -9, -12, -15$. To reach 11, add 14 (A1).
- So the $n$th term is $-3n + 14$, or $14 - 3n$. Check: $n = 1$ gives 11; $n = 4$ gives 2 (A1).

**Worked example 3 (5 marks).** Find the $n$th term of the quadratic sequence $2, 7, 16, 29, 46, \dots$

| Position $n$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Term | 2 | 7 | 16 | 29 | 46 |
| First difference | | 5 | 9 | 13 | 17 |
| Second difference | | | 4 | 4 | 4 |

- The second difference is 4, so $a = \frac{4}{2} = 2$ (M1). The formula starts $2n^2$ (A1).
- $2n^2$ gives $2, 8, 18, 32, 50$. Subtract from the sequence: $0, -1, -2, -3, -4$ (M1).
- That remainder is the linear sequence with $n$th term $1 - n$ (check: $n = 1$ gives 0).
- So the $n$th term is $2n^2 - n + 1$ (A1). Check: $n = 4$ gives $32 - 4 + 1 = 29$. Correct.

**Worked example 4 (4 marks).** A geometric progression has first term 4 and common ratio $\sqrt{3}$.
(a) Write down the $n$th term. (b) Find the 3rd term. (c) Find the 5th term in exact form.

- (a) $n$th term $= 4(\sqrt{3})^{n-1}$ (M1, A1).
- (b) $n = 3$: $4(\sqrt{3})^2 = 4 \times 3 = 12$ (A1).
- (c) $n = 5$: $4(\sqrt{3})^4 = 4 \times 9 = 36$ (A1). (Because $(\sqrt{3})^4 = (\sqrt{3} \times \sqrt{3})^2 = 3^2 = 9$.)

## Exam technique and mark-scheme wording

- **"Find an expression for the $n$th term"** means write a formula in terms of $n$, not a list of numbers.
- **Show the common difference.** For a linear sequence, write the differences under the terms. A typical mark scheme gives M1 for the common difference and A1 for the correct formula.
- **Quadratic method marks.** Show the differences table. M1 is usually for finding the second difference, A1 for the correct $a$, M1 for subtracting $an^2$, and A1 for the final formula. Always write the second difference line.
- **Check your formula.** Substitute $n = 1$ and $n = 2$ back into your answer. Both must match the sequence. This catches most sign slips.
- **Simplified form.** Collect like terms: write $n^2 + 2n$ rather than leaving it unsimplified. For linear sequences you can write $3n + 2$ or $3n + 2$ — not $2 + 3n$ unless it reads more neatly (both are correct; $46 - 6n$ is fine).
- **"How many terms" questions.** Write an inequality using your formula, e.g. $4n + 5 < 100$, and solve it, remembering $n$ is a positive whole number.
- **"Is $x$ a term of the sequence?"** Set the formula equal to $x$. If $n$ is a positive whole number, yes; otherwise no and say why.
- **Surds (Higher).** Keep answers exact: $5(\sqrt{2})^{n-1}$ or $5 \times 2^{(n-1)/2}$, not 7.07.
- **Do not round $n$.** A position number must be a whole number. If a question gives $n = 6.5$, the answer is "no".

## Common examiner mistakes

- **Using the wrong sign for $d$.** In a decreasing sequence, $d$ is negative: $11, 8, 5, 2$ has $d = -3$, not $3$. Start with $-3n$, not $3n$.
- **Adding $d$ instead of subtracting $c$.** For $6, 11, 16, 21$ with $d = 5$, $5n$ gives $5, 10, 15$, so you **add** 1. Always compare $dn$ with the sequence before choosing the sign.
- **Forgetting to halve the second difference.** For a quadratic sequence the second difference is $2a$, so $a = \text{second difference} \div 2$. For 4, $a = 2$, not 4.
- **Calling $2n^2$ the answer.** $2n^2$ gives $2, 8, 18, 32$, not the sequence. You must continue to find the linear remainder $bn + c$ and add it.
- **Putting $r^n$ instead of $ar^{n-1}$.** The first term must be $a$, so the power at $n = 1$ is $0$. The $n$th term of $2, 6, 18, \dots$ is $2 \times 3^{n-1}$, not $2 \times 3^n$.
- **Not checking the formula.** Always substitute $n = 1$ and $n = 2$ back in. A small slip in $c$ is easy to catch this way.
- **Rounding a surd ratio.** $(\sqrt{2})^2 = 2$ exactly. A rounded decimal loses the accuracy mark.
- **Using $n$ for the term value.** $n$ is the position, not the term itself. In "Is 186 a term of $5n+1$?", solve $5n + 1 = 186$; do not put 186 in for $n$.

## Self-check quiz

1. Find the $n$th term of $7, 10, 13, 16, \dots$
2. Find the $n$th term of $20, 18, 16, 14, \dots$
3. Find the $n$th term of $2, 5, 10, 17, 26, \dots$
4. Find the $n$th term of $6, 11, 18, 27, 38, \dots$
5. A sequence has $n$th term $4n - 3$. Find the 20th term.
6. Is 77 a term of the sequence with $n$th term $5n + 2$? Show your working.
7. A geometric progression starts $3, 15, 75, \dots$ Find its $n$th term and its 4th term.
8. A quadratic sequence has second difference 6 and begins $4, 15, 32, 55, \dots$ Find its $n$th term.

```youtube
id: 0vOwE2NHAEk
title: nth term of a Linear Sequence - GCSE Maths
channel: 1st Class Maths
```

```youtube
id: 7Isa4P8lISc
title: Finding the nth term of a Quadratic Sequence - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. Common difference $d = 3$, so $3n$ gives $3, 6, 9$. Add 4: $n$th term $= 3n + 4$ (M1, A1). Check $n = 1$: 7.
2. $d = -2$, so $-2n$ gives $-2, -4, -6$. Add 22: $n$th term $= 22 - 2n$ (M1, A1). Check $n = 1$: 20.
3. First differences: $3, 5, 7, 9$. Second differences: $2, 2, 2$ (M1). $a = 1$; $n^2$ gives $1, 4, 9, 16, 25$; subtract: $1, 1, 1, 1, 1$ (M1). So $n$th term $= n^2 + 1$ (A1).
4. First differences: $5, 7, 9, 11$. Second differences: $2, 2, 2$ (M1). $a = 1$; $n^2$ gives $1, 4, 9, 16, 25$; subtract: $5, 7, 9, 11, 13$, which is $2n + 3$ (M1). So $n$th term $= n^2 + 2n + 3$ (A1). Check $n = 1$: 6.
5. $4 \times 20 - 3 = 80 - 3 = 77$ (M1, A1).
6. Set $5n + 2 = 77$ (M1), so $5n = 75$ and $n = 15$ (A1). Yes, 77 is the 15th term.
7. $a = 3$, $r = 5$, so $n$th term $= 3 \times 5^{n-1}$ (M1, A1). 4th term $= 3 \times 5^3 = 375$ (A1).
8. Second difference 6, so $a = 3$ (M1). $3n^2$ gives $3, 12, 27, 48$; subtract: $1, 3, 5, 7$, which is $2n - 1$ (M1). So $n$th term $= 3n^2 + 2n - 1$ (A1). Check $n = 2$: $12 + 4 - 1 = 15$. Correct.
