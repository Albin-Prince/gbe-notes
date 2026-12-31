**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** R15 Interpret the gradient at a point on a curve as the instantaneous rate of change · **Tier:** Higher

## What you need to know

### What a rate of change is

A **rate of change** tells you how quickly one quantity changes when another quantity changes. On a graph, the rate of change is the **gradient** (the slope): how much the $y$-value changes for each one unit of change in $x$.

The formula for any straight line is:

$$ \text{gradient} = \frac{\text{change in } y}{\text{change in } x} = \frac{y_2 - y_1}{x_2 - x_1} $$

Think of it like a hill on a hike. The gradient is how many metres you climb for every metre you walk forward. A steeper hill has a bigger gradient.

### Straight lines and curves

A **straight line** has the same gradient everywhere. If you pick any two points on the line, you get the same answer.

A **curve** does not. Its steepness changes as you move along it. For example, a rollercoaster starts almost flat, gets very steep in the middle, then levels out. The gradient at each point is different.

That is why for a curve we must talk about the rate of change **at a particular point**, or over **a particular interval**.

### Average rate of change: the chord

A **chord** is a straight line joining two points on a curve.

The gradient of the chord between two points gives the **average rate of change** of the curve between those two $x$-values. It is the average of all the little gradients in between.

For a curve $y = x^2$, take the points $x = 1$ and $x = 4$:

- at $x = 1$, $y = 1^2 = 1$, so the point is $(1, 1)$;
- at $x = 4$, $y = 4^2 = 16$, so the point is $(4, 16)$;
- gradient of the chord $= \dfrac{16 - 1}{4 - 1} = \dfrac{15}{3} = 5$.

So the average rate of change of $y$ with respect to $x$ between $x = 1$ and $x = 4$ is $5$. This is **not** the exact rate of change at $x = 1$ or $x = 4$ — it is the average over the whole stretch.

### Instantaneous rate of change: the tangent

The **instantaneous rate of change** at a point is the gradient of the curve at that exact point.

To find it, draw the **tangent**: a straight line that touches the curve at that point and has the same direction as the curve there. The gradient of the tangent equals the instantaneous rate of change.

| Tool | What it joins | What its gradient gives |
| --- | --- | --- |
| Chord | Two points on the curve | Average rate of change over the interval |
| Tangent | Touches the curve at one point | Instantaneous rate of change at that point |

### How to estimate the gradient at a point

You cannot measure a tangent exactly by eye, so AQA says **estimate**.

1. Mark the point on the curve.
2. Use a ruler to draw a tangent at that point. The curve should bend away on both sides of the tangent, with the tangent touching only at the point.
3. Pick two points **on the tangent**, far apart, and read their coordinates. It helps if the points are on grid lines.
4. Use $\text{gradient} = \dfrac{y_2 - y_1}{x_2 - x_1}$ on those two tangent points.
5. Give the units, and remember that a downward-sloping tangent has a negative gradient.

Do not use points on the curve to calculate the tangent's gradient — use points on the tangent line itself.

### Why the chord gets closer to the tangent

Imagine moving the second point of a chord closer and closer to a fixed point on a curve. As the gap gets smaller, the chord becomes a better and better match for the tangent at the fixed point.

We can show this with algebra. For $y = x^2$ at $x = 2$, take a chord from $x = 2$ to $x = 2 + h$, where $h$ is a small number:

$$ \text{gradient} = \frac{(2+h)^2 - 2^2}{(2+h) - 2} = \frac{4 + 4h + h^2 - 4}{h} = \frac{4h + h^2}{h} = 4 + h $$

When $h$ is small (for example $0.1$), the gradient is $4.1$. As $h$ gets smaller and smaller, the gradient gets closer and closer to $4$. So the instantaneous gradient at $x = 2$ is $4$.

This is the idea behind differentiation, which you meet at A-level. At GCSE you only need the gradient-of-chord and gradient-of-tangent interpretation.

### Units and real contexts

The gradient has units: the units of the $y$-axis **per** the units of the $x$-axis.

- On a distance–time graph, gradient $=$ speed (for example metres per second, $\text{m/s}$).
- On a velocity–time graph, gradient $=$ acceleration ($\text{m/s}^2$).
- On a volume–time graph, gradient $=$ flow rate (for example litres per minute).
- On a cost–time graph, gradient $=$ cost per day.

