**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, I4.

## What you need to know

A **second-order linear differential equation** contains $\frac{d^2y}{dx^2}$, $\frac{dy}{dx}$ and $y$, each to the first power. An equation is **homogeneous** when the right-hand side is zero:

$$a\frac{d^2y}{dx^2}+b\frac{dy}{dx}+cy=0$$

where $a$, $b$ and $c$ are constants with $a\ne0$. Its solutions always contain **two** arbitrary constants, because solving needs two integrations and each gives a constant.

**Analogy:** a pendulum swinging with no push and a little drag. Its motion is a sum of two "natural motions", each shaped like an exponential and fixed by the equation itself. The two constants only choose how much of each motion you start with.

### 1. Why we try $y=e^{mx}$

If $y=e^{mx}$, then $\frac{dy}{dx}=me^{mx}$ and $\frac{d^2y}{dx^2}=m^2e^{mx}$. Substitute into $ay''+by'+cy=0$:

$$e^{mx}\left(am^2+bm+c\right)=0.$$

Because $e^{mx}$ is never zero, the equation holds exactly when

$$am^2+bm+c=0.$$

This quadratic is the **auxiliary equation** (or characteristic equation). Its roots decide the shape of every solution:

| Roots of the auxiliary equation | Form of the complementary function $y_c$ | Name |
| --- | --- | --- |
| Two distinct real roots $m_1,m_2$ | $y_c=Ae^{m_1x}+Be^{m_2x}$ | distinct real roots |
| One repeated real root $m$ | $y_c=(A+Bx)e^{mx}$ | repeated root |
| Complex roots $\alpha\pm\beta i$ | $y_c=e^{\alpha x}(A\cos\beta x+B\sin\beta x)$ | complex roots |
| Pure imaginary roots $\pm\beta i$ (so $\alpha=0$) | $y_c=A\cos\beta x+B\sin\beta x$ | sine and cosine |

Here $A$ and $B$ are arbitrary constants. If the coefficient of $y''$ is not $1$, divide the whole equation by $a$ first (or use $a m^2+bm+c=0$ directly).

### 2. Where the three forms come from

1. **Distinct real roots:** $e^{m_1x}$ and $e^{m_2x}$ each solve the equation, and neither is a multiple of the other. Any combination $Ae^{m_1x}+Be^{m_2x}$ solves it because the equation is linear.
2. **Repeated root $m$:** one solution is $e^{mx}$. The second, $xe^{mx}$, solves the equation too (check by substituting). So $y=(A+Bx)e^{mx}$.
3. **Complex roots $\alpha\pm\beta i$:** the algebra gives complex solutions $e^{(\alpha+\beta i)x}$. Using $e^{i\theta}=\cos\theta+i\sin\theta$, these are $e^{\alpha x}(\cos\beta x+i\sin\beta x)$ and its conjugate. Real combinations of them give $e^{\alpha x}(A\cos\beta x+B\sin\beta x)$.

Always check a constant in the answer: for a homogeneous equation, $y=0$ is never the general solution because there are arbitrary constants.

### 3. Numbered method

1. Write the equation in the form $ay''+by'+cy=0$ (divide by $a$ if it helps).
2. Write the auxiliary equation $am^2+bm+c=0$.
3. Solve it: factorise, use the quadratic formula, or complete the square.
4. Choose the correct form of $y$ from the table above.
5. If initial or boundary conditions are given, differentiate $y$ and substitute both conditions to find $A$ and $B$.
6. Check the particular solution where possible by substituting $x=0$.

### 4. Initial conditions

Two conditions are needed for a second-order equation: normally $y(0)$ and $y'(0)$ (initial conditions), or values at two points (boundary conditions). Substitute into $y$ first, then into $\frac{dy}{dx}$, and solve the two simultaneous equations for $A$ and $B$.

## Key terms

| Term | Meaning |
| --- | --- |
| Second-order | The highest derivative is $\frac{d^2y}{dx^2}$. |
| Linear | $y$, $\frac{dy}{dx}$ and $\frac{d^2y}{dx^2}$ appear to the first power only, never multiplied together. |
| Homogeneous | Right-hand side is zero: $ay''+by'+cy=0$. |
| Constant coefficients | $a$, $b$, $c$ are numbers, not functions of $x$. |
| Auxiliary equation | The quadratic $am^2+bm+c=0$ got by putting $y=e^{mx}$. |
| Characteristic equation | Another name for the auxiliary equation. |
| Complementary function | The general solution of the homogeneous equation, with constants $A$ and $B$. |
| General solution | The full set of solutions of the homogeneous equation in this note. |
| Particular solution | A solution with $A$ and $B$ fixed by conditions. |
| Discriminant | $b^2-4ac$ of the auxiliary equation; its sign chooses the form of the solution. |
| Linearly independent | Two solutions that are not constant multiples of each other, such as $e^{mx}$ and $xe^{mx}$. |
| Initial conditions | Values such as $y(0)$ and $y'(0)$ used to find $A$ and $B$. |

