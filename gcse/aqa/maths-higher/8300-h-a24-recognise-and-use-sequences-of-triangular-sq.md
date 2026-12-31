**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** A24 Triangular, square, cube and other special sequences · **Tier:** Higher

## What you need to know

A **sequence** is an ordered list of numbers that follows a rule. Each number is called a **term**, and its position in the list is called its **position number** or **$n$ value**. This sub-point is about **recognising** the families of sequences the specification names and using their rules. (Finding the formula for the $n$th term is the job of A25.)

Think of sequences as different families of numbers. If you know the family, you know a lot about the sequence at a glance — even before you have worked anything out.

### Triangular numbers

The triangular numbers are made by adding 1, then 2, then 3, and so on:

$$1,\ 3,\ 6,\ 10,\ 15,\ 21,\ 28,\ \dots$$

The differences are $2, 3, 4, 5, 6, \dots$ Think of dots arranged in rows: 1 dot, then a triangle of 3 dots, then 6, then 10. That picture is where the name comes from.

The $n$th triangular number is:

$$T_n = \frac{n(n+1)}{2}$$

Check it: $T_4 = \frac{4 \times 5}{2} = 10$. The formula gives the 4th triangular number.

### Square numbers

The square numbers are:

$$1,\ 4,\ 9,\ 16,\ 25,\ 36,\ 49,\ \dots$$

The $n$th square number is $n^2$. The differences are $3, 5, 7, 9, 11, \dots$ — odd numbers that go up by 2 each time. A square number of dots makes a square grid (for example 4 rows of 4 dots).

### Cube numbers

The cube numbers are:

$$1,\ 8,\ 27,\ 64,\ 125,\ 216,\ \dots$$

The $n$th cube number is $n^3$. The differences are $7, 19, 37, 61, \dots$ They are not constant and do not go up by a constant amount, so cube numbers are not arithmetic or quadratic.

### Arithmetic progressions (linear sequences)

An **arithmetic progression** adds the same number each time. That number is called the **common difference**, $d$.

- $5, 9, 13, 17, 21, \dots$ has $d = 4$.
- $20, 17, 14, 11, 8, \dots$ has $d = -3$.
- $7, 7, 7, 7, \dots$ has $d = 0$.

If the first term is $a$ and the common difference is $d$, the $n$th term is $a + (n-1)d$. Example: $a = 5$, $d = 4$ gives $5 + 4(n-1) = 4n + 1$. Check: $n = 3$ gives $4 \times 3 + 1 = 13$, the third term.

### Fibonacci-type sequences

In a **Fibonacci-type sequence**, each term is the sum of the two terms before it. The famous one starts $1, 1$:

$$1,\ 1,\ 2,\ 3,\ 5,\ 8,\ 13,\ 21,\ 34,\ \dots$$

Any starting pair gives a Fibonacci-type sequence. For example, starting with 2 and 5 gives:

$$2,\ 5,\ 7,\ 12,\ 19,\ 31,\ 50,\ \dots$$

Always check that each term really is the sum of the previous two. A question will usually give you the first two terms or state the rule.

### Quadratic sequences

In a **quadratic sequence**, the first differences are not constant, but the **second differences** are constant. Example:

$$3,\ 6,\ 11,\ 18,\ 27,\ 38,\ \dots$$

- First differences: $3, 5, 7, 9, 11$
- Second differences: $2, 2, 2, 2$

The second difference is 2, which is constant, so this is a quadratic sequence. Its $n$th term is of the form $an^2 + bn + c$, where $a$ is half the second difference: $a = \frac{2}{2} = 1$. So it starts with $n^2$. (A25 shows how to finish finding $b$ and $c$.)

Triangular numbers and square numbers are both quadratic sequences: their second differences are both 2.

### Geometric progressions

In a **geometric progression**, you multiply by the same number each time. That number is the **common ratio**, $r$, where $r > 0$.

- $3, 6, 12, 24, 48, \dots$ has $r = 2$.
- $80, 40, 20, 10, 5, \dots$ has $r = \frac{1}{2}$.

The terms are $a, ar, ar^2, ar^3, \dots$, so the $n$th term is $ar^{n-1}$.

**Higher tier also includes ratios that are surds.** For example, multiply by $\sqrt{2}$ each time:

$$2,\ 2\sqrt{2},\ 4,\ 4\sqrt{2},\ 8,\ 8\sqrt{2},\ \dots$$

Check: $2 \times \sqrt{2} = 2\sqrt{2}$, then $2\sqrt{2} \times \sqrt{2} = 2 \times 2 = 4$, then $4 \times \sqrt{2} = 4\sqrt{2}$, then $4\sqrt{2} \times \sqrt{2} = 4 \times 2 = 8$. The ratio is $r = \sqrt{2}$. Keep surds exact — do not round them.

### Other sequences

Some questions describe a rule in words instead of naming a family. Examples:

- "Each term is one more than twice the previous term." Start with 2: $2, 5, 11, 23, 47, \dots$
- "The sequence of numbers that are one more than a square number": $2, 5, 10, 17, 26, \dots$ (that is $n^2 + 1$).
- "The sequence of numbers that are one less than a cube number": $0, 7, 26, 63, \dots$ (that is $n^3 - 1$).

