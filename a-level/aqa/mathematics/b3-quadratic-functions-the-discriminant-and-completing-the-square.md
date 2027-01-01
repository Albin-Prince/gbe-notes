**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, B3.

## What you need to know

A **quadratic function** is a function of the form $f(x)=ax^2+bx+c$ with $a\ne0$. Its graph is a **parabola**: a U-shape that opens upwards when $a>0$ and downwards when $a<0$. The $y$-intercept is $c$, because $f(0)=c$.

**Analogy:** completing the square is like finding the lowest seat on a slide. The squared bracket $(x-h)^2$ can never be negative, so the whole expression is smallest exactly when the bracket is zero. That gives the lowest point (the vertex) straight away.

### 1. Completing the square

For $a=1$: write $x^2+bx+c$ as $\left(x+\frac{b}{2}\right)^2-\left(\frac{b}{2}\right)^2+c$.

For $a\ne1$: take out the factor $a$ from the $x$ terms first, then complete the square inside the bracket.

The completed form is $a(x-h)^2+k$, which tells you:
- the **vertex** (turning point) is $(h,k)$;
- the minimum value is $k$ (if $a>0$) or the maximum is $k$ (if $a<0$);
- the graph has a line of symmetry $x=h$.

Example: $2x^2-12x+7=2(x^2-6x)+7=2\left((x-3)^2-9\right)+7=2(x-3)^2-11$. The vertex is $(3,-11)$, so the minimum value is $-11$ at $x=3$.

### 2. Solving by completing the square

Rewrite $ax^2+bx+c=0$ as $a(x-h)^2+k=0$, then $(x-h)^2=-\frac{k}{a}$ and $x=h\pm\sqrt{-\frac{k}{a}}$. This is how the quadratic formula is derived.

### 3. The discriminant

For $ax^2+bx+c=0$, the **discriminant** is $\Delta=b^2-4ac$. It is the part under the square root in the quadratic formula, and it tells you how many real roots there are:

| Discriminant | Roots | Graph |
| --- | --- | --- |
| $\Delta>0$ | Two distinct real roots | Crosses the $x$-axis twice |
| $\Delta=0$ | One repeated real root | Touches the $x$-axis at one point |
| $\Delta<0$ | No real roots | Never meets the $x$-axis |

When $\Delta<0$ and $a>0$, the curve lies entirely above the $x$-axis, so $ax^2+bx+c>0$ for all real $x$. For example $x^2-4x+10=(x-2)^2+6\ge6>0$ for every real $x$.

### 4. Sketching a quadratic

1. Find the $y$-intercept $c$.
2. Find the roots from $b^2-4ac$ and the quadratic formula, or by factorising.
3. Find the vertex by completing the square.
4. Check the sign of $a$ and draw a smooth curve through these features.

### 5. From the completed form to the graph

Once you have $y=a(x-h)^2+k$, every feature of the graph follows:

1. The vertex is $(h,k)$ and the line of symmetry is $x=h$.
2. The $y$-intercept is found by putting $x=0$: $y=ah^2+k$, which equals $c$.
3. Put $y=0$ to find the roots: $(x-h)^2=-\frac{k}{a}$. This has solutions only when $-\frac{k}{a}\ge0$, which is the same as the discriminant condition.
4. If $a>0$ the curve opens upwards and $k$ is the minimum; if $a<0$ it opens downwards and $k$ is the maximum.

### 6. Quadratic inequalities from the graph

The sign of the discriminant also tells you where a quadratic is positive or negative.

1. Solve $ax^2+bx+c=0$ to find the critical values (the roots).
2. Sketch the parabola, using the sign of $a$ and the roots.
3. Where the curve is above the $x$-axis, the quadratic is positive; where it is below, it is negative.
4. For "between the roots" use $r_1\le x\le r_2$ when $a>0$; for "outside the roots" use $x<r_1$ or $x>r_2$.

Example: $x^2-5x+6=(x-2)(x-3)$. The curve opens upwards and crosses at $x=2$ and $x=3$, so $x^2-5x+6<0$ exactly when $2<x<3$.