## Worked examples

### Example 1: distinct real roots with initial conditions (7 marks)

Solve $\frac{d^2y}{dx^2}-3\frac{dy}{dx}+2y=0$ with $y(0)=1$ and $y'(0)=0$.

1. Auxiliary equation: $m^2-3m+2=0$, so $(m-1)(m-2)=0$ and $m=1,2$ (M1, A1).
2. General solution: $y=Ae^{x}+Be^{2x}$ (A1, with $A$, $B$ arbitrary).
3. $y(0)=1$: $A+B=1$ (M1).
4. Differentiate: $y'=Ae^{x}+2Be^{2x}$. $y'(0)=0$: $A+2B=0$ (M1).
5. Subtract: $B=-1$, then $A=2$ (A1).
6. Particular solution: $y=2e^{x}-e^{2x}$ (A1). Check: $y(0)=2-1=1$, $y'(0)=2-2=0$.

### Example 2: repeated root with initial conditions (6 marks)

Solve $y''+4y'+4y=0$ with $y(0)=1$ and $y'(0)=0$.

1. Auxiliary equation: $m^2+4m+4=0$, so $(m+2)^2=0$, $m=-2$ repeated (M1, A1).
2. Repeated root: $y=(A+Bx)e^{-2x}$ (A1).
3. $y(0)=1$: $A=1$ (M1).
4. Differentiate: $y'=Be^{-2x}-2(A+Bx)e^{-2x}$. At $x=0$: $B-2A=0$, so $B=2$ (M1).
5. Particular solution: $y=(1+2x)e^{-2x}$ (A1). Check: $y(0)=1$, $y'(0)=2-2=0$.

### Example 3: complex roots with initial conditions (6 marks)

Solve $y''-2y'+5y=0$ with $y(0)=1$ and $y'(0)=4$.

1. Auxiliary equation: $m^2-2m+5=0$ (M1).
2. Quadratic formula: $m=\frac{2\pm\sqrt{-16}}{2}=\frac{2\pm4i}{2}=1\pm2i$. So $\alpha=1$, $\beta=2$ (M1, A1).
3. Complex roots: $y=e^{x}(A\cos2x+B\sin2x)$ (A1).
4. $y(0)=1$: $A=1$ (M1).
5. Differentiate: $y'=e^{x}(A\cos2x+B\sin2x)+e^{x}(-2A\sin2x+2B\cos2x)$. At $x=0$: $A+2B=4$, so $1+2B=4$ and $B=\frac32$ (M1).
6. Particular solution: $y=e^{x}\left(\cos2x+\frac32\sin2x\right)$ (A1). Check: $y'(0)=1+2\cdot\frac32=4$.

### Example 4: pure imaginary roots (5 marks)

Solve $y''+9y=0$ with $y(0)=2$ and $y'(0)=3$.

1. Auxiliary equation: $m^2+9=0$, so $m=\pm3i$: $\alpha=0$, $\beta=3$ (M1, A1).
2. General solution: $y=A\cos3x+B\sin3x$ (A1).
3. $y(0)=2$: $A=2$. $y'=-3A\sin3x+3B\cos3x$, so $y'(0)=3B=3$, $B=1$ (M1).
4. Particular solution: $y=2\cos3x+\sin3x$ (A1). Check: $y(0)=2$ and $y'(0)=3$.

## Exam technique and mark-scheme wording

