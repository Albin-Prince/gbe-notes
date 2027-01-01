**Specification:** OCR A Level Mathematics A H240 — 1.02d Quadratic functions and the discriminant (Algebra and functions).

## What you need to know

A **quadratic function** is a function of the form $f(x)=ax^2+bx+c$ with $a\neq0$. Its graph is a **parabola**: a U-shaped curve when $a>0$, and an upside-down U when $a<0$. The **discriminant** is the single number $\Delta=b^2-4ac$ taken from the quadratic formula. It tells you, without solving the equation, how many real roots $ax^2+bx+c=0$ has, which is the same as asking how many times the graph crosses the $x$-axis.

**Analogy:** the discriminant is a quick "yes/no gauge" for a quadratic, like checking the weather forecast before leaving the house. You do not need the full solution; the sign of one number ($>0$, $=0$, $<0$) tells you whether there will be two, one or no crossings.

### 1. The quadratic formula and the discriminant

The solutions of $ax^2+bx+c=0$ are

$$x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}.$$

The part under the square root, $\Delta=b^2-4ac$, is the **discriminant**.

1. **$\Delta>0$:** $\sqrt{\Delta}$ is a real positive number, giving two different real roots: the graph crosses the $x$-axis twice.
2. **$\Delta=0$:** the $\pm\sqrt{0}$ term vanishes, giving one **repeated root** $x=-\dfrac{b}{2a}$: the graph touches the $x$-axis at its vertex (it is a tangent to the axis).
3. **$\Delta<0$:** $\Delta$ has no real square root, so there are no real roots: the graph does not meet the $x$-axis (it lies entirely above or entirely below it).

### 2. How to use the discriminant

1. Write the equation in the form $ax^2+bx+c=0$ first. Expand brackets and move all terms to one side before identifying $a,b,c$.
2. Identify $a$, $b$ and $c$ carefully, including signs.
3. Substitute into $\Delta=b^2-4ac$.
4. Interpret: state two roots, one repeated root, or no real roots — and, if asked, say what that means for the graph.

Worked example: for $2x^2-5x+1=0$, $\Delta=(-5)^2-4(2)(1)=25-8=17>0$, so two distinct real roots.

Worked example: find $k$ so that $x^2+kx+9=0$ has equal roots. Equal roots need $\Delta=0$: $k^2-4(1)(9)=0$, $k^2=36$, $k=\pm6$.

### 3. Finding unknowns from the number of roots

Questions often give the number of roots and ask for a constant in the equation:

1. Write down the condition on the discriminant ($>0$, $=0$, or $<0$).
2. Substitute the coefficients into $\Delta$; treat the unknown constant as part of $b$ or $c$.
3. Solve the resulting equation or inequality in that constant.
4. State all allowed values (remember $\pm$ when solving $k^2=36$), and give the answer in the required form.

Example: find the range of $m$ for which $x^2+mx+4=0$ has no real roots. Need $\Delta<0$: $m^2-16<0$, so $-4<m<4$.

### 4. The discriminant and intersections of graphs

- A line and a parabola are solved together by substitution into one quadratic. The discriminant of that quadratic equals the number of intersection points: two, one (tangent) or none.
- A quadratic function and the $x$-axis: "the function is always positive" means $a>0$ and $\Delta<0$.
- If $\Delta$ is a perfect square (and $a,b,c$ are integers), the roots are rational; otherwise they are irrational surds. This is useful in "show the roots are irrational" questions.

### 5. Shifting the roots and completing the square (link)

- The two roots are symmetric about the vertical line $x=-\frac{b}{2a}$, the line of symmetry.
- When $\Delta=0$ the repeated root sits exactly on that line; the vertex is $\left(-\frac{b}{2a}, c-\frac{b^2}{4a}\right)$.
- Completing the square $a(x+p)^2+q$ makes the same facts visible: $q$ tells you whether the graph is above or below the axis.

### 6. Quadratic models

When a quadratic models a real situation (for example height of a ball against time), the discriminant tells you whether the model predicts that a certain level is reached (two times, one time, or never). A negative discriminant means the model says the event does not happen.

## Key terms

| Term | Meaning |
| --- | --- |
| Quadratic function | A function of the form $ax^2+bx+c$ with $a\neq0$; its graph is a parabola |
| Parabola | The U-shaped (or inverted U) curve that is the graph of a quadratic |
| Root | A value of $x$ that makes $f(x)=0$, the point where the graph meets the $x$-axis |
| Discriminant | $\Delta=b^2-4ac$, the value that tells you how many real roots there are |
| Repeated root | The single root when $\Delta=0$; the graph touches the axis at that point |
| Real roots | Roots that are real numbers (not the square root of a negative number) |
| Line of symmetry | The vertical line through the vertex, $x=-\frac{b}{2a}$ |
| Vertex | The highest or lowest point on the parabola |

## Worked examples

### Example 1: the number of roots (2 marks)

Find the discriminant of $3x^2-4x+5=0$ and state the number of real roots.