### 7. The discriminant and a curve and line

The discriminant also tells you how a line meets a quadratic curve. Substitute the line into the curve to get a quadratic in $x$, then:

- two intersections: $\Delta>0$;
- the line is a tangent: $\Delta=0$;
- no intersections: $\Delta<0$.

For example, the line $y=2x+k$ meets $y=x^2+1$ where $x^2-2x+(1-k)=0$. This has $\Delta=4-4(1-k)=4k$. So the line is a tangent when $k=0$, and meets the curve twice when $k>0$.

## Key terms

| Term | Meaning |
| --- | --- |
| Quadratic | A function of the form $ax^2+bx+c$ with $a\ne0$. |
| Parabola | The U-shaped graph of a quadratic. |
| Root | A value of $x$ where the quadratic equals zero. |
| Completing the square | Writing $ax^2+bx+c$ as $a(x-h)^2+k$. |
| Vertex | The turning point $(h,k)$ of the parabola. |
| Minimum / maximum value | The smallest (or largest) value of the function, equal to $k$ in the completed form. |
| Line of symmetry | The vertical line $x=h$ through the vertex. |
| Discriminant | $\Delta=b^2-4ac$, which decides the number of real roots. |
| Repeated root | The single root when $\Delta=0$; the curve just touches the axis. |
| Quadratic formula | $x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}$. |
| Coefficient | A number multiplying a term: $a$, $b$ and $c$ above. |
| Sign of $a$ | Decides whether the parabola opens up ($a>0$) or down ($a<0$). |

## Worked examples

### Example 1: completing the square for $a\ne1$ (4 marks)

Express $2x^2-12x+7$ in the form $a(x-h)^2+k$, and state the minimum value and where it occurs.

1. Factor out $2$: $2(x^2-6x)+7$. (M1)
2. Complete the square inside: $x^2-6x=(x-3)^2-9$. (M1)
3. So $2x^2-12x+7=2\left[(x-3)^2-9\right]+7=2(x-3)^2-11$. (A1)
4. Since $(x-3)^2\ge0$, the minimum value is $-11$, at $x=3$. (A1)

### Example 2: using the discriminant (4 marks)

Find the values of $k$ for which $x^2+kx+9=0$ has two distinct real roots.

1. Two distinct real roots need $\Delta>0$, so $k^2-4(1)(9)>0$. (M1)
2. So $k^2-36>0$, that is $(k-6)(k+6)>0$. (M1)
3. The parabola $y=k^2-36$ is above the axis outside the roots, so $k<-6$ or $k>6$. (M1 A1)

### Example 3: solving by completing the square (4 marks)

Solve $2x^2+8x+5=0$, giving exact answers.

1. Complete the square: $2(x^2+4x)+5=2\left[(x+2)^2-4\right]+5=2(x+2)^2-3$. (M1 A1)
2. Set equal to zero: $2(x+2)^2=3$, so $(x+2)^2=\frac32$. (M1)
3. $x=-2\pm\sqrt{\frac32}=-2\pm\frac{\sqrt6}{2}$. (A1)

### Example 4: showing an expression is always positive (3 marks)

Show that $x^2-4x+10>0$ for all real $x$.

1. Complete the square: $x^2-4x+10=(x-2)^2-4+10=(x-2)^2+6$. (M1 A1)
2. Since $(x-2)^2\ge0$ for every real $x$, $(x-2)^2+6\ge6>0$. The expression is always positive. (A1)

## Exam technique and mark-scheme wording

- **"By completing the square"**: you must show the bracket step, not just the formula. The M1 is for $\left(x+\frac b2\right)^2$ or taking out $a$.
- **"State the minimum value and the value of $x$ at which it occurs"**: give both numbers, in the form "minimum $k$ when $x=h$". Give the value of the function, not the coordinates only.
- **"Find the range of values of $k$"**: write the condition on the discriminant first (for example "$b^2-4ac>0$"), then solve. The M1 is for the correct discriminant.
- **Inequalities with two regions**: write "$k<-6$ or $k>6$", not "$-6>k>6$".
- **Exact answers**: after completing the square, leave roots in surd form unless decimals are asked for.
- **"Show that ... > 0 for all $x$"**: finish with a sentence that says the square is at least zero, so the expression is at least a positive constant.

