**Specification:** OCR A Level Mathematics A H240 — 1.02l The modulus function (Algebra and functions).

## What you need to know

The **modulus** (or absolute value) of a number is its size without its sign: $|x|$ is the distance of $x$ from $0$ on the number line. So $|5| = 5$, $|-5| = 5$ and $|0| = 0$. Because it measures distance, a modulus can never be negative. Modulus equations and inequalities need careful case work, and this note sets out the rules and methods.

**Analogy:** $|x|$ is like the distance read on a car's trip meter: it does not matter whether you drove forwards or backwards, the distance from the start is the same. $|x - a|$ is the distance between $x$ and $a$.

### 1. Definition and piecewise form

$$|x| = \begin{cases} x & \text{if } x \ge 0, \ -x & \text{if } x < 0. \end{cases}$$

Two consequences worth knowing: $|x|^2 = x^2$, and $|x| \ge 0$ for every real $x$.

The graph of $y = |x|$ is a V-shape with its vertex at the origin, made from the line $y = x$ for $x \ge 0$ and $y = -x$ for $x < 0$.

### 2. Key properties

- $|ab| = |a||b|$ and $\left|\dfrac{a}{b}\right| = \dfrac{|a|}{|b|}$ (for $b \ne 0$).
- $|a| = |b|$ if and only if $a = b$ or $a = -b$.
- $|x - a|$ is the distance between $x$ and $a$.
- The triangle inequality: $|a + b| \le |a| + |b|$.

### 3. Graphs of $y = |ax + b|$

1. Draw the line $y = ax + b$.
2. Keep the part above or on the $x$-axis unchanged.
3. Reflect the part below the $x$-axis in the $x$-axis.
4. The **vertex** (sharp corner) is where $ax + b = 0$, i.e. $x = -\frac{b}{a}$.

For this graph the $y$-intercept is $|b|$. The gradient is $a$ on the right branch and $-a$ on the left branch.

Example: $y = |2x - 4|$ has vertex $(2, 0)$, $y$-intercept $4$ and gradient $2$ on the right, $-2$ on the left.

### 4. Solving modulus equations

**Case 1: $|x| = k$.** If $k > 0$, then $x = k$ or $x = -k$. If $k = 0$, $x = 0$. If $k < 0$, there is no solution.

**Case 2: $|ax + b| = k$ with $k > 0$.** Solve $ax + b = k$ and $ax + b = -k$ separately. Both answers are usually valid, so check each in the original equation.

**Case 3: $|A| = |B|$.** Since both sides are non-negative, either $A = B$ or $A = -B$. Solve both linear equations and check.

Example: $|x + 2| = 5$ gives $x + 2 = 5$ (so $x = 3$) or $x + 2 = -5$ (so $x = -7$). Both are valid.

Example: $|x + 2| = |2x - 1|$. Case $x + 2 = 2x - 1$ gives $x = 3$; case $x + 2 = -(2x - 1)$ gives $3x = -1$, $x = -\frac{1}{3}$. Check both satisfy the original.

**Extraneous roots.** If you square both sides, any negative-side solution that appears must be checked; squaring can add solutions that do not satisfy the original equation.

### 5. Solving modulus inequalities

The rules come from distance on the number line. Let $b > 0$ for the basic forms.

1. $|x| < b$ means "distance from $0$ is less than $b$": $-b < x < b$.
2. $|x| \le b$ means $-b \le x \le b$.
3. $|x| > b$ means "distance from $0$ is more than $b$": $x < -b$ or $x > b$.
4. $|x| \ge b$ means $x \le -b$ or $x \ge b$.
5. For $|x - a| < b$: replace $x$ by $x - a$, giving $a - b < x < a + b$.
6. For $|x - a| > b$: $x < a - b$ or $x > a + b$.

For $(ax + b)$ inside the modulus, apply the same pattern and then solve the two or three linear inequalities that result.

