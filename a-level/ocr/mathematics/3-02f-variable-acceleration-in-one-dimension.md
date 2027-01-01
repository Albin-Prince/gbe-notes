**Specification:** OCR A Level Mathematics A H240 — 3.02f Variable acceleration in one dimension (Kinematics).

## What you need to know

In 3.02d and 3.02e the acceleration was constant, so the suvat equations worked. Many real motions do not have constant acceleration: a car pulling away, a ball thrown up and stopped by drag, a particle whose position is given by a formula such as $s=t^3-6t^2$. When acceleration changes with time, you use **calculus** instead.

**Analogy:** a car's speedometer reads speed and a stopwatch reads time. The distance chart is the "total so far". If you know the distance chart, the slope gives speed and the bend gives acceleration. If you know only the acceleration, you add up (integrate) to rebuild speed, then add up again to rebuild distance. The starting readings set where the two graphs begin.

### 1. The calculus links

For motion in a straight line, write displacement $s$ (m) as a function of time $t$ (s), measured from a fixed origin with a stated positive direction:

$$v=\frac{ds}{dt},\qquad a=\frac{dv}{dt}=\frac{d^2s}{dt^2}.$$

- **Velocity** $v$ (m/s) is the rate of change of displacement: the gradient of the $s$–$t$ graph.
- **Acceleration** $a$ (m/s²) is the rate of change of velocity: the gradient of the $v$–$t$ graph.
- Going the other way (integration):

$$v=\int a\,dt,\qquad s=\int v\,dt.$$

Each integration adds one arbitrary constant. Find each constant from the **initial conditions** (for example $s=0$ at $t=0$, or $v=3$ when $t=0$).

### 2. Numbered method for a variable-acceleration question

1. Write down the given expression for $s(t)$, $v(t)$ or $a(t)$ and check the units and the stated positive direction.
2. Decide the direction of the link you need: differentiate to go $s \to v \to a$; integrate to go $a \to v \to s$.
3. Differentiate term by term, or integrate term by term (add 1 to the power, divide by the new power).
4. Use the initial condition to find the constant of integration.
5. Answer the question asked: a value, an exact form, units, or a stated number of significant figures.

### 3. Key phrases and what they mean

- **Instantaneously at rest:** $v=0$ at that instant (the particle may then reverse).
- **Maximum or minimum displacement:** solve $v=\frac{ds}{dt}=0$.
- **Maximum or minimum velocity:** solve $a=\frac{dv}{dt}=0$.
- **Turning point of the motion:** a time when $v=0$ and the sign of $v$ changes.
- **Displacement between two times:** $s(t_2)-s(t_1)$, or the definite integral $\int_{t_1}^{t_2} v\,dt$.
- **Total distance travelled:** add the sizes of each separate displacement, splitting the time at every instant when $v=0$.
- **Average velocity** $=$ total displacement $\div$ time; **average speed** $=$ total distance $\div$ time.

### 4. When suvat still applies

If the acceleration is constant, the calculus results reduce to the suvat equations: for $a$ constant, $v=at+u$ and $s=\frac12at^2+ut$. Use suvat only when $a$ is constant; if $a$ is a function of $t$ (or of $s$ or $v$), use calculus. Do not mix the two in one motion.

### 5. Using definite integrals for distance

For $0 \le t \le T$, the distance travelled is

$$\text{distance}=\int_0^T \lvert v\rvert\,dt,$$

which you evaluate by splitting at the times when $v=0$ and integrating each piece separately. This matters because an integral that goes "backwards" gives a negative number that cancels the forward part.

## Key terms

| Term | Meaning |
|---|---|
| Displacement $s$ | Distance from a fixed origin in a stated positive direction, in m. It can be negative. |
| Velocity $v$ | Rate of change of displacement, $v=\frac{ds}{dt}$, in m/s. It has a sign. |
| Speed | The magnitude $\lvert v\rvert$, in m/s. It is never negative. |
| Acceleration $a$ | Rate of change of velocity, $a=\frac{dv}{dt}=\frac{d^2s}{dt^2}$, in m/s². |
| Variable acceleration | Acceleration that changes with time (or with $s$ or $v$), so suvat cannot be used. |
| Initial condition | A known value such as $s=0$ or $v=2$ at $t=0$; it fixes the constant of integration. |
| Instantaneously at rest | The particle has $v=0$ at that instant. |
| Constant of integration | The arbitrary constant added when integrating; find it from the initial condition. |
| Turning point | A time when $v=0$ and the particle changes direction. |
| Average velocity | Total displacement divided by total time. |
| Average speed | Total distance travelled divided by total time. |
| Definite integral | $\int_{t_1}^{t_2} v\,dt$, equal to the displacement from $t_1$ to $t_2$. |

