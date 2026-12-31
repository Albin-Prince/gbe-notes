**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** A7 Functions, inputs and outputs · **Tier:** Higher

## What you need to know

A **function** is a rule that takes an input number and gives exactly one output number. Think of it as a machine: you put a number in, the rule works on it, and a number comes out.

For example, the function "multiply by 3, then add 2" turns an input $x$ into an output $3x + 2$.

### Function notation

We write a function as $f(x)$, which means "the function $f$ applied to the input $x$". It is **not** $f$ multiplied by $x$.

If $f(x) = 3x + 2$:

- $f(4) = 3(4) + 2 = 14$. The input is 4 and the output is 14.
- $f(-2) = 3(-2) + 2 = -4$.
- You can also use other letters, such as $g(x)$ or $h(x)$.

A **flow diagram** shows the same thing with boxes: an input goes into the first operation, then the next, and so on.

### Substituting into a function

To find $f(\text{value})$, replace every $x$ in the rule with the value, using brackets around negative numbers.

Example: if $f(x) = x^2 - 4x$, then

$$f(3) = 3^2 - 4(3) = 9 - 12 = -3$$

### The inverse function

The **inverse function** reverses the machine. If $f$ turns 4 into 14, then $f^{-1}$ turns 14 back into 4.

We write the inverse as $f^{-1}(x)$. The $-1$ is **not** a power; it means "inverse", not $\frac{1}{f(x)}$.

There are two reliable methods:

**Method 1 — reverse the operations.** For $f(x) = 3x + 2$, the machine is "multiply by 3, then add 2". To reverse it, "subtract 2, then divide by 3". So

$$f^{-1}(x) = \frac{x - 2}{3}$$

**Method 2 — swap and rearrange.** Write $y = f(x)$, swap $x$ and $y$, then make $y$ the subject again.

$$y = 3x + 2 \quad \Rightarrow \quad x = 3y + 2 \quad \Rightarrow \quad y = \frac{x - 2}{3}$$

So $f^{-1}(x) = \frac{x - 2}{3}$.

Check: $f^{-1}(14) = \frac{14 - 2}{3} = 4$. The inverse returns the input.

### Composite functions

A **composite function** is one function applied after another. We write $fg(x)$, which means $f(g(x))$: do $g$ first, then $f$.

Tip: work from the inside out. $fg(x)$ means "start with $x$, apply $g$, then apply $f$".

Example: $f(x) = x + 3$ and $g(x) = 2x$.

- $fg(x) = f(g(x)) = f(2x) = 2x + 3$
- $gf(x) = g(f(x)) = g(x + 3) = 2(x + 3) = 2x + 6$

Notice that $fg(x)$ and $gf(x)$ are **not** the same. The order matters.

You can also write $f^2(x)$, which means $ff(x)$: apply $f$ twice.

$$f^2(x) = f(f(x)) = f(x + 3) = (x + 3) + 3 = x + 6$$

### Functions and the inverse

The inverse undoes the function:

$$ff^{-1}(x) = x \quad \text{and} \quad f^{-1}f(x) = x$$

This is a useful check on your answer.

## Key terms

| Term | Meaning |
| --- | --- |
| Function | A rule that gives exactly one output for each input |
| Input | The number you put into a function |
| Output | The number that comes out of a function |
| Function notation | Writing a rule as $f(x)$, e.g. $f(x) = 2x + 1$ |
| Function machine | A diagram showing the operations on an input |
| Inverse function | The function that reverses $f$, written $f^{-1}(x)$ |
| Composite function | One function applied after another, written $fg(x)$ |
| $fg(x)$ | $f(g(x))$: apply $g$ first, then $f$ |
| $f^2(x)$ | $ff(x)$: apply $f$ twice |
| Evaluate | Work out the output for a given input |

## Worked examples

**Worked example 1 (2 marks).** $f(x) = 5x - 3$. Find $f(4)$ and $f(-2)$.

- $f(4) = 5(4) - 3 = 20 - 3 = 17$ (M1, A1).
- $f(-2) = 5(-2) - 3 = -10 - 3 = -13$ (A1).

**Worked example 2 (3 marks).** $f(x) = 2x + 7$. Find the inverse function $f^{-1}(x)$.

- Let $y = 2x + 7$ (M1).
- Swap $x$ and $y$: $x = 2y + 7$ (M1).
- Rearrange: $2y = x - 7$, so $y = \frac{x - 7}{2}$ (A1).
- Answer: $f^{-1}(x) = \frac{x - 7}{2}$.

**Worked example 3 (3 marks).** $f(x) = x^2$ and $g(x) = x + 4$. Find $fg(x)$ and $gf(x)$.

- $fg(x) = f(g(x)) = f(x + 4) = (x + 4)^2$ (M1, A1).
- $gf(x) = g(f(x)) = g(x^2) = x^2 + 4$ (A1).
- The two answers are different, so order matters.

**Worked example 4 (4 marks).** $f(x) = 3x - 1$ and $g(x) = x^2 + 2$. Find $gf(2)$ and $f^{-1}(x)$.

