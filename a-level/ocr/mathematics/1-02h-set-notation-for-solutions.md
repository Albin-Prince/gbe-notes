**Specification:** OCR A Level Mathematics A H240 — 1.02h Set notation for solutions (Algebra and functions).

## What you need to know

An inequality such as $x^2 \le 9$ does not have one answer. Every number between $-3$ and $3$ works, so the answer is a whole **set** of numbers. Mathematicians write sets of answers in a short, exact way so there is no doubt about which numbers are in and which are out. This note teaches that notation and shows how to write the solution of any linear or quadratic inequality in it.

**Analogy:** a solution set is like a guest list with a door policy. Interval notation gives the range of the door, $\cap$ means "must be on both lists", and $\cup$ means "on either list".

### 1. The language of sets

- A **set** is a collection of objects. Here the objects are real numbers.
- $\mathbb{R}$ is the set of all real numbers (every point on the number line).
- $x \in A$ means "$x$ is an element of $A$", that is, $x$ is in the set. $x \notin A$ means it is not.
- $\varnothing$ is the **empty set**, the set with no numbers in it. It is the answer when an inequality has no solutions.
- $\{x : \text{condition}\}$ is **set-builder notation**: "the set of all $x$ such that the condition holds". The colon means "such that". A comma is sometimes used instead.

Example: $\{x : x > 2\}$ is the set of all real numbers greater than $2$.

### 2. Interval notation

Interval notation writes the same sets with brackets. The end numbers are called the **endpoints**.

| Inequality | Set-builder | Interval |
| --- | --- | --- |
| $a < x < b$ | $\{x : a < x < b\}$ | $(a, b)$ |
| $a \le x \le b$ | $\{x : a \le x \le b\}$ | $[a, b]$ |
| $a < x \le b$ | $\{x : a < x \le b\}$ | $(a, b]$ |
| $a \le x < b$ | $\{x : a \le x < b\}$ | $[a, b)$ |
| $x > a$ | $\{x : x > a\}$ | $(a, \infty)$ |
| $x \ge a$ | $\{x : x \ge a\}$ | $[a, \infty)$ |
| $x < b$ | $\{x : x < b\}$ | $(-\infty, b)$ |
| $x \le b$ | $\{x : x \le b\}$ | $(-\infty, b]$ |
| any $x$ | $\mathbb{R}$ | $(-\infty, \infty)$ |

Rules for the brackets:
1. Use a **round** bracket when the endpoint is not included (strict $<$ or $>$).
2. Use a **square** bracket when the endpoint is included ($\le$ or $\ge$).
3. Always use a round bracket next to $\infty$ or $-\infty$, because infinity is not a number and cannot be reached.

### 3. Intersection and union

- $A \cap B$ is the **intersection**: numbers in both $A$ and $B$. This matches the word "and".
- $A \cup B$ is the **union**: numbers in $A$, in $B$, or in both. This matches the word "or".

For example, $\{x : x > 1\} \cap \{x : x \le 4\}$ is written $1 < x \le 4$, or $(1, 4]$.

And $\{x : x \le -1\} \cup \{x : x > 3\}$ cannot be joined into one interval, so it stays as $(-\infty, -1] \cup (3, \infty)$.

### 4. Solving linear inequalities step by step

Solve them exactly like equations, with one extra rule: when you multiply or divide both sides by a **negative** number, reverse the inequality sign.

1. Expand any brackets and collect like terms.
2. Move the $x$ terms to one side and the numbers to the other.
3. Divide by the coefficient of $x$; reverse the sign if that coefficient is negative.
4. Write the answer in set-builder and interval notation.
5. Check by testing one number that should work and one that should not.

Example: $3x - 7 < 8$. Add 7: $3x < 15$. Divide by 3 (positive, no reversal): $x < 5$, so $\{x : x < 5\} = (-\infty, 5)$.

A **compound inequality** such as $a < 3x + 1 < b$ is solved by doing the same operation to all three parts. Example: $-2 \le 2x - 4 \le 6$. Add 4: $2 \le 2x \le 10$. Divide by 2: $1 \le x \le 5$, so $[1, 5]$.

### 5. Quadratic inequalities

The solution depends on the shape of the parabola, so sketch it.

1. Rearrange so the expression is compared with $0$.
2. Factorise or use the quadratic formula to find the roots (the **critical values**).
3. Sketch the parabola. If the coefficient of $x^2$ is positive it opens upwards.
4. Read off the region: "above the axis" for $> 0$, "below the axis" for $< 0$.