## Worked examples

### Example 1 (differentiate)

A particle moves along a straight line with displacement $s=t^3-6t^2+9t$ m for $t \ge 0$, where $t$ is in seconds. Find (a) the velocity and acceleration at any time, (b) the times when the particle is instantaneously at rest, (c) the distance travelled in the first 4 seconds.

(a) $v=\frac{ds}{dt}=3t^2-12t+9$ m/s (M1 for $3t^2-12t+9$) (A1). $a=\frac{dv}{dt}=6t-12$ m/s² (M1) (A1).

(b) Set $v=0$: $3t^2-12t+9=0 \Rightarrow t^2-4t+3=0 \Rightarrow (t-1)(t-3)=0$, so $t=1$ or $t=3$ (M1 for factorising or formula) (A1) (A1).

(c) Track the value of $s$: $s(0)=0$, $s(1)=1-6+9=4$ m, $s(3)=27-54+27=0$ m, $s(4)=64-96+36=4$ m (M1 for values at $t=1,3,4$). The particle goes $0\to4$ m, then $4\to0$ m, then $0\to4$ m. Total distance $=4+4+4=12$ m (M1 for adding the sizes of the three parts) (A1).

### Example 2 (integrate)

A particle has acceleration $a=6t-4$ m/s², with initial velocity $3$ m/s at $t=0$ and displacement $0$ at $t=0$. Find the velocity and displacement at time $t$, the acceleration when the velocity is a minimum, and the velocity at that time.

1. $v=\int (6t-4)\,dt=3t^2-4t+c$ (M1 for integrating). At $t=0$, $v=3$ gives $c=3$, so $v=3t^2-4t+3$ m/s (A1).
2. $s=\int (3t^2-4t+3)\,dt=t^3-2t^2+3t+k$ (M1). At $t=0$, $s=0$ gives $k=0$, so $s=t^3-2t^2+3t$ m (A1).
3. Velocity is a minimum when $a=\frac{dv}{dt}=0$: $6t-4=0 \Rightarrow t=\frac{2}{3}$ s (M1) (A1).
4. Substitute $t=\frac23$: $v=3\left(\frac49\right)-4\left(\frac23\right)+3=\frac43-\frac83+3=\frac53 \approx 1.67$ m/s (M1) (A1). Check $a$ changes from negative to positive there, so it is a minimum of $v$.

### Example 3 (displacement, distance and average speed)

A particle moves on a straight line with velocity $v=2t-4$ m/s for $0 \le t \le 5$, and starts at the origin. Find the displacement and the total distance in this time, and the average velocity and average speed.

1. $s=\int (2t-4)\,dt=t^2-4t+c$; $s(0)=0$ gives $c=0$ (M1) (A1).
2. Displacement in $0 \le t \le 5$ is $s(5)-s(0)=25-20=5$ m (M1) (A1).
3. $v=0$ when $t=2$. Here $s(2)=4-8=-4$ m, so the particle moves $4$ m backwards, then $s(5)=5$ m is $9$ m forward (M1 for $s(2)=-4$ and splitting at $t=2$). Total distance $=4+9=13$ m (A1).
4. Average velocity $=\frac{5}{5}=1$ m/s (B1). Average speed $=\frac{13}{5}=2.6$ m/s (B1).

### Example 4 (definite integral)

A particle has velocity $v=4t-t^2$ m/s. Find its displacement from $t=1$ to $t=4$.

1. Displacement $=\int_1^4 (4t-t^2)\,dt$ (M1).
2. Integrate: $\left[2t^2-\frac{t^3}{3}\right]_1^4$ (M1 for $2t^2$ and $-\frac{t^3}{3}$).
3. At $t=4$: $32-\frac{64}{3}=\frac{32}{3}$. At $t=1$: $2-\frac13=\frac53$ (M1 for substituting limits).
4. Displacement $=\frac{32}{3}-\frac53=\frac{27}{3}=9$ m (A1). Since $v=4t-t^2=t(4-t) \ge 0$ on $1\le t\le 4$, this displacement also equals the distance travelled.

## Exam technique and mark-scheme wording

