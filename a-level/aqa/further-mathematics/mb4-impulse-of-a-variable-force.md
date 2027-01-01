**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MB4.

## What you need to know

**Analogy:** a constant force is like paying the same amount into a savings account every week; a variable force is like paying different amounts each week. The total saved is the sum of all the payments, which for a changing force is the area under the graph against time.

In MB3 the force was constant, so impulse was $J = Ft$. Many real forces change with time: a golf club hitting a ball, a rocket engine firing, air resistance while a parachute opens. For a force $F(t)$ that varies with time, define the impulse as the limit of a sum of small $F\,dt$ terms:

$$J = \int_{t_1}^{t_2} F\,dt$$

where $F$ is the force in newtons at time $t$ seconds, and $t_1$ to $t_2$ are the start and end times in seconds. The impulse $J$ is in $\text{N s}$.

### Linking a variable force to momentum

1. Newton's second law in its general form is $F = \dfrac{d(mv)}{dt}$, the rate of change of momentum.
2. If the mass is constant, $F = m\dfrac{dv}{dt}$.
3. Integrate both sides over the interval from $t_1$ to $t_2$:

$$\int_{t_1}^{t_2} F\,dt = \int_{t_1}^{t_2} m\,dv = m v_2 - m v_1$$

So the impulse of a variable force equals the change in momentum, exactly as for a constant force:

$$J = \int_{t_1}^{t_2} F\,dt = m v - m u$$

This is the **impulse–momentum theorem** for a variable force. The theorem holds for any force, constant or not.

### The force–time graph

If you are given a graph of $F$ against $t$, the impulse is the **area between the graph and the time axis** from $t_1$ to $t_2$. Areas above the axis are positive impulse (in the direction of $F$) and areas below are negative. Split the area into rectangles, triangles and trapezia, or use a known shape.

### Average force

A changing force is often described by the **average force** $\bar F$ that would give the same impulse over the same time:

$$\bar F = \dfrac{J}{\Delta t} = \dfrac{1}{\Delta t}\int_{t_1}^{t_2} F\,dt$$

For a force that rises evenly from $0$ to $F_{\max}$, the average is $\frac12 F_{\max}$; for a constant force it is just $F$.

### Variable force along the direction of motion

If a body is also subject to a constant force such as weight or friction, use the resultant: $F_{\text{net}}(t) = F(t) - R$ for a body driven against a constant resistance $R$. Then $J_{\text{net}} = \int (F-R)\,dt = m(v-u)$. Alternatively apply the impulse–momentum theorem to the driving force alone and to the resistance separately, then add the impulses as vectors.

### Impulse as a vector

If a variable force acts in two dimensions, with components $F_x(t)$ and $F_y(t)$, then the impulse has components

$$J_x = \int_{t_1}^{t_2} F_x\,dt, \qquad J_y = \int_{t_1}^{t_2} F_y\,dt$$

so $\mathbf{J} = J_x\mathbf{i}+J_y\mathbf{j}$ and $|\mathbf{J}| = \sqrt{J_x^2+J_y^2}$. The change in velocity is $\mathbf{v}-\mathbf{u} = \mathbf{J}/m$.

### Method for a variable-force impulse question

1. Write the force as a function of time, or read the force–time graph.
2. If needed, subtract any constant resistance to get the resultant force, or treat each force separately.
3. Integrate $F$ from the lower time limit to the upper limit (or find the signed area under the graph).
4. Equate the impulse to $mv - mu$ and solve for the final velocity, or for the mass, or for the time.
5. Add units ($\text{N s}$ for impulse, $\text{m s}^{-1}$ for velocity) and state any direction.

## Key terms

| Term | Meaning |
| --- | --- |
| Variable force | A force whose size (or direction) changes with time. |
| Impulse of a variable force | $\int_{t_1}^{t_2} F\,dt$, in $\text{N s}$; equal to the change in momentum. |
| Impulse–momentum theorem | $J = mv - mu$; holds for constant and variable forces. |
| Force–time graph | A graph of force against time; the area under it is the impulse. |
| Average force | $\bar F = J/\Delta t$, the constant force giving the same impulse in the same time. |
| Resultant force | The net force after combining all forces acting on the body. |
| Integrate | Find the area under a curve by calculus; $\int t^n\,dt = \dfrac{t^{n+1}}{n+1}+C$. |
| Definite integral | The value $\int_{t_1}^{t_2} F\,dt$ between the limits $t_1$ and $t_2$, a number, not a function. |
| Rate of change of momentum | $F = \dfrac{d(mv)}{dt}$; Newton's second law in general form. |
| Newton second | The unit of impulse; $1\,\text{N s} = 1\,\text{kg m s}^{-1}$. |
| Sign convention | The positive direction chosen before writing signed impulses and velocities. |
| Component | The part of a vector along an axis, used to handle 2D forces. |
| Magnitude | The size of a vector, $\sqrt{J_x^2+J_y^2}$ for an impulse in 2D. |

