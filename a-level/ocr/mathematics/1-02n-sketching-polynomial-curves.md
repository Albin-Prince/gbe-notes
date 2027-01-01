**Specification:** OCR A Level Mathematics A H240 — 1.02n Sketching polynomial curves (Algebra and functions).

## What you need to know

A **polynomial** is a sum of terms of the form $ax^n$ where $n$ is a whole number. Its **degree** is the highest power of $x$. Its graph is a smooth curve with no sharp corners or breaks. To **sketch** a polynomial curve means to draw its essential shape: where it meets the axes, whether it crosses or touches the $x$-axis at each root, and what it does as $x$ becomes very large positive or negative.

**Analogy:** a sketch is like a police description of a person rather than a photograph: height, hair colour, distinguishing marks. For a curve the "distinguishing marks" are the axis crossings, a repeated root (a touch), and the direction of the two ends.

### 1. What to find before sketching

1. **Factorise** the expression if possible. In factorised form the roots are read straight off.
2. **Roots (x-intercepts):** solve $y=0$. Each root is where the curve meets the $x$-axis.
3. **Repeated roots:** a factor $(x-r)^2$ means the curve **touches** the axis at $r$ and turns back; $(x-r)^3$ means it crosses with a flat point. In general, an even power touches and an odd power crosses.
4. **$y$-intercept:** put $x=0$ and calculate $y$.
5. **End behaviour:** look at the leading term $ax^n$.
   - $n$ even and $a>0$: both ends go up.
   - $n$ even and $a<0$: both ends go down.
   - $n$ odd and $a>0$: down on the left, up on the right.
   - $n$ odd and $a<0$: up on the left, down on the right.
6. **Turning points:** mark any obvious maximum or minimum between roots; a degree-$n$ polynomial has at most $n-1$ turning points.

### 2. Multiplicities at a root

For a factorised curve:

- **Simple root ($m=1$):** the curve crosses the axis, usually at an angle.
- **Double root ($m=2$):** the curve touches the axis and turns back.
- **Triple root ($m=3$):** the curve crosses the axis but flattens at that point (a point of inflection on the axis).

To find the sign of $y$ between roots, choose a test point in each interval, or count crossings starting from the far right.

### 3. Sketching strategy

1. Mark and label every root on the $x$-axis; write "touch" or "cross" beside each.
2. Mark the $y$-intercept.
3. Draw the correct end behaviour for large $|x|$.
4. Join the marks smoothly, respecting each touch or crossing and the end directions.
5. Check that the number of turning points is plausible (no more than $n-1$).

### 4. Quartics in factorised form

A quartic can have up to 4 roots and up to 3 turning points. Examples:

- $y=(x-1)^2(x+2)(x-3)$: touches at $x=1$, crosses at $x=-2$ and $x=3$; leading term $+x^4$, so both ends go up.
- $y=-(x-2)^2(x+1)^2$: touches at $x=2$ and $x=-1$; leading term $-x^4$, so both ends go down; the curve is at or below the axis everywhere.

### 5. Common polynomial shapes

| Factored form | Degree | Root behaviour | End behaviour |
| --- | --- | --- | --- |
| $y=x(x-2)(x-3)$ | 3 | crosses at $0,2,3$ | down-left, up-right |
| $y=(x-1)^2(x+3)$ | 3 | touches at $1$, crosses at $-3$ | down-left, up-right |
| $y=-(x+1)(x-2)$ | 2 | crosses at $-1,2$ | both ends down |
| $y=(x-1)^2(x+2)(x-3)$ | 4 | touch at $1$, cross at $-2,3$ | both ends up |
| $y=-(x-2)^2(x+1)^2$ | 4 | touch at $-1,2$ | both ends down |

## Key terms

| Term | Meaning |
| --- | --- |
| Polynomial | A sum of terms $ax^n$ with whole-number powers, such as $3x^4-2x+1$ |
| Degree | The highest power of $x$ in a polynomial |
| Root (x-intercept) | A value of $x$ where $y=0$, so the curve meets the $x$-axis |
| Repeated root | A factor squared or cubed, so the curve turns at the axis or flattens there |
| Multiplicity | The power of a factor $(x-r)^m$: even powers touch, odd powers cross |
| y-intercept | The value of $y$ when $x=0$ |
| End behaviour | What the curve does as $x$ tends to $+\infty$ or $-\infty$ |
| Turning point | A local maximum or minimum where the curve changes direction |
| Factorised form | Writing the polynomial as a product of factors such as $(x-1)^2(x+2)$ |

## Worked examples

### Example 1: quartic with one touch and two crosses (4 marks)

Sketch $y=(x-1)^2(x+2)(x-3)$.