- "Find the velocity" or "find an expression for the velocity": differentiate term by term. An unexplained correct derivative earns the method mark; the simplified correct expression earns the accuracy mark.
- "Given that the particle is initially at rest" or "initially at $O$": this is the initial condition. Integrate first, then use it to find the constant. A missing $+c$ or wrong $c$ usually costs the final accuracy mark only, so still show the integration.
- "Find the acceleration when $v$ is a minimum" (or maximum): differentiate $v$ to get $a$, solve $a=0$, then substitute back into $v$. Justify it is a minimum (for example $a$ changes from negative to positive, or $d^2v/dt^2>0$). A bare answer can lose the reasoning mark.
- "Find the distance travelled in the first $T$ seconds": split at each time when $v=0$ and add the sizes of the parts. Integrating straight from $0$ to $T$ gives displacement, which is a common loss.
- "Show that…": write out every step, state the initial condition you used and do not round until the final value.
- For accuracy, give length in m and velocity in m/s unless the question asks for other units. Use 3 significant figures unless the question says otherwise, and keep extra digits in the working.
- If a question says "using calculus" or "is not constant", suvat gains no method marks. If the acceleration is constant, either method is usually accepted, but state $a$ is constant if you use suvat.

## Common examiner mistakes

1. Using suvat with a non-constant acceleration such as $a=6t-4$. Correct: use $v=\int a\,dt$ and $s=\int v\,dt$.
2. Leaving out the constant of integration or giving the wrong one. Correct: write $+c$ and find it from the given initial condition, for example $v=3$ at $t=0$.
3. Forgetting to differentiate again for the acceleration. Correct: $a=\frac{dv}{dt}=\frac{d^2s}{dt^2}$, so from $s=t^3-6t^2+9t$ we get $a=6t-12$, not $3t^2-12t+9$.
4. Treating a negative velocity as "slower". Correct: the sign gives direction; speed is $\lvert v\rvert$.
5. Finding the displacement when the question asks for the distance travelled. Correct: split the time at each $v=0$ and add the sizes of the parts.
6. Mixing dm, cm or km with m without converting. Correct: convert all lengths to m and speeds to m/s before starting.
7. Rounding the initial condition or intermediate values too early. Correct: keep exact fractions, round only at the end.
8. Saying "at rest" for the whole interval after one zero of $v$. Correct: check whether the sign of $v$ changes; the particle often reverses.

## Self-check quiz

1. A particle has displacement $s=t^2-6t+5$ m. Find (a) the velocity when $t=4$, (b) the time when the velocity is zero.
2. A particle has velocity $v=6t^2-2t$ m/s and starts at the origin. Find its displacement when $t=2$.
3. A particle has acceleration $a=4t$ m/s² and is at rest at $t=0$, with displacement $0$ at $t=0$. Find $v$ and $s$ at time $t$.
4. A particle has displacement $s=t^3-3t^2+4$ m for $t \ge 0$. Find the time when the acceleration is zero.
5. A particle has velocity $v=t^2-4t+3$ m/s for $t \ge 0$. Find the times when the particle is instantaneously at rest.
6. A particle moves with velocity $v=3t-6$ m/s for $0 \le t \le 4$, starting at the origin. Find the distance travelled.
7. Explain why the definite integral $\int_0^5 (2t-4)\,dt$ is not the distance travelled in Example 3.

```youtube
id: HvnG05KO0nU
title: Variable Acceleration - Year 1 Mechanics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. (a) $v=\frac{ds}{dt}=2t-6$ (M1); at $t=4$, $v=8-6=2$ m/s (A1). (b) $2t-6=0 \Rightarrow t=3$ s (A1).
2. $s=\int (6t^2-2t)\,dt=2t^3-t^2+c$ (M1); $s(0)=0 \Rightarrow c=0$ (A1); $s(2)=16-4=12$ m (A1).
3. $v=\int 4t\,dt=2t^2+c$; $v(0)=0 \Rightarrow c=0$, so $v=2t^2$ m/s (M1) (A1). $s=\int 2t^2\,dt=\frac{2t^3}{3}+k$; $s(0)=0 \Rightarrow k=0$, so $s=\frac{2t^3}{3}$ m (M1) (A1).
4. $v=3t^2-6t$ m/s (M1); $a=6t-6$ m/s² (M1); $a=0 \Rightarrow t=1$ s (A1).
5. $t^2-4t+3=(t-1)(t-3)=0$, so $t=1$ s and $t=3$ s (M1 for factorising) (A1) (A1).
6. $s=\int (3t-6)\,dt=1.5t^2-6t+c$; $s(0)=0 \Rightarrow c=0$ (M1). $v=0$ at $t=2$; $s(2)=6-12=-6$ m and $s(4)=24-24=0$ m (M1). Distance $=6+6=12$ m (A1).
7. The integral adds signed displacements: the part from $t=0$ to $t=2$ is negative ($-4$ m) and cancels 4 m of the forward motion, while distance adds the sizes of both parts, giving $13$ m instead of $5$ m (B1) (B1).
