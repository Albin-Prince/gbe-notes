**Specification:** OCR A Level Mathematics A H240 — 1.02e Completing the square (Algebra and functions).

## What you need to know

**Completing the square** means rewriting a quadratic $ax^2+bx+c$ as $a(x+p)^2+q$. The bracket is a perfect square, and everything left over is the constant $q$. This form is useful because it shows the **vertex** (the highest or lowest point of the parabola) straight away, without calculus or a table of values.

**Analogy:** a quadratic written as $ax^2+bx+c$ is like a parcel that has been packed flat, so you cannot see its shape. Completing the square repackages it so the "corner" of the curve is written at the front, like a label on the box that says where the lowest point is.

### 1. The form $a(x+p)^2+q$

Every quadratic can be written in this form, where $a\neq 0$:

$$ax^2+bx+c = a(x+p)^2+q.$$

- The graph is the curve $y=ax^2$ shifted $p$ units left (if $p>0$) or right (if $p<0$) and $q$ units vertically.
- The **vertex** is at $(-p,\ q)$.
- The **line of symmetry** is $x=-p$.
- If $a>0$ the vertex is a **minimum**; if $a<0$ it is a **maximum**.
- The **range** follows from the vertex: if $a>0$ then $y\ge q$; if $a<0$ then $y\le q$.

### 2. Method when $a=1$

1. Write the first two terms as $\left(x+\frac{b}{2}\right)^2$. The number inside the bracket is half of the coefficient of $x$.
2. Expand $\left(x+\frac{b}{2}\right)^2$ mentally: it gives $x^2+bx+\left(\frac{b}{2}\right)^2$.
3. Subtract $\left(\frac{b}{2}\right)^2$ and add on the original constant $c$ to get $q$.
4. Check by expanding back to $ax^2+bx+c$.

Example: $x^2-6x+11 = (x-3)^2-9+11 = (x-3)^2+2$.

### 3. Method when $a\neq 1$

1. Factor out $a$ from the $x^2$ and $x$ terms only: $ax^2+bx+c = a\left(x^2+\frac{b}{a}x\right)+c$.
2. Complete the square inside the bracket using the method above.
3. Multiply the bracket back out and tidy the constants to get $q$.

Example: $2x^2+12x+7 = 2(x^2+6x)+7 = 2\left((x+3)^2-9\right)+7 = 2(x+3)^2-11$.

### 4. Solving equations by completing the square

1. Complete the square.
2. Rearrange so the squared bracket is alone: $(x+p)^2 = -\frac{q}{a}$.
3. Take the square root of both sides, writing $\pm$.
4. Solve for $x$: $x = -p \pm \sqrt{-\frac{q}{a}}$. If $-\frac{q}{a}<0$, there are no real solutions.

Example: $x^2-4x-1=0 \Rightarrow (x-2)^2=5 \Rightarrow x=2\pm\sqrt5$.

This is also how the quadratic formula is derived from $ax^2+bx+c=0$.

### 5. Link to the discriminant

In completed-square form, $a(x+p)^2+q$:

- $q>0$ with $a>0$: the minimum is above the $x$-axis, so the graph never meets the axis ($\Delta<0$).
- $q=0$: the vertex lies on the $x$-axis, so there is a repeated root ($\Delta=0$).
- $q<0$ with $a>0$: the vertex is below the axis, so there are two crossings ($\Delta>0$).

The constant is $q=\frac{4ac-b^2}{4a}$, which is $-\frac{\Delta}{4a}$. Completing the square therefore proves the discriminant test.

## Key terms

| Term | Meaning |
| --- | --- |
| Completing the square | Writing $ax^2+bx+c$ as $a(x+p)^2+q$ |
| Vertex | The turning point of the parabola, at $(-p,q)$ in completed-square form |
| Line of symmetry | The vertical line $x=-p$ through the vertex; the curve mirrors on both sides |
| Minimum point | The lowest point, when $a>0$; the value of $y$ there is $q$ |
| Maximum point | The highest point, when $a<0$; the value of $y$ there is $q$ |
| Range | The set of values the output $y$ can take |
| Discriminant | $\Delta=b^2-4ac$, equal to $-4aq$ in completed-square form |
| Perfect square | An expression of the form $(x+p)^2$ |

## Worked examples

### Example 1: completing the square with $a=1$ (2 marks)

Write $x^2-8x+5$ in the form $(x+p)^2+q$ and state the minimum value of the expression.

1. Half of $-8$ is $-4$, so $x^2-8x+5=(x-4)^2-16+5$ (M1).
2. $=(x-4)^2-11$ (A1). The minimum value is $-11$, at $x=4$.

### Example 2: completing the square with $a\neq1$ (3 marks)

Write $3x^2-12x+20$ in the form $a(x+p)^2+q$ and state the vertex.

