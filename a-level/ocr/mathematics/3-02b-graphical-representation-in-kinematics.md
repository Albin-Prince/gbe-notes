**Specification:** OCR A Level Mathematics A H240 — 3.02b Graphical representation in kinematics (Kinematics).

## What you need to know

**Analogy:** a journey filmed from a moving car's speedometer: the speedometer trace is the velocity–time graph, the gradient of the trace tells you how hard the driver presses the pedal, and the distance on the trip meter is the area under the trace.

### The two main graphs

A kinematics graph shows one quantity against time $t$. Time is always on the horizontal axis.

| Graph | Gradient gives | Area under the graph gives |
|---|---|---|
| Displacement $s$ against time $t$ | Velocity $v=\dfrac{ds}{dt}$ | (no physical meaning) |
| Velocity $v$ against time $t$ | Acceleration $a=\dfrac{dv}{dt}$ | Displacement $s=\int v\,dt$ |
| Acceleration $a$ against time $t$ | (nothing needed) | Change in velocity $\Delta v=\int a\,dt$ |

All three come from the calculus definitions: gradient is a derivative, area is an integral. The sign of the gradient and of the area counts too, because displacement, velocity and acceleration are vectors.

### Displacement–time graphs

1. A **straight** section means constant velocity: its gradient is the velocity.
2. A **horizontal** section means $s$ is not changing, so $v=0$: the particle is at rest.
3. A section that slopes **downwards** means negative velocity (moving back).
4. A **curve** means velocity is changing, so the particle is accelerating. The gradient of the tangent at a point gives the instantaneous velocity.
5. A **turning point** (peak or trough) is a moment when the gradient is zero, so $v=0$ at that instant only.

Gradient of a straight line from $(t_1,s_1)$ to $(t_2,s_2)$: $v=\dfrac{s_2-s_1}{t_2-t_1}$.

### Velocity–time graphs

1. Gradient $=\dfrac{v_2-v_1}{t_2-t_1}=a$. A straight section means constant acceleration.
2. A horizontal section means constant velocity ($a=0$).
3. Area between the graph and the time axis equals the displacement. **Above** the axis is positive displacement; **below** the axis is negative displacement.
4. To find the area, split the region into rectangles, triangles and trapeziums:

| Shape | Area |
|---|---|
| Rectangle | base $\times$ height |
| Triangle | $\tfrac12\times$ base $\times$ height |
| Trapezium | $\tfrac12(a+b)h$ with parallel sides $a,b$ and height (gap between them) $h$ |

5. Units: gradient of a $v$–$t$ graph is m/s ÷ s = m/s². Area is m/s × s = m. A mismatch of units means a mistake.

### Sketching a graph from a description

1. Mark the key times on the time axis.
2. Work out the velocity at the start and end of each stage.
3. Join the points with straight lines for constant acceleration; use curves for changing acceleration.
4. Check that the areas match the distances in the question.

## Key terms

| Term | Meaning |
|---|---|
| Displacement–time graph | A graph of position against time; its gradient is velocity. |
| Velocity–time graph | A graph of velocity against time; its gradient is acceleration and its signed area is displacement. |
| Acceleration–time graph | A graph of acceleration against time; the area under it is the change in velocity. |
| Gradient | Slope of a graph: change in the vertical quantity divided by change in time. |
| Signed area | Area counted positive above the time axis and negative below it. |
| Constant acceleration | Motion with a straight-line $v$–$t$ graph. |
| At rest | $v=0$: a horizontal point on a $s$–$t$ graph, or the graph crossing the time axis on a $v$–$t$ graph. |
| Turning point | A peak or trough on a $s$–$t$ graph, where the particle reverses direction. |
| Instantaneous velocity | The gradient of the tangent to a $s$–$t$ graph at that moment. |
| Trapezium rule for area | Splitting a $v$–$t$ region into trapeziums to find displacement. |

## Worked examples

### Example 1: area under a velocity–time graph

