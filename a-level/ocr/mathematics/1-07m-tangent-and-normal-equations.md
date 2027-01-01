**Specification:** OCR A Level Mathematics A H240 — 1.07m Tangent and normal equations (Differentiation).

## What you need to know

A tangent is a straight line that touches a curve at a point and has the same gradient as the curve there. A normal is a straight line through the same point at right angles to the tangent. Differentiating the curve gives the gradient of the tangent, and from that you get the gradient of the normal and the equations of both lines using the straight-line formula $y-y_1=m(x-x_1)$.

**Analogy:** a bendy road meets a straight bridge at a junction. The bridge is the tangent — it follows the direction of the road at the junction. The normal is the road that crosses the bridge at a right angle, like a side street built perpendicular to it at the junction.

### 1. The recipe

1. Find the $y$-coordinate of the point by substituting the given $x$ into the curve's equation: the point is $(a, f(a))$.
2. Differentiate the curve and substitute $x=a$ to get $m=f'(a)$, the tangent gradient.
3. Tangent equation: $y-f(a)=m(x-a)$, rearranged to $y=mx+c$ if asked.
4. Normal gradient: $m_N=-\frac{1}{m}$, provided $m\ne0$.
5. Normal equation: $y-f(a)=m_N(x-a)$.

### 2. Special cases

- If the tangent is horizontal ($m=0$), the normal is vertical with equation $x=a$.
- If the tangent is vertical (infinite gradient), the normal is horizontal with equation $y=f(a)$.
- The product of the gradients of perpendicular lines is $-1$: $m\cdot m_N=-1$. So $m_N=-\frac{1}{m}$.
- Two tangents are parallel if their gradients are equal.

### 3. Finding a point from a gradient

If you know the tangent is parallel to a line with gradient $k$, solve $f'(x)=k$ for $x$, then find the corresponding $y$-value on the curve. If a tangent passes through a point not on the curve, substitute the coordinates of that external point into $y-f(a)=f'(a)(x-a)$ and solve for $a$.

### 4. Reading the answer

- The tangent touches the curve only at the point of contact locally; a cubic curve can be crossed by its tangent elsewhere, so do not say "touches at one point" without the word locally.
- For the normal, use the point already found; the equations of tangent and normal both pass through $(a, f(a))$.
- Give equations in the form $y=mx+c$, or in exact form with fractions/surds, as the question requires.

## Key terms

| Term | Meaning |
| --- | --- |
| Tangent | Straight line touching a curve with the same gradient as the curve at that point |
| Normal | Straight line through the point of contact, perpendicular to the tangent |
| Gradient | Slope of a line, $\frac{\text{change in }y}{\text{change in }x}$ |
| Point of contact | The point where the tangent touches the curve, $(a, f(a))$ |
| Perpendicular lines | Lines whose gradients multiply to $-1$ |
| Parallel lines | Lines with equal gradients |
| Point-slope form | Equation of a line: $y-y_1=m(x-x_1)$ |
| Exact form | An answer with fractions or surds, not rounded decimals |
| Stationary tangent | A horizontal tangent, gradient zero |
| Normal gradient | $-\frac{1}{m}$ where $m$ is the tangent gradient |

## Worked examples

### Example 1: tangent and normal to a cubic (5 marks)

Find the equations of the tangent and normal to $y=x^3-2x$ at the point where $x=2$.

1. $y=2^3-2(2)=4$; the point is $(2,4)$ (M1).
2. $\frac{dy}{dx}=3x^2-2$; at $x=2$: $3(4)-2=10$ (M1, A1).
3. Tangent: $y-4=10(x-2)$, so $y=10x-16$ (M1, A1).
4. Normal gradient $=-\frac{1}{10}$; normal: $y-4=-\frac{1}{10}(x-2)$, so $y=-\frac{1}{10}x+\frac{21}{5}$ (M1, A1).

### Example 2: tangent parallel to a line (4 marks)

Find the point on $y=x^2-4x+7$ where the tangent is parallel to $y=2x+1$.

1. Tangent gradient $=2$ because the line has gradient $2$ (M1).
2. $\frac{dy}{dx}=2x-4$, so $2x-4=2$ (M1).
3. $x=3$ (A1).
4. $y=3^2-4(3)+7=4$; the point is $(3,4)$ (A1).

### Example 3: tangent through an external point (4 marks)

Find the equation of the tangent to $y=x^2$ that passes through $(3,0)$.