Upward parabola with roots $r_1 < r_2$:
- $y < 0$ between the roots: $r_1 < x < r_2$, one interval.
- $y > 0$ outside the roots: $x < r_1$ or $x > r_2$, two intervals joined by $\cup$.

If the coefficient of $x^2$ is negative the parabola opens downwards and these two cases swap.

Example: $x^2 - 5x + 6 \le 0$ gives $(x - 2)(x - 3) \le 0$. Upward parabola below or on the axis between the roots: $2 \le x \le 3$, or $[2, 3]$.

Example: $4 - x^2 < 0$ gives $x^2 > 4$, so $x < -2$ or $x > 2$, or $(-\infty, -2) \cup (2, \infty)$.

### 6. Inequalities with an unknown in the denominator

Do not multiply both sides by a bracket unless you know its sign. Either test regions between the critical values or split into cases.

For $\dfrac{x - 1}{x + 2} \ge 0$: the expression can change sign only where the numerator is zero ($x = 1$) or the denominator is zero ($x = -2$). Test one number in each region:

| Region | Sign of top | Sign of bottom | Fraction |
| --- | --- | --- | --- |
| $x < -2$ | − | − | + |
| $-2 < x < 1$ | − | + | − |
| $x > 1$ | + | + | + |

The fraction is positive for $x < -2$ and $x > 1$, and zero at $x = 1$. The denominator is never allowed to be zero, so $x = -2$ is excluded: $(-\infty, -2) \cup [1, \infty)$.

### 7. Special cases

- $x^2 < -1$ has no solution: squares cannot be negative, so the answer is $\varnothing$.
- $x^2 \ge 0$ is true for every real number, so the answer is $\mathbb{R}$, or $(-\infty, \infty)$.
- A repeated root such as $(x - 3)^2 > 0$ gives $x \ne 3$, that is $(-\infty, 3) \cup (3, \infty)$.

## Key terms

| Term | Meaning |
| --- | --- |
| Set | A collection of objects, here real numbers |
| Element ($\in$) | A member of a set |
| $\mathbb{R}$ | The set of all real numbers |
| $\varnothing$ | The empty set, with no elements |
| Set-builder notation | $\{x : \text{condition}\}$, "the set of $x$ such that…" |
| Interval notation | A set written with endpoints and brackets, e.g. $[a, b)$ |
| Endpoint | A boundary number of an interval |
| Strict inequality | $<$ or $>$, endpoint not included (round bracket) |
| Inclusive inequality | $\le$ or $\ge$, endpoint included (square bracket) |
| Intersection ($\cap$) | Numbers in both sets ("and") |
| Union ($\cup$) | Numbers in either set ("or") |
| Compound inequality | Two inequalities joined, e.g. $a < x < b$ |
| Critical values | Values where the expression is zero or undefined |

## Worked examples

### Example 1: linear inequality with a negative coefficient (3 marks)

Solve $5 - 2x \le 11$ and write the solution in set-builder and interval notation.

1. Subtract 5 from both sides: $-2x \le 6$. (M1)
2. Divide by $-2$ and reverse the sign: $x \ge -3$. (M1)
3. Set-builder $\{x : x \ge -3\}$, interval $[-3, \infty)$. Square bracket at $-3$ because equality is allowed; round bracket at $\infty$. (A1)

### Example 2: quadratic inequality with "outside" solution (3 marks)

Solve $x^2 + 2x - 8 > 0$. Give the answer using set notation.

1. Factorise: $(x + 4)(x - 2) > 0$. (M1)
2. Critical values $x = -4$ and $x = 2$. The parabola opens upwards and we need it above the axis, so take the outside regions. (M1)
3. $x < -4$ or $x > 2$, that is $\{x : x < -4\} \cup \{x : x > 2\} = (-\infty, -4) \cup (2, \infty)$. (A1)

### Example 3: fraction inequality (4 marks)

Solve $\dfrac{x - 1}{x + 2} \ge 0$.

1. Critical values: numerator zero at $x = 1$; denominator zero at $x = -2$. (B1)
2. Sign table on the three regions $x < -2$, $-2 < x < 1$, $x > 1$ shows $+$, $-$, $+$ respectively. (M1)
3. Fraction $\ge 0$ on $x < -2$ and on $x \ge 1$; at $x = 1$ the fraction is $0$, which is allowed. (M1)
4. $x = -2$ is excluded because the denominator is zero: $\{x : x < -2\} \cup \{x : x \ge 1\} = (-\infty, -2) \cup [1, \infty)$. (A1)