Always test the differences and the ratios first. If neither is constant, test the second differences.

### Checking which family a sequence belongs to

| Sequence | Family | Test |
| --- | --- | --- |
| $4, 9, 14, 19, \dots$ | Arithmetic, $d = 5$ | First difference constant |
| $1, 4, 9, 16, \dots$ | Square numbers | $n^2$ |
| $1, 3, 6, 10, \dots$ | Triangular numbers | $n(n+1)/2$ |
| $2, 3, 5, 8, 13, \dots$ | Fibonacci-type | Each term = sum of previous two |
| $3, 6, 11, 18, \dots$ | Quadratic | Second difference constant (2) |
| $5, 10, 20, 40, \dots$ | Geometric, $r = 2$ | Divide consecutive terms: ratio constant |
| $2, 2\sqrt{2}, 4, 4\sqrt{2}, \dots$ | Geometric, $r = \sqrt{2}$ | Ratio is a surd |

## Key terms

| Term | Meaning |
| --- | --- |
| Sequence | An ordered list of numbers that follows a rule |
| Term | One number in a sequence |
| Position number ($n$) | The place a term occupies: 1st, 2nd, 3rd, ... |
| Arithmetic progression | A sequence with a constant first difference |
| Common difference ($d$) | The amount added each time in an arithmetic progression |
| Triangular number | A number of the form $\frac{n(n+1)}{2}$: 1, 3, 6, 10, ... |
| Square number | A number of the form $n^2$: 1, 4, 9, 16, ... |
| Cube number | A number of the form $n^3$: 1, 8, 27, 64, ... |
| Fibonacci-type sequence | A sequence where each term is the sum of the previous two |
| Quadratic sequence | A sequence with a constant second difference |
| Second difference | The difference between consecutive first differences |
| Geometric progression | A sequence where each term is multiplied by the same number |
| Common ratio ($r$) | The number multiplied each time in a geometric progression |
| Surd | A root that cannot be simplified to a whole number, e.g. $\sqrt{2}$ |

## Worked examples

**Worked example 1 (3 marks).** Name the family of each sequence and give the next term.
(a) $1, 8, 27, 64, \dots$  (b) $5, 8, 11, 14, \dots$  (c) $3, 5, 9, 17, 33, \dots$

- (a) These are the **cube numbers** ($n^3$). The next term is $5^3 = 125$ (B1).
- (b) The differences are $3, 3, 3$, so it is an **arithmetic progression** with $d = 3$. The next term is $14 + 3 = 17$ (B1).
- (c) Test the simple rules. Differences: $2, 4, 8, 16$ — not constant. Ratios: $\frac{5}{3}$, $\frac{9}{5}$ — not constant. Second differences: $2, 4, 8$ — not constant. The question says "each term is one less than double the previous term": $3 \times 2 - 1 = 5$, $5 \times 2 - 1 = 9$, $9 \times 2 - 1 = 17$, $17 \times 2 - 1 = 33$. Following the rule, the next term is $33 \times 2 - 1 = 65$ (B1).

**Worked example 2 (2 marks).** A Fibonacci-type sequence starts $3, 4, \dots$ Write down the next three terms.

- The rule is "add the two previous terms" (B1).
- $3 + 4 = 7$ (B1), then $4 + 7 = 11$ and $7 + 11 = 18$.
- The next three terms are $7, 11, 18$.

**Worked example 3 (3 marks).** A geometric progression begins $5, 5\sqrt{2}, 10, \dots$
(a) Find the common ratio. (b) Write down the next term. (c) Find the 5th term.

- (a) Divide a term by the one before it: $\frac{5\sqrt{2}}{5} = \sqrt{2}$ (M1, A1).
- (b) Multiply the last term by $\sqrt{2}$: $10 \times \sqrt{2} = 10\sqrt{2}$ (A1).
- (c) The 5th term is $a r^4 = 5 \times (\sqrt{2})^4 = 5 \times 4 = 20$ (M1, A1). Check by continuing: $10\sqrt{2} \times \sqrt{2} = 20$. (The 4th term is $10\sqrt{2}$ and the 5th is 20.)

**Worked example 4 (3 marks).** The triangular numbers are $1, 3, 6, 10, 15, 21, \dots$
(a) Write down the next two triangular numbers.
(b) Is 45 a triangular number? Explain your answer.

- (a) The differences are $2, 3, 4, 5, 6$. So the next difference is 7, giving $21 + 7 = 28$, and the next is 8, giving $28 + 8 = 36$. The next two are $28$ and $36$ (B1, B1).
- (b) Continue the list: $1, 3, 6, 10, 15, 21, 28, 36, 45, 55, \dots$ So 45 is the 9th triangular number (B1). Check with the formula: $T_9 = \frac{9 \times 10}{2} = 45$.

## Exam technique and mark-scheme wording