1. Let the point of contact be $(a, a^2)$; tangent gradient is $2a$ (M1).
2. Tangent: $y-a^2=2a(x-a)$ (M1).
3. Pass through $(3,0)$: $0-a^2=2a(3-a)$, so $-a^2=6a-2a^2$, giving $a^2-6a=0$, $a=0$ or $a=6$ (M1, A1).
4. For $a=0$: $y=0$. For $a=6$: $y-36=12(x-6)$, so $y=12x-36$ (A1).

## Exam technique and mark-scheme wording

- Find the $y$-coordinate of the point before writing the line equation. A missing point is a missing mark.
- Differentiate first, then substitute the $x$-value to get the gradient; do not substitute into $y$.
- Use the point-slope form $y-y_1=m(x-x_1)$ and then rearrange; either the rearranged form or the point-slope form can score, but follow the form requested.
- The normal gradient is $-\frac{1}{m}$: use the exact fraction, not a rounded decimal, unless told otherwise.
- If the tangent is horizontal, the normal is vertical, $x=a$; do not try to write it as $y=mx+c$.
- "Parallel" means equal gradients; "perpendicular" means the product is $-1$; "passes through the origin" means $c=0$.
- For a "show that the line is a tangent" question, substitute the line into the curve and show the resulting quadratic has discriminant $0$ (one repeated root).
- Answers are usually worth full accuracy marks in exact form; check the gradient and the point both lie on the line you give.

## Common examiner mistakes

1. Using the tangent gradient for the normal. Correct: the normal gradient is $-\frac{1}{m}$.
2. Writing the normal gradient as $\frac{1}{m}$ without the minus sign. Correct: $m\cdot m_N=-1$.
3. Substituting $x=a$ into the original curve to get the gradient. Correct: substitute into the derivative.
4. Forgetting to find the $y$-coordinate of the point on the curve. Correct: evaluate $f(a)$.
5. Getting the sign of $-\frac{1}{m}$ wrong when $m$ is negative: if $m=-2$, $m_N=\frac{1}{2}$. Correct: use $-\frac{1}{-2}=\frac{1}{2}$.
6. For a horizontal tangent, writing the normal as $y=f(a)$ instead of $x=a$. Correct: the normal is vertical, $x=a$.
7. Rounding the gradient before using it in the normal equation, so the answer is inaccurate. Correct: keep the exact value.
8. For the external-point problem, assuming the given point is the point of contact. Correct: let the point of contact be $(a, f(a))$ and solve.

## Self-check quiz

1. State the relationship between the gradients of a tangent and a normal.
2. Find the gradient of $y=x^2+3x$ at $x=1$.
3. Find the equation of the tangent to $y=x^2-2x$ at $x=3$.
4. Find the equation of the normal to $y=x^3$ at the point $(1,1)$.
5. Find the point on $y=x^2+2x$ where the tangent is parallel to $y=4x$.
6. What is the equation of the normal when the tangent gradient is zero at $(2,5)$?
7. The point $(0,0)$ lies on the curve $y=x^2-x$. Find the tangent and normal there.

```youtube
id: 7D8f4ACZLmY
title: Differentiation (Gradients, Tangents and Normals)
channel: 1st Class Maths
```

## Self-check answers

1. Their gradients multiply to $-1$: $m_{\text{tan}}\times m_{\text{normal}}=-1$, so $m_{\text{normal}}=-\frac{1}{m_{\text{tan}}}$ (1 mark).
2. $\frac{dy}{dx}=2x+3$; at $x=1$ the gradient is $5$ (M1, A1).
3. Point $(3,3)$; $\frac{dy}{dx}=2x-2=4$ at $x=3$; tangent $y-3=4(x-3)$, so $y=4x-9$ (M1, M1, A1).
4. $\frac{dy}{dx}=3x^2$, so $m=3$ at $(1,1)$; normal gradient $-\frac{1}{3}$; $y-1=-\frac{1}{3}(x-1)$, so $y=-\frac{1}{3}x+\frac{4}{3}$ (M1, M1, A1).
5. $\frac{dy}{dx}=2x+2=4$, so $x=1$; $y=1+2=3$; the point is $(1,3)$ (M1, A1, A1).
6. Tangent is horizontal, so the normal is vertical: $x=2$ (1 mark).
7. $\frac{dy}{dx}=2x-1$; at $x=0$, $m=-1$; tangent $y=-x$, normal gradient $1$, so normal $y=x$ (M1, M1, A1, A1).
