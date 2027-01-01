**Specification:** OCR A Level Mathematics A H240 — 3.02c Interpreting kinematics graphs (Kinematics).

## What you need to know

**Analogy:** a bank statement for a walking holiday: the total distance walked is every transaction added up as a positive number, but the balance at the end (displacement) can be lower than the total spending if you walked back the way you came.

### Reading the features of a kinematics graph

Every question on this sub-topic asks you to **read a feature** of a graph and say what it means for the motion.

| Feature on the graph | What it means |
|---|---|
| $s$–$t$ graph crosses the time axis ($s=0$) | The particle is at the origin |
| $s$–$t$ graph peak or trough | The particle turns round; $v=0$ at that instant |
| $s$–$t$ graph horizontal section | The particle is at rest |
| $s$–$t$ graph straight slope | Constant velocity equal to the gradient |
| $s$–$t$ graph curve bending upwards | Velocity is increasing |
| $v$–$t$ graph crosses the time axis ($v=0$) | The particle is momentarily at rest and changes direction |
| $v$–$t$ graph horizontal section | Constant velocity, so $a=0$ |
| $v$–$t$ graph peak or trough | Acceleration is zero; acceleration changes sign |
| $v$–$t$ graph straight slope | Constant acceleration equal to the gradient |
| $a$–$t$ graph crosses the time axis | Acceleration changes sign |

### Signed areas and the two distance stories

Split the area between a $v$–$t$ graph and the time axis into regions above the axis ($+$) and below the axis ($-$).

- **Displacement** (a vector) $=$ area above $-$ area below.
- **Total distance** (a scalar) $=$ area above $+$ area below.
- The particle is **back at its starting point** the first time the net area is zero, i.e. the area above equals the area below.
- The particle is **instantaneously at rest** where the graph cuts the time axis. It **changes direction** there if the graph crosses the axis (from above to below, or below to above).
- The particle is **farthest from its start** when the cumulative signed area is largest, which happens at a zero of $v$ where the area changes from adding to subtracting.

### Working with a $v$–$t$ graph described by a formula

If $v$ is given as a function of $t$, the displacement from $t=0$ is $s=\int_0^t v\,dt$, and the area above and below the axis is found from the roots of $v=0$.

1. Find the times when $v=0$ (roots of the formula).
2. Integrate between those times to get each area, keeping the sign.
3. Add signed areas for displacement; add the sizes for distance.
4. Use $\dfrac{dv}{dt}$ for the gradient at a point.

### Interpreting the shape of a graph

- A **straight** $v$–$t$ line is constant acceleration: the particle speeds up if the line moves away from the axis, slows down if it moves towards it.
- A **curve** on a $v$–$t$ graph means acceleration is changing: the tangent gradient gives its value at a moment.
- A straight line on a $s$–$t$ graph that turns back on itself means the particle reverses direction at constant speed.

## Key terms

| Term | Meaning |
|---|---|
| Intercept | Where the graph meets an axis; on the time axis it shows when $s=0$ or $v=0$. |
| Turning point | A peak or trough of the graph, where the gradient is zero. |
| Signed area | Area below the time axis is negative; above is positive. |
| Net area | Total signed area from the start time to the time asked; equals displacement. |
| Total distance | Sum of the absolute areas between the graph and the time axis. |
| Zero of $v$ | A time when $v=0$: the graph is on the time axis. |
| Change of direction | Crossing the time axis on a $v$–$t$ graph. |
| Farthest from start | The time when the cumulative signed area is greatest (or least). |
| Constant acceleration | Straight section on a $v$–$t$ graph. |
| Instantaneous acceleration | Gradient of the tangent to the $v$–$t$ graph at a moment. |
| Cumulative displacement | Displacement measured from the start point at each time, $s(t)$. |

## Worked examples

### Example 1: areas above and below the axis

On a velocity–time graph the region above the time axis has area $20\ \text{m}$ and the region below has area $5\ \text{m}$. Find the displacement and the distance travelled.

1. Displacement $=20-5=15\ \text{m}$ in the positive direction. (M1, A1)
2. Distance $=20+5=25\ \text{m}$. (A1)
3. Starting from the origin, the particle's final position is $s=15\ \text{m}$. (A1)

### Example 2: a formula for velocity

A particle starts at the origin with velocity $v=4-t\ \text{m/s}$ for $0\le t\le6$.

1. $v=0$ when $t=4\ \text{s}$: the particle is instantaneously at rest there. (A1)
2. Area above the axis: $s=\int_0^4(4-t)\,dt=\left[4t-\tfrac{t^2}{2}\right]_0^4=16-8=8\ \text{m}$. (M1, A1)
3. Area below the axis: $s=\int_4^6(4-t)\,dt=\left[4t-\tfrac{t^2}{2}\right]_4^6=(24-18)-(16-8)=6-8=-2\ \text{m}$. (M1, A1)
4. Displacement at $t=6$ is $8-2=6\ \text{m}$; total distance $=8+2=10\ \text{m}$. (A1)
5. Acceleration is the gradient: $a=\dfrac{dv}{dt}=-1\ \text{m/s}^2$ throughout. (A1)
6. Greatest displacement from the origin is $8\ \text{m}$ at $t=4\ \text{s}$, when $v$ changes from positive to negative. (E1)

### Example 3: reading a graph to describe motion

A particle's velocity–time graph rises from $0$ to $12\ \text{m/s}$ in 3 s, is constant at $12\ \text{m/s}$ from $t=3$ to $t=8\ \text{s}$, then falls to $-6\ \text{m/s}$ at $t=12\ \text{s}$. Describe each stage and find the displacement at $t=12\ \text{s}$.