## Worked examples

### Example 1: integrating a polynomial force (4 marks)

A force $F = (3t^2+2)\,\text{N}$ acts on a stationary $4\,\text{kg}$ body for $2\,\text{s}$. Find the velocity of the body after the force has acted.

Solution: $J = \int_0^2 (3t^2+2)\,dt = \left[t^3+2t\right]_0^2 = (8+4)-0 = 12\,\text{N s}$ (M1 for integrating, A1 for 12). Then $J = m(v-u)$ gives $12 = 4(v-0)$, so $v = 3\,\text{m s}^{-1}$ (M1 A1).

### Example 2: finding the final speed from a force proportional to time (4 marks)

A particle of mass $0.5\,\text{kg}$ moves at $6\,\text{m s}^{-1}$. A force $F = 12t\,\text{N}$ acts on it for $2\,\text{s}$ in the direction of motion. Find the speed after $2\,\text{s}$.

Solution: $J = \int_0^2 12t\,dt = \left[6t^2\right]_0^2 = 24\,\text{N s}$ (M1 A1). $m(v-u) = J$ gives $0.5(v-6) = 24$, so $v = 6+48 = 54\,\text{m s}^{-1}$ (M1 A1).

### Example 3: impulse from a triangular force–time graph (5 marks)

The force on a ball of mass $0.25\,\text{kg}$, at rest on a smooth surface, rises uniformly from $0$ to $200\,\text{N}$ in $0.05\,\text{s}$ and then drops instantly to zero. Find the impulse and the speed of the ball just after the impulse.

Solution: The graph is a triangle with base $0.05\,\text{s}$ and height $200\,\text{N}$. Impulse = area $= \frac12\times0.05\times200 = 5\,\text{N s}$ (M1 A1). Average force $= \dfrac{5}{0.05} = 100\,\text{N}$, but the speed follows from the impulse: $mv = 5$, so $v = \dfrac{5}{0.25} = 20\,\text{m s}^{-1}$ (M1 A1). Direction: along the direction of the force (A1).

### Example 4: a force that changes sign (6 marks)

A body of mass $3\,\text{kg}$ moves at $5\,\text{m s}^{-1}$ in the positive direction. A force $F = (6-2t)\,\text{N}$ acts on it for $4\,\text{s}$ in the direction of its motion. Find the speed after $4\,\text{s}$ and the time at which the force is instantaneously zero.

Solution: $J = \int_0^4 (6-2t)\,dt = \left[6t-t^2\right]_0^4 = (24-16)-0 = 8\,\text{N s}$ (M1 A1). $3(v-5) = 8$, so $v = 5+\dfrac83 = \dfrac{23}{3} \approx 7.67\,\text{m s}^{-1}$ (M1 A1). The force is zero when $6-2t = 0$, that is $t = 3\,\text{s}$ (M1 A1). After $t = 3\,\text{s}$ the force acts against the motion, but the earlier positive impulse is larger, so the speed still rises overall.

### Example 5: vector impulse of a variable force (4 marks)

A force $\mathbf{F} = (4t\,\mathbf{i} + 3\,\mathbf{j})\,\text{N}$ acts on a particle for $2\,\text{s}$. Find the impulse as a vector and its magnitude.

Solution: $J_x = \int_0^2 4t\,dt = \left[2t^2\right]_0^2 = 8\,\text{N s}$ (M1), $J_y = \int_0^2 3\,dt = \left[3t\right]_0^2 = 6\,\text{N s}$ (A1). $\mathbf{J} = (8\mathbf{i}+6\mathbf{j})\,\text{N s}$ (A1), $|\mathbf{J}| = \sqrt{8^2+6^2} = 10\,\text{N s}$ (A1).

## Exam technique and mark-scheme wording

- Write the definition first: "impulse $= \int F\,dt$" (or "area under the force–time graph"). This is often a method mark on its own.
- Show the limits of the integral, $\int_0^2$ or $\int_{t_1}^{t_2}$, and the antiderivative in square brackets before you substitute. An unsupported answer loses the method mark even if the number is right.
- For a variable force problem where the question gives $F$ in terms of $t$, check whether a constant resistance is also present. If so, write the resultant $F - R$ inside one integral or subtract the resistance impulse $R\Delta t$.
- When the force changes sign, do not split the integral unless you are asked for distance or total "effort": the net impulse is the signed integral $\int F\,dt$. If the question asks for the total impulse exerted (for example "the total push"), the mark scheme usually means the net impulse.
- "Find the average force" means $\bar F = J/\Delta t$. A common mark scheme note is to allow follow-through from an earlier impulse, so state $J$ clearly.
- For vector questions, integrate each component separately and give the answer as a column or $\mathbf{i},\mathbf{j}$ vector with units; give the magnitude only if it is asked for.
- Units: impulse in $\text{N s}$, average force in $\text{N}$, velocity in $\text{m s}^{-1}$, mass in $\text{kg}$, time in $\text{s}$. Missing units on the final answer lose an accuracy mark.
- AO2 questions ask you to explain why the average force from a graph differs from the peak force: the force varies, and the constant average force would produce the same impulse (same area).