1. $\Delta=(-4)^2-4(3)(5)=16-60=-44$ (M1).
2. $\Delta<0$, so there are no real roots (A1).

### Example 2: finding a constant (3 marks)

The equation $x^2+2px+3p=0$ has two distinct real roots, where $p$ is a positive constant. Find the possible values of $p$.

1. Need $\Delta>0$: $(2p)^2-4(1)(3p)>0$ (M1).
2. $4p^2-12p>0$, so $4p(p-3)>0$ (M1).
3. For $p>0$ this gives $p>3$ (A1).

### Example 3: line and curve (3 marks)

Show that the line $y=2x+5$ is a tangent to the curve $y=x^2+4x+6$ and find the point of contact.

1. Substitute: $x^2+4x+6=2x+5$, so $x^2+2x+1=0$ (M1).
2. $\Delta=2^2-4(1)(1)=0$, so the line touches the curve at one point: it is a tangent (M1).
3. $(x+1)^2=0$, so $x=-1$ and $y=3$: point $(-1,3)$ (A1).

### Example 4: completing the square (2 marks)

Write $x^2+6x-7$ in the form $(x+p)^2+q$ and state the minimum value of the function.

1. Complete the square: $x^2+6x-7=(x+3)^2-9-7=(x+3)^2-16$ (M1).
2. The minimum value is $-16$, at $x=-3$ (A1).

## Exam technique and mark-scheme wording

- "Find the discriminant" means write the value of $b^2-4ac$; "hence state the number of real roots" needs a sentence linking the sign to the answer.
- "Show that the equation has no real roots" needs a computed discriminant that is negative, not just a claim.
- For a condition like "has real roots", use $\Delta\ge0$; for "has two distinct real roots", use $\Delta>0$; for "equal roots" or "is a tangent", use $\Delta=0$.
- "Find the value of $k$" normally expects both values; if the question says "$k>0$", use that to select one.
- "Show the roots are irrational" needs the discriminant to be positive but not a square.
- Check that you have expanded brackets and collected terms before reading off $a,b,c$.

## Common examiner mistakes

1. Using the wrong sign for $b$: writing $b^2-4ac$ with $b=-5$ as $-25$. Correct: $(-5)^2=25$.
2. Forgetting to move everything to one side before computing the discriminant: for $x^2=3x+4$ using $a=1,b=3,c=4$. Correct: $x^2-3x-4=0$, so $a=1,b=-3,c=-4$.
3. Thinking $\Delta<0$ means one root. Correct: $\Delta<0$ means none; $\Delta=0$ means one repeated root.
4. Writing $\Delta=0$ as "no roots". Correct: $\Delta=0$ is one repeated root.
5. Losing the $\pm$ when solving $k^2=36$. Correct: $k=\pm6$.
6. Confusing "has real roots" ($\Delta\ge0$) with "has two distinct real roots" ($\Delta>0$).
7. For a line–curve intersection, forgetting to find the $y$-coordinate of the point of contact.
8. Claiming $x^2+4x+6$ can be zero. Correct: its discriminant is $16-24=-8<0$, so it is always positive.

## Self-check quiz

1. Find the discriminant of $x^2-7x+12$.
2. State how many real roots $2x^2+3x+4=0$ has.
3. Find the values of $k$ for which $x^2+kx+16=0$ has equal roots.
4. The equation $x^2+ax+2=0$ has two distinct real roots. Find the possible values of $a$.
5. Show that $x^2+4x+6$ is always positive.
6. The line $y=2x-1$ is a tangent to the curve $y=x^2-2x+3$. Show this and find the point of contact.
7. For $x^2-6x+5=0$, find the roots and use them to write the equation in the form $(x-p)(x-q)=0$.
8. Explain what a positive discriminant that is not a square tells you about the roots.

```youtube
id: PUo0zoEdHl8
title: A-Level Maths: B3-17 [Quadratics: Using the Discriminant to Find How Many Roots a Quadratic Has]
channel: TLMaths
```

## Self-check answers

1. $\Delta=(-7)^2-4(1)(12)=49-48=1$ (M1, A1).
2. $\Delta=9-32=-23<0$, so no real roots (M1, A1).
3. $k^2-64=0$, so $k=\pm8$ (M1, A1).
4. $a^2-8>0$, so $a<-\sqrt8$ or $a>\sqrt8$, i.e. $a<-2\sqrt2$ or $a>2\sqrt2$ (M1, A1, A1).
5. $\Delta=16-24=-8<0$ and $a=1>0$, so the graph never crosses the axis and lies above it (M1, A1).
6. $x^2-2x+3=2x-1$ gives $x^2-4x+4=0$ (M1). $\Delta=16-16=0$, so the line is a tangent (M1). $(x-2)^2=0$, so $x=2$ and $y=3$: point $(2,3)$ (A1).
7. $(x-1)(x-5)=0$, roots $1,5$ (M1, A1).
8. $\Delta>0$ gives two distinct real roots and, being non-square, they are irrational surds (M1, A1).