A train starts from rest, reaches $10\ \text{m/s}$ in 5 s, holds that speed for 6 s, then stops in 4 s, accelerating uniformly at each stage. Find the total displacement and the accelerations.

1. Stage 1 (triangle): $s_1=\tfrac12\times5\times10=25\ \text{m}$. (M1)
2. Stage 2 (rectangle): $s_2=6\times10=60\ \text{m}$. (A1)
3. Stage 3 (triangle): $s_3=\tfrac12\times4\times10=20\ \text{m}$. (A1)
4. Total displacement $=25+60+20=105\ \text{m}$. (A1)
5. Accelerations from gradients: start $a_1=\dfrac{10-0}{5}=2\ \text{m/s}^2$; stop $a_3=\dfrac{0-10}{4}=-2.5\ \text{m/s}^2$. (M1, A1)
6. Average velocity $=\dfrac{105}{15}=7\ \text{m/s}$. (A1)

### Example 2: reading a displacement–time graph

A particle's displacement–time graph is straight: it rises from $0$ to $8\ \text{m}$ in 4 s, stays at $8\ \text{m}$ from $t=4$ to $t=10\ \text{s}$, then falls to $0\ \text{m}$ at $t=12\ \text{s}$. Describe the motion.

1. $0\le t\le4$: $v=\dfrac{8-0}{4}=2\ \text{m/s}$ in the positive direction. (M1, A1)
2. $4\le t\le10$: gradient $=0$, so $v=0$: the particle is at rest at $s=8\ \text{m}$. (A1)
3. $10\le t\le12$: $v=\dfrac{0-8}{2}=-4\ \text{m/s}$: the particle travels at $4\ \text{m/s}$ back towards the origin. (M1, A1)
4. It reaches the origin at $t=12\ \text{s}$. (A1)

### Example 3: trapezium area

A cyclist's velocity increases uniformly from $4\ \text{m/s}$ at $t=0$ to $14\ \text{m/s}$ at $t=10\ \text{s}$. Find the acceleration and the displacement.

1. $a=\dfrac{14-4}{10}=1\ \text{m/s}^2$. (A1)
2. Area is a trapezium: $s=\tfrac12(4+14)\times10$. (M1)
3. $s=\tfrac12\times18\times10=90\ \text{m}$. (A1)
4. Check with the formula: $s=\dfrac{(u+v)t}{2}=\dfrac{(4+14)\times10}{2}=90\ \text{m}$. (A1)

### Example 4: sketching from a description

A ball is thrown vertically upwards at $20\ \text{m/s}$ from ground level ($g=10\ \text{m/s}^2$ for this sketch), stops at the top and returns to ground level. Sketch its velocity–time graph and use it to find the time of flight and maximum height.

1. The graph is one straight line from $v=20$ at $t=0$, through $v=0$ at $t=2$ (gradient $-10$), to $v=-20$ at $t=4$. (M1)
2. Gradient $=-10$ at every point, so $a=-10\ \text{m/s}^2$ throughout. (A1)
3. Area above the axis for $0\le t\le2$: $\tfrac12\times2\times20=20\ \text{m}$, so maximum height $=20\ \text{m}$. (M1, A1)
4. Area below the axis for $2\le t\le4$: $\tfrac12\times2\times(-20)=-20\ \text{m}$, so net displacement is $0$: the ball has returned to ground level at $t=4\ \text{s}$. (M1, A1)

## Exam technique and mark-scheme wording

