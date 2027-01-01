**Specification:** OCR A Level Mathematics A H240 — 1.03g Parametric equations (Coordinate geometry in the x-y plane).

## What you need to know

A **parametric equation** describes a curve by giving $x$ and $y$ separately in terms of a third quantity, the **parameter**, usually $t$: $x=f(t)$, $y=g(t)$. Each value of $t$ produces one point $(x,y)$; as $t$ varies over its allowed range the point traces out the curve. Converting to a **Cartesian equation** means finding a single equation in $x$ and $y$ only by eliminating $t$.

**Analogy:** a satellite tracking station can list a planet's position as a time-stamped pair (east-west, north-south). The parameter is the time on the clock: once the clock is removed you get the path in the sky as one equation in the two coordinates.

### 1. Why use a parameter?

Some curves are awkward as $y=f(x)$: a circle fails the vertical line test, and the point moving round a circle moves in a direction. A parameter gives the direction and position together: for example $x=r\cos t$, $y=r\sin t$, $0\le t<360°$ starts at $(r,0)$ and moves anticlockwise.

### 2. Eliminating the parameter: method (numbered)

1. Look at the simpler equation and make $t$ its subject ($t=\ldots$).
2. Substitute that expression into the other equation.
3. Simplify to a single relation between $x$ and $y$.
4. Check the range of $t$ gives any restriction on $x$ or $y$.

Example: $x=t+1$, $y=t^2$. From the first, $t=x-1$, so $y=(x-1)^2$.

### 3. Common elimination patterns

| Parametric form | Elimination | Cartesian result |
| --- | --- | --- |
| $x=t+a,\ y=bt^2+c$ | $t=x-a$ | parabola $y=b(x-a)^2+c$ |
| $x=\dfrac1t,\ y=t^2$ | $t=\dfrac1x$ | $y=\dfrac{1}{x^2}$ |
| $x=3\cos t,\ y=3\sin t$ | square and add using $\cos^2t+\sin^2t=1$ | $x^2+y^2=9$ |
| $x=a\sec t,\ y=b\tan t$ | use $\sec^2t-\tan^2t=1$ | $\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}=1$ |
| $x=t^2,\ y=t^3$ | $t=\dfrac{y}{x}$ and $t^2=x$ | $y^2=x^3$ |

### 4. Restrictions from the domain of the parameter

The parametric curve is only the part traced for the allowed values of $t$.
- If $t\in\mathbb{R}$, the whole curve is traced (for example the whole parabola above).
- If $0\le t\le 2$, then $x=t+1$ gives $1\le x\le 3$: only a piece of the parabola.
- For $x=3\cos t$, $y=3\sin t$ with $0\le t<\pi$, only the upper semicircle of $x^2+y^2=9$ is traced.
State the restriction with the Cartesian equation; a Cartesian equation without it describes a bigger set of points than the parametric curve.

### 5. Trigonometric parameters

Use the Pythagorean identities: $\cos^2t+\sin^2t=1$, $1+\tan^2t=\sec^2t$, $\cot^2t+1=\text{cosec}^2t$.

Example: $x=2\cos t$, $y=2\sin t$. Then $\cos t=x/2$, $\sin t=y/2$, so $\frac{x^2}{4}+\frac{y^2}{4}=1$, i.e. $x^2+y^2=4$.

### 6. Modelling with parametric equations

A **parametric model** uses a natural parameter such as time $t$ in seconds. A standard example is projectile motion with no air resistance:

$$x=(u\cos\theta)t,\qquad y=(u\sin\theta)t-\tfrac12 g t^2$$

where $u$ is the initial speed (m/s), $\theta$ the angle of projection, and $g$ the acceleration due to gravity (m/s²). To understand the model:
1. State the parameter domain ($t\ge0$) and the units of $x$, $y$, $t$.
2. Find key points: $t=0$ gives the launch point; $y=0$ again gives the time of flight; completing the square in $t$ gives the maximum height.
3. Eliminate $t$ to see the path is a parabola: $t=\dfrac{x}{u\cos\theta}$ gives $y=x\tan\theta-\dfrac{gx^2}{2u^2\cos^2\theta}$.
4. State assumptions and limitations: no air resistance, constant $g$, the projectile modelled as a particle, level ground if $y=0$ at the start.