Worked steps for $|2x - 3| \le 5$:
1. Rewrite as $-5 \le 2x - 3 \le 5$.
2. Add 3 to all parts: $-2 \le 2x \le 8$.
3. Divide by 2: $-1 \le x \le 4$, so $[-1, 4]$.

Worked steps for $|x + 1| > 4$:
1. "Outside" form: $x + 1 < -4$ or $x + 1 > 4$.
2. Solve each: $x < -5$ or $x > 3$, so $(-\infty, -5) \cup (3, \infty)$.

### 6. Inequalities with a modulus on both sides

If $|A| \le |B|$, both sides are non-negative, so you may square: $A^2 \le B^2$, rearrange to $(A - B)(A + B) \le 0$, then solve the quadratic inequality.

Example: $|x + 2| \le |2x - 1|$.
1. Square: $(x + 2)^2 \le (2x - 1)^2$.
2. Expand: $x^2 + 4x + 4 \le 4x^2 - 4x + 1$, so $0 \le 3x^2 - 8x - 3$.
3. Factorise: $(3x + 1)(x - 3) \ge 0$.
4. Upward parabola above or on the axis outside the roots: $x \le -\frac{1}{3}$ or $x \ge 3$.

Alternatively, the same answer comes from solving the inequality by cases or by sketching both graphs and comparing heights.

### 7. Checking and sketching

A quick sketch of both sides (the V-shape and the other side) shows how many solutions to expect: two intersections are usual for $|ax + b| = k$ with $k > 0$. Always check an answer in the original equation, especially after squaring.

## Key terms

| Term | Meaning |
| --- | --- |
| Modulus | The non-negative size of a number, written $|x|$ |
| Absolute value | Another name for the modulus |
| Distance interpretation | $|x - a|$ is the distance from $x$ to $a$ on the number line |
| Piecewise definition | Defining a function by different rules on different intervals |
| Vertex of a modulus graph | The corner point where the expression inside is zero |
| Triangle inequality | $|a + b| \le |a| + |b|$ |
| Extraneous root | A value produced by squaring that fails the original equation |
| Critical value | A boundary value where the inequality changes from true to false |

## Worked examples

### Example 1: modulus equation (3 marks)

Solve $|2x - 1| = 7$.

1. $2x - 1 = 7$ or $2x - 1 = -7$. (M1)
2. First: $2x = 8$, $x = 4$. Second: $2x = -6$, $x = -3$. (M1)
3. Both check: $|2(4) - 1| = 7$ and $|2(-3) - 1| = |-7| = 7$. So $x = 4$ or $x = -3$. (A1)

### Example 2: modulus inequality with inside form (3 marks)

Solve $|3x + 2| < 10$.

1. Rewrite as $-10 < 3x + 2 < 10$. (M1)
2. Subtract 2: $-12 < 3x < 8$. (M1)
3. Divide by 3: $-4 < x < \frac{8}{3}$, that is $\left(-4, \frac{8}{3}\right)$. (A1)

### Example 3: modulus on both sides (4 marks)

Solve $|x - 4| \ge |x + 2|$.

1. Both sides non-negative, so square: $(x - 4)^2 \ge (x + 2)^2$. (M1)
2. Expand: $x^2 - 8x + 16 \ge x^2 + 4x + 4$, so $-12x \ge -12$. (M1)
3. Divide by $-12$ and reverse: $x \le 1$. (A1)
4. Check on the number line: at $x = 1$, $|-3| = 3 = |3|$; at $x = 0$, $|-4| = 4 \ge |2| = 2$. Answer $(-\infty, 1]$. (A1)

### Example 4: distance interpretation (2 marks)

Find the set of $x$ for which the distance from $x$ to $5$ is at least $3$.

1. Distance is $|x - 5|$, so $|x - 5| \ge 3$. (M1)
2. $x - 5 \le -3$ or $x - 5 \ge 3$, giving $x \le 2$ or $x \ge 8$, that is $(-\infty, 2] \cup [8, \infty)$. (A1)

## Exam technique and mark-scheme wording

