**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D14.

## What you need to know

**Analogy:** The discriminant is a bouncer checking every $x$ at the door. For a given output $y$ to be allowed, the rearranged equation in $x$ must have a real solution; the discriminant tells you exactly which $y$-values pass.

A **quadratic equation** $Ax^2+Bx+C=0$ (with $A\ne 0$) has real solutions exactly when its **discriminant** is not negative:
$$ \Delta=B^2-4AC\ge 0. $$
If $\Delta=0$, the equation has one repeated root $x=-\dfrac{B}{2A}$. That single value is where a maximum or minimum occurs.

### 1. The range of a rational function by the discriminant
For
$$ y=\frac{ax^2+bx+c}{dx^2+ex+f}, $$
multiply both sides by the denominator:
$$ y(dx^2+ex+f)=ax^2+bx+c. $$
Collect the terms:
$$ (dy-a)x^2+(ey-b)x+(fy-c)=0. $$
This is a quadratic in $x$, with coefficients depending on $y$. An output $y$ is in the **range** if and only if some real $x$ produces it.

### 2. Method
1. Rearrange to $(dy-a)x^2+(ey-b)x+(fy-c)=0$.
2. Check the case $dy-a=0$, that is $y=\dfrac{a}{d}$. Then $x^2$ disappears: if the equation left is linear it gives one valid $x$; if it is a non-zero constant it gives none, so that $y$ is excluded.
3. For $dy-a\ne0$, require $\Delta\ge0$:
$$ (ey-b)^2-4(dy-a)(fy-c)\ge0. $$
4. Simplify this to a quadratic inequality in $y$ and solve it, using the critical values where $\Delta=0$.
5. Check the domain: reject any boundary value whose $x$ is excluded (a zero of the denominator).
6. At an endpoint of the range, $\Delta=0$ and the repeated root is $x=-\dfrac{ey-b}{2(dy-a)}$. Give this $x$ for the **stationary point**.

For a function with the numerator degree lower than the denominator (such as $y=\dfrac{x+3}{x^2+1}$), the same method works: check $y=0$ separately, then use the discriminant.

### 3. What the algebra means
- $\Delta\ge0$ for a value of $y$: the horizontal line at that height meets the curve.
- $\Delta<0$: the line misses the curve, so $y$ is not in the range.
- $\Delta=0$: the line touches the curve. That touching point is a stationary point, and its height is an endpoint of the range.
- So the **stationary values of $y$ are the endpoints of the range**, and no calculus is needed.

### 4. Checking the answer
Differentiate, or evaluate $y$ at the stationary $x$-values, to check. A sketch of the branch also shows whether the range is closed (value attained, $\le$ or $\ge$) or open (value not attained, $<$ or $>$; an asymptote value is never attained).

## Key terms

| Term | Meaning |
| --- | --- |
| Range | The set of values the function takes. |
| Discriminant | $\Delta=B^2-4AC$ for the quadratic $Ax^2+Bx+C=0$. |
| Real root | A solution of an equation that is a real number. |
| Repeated root | The single root that occurs when $\Delta=0$, at $x=-\dfrac{B}{2A}$. |
| Stationary point | A point where the gradient is zero; here the maximum or minimum of a branch. |
| Stationary value | The $y$-value at a stationary point. |
| Rational function | A function written as one polynomial over another. |
| Domain restriction | A value of $x$ where the function is undefined, such as a zero of the denominator. |
| Closed endpoint | A range endpoint that the function reaches; write $\le$ or $\ge$. |
| Open endpoint | A range endpoint that the function approaches but never reaches; write $<$ or $>$. |
| Sign of a quadratic | The sign of $Ay^2+By+C$ between and outside its roots. |
| Method of quadratic theory | Finding ranges and stationary values by requiring $\Delta\ge0$. |

## Worked examples

### Example 1 (4 marks)
Find the range of $y=\dfrac{x^2+1}{x}$ for $x\ne0$, and the coordinates of its stationary points.

