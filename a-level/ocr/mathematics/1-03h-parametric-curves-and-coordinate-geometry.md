**Specification:** OCR A Level Mathematics A H240 — 1.03h Parametric curves and coordinate geometry (Coordinate geometry in the x-y plane).

## What you need to know

This note puts parametric curves to work: finding where a parametric curve meets a line or another curve, finding gradients and tangents, and modelling with parametric forms. The key idea is that a point lies on the curve when some value of $t$ produces it, so "intersection" means "solve for $t$".

**Analogy:** think of a runner on a track (the curve) and a finish line (the line). "Where does the runner cross the line?" is answered by asking "at what time $t$ is the runner on the line?" — solve for the time, then read off the position.

### 1. Points on a parametric curve

A point $(x_0,y_0)$ lies on $x=f(t)$, $y=g(t)$ if there is a value of $t$ for which both $f(t)=x_0$ and $g(t)=y_0$. Solve one equation for $t$ and check it in the other.

Example: on $x=t^2-1$, $y=2t+3$: does $(8,9)$ lie on the curve? $2t+3=9\Rightarrow t=3$, and $t^2-1=8$ ✓; yes.

### 2. Intersections with a line (numbered method)

1. The line is a relation between $x$ and $y$ (for example $y=2x+1$ or $x+y=5$).
2. Substitute the parametric expressions for $x$ and $y$ into the line equation.
3. Solve for $t$. Every real solution that lies in the allowed range of $t$ gives an intersection point.
4. Substitute each $t$ back into $x=f(t)$ and $y=g(t)$ to get the coordinates (or just into the line for the other coordinate).
5. Reject any $t$ outside the domain of the curve.

Example: $x=2t$, $y=t^2$ meets $y=x$ when $t^2=2t$, so $t=0$ or $t=2$: the points are $(0,0)$ and $(4,4)$.

### 3. Intersections with a circle or other curve

Substitute the parametric forms into the Cartesian equation of the other curve and solve for $t$; again give both coordinates and reject values outside the parameter's range.

Example: $x=2\cos t$, $y=2\sin t$ with $y=x$ gives $2\sin t=2\cos t$, so $\tan t=1$, $t=45°$ or $225°$ (in $0\le t<360°$): points $(\sqrt2,\sqrt2)$ and $(-\sqrt2,-\sqrt2)$.

### 4. Gradients and tangents on a parametric curve

The **chain rule** for parametric curves gives

$$\frac{dy}{dx}=\frac{dy/dt}{dx/dt},\qquad \frac{dx}{dt}\ne0.$$

1. Differentiate $x$ and $y$ separately with respect to $t$.
2. Divide: the gradient at parameter $t$ is $\frac{dy/dt}{dx/dt}$.
3. To find the tangent at a particular point, first find the $t$ value for that point, then compute the gradient there.
4. Use $y-y_0=m(x-x_0)$.
5. If $\frac{dx}{dt}=0$ at a point and $\frac{dy}{dt}\ne0$, the tangent is vertical ($x=$ constant). If both are zero, the curve may have a cusp; the method fails there.

Example: $x=t^2$, $y=t^3-3t$: $\frac{dx}{dt}=2t$, $\frac{dy}{dt}=3t^2-3$, so $\frac{dy}{dx}=\frac{3t^2-3}{2t}$ for $t\ne0$.

### 5. Converting between forms with restrictions

When converting to Cartesian form, record the restriction that the parameter imposes:
- $x=\cos\theta$, $y=\sin\theta$ with $0\le\theta\le\pi$: $y=\sqrt{1-x^2}$, $-1\le x\le1$ (upper semicircle).
- $x=t^2$, $y=2t$: $t=y/2$, so $x=y^2/4$, i.e. $y^2=4x$ (a sideways parabola); if $t\ge0$ then $y\ge0$ (only the upper half).

### 6. Parametric modelling

