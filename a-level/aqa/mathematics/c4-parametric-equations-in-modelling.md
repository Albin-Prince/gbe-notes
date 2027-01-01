**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, C4.

## What you need to know

Parametric equations are especially useful in modelling, because many real quantities change with time. If a moving object is at horizontal position $x(t)$ and height $y(t)$ at time $t$, then $t$ is the parameter and $(x(t),y(t))$ is the path of the object. The same ideas model other quantities that change together with a natural parameter, such as an angle or a distance along a track.

**Analogy:** a theme-park ride has a map (the path) and a clock (the parameter). At each time on the clock the ride is at one point on the map. Knowing the map and the timetable tells you where the ride is, how high it goes and when it finishes.

### 1. What the parameter means in a model

- **State the parameter and its units.** For example: "$t$ is the time in seconds after the object is released".
- **State the domain that makes sense.** Time starts at $t=0$; the model usually stops when the object hits the ground or reaches the target, so the domain is $t\ge0$ up to that time.
- **Give the initial position** by substituting $t=0$.
- **Interpret key features**: the starting point, the greatest height, the point where the object lands, and the direction of motion.

### 2. Using a parametric model: method

1. Write down the parameter and its units, and the sensible range for it.
2. Find the starting point by putting the starting value of the parameter (usually $t=0$) into both equations.
3. For a maximum or minimum of $y$, find where the gradient of $y$ with respect to $t$ is zero (if you know differentiation), or complete the square when $y$ is a quadratic in $t$.
4. Find where the object lands by solving $y=0$ (or the stated height), and discard any value outside the domain.
5. Substitute back into $x(t)$ to find the horizontal distance travelled.
6. Convert to Cartesian form when a question asks for the shape of the path, and state the restriction that comes from the domain.

### 3. Cartesian form and its restriction

To convert, eliminate the parameter as usual (make $t$ the subject and substitute, or use $\sin^2\theta+\cos^2\theta=1$). In a model, the Cartesian equation describes the whole curve, so you must state which part the model actually uses. For example, $x=4t$, $y=20-5t^2$ with $t\ge0$ and $y\ge0$ gives $y=20-\frac{5}{16}x^2$ with $0\le x\le8$.

### 4. Circular and periodic models

A point moving round a circle of radius $r$, starting on the positive $x$-axis and turning anticlockwise at one radian per second, has position

$$x=r\cos t,\qquad y=r\sin t,$$

where $t$ is the time in seconds. Eliminating $t$: $x^2+y^2=r^2$ (shown earlier). Here $t$ is both a time and an angle in radians, so the domain may be limited to one circuit, $0\le t\le2\pi$.

### 5. Criticising a parametric model

Modelling questions often ask you to comment on the model. Standard limitations to mention:

- Air resistance or friction is ignored, so real speeds and distances differ.
- The object is treated as a particle, so its size and spin are ignored.
- The ground is treated as a flat horizontal plane.
- Parameter values beyond the stated domain do not describe the situation (for example, negative time, or a height below the ground).

## Key terms

| Term | Meaning |
| --- | --- |
| Parametric model | Equations $x(t)$, $y(t)$ giving position in terms of a parameter, usually time |
| Parameter | The variable $t$ (or $\theta$) that drives the model |
| Domain of the model | The sensible range of the parameter, for example $0\le t\le2.1$ |
| Initial position | The position at $t=0$ |
| Trajectory | The path traced by the point as the parameter varies |
| Maximum height | Largest value of $y$ along the path |
| Landing point | Point where $y=0$ (ground level) in the domain |
| Restriction | The part of the Cartesian curve that the model covers |
| Particle model | Treating an object as a point, ignoring its size |
| Periodic model | A model based on $\cos t$ and $\sin t$, repeating every $2\pi$ |

## Worked examples

### Example 1: ball thrown from a height (5 marks)

