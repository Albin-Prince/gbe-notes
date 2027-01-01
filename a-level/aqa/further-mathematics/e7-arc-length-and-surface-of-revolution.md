**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, E7.

## What you need to know

Arc length is the length of a curve. You already find the length of a straight line with Pythagoras. A curve is a chain of very short straight pieces, so we add up the lengths of those pieces with an integral. A surface of revolution is the curved skin you get when a curve is spun around the $x$-axis, like a lampshade or a vase on a potter's wheel.

**Analogy:** imagine laying a ruler along a bent wire in many tiny straight steps. Each step is a small hypotenuse, and adding all of them gives the length of the wire.

### 1. The arc-length element

Take a tiny piece of the curve from $(x,y)$ to $(x+\delta x, y+\delta y)$. By Pythagoras, its length is

$$\delta s \approx \sqrt{(\delta x)^2+(\delta y)^2}=\sqrt{1+\left(\frac{\delta y}{\delta x}\right)^2}\,\delta x.$$

In the limit as $\delta x\to0$ a small piece of arc length is

$$ds=\sqrt{1+\left(\frac{dy}{dx}\right)^2}\,dx.$$

This $ds$ is called the **arc-length element**. It is the "ruler step" you integrate.

### 2. Arc length of $y=f(x)$

If $y=f(x)$ has a continuous derivative, the arc length from $x=a$ to $x=b$ is

$$s=\int_a^b \sqrt{1+\left(\frac{dy}{dx}\right)^2}\,dx.$$

Here $s$ has the same units as $x$ and $y$ (one unit of length). Integrate from the smaller value to the larger value; the result is positive because the square root is positive.

### 3. Arc length of a parametric curve

For $x=f(t)$, $y=g(t)$ we have $dx=\frac{dx}{dt}\,dt$ and $dy=\frac{dy}{dt}\,dt$, so

$$ds=\sqrt{\left(\frac{dx}{dt}\right)^2+\left(\frac{dy}{dt}\right)^2}\,dt,$$

$$s=\int_{t_1}^{t_2}\sqrt{\left(\frac{dx}{dt}\right)^2+\left(\frac{dy}{dt}\right)^2}\,dt.$$

Choose the limits so the curve is traced exactly once. If the parameter runs backwards, use the limits that give the piece asked for.

### 4. Surface of revolution

When the arc is rotated about the $x$-axis, each small arc element $ds$ traces a thin ring with radius $y$ and circumference $2\pi y$. Its area is $2\pi y\,ds$. Adding the rings gives the **surface area of revolution**:

$$S=2\pi\int_a^b y\,\sqrt{1+\left(\frac{dy}{dx}\right)^2}\,dx$$

or, for a parametric curve traced once,

$$S=2\pi\int_{t_1}^{t_2} y\,\sqrt{\left(\frac{dx}{dt}\right)^2+\left(\frac{dy}{dt}\right)^2}\,dt.$$

Rotating about the $y$-axis swaps the radius: the ring has radius $x$, so $S=2\pi\int x\,ds$.

Check: for the circle $x=r\cos t$, $y=r\sin t$, $0\le t\le2\pi$, $ds=r\,dt$. Then $S=2\pi\int_0^{2\pi} r\sin t\cdot r\,dt=4\pi r^2$, the surface area of a sphere. If you wrongly wrote $\pi y^2$ you would get a volume formula, so a check like this is useful.

### 5. Method for an arc-length or surface question

1. Write down $y=f(x)$ or the parametric equations, and the limits.
2. Differentiate to get $\frac{dy}{dx}$ (or $\frac{dx}{dt}$ and $\frac{dy}{dt}$), remembering the chain rule.
3. Form $\sqrt{1+\left(\frac{dy}{dx}\right)^2}$ or $\sqrt{\left(\frac{dx}{dt}\right)^2+\left(\frac{dy}{dt}\right)^2}$ and simplify before integrating.
4. For a surface, multiply by $y$ and by $2\pi$.
5. Integrate with a substitution if needed, then evaluate at both limits.
6. Give an exact answer unless the question asks for decimals. Length is in units, surface area in square units.

## Key terms