## Common examiner mistakes

1. **Using $J = Ft$ with the force at one instant.** For a variable force you must integrate $F$ over the time, or take the area under the graph. Correct version: $J = \int F\,dt$.
2. **Forgetting the square bracket and limits.** Evaluating $\int (3t^2+2)\,dt$ gives $t^3+2t+C$; you must subtract the value at the lower limit. Correct version: $\left[t^3+2t\right]_0^2$.
3. **Sign errors after the force changes sign.** When $F$ goes negative, the later part of the integral subtracts from the impulse. Correct version: integrate through the whole interval with the signed force.
4. **Dividing the impulse by the wrong time to get the average force.** Use the full interval $\Delta t = t_2-t_1$. For a triangular graph the average force is half the peak value, not the peak.
5. **Mixing up momentum and force.** Change in momentum is $\int F\,dt$; the rate of change of momentum is $F$ itself. Correct version: use $mv-mu = J$, not $F = mv-mu$.
6. **Forgetting the mass is constant only in the simple form.** The relation $F = m\dfrac{dv}{dt}$ assumes constant mass; the safer form is $F = \dfrac{d(mv)}{dt}$.
7. **Computing the magnitude before the components of $\mathbf{J}$.** Resolve and integrate each component, then find the magnitude. Do not integrate the magnitude of the force.
8. **Ignoring the direction of the initial velocity.** If the body moves against the positive direction, $u$ is negative in $J = m(v-u)$.

## Self-check quiz

1. State the formula for the impulse of a variable force in one dimension, and say what it equals in terms of momentum.
2. A force $F = 4t\,\text{N}$ acts for $3\,\text{s}$ on a $2\,\text{kg}$ body at rest. Find the impulse and the final speed.
3. A force–time graph is a triangle of base $0.04\,\text{s}$ and height $300\,\text{N}$. Find the impulse. If this impulse acts on a $0.3\,\text{kg}$ ball at rest, find its speed.
4. Define the average force for a variable force over time $\Delta t$.
5. A force $F = (10-t)\,\text{N}$ acts on a $1\,\text{kg}$ body moving at $4\,\text{m s}^{-1}$ in the direction of the force. Find the impulse over the first $5\,\text{s}$ and the speed after $5\,\text{s}$.
6. Derive $J = mv - mu$ from $F = \dfrac{d(mv)}{dt}$.
7. What does the area under a force–time graph represent, and what does an area below the time axis mean?
8. A force $F = 3t^2\,\text{N}$ acts from $t = 0$ to $t = 2\,\text{s}$ on a $0.5\,\text{kg}$ body at rest. Find the speed after $2\,\text{s}$.

## Self-check answers

1. $J = \int_{t_1}^{t_2} F\,dt$ (M1). It equals the change in momentum, $J = mv-mu$ (A1).
2. $J = \int_0^3 4t\,dt = \left[2t^2\right]_0^3 = 18\,\text{N s}$ (M1 A1). $2(v-0) = 18$, so $v = 9\,\text{m s}^{-1}$ (M1 A1).
3. Area $= \frac12\times0.04\times300 = 6\,\text{N s}$ (M1 A1). $0.3v = 6$, so $v = 20\,\text{m s}^{-1}$ (M1 A1).
4. $\bar F = \dfrac{J}{\Delta t} = \dfrac{1}{\Delta t}\int_{t_1}^{t_2} F\,dt$, the constant force that delivers the same impulse in the same time (M1 A1).
5. $J = \int_0^5 (10-t)\,dt = \left[10t-\dfrac{t^2}{2}\right]_0^5 = 50-12.5 = 37.5\,\text{N s}$ (M1 A1). $1(v-4) = 37.5$, so $v = 41.5\,\text{m s}^{-1}$ (M1 A1).
6. $F = \dfrac{d(mv)}{dt}$ with constant mass $m$ gives $F = m\dfrac{dv}{dt}$ (M1). Integrating from $t_1$ to $t_2$: $\int F\,dt = m\int dv = m(v-u)$ (M1 A1). So $J = mv-mu$ (A1).
7. It represents the impulse of the force over the time interval (M1). An area below the time axis is a negative impulse, in the direction opposite to the positive direction (A1).
8. $J = \int_0^2 3t^2\,dt = \left[t^3\right]_0^2 = 8\,\text{N s}$ (M1 A1). $0.5v = 8$, so $v = 16\,\text{m s}^{-1}$ (M1 A1).