1. Roots: $x=1$ (double factor, so the curve touches the axis), $x=-2$ and $x=3$ (simple factors, so the curve crosses) (M1, M1).
2. $y$-intercept: $y=(-1)^2(2)(-3)=-6$ (A1).
3. Leading term $x^4>0$, so both ends go up. The curve crosses at $-2$ and $3$, touches at $1$, with a minimum between $-2$ and $1$ and another between $1$ and $3$. Sketch passing through $(0,-6)$ (A1).

### Example 2: quartic with two touches and both ends down (3 marks)

Sketch $y=-(x-2)^2(x+1)^2$.

1. Roots: $x=2$ (touch) and $x=-1$ (touch) (M1).
2. $y$-intercept: $y=-(4)(1)=-4$ (A1).
3. Leading term $-x^4<0$, so both ends go down. The curve is at or below the axis, touching at $-1$ and $2$, with a maximum between them (A1).

### Example 3: cubic with a repeated root (4 marks)

Sketch $y=(x+3)(x-1)^2$.

1. Roots: $x=-3$ (cross) and $x=1$ (touch) (M1).
2. $y$-intercept: $y=(3)(1)=3$ (A1).
3. Leading term $x^3>0$: down on the left, up on the right (M1).
4. The curve rises from bottom left, crosses at $-3$, has a maximum between $-3$ and $1$, touches the axis at $1$, then rises to the top right (A1).

### Example 4: cubic with three roots (3 marks)

Sketch $y=(x-1)(x+2)(x+3)$.

1. Roots $x=1,-2,-3$, all simple, so the curve crosses at each (M1).
2. $y$-intercept: $y=(-1)(2)(3)=-6$ (A1).
3. Leading term $x^3>0$: down on the left, up on the right; maximum between $-3$ and $-2$, minimum between $-2$ and $1$ (A1).

## Exam technique and mark-scheme wording

- "Sketch" means show the shape and key features; it does not need a plotted grid, but it must be labelled.
- Marks are usually given for: correct shape (end behaviour), correct $x$-intercepts, correct $y$-intercept, and correct behaviour at repeated roots (touch versus cross).
- "Find the coordinates of the points where the curve crosses the axes" needs both values and coordinates.
- A sketch must show where the curve touches the axis and turns back, not just a dent.
- Label the axes "$x$" and "$y$" and mark the origin.
- Do not draw extra turning points beyond $n-1$ for a degree-$n$ polynomial.

## Common examiner mistakes

1. Drawing a double root as a crossing. Correct: $(x-r)^2$ makes the curve touch and turn.
2. Getting the end behaviour wrong when the leading coefficient is negative: both ends go down for $-x^4$, not up.
3. Reading the $y$-intercept with the wrong signs: substitute $x=0$ carefully into each factor.
4. Forgetting to plot the $y$-intercept at all, losing a mark.
5. Adding too many turning points, for example three minima on a cubic with two roots.
6. Confusing $(x+3)$ with a root at $x=3$. Correct: the root is $x=-3$.
7. Drawing an axis without labels or scaling marks, so the intercepts cannot be read.
8. Treating a triple root like a sharp crossing. Correct: it crosses but flattens (point of inflection).

## Self-check quiz

1. State the roots and the behaviour at each root for $y=(x-2)^2(x+5)$.
2. State the end behaviour of $y=-2x^4+3x$.
3. Find the $y$-intercept of $y=(x-1)(x+2)(x-4)$.
4. For $y=(x-1)(x+2)(x-4)$, state the number of turning points and the end directions.
5. For $y=(x+1)^2(x-2)^2$, state how many times the curve meets the $x$-axis and whether it crosses there.
6. Write a cubic polynomial with a double root at $x=0$ and a single root at $x=3$.
7. Sketch $y=-(x+2)(x-1)^2$: state the root behaviour and the end directions.
8. For $y=x(x-1)^2(x+2)$, state the behaviour at each root and the end direction for $x\to+\infty$.

```youtube
id: pRu31H6qG4k
title: A-Level Maths: B7-02 [Graphs: Sketching Quadratics, Cubics, Quartics and Quintics]
channel: TLMaths
```

## Self-check answers

1. Root $x=2$ (double: touch), root $x=-5$ (simple: cross) (A1, A1).
2. Degree 4 with negative leading coefficient, so both ends go down (A1).
3. $y=(-1)(2)(-4)=8$, so the intercept is $(0,8)$ (A1).
4. Three simple roots, so the curve crosses at all three; degree 3 with positive leading term gives down-left, up-right with 2 turning points (A1, A1).
5. Meets the axis at $x=-1$ (touch) and $x=2$ (touch): two points, crossing at neither (A1, A1).
6. $y=x^2(x-3)$ (A1).
7. Root $x=-2$ (cross), root $x=1$ (touch); leading term $-x^3$, so up on the left and down on the right; the curve touches at $1$ from below and crosses at $-2$ (M1, A1, A1).
8. Root $0$ (cross), root $1$ (touch), root $-2$ (cross); degree 4 with positive leading term, so $y\to+\infty$ as $x\to+\infty$ (A1, A1).