1. $0$–$3\ \text{s}$: constant acceleration $a=\dfrac{12}{3}=4\ \text{m/s}^2$; displacement $\tfrac12(3)(12)=18\ \text{m}$. (M1, A1)
2. $3$–$8\ \text{s}$: constant velocity $12\ \text{m/s}$, $a=0$; displacement $5\times12=60\ \text{m}$. (A1)
3. $8$–$12\ \text{s}$: gradient $=\dfrac{-6-12}{4}=-4.5\ \text{m/s}^2$, so constant deceleration until rest at $t=\dfrac{12}{4.5}=2.67\ \text{s}$ after $t=8$, then speed in the negative direction. (M1)
4. Signed area $8$–$12\ \text{s}$: $\tfrac12(12+(-6))\times4=12\ \text{m}$ (trapezium with one negative side). (M1)
5. Displacement $=18+60+12=90\ \text{m}$. (A1)

### Example 4: when is the particle at the origin again?

A particle starts at the origin. Its velocity–time graph is a triangle above the axis from $t=0$ to $2$ with area $8\ \text{m}$, then a triangle below the axis from $t=2$ to $t=6$ with area $8\ \text{m}$.

1. Net area $=8-8=0$, so it is back at the origin at $t=6\ \text{s}$. (A1)
2. It is at rest at $t=2\ \text{s}$, when the graph crosses the axis, and reverses direction there. (A1)
3. Its greatest distance from the origin is $8\ \text{m}$ at $t=2\ \text{s}$. (A1)
4. Total distance travelled $=8+8=16\ \text{m}$. (A1)

## Exam technique and mark-scheme wording

- "Explain what the gradient of the graph represents": name the quantity and its units: "the acceleration in m/s²".
- "Find the displacement": M1 for the signed area method, A1 for the value and unit. Show the split areas.
- "Find the total distance": add the absolute areas and say so: "the area below the axis counts as positive for distance".
- "State when the particle is momentarily at rest": "where the graph crosses the time axis, so $v=0$". Say "$v=0$", not "$s=0$".
- "At what time is the particle farthest from the start?": give the time when $v$ changes from positive to negative (or the reverse) and say why.
- "Sketch the graph": label axes, mark key values and times, correct shape for constant or changing acceleration.
- "Deduce" or "hence": use the previous part's result directly; the scheme looks for a link such as using the area just computed.
- "Describe the motion" answers need values, directions and time intervals: "from $t=3$ to $t=8\ \text{s}$, constant velocity $12\ \text{m/s}$".
- Scheme allowances: accept "speed" wording only when the question asks for speed; for velocity, a sign or a direction is needed.

## Common examiner mistakes

1. Calling the point where a $v$–$t$ graph crosses the axis "the origin". Correct: it is where the particle is at rest; the particle may be far from the origin.
2. Adding the areas below the axis when displacement is asked for. Correct: subtract them.
3. Saying the particle "stops" whenever the graph crosses the axis if the question asked about position. Correct: read which quantity is on the axis.
4. Reading the gradient from a curve without a tangent. Correct: draw or use the tangent.
5. Missing that a negative velocity means moving back towards the origin, so the distance is still increasing. Correct: distance always adds up.
6. Forgetting that a peak on a $s$–$t$ graph means a change of direction. Correct: gradient is zero there and the sign of the gradient changes.
7. Mixing units: giving area in m/s or gradient in m. Correct: area of $v$–$t$ is in m; gradient is in m/s².

## Self-check quiz

1. On a velocity–time graph, what does the point where the graph crosses the time axis tell you?
2. A $v$–$t$ graph has area $30\ \text{m}$ above the axis and area $12\ \text{m}$ below. Find the displacement and total distance.
3. A particle has $v=6-2t\ \text{m/s}$ for $0\le t\le5$. Find when it is at rest, its displacement at $t=5$ and the total distance travelled.
4. A $s$–$t$ graph is a straight line from $(0,2)$ to $(4,-6)$. Find the velocity.
5. On a $v$–$t$ graph, what does a horizontal section mean?
6. A particle starts at the origin and its $v$–$t$ graph has two triangular areas of equal size, the first above the axis and the second below. When is it back at the origin, and how far does it travel in total?
7. Explain what a peak on a displacement–time graph tells you about the velocity.
8. A particle moves with velocity $v=t^2-4$ for $0\le t\le3$. Find the signed area from $t=2$ to $t=3$ and say what it means.

```youtube
id: G_vVsM_Y_x4
title: Velocity-Time Graphs - Year 1 Mechanics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. $v=0$ there: the particle is momentarily at rest (1) and changes direction if the graph crosses from one side to the other (1).
2. Displacement $=30-12=18\ \text{m}$ (A1). Distance $=30+12=42\ \text{m}$ (A1).
3. $6-2t=0$ gives $t=3\ \text{s}$ (A1). $\int_0^5(6-2t)\,dt=\left[6t-t^2\right]_0^5=30-25=5\ \text{m}$ (M1, A1). Distance: area above $0$–$3$: $6(3)-9=9\ \text{m}$; area below $3$–$5$: $2\ \text{m}$; total $11\ \text{m}$ (A1).
4. $v=\dfrac{-6-2}{4}=-2\ \text{m/s}$ (M1, A1).
5. Constant velocity ($a=0$) (A1).
6. At the end of the second triangle, when the net area is zero (1). Total distance $=2\times$ the area of one triangle (1).
7. The gradient is zero at the peak, so $v=0\ \text{m/s}$ there (1): a turning point, where the particle reverses direction (1).
8. $\int_2^3(t^2-4)\,dt=\left[\tfrac{t^3}{3}-4t\right]_2^3=(9-12)-(\tfrac83-8)=-3-(-5.333)=2.33\ \text{m}$ (M1, A1). It is the displacement during that second, $2.33\ \text{m}$ in the positive direction (A1).