### 7. Sketching a parametric curve

1. Choose several values of $t$ across its range.
2. Tabulate $(x,y)$ for each.
3. Plot the points and join with a smooth curve in the order of increasing $t$.
4. Mark the start point, end point and arrows showing the direction of travel.
5. Remember a point may be visited twice for some curves (for example $x=\cos t$, $y=\sin 2t$).

## Key terms

| Term | Meaning |
| --- | --- |
| Parameter | Third variable (often $t$) that gives $x$ and $y$ separately |
| Parametric equations | A pair $x=f(t)$, $y=g(t)$ defining a curve |
| Cartesian equation | Single equation relating $x$ and $y$ only |
| Eliminate the parameter | Algebraically remove $t$ to get the Cartesian equation |
| Domain of the parameter | The allowed values of $t$; gives the traced part of the curve |
| Pythagorean identity | $\cos^2t+\sin^2t=1$, also $\sec^2t-\tan^2t=1$ |
| Projectile model | Parametric model with $x=(u\cos\theta)t$ and $y=(u\sin\theta)t-\frac12gt^2$ |
| Direction of travel | The way the point moves as $t$ increases |
| Trajectory | The path traced by a moving point |
| Initial speed $u$ | Speed at launch, in m/s |
| Angle of projection $\theta$ | Angle of launch above the horizontal |
| Modelling assumption | Simplification made so the model is usable (e.g. no air resistance) |

## Worked examples

### Example 1: eliminate the parameter (3 marks)

A curve has parametric equations $x=2t+1$, $y=t^2-3$. Find its Cartesian equation.

1. $x=2t+1\Rightarrow t=\dfrac{x-1}{2}$ (M1).
2. Substitute: $y=\left(\dfrac{x-1}{2}\right)^2-3$ (M1).
3. $y=\dfrac{(x-1)^2}{4}-3$, or $4y=(x-1)^2-12$ (A1). No restriction since $t\in\mathbb{R}$.

### Example 2: trigonometric parameter (2 marks)

Show that $x=3\cos t$, $y=3\sin t$ satisfies $x^2+y^2=9$.

1. $x^2+y^2=9\cos^2t+9\sin^2t=9(\cos^2t+\sin^2t)$ (M1).
2. $=9$, since $\cos^2t+\sin^2t=1$ (A1).

### Example 3: restriction from the domain (3 marks)

The curve $x=2\cos t$, $y=2\sin t$ is defined for $0\le t\le\pi$. Describe the curve.

1. The full parametric equations would give the circle $x^2+y^2=4$ (M1).
2. At $t=0$, $(x,y)=(2,0)$; at $t=\pi$, $(x,y)=(-2,0)$ (M1).
3. $y=2\sin t\ge0$ on $0\le t\le\pi$, so the curve is the upper semicircle of the circle $x^2+y^2=4$ from $(2,0)$ to $(-2,0)$ (A1).

### Example 4: projectile model (4 marks)

A ball is projected at $12$ m/s at $30°$ above the horizontal. Using $g=10$ m/s² and the model $x=(u\cos\theta)t$, $y=(u\sin\theta)t-\frac12gt^2$, find the time of flight and horizontal range.

1. $u\sin\theta=12\sin30°=6$, so $y=6t-5t^2$ (M1).
2. $y=0$: $t(6-5t)=0$, so $t=0$ (launch) or $t=1.2$ s (time of flight) (A1).
3. $u\cos\theta=12\cos30°=6\sqrt3$, so $x=6\sqrt3\times1.2$ (M1).
4. $x=7.2\sqrt3\approx12.5$ m (3 s.f.) (A1). Assumptions: no air resistance, particle model, level ground.