1. Multiply by $x$: $yx=x^2+1$, so $x^2-yx+1=0$ (M1).
2. This quadratic in $x$ has $A=1$, $B=-y$, $C=1$. Real $x$ needs $\Delta\ge0$ (M1):
$$ y^2-4\ge0 \quad\Rightarrow\quad y\le-2 \text{ or } y\ge2. $$
3. At $y=2$: $x^2-2x+1=(x-1)^2=0$, so $x=1$ (A1).
4. At $y=-2$: $x^2+2x+1=(x+1)^2=0$, so $x=-1$.
5. The range is $y\le-2$ or $y\ge2$. The minimum point is $(1,2)$ and the maximum point of the left branch is $(-1,-2)$ (A1).
Check with calculus: $\dfrac{dy}{dx}=1-\dfrac1{x^2}=0$ gives $x=\pm1$, and $y(1)=2$, $y(-1)=-2$.

### Example 2 (7 marks)
Find the range of $y=\dfrac{2x^2+3x+2}{x^2+1}$ and the coordinates of its stationary points.

1. Multiply by the denominator: $y(x^2+1)=2x^2+3x+2$ (M1).
2. Rearrange: $(y-2)x^2-3x+(y-2)=0$ (M1).
3. Case $y=2$: $-3x=0$, so $x=0$, a valid value. So $y=2$ is in the range.
4. Case $y\ne2$: real $x$ needs $\Delta\ge0$:
$$ (-3)^2-4(y-2)(y-2)\ge0 \quad\Rightarrow\quad 9-4(y-2)^2\ge0 $$
(M1), so $(y-2)^2\le\dfrac94$, giving $-\dfrac32\le y-2\le\dfrac32$.
5. Hence $\dfrac12\le y\le\dfrac72$ (A1).
6. At an endpoint $\Delta=0$, so the root is repeated and $x=-\dfrac{B}{2A}=\dfrac{3}{2(y-2)}$.
At $y=\dfrac72$: $x=\dfrac{3}{2(3/2)}=1$, giving the point $\left(1,\dfrac72\right)$ (M1).
At $y=\dfrac12$: $x=\dfrac{3}{2(-3/2)}=-1$, giving the point $\left(-1,\dfrac12\right)$ (A1).
7. The range is $\dfrac12\le y\le\dfrac72$; maximum $\left(1,\dfrac72\right)$, minimum $\left(-1,\dfrac12\right)$ (A1).
Check: $y(1)=\dfrac{2+3+2}{2}=\dfrac72$ and $y(-1)=\dfrac{2-3+2}{2}=\dfrac12$.

### Example 3 (6 marks)
Find the range of $y=\dfrac{x^2-2x+5}{x^2+1}$.

1. $y(x^2+1)=x^2-2x+5$, so $(y-1)x^2+2x+(y-5)=0$ (M1).
2. Case $y=1$: $2x-4=0$, so $x=2$, valid.
3. For $y\ne1$, $\Delta\ge0$:
$$ 2^2-4(y-1)(y-5)\ge0 \quad\Rightarrow\quad 1-(y-1)(y-5)\ge0 $$
(M1), so $y^2-6y+5\le1$, that is $y^2-6y+4\le0$.
4. The roots of $y^2-6y+4=0$ are
$$ y=\frac{6\pm\sqrt{36-16}}{2}=3\pm\sqrt5. $$
(M1 for the formula, A1 for the roots)
5. Since the coefficient of $y^2$ is positive, the inequality holds between the roots: $3-\sqrt5\le y\le3+\sqrt5$ (A1).
6. At the endpoints the root is repeated: $x=-\dfrac{B}{2A}=-\dfrac{2}{2(y-1)}=-\dfrac{1}{y-1}$.
At $y=3-\sqrt5$: $x=-\dfrac{1}{2-\sqrt5}=\dfrac{1}{\sqrt5-2}=\sqrt5+2$, the minimum point $(2+\sqrt5,\;3-\sqrt5)$ (A1).
At $y=3+\sqrt5$: $x=-\dfrac{1}{2+\sqrt5}=\dfrac{1}{-(\sqrt5-2)}=2-\sqrt5$, the maximum point $(2-\sqrt5,\;3+\sqrt5)$.
The range is $3-\sqrt5\le y\le3+\sqrt5$ (about $0.76\le y\le5.24$).

