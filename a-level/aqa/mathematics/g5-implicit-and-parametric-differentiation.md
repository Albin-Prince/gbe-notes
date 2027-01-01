**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, G5.

## What you need to know

**Analogy:** an explicit equation hands you $y$ on its own, like a recipe that says "the cake is $x^2$". An implicit equation is a rule that $x$ and $y$ must obey together, like "sugar plus flour equals $25$". To find a rate of change you differentiate the whole rule, not $y$ alone.

### 1. Explicit and implicit equations

A curve written as $y=f(x)$, for example $y=x^2+3$, is **explicit**: $y$ is the subject and you differentiate directly.

A curve can also be given **implicitly** by an equation that links $x$ and $y$ without making $y$ the subject, for example
$$x^2+y^2=25.$$
You could rearrange this one into $y=\pm\sqrt{25-x^2}$, but that gives two functions and is awkward. For equations such as $x^2+xy+y^2=7$ or $x^3+y^3=6xy$ it is hard or impossible. **Implicit differentiation** finds $\frac{dy}{dx}$ straight from the equation.

### 2. The key idea: $y$ is a function of $x$

When an equation links $x$ and $y$, treat $y$ as a function of $x$. So $y^2$ is really $(y(x))^2$: a function inside a function. The chain rule gives
$$\frac{d}{dx}\bigl(f(y)\bigr)=f'(y)\,\frac{dy}{dx}.$$
In words: differentiate the $y$-part with respect to $y$, then multiply by $\frac{dy}{dx}$.

- $\frac{d}{dx}(y^2)=2y\,\frac{dy}{dx}$ and $\frac{d}{dx}(y^3)=3y^2\,\frac{dy}{dx}$.
- $\frac{d}{dx}(\sin y)=\cos y\,\frac{dy}{dx}$ and $\frac{d}{dx}(e^y)=e^y\,\frac{dy}{dx}$.
- A mixed term such as $xy$ needs the **product rule**: $\frac{d}{dx}(xy)=y+x\,\frac{dy}{dx}$.
- For $x^2y$: $\frac{d}{dx}(x^2y)=2xy+x^2\,\frac{dy}{dx}$.

### 3. Method for implicit differentiation

1. Differentiate every term on both sides with respect to $x$.
2. Differentiate a pure $x$-term normally.
3. Differentiate a $y$-term with respect to $y$ and multiply by $\frac{dy}{dx}$.
4. Use the product rule for a mixed $xy$-term.
5. Move every $\frac{dy}{dx}$ term to one side and the other terms to the other side.
6. Factorise $\frac{dy}{dx}$ and divide.
7. For a gradient at a point, substitute the given $x$ and $y$ values.

### 4. Tangents, normals and stationary points

- The gradient of the curve at a point is the value of $\frac{dy}{dx}$ there.
- The tangent at $(x_1,y_1)$ is $y-y_1=m(x-x_1)$.
- The normal is perpendicular to the tangent, so its gradient is $-\frac{1}{m}$ for $m\ne0$.
- A **stationary point** has $\frac{dy}{dx}=0$. On a curve given implicitly, set the numerator of $\frac{dy}{dx}$ to zero and check the denominator is not also zero.
- If the denominator is zero and the numerator is not, the tangent at that point is vertical.

### 5. The second derivative of an implicit curve

Differentiate $\frac{dy}{dx}$ again with respect to $x$, remembering it is a function of both $x$ and $y$. Every time a $y$-term is differentiated, multiply by $\frac{dy}{dx}$ again. Then substitute the first derivative you already found.

For $x^2+y^2=25$:
1. Differentiate: $2x+2y\frac{dy}{dx}=0$, so $\frac{dy}{dx}=-\frac{x}{y}$ for $y\ne0$.
2. Differentiate $-\frac{x}{y}$ with the quotient rule: $\frac{d^2y}{dx^2}=-\frac{y-x\frac{dy}{dx}}{y^2}$.
3. Substitute $\frac{dy}{dx}=-\frac{x}{y}$: $\frac{d^2y}{dx^2}=-\frac{y+\frac{x^2}{y}}{y^2}=-\frac{y^2+x^2}{y^3}$.
4. Since $x^2+y^2=25$, this is $-\frac{25}{y^3}$. At $(3,4)$ it is $-\frac{25}{64}$.

### 6. Parametric differentiation

Sometimes $x$ and $y$ are each functions of a third variable $t$, called the **parameter**:
$$x=x(t),\qquad y=y(t).$$
The chain rule gives the gradient
$$\frac{dy}{dx}=\frac{dy/dt}{dx/dt},\qquad \text{where } \frac{dx}{dt}\ne0.$$
For the second derivative, differentiate $\frac{dy}{dx}$ with respect to $t$ and divide by $\frac{dx}{dt}$:
$$\frac{d^2y}{dx^2}=\frac{\frac{d}{dt}\left(\frac{dy}{dx}\right)}{\frac{dx}{dt}}.$$
Method:
1. Differentiate $x$ and $y$ with respect to $t$.
2. Divide: $\frac{dy}{dx}=\frac{dy/dt}{dx/dt}$.
3. For a gradient at a given $t$, substitute that $t$ after differentiating.
4. For stationary points solve $\frac{dy}{dt}=0$, keep only values with $\frac{dx}{dt}\ne0$, then find $(x,y)$ from $t$.
5. For the second derivative, differentiate $\frac{dy}{dx}$ with respect to $t$, then divide by $\frac{dx}{dt}$.