## Exam technique and mark-scheme wording

- "Find a Cartesian equation for the curve" means eliminate $t$ completely: no $t$ in the final line earns the A1. Show the substitution explicitly.
- If a question says "for $t\ge0$" or gives an interval, state the resulting restriction on $x$ or $y$.
- "Sketch" means a neat curve with key points and direction; it does not need graph paper accuracy.
- In modelling questions, AO3/method marks reward stating the parameter's meaning and domain and interpreting a key point in the context of the problem (for example "the time of flight is 1.2 s").
- For trig parameters, write the identity you are using: "since $\cos^2t+\sin^2t=1$" earns a mark.
- When a question asks for the speed or direction at a point, differentiate $x$ and $y$ with respect to $t$: $\left(\frac{dx}{dt},\frac{dy}{dt}\right)$ gives the velocity components; this links to note 1.07 on parametric differentiation.
- Give answers to the degree of accuracy requested; if a model question asks for "the range", check the logic (for example, whether the projectile lands on level ground).

## Common examiner mistakes

1. Leaving $t$ in the Cartesian equation. Correct: eliminate it fully.
2. Ignoring the parameter domain and describing a whole curve when only part is traced. Correct: give the restriction with the equation.
3. Writing $\cos^2t+\sin^2t=1$ as $\cos t+\sin t=1$. Correct: squares first, then add.
4. For $x=\sec t$, $y=\tan t$, using $\sec^2t+\tan^2t=1$. Correct: $\sec^2t-\tan^2t=1$.
5. Dividing by an expression containing the parameter without checking it is non-zero. Correct: state the condition or factorise.
6. Squaring both equations and losing the sign information, then forgetting the restriction (for example a half-circle). Correct: state the traced part.
7. In a projectile model, forgetting that $t=0$ is also a solution of $y=0$ and taking it as the time of flight. Correct: use the non-zero root for the landing time.
8. Treating the parameter as having no units in applied contexts. Correct: state the units of $t$, $x$ and $y$.

## Self-check quiz

1. For $x=t+3$, $y=2t-1$, find the Cartesian equation.
2. For $x=2\cos t$, $y=2\sin t$, state the Cartesian equation.
3. For $x=t^2$, $y=t^3$ with $t\ge0$, find a Cartesian equation and state any restriction on $x$.
4. Write the Cartesian equation of the curve $x=3\sec t$, $y=3\tan t$.
5. A curve is $x=2\cos t$, $y=2\sin t$ for $0\le t\le\pi$. Describe the traced part.
6. In the projectile model $x=(u\cos\theta)t$, $y=(u\sin\theta)t-\frac12gt^2$, what do $x$ and $y$ measure and what is $t$?
7. State two limitations of the projectile model.
8. Given $x=1+2t$, $y=t^2$ for $t\ge0$, find the restriction on $x$.

```youtube
id: mr7MNh3iegw
title: Parametric Equations
channel: Maths Genie
```

## Self-check answers

1. $t=x-3$, so $y=2(x-3)-1=2x-7$ (1 mark).
2. $x^2+y^2=4$ (1 mark).
3. $t=y/x$, so $(y/x)^2=x$, i.e. $y^2=x^3$; since $t\ge0$, $x=t^2\ge0$ and $y=t^3\ge0$ (2 marks).
4. $\frac{x^2}{9}-\frac{y^2}{9}=1$, i.e. $x^2-y^2=9$ (1 mark).
5. The upper semicircle of $x^2+y^2=4$, from $(2,0)$ to $(-2,0)$ (1 mark).
6. $x$ = horizontal displacement and $y$ = vertical displacement (both in metres); $t$ = time since launch, in seconds (1 mark).
7. Any two of: no air resistance, constant $g$ of 10 m/s², projectile treated as a particle, level ground assumed, no spin or wind (1 mark).
8. $x=1+2t\ge1$ (1 mark).
