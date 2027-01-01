**Specification:** OCR A Level Mathematics A H240 — 3.02i Projectile motion and its limitations (Kinematics).

## What you need to know

The projectile model of 3.02h is a **model**: a simple description of the real world built on stated assumptions. This topic asks you to use the model at speed, to derive its standard results, and above all to **criticise** it. Model = particle, no air resistance, constant gravity $g=9.8$ m/s² vertically down, flat level ground where used.

**Analogy:** a map is a model of a country. A driving map gives good distances on motorways but it leaves out hills, traffic and roadworks. A projectile calculation is the same kind of map: excellent when the assumptions fit (a dense metal ball over a short range) and misleading when they do not (a feather, a spinning football, a ping-pong ball).

### 1. Deriving the trajectory (the path equation)

Launch speed $u$ at angle $\theta$ above the horizontal from the origin, with $\mathbf{i}$ horizontal and $\mathbf{j}$ vertically up:

$$x=u\cos\theta\,t,\qquad y=u\sin\theta\,t-\tfrac12gt^2.$$

1. Make $t$ the subject of the horizontal equation: $t=\frac{x}{u\cos\theta}$ (valid since $u\cos\theta \ne 0$).
2. Substitute into the vertical equation:

$$y=u\sin\theta\left(\frac{x}{u\cos\theta}\right)-\frac12g\left(\frac{x}{u\cos\theta}\right)^2,$$

$$y=x\tan\theta-\frac{gx^2}{2u^2\cos^2\theta} \qquad (\cos\theta \ne 0).$$

3. This is a quadratic in $x$, so the path is a **parabola**. The valid domain is the range of the flight, $0 \le x \le R$; for such a parabola the middle term is positive with $\theta$ measured above the horizontal.

### 2. Standard results on level ground

From the vertical equation with $y=0$ (or from the work of 3.02h):

| Quantity | Formula | When it holds |
|---|---|---|
| Time of flight | $T=\frac{2u\sin\theta}{g}$ | Launch and landing at the same height |
| Greatest height | $H=\frac{u^2\sin^2\theta}{2g}$ | Above the launch point, at $t=\frac{u\sin\theta}{g}$ |
| Range | $R=\frac{2u^2\sin\theta\cos\theta}{g}=\frac{u^2\sin 2\theta}{g}$ | Same height, level ground |
| Trajectory | $y=x\tan\theta-\frac{gx^2}{2u^2\cos^2\theta}$ | Any projectile, no air resistance |

- **Maximum range on level ground:** occurs when $\sin 2\theta=1$, that is $\theta=45^\circ$, giving $R_{\max}=\frac{u^2}{g}$.
- **Complementary angles:** $\theta$ and $90^\circ-\theta$ give the same range because $\sin 2\theta=\sin(180^\circ-2\theta)$. The steeper angle stays in the air longer; the lower angle travels faster horizontally.
- **A launch from height $h$** does not fit the range formula; solve $y=h$ with $h$ measured as a negative displacement or use the quadratic for $t$, as in 3.02h.

### 3. The assumptions of the model and what each one ignores

1. **Particle** — ignores the size and shape of the object, and any spin (no Magnus force).
2. **Only force is weight** — ignores air resistance (drag) and wind.
3. **Constant gravity** — ignores the variation of $g$ with height and with position on the Earth, and the Earth's rotation.
4. **Flat level ground** — ignores hills, the curvature of the Earth, and a launch height that differs from the landing height.
5. **Horizontal and vertical independence** — ignores any cross-wind or lift.
6. **No bounce or deformation on landing.**

### 4. Criticising the model (AO3 wording)

For each limitation, say what it does to the prediction:

| Ignored effect | Effect on the model's prediction | When it matters most |
|---|---|---|
| Air resistance (drag) | Real range and height are smaller than predicted; the path is not symmetric; the descent is steeper and slower | Large speed, long range, light or large object, e.g. a table tennis ball |
| Spin | A spinning ball curves off the parabola (Magnus effect); backspin increases range, topspin reduces it | Cricket, football, tennis, golf |
| Non-flat or raised landing | Using the level-ground range formula is simply wrong; a drop below the launch point gives a larger range | Thrown from a cliff or a wall |
| Particle approximation | The object's size changes the effective landing height; rotation changes the energy | Large or elongated objects |
| Constant $g$ | Small error for school experiments; significant for long-range trajectories | Very long range, high altitude |
| Wind | Changes both components of velocity; the horizontal speed is not constant | Outdoors, windy weather |

Model still useful when: short flight time, dense compact object, low speed, comparison of two similar launches is the aim.

## Key terms