- "Find the acceleration from the graph": look for the gradient. M1 for reading two points from the straight section. A1 for the value with units. "Gradient at a point" on a curve means a tangent.
- "Find the displacement" on a $v$–$t$ graph: the scheme wants the area method (M1) and the correct value with units (A1). Write the split shapes, e.g. "$\tfrac12(5)(10)+6(10)+\tfrac12(4)(10)$".
- "Sketch" means axes labelled, key values marked, correct shape. A sketch does not need graph paper accuracy, but a missing axis label loses the mark.
- "Show that the particle is momentarily at rest": refer to the gradient being zero, or the $v$–$t$ graph crossing the time axis.
- "Calculate the total distance": add the areas treating every region as positive. "Find the displacement": subtract the area below the axis.
- "Describe the motion": quote velocity or acceleration with values and directions for each stage: "constant velocity of $2\ \text{m/s}$ positive direction for 4 s", then "at rest", and so on.
- Units: m, m/s, m/s² on every answer. A wrong unit can lose the A1 mark.
- In AO3 questions the scheme accepts "the model assumes constant acceleration" and the effect (the graph is drawn with straight lines).

## Common examiner mistakes

1. Reading the area under a $s$–$t$ graph as displacement. Correct: the displacement is on the axis; the area is meaningless.
2. Treating gradient and area as the same. Correct: on a $v$–$t$ graph, gradient gives acceleration and area gives displacement.
3. Using speed when the gradient is negative. Correct: a negative gradient is negative velocity.
4. Forgetting to subtract the area below the time axis. Correct: use signed areas for displacement.
5. Splitting a shape wrongly, e.g. treating a rising line from $4$ to $14\ \text{m/s}$ as a triangle. Correct: it is a trapezium with parallel sides 4 and 14.
6. Leaving the axis values out of a sketch. Correct: label the axes and mark the key values and the times.
7. Confusing "at rest" on a $s$–$t$ graph (horizontal) with "at rest" on a $v$–$t$ graph ($v=0$ on the axis). Correct: check which graph it is first.

## Self-check quiz

1. State what the gradient of a velocity–time graph and the area under it represent.
2. A velocity–time graph shows a straight line from $(0,0)$ to $(4,12)$. Find the acceleration and the displacement.
3. A particle's displacement–time graph is a straight line from $(0,0)$ to $(6,15)$ then horizontal to $t=10$. Find the velocity on each section.
4. A car's velocity rises uniformly from $8\ \text{m/s}$ to $20\ \text{m/s}$ in 6 s. Find the acceleration and the displacement.
5. A velocity–time graph has a triangle of area $24\ \text{m}$ above the axis and a triangle of area $6\ \text{m}$ below the axis. Find the displacement and the total distance travelled.
6. A particle has $s$–$t$ graph with a peak at $t=3\ \text{s}$. What is its velocity at that instant?
7. Explain why the area under an acceleration–time graph has units of m/s.
8. A ball is thrown up at $15\ \text{m/s}$. With $g=9.8\ \text{m/s}^2$, find the time until it comes back to the same height.

```youtube
id: 0tV9bcGM4hA
title: Displacement-Time Graphs - Year 1 Mechanics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. Gradient $=$ acceleration (1); area $=$ displacement (1).
2. $a=\dfrac{12}{4}=3\ \text{m/s}^2$ (A1). $s=\tfrac12\times4\times12=24\ \text{m}$ (M1, A1).
3. $0\le t\le6$: $v=\dfrac{15}{6}=2.5\ \text{m/s}$ (M1, A1). $6\le t\le10$: $v=0\ \text{m/s}$ (A1).
4. $a=\dfrac{20-8}{6}=2\ \text{m/s}^2$ (A1). $s=\tfrac12(8+20)\times6=84\ \text{m}$ (M1, A1).
5. Displacement $=24-6=18\ \text{m}$ (A1). Total distance $=24+6=30\ \text{m}$ (A1).
6. Zero: the gradient at a peak is zero, so $v=0\ \text{m/s}$ (A1).
7. Acceleration is in m/s² and time in s (1); area is m/s² × s = m/s, the change in velocity (1).
8. Velocity changes from $+15$ to $-15\ \text{m/s}$: $\Delta v=-30\ \text{m/s}$ (M1). $t=\dfrac{\Delta v}{a}=\dfrac{-30}{-9.8}=3.06\ \text{s}$ to 3 s.f. (A1). By symmetry, up and down each take $15/9.8=1.53\ \text{s}$ (A1).