### Example 4: combining sets (2 marks)

Find $\{x : x > 2\} \cap \{x : x \le 5\}$ in interval notation and state which word, "and" or "or", matches $\cap$.

1. Intersection means numbers that satisfy both conditions: $2 < x \le 5$, which is $(2, 5]$. (A1)
2. $\cap$ matches "and" (both conditions must hold). (B1)

## Exam technique and mark-scheme wording

- "Write down the set of values…" or "Find the range of values…" means give a set of numbers, not one number. Show the critical values and then write the set.
- Show the factorising and the roots for a quadratic inequality: OCR gives method marks (M1) for correct critical values, then an accuracy mark (A1) for the correct combined set.
- When a question says "using set notation", set-builder or interval notation both earn the mark. Do not leave the answer as "$x < 2$ or $x > 5$" alone if notation is asked for.
- Use a sketch of the parabola to choose between "between the roots" and "outside the roots"; a word such as "and" is wrong for an outside region.
- For a fraction inequality, write the critical values and a sign table or case split. Never multiply by a bracket whose sign is unknown.
- Use an open circle or round bracket for values that make a denominator zero, and for strict inequalities.
- $\infty$ always gets a round bracket: $(a, \infty)$, never $[a, \infty]$.
- AO2 questions ask you to justify: "explain why $x = -2$ is not included" — say the expression is undefined when the denominator is zero.

## Common examiner mistakes

1. Using $\cap$ when the solution is two separate regions. Correct: "outside" regions use $\cup$ ("or"); "between" regions use one interval.
2. Writing $[3, \infty]$ or $(-\infty, 2]$. Correct: round brackets at $\infty$ and $-\infty$.
3. Dividing by a negative number without reversing the inequality sign. Correct: $6 - 2x < 0$ gives $x > 3$.
4. Giving $2 < x < 3$ when the inequality is $\le$. Correct: $2 \le x \le 3$, written $[2, 3]$.
5. Cross-multiplying a fraction inequality by $x + 2$ without checking its sign. Correct: use critical values and a sign table.
6. Forgetting to exclude the value that makes a denominator zero. Correct: exclude $x = -2$ for $\frac{x - 1}{x + 2}$.
7. Wrong sign when substituting a negative root into $(x - a)$. Correct: $f(-4)$ uses $(-4)^2 = 16$.
8. Writing $\varnothing$ for a solution that exists, or writing $\mathbb{R}$ when the inequality fails for all real numbers. Correct: check by testing a value.

## Self-check quiz

1. Write $\{x : -1 < x \le 4\}$ in interval notation.
2. Write $(3, \infty)$ as an inequality.
3. Solve $4 - 3x > 10$ and give the answer in interval notation.
4. Solve $x^2 - 9 \le 0$ and write the solution in set-builder notation.
5. Solve $x^2 + x - 6 > 0$ and write the solution using $\cup$.
6. Find $\{x : x \ge -2\} \cap \{x : x < 5\}$.
7. Solve $\frac{x + 3}{x - 1} \le 0$.
8. Explain why $x = 2$ is excluded from the solution of $\frac{1}{x - 2} > 0$, and write the solution set.

```youtube
id: _ODyxUiPUW0
title: A-Level Maths B5-01 [Inequalities: Introducing Inequalities, Set Notation and Interval Notation]
channel: TLMaths
```

## Self-check answers

1. $(-1, 4]$. Round bracket at $-1$ (strict), square bracket at $4$ (inclusive).
2. $x > 3$, or $\{x : x > 3\}$.
3. $4 - 3x > 10$ gives $-3x > 6$, so $x < -2$, that is $(-\infty, -2)$ (reverse the sign when dividing by $-3$).
4. $(x - 3)(x + 3) \le 0$, so $-3 \le x \le 3$, that is $\{x : -3 \le x \le 3\}$.
5. $(x + 3)(x - 2) > 0$; outside the roots: $x < -3$ or $x > 2$, that is $(-\infty, -3) \cup (2, \infty)$.
6. $[-2, 5)$, since $x$ must be at least $-2$ and less than $5$.
7. Critical values $x = -3$ and $x = 1$. Signs: $+$ on $x < -3$, $-$ on $-3 < x < 1$, $+$ on $x > 1$. The fraction is zero at $x = -3$ (included) and undefined at $x = 1$ (excluded): $[-3, 1)$.
8. The denominator is zero at $x = 2$, so the expression is undefined there. The fraction is positive for $x > 2$: $(2, \infty)$.