A ball is modelled by $x=6t$, $y=5+8t-5t^2$, where $t$ is the time in seconds after it is thrown and distances are in metres, for $t\ge0$ until it lands.

(a) State the initial position of the ball. (b) Find the maximum height. (c) Find the time when the ball lands.

**Solution:**

(a) At $t=0$, $x=0$ and $y=5$: initial position $(0,5)$, so the ball starts $5$ m above the ground. (B1)

(b) $y=5+8t-5t^2=-5(t-0.8)^2+8.2$, so the maximum is $8.2$ m. (M1) The maximum is $8.2$ m, reached at $t=0.8$ s. (A1)

(c) On the ground $y=0$: $5t^2-8t-5=0$. (M1) So $t=\frac{8\pm\sqrt{64+100}}{10}=\frac{8\pm\sqrt{164}}{10}$. Taking the positive root: $t\approx2.08$ s. (A1)

The negative root $t\approx-0.48$ is outside the domain ($t\ge0$), so discard it.

### Example 2: converting a model to Cartesian form (4 marks)

A stone is modelled by $x=4t$, $y=20-5t^2$, with $t\ge0$ until it reaches the ground.

(a) Show that the path is part of $y=20-\frac{5}{16}x^2$. (b) Find the horizontal distance when it lands.

**Solution:**

(a) $t=\frac{x}{4}$. (M1) So $y=20-5\left(\frac{x}{4}\right)^2=20-\frac{5x^2}{16}$. (A1)

(b) On the ground $y=0$: $\frac{5x^2}{16}=20$, so $x^2=64$. (M1) $x=8$ since $x\ge0$. The stone lands $8$ m from the point of release. (A1)

### Example 3: points where $y$ is negative (4 marks)

A robot moves so that its position at time $t$ seconds ($t\ge0$) is $x=2t$, $y=t^2-4t+3$ metres. Find the times when the robot is on the $y=0$ line and the two positions.

**Solution:**

1. Put $y=0$: $t^2-4t+3=0$. (M1)
2. Factorise: $(t-1)(t-3)=0$, so $t=1$ or $t=3$. (A1)
3. $t=1$: $x=2$, point $(2,0)$. $t=3$: $x=6$, point $(6,0)$. (A1)
4. Between $t=1$ and $t=3$, $y$ is negative (for example at $t=2$, $y=4-8+3=-1$), so the robot is below the line $y=0$ between those times. (B1)

### Example 4: circular model (4 marks)

A ride on a circular track of radius $4$ m is modelled by $x=4\cos t$, $y=4\sin t$, where $t$ is the time in seconds after the ride starts and the angle is $t$ radians, for $0\le t\le\pi$.

(a) Find the Cartesian equation of the track. (b) Find the position at $t=\frac{\pi}{3}$.

**Solution:**

(a) $\cos t=\frac{x}{4}$ and $\sin t=\frac{y}{4}$, so $\frac{x^2}{16}+\frac{y^2}{16}=1$ and $x^2+y^2=16$. (M1)(A1)

(b) $x=4\cos\frac{\pi}{3}=4\times\frac12=2$; $y=4\sin\frac{\pi}{3}=4\times\frac{\sqrt3}{2}=2\sqrt3$. (M1) Position $(2,2\sqrt3)$ m. (A1)

Check: $2^2+(2\sqrt3)^2=4+12=16$. Correct.

## Exam technique and mark-scheme wording

- In any modelling question, start by writing the parameter, its units and its domain: "$t$ is the time in seconds, $t\ge0$". This earns a reasoning mark and keeps you from using invalid values later.
- "Interpret" answers need the value with units and the meaning: "the ball lands after about $2.08$ seconds" is better than "$t=2.08$".
- When you solve a quadratic for $t$, say which root you reject and why: "reject $t=-0.48$ because $t\ge0$".
- For "give the Cartesian equation of the path", state the restriction on $x$ or $y$ that comes from the domain, for example "$0\le x\le8$".
- If a question says "use the model to estimate", use the model as given and do not add extra physical effects. Comment on limitations only when asked, or at the end of an "evaluate" question.
- For a maximum height when $y$ is quadratic in $t$, completing the square is a method mark in its own right and also shows the time at which the maximum occurs.
- For trig models, check whether the angle is measured in radians; the exact values $\cos\frac{\pi}{3}=\frac12$ and $\sin\frac{\pi}{3}=\frac{\sqrt3}{2}$ are needed in the A-level paper.

