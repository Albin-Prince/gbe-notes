**Specification:** OCR A Level Mathematics A H240 — 1.07a Gradient of a curve and the derivative (Differentiation).

## What you need to know

The gradient of a straight line is the same everywhere, so one number describes it. A curve has a different steepness at every point. To describe the steepness of a curve at one point we draw the **tangent**, the straight line that just touches the curve there with the same direction. The **derivative** of a function is the rule that gives the gradient of the tangent at every point.

**Analogy:** a car driving on a winding road. The average speed over a trip is one number (like a chord gradient), but the speedometer at one instant reads the speed at that exact moment (like the tangent gradient). The derivative is the speedometer reading as a function of time.

### 1. Chord gradients and the idea of a limit

Take a curve $y=f(x)$ and two points on it: $A\big(a,\,f(a)\big)$ and $B\big(a+h,\,f(a+h)\big)$. The straight line through $A$ and $B$ is a **chord**.

$$\text{gradient of chord } AB = \frac{f(a+h)-f(a)}{(a+h)-a} = \frac{f(a+h)-f(a)}{h}.$$

Now let $h$ get smaller and smaller. The point $B$ slides along the curve towards $A$, and the chord turns towards the tangent at $A$. The limit of the chord gradients as $h\to 0$ is the gradient of the tangent at $A$:

$$f'(a) = \lim_{h\to 0}\frac{f(a+h)-f(a)}{h}.$$

### 2. The derivative as a function

Replace the fixed number $a$ by a variable $x$. This gives the **derivative function**:

$$f'(x) = \lim_{h\to 0}\frac{f(x+h)-f(x)}{h}.$$

$f'(x)$ is a new function. Put in a value of $x$ and out comes the gradient at that point. For $y=f(x)$, the same derivative is written several ways:

| Notation | Read as | Meaning |
| --- | --- | --- |
| $f'(x)$ | "f dash of x" | derivative of $f$ as a function of $x$ |
| $\dfrac{dy}{dx}$ | "dee y by dee x" | the derivative of $y$ with respect to $x$ |
| $\dfrac{d}{dx}\big[f(x)\big]$ | "d by dx of f of x" | the operation of differentiating $f(x)$ |
| $f'(a)$ | "f dash of a" | the value of the derivative at $x=a$ |

$\frac{dy}{dx}$ is not a fraction; it is a single symbol for the derivative. It does, however, behave like a fraction in the chain rule and with rates of change.

### 3. Gradients of $y=x^2$

Start with the chord from $x=3$ to $x=3+h$ on $y=x^2$:

1. $f(3)=9$ and $f(3+h)=(3+h)^2=9+6h+h^2$.
2. Subtract: $f(3+h)-f(3)=6h+h^2$.
3. Divide by $h$ (with $h\ne 0$): $\frac{6h+h^2}{h}=6+h$.
4. Let $h\to 0$: the gradient of the tangent at $x=3$ is $6$.

Doing the same at a general $x$: $\frac{(x+h)^2-x^2}{h}=\frac{2xh+h^2}{h}=2x+h$, and as $h\to 0$ this tends to $2x$. So $f'(x)=2x$ and the gradient at $x=3$ is $2(3)=6$. In general, the gradient of $y=x^2$ at $x=a$ is $2a$.

| $x$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- | --- | --- |
| gradient $2x$ | $-4$ | $-2$ | $0$ | $2$ | $4$ | $6$ |

The gradient is negative on the left, zero at the origin and positive on the right, which matches the shape of the curve.

### 4. Using the gradient: equation of a tangent

The tangent at $x=a$ is a straight line through $\big(a,f(a)\big)$ with gradient $f'(a)$:

$$y - f(a) = f'(a)(x-a).$$

### 5. When the derivative does not exist

The limit may fail in these cases:

- a **corner** or sharp point, such as $y=|x|$ at $x=0$: the gradient from the left is $-1$ and from the right is $+1$, so there is no single limit;
- a **vertical tangent**, where the gradient is infinite;
- a **jump** or break in the graph: the function is not continuous, so no tangent exists.

A function that has a derivative at a point is called **differentiable** there; a smooth curve is differentiable at each interior point.

### 6. What the sign of the gradient tells you

- $f'(x)>0$: the curve rises as $x$ increases (the function is increasing).
- $f'(x)<0$: the curve falls as $x$ increases (decreasing).
- $f'(x)=0$: the tangent is horizontal; the point is a stationary point.

## Key terms

| Term | Meaning |
| --- | --- |
| Tangent | Straight line touching a curve with the same gradient as the curve at that point |
| Chord | Straight line joining two points on a curve |
| Derivative | Function giving the gradient of the tangent at each point |
| $f'(x)$ | Value of the derivative, i.e. the gradient of the curve, at $x$ |
| $\dfrac{dy}{dx}$ | Derivative of $y$ with respect to $x$ |
| Limit | Value a quantity tends to as $h$ becomes very small |
| Differentiable | A function whose derivative exists at a point or on an interval |
| Stationary point | Point where the gradient is zero |
| Gradient at a point | Gradient of the tangent at that point |
| Notation $\dfrac{d}{dx}$ | Operator that means "differentiate with respect to $x$" |

## Worked examples

### Example 1: gradient at a point and tangent (4 marks)