## Common examiner mistakes

1. Forgetting to multiply the constant back when completing the square with $a\ne1$. Correct: $2(x-3)^2-11$, not $2(x-3)^2-9+7=(x-3)^2-2$.
2. Reading the vertex with the wrong sign: $(x-3)^2$ has $h=3$, not $-3$. Correct: $x^2-6x=(x-3)^2-9$.
3. Giving the vertex when asked for the minimum value. Correct: the minimum value of $2(x-3)^2-11$ is $-11$.
4. Using $\Delta>0$ when the question asks for "one repeated root" (need $\Delta=0$) or "no real roots" (need $\Delta<0$).
5. Writing $k^2>36$ as $-6<k<6$. Correct: $k<-6$ or $k>6$, because the square is larger than $36$ for large positive and large negative $k$.
6. Sign slip in the discriminant: using $b^2+4ac$ or missing the minus sign when $b$ is negative. Correct: $\Delta=(-4)^2-4(1)(3)=16-12=4$.
7. Dividing by $a$ incorrectly when solving $a(x-h)^2+k=0$: writing $(x-h)^2=\frac{k}{a}$ instead of $-\frac{k}{a}$.
8. Forgetting the $\pm$ sign when taking square roots during the solution: $x=-2\pm\frac{\sqrt6}{2}$, not just one root.

## Self-check quiz

1. Write $x^2+6x+2$ in the form $(x+h)^2+k$.
2. Write $3x^2-12x+5$ in the form $a(x-h)^2+k$ and state the minimum value.
3. Solve $x^2-8x+3=0$ by completing the square, giving exact answers.
4. Find the values of $k$ for which $x^2+4x+k=0$ has no real roots.
5. Find the value of $k$ for which $x^2+kx+16=0$ has a repeated root.
6. Show that $2x^2+4x+5>0$ for all real $x$.
7. Find the coordinates of the turning point of $y=x^2-5x+2$.
8. Determine whether the line $y=2x+5$ meets the curve $y=x^2+1$. Justify your answer.

```youtube
id: bURDMR3JiFI
title: A-Level Maths: B3-08 [Quadratics: Introducing Completing the Square with the form x^2 + bx + c]
channel: TLMaths
```

```youtube
id: PUo0zoEdHl8
title: A-Level Maths: B3-17 [Quadratics: Using the Discriminant to Find How Many Roots a Quadratic Has]
channel: TLMaths
```

## Self-check answers

1. $(x+3)^2-9+2=(x+3)^2-7$. (M1 A1)
2. $3(x^2-4x)+5=3\left[(x-2)^2-4\right]+5=3(x-2)^2-7$; minimum value $-7$ at $x=2$. (M1 A1 A1)
3. $(x-4)^2-16+3=0$, so $(x-4)^2=13$ and $x=4\pm\sqrt{13}$. (M1 A1 A1)
4. No real roots need $\Delta<0$: $16-4k<0$, so $k>4$. (M1 A1)
5. Repeated root needs $\Delta=0$: $k^2-64=0$, so $k=8$ or $k=-8$. (M1 A1 A1)
6. $2(x^2+2x)+5=2\left[(x+1)^2-1\right]+5=2(x+1)^2+3$. Since $2(x+1)^2\ge0$, the expression is at least $3>0$. (M1 A1 A1)
7. $x^2-5x+2=\left(x-\frac52\right)^2-\frac{25}{4}+2=\left(x-\frac52\right)^2-\frac{17}{4}$. Turning point $\left(\frac52,-\frac{17}{4}\right)$. (M1 A1 A1)
8. Meeting needs $x^2+1=2x+5$, so $x^2-2x-4=0$. Its discriminant is $4+16=20>0$, so there are two real intersections, so the line does meet the curve. The claim is false. (M1 A1 A1)