| Term | Meaning |
| --- | --- |
| Arc length | The length of a curve between two points, measured along the curve |
| Arc-length element $ds$ | The length of a very short piece of curve, written as a square root times $dx$ or $dt$ |
| Surface of revolution | The curved surface made when a curve is rotated through a full turn about a line |
| Surface area of revolution $S$ | The area of that curved surface, found by adding thin rings |
| Cartesian form | A curve given as $y=f(x)$ |
| Parametric form | A curve given as $x=f(t)$, $y=g(t)$ together with a parameter range |
| Integrand | The expression inside the integral, for example $y\sqrt{1+(dy/dx)^2}$ |
| Traced once | The parameter range gives each point of the curve exactly one time |
| Chain rule | A rule for differentiating a function of a function, used to find $dy/dx$ |
| Solid of revolution | The solid inside the surface, whose volume is $\pi\int y^2\,dx$ |

## Worked examples

### Example 1: arc length of a curve (4 marks)

Find the arc length of $y=\frac{2}{3}x^{3/2}$ from $x=0$ to $x=1$.

1. Differentiate: $\frac{dy}{dx}=\frac{2}{3}\cdot\frac{3}{2}x^{1/2}=\sqrt x$. (M1)
2. Then $1+\left(\frac{dy}{dx}\right)^2=1+x$. (M1)
3. Arc length $s=\int_0^1\sqrt{1+x}\,dx$ (A1 for the correct integral).
4. Integrate: $\left[\frac{2}{3}(1+x)^{3/2}\right]_0^1=\frac{2}{3}(2\sqrt2-1)$. (A1)

So $s=\frac{2}{3}(2\sqrt2-1)\approx1.219$, in units of length.

### Example 2: surface area of revolution (5 marks)

Find the surface area when $y=\sqrt x$ from $x=0$ to $x=1$ is rotated about the $x$-axis.

1. $\frac{dy}{dx}=\frac{1}{2\sqrt x}$, so $1+\left(\frac{dy}{dx}\right)^2=1+\frac{1}{4x}=\frac{4x+1}{4x}$. (M1, M1)
2. $S=2\pi\int_0^1\sqrt x\cdot\frac{\sqrt{4x+1}}{2\sqrt x}\,dx=\pi\int_0^1\sqrt{4x+1}\,dx$; the $\sqrt x$ cancels. (M1, A1)
3. Integrate: $\pi\left[\frac{1}{6}(4x+1)^{3/2}\right]_0^1=\frac{\pi}{6}(5\sqrt5-1)$. (A1)

So $S=\frac{\pi}{6}(5\sqrt5-1)\approx5.33$ square units. The integral is improper at $x=0$ only in appearance: the substituted form is finite there.

### Example 3: parametric arc length (4 marks)

Find the arc length of the curve $x=t^2$, $y=\frac{2}{3}t^3$ from $t=0$ to $t=1$.

1. $\frac{dx}{dt}=2t$ and $\frac{dy}{dt}=2t^2$. (M1)
2. $\left(\frac{dx}{dt}\right)^2+\left(\frac{dy}{dt}\right)^2=4t^2+4t^4=4t^2(1+t^2)$. (M1)
3. So $s=\int_0^1 2t\sqrt{1+t^2}\,dt$ (A1).
4. Substitute $u=1+t^2$, $du=2t\,dt$: $\int_1^2 u^{1/2}\,du=\left[\frac{2}{3}u^{3/2}\right]_1^2=\frac{2}{3}(2\sqrt2-1)$. (A1)

So $s=\frac{2}{3}(2\sqrt2-1)\approx1.219$, the same curve as Example 1 written parametrically.

## Exam technique and mark-scheme wording

- "**Show that**" means the final result is given. AQA gives method marks for differentiating correctly, squaring, adding 1 and simplifying to the integrand; only the last mark is for reaching the printed integral.
- Learn both forms: $\sqrt{1+\left(\frac{dy}{dx}\right)^2}$ for Cartesian and $\sqrt{\left(\frac{dx}{dt}\right)^2+\left(\frac{dy}{dt}\right)^2}$ for parametric. Write the correct element $ds$ early; it is a common M1.
- "**Find the exact area**" means keep $\pi$ and surds. "**Surface area**" alone may still expect an exact answer; give exact unless told to round.
- For a full solid of revolution, check the limits trace the curve once. For a circle $x=r\cos t$, $y=r\sin t$, $0\le t\le 2\pi$ gives the whole sphere; $0\le t\le\pi$ gives half the sphere.
- Marks are also given for simplifying before integrating (for example cancelling $\sqrt x$ in Example 2). Simplify the square root; a messy integral is usually a sign you missed a cancellation.
- State units in context: length in cm or m; surface area in cm$^2$ or m$^2$. AO3 questions often ask you to interpret the value or comment on whether the curve models a real object well.