- $gf(2)$ means $g(f(2))$: first $f(2) = 3(2) - 1 = 5$ (M1).
- Then $g(5) = 5^2 + 2 = 27$ (A1).
- For the inverse: $y = 3x - 1$, so $x = 3y - 1$ (M1), giving $y = \frac{x + 1}{3}$ (A1).
- $f^{-1}(x) = \frac{x + 1}{3}$.

## Exam technique and mark-scheme wording

- **Command words.** "Find $f(3)$" means substitute. "Find the inverse function" means rearrange to get $f^{-1}(x)$. "Find $fg(x)$" means write the composite function in terms of $x$.
- **Show the substitution.** Write $f(4) = 5(4) - 3$, not just the answer. The method mark is for the substitution.
- **Use brackets for negatives.** $f(-2) = 5(-2) - 3$ avoids sign errors. Do not write $5 \times -2 - 3$ without brackets.
- **Answer in function notation.** Give the inverse as $f^{-1}(x) = \dots$, not just $y = \dots$. The mark scheme expects the correct notation.
- **Work inside out for composite functions.** For $fg(2)$, first find $g(2)$, then put that answer into $f$. Write the steps separately.
- **Check with a value.** After finding $f^{-1}(x)$, substitute a number: if $f(4) = 17$ then $f^{-1}(17)$ should be 4. This is a quick check, not a proof.
- **Typical mark tariffs.** 2 to 4 marks. Inverse function questions usually give 1 mark for setting up the equation, 1 for swapping and rearranging, and 1 for the correct final expression.
- **Exact forms.** Keep fractions as fractions, e.g. $\frac{x - 7}{2}$, not a decimal.

## Common examiner mistakes

- **Thinking $f^{-1}(x)$ means $\frac{1}{f(x)}$.** The inverse undoes the function; it is not the reciprocal. For $f(x) = 2x$, $f^{-1}(x) = \frac{x}{2}$, not $\frac{1}{2x}$.
- **Forgetting to swap $x$ and $y$.** In the swap method, swap first, then rearrange. If you rearrange first and forget to swap, you get the original function back.
- **Doing composite functions the wrong way round.** $fg(x)$ means $g$ first, then $f$. Work from the letter nearest the $x$.
- **Thinking $fg(x) = f(x) \times g(x)$.** $fg$ means the composite function, not multiplication.
- **Dropping brackets on negative inputs.** $f(-2)$ with $f(x) = x^2$ is $(-2)^2 = 4$, not $-4$.
- **Leaving the answer as $y = \dots$.** Write the inverse as $f^{-1}(x) = \dots$ or $g^{-1}(x) = \dots$ as asked.
- **Mixing up $f^2(x)$ and $f^{-1}(x)$.** $f^2(x) = ff(x)$ applies $f$ twice. $f^{-1}(x)$ reverses $f$.
- **Not simplifying the final expression.** Give $(x + 4)^2$ expanded as $x^2 + 8x + 16$ only if the question asks for an expanded form; otherwise either form may be accepted, but be consistent.

## Self-check quiz

1. $f(x) = 4x - 5$. Find $f(3)$ and $f(-1)$.
2. $g(x) = x^2 + 2x$. Find $g(5)$.
3. $f(x) = 6x + 1$. Find $f^{-1}(x)$.
4. $h(x) = \frac{x}{3} - 2$. Find $h^{-1}(x)$.
5. $f(x) = x + 5$ and $g(x) = 3x$. Find $fg(x)$ and $gf(x)$.
6. $f(x) = 2x - 3$ and $g(x) = x^2$. Find $gf(4)$.
7. $f(x) = 3x + 2$. Find $f^2(x)$.
8. Show that $f^{-1}f(x) = x$ for $f(x) = 4x - 1$.

```youtube
id: lSRehCwoxs8
title: Composite Functions - GCSE Higher Maths
channel: 1st Class Maths
```

```youtube
id: 1aBkyMVvlsU
title: Inverse Functions - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. $f(3) = 4(3) - 5 = 7$ (M1, A1). $f(-1) = 4(-1) - 5 = -9$ (A1).
2. $g(5) = 5^2 + 2(5) = 25 + 10 = 35$ (M1, A1).
3. $y = 6x + 1$ (M1), swap: $x = 6y + 1$ (M1), so $f^{-1}(x) = \frac{x - 1}{6}$ (A1).
4. $y = \frac{x}{3} - 2$ (M1), swap: $x = \frac{y}{3} - 2$ (M1), $x + 2 = \frac{y}{3}$, so $h^{-1}(x) = 3(x + 2) = 3x + 6$ (A1).
5. $fg(x) = f(3x) = 3x + 5$ (A1). $gf(x) = g(x + 5) = 3(x + 5) = 3x + 15$ (A1).
6. First $f(4) = 2(4) - 3 = 5$ (M1). Then $g(5) = 5^2 = 25$ (A1).
7. $f^2(x) = f(3x + 2) = 3(3x + 2) + 2 = 9x + 6 + 2 = 9x + 8$ (M1, A1).
8. $f^{-1}(x) = \frac{x + 1}{4}$ (M1). Then $f^{-1}f(x) = f^{-1}(4x - 1) = \frac{(4x - 1) + 1}{4} = \frac{4x}{4} = x$ (A1, A1).