None of the implicit or parametric gradient formulae are printed in the exam: learn them. Appendix B lists only the standard derivative rules.

## Key terms

| Term | Meaning |
| --- | --- |
| Explicit function | An equation with $y$ as the subject, e.g. $y=x^2+1$ |
| Implicit equation | An equation linking $x$ and $y$ without $y$ as subject |
| Implicit differentiation | Differentiating both sides with respect to $x$, with $\frac{dy}{dx}$ attached to every $y$-term |
| Chain rule term | The factor $\frac{dy}{dx}$ produced when a $y$-term is differentiated |
| Product rule | $\frac{d}{dx}(uv)=u\frac{dv}{dx}+v\frac{du}{dx}$, needed for $xy$ |
| $\frac{dy}{dx}$ | The gradient of the curve at a point |
| Stationary point | A point where $\frac{dy}{dx}=0$ |
| Normal | The line through a point perpendicular to the tangent |
| Parametric equations | $x=x(t)$, $y=y(t)$, giving $x$ and $y$ in terms of a parameter $t$ |
| Parameter | The third variable $t$ that controls both $x$ and $y$ |
| $\frac{dx}{dt},\frac{dy}{dt}$ | Rates of change of $x$ and $y$ with respect to $t$ |
| $\frac{d^2y}{dx^2}$ | The second derivative, found from $\frac{dy}{dx}$ |

## Worked examples

### Example 1: circle, gradient and tangent (4 marks)

The curve has equation $x^2+y^2=25$. Find $\frac{dy}{dx}$, the gradient at $(3,4)$, and the equation of the tangent there.

Solution: differentiate both sides: $2x+2y\frac{dy}{dx}=0$ (M1). So $\frac{dy}{dx}=-\frac{x}{y}$ (A1). At $(3,4)$ the gradient is $-\frac{3}{4}$ (A1). Tangent: $y-4=-\frac{3}{4}(x-3)$, so $4y-16=-3x+9$ and $3x+4y=25$ (A1).

### Example 2: mixed term $xy$, normal (5 marks)

The curve $x^2+xy+y^2=7$ passes through $(1,2)$. Find $\frac{dy}{dx}$ at this point and the equation of the normal there.

Solution: differentiate: $2x+\left(y+x\frac{dy}{dx}\right)+2y\frac{dy}{dx}=0$ (M1 for the $xy$ term). So $(x+2y)\frac{dy}{dx}=-(2x+y)$ and $\frac{dy}{dx}=-\frac{2x+y}{x+2y}$ (M1). At $(1,2)$ the gradient is $-\frac{4}{5}$ (A1). The normal gradient is $\frac{5}{4}$ (M1). Normal: $y-2=\frac{5}{4}(x-1)$, so $4y-8=5x-5$ and $5x-4y+3=0$ (A1).

### Example 3: second derivative of an implicit curve (4 marks)

For $x^2+y^2=25$, find $\frac{d^2y}{dx^2}$ in terms of $y$, and its value at $(3,4)$.

Solution: $\frac{dy}{dx}=-\frac{x}{y}$, so $\frac{d^2y}{dx^2}=-\frac{y-x\frac{dy}{dx}}{y^2}$ (M1). Substitute $\frac{dy}{dx}=-\frac{x}{y}$: $\frac{d^2y}{dx^2}=-\frac{y+\frac{x^2}{y}}{y^2}=-\frac{y^2+x^2}{y^3}$ (M1), which is $-\frac{25}{y^3}$ because $x^2+y^2=25$ (A1). At $(3,4)$ this is $-\frac{25}{64}$ (A1).

### Example 4: parametric curve (5 marks)

A curve has parametric equations $x=t^2+1$, $y=t^3-3t$. Find $\frac{dy}{dx}$ in terms of $t$, and the coordinates of the stationary points.

Solution: $\frac{dx}{dt}=2t$ and $\frac{dy}{dt}=3t^2-3$ (M1 A1). So $\frac{dy}{dx}=\frac{3t^2-3}{2t}$ (M1 A1). Stationary: $\frac{dy}{dt}=0$ gives $t=\pm1$, and $\frac{dx}{dt}=\pm2\ne0$. At $t=1$: $(2,-2)$; at $t=-1$: $(2,2)$ (A1).

## Exam technique and mark-scheme wording