## Common examiner mistakes

1. Using $\pi\int y^2\,dx$ for a surface area. That is the volume formula; surface area uses $ds$ and a factor $2\pi y$.
2. Forgetting the $2\pi$ factor or the $y$ in $S=2\pi\int y\,ds$.
3. Using $\pi\int y\,ds$ instead of $2\pi\int y\,ds$. Check with the sphere: $2\pi\int_0^{2\pi} r^2\sin t\,dt=4\pi r^2$.
4. Squaring the derivative wrongly: $\left(\frac{dy}{dx}\right)^2$ means square the whole derivative, not differentiate again.
5. Not simplifying the square root before integrating, so the substitution becomes impossible.
6. Using parameter limits that trace the curve twice (giving double the length) or in the wrong direction (giving a negative value).
7. Dropping the $dx$ or $dt$ when substituting $ds$. If the integral has no $dx$ or $dt$ it cannot be evaluated.
8. Forgetting units: a length is in cm, not cm$^2$; a surface area is in cm$^2$.

## Self-check quiz

1. State the arc-length formula for $y=f(x)$ from $x=a$ to $x=b$.
2. Find the arc length of $y=\frac{2}{3}x^{3/2}$ from $x=0$ to $x=3$ (exact form).
3. Find $ds$ for the curve $x=\cos t$, $y=\sin t$.
4. State the surface-area formula when a Cartesian curve is rotated about the $x$-axis.
5. A curve is rotated about the $y$-axis. Which radius $x$ or $y$ appears in the ring area?
6. Find $\frac{dx}{dt}$ and $\frac{dy}{dt}$ for $x=t^2$, $y=\frac{2}{3}t^3$, and hence write the arc-length integral from $t=0$ to $t=1$.
7. A student writes $S=\pi\int_0^1 y^2\,dx$ for a surface of revolution. Explain the error.
8. The arc length of a curve from $x=0$ to $x=2$ is given by $\int_0^2\sqrt{1+\frac{1}{4x}}\,dx$. Is this a length or an area? Give the unit.

```youtube
id: _ufXdUprfBc
title: AQA A-Level Further Maths E7-01 Arc Length and Surface Area: Introducing Arc Length
channel: TLMaths
```

```youtube
id: pp991VCnRk8
title: AQA A-Level Further Maths E7-07 Arc Length and Surface Area: Introducing Surface Area
channel: TLMaths
```

## Self-check answers

1. $s=\int_a^b\sqrt{1+\left(\frac{dy}{dx}\right)^2}\,dx$ with $\frac{dy}{dx}$ continuous. (1 mark)
2. $\frac{dy}{dx}=\sqrt x$, so $s=\int_0^3\sqrt{1+x}\,dx=\frac{2}{3}(4^{3/2}-1)=\frac{2}{3}(8-1)=\frac{14}{3}$. (M1 M1 A1)
3. $\frac{dx}{dt}=-\sin t$, $\frac{dy}{dt}=\cos t$, so $ds=\sqrt{\sin^2t+\cos^2t}\,dt=1\,dt$. (M1 A1)
4. $S=2\pi\int_a^b y\sqrt{1+\left(\frac{dy}{dx}\right)^2}\,dx$. (1 mark)
5. The radius is $x$, so the ring area is $2\pi x\,ds$ and $S=2\pi\int x\,ds$. (1 mark)
6. $\frac{dx}{dt}=2t$, $\frac{dy}{dt}=2t^2$; $s=\int_0^1 2t\sqrt{1+t^2}\,dt$. (M1 A1)
7. $\pi\int y^2\,dx$ is the volume of the solid of revolution. The surface area adds thin rings of area $2\pi y\,ds$, not discs of area $\pi y^2$. (2 marks)
8. It is a length, because the integrand is the arc-length element $\sqrt{1+(dy/dx)^2}$ and it has no $y$ ring factor or $\pi$. Units: units of length (for example cm). (2 marks)
