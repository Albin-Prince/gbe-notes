**Specification:** OCR A Level Mathematics A H240 — 1.02s Modulus graphs of linear functions (Algebra and functions).

## What you need to know

The **modulus** (absolute value) of a number is its size without its sign. It is written $|x|$ and defined as

$$|x|=\begin{cases} x & \text{if } x\geq 0 \ -x & \text{if } x<0 \end{cases}$$

So $|5|=5$ and $|-5|=5$. The graph of $y=|ax+b|$ is built from the straight line $y=ax+b$ by reflecting any part below the $x$-axis above it. The result is a **V-shape** with its point (the **vertex**) where $ax+b=0$.

**Analogy:** think of a ball bouncing on the floor. A straight line that dips below the floor is your $y=ax+b$; the floor is the $x$-axis. Bouncing the dipped part back above the floor gives the V-shape of $y=|ax+b|$.

### 1. Building $y=|ax+b|$ from $y=ax+b$

The modulus is never negative, so no part of $y=|ax+b|$ lies below the $x$-axis. Follow these steps:

1. Sketch the straight line $y=ax+b$ on axes, marking where it crosses the $x$-axis (solve $ax+b=0$) and the $y$-axis (the point $(0,b)$).
2. Keep the part of the line on or above the $x$-axis exactly as it is.
3. Reflect the part below the $x$-axis in the $x$-axis (flip it upwards) so that every negative $y$-value becomes positive.
4. The two straight pieces meet in a sharp corner on the $x$-axis at $x=-\dfrac{b}{a}$. This is the vertex.
5. Label the vertex $\left(-\dfrac{b}{a},0\right)$ and the $y$-intercept $(0,|b|)$.

### 2. Key features of the V

| Feature | Value for $y=|ax+b|$ |
| --- | --- |
| Shape | V-shape with a sharp vertex |
| Vertex | $\left(-\dfrac{b}{a},\,0\right)$, where $ax+b=0$ |
| $y$-intercept | $(0,|b|)$ |
| $x$-intercept | the same point as the vertex (only one) |
| Gradient on the right arm | $+a$ |
| Gradient on the left arm | $-a$ |
| Line of symmetry | the vertical line $x=-\dfrac{b}{a}$ |
| Domain | all real $x$ |
| Range | $y\geq 0$ |

### 3. Examples of sketches

- $y=|x|$: V with vertex at $(0,0)$ and arms of gradient $\pm 1$.
- $y=|x-3|$: the graph of $y=x-3$ with the part for $x<3$ reflected, so the vertex is $(3,0)$ and the graph is $y=|x|$ shifted right by $3$.
- $y=|2x-6|$: vertex where $2x-6=0$, that is $(3,0)$; the $y$-intercept is $(0,6)$; right arm gradient $+2$, left arm gradient $-2$.
- $y=-|x+1|$: the whole V is flipped below the $x$-axis, with its peak at $(-1,0)$ and range $y\leq 0$.

### 4. Solving $|ax+b|=c$

Because $|t|=c$ means $t=c$ or $t=-c$ (for $c>0$), the equation splits into two ordinary linear equations.

1. Check the sign of $c$: if $c<0$ there are no solutions, since a modulus is never negative.
2. If $c=0$, solve $ax+b=0$: one solution, at the vertex.
3. If $c>0$, solve $ax+b=c$ and $ax+b=-c$.
4. Check both answers in the original equation.

Answers may be fractions or surds; leave them in exact form unless told otherwise.

## Key terms

| Term | Meaning |
| --- | --- |
| Modulus (absolute value) | The size of a number without its sign, written $\lvert x\rvert$ |
| V-shape | The two straight arms of the graph of a modulus of a linear function |
| Vertex | The sharp corner point of the V, where the expression inside the modulus is zero |
| Reflection | Flipping a part of the graph in the $x$-axis, so negative $y$-values become positive |
| Line of symmetry | A vertical line that maps the left arm onto the right arm |
| $y$-intercept | The point where the graph crosses the $y$-axis |
| Domain | Allowed input values; here all real numbers |
| Range | Allowed output values; here $y\geq 0$ for $y=\lvert ax+b\rvert$ |
| Piecewise function | A function given by different rules on different parts of the domain |
| Gradient | The steepness of an arm: $a$ on the right and $-a$ on the left |

## Worked examples

### Example 1: sketching a modulus linear function (4 marks)

Sketch $y=|2x-6|$, labelling the vertex, the $y$-intercept and the gradients of the arms.