- Write "differentiate with respect to $x$" and show the term $2y\frac{dy}{dx}$ or $x\frac{dy}{dx}$ explicitly. The method mark is for attaching $\frac{dy}{dx}$ to the $y$-term.
- After differentiating, gather the $\frac{dy}{dx}$ terms before dividing. A wrong rearrangement loses the accuracy mark but the earlier method mark stands.
- For a gradient, substitute the numbers only after you have the formula for $\frac{dy}{dx}$ in terms of $x$ and $y$.
- For tangents and normals, give the equation in the form asked, usually $ax+by+c=0$ or $y=mx+c$. The word "normal" means the perpendicular gradient $-\frac{1}{m}$.
- For parametric questions, write $\frac{dy}{dx}=\frac{dy/dt}{dx/dt}$ and show $\frac{dx}{dt}$ and $\frac{dy}{dt}$ separately. For stationary points, state that $\frac{dy}{dt}=0$ and check $\frac{dx}{dt}\ne0$.
- A question that says "find $\frac{d^2y}{dx^2}$ in terms of $y$" wants the simplified form; use the original equation to replace $x^2+y^2$ or similar.

## Common examiner mistakes

1. Forgetting the $\frac{dy}{dx}$ factor when differentiating a $y$-term, writing $\frac{d}{dx}(y^2)=2y$ instead of $2y\frac{dy}{dx}$.
2. Treating $y$ as a constant: there is no answer to "treat $y$ as constant" in implicit differentiation.
3. Not using the product rule on $xy$, writing $\frac{d}{dx}(xy)=\frac{dy}{dx}$ or $y\frac{dy}{dx}$.
4. Inverting the parametric formula, writing $\frac{dy}{dx}=\frac{dx/dt}{dy/dt}$ instead of $\frac{dy/dt}{dx/dt}$.
5. Calling a point stationary when $\frac{dx}{dt}=0$ so that $\frac{dy}{dx}$ is undefined; that point usually has a vertical tangent.
6. Using the curve gradient as the normal gradient, or writing $-\frac{1}{m}$ as $-m$.
7. In the parametric second derivative, dividing by $\frac{dx}{dt}$ only once and forgetting to differentiate $\frac{dy}{dx}$ with respect to $t$ first.
8. Substituting $x$ and $y$ into the second derivative before simplifying; simplify first, then use $x^2+y^2=25$ or the point values.

## Self-check quiz

1. Find $\frac{dy}{dx}$ when $x^2+y^2=36$.
2. Find $\frac{dy}{dx}$ when $x^2+2xy=5$.
3. The curve $x^3+y^3=9$ passes through $(1,2)$. Find its gradient there.
4. For $x=t^2$, $y=t^3+2t$, find $\frac{dy}{dx}$ in terms of $t$.
5. For $x=3t^2$, $y=t^3$, find $\frac{d^2y}{dx^2}$ in terms of $t$.
6. For $x^2+y^2=25$, find $\frac{d^2y}{dx^2}$ at $(4,3)$.
7. The curve $x=t^2+1$, $y=t^3-3t$ has a vertical tangent where $\frac{dx}{dt}=0$. Give the point.
8. Find the equation of the tangent to $x^2+xy+y^2=7$ at $(2,1)$.

```youtube
id: x-_E9rX3SzY
title: A-Level Maths: G5-02 Differentiation: Introducing Implicit Differentiation
channel: TLMaths
```

```youtube
id: UD-jviVsfO4
title: A-Level Maths: G5-07 Differentiation: Introducing Parametric Differentiation
channel: TLMaths
```

## Self-check answers

1. $2x+2y\frac{dy}{dx}=0$, so $\frac{dy}{dx}=-\frac{x}{y}$. (1 mark)
2. $2x+2y+2x\frac{dy}{dx}=0$, so $\frac{dy}{dx}=-\frac{x+y}{x}$. (2 marks)
3. $3x^2+3y^2\frac{dy}{dx}=0$, so $\frac{dy}{dx}=-\frac{x^2}{y^2}=-\frac{1}{4}$ at $(1,2)$. (2 marks)
4. $\frac{dx}{dt}=2t$, $\frac{dy}{dt}=3t^2+2$, so $\frac{dy}{dx}=\frac{3t^2+2}{2t}$. (2 marks)
5. $\frac{dx}{dt}=6t$, $\frac{dy}{dt}=3t^2$, so $\frac{dy}{dx}=\frac{t}{2}$. Then $\frac{d^2y}{dx^2}=\frac{\frac{d}{dt}(t/2)}{6t}=\frac{1}{12t}$. (3 marks)
6. $\frac{d^2y}{dx^2}=-\frac{25}{y^3}=-\frac{25}{27}$. (1 mark)
7. $\frac{dx}{dt}=2t=0$ gives $t=0$, so the point is $(1,0)$. (1 mark)
8. $\frac{dy}{dx}=-\frac{2x+y}{x+2y}=-\frac{4+1}{2+2}=-\frac{5}{4}$ at $(2,1)$. Tangent: $y-1=-\frac{5}{4}(x-2)$, so $5x+4y=14$. (3 marks)