- **"Write down"** means no working is needed — just give the answer. **"Find"** or **"Work out"** needs the method shown.
- **Show the differences.** For "is this sequence arithmetic?", write the first differences in a line under the terms. The mark is often for stating that the differences are (or are not) the same.
- **Testing an arithmetic sequence.** Write "First differences: 4, 4, 4" and then "common difference $d = 4$, so it is an arithmetic progression".
- **Recognising special sequences.** Learn the first six terms of the triangular, square and cube numbers so you can spot them by sight:
  - triangular: $1, 3, 6, 10, 15, 21$
  - square: $1, 4, 9, 16, 25, 36$
  - cube: $1, 8, 27, 64, 125, 216$
- **Geometric progressions with surds (Higher).** Leave the answer as an exact surd, e.g. $10\sqrt{2}$. Do not convert to a decimal unless the question asks for a decimal.
- **"Give a reason" answers.** Say which test you used: "the first differences are not constant", "the ratio is not constant", or "the second differences are constant".
- **Quadratic sequence tests.** Write out both the first and second differences. "Second differences are constant, so it is a quadratic sequence" earns the mark.
- **Showing that a number is or is not a term.** Continue the sequence or use the $n$th term formula with a whole number $n$. If $n$ does not work out to be a positive whole number, the number is not a term.

## Common examiner mistakes

- **Mixing up the square and cube sequences.** $2^3 = 8$ (a cube number) but $2^2 = 4$ (a square number). Read the question: cube means multiply the number by itself three times.
- **Thinking a Fibonacci-type sequence must start 1, 1.** It can start with any two numbers. Always use the two terms the question gives you.
- **Adding the previous term instead of summing the two previous terms.** In a Fibonacci-type sequence, each term is the sum of the **two** terms before it: $5 + 7 = 12$, not $7 + 1$.
- **Forgetting that the first term in a geometric sequence is $ar^0 = a$.** The $n$th term is $ar^{n-1}$, not $ar^n$. For the sequence $2, 6, 18, \dots$, the 3rd term is $2 \times 3^2 = 18$.
- **Rounding surd ratios.** $(\sqrt{2})^2 = 2$ exactly. Leave answers in exact surd form; a rounded decimal loses accuracy marks.
- **Calling a quadratic sequence arithmetic.** A sequence whose first differences change is not arithmetic. Check the second differences to spot a quadratic.
- **Not writing enough differences.** For a quadratic sequence you must show the second differences line, not just the first.
- **Confusing triangular numbers with square numbers.** Triangular numbers grow by 2, 3, 4, ... ($1, 3, 6, 10$). Square numbers grow by 3, 5, 7, ... ($1, 4, 9, 16$).

## Self-check quiz

1. Write down the first five triangular numbers.
2. What is the next term of the sequence $2, 5, 10, 17, 26, \dots$? Explain the rule.
3. A sequence is $4, 9, 14, 19, \dots$ What is the common difference and the next term?
4. A Fibonacci-type sequence starts $2, 5$. Write down the next four terms.
5. Show that $3, 6, 11, 18, 27$ is a quadratic sequence and state its second difference.
6. Find the common ratio and the next term of $81, 27, 9, 3, \dots$
7. A geometric progression begins $3, 3\sqrt{2}, 6, \dots$ Find the 4th term in exact form.
8. Is 36 a triangular number? Is 36 a square number? Explain your answers.

```youtube
id: D2bZcm2NnfU
title: Types of Sequences - GCSE Maths
channel: 1st Class Maths
```

```youtube
id: C2ZgAK5Fi3s
title: Fibonacci Sequences - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $1, 3, 6, 10, 15$ (B1). The differences are $2, 3, 4, 5$.
2. The rule is "add the next odd number": $2 + 3 = 5$, $5 + 5 = 10$, $10 + 7 = 17$, $17 + 9 = 26$ (M1). Next difference is 11, so the next term is $26 + 11 = 37$ (A1). The rule is $n^2 + 1$.
3. First differences: $5, 5, 5$ (M1). The common difference is $5$ (A1) and the next term is $19 + 5 = 24$ (A1).
4. $2 + 5 = 7$, $5 + 7 = 12$, $7 + 12 = 19$, $12 + 19 = 31$ (M1, A1). The next four terms are $7, 12, 19, 31$ (A1).
5. First differences: $3, 5, 7, 9$ (M1). Second differences: $2, 2, 2$ (M1). The second differences are constant, so it is a quadratic sequence (A1), with second difference 2.
6. Ratio: $27 \div 81 = \frac{1}{3}$ (M1, A1). The next term is $3 \times \frac{1}{3} = 1$ (A1).
7. The common ratio is $\sqrt{2}$ (from $3\sqrt{2} \div 3$) (M1). The 4th term is $3 \times (\sqrt{2})^3 = 3 \times 2\sqrt{2} = 6\sqrt{2}$ (M1, A1). Check: $6 \times \sqrt{2} = 6\sqrt{2}$.
8. Triangular: $T_8 = \frac{8 \times 9}{2} = 36$ (B1), so yes. Square: $6^2 = 36$ (B1), so yes. 36 is both the 8th triangular number and the 6th square number.
