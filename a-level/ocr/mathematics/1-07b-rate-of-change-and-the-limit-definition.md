**Specification:** OCR A Level Mathematics A H240 — 1.07b Rate of change and the limit definition (Differentiation).

## What you need to know

A **rate of change** tells you how fast one quantity changes when another changes. If $y$ depends on $x$, then $\frac{dy}{dx}$ is the rate at which $y$ changes with respect to $x$. In physics it is the speedometer reading; in economics it is the marginal change; in a graph it is the gradient of the tangent.

**Analogy:** counting cars passing a motorway bridge. If 60 cars pass in 15 minutes, the average rate is 4 cars per minute (a chord gradient). The reading on an instant speedometer at one moment is the instantaneous rate (the derivative). The limit definition is the process of taking shorter and shorter time intervals until the average becomes the instant.

### 1. Average rate and instantaneous rate

For a function $y=f(x)$:

- Over the interval from $x=a$ to $x=a+h$:
  $$\text{average rate of change} = \frac{\Delta y}{\Delta x} = \frac{f(a+h)-f(a)}{h}.$$
  This is the gradient of the chord joining the two points.
- At the single point $x=a$:
  $$\text{instantaneous rate of change} = \lim_{h\to 0}\frac{f(a+h)-f(a)}{h} = f'(a).$$

Writing $\frac{dy}{dx}$ means the instantaneous rate of change of $y$ with respect to $x$. It is also the gradient of the tangent at that point.

### 2. Units of a rate of change

The units of $\frac{dy}{dx}$ are "units of $y$ per unit of $x$":

- $s$ in metres and $t$ in seconds: $\frac{ds}{dt}$ is a velocity in m/s.
- $V$ in cm$^3$ and $t$ in seconds: $\frac{dV}{dt}$ is a rate of flow in cm$^3$/s.
- $T$ in °C and $t$ in minutes: $\frac{dT}{dt}$ is a heating rate in °C/min.
- $C$ in pounds and $q$ in items: $\frac{dC}{dq}$ is a marginal cost in £ per item.

If the sign is positive, the quantity is increasing; if negative, decreasing; if zero, it is momentarily not changing.

### 3. The limit definition

$$f'(a) = \lim_{h\to 0}\frac{f(a+h)-f(a)}{h}.$$

To evaluate it for a given function and point, use these numbered steps:

1. Write down $f(a)$ and $f(a+h)$ by substituting $a$ and $a+h$ into the formula.
2. Subtract: form the numerator $f(a+h)-f(a)$ and simplify it.
3. Every term in the simplified numerator should contain a factor $h$.
4. Divide by $h$ (this is allowed because $h\ne 0$ during the limit process).
5. Let $h\to 0$: every term still containing $h$ disappears, leaving the value of $f'(a)$.

The expression after step 4 is the chord gradient; the value after step 5 is the tangent gradient.

### 4. Worked limit: velocity from a displacement model

A particle moves along a line so that its displacement from a fixed point is $s=t^3$ metres after $t$ seconds. The velocity at $t=2$ is the rate of change of $s$ at that instant:

1. $s(2)=2^3=8$ and $s(2+h)=(2+h)^3=8+12h+6h^2+h^3$.
2. Subtract: $s(2+h)-s(2)=12h+6h^2+h^3$.
3. Divide by $h$: $\frac{12h+6h^2+h^3}{h}=12+6h+h^2$.
4. Let $h\to 0$: $12+6h+h^2\to 12$.

So the velocity at $t=2$ s is $12$ m/s. In general, differentiating $s=t^3$ gives $\frac{ds}{dt}=3t^2$.

### 5. Using the limit at a general point

The same steps work with the variable $x$ instead of a number. For $f(x)=x^2$:

$$\frac{f(x+h)-f(x)}{h}=\frac{(x+h)^2-x^2}{h}=\frac{2xh+h^2}{h}=2x+h\to 2x \text{ as } h\to 0.$$

So $f'(x)=2x$: at each $x$ the rate of change is $2x$.

### 6. When the rate of change changes

- If $f'(x)>0$ on an interval, $y$ increases as $x$ increases.
- If $f'(x)<0$, $y$ decreases as $x$ increases.
- If $f'(a)=0$, the rate of change at $x=a$ is zero; the tangent is horizontal.

The derivative function $f'(x)$ gives the rate at every point, so you can find where it is zero, positive or negative.

## Key terms

| Term | Meaning |
| --- | --- |
| Rate of change | How fast one quantity changes as another changes |
| Average rate of change | $\frac{f(a+h)-f(a)}{h}$, the chord gradient over an interval |
| Instantaneous rate of change | The limit of the average rate as $h\to 0$, the derivative $f'(a)$ |
| $\dfrac{dy}{dx}$ | Derivative of $y$ with respect to $x$; gradient of the tangent |
| Limit | Value approached as $h$ tends to zero |
| Tangent gradient | Gradient of the straight line that touches the curve at the point |
| Increment $h$ | Small change in the input $x$ used in the limit definition |
| Unit of a rate | Units of $y$ divided by units of $x$ |
| Velocity | Rate of change of displacement with respect to time |
| Differentiation | The process of finding a derivative or rate of change |

## Worked examples

### Example 1: velocity from the limit definition (4 marks)

A particle has displacement $s=t^3$ metres at time $t$ seconds. Use the limit definition to find its velocity at $t=2$ s.