| Term | Meaning |
|---|---|
| Model | A simplified mathematical description built on stated assumptions. |
| Trajectory | The path of a projectile, $y=x\tan\theta-\frac{gx^2}{2u^2\cos^2\theta}$ in the model. |
| Parabola | The curve $y=ax^2+bx+c$; the shape of a modelled projectile path. |
| Range $R$ | Horizontal distance from launch to landing on level ground, $R=\frac{u^2\sin2\theta}{g}$. |
| Complementary angles | Angles that add to $90^\circ$; they give the same range on level ground. |
| Maximum range | $\frac{u^2}{g}$, at $\theta=45^\circ$ on level ground. |
| Air resistance (drag) | Resistive force opposing motion, ignored in the basic model; it reduces range and height. |
| Magnus effect | Sideways force on a spinning ball that curves its path; ignored in the model. |
| Particle approximation | Treating the object as a point mass with no size or rotation. |
| Limitation | A way the real situation differs from the model's assumptions. |
| Trajectory equation | The equation linking $y$ and $x$ for the flight, after eliminating $t$. |
| Critique | An explanation of how realistic a model is, with reasons and effects. |

## Worked examples

### Example 1 (derive the trajectory equation)

A ball is projected from the origin at speed $u$ at angle $\theta$ above the horizontal. Show that its trajectory is $y=x\tan\theta-\frac{gx^2}{2u^2\cos^2\theta}$.

1. Resolve: $u_x=u\cos\theta$, $u_y=u\sin\theta$ (B1).
2. Horizontal: $x=u\cos\theta\,t$ (M1), so $t=\frac{x}{u\cos\theta}$ (M1).
3. Vertical: $y=u\sin\theta\,t-\frac12gt^2$ (B1).
4. Substitute: $y=u\sin\theta\cdot\frac{x}{u\cos\theta}-\frac12g\left(\frac{x}{u\cos\theta}\right)^2$ (M1).
5. Simplify using $\frac{\sin\theta}{\cos\theta}=\tan\theta$: $y=x\tan\theta-\frac{gx^2}{2u^2\cos^2\theta}$ (M1) (A1), which is a quadratic in $x$, so the path is a parabola (B1).

### Example 2 (use the standard results and test the range formula)

A ball is launched from level ground at $30$ m/s at $35^\circ$ above the horizontal. Using $g=9.8$ m/s², find the time of flight, the maximum height and the range by the standard formulas, and check the range with the trajectory equation.

1. $u_x=30\cos35^\circ=24.57$ m/s, $u_y=30\sin35^\circ=17.21$ m/s (M1) (A1).
2. $T=\frac{2u_y}{g}=\frac{34.41}{9.8}=3.51$ s (M1) (A1).
3. $H=\frac{u_y^2}{2g}=\frac{296.1}{19.6}=15.1$ m (M1) (A1).
4. $R=u_xT=24.57(3.512)=86.3$ m (M1) (A1). Check: $\frac{u^2\sin70^\circ}{9.8}=\frac{900(0.9397)}{9.8}=86.3$ m, which agrees (B1).
5. Trajectory at $y=0$: $x\tan35^\circ-\frac{9.8x^2}{2(900)\cos^2 35^\circ}=0 \Rightarrow x=\frac{\tan35^\circ\cdot 1800\cos^2 35^\circ}{9.8}=\frac{2u^2\sin\theta\cos\theta}{g}=86.3$ m (M1) (A1). (The root $x=0$ is the launch point.)

### Example 3 (find the angle for a given range)

A projectile is launched at $25$ m/s from level ground and must land $60$ m away. Find the two possible angles of elevation. Use $g=9.8$ m/s² and give the angles to 3 significant figures.

1. Use $R=\frac{u^2\sin2\theta}{g}$: $\sin2\theta=\frac{Rg}{u^2}=\frac{60(9.8)}{25^2}=\frac{588}{625}=0.9408$ (M1 for rearranging) (A1).
2. $\arcsin(0.9408)=70.2^\circ$ (M1) (A1).
3. So $2\theta=70.2^\circ$ or $2\theta=180^\circ-70.2^\circ=109.8^\circ$ (M1 for the second solution).
4. Hence $\theta=35.1^\circ$ or $\theta=54.9^\circ$ (A1) (A1). These are complementary angles, so they give the same range, as the model predicts.

### Example 4 (critique a model's prediction)

The model in Example 2 predicts a range of $86.3$ m. In a real test the ball lands $62$ m away. Give two limitations of the model that explain the difference and say how each changes the prediction.

1. Air resistance: the model ignores drag. Drag acts backwards on the ball, reducing both the horizontal velocity and the upward movement, so the real range and maximum height are smaller than predicted (B1) (B1).
2. Spin: a real ball may spin. A Magnus force acts at right angles to the velocity and can curve the path, so the trajectory is not a parabola as the model assumes (B1) (B1).
3. Also acceptable: the ball is not a particle, wind, or a launch height different from the landing height. In all cases the prediction of $86.3$ m is an overestimate because the ignored drag removes energy (B1).
4. For full marks, state the assumption, its effect on the calculation, and why it matters for this ball (B1). The model is still useful for comparing launches of similar balls, not for predicting an exact distance.

## Exam technique and mark-scheme wording

