**Specification:** OCR A Level Mathematics A H240 — 1.02u Definition of a function (Algebra and functions).

## What you need to know

A **function** is a rule that takes each input and gives back exactly one output. Think of it as a machine: one number goes in, one number comes out, and the same input always gives the same output.

**Analogy:** a function is like a vending machine. Press one button and you get exactly one snack, never two and never none. Two different buttons may give the same snack — that is allowed — but one button can never give two snacks.

### The vocabulary

- The **domain** is the set of inputs the function can accept.
- The **range** is the set of outputs it actually produces.
- The **image** of an input $x$ is its output $f(x)$.
- A **mapping** shows how each input is paired with its output.
- A **one-one** function gives different outputs for different inputs (no output is used twice).
- A **many-one** function allows different inputs to share the same output, like $x^2$ giving $4$ from both $2$ and $-2$.

A part of a curve is **not** a function if it is **one-many** (one input with two outputs). The circle $x^2+y^2=25$ is not a function of $x$, because $x=0$ gives $y=5$ and $y=-5$. To make it a function you must restrict it to the top half, $y=\sqrt{25-x^2}$.

### Set notation

Domain and range are written with set notation:

- $x \ge 2$ is written $\{x \in \mathbb{R} : x \ge 2\}$, read "the set of real numbers $x$ such that $x \ge 2$".
- The open interval $(1,3)$ means $1 < x < 3$; the closed interval $[1,3]$ includes the endpoints.
- $\mathbb{R}$ means all real numbers. The symbol $\in$ means "is an element of".

### Finding a domain

Start with all real numbers, then remove inputs that break the rule:

1. A **denominator** cannot be zero, so solve "denominator $=0$" and exclude those values.
2. A **square root** needs a non-negative inside, so solve "inside $\ge 0$".
3. A **logarithm** needs a positive inside, so solve "inside $> 0$".
4. Combine the conditions with "and".

For example, $f(x)=\frac{1}{x-3}+\sqrt{2x-5}$ needs $x \ne 3$ and $2x-5 \ge 0$, so $x \ge \frac{5}{2}$ with $x \ne 3$.

### Finding a range

The range is the set of outputs. Three reliable methods:

1. **Sketch** the graph over the restricted domain and read off the lowest and highest $y$-values.
2. **Complete the square** for a quadratic: $x^2-4x+7=(x-2)^2+3$, so the minimum value is $3$.
3. **Reason from the rule**: a square is never negative, so $f(x)=2-\sqrt{x+1} \le 2$.

Rule for a quadratic on a **restricted** domain: the turning point counts only if it lies inside the domain; otherwise the range comes from the endpoints alone.

### Worked sketch example

For $f(x)=x^2-4x+7$ with domain $x \ge 1$: complete the square to get $f(x)=(x-2)^2+3$. The vertex $(2,3)$ lies inside $x \ge 1$, so the lowest output is $3$ and the curve rises without limit. Range: $f(x) \ge 3$.

## Key terms

| Term | Meaning |
| --- | --- |
| Function | A rule mapping each input in its domain to exactly one output |
| Domain | The set of allowed inputs |
| Range | The set of outputs the function actually takes |
| Image | The output $f(x)$ produced by the input $x$ |
| Mapping | The pairing between inputs and outputs |
| One-one | Different inputs give different outputs |
| Many-one | Two or more inputs may give the same output |
| Set notation | Writing domains and ranges as sets, e.g. $\{x : x \ge 2\}$ |
| $\mathbb{R}$ | The set of all real numbers |
| Open/closed interval | $(a,b)$ excludes the ends; $[a,b]$ includes them |
| Restriction | Limiting a domain so a rule is a function |
| Piecewise function | A function defined by different rules on different intervals |

## Worked examples

### Example 1: domain of a combined rule (3 marks)

Find the largest possible domain of $f(x)=\dfrac{4}{x+1}+\sqrt{6-2x}$.

1. Denominator is zero when $x=-1$, so $x \ne -1$ (B1).
2. Square root needs $6-2x \ge 0$, so $x \le 3$ (M1).
3. Domain: $\{x \in \mathbb{R} : x \le 3,\ x \ne -1\}$ (A1).

### Example 2: range on a restricted domain (4 marks)