1. Solve $2x-6=0$: the vertex is at $(3,0)$ (M1, A1).
2. The $y$-intercept is at $x=0$: $y=|{-6}|=6$, giving $(0,6)$ (A1).
3. Right arm (for $x>3$) is the line $y=2x-6$ with gradient $2$; left arm is the reflection with gradient $-2$, joining at the vertex (1 mark for the correct V shape with arms of gradients $\pm 2$).

### Example 2: solving a modulus equation (3 marks)

Solve $|3x-2|=7$.

1. Two cases: $3x-2=7$ or $3x-2=-7$ (M1).
2. First case: $3x=9$, so $x=3$ (A1).
3. Second case: $3x=-5$, so $x=-\dfrac{5}{3}$ (A1); both check in the original equation.

### Example 3: reasoning about parameters (4 marks)

The graph of $y=|ax+b|$ passes through $(0,4)$ and has its vertex at $(2,0)$. Find $a$ and $b$, for $a>0$.

1. Vertex on the $x$-axis: $2a+b=0$, so $b=-2a$ (M1).
2. $y$-intercept: $|b|=4$ (M1).
3. With $b=-2a$ and $a>0$, $b<0$, so $b=-4$ and $a=2$ (A1).
4. Check: $y=|2x-4|$ has vertex at $(2,0)$ and intercept $(0,4)$ (A1).

## Exam technique and mark-scheme wording

- "**Sketch**" means the right shape, the vertex (x-coordinate and the fact it lies on the $x$-axis), the intercepts and, if asked, the gradients of the arms. Axes must be labelled.
- Do not plot points at the expense of the key features; an accurate V with labels earns the marks.
- The vertex is often called the "minimum point" (or maximum if the V is flipped); use the wording of the question.
- For "**solve**" an equation $|ax+b|=c$ show both cases explicitly. A common mark scheme awards M1 for the two cases, then A1 per correct solution.
- "**State the range**": write $y\geq 0$ (or $y\geq k$ if the vertex is at height $k$); do not write $y>0$ because the vertex has $y=0$.
- If the question gives a diagram, check whether the vertex is a minimum or a maximum before reading off the sign of $a$.
- "**Show that**" questions need the algebra for $a$ and $b$, not just the answer read from a sketch.

## Common examiner mistakes

1. Reflecting the wrong part of the line (reflecting the positive part instead of the negative part). Correct: the part below the $x$-axis is the one that flips up.
2. Giving the vertex as $\left(\dfrac{b}{a},0\right)$ or $(b,0)$. Correct: solve $ax+b=0$ to get $x=-\dfrac{b}{a}$.
3. Drawing a smooth curve at the vertex. Correct: the V has a sharp corner because the gradient jumps from $-a$ to $+a$.
4. Solving $|ax+b|=c$ with only one case and missing a solution. Correct: use both $ax+b=c$ and $ax+b=-c$.
5. Accepting a negative right-hand side as solvable, for example reporting a root of $|x-1|=-2$. Correct: no solutions when $c<0$.
6. Writing the range as $y>0$. Correct: $y\geq 0$, since the vertex lies on the $x$-axis.
7. Forgetting that the $y$-intercept of $y=|ax+b|$ is $\left\lvert b\right\rvert$, not $b$.
8. Treating $|x-3|$ as a shift to the left. Correct: it is a shift of the $y=|x|$ V to the right by $3$.

## Self-check quiz

1. Write down the definition of $|x|$.
2. State the vertex of $y=|x-3|$.
3. Sketch $y=|x+2|$ and state its $y$-intercept.
4. Solve $|x|=5$.
5. Solve $|2x-1|=7$.
6. State the gradients of the two arms of $y=|5x+2|$.
7. The graph of $y=|ax+b|$ has vertex at $(-1,0)$ and passes through $(0,3)$. Find $a$ and $b$ for $a>0$.
8. Explain why $|3x+1|=-4$ has no solutions.

```youtube
id: OWWtZ1vT0Ik
title: A-Level Maths B7-06 Graphs: Sketching the Modulus of a Linear Function
channel: TLMaths
```

## Self-check answers

1. $|x|=x$ if $x\geq 0$ and $|x|=-x$ if $x<0$.
2. $(3,0)$.
3. V with vertex $(-2,0)$, right arm $y=x+2$ (gradient $1$), left arm gradient $-1$; $y$-intercept $(0,2)$.
4. $x=5$ or $x=-5$.
5. $2x-1=7$ gives $x=4$; $2x-1=-7$ gives $x=-3$; both solve the equation (M1 for cases, A1 each).
6. $+5$ on the right arm, $-5$ on the left arm.
7. Vertex: $-a+b=0$, so $b=a$; intercept: $|b|=3$ (M1, M1); with $a>0$, $b=3$, $a=3$ (A1).
8. The modulus of any real number is non-negative, so it cannot equal $-4$ (1 mark).