- "Solve $|ax + b| = k$" — always write both cases: $ax + b = k$ and $ax + b = -k$. One answer only loses the A1.
- "Solve $|x - a| < b$" — write the compound inequality $-b < x - a < b$ and solve all three sides together.
- "Hence…" after a graph question means use the graph you drew; state the $x$-coordinates of the intersections.
- When the question says "sketch", show the vertex, the $y$-intercept and the shape; no scale is needed but the coordinates of the vertex must be labelled.
- If you square both sides, state why it is valid ("both sides are non-negative for all $x$"). This earns the reasoning mark.
- Check roots in the original equation when squaring has been used; say "both values satisfy the original equation".
- For inequalities, give the answer in set notation or interval notation if the question asks; include equality only when the original inequality was $\le$ or $\ge$.
- AO2 questions ask for explanation: "explain, using the distance interpretation, why the solution is $x \le 2$ or $x \ge 8$".

## Common examiner mistakes

1. Writing only one solution to $|x + 2| = 5$. Correct: give $x = 3$ and $x = -7$.
2. Treating $|x| < 5$ as $x < 5$ only. Correct: $-5 < x < 5$.
3. Treating $|x| > 5$ as one interval. Correct: two regions $x < -5$ or $x > 5$.
4. Solving $|x - a| < b$ as $a - b < x < a + b$ with the wrong order of signs. Correct: subtract and add $b$ around $a$.
5. Squaring an inequality where one side could be negative. Correct: only square when both sides are known non-negative (moduli always are; a plain expression may not be).
6. Forgetting to reverse the inequality when dividing by a negative coefficient. Correct: $-12x \ge -12$ gives $x \le 1$.
7. Drawing $y = |ax + b|$ with the vertex at the origin always. Correct: vertex where $ax + b = 0$, here $x = -b/a$.
8. Leaving an answer as $|x| \ge 3$ unchanged when asked to solve. Correct: give the values $x \le -3$ or $x \ge 3$.

## Self-check quiz

1. Evaluate $|-7|$ and $|3 - 8|$.
2. Solve $|x - 3| = 4$.
3. Solve $|2x + 1| \le 9$.
4. Solve $|x| > 4$ and give the answer in interval notation.
5. Sketch $y = |3x - 6|$, stating the vertex and the $y$-intercept.
6. Solve $|x + 1| = |2x - 5|$.
7. Solve $|x - 2| < |x + 3|$.
8. Explain what $|x - a|$ measures and use it to solve $|x - 4| \ge 2$.

```youtube
id: sWlo7qZPFsw
title: A-Level Maths: B7-05 Graphs: Introducing the Modulus Function
channel: TLMaths
```

## Self-check answers

1. $|-7| = 7$; $|3 - 8| = |-5| = 5$.
2. $x - 3 = 4$ gives $x = 7$; $x - 3 = -4$ gives $x = -1$. Both check.
3. $-9 \le 2x + 1 \le 9$ gives $-10 \le 2x \le 8$, so $-5 \le x \le 4$.
4. $x < -4$ or $x > 4$, that is $(-\infty, -4) \cup (4, \infty)$.
5. Vertex where $3x - 6 = 0$: $(2, 0)$; $y$-intercept $|{-6}| = 6$; V-shape, gradient $3$ on the right and $-3$ on the left.
6. Case $x + 1 = 2x - 5$ gives $x = 6$. Case $x + 1 = -(2x - 5)$ gives $3x = 4$, $x = \frac{4}{3}$. Both check: $|6 + 1| = 7$ and $|12 - 5| = 7$; $|\frac{4}{3} + 1| = \frac{7}{3}$ and $|\frac{8}{3} - 5| = \frac{7}{3}$.
7. Square: $(x - 2)^2 < (x + 3)^2$, so $x^2 - 4x + 4 < x^2 + 6x + 9$, giving $-10x < 5$, so $x > -\frac{1}{2}$.
8. $|x - a|$ is the distance between $x$ and $a$ on the number line. $|x - 4| \ge 2$ means the distance from $x$ to $4$ is at least $2$: $x \le 2$ or $x \ge 6$.