The curve $C$ has equation $y=x^3-4x+1$. (a) Find the gradient of $C$ at the point where $x=2$. (b) Find the equation of the tangent to $C$ at that point.

1. Differentiate: $\frac{dy}{dx}=3x^2-4$ (M1).
2. Substitute $x=2$: gradient $=3(4)-4=8$ (A1).
3. Find the point: $y=2^3-4(2)+1=1$, so the point is $(2,1)$ (M1).
4. Tangent: $y-1=8(x-2)$, so $y=8x-15$ (A1).

### Example 2: finding a point from its gradient (3 marks)

Find the coordinates of the point on $y=x^2+3x$ where the gradient is 7.

1. $\frac{dy}{dx}=2x+3$ (M1).
2. Set $2x+3=7$: $x=2$ (A1).
3. $y=2^2+3(2)=10$, so the point is $(2,10)$ (A1).

### Example 3: chord gradient tending to the tangent (3 marks)

For $y=x^2$, show that the gradient of the chord from $x=2$ to $x=2+h$ is $4+h$, and deduce the gradient of the tangent at $x=2$.

1. $f(2+h)-f(2)=(2+h)^2-4=4h+h^2$ (M1).
2. Divide by $h$: $\frac{4h+h^2}{h}=4+h$ (A1).
3. As $h\to 0$, $4+h\to 4$, so the tangent gradient at $x=2$ is 4 (A1).

### Example 4: interpreting a gradient (2 marks)

A curve models the height $h$ (m) of a ball above the ground after $t$ seconds. The gradient of the tangent at $t=1$ is $-6$. Explain what this means.

1. The gradient is the rate of change of height, $\frac{dh}{dt}$, in m/s (1 mark).
2. At $t=1$ s the ball is moving downwards at 6 m/s (1 mark).

## Exam technique and mark-scheme wording

- "Find the gradient of the curve at $x=a$" means substitute $x=a$ into $\frac{dy}{dx}$; show the derivative first for the method mark.
- "Find the equation of the tangent" needs both the point $\big(a,f(a)\big)$ and the gradient $f'(a)$; use $y-y_1=m(x-x_1)$ and give the final line in a simplified form.
- "Show that…" requires the chord or limit working: expand, cancel $h$, then let $h\to 0$. Do not just quote the derivative.
- "Differentiate with respect to $x$": the answer ends with the derivative expression, not an equation with $y=$ unless asked.
- A derivative is a rate: in context always give the meaning with units (m/s, °C per minute, litres per second).
- Do not accept "the gradient is the limit" without stating the chord expression; allow equivalent notation such as $f'(a)$ or $\left.\frac{dy}{dx}\right|_{x=a}$.
- For "where is the gradient…" questions, solve $\frac{dy}{dx}=\text{value}$ and give both coordinates.

## Common examiner mistakes

1. Writing the chord gradient as $\frac{f(a+h)-f(a)}{(a+h)}$: the denominator must be $h$.
2. Dividing by $h$ before expanding and simplifying the numerator: expand first, then cancel $h$.
3. Substituting $h=0$ too early, before cancelling $h$: $h$ is small but not zero until the limit step.
4. Confusing $\frac{dy}{dx}$ at a point with the value of $y$ at that point: the derivative gives the gradient, not the height.
5. Finding the gradient but forgetting to find the point $\big(a,f(a)\big)$ when writing a tangent equation.
6. Giving the gradient of the chord at a point as the gradient of the tangent: take the limit as $h\to 0$.
7. Treating $\frac{dy}{dx}$ as a fraction to be split (for example writing $dy=dx\times\ldots$): it is a single symbol.
8. Forgetting that a corner, such as $y=|x|$ at $x=0$, has no derivative there.

## Self-check quiz

1. State what $f'(3)$ represents on the graph of $y=f(x)$.
2. For $y=x^2$, find the gradient of the tangent at $x=-4$.
3. For $y=x^3-x$, find $\frac{dy}{dx}$ and the gradient at $x=1$.
4. Find the gradient of the chord joining $x=1$ and $x=1+h$ on $y=x^2$.
5. Using question 4, state the gradient of the tangent at $x=1$.
6. Find the equation of the tangent to $y=x^2$ at $(3,9)$.
7. Explain why $y=|x|$ is not differentiable at $x=0$.
8. A curve has $\frac{dy}{dx}=2x-5$. Find the coordinates of the point where the tangent is horizontal.

```youtube
id: 8gMLbb9ALMI
title: Differentiation - gradient function dy/dx | Calculus by ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. The gradient of the tangent to the curve at $x=3$, i.e. the value of $\frac{dy}{dx}$ at $x=3$ (1 mark).
2. $\frac{dy}{dx}=2x$, so at $x=-4$ the gradient is $-8$ (1 mark).
3. $\frac{dy}{dx}=3x^2-1$; at $x=1$ the gradient is $2$ (2 marks).
4. $\frac{(1+h)^2-1}{h}=2+h$ (1 mark).
5. As $h\to 0$, $2+h\to 2$ (1 mark).
6. Gradient $=2(3)=6$; $y-9=6(x-3)$, so $y=6x-9$ (2 marks).
7. The gradient from the left is $-1$ and from the right is $+1$, so the limit does not exist (1 mark).
8. $2x-5=0$ gives $x=2.5$; the point needs $y$, which depends on the original curve, so the $x$-coordinate is $2.5$ (1 mark).