Many models are naturally parametric because time controls both coordinates:
- projectile motion: $x=(u\cos\theta)t$, $y=(u\sin\theta)t-\frac12gt^2$;
- a point on a rotating wheel (cycloid-type models): $x=at-b\sin t$, $y=a-b\cos t$;
- a curve defined by a geometric parameter, such as a point on a circle moved horizontally by $x=h+a\cos t$, $y=k+a\sin t$.

When you model:
1. Define the parameter and its units.
2. State the domain (for example $t\ge0$ for time, $0\le t\le2\pi$ for one rotation).
3. Convert to Cartesian form if asked, keeping the restriction.
4. Interpret key values in the context ("the maximum height is 5.0 m at $t=1.0$ s").
5. Evaluate: state the assumptions and what they ignore (air resistance, the size of the object, the ground not being level).

### 7. Sketching and checking

Tabulate values of $t$ across the domain, plot $(x(t),y(t))$, mark the start, end and direction of travel as $t$ increases, and mark any axis intercepts by solving $x=0$ and $y=0$ for $t$.

## Key terms

| Term | Meaning |
| --- | --- |
| Parametric curve | Curve given by $x=f(t)$, $y=g(t)$ |
| Intersection | A point shared by the curve and another line or curve |
| Parameter value at a point | The $t$ that produces that point |
| $\frac{dy}{dx}$ for a parametric curve | $\dfrac{dy/dt}{dx/dt}$ when $\frac{dx}{dt}\ne0$ |
| Vertical tangent | Point where $\frac{dx}{dt}=0$ and $\frac{dy}{dt}\ne0$ |
| Cusp | Point where the curve changes direction sharply |
| Domain of the parameter | Allowed values of $t$ |
| Restriction | Condition on $x$ or $y$ caused by the domain |
| Elimination | Removing $t$ to get a Cartesian equation |
| Modelling parameter | A quantity such as time that drives the model |
| Traced part | The portion of the Cartesian curve covered by the parameter's range |
| Direction of travel | Where the point goes as $t$ increases |

## Worked examples

### Example 1: intersection with a line (3 marks)

The curve has equations $x=t^2$, $y=3t-2$. Find the points where the curve meets the line $y=x$.

1. Substitute: $3t-2=t^2$, so $t^2-3t+2=0$ (M1).
2. $(t-1)(t-2)=0$, so $t=1$ or $t=2$ (M1).
3. Points: $t=1\Rightarrow(1,1)$; $t=2\Rightarrow(4,4)$ (A1).

### Example 2: gradient at a point (4 marks)

For $x=t^2+1$, $y=t^3-t$, find the gradient of the curve at the point where $t=2$, and the equation of the tangent there.

1. $\frac{dx}{dt}=2t=4$ and $\frac{dy}{dt}=3t^2-1=11$ at $t=2$ (M1).
2. $\frac{dy}{dx}=\frac{dy/dt}{dx/dt}=\frac{11}{4}$ (M1).
3. At $t=2$: $x=5$, $y=6$ (M1).
4. Tangent: $y-6=\frac{11}{4}(x-5)$, i.e. $11x-4y=31$ (A1).

### Example 3: intersection with a circle (3 marks)

The curve $x=2\cos t$, $y=2\sin t$ ($0\le t<360°$) meets the line $y=\sqrt3$ at two points. Find them.

1. $2\sin t=\sqrt3$, so $\sin t=\frac{\sqrt3}{2}$ (M1).
2. $t=60°$ or $t=120°$ in the given range (A1).
3. $x=2\cos60°=1$ and $x=2\cos120°=-1$, giving $(1,\sqrt3)$ and $(-1,\sqrt3)$ (A1).

### Example 4: modelling (4 marks)

A model for the height of a ball thrown from the origin has $x=5t$, $y=8t-5t^2$, with $x$ and $y$ in metres and $t$ in seconds. Find the maximum height and the distance travelled horizontally when it lands (on level ground).

1. Maximum height when $y$ is greatest: $y=5(1.6t-t^2)$, completing the square gives $y_{\max}=3.2$ m at $t=0.8$ s (M1, A1).
2. Landing when $y=0$ again: $8t-5t^2=0$, so $t=\frac85=1.6$ s (M1).
3. Then $x=5\times1.6=8$ m (A1). Assumption: no air resistance, ball modelled as a particle.