- **"Find the general solution"**: write the auxiliary equation, solve it fully, then state the correct case. A mark is given for naming the correct form of the complementary function.
- **"Given that $y(0)=\dots$ and $\frac{dy}{dx}(0)=\dots$"**: differentiate the general solution carefully (product rule in the repeated-root case; chain rule in the complex case) and solve two equations in $A$ and $B$.
- Show the discriminant or the roots; "complex roots $1\pm2i$, so $y=e^x(A\cos2x+B\sin2x)$" earns method and accuracy marks.
- If the equation is $a y''+by'+cy=0$ with $a\ne1$, you may divide by $a$ or write $am^2+bm+c=0$; both are accepted.
- **"Show that $y=\dots$ is a solution"**: differentiate twice and substitute; an identity is the required conclusion.
- **"State the form of the solution"**: only the form with $A$ and $B$ is needed; no constants are found.
- Do not write "the solution is $Ae^x+Be^{2x}+C$": a homogeneous second-order equation has exactly two constants.

## Common examiner mistakes

1. Using $(A+Bx)e^{mx}$ when the roots are distinct. Correct: distinct roots give $Ae^{m_1x}+Be^{m_2x}$.
2. Forgetting the $x$ in the repeated-root case, writing $(A+B)e^{mx}$. Correct: $(A+Bx)e^{mx}$.
3. Leaving out the $e^{\alpha x}$ factor when roots are complex. Correct: $e^{\alpha x}(A\cos\beta x+B\sin\beta x)$.
4. Using $\sin$ and $\cos$ with the wrong frequency: for roots $1\pm2i$ the frequency is $\beta=2$, giving $\cos2x$ and $\sin2x$ (not $\cos x$).
5. Differentiating $(A+Bx)e^{mx}$ as $Be^{mx}$ only. Correct: use the product rule, $Be^{mx}+m(A+Bx)e^{mx}$.
6. Forgetting to divide the whole equation by $a$ when solving $2y''+y'-y=0$: the auxiliary equation is $2m^2+m-1=0$, not $m^2+m-1=0$ (or use the correct quadratic and divide by $2$).
7. Adding a third constant, or treating $A$ and $B$ as fixed too early. Correct: two constants only; find them from two conditions.
8. Making a sign error in $y'$ with complex roots: at $x=0$, $y'=e^{\alpha x}(\alpha A+\beta B)$.

## Self-check quiz

1. State the general solution of $y''-5y'+6y=0$.
2. State the general solution of $y''+6y'+9y=0$.
3. State the general solution of $y''+2y'+5y=0$.
4. Solve $y''-y=0$ with $y(0)=4$ and $y'(0)=2$.
5. Solve $y''+4y=0$ with $y(0)=0$ and $y'(0)=4$.
6. Solve $y''+4y'+3y=0$ with $y(0)=1$ and $y'(0)=-1$.
7. Solve $y''-6y'+9y=0$ with $y(0)=2$ and $y'(0)=0$.
8. Find the positive value of $k$ for which $y''+ky'+4y=0$ has a repeated root.

```youtube
id: 8C6UsQkPkpA
title: A-Level Further Maths I4-03 2nd Order Differential Equations: The Auxiliary Equation
channel: TLMaths
```

## Self-check answers

1. $m^2-5m+6=(m-2)(m-3)=0$, so $y=Ae^{2x}+Be^{3x}$. (M1, A1)
2. $m^2+6m+9=(m+3)^2=0$, repeated root $-3$, so $y=(A+Bx)e^{-3x}$. (M1, A1)
3. $m^2+2m+5=0$ gives $m=-1\pm2i$, so $y=e^{-x}(A\cos2x+B\sin2x)$. (M1, A1)
4. $m=\pm1$: $y=Ae^{x}+Be^{-x}$. $A+B=4$ and $A-B=2$, so $A=3$, $B=1$: $y=3e^{x}+e^{-x}$. (M1, A1, A1)
5. $m=\pm2i$: $y=A\cos2x+B\sin2x$. $A=0$; $y'(0)=2B=4$, so $B=2$: $y=2\sin2x$. (M1, A1, A1)
6. $m^2+4m+3=(m+1)(m+3)=0$: $y=Ae^{-x}+Be^{-3x}$. $A+B=1$; $y'(0)=-A-3B=-1$. From $A=1-B$: $-(1-B)-3B=-1$, so $-2B=0$, $B=0$, $A=1$: $y=e^{-x}$. (M1, A1, A1)
7. $m^2-6m+9=(m-3)^2=0$: $y=(A+Bx)e^{3x}$. $A=2$; $y'=e^{3x}(B+3(A+Bx))$, so at $x=0$, $B+6=0$, $B=-6$: $y=(2-6x)e^{3x}$. (M1, A1, A1)
8. Repeated root when the discriminant is zero: $k^2-4(1)(4)=0$, $k^2=16$, so $k=4$ (positive value). (M1, A1)