### Example 4 (5 marks)
Find the range of $y=\dfrac{x+3}{x^2+1}$.

1. $y(x^2+1)=x+3$, so $yx^2-x+(y-3)=0$ (M1).
2. Case $y=0$: $-x-3=0$, so $x=-3$, valid. So $0$ is in the range.
3. For $y\ne0$, $\Delta\ge0$:
$$ 1-4y(y-3)\ge0 \quad\Rightarrow\quad 4y^2-12y-1\le0 $$
(M1).
4. The roots are $y=\dfrac{12\pm\sqrt{144+16}}{8}=\dfrac{12\pm4\sqrt{10}}{8}=\dfrac{3\pm\sqrt{10}}{2}$ (M1A1).
5. The range is $\dfrac{3-\sqrt{10}}{2}\le y\le\dfrac{3+\sqrt{10}}{2}$ (about $-0.08\le y\le3.08$) (A1).
6. At the endpoints, $x=-\dfrac{B}{2A}=\dfrac{1}{2y}$. For $y=\dfrac{3+\sqrt{10}}{2}$, $x=\dfrac{1}{3+\sqrt{10}}=\sqrt{10}-3$, the maximum. For $y=\dfrac{3-\sqrt{10}}{2}$, $x=\dfrac{1}{3-\sqrt{10}}=-(3+\sqrt{10})$, the minimum.

## Exam technique and mark-scheme wording

- The first mark is usually for multiplying up and collecting the quadratic in $x$: write it explicitly as $(dy-a)x^2+(ey-b)x+(fy-c)=0$.
- The second is for "$\Delta\ge0$ for real $x$". Write the condition, not just the formula.
- Always treat the case $dy-a=0$ in words: "When $y=2$ the equation becomes $-3x=0$, so $x=0$ and $y=2$ is in the range." Missing this case loses a mark.
- An endpoint is where $\Delta=0$: state "the root is repeated" and use $x=\dfrac{-B}{2A}$ to find the stationary point.
- Give the range with correct type of inequality: $\le$ when the endpoint is attained ($\Delta=0$ gives a real repeating root), $<$ when it is an asymptote value that is never reached.
- For an exact answer give surds: $3\pm\sqrt5$, not $5.24$ and $0.76$, unless decimals are requested.
- AO2 marks come from explaining why $\Delta\ge0$ means $y$ is in the range; AO3 marks from checking the domain.

## Common examiner mistakes

1. Forgetting the case $dy-a=0$, where the rearranged equation is not a quadratic. Treat it separately.
2. Using $dy-a$ as the coefficient of $x$ instead of $x^2$: collect carefully as $(dy-a)x^2+(ey-b)x+(fy-c)$.
3. Writing the range as the region where $\Delta\le0$. It is $\Delta\ge0$ for real $x$.
4. Solving the quadratic in $y$ but giving the values outside the roots as the range; check the sign: if the $y^2$ coefficient is positive, the inequality holds between the roots.
5. Quoting an excluded value (a zero of the denominator, or $x\ne0$) as a stationary point without checking the $x$ found is in the domain.
6. Using $x=2a$ instead of $x=-\dfrac{B}{2A}$ for the repeated root.
7. Presenting decimal approximations when exact surd values are expected.
8. Mixing up $x$ and $y$: the range is a set of $y$-values; stationary points are written as coordinates $(x,y)$.

## Self-check quiz