1. $s(2+h)-s(2)=(2+h)^3-8=12h+6h^2+h^3$ (M1, correct expansion).
2. $\frac{s(2+h)-s(2)}{h}=12+6h+h^2$ (M1, divide by $h$).
3. As $h\to 0$, this tends to $12$ (A1).
4. The velocity at $t=2$ s is $12$ m/s (A1, with units).

### Example 2: instantaneous rate at a point (4 marks)

For $f(x)=5x-2x^2$, find $f'(4)$ from first principles.

1. $f(4)=5(4)-2(16)=-12$ and $f(4+h)=5(4+h)-2(4+h)^2$ (M1).
2. $=20+5h-32-16h-2h^2=-12-11h-2h^2$ (M1, correct expansion).
3. $f(4+h)-f(4)=-11h-2h^2$, so $\frac{f(4+h)-f(4)}{h}=-11-2h$ (M1).
4. As $h\to 0$, $f'(4)=-11$ (A1).

### Example 3: rate in context with units (3 marks)

The volume of water in a tank after $t$ minutes is $V=2t^2$ litres. (a) Find the rate at which water is entering at $t=3$ minutes. (b) State whether the tank is filling or emptying at that moment.

1. $\frac{dV}{dt}=4t$ (M1).
2. At $t=3$: $\frac{dV}{dt}=12$ litres per minute (A1, units).
3. $12>0$, so the tank is filling at that instant (A1).

### Example 4: average versus instantaneous (3 marks)

A car travels so that its distance from a start point is $s=3t^2$ km after $t$ hours. Find its average speed over the first 2 hours and its speed at $t=2$.

1. Average speed over $0\le t\le 2$: $\frac{s(2)-s(0)}{2}=\frac{12}{2}=6$ km/h (M1, A1).
2. Instantaneous speed: $\frac{ds}{dt}=6t$, so at $t=2$ it is $12$ km/h (A1).

## Exam technique and mark-scheme wording

- "From first principles" or "using the definition of the derivative" means you must show the limit expression and the algebra; quoting the derivative gets no marks.
- Always show the expansion of $(a+h)^n$ in the numerator, then the division by $h$, then the limit step. Method marks (M1) are for the expansion and the cancelling of $h$; the accuracy mark (A1) is for the final limit.
- Include units in any rate answer: m/s, cm$^3$/s, °C/min, litres per minute.
- "Rate of change of…" means the derivative of the stated quantity with respect to the stated variable. Check which variable is the independent one.
- Do not write "cancel the $h$ and then put $h=0$" as if $h$ were zero at the start: state that $h\ne 0$ while dividing, then let $h\to 0$.
- If asked whether a quantity is increasing or decreasing, quote the sign of the derivative and interpret it in context.
- Accept equivalent notation: $f'(a)$, $\left.\frac{dy}{dx}\right|_{x=a}$ or "instantaneous rate of change at $x=a$".

## Common examiner mistakes

1. Writing the chord gradient as $\frac{f(a+h)-f(a)}{a+h}$: the denominator is $h$.
2. Disappearing terms in the expansion, such as missing the $h^2$ term from $(a+h)^2$: expand carefully.
3. Putting $h=0$ before cancelling $h$: this gives $\frac{0}{0}$; cancel first, then take the limit.
4. Forgetting to subtract $f(a)$: the numerator is $f(a+h)-f(a)$.
5. Giving the derivative as the answer to "find the rate at a point" but not evaluating it at the stated value of $t$ or $x$.
6. Omitting units when the question is in context.
7. Confusing average rate ($\frac{\Delta y}{\Delta x}$) with instantaneous rate (derivative): read which one is asked for.
8. Reporting a negative rate as a "decrease in speed" when it is a negative velocity or a quantity decreasing: state the direction of change in words.

## Self-check quiz

1. State the limit definition of $f'(a)$.
2. For $y=x^2$, find the gradient of the chord from $x=3$ to $x=3+h$.
3. Hence state the instantaneous rate of change of $y=x^2$ at $x=3$.
4. A particle has displacement $s=t^2$ m after $t$ s. Find its velocity at $t=5$ s.
5. For $f(x)=x^2+3x$, find $f'(2)$ using the limit definition.
6. The temperature of a liquid is $T=4t^3$ °C after $t$ minutes. Find the rate of change at $t=2$ minutes, with units.
7. The gradient of a graph of $y$ against $t$ is $-3$. What does this tell you about $y$?
8. A student writes $\frac{f(a+h)-f(a)}{h}$ and then puts $h=0$. Explain the error.

```youtube
id: YfDhGn3NLQw
title: Instantaneous Rate of Change - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $f'(a)=\lim_{h\to 0}\frac{f(a+h)-f(a)}{h}$ (1 mark).
2. $\frac{(3+h)^2-9}{h}=6+h$ (1 mark).
3. As $h\to 0$, $6+h\to 6$ (1 mark).
4. $s=t^2$, so $\frac{ds}{dt}=2t$; at $t=5$, velocity $=10$ m/s (2 marks).
5. $f(2+h)-f(2)=(4+4h+h^2+6+3h)-10=7h+h^2$; divide by $h$: $7+h\to 7$ (2 marks).
6. $\frac{dT}{dt}=12t^2$; at $t=2$: $48$ °C per minute (2 marks).
7. $y$ is decreasing at that instant, at a rate of 3 units of $y$ per unit of $t$ (1 mark).
8. $h$ is not zero when you divide; you must cancel the factor $h$ first and only then let $h\to 0$ (1 mark).