## Common examiner mistakes

1. Forgetting to state the parameter and its units, so the answer has no context.
2. Keeping a negative value of $t$ or a value beyond the domain when the model only applies for $t\ge0$ or $t\le T$.
3. Solving $y=0$ but forgetting to substitute the time back into $x(t)$ to get the landing distance.
4. Finding the maximum of $y$ at the wrong time: for $y=5+8t-5t^2$ the maximum is at $t=0.8$ s, not at $t=0$ or at the midpoint of the roots.
5. Writing the Cartesian equation with $t$ still in it, or giving $y=20-\frac{5x^2}{16}$ without the restriction that applies in the model.
6. Mixing degrees and radians in a trig model, for example evaluating $\cos 60$ when $t=\frac{\pi}{3}$ radians is meant.
7. Claiming the model is exact. A model is an approximation; mention assumptions when asked to criticise it.
8. Dropping the units, or giving a height in seconds.

## Self-check quiz

1. A ball is modelled by $x=5t$, $y=2+10t-5t^2$, with $t\ge0$ seconds and distances in metres. State its initial position.
2. For the ball in question 1, find the maximum height.
3. For the ball in question 1, find the time when it lands.
4. A stone is modelled by $x=3t$, $y=45-5t^2$, $t\ge0$. Find its Cartesian equation.
5. For the stone in question 4, find the horizontal distance travelled when it lands.
6. A point moves with $x=t+1$, $y=t^2-2t+1$, $t\ge0$. Find the time and position when $y=0$.
7. A circular model is $x=5\cos t$, $y=5\sin t$ for $0\le t\le\pi$. Find the Cartesian equation and the position at $t=\frac{\pi}{2}$.
8. State one limitation of a model that treats a thrown ball as a particle moving under gravity only.

```youtube
id: rNjReqMCNaQ
title: A-Level Maths: C4-01 Parametric Equation Modelling: Parametric to Cartesian
channel: TLMaths
```

## Self-check answers

1. At $t=0$: $x=0$, $y=2$. Initial position $(0,2)$, so $2$ m above the ground. (1 mark)
2. $y=2+10t-5t^2=-5(t-1)^2+7$, so the maximum height is $7$ m at $t=1$ s. (2 marks)
3. $y=0$: $5t^2-10t-2=0$, so $t=\frac{10\pm\sqrt{100+40}}{10}=\frac{10\pm\sqrt{140}}{10}$. Positive root: $t\approx2.18$ s. (3 marks)
4. $t=\frac{x}{3}$, so $y=45-5\cdot\frac{x^2}{9}=45-\frac{5x^2}{9}$. (2 marks)
5. $y=0$: $\frac{5x^2}{9}=45$, so $x^2=81$ and $x=9$ m (since $x\ge0$). (2 marks)
6. $t^2-2t+1=(t-1)^2=0$, so $t=1$; then $x=2$. Time $1$ s, position $(2,0)$. (2 marks)
7. $\frac{x^2}{25}+\frac{y^2}{25}=1$, so $x^2+y^2=25$. At $t=\frac{\pi}{2}$: $x=5\cos\frac{\pi}{2}=0$, $y=5\sin\frac{\pi}{2}=5$, position $(0,5)$. (3 marks)
8. For example: air resistance is ignored; or the ball is treated as a particle with no size or spin; or the ground is assumed flat and horizontal. (1 mark)