## Exam technique and mark-scheme wording

- "Find the coordinates of the points where…" — give a full pair $(x,y)$ for each point, and state the matching $t$ value in your working.
- For "show that the curve passes through…", substitute the point's coordinates into both parametric equations and find the same $t$ for each.
- For a gradient, write the chain-rule line $\frac{dy}{dx}=\frac{dy/dt}{dx/dt}$ explicitly; then substitute $t$. This line usually carries the method mark.
- Watch for "leaves the circle" cases: reject $t$ values outside the stated domain and say so.
- In modelling questions, AO3 marks come from interpreting the parameter (with units) and stating a sensible assumption and its limitation.
- "Sketch the curve" means show key points (intercepts, start and end) and the direction of increasing $t$.
- Give exact answers in surd or fraction form unless a decimal is requested; if a decimal is requested, give 3 significant figures unless told otherwise.

## Common examiner mistakes

1. Forgetting to substitute $t$ back to get the point, and giving $t$ as the answer. Correct: give $(x,y)$.
2. Using $\frac{dx}{dt}$ or $\frac{dy}{dt}$ alone as the gradient. Correct: gradient is $\frac{dy/dt}{dx/dt}$.
3. Dividing by zero when $\frac{dx}{dt}=0$. Correct: the tangent is vertical; handle separately.
4. Ignoring the stated domain of $t$ and including points outside it. Correct: reject those $t$ values.
5. Solving the line–curve equation for $x$ directly instead of substituting $x(t)$ and $y(t)$. Correct: substitute the parametric forms into the line.
6. Losing the negative signs when squaring, or dropping a root from a quadratic in $t$. Correct: factorise fully and keep both roots.
7. Failing to match the same $t$ when checking a point lies on the curve. Correct: find $t$ from one equation and verify in the other.
8. In a model, giving the maximum height as the value of $y$ at $t=0$. Correct: find the turning point.

## Self-check quiz

1. The curve $x=t+1$, $y=t^2$ meets the line $y=x+1$. Find the $t$ values and the points.
2. For $x=2t$, $y=t^2$, find $\frac{dy}{dx}$ in terms of $t$.
3. For $x=t^2$, $y=2t$ with $t\ge0$, find the Cartesian equation and restriction.
4. At what $t$ does $x=t^3$, $y=t^2$ have a vertical tangent?
5. Does $(7,9)$ lie on $x=t^2-2$, $y=2t+3$? Show your check.
6. The curve $x=3\cos t$, $y=3\sin t$ meets $y=3$ at one point for $0\le t<360°$. Find it.
7. A model has $x=4t$, $y=12t-5t^2$ (metres, seconds). When does it land on level ground?
8. State one limitation of a projectile model that uses $x=(u\cos\theta)t$, $y=(u\sin\theta)t-\frac12gt^2$.

```youtube
id: hljazIjVnz8
title: Parametric Equations : Differentiation : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $t^2=t+1+1$ gives $t^2-t-2=0$, $t=2$ or $t=-1$; points $(3,4)$ and $(0,1)$ (2 marks).
2. $\frac{dx}{dt}=2$, $\frac{dy}{dt}=2t$, so $\frac{dy}{dx}=t$ (1 mark).
3. $t=y/2$, so $x=y^2/4$, i.e. $y^2=4x$; $x\ge0$ (1 mark).
4. $\frac{dx}{dt}=3t^2=0$ at $t=0$, where $\frac{dy}{dt}=0$ too: this is a cusp, not a vertical tangent; for $t\ne0$ the tangent is not vertical (1 mark).
5. $2t+3=9\Rightarrow t=3$; then $t^2-2=7$ ✓, so yes (1 mark).
6. $\sin t=1\Rightarrow t=90°$, giving $(0,3)$ (1 mark).
7. $12t-5t^2=0\Rightarrow t=\frac{12}{5}=2.4$ s (1 mark).
8. Any one of: no air resistance, constant $g$, projectile treated as a particle, level ground (1 mark).