1. Factor out 3 from the first two terms: $3(x^2-4x)+20$ (M1).
2. Complete the square inside: $3\left((x-2)^2-4\right)+20$ (M1).
3. $=3(x-2)^2+8$, so the vertex is $(2,8)$ and the minimum value is 8 (A1).

### Example 3: solving by completing the square (3 marks)

Solve $x^2+6x-4=0$ by completing the square, giving exact answers.

1. $x^2+6x-4=(x+3)^2-9-4=(x+3)^2-13=0$ (M1).
2. $(x+3)^2=13$ (M1).
3. $x=-3\pm\sqrt{13}$ (A1).

### Example 4: proving a quadratic is always positive (3 marks)

Show that $2x^2-8x+11>0$ for all real $x$.

1. $2x^2-8x+11=2(x^2-4x)+11$ (M1).
2. $=2\left((x-2)^2-4\right)+11=2(x-2)^2+3$ (M1).
3. $(x-2)^2\ge0$, so $2(x-2)^2+3\ge3>0$ for all real $x$ (A1).

## Exam technique and mark-scheme wording

- "Write in the form $(x+p)^2+q$" or "in the form $a(x+p)^2+q$": expand back mentally to check, but write the final form only; the method mark is for the correct bracket, the accuracy mark for the correct constant.
- "State the minimum value" asks for the number $q$ only; "state the coordinates of the turning point" needs both numbers $(-p,q)$.
- "Hence solve" means use the completed square, not the quadratic formula.
- Leave surds in exact form unless told to round; a decimal answer must be given to the stated accuracy.
- For "show that ... $>0$ for all $x$" you must reach $a(x+p)^2+q$ with $a>0$ and $q>0$ and state that the square is non-negative. Do not accept "it is obvious from the graph".
- For the range, state the inequality on $y$ (for example $y\ge -11$), not on $x$.

## Common examiner mistakes

1. Writing $(x-4)^2+5$ instead of $(x-4)^2-11$, because the subtracted $16$ is forgotten. Correct: $(x-4)^2-16+5=(x-4)^2-11$.
2. Using the sign from the bracket wrongly: $x^2+8x=(x+4)^2-16$, not $(x-4)^2-16$.
3. Forgetting the leading coefficient when $a\neq1$: $2x^2+12x=2(x+3)^2-18$, not $(x+3)^2-9$.
4. Thinking the minimum value is $p$ or $x=-p$. Correct: the minimum value is $q$; $x=-p$ is where it happens.
5. Writing the vertex as $(p,q)$ instead of $(-p,q)$: the bracket $(x+p)$ gives $x=-p$.
6. Dropping the $\pm$ when square-rooting: $x=-3\pm\sqrt{13}$, not $x=-3+\sqrt{13}$.
7. Taking a square root of a negative number and getting a real answer. If $(x+p)^2$ equals a negative number, there are no real solutions.
8. Stating $y>q$ for the range when the vertex is included. Correct: $y\ge q$.

## Self-check quiz

1. Write $x^2+10x+3$ in the form $(x+p)^2+q$.
2. State the coordinates of the vertex of $y=x^2-2x+7$.
3. Write $5x^2-10x+4$ in the form $a(x+p)^2+q$.
4. Solve $x^2-8x+3=0$ by completing the square, giving exact answers.
5. Find the minimum value of $3x^2+12x-2$ and the value of $x$ at which it occurs.
6. Show that $x^2-6x+10>0$ for all real $x$.
7. The maximum value of $y=4-2(x+3)^2$ is $k$. State $k$ and the range of $y$.
8. A quadratic has completed-square form $2(x-1)^2-8$. Solve $2(x-1)^2-8=0$.

```youtube
id: bURDMR3JiFI
title: A-Level Maths: B3-08 [Quadratics: Introducing Completing the Square with the form x^2 + bx + c]
channel: TLMaths
```

## Self-check answers

1. $(x+5)^2-25+3=(x+5)^2-22$ (M1, A1).
2. $x^2-2x+7=(x-1)^2-1+7=(x-1)^2+6$, so the vertex is $(1,6)$ (M1, A1).
3. $5(x^2-2x)+4=5\left((x-1)^2-1\right)+4=5(x-1)^2-1$ (M1, A1).
4. $(x-4)^2-16+3=0$, so $(x-4)^2=13$ and $x=4\pm\sqrt{13}$ (M1, M1, A1).
5. $3(x+2)^2-12-2=3(x+2)^2-14$ (M1); minimum $-14$ at $x=-2$ (A1, A1).
6. $x^2-6x+10=(x-3)^2-9+10=(x-3)^2+1$ (M1); $(x-3)^2\ge0$ so the value is at least $1>0$ (A1).
7. $k=4$ (the maximum when the squared term is 0 at $x=-3$) and the range is $y\le4$ (A1, A1).
8. $2(x-1)^2=8$, $(x-1)^2=4$, $x-1=\pm2$, so $x=3$ or $x=-1$ (M1, A1, A1).