The function $g(x)=x^2-6x+5$ has domain $0 \le x \le 4$. Find its range.

1. Complete the square: $g(x)=(x-3)^2-4$ (M1).
2. The vertex $(3,-4)$ lies in the domain, so the minimum is $-4$ (M1).
3. Endpoints: $g(0)=5$ and $g(4)=16-24+5=-3$ (M1).
4. Range: $-4 \le g(x) \le 5$ (A1).

### Example 3: decide whether an inverse exists (2 marks)

Explain why $h(x)=x^2+1$ with domain $x \in \mathbb{R}$ has no inverse function.

1. $h(2)=h(-2)=5$: two different inputs give the same output (B1).
2. So $h$ is many-one, not one-one, and an inverse would need to send $5$ to two values (B1).

## Exam technique and mark-scheme wording

- "Find the **largest possible domain**" means list every restriction. Write it as an inequality or set; an answer like "$x \le 3$" without excluding $x=-1$ loses the accuracy mark.
- "Find the **range**" on a restricted domain needs **both** the turning point check and the endpoint values. Quoting the unrestricted range (e.g. "$y \ge -4$" from a sketch of the whole parabola) is a common loss.
- For "explain why $f$ is not a function", give a **counterexample with two values**: "$f(2)=4$ and $f(-2)=4$" or "$x=0$ gives two $y$-values".
- For "give an example of a one-one function", any strictly increasing or strictly decreasing rule works, such as $f(x)=2x-3$.
- Method marks (M1) come from completing the square or solving the boundary condition; accuracy marks (A1) come from the final set written correctly.
- Do not use "domain" to mean "range": the domain is the $x$-values going in.

## Common examiner mistakes

1. Writing the domain as a word ("all values") instead of a set or inequality. Correct: $\{x \in \mathbb{R} : x \ne -1\}$.
2. Forgetting to exclude a value that makes a denominator zero. Correct: check every denominator first.
3. Giving the range without checking the restricted endpoints. Correct: check the vertex (if inside) and both endpoints.
4. Saying $y=x^2$ is one-one. Correct: it is many-one on $\mathbb{R}$.
5. Mixing up $x$ and $y$: the domain is for $x$, the range is for $y$.
6. Writing $\sqrt{x^2}=x$. Correct: $\sqrt{x^2}=|x|$.
7. Thinking a horizontal line through the graph proving "not a function" — a **vertical** line test decides whether a graph is a function.

## Self-check quiz

1. State the largest possible domain of $f(x)=\dfrac{1}{2x-7}$.
2. Find the range of $f(x)=\sqrt{x+3}$ with domain $x \ge 1$.
3. Explain why $f(x)=x^2-5$ with domain $x \in \mathbb{R}$ is not one-one.
4. Write "$-2 < x \le 5$" in set notation.
5. Find the range of $g(x)=(x-1)^2-4$ with domain $x \ge 0$.
6. Give the largest possible domain of $h(x)=\ln(x-2)$.
7. The curve $x^2+y^2=16$ is not a function $y=f(x)$. Give two input values for $x$ that show the problem, and write the rule for the top half.

```youtube
id: MrOCHA8qnDo
title: A-Level Maths: B8-01 Functions: What is a Function?
channel: TLMaths
```

## Self-check answers

1. $x \ne \frac{7}{2}$, i.e. $\{x \in \mathbb{R} : x \ne 3.5\}$ (the denominator $2x-7$ must not be zero).
2. $f(1)=\sqrt{4}=2$, and $\sqrt{x+3}$ increases, so the range is $f(x) \ge 2$.
3. $f(2)=4-5=-1$ and $f(-2)=4-5=-1$: two inputs share one output, so it is many-one (1 mark each).
4. $\{x \in \mathbb{R} : -2 < x \le 5\}$.
5. The vertex is $(1,-4)$, which lies in $x \ge 0$, so the minimum is $-4$; as $x$ grows the curve rises without limit. Range: $g(x) \ge -4$.
6. $\ln$ needs a positive input, so $x-2>0$: domain $\{x \in \mathbb{R} : x > 2\}$.
7. $x=4$ gives $y=\pm4$ (two outputs), so it is one-many (1 mark); top half: $y=\sqrt{16-x^2}$, i.e. $y=\sqrt{16-x^2}$ with $y \ge 0$ (1 mark).