- "Show that the trajectory is …": derive by eliminating $t$ between $x=u\cos\theta\,t$ and $y=u\sin\theta\,t-\frac12gt^2$. State that the result is a quadratic in $x$ to justify "parabola".
- "Find the maximum range" or "show that the range is a maximum at $45^\circ$": quote $R=\frac{u^2\sin2\theta}{g}$, note that $\sin2\theta \le 1$ with equality at $2\theta=90^\circ$, so $\theta=45^\circ$. For level ground only; say so.
- "Find the two possible angles": after $\sin2\theta=k$, give both $2\theta=\arcsin k$ and $2\theta=180^\circ-\arcsin k$, then halve both. If the range exceeds $\frac{u^2}{g}$, say the target cannot be reached with the given speed (since $\sin2\theta>1$ is impossible).
- "Criticise the model" or "give limitations": mark-scheme wording is "air resistance ignored", "spin ignored", "object modelled as a particle", "gravity assumed constant", "ground assumed horizontal". Add the **effect**: "so the range is overestimated" or "the path would be steeper on descent". One mark per limitation with a consequence.
- "Explain why the model is still useful": it is quick, needs little data, and gives good approximations when speeds are low, ranges short and objects dense and small; it is good for comparing alternatives.
- Give angles in degrees to 3 significant figures, and check whether the question wants the angle measured above or below the horizontal.

## Common examiner mistakes

1. Using the level-ground range formula when the launch and landing heights differ. Correct: solve the vertical equation for $t$, then use $x=u_xt$.
2. Forgetting the second solution of $\sin2\theta=k$. Correct: use $2\theta$ and $180^\circ-2\theta$ before halving.
3. Claiming the maximum range is at $45^\circ$ without saying "on level ground". Correct: state the level-ground condition; the optimal angle changes from a height.
4. Saying "air resistance makes the range bigger". Correct: drag reduces the range and height and makes the path asymmetric with a steeper descent.
5. Confusing the trajectory equation with the range formula. Correct: $y=x\tan\theta-\frac{gx^2}{2u^2\cos^2\theta}$ gives height at any $x$; $R=\frac{u^2\sin2\theta}{g}$ gives the final $x$ only on level ground.
6. Giving a vague limitation such as "the model is not accurate" with no reason. Correct: name the ignored effect and its consequence for the prediction.
7. Forgetting that $\cos^2\theta$ means $(\cos\theta)^2$ when substituting into the trajectory equation.
8. Quoting the range formula in a question where the ball is launched from a height, or mixing $u_x$ and $u$ in $\frac{u^2\sin2\theta}{g}$. Correct: use $u_x=u\cos\theta$ and $u_y=u\sin\theta$ carefully.

## Self-check quiz

1. Write down the trajectory equation of a projectile launched at speed $u$ at angle $\theta$ to the horizontal from the origin.
2. A projectile is launched at $40$ m/s at $30^\circ$ above the horizontal from level ground. Using $g=9.8$ m/s², find its range by the range formula.
3. For the projectile in question 2, find its maximum height.
4. A projectile launched from level ground at $20$ m/s must land $35$ m away. Find the two possible angles of elevation ($g=9.8$ m/s²).
5. Explain why two complementary launch angles give the same range on level ground.
6. State two limitations of the projectile model and the effect of each on the predicted range.
7. A ball is launched at $15$ m/s at $60^\circ$ from the top of a $10$ m wall. Explain why the range formula $\frac{u^2\sin2\theta}{g}$ cannot be used, and find the time of flight ($g=9.8$ m/s²).
8. A table tennis ball and a steel ball are launched at the same speed and angle. Which lands closer to the modelled range, and why?

```youtube
id: 4FgCK-fRT9U
title: Projectiles
channel: Maths Genie
```

## Self-check answers

1. $y=x\tan\theta-\frac{gx^2}{2u^2\cos^2\theta}$ (B1) (B1).
2. $R=\frac{40^2\sin60^\circ}{9.8}=\frac{1600(0.8660)}{9.8}=141$ m (M1 for $\sin 60^\circ$) (M1) (A1).
3. $u_y=40\sin30^\circ=20$ m/s (M1); $H=\frac{20^2}{2(9.8)}=20.4$ m (M1) (A1).
4. $\sin2\theta=\frac{35(9.8)}{20^2}=0.8575$ (M1); $2\theta=59.1^\circ$ or $120.9^\circ$ (M1); $\theta=29.5^\circ$ or $60.5^\circ$ (A1) (A1).
5. $R=\frac{u^2\sin2\theta}{g}$ (B1). For complementary angles $90^\circ-\theta$, $\sin(180^\circ-2\theta)=\sin2\theta$, so the range is the same (B1).
6. Air resistance ignored, so the real range is smaller than predicted (B1); spin ignored (Magnus effect), so the real path curves and the range differs (B1). Accept: particle approximation, variable $g$, wind, non-level ground, each with an effect (B1 each).
7. The launch height ($10$ m) differs from the landing height, so the range formula does not apply (B1). $u_y=15\sin60^\circ=13.0$ m/s (M1); $-10=13.0t-4.9t^2$, so $4.9t^2-13.0t-10=0$ (M1); $t=\frac{13.0+\sqrt{169+196}}{9.8}=\frac{13.0+19.1}{9.8}=3.28$ s (M1) (A1).
8. The steel ball (B1): it is denser and smaller, so air resistance and spin are small compared with its weight, and the particle-with-no-drag model fits it well; the table tennis ball is light and large, so drag and spin dominate and it lands much closer than predicted (B1).