1. Use quadratic theory to find the range of $y=\dfrac{x^2+1}{x^2+3}$. State the stationary point.
2. Find the range of $y=\dfrac{x^2+3}{x^2-1}$ and the stationary point of its middle branch.
3. Find the range of $y=\dfrac{x+1}{x-2}$ for $x\ne2$.
4. Find the range of $y=\dfrac{2x^2+1}{x^2+1}$. Explain why $y=2$ is not in the range.
5. Find the range of $y=\dfrac{3x^2+1}{x^2+1}$ and the stationary point.
6. Find the range of $y=\dfrac{x^2+2x+2}{x^2+2}$ and the stationary points.
7. For $y=\dfrac{x^2+1}{x}$ with $x\ne0$, explain why $y=0$ is not in the range.
8. At the endpoints of the range of $y=\dfrac{2x^2+3x+2}{x^2+1}$, show that the value of $x$ is given by $x=\dfrac{3}{2(y-2)}$ and evaluate it at $y=\dfrac72$.

```youtube
id: K7ELRsNLUVs
title: AQA A-Level Further Maths D14-01 Discriminants: Finding the Range of a Rational Function
channel: TLMaths
```

```youtube
id: VMBuD1lPAxY
title: AQA A-Level Further Maths D14-02 Discriminants: Stationary Points of y = (x^2-4)/(x^2+4x+6)
channel: TLMaths
```

## Self-check answers

1. $y(x^2+3)=x^2+1$, so $(y-1)x^2=1-3y$, giving $x^2=\dfrac{1-3y}{y-1}$. This is non-negative when $\dfrac13\le y<1$. Range $\dfrac13\le y<1$; minimum at $x=0$, the point $\left(0,\dfrac13\right)$. (M1 for rearranging, A1 range, B1 point)
2. $y(x^2-1)=x^2+3$, so $(y-1)x^2=y+3$ and $x^2=\dfrac{y+3}{y-1}$. Non-negative when $y\le-3$ or $y>1$. Range $y\le-3$ or $y>1$. At $y=-3$, $x=0$: stationary point $(0,-3)$. (M1, A1, A1)
3. $y(x-2)=x+1$, so $(y-1)x=2y+1$. For $y\ne1$, $x=\dfrac{2y+1}{y-1}$ exists. For $y=1$ the equation gives $0=3$, impossible. Range: all real $y$ except $y=1$. (M1 rearranging, A1 exclusion)
4. $y(x^2+1)=2x^2+1$, so $(y-2)x^2=1-y$ and $x^2=\dfrac{1-y}{y-2}$. This is non-negative for $1\le y<2$. At $y=2$ the equation gives $0=-1$, impossible, so $y=2$ is not attained (it is the horizontal asymptote). Range $1\le y<2$; minimum $(0,1)$. (M1, A1 range, E1 exclusion)
5. $y(x^2+1)=3x^2+1$, so $(y-3)x^2=1-y$ and $x^2=\dfrac{1-y}{y-3}$. Non-negative for $1\le y<3$. Range $1\le y<3$; stationary point $(0,1)$ (minimum). (M1, A1, B1)
6. $y(x^2+2)=x^2+2x+2$, so $(y-1)x^2-2x+(2y-2)=0$. Discriminant: $4-4(y-1)(2y-2)=4-8(y-1)^2\ge0$, so $(y-1)^2\le\dfrac12$ and $1-\dfrac{1}{\sqrt2}\le y\le1+\dfrac{1}{\sqrt2}$. At the endpoints $x=\dfrac{2}{2(y-1)}=\dfrac{1}{y-1}$: at $y=1+\dfrac{1}{\sqrt2}$, $x=\sqrt2$ (maximum); at $y=1-\dfrac{1}{\sqrt2}$, $x=-\sqrt2$ (minimum). Range $1-\dfrac{\sqrt2}{2}\le y\le1+\dfrac{\sqrt2}{2}$. (M1, A1, M1 points, A1)
7. If $y=0$ then $x^2+1=0$, which has no real solution since $x^2\ge0$ (discriminant $0^2-4(1)(1)=-4<0$). So $0$ is not in the range. (E1)
8. $\Delta=0$ makes the root repeated: $x=-\dfrac{B}{2A}=\dfrac{3}{2(y-2)}$. At $y=\dfrac72$, $x=\dfrac{3}{2(3/2)}=1$. (M1 for repeated root formula, A1 values)