A positive gradient means the quantity is increasing. A zero gradient means it is momentarily not changing (for example the top of a ball's flight). A negative gradient means it is decreasing.

### A quick check you can do

If you zoom in on a curve at a point, it looks nearly straight. The tangent is the straight line you would see when zoomed right in. This is why the tangent gradient is the rate of change **at that instant**.

## Key terms

| Term | Meaning |
| --- | --- |
| Rate of change | How much one quantity changes for each unit change in another |
| Gradient | The slope of a line: change in $y$ divided by change in $x$ |
| Average rate of change | The gradient of the chord between two points on a curve |
| Instantaneous rate of change | The rate of change at one exact moment; the gradient of the tangent at that point |
| Chord | A straight line joining two points on a curve |
| Tangent | A straight line that touches a curve at one point and has the same direction as the curve there |
| Estimate | A value found from a drawing or measurement, accepted within a range |
| $\Delta y$ and $\Delta x$ | Shorthand for "change in $y$" and "change in $x$" |
| Point of tangency | The point where the tangent touches the curve |
| Negative gradient | A downward slope from left to right, meaning a quantity is decreasing |

## Worked examples

**Worked example 1 (estimate an instantaneous rate of change, 4 marks).** A distance–time curve shows a cyclist's distance in metres against time in seconds. A tangent drawn at $t = 4$ passes through $(2, 6)$ and $(6, 18)$. Estimate the speed at $t = 4$ seconds.

- Use the two points on the tangent, not the curve (M1 for choosing a method of gradient).
- Gradient $= \dfrac{18 - 6}{6 - 2} = \dfrac{12}{4} = 3$ (M1 for $\frac{\Delta y}{\Delta x}$, A1 for $3$).
- Speed is $3\ \text{m/s}$ (A1 for correct units, cao).
- Accept any estimate in a sensible range such as $2.8$ to $3.2\ \text{m/s}$; the mark scheme allows a small range because the tangent is drawn by eye.

**Worked example 2 (average rate of change, 3 marks).** For the curve $y = x^2$, find the average rate of change of $y$ with respect to $x$ between $x = 1$ and $x = 4$.

- At $x = 1$, $y = 1$; at $x = 4$, $y = 16$ (B1).
- Gradient of chord $= \dfrac{16 - 1}{4 - 1} = \dfrac{15}{3}$ (M1 for the difference method).
- $= 5$ (A1, cao). This is the average rate of change over the interval.

**Worked example 3 (algebraic, Higher reasoning, 4 marks).** For $y = x^2$, a chord joins $x = 3$ to $x = 3 + h$. Show that the gradient of the chord is $6 + h$, and explain what happens as $h$ becomes very small.

- At $x = 3$, $y = 9$. At $x = 3 + h$, $y = (3+h)^2 = 9 + 6h + h^2$ (B1 for expanding correctly).
- Gradient $= \dfrac{(9 + 6h + h^2) - 9}{(3+h) - 3} = \dfrac{6h + h^2}{h}$ (M1 for $\frac{\Delta y}{\Delta x}$).
- $= 6 + h$ (A1), which is the required result.
- As $h$ becomes very small, $6 + h$ gets closer and closer to $6$ (A1 for interpretation). So the instantaneous gradient at $x = 3$ is $6$.

**Worked example 4 (interpret a gradient in context, 3 marks).** The graph shows the volume $V$ of water in a tank (litres) against time $t$ (minutes). A tangent at $t = 10$ minutes has gradient $-2.5$. Explain what this tells us.

- The volume is decreasing (B1, for the negative gradient).
- At 10 minutes the volume is falling at a rate of $2.5$ litres per minute (M1 for using the units of the gradient).
- This is the instantaneous rate of change at that moment, not the average over the whole filling (A1).

## Exam technique and mark-scheme wording

- **"Estimate"** is the key command word for gradient at a point on a curve. It tells you to draw a tangent and read the gradient. The mark scheme will give a range of accepted values, for example $2.8$–$3.2$, so do not worry if your answer is not exact.
- **Show your tangent.** Draw it clearly with a ruler, extend it across the graph and mark the two points you use. Marks are often given for a reasonable tangent (B1), a correct gradient method (M1) and an accurate answer (A1).
- **Show the substitution.** Write $\dfrac{y_2 - y_1}{x_2 - x_1}$ with the numbers before working out the answer. This secures the method mark even if the arithmetic slips.
- **Average vs instantaneous.** If the question says "between $x = 2$ and $x = 5$" or "from $t = 1$ to $t = 4$", it wants a **chord** (average). If it says "at $x = 2$" or "at $t = 4$ seconds", it wants a **tangent** (instantaneous).
- **Units are part of the answer.** For example "the speed is $3\ \text{m/s}$" or "the volume is decreasing at $2.5\ \text{litres per minute}$". Without units you may lose the accuracy mark.
- **Sign matters.** If the tangent slopes down from left to right, the gradient is negative and the answer must be negative.
- **Pick points far apart on the tangent.** Choosing two points very close together makes the gradient inaccurate. Longer distances reduce the reading error.
- **Do not read points off the curve for a tangent gradient.** Use points on the straight tangent line you drew.
- **"Show that" answers** need the algebra shown line by line, as in the algebraic example. Do not just state the result.
- Higher tier may ask you to compare average and instantaneous rates, for example "explain why the gradient of the chord is an average". Say that the chord joins two points and its gradient averages the changing steepness between them.

## Common examiner mistakes

- **Using points on the curve instead of the tangent.** For an instantaneous rate, the gradient must come from the tangent line you drew at the point, not from two points on the curve.
- **Drawing a chord and calling it a tangent.** A chord crosses the curve and cuts it at two points. A tangent touches the curve at one point and has the same direction as the curve there.
- **Dividing the wrong way round.** Gradient is $\dfrac{\text{change in } y}{\text{change in } x}$, not $x$ divided by $y$. Write the subtraction in the same order top and bottom.
- **Forgetting the negative sign.** A downward-sloping tangent gives a negative gradient. Forgetting the sign loses the accuracy mark.
- **Giving no units.** "3" alone may lose a mark when the question asks for speed or a rate. Write "$3\ \text{m/s}$".
- **Mixing up average and instantaneous.** "Between two values" means chord and average; "at a point" means tangent and instantaneous.
- **Choosing tangent points too close together.** This makes the estimate inaccurate. Use points far apart on the tangent, preferably on grid lines.
- **Rounding early.** Keep the full calculator value while working, then round at the end if asked.
- **Confusing the gradient with the $y$-value.** The rate of change is the slope, not the height of the graph at that point.

## Self-check quiz

1. What is the difference between a chord and a tangent?
2. What does the gradient of a chord between two points on a curve represent?
3. What does the gradient of the tangent at a point on a curve represent?
4. For $y = x^2$, find the gradient of the chord between $x = 2$ and $x = 5$.
5. A distance–time graph has a tangent at $t = 6$ passing through $(2, 10)$ and $(10, 34)$. Estimate the speed at $t = 6$.
6. For $y = x^2$, a chord joins $x = 4$ to $x = 4 + h$. Show that the gradient of the chord is $8 + h$.
7. On a volume–time graph, the tangent at $t = 15$ seconds has gradient $-4$. What does this mean, including units if the volume is in litres?
8. A curve has a zero gradient at a point. What does that tell you about the quantity at that moment?

```youtube
id: cEp7qD6vCSM
title: Gradient of a Curve - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. A chord joins two points on the curve. A tangent touches the curve at one point and has the same direction as the curve there. (2 marks)
2. The average rate of change of the curve between those two points. (1 mark)
3. The instantaneous rate of change at that point. (1 mark)
4. At $x = 2$, $y = 4$; at $x = 5$, $y = 25$. Gradient $= \dfrac{25 - 4}{5 - 2} = \dfrac{21}{3} = 7$. (M1 for difference, A1 for 7)
5. Gradient $= \dfrac{34 - 10}{10 - 2} = \dfrac{24}{8} = 3$. Speed $= 3\ \text{m/s}$ (accept a small range around 3). (M1 for $\frac{\Delta y}{\Delta x}$, A1 for 3, A1 for units)
6. At $x = 4$, $y = 16$. At $x = 4+h$, $y = (4+h)^2 = 16 + 8h + h^2$. Gradient $= \dfrac{16 + 8h + h^2 - 16}{h} = \dfrac{8h + h^2}{h} = 8 + h$. (B1 expand, M1 fraction, A1 result)
7. The volume is decreasing at a rate of $4$ litres per second at $t = 15$ seconds. (B1 for "decreasing", A1 for $4\ \text{litres per second}$)
8. The quantity is not changing at that instant; the graph is flat there (for example at a maximum or minimum). (1 mark)

