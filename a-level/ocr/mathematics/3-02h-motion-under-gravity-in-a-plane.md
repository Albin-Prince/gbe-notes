**Specification:** OCR A Level Mathematics A H240 — 3.02h Motion under gravity in a plane (Kinematics).

## What you need to know

A **projectile** is an object thrown or launched through the air. In the standard model its only acceleration is due to gravity, acting vertically downwards, with magnitude $g=9.8$ m/s² (use the value the question gives). In vector form, taking $\mathbf{i}$ horizontally and $\mathbf{j}$ vertically upwards:

$$\mathbf{a}=-g\mathbf{j}.$$

**Analogy:** a juggler's ball moving across a room is two motions at once: a steady sideways drift at constant speed, and a vertical up-and-down fall with the usual gravity pull. The sideways drift never changes, while the vertical motion behaves exactly like a ball thrown straight up. The horizontal and vertical motions share the same clock.

### 1. Separating the motion into components

Resolve the initial velocity into horizontal and vertical parts. For speed $u$ at angle $\theta$ above the horizontal:

$$u_x=u\cos\theta,\qquad u_y=u\sin\theta.$$

The acceleration is $a_x=0$ horizontally and $a_y=-g$ vertically. So the two directions are independent constant-acceleration problems with the same value of $t$:

- **Horizontal (constant velocity):** $v_x=u_x$, and $x=u_xt$.
- **Vertical (constant acceleration $-g$):** $v_y=u_y-gt$, and $y=u_yt-\frac12gt^2$, and $v_y^2=u_y^2-2gy$ (with $y$ measured upwards from the launch point).
- If launched from height $h$ above the ground: $y=h+u_yt-\frac12gt^2$ at time $t$.

In vector form the position vector from the launch point is

$$\mathbf{r}=(u\cos\theta\,t)\mathbf{i}+\left(u\sin\theta\,t-\tfrac12gt^2\right)\mathbf{j},$$

and the velocity vector is $\mathbf{v}=(u\cos\theta)\mathbf{i}+(u\sin\theta-gt)\mathbf{j}$ m/s.

### 2. Numbered method for a projectile question

1. Draw a sketch. Choose a positive direction: up is positive vertically and the direction of horizontal motion is positive.
2. State $g=9.8$ m/s² downwards, so $a_y=-g$ (and $a_x=0$).
3. Resolve the initial velocity: $u_x=u\cos\theta$, $u_y=u\sin\theta$.
4. Write the horizontal and vertical equations for displacement and velocity.
5. Choose the equation containing the unknown quantity:
   - **Greatest height:** $v_y=0$, so $t=\frac{u_y}{g}$ and $y_{\max}=\frac{u_y^2}{2g}$.
   - **Time of flight (level ground):** $y=0$ gives $t=\frac{2u_y}{g}$.
   - **Range (level ground):** $R=u_x \times \frac{2u_y}{g}$.
   - **Hits the ground from height $h$:** solve $h+u_yt-\frac12gt^2=0$ for the positive $t$.
6. At impact (or any instant) combine components: speed $=\sqrt{v_x^2+v_y^2}$, direction from $\tan\theta=\frac{\lvert v_y\rvert}{u_x}$ with the quadrant from the signs.
7. Check units, and check that the answer is reasonable (time in s, height in m, speed in m/s).

### 3. Points on the path

- At the **highest point** $v_y=0$ and the velocity is horizontal, $\mathbf{v}=u_x\mathbf{i}$; the speed there is $u_x$, the smallest speed of the whole flight.
- **Going up:** $v_y>0$; **coming down:** $v_y<0$. The speed on returning to launch height equals the launch speed (by symmetry of the model).
- **Rising and falling are mirror images** about the greatest-height time, because the vertical acceleration is constant.
- A **horizontal launch** has $u_y=0$ and $u_x=u$: the particle starts like a ball dropped from rest while moving sideways steadily. Height $h$ gives the time of flight $t=\sqrt{\frac{2h}{g}}$.

### 4. Model assumptions (state them when asked)

1. The object is a particle (no size, no spin).
2. The only force is weight (no air resistance, no wind).
3. The gravitational acceleration is constant at $g=9.8$ m/s² vertically downwards.
4. Horizontal and vertical motions are independent (no lift or cross forces).
5. If the ground is used, it is horizontal and the launch point is a known height above it; the Earth is treated as flat over the range of the motion.

You will criticise these in 3.02i.

## Key terms

| Term | Meaning |
|---|---|
| Projectile | A particle moving freely under gravity alone, after an initial launch. |
| Trajectory | The path of a projectile; in the model it is a parabola. |
| Resolve | Split a velocity into perpendicular components, $u\cos\theta$ and $u\sin\theta$. |
| $g$ | Acceleration due to gravity, about $9.8$ m/s² vertically downwards. |
| Horizontal component $u_x$ | $u\cos\theta$, constant during the flight. |
| Vertical component $u_y$ | $u\sin\theta$, changing at the rate $g$ m/s each second. |
| Time of flight | Total time in the air before the particle returns to the ground. |
| Greatest height | Height where $v_y=0$, given by $H=\frac{u_y^2}{2g}$ above the launch point. |
| Range | Horizontal distance from launch to landing, $R=u_x T$ on level ground. |
| Impact speed | Speed just before landing, $\sqrt{v_x^2+v_y^2}$ with $v_y$ at that instant. |
| Position vector | $\mathbf{r}=(u\cos\theta\,t)\mathbf{i}+(u\sin\theta\,t-\frac12gt^2)\mathbf{j}$ relative to the launch point, in m. |
| Horizontal launch | Launch with $u_y=0$, so the flight starts from rest vertically. |

## Worked examples

### Example 1 (horizontal launch from a height)

A ball is thrown horizontally at $5$ m/s from a cliff top $20$ m above the sea. Using $g=9.8$ m/s² and treating the ball as a particle, find (a) the time until it hits the water, (b) the horizontal distance from the cliff foot, (c) the speed and direction of impact.

1. Components: $u_x=5$ m/s, $u_y=0$ m/s, $a_x=0$, $a_y=-9.8$ m/s² (B1).
2. Vertical displacement $-20$ m: $-20=0-\frac12(9.8)t^2$ (M1). So $t^2=\frac{40}{9.8}=4.0816$ and $t=2.02$ s (A1).
3. Horizontal: $x=u_xt=5(2.0203)=10.1$ m (M1) (A1).
4. Impact velocity: $v_x=5$, $v_y=0-9.8(2.0203)=-19.8$ m/s (M1). Speed $=\sqrt{5^2+19.8^2}=\sqrt{417}=20.4$ m/s (M1) (A1).
5. Direction: $\tan\theta=\frac{19.8}{5}=3.96$, so $\theta=75.8^\circ$ below the horizontal (M1) (A1).

### Example 2 (launched from level ground)

A ball is kicked from the ground at $20$ m/s at $30^\circ$ above the horizontal. Using $g=9.8$ m/s², find the greatest height, the time of flight and the range, and the speed when $t=1.5$ s.

1. $u_x=20\cos30^\circ=17.32$ m/s and $u_y=20\sin30^\circ=10$ m/s (M1) (A1).
2. Greatest height: $v_y=0 \Rightarrow t=\frac{10}{9.8}=1.02$ s, and $H=\frac{10^2}{2(9.8)}=5.10$ m (M1) (A1).
3. Time of flight on level ground: $T=\frac{2u_y}{g}=\frac{20}{9.8}=2.04$ s (M1) (A1).
4. Range $=u_xT=17.32(2.041)=35.4$ m (M1) (A1).
5. At $t=1.5$ s: $v_x=17.32$, $v_y=10-9.8(1.5)=-4.7$ m/s (M1). Speed $=\sqrt{17.32^2+4.7^2}=\sqrt{322.1}=17.9$ m/s (M1) (A1), moving at $\tan^{-1}\frac{4.7}{17.32}=15.2^\circ$ below the horizontal (it has passed the highest point) (B1).

### Example 3 (launched from a cliff at an angle)

A stone is thrown at $10$ m/s at $40^\circ$ above the horizontal from the top of a $15$ m cliff. Using $g=9.8$ m/s², find the time until it reaches the ground, the horizontal distance travelled and the speed at impact.

1. $u_x=10\cos40^\circ=7.66$ m/s, $u_y=10\sin40^\circ=6.43$ m/s (M1) (A1).
2. Vertical displacement is $-15$ m at the ground: $-15=6.43t-4.9t^2$, so $4.9t^2-6.43t-15=0$ (M1 for the equation with $-15$).
3. Quadratic formula: $t=\frac{6.43+\sqrt{6.43^2+4(4.9)(15)}}{9.8}=\frac{6.43+18.31}{9.8}=2.52$ s (M1) (A1). Take the positive root.
4. Horizontal distance $=7.660(2.5245)=19.3$ m (M1) (A1).
5. $v_y=6.43-9.8(2.5245)=-18.3$ m/s at impact (M1). Speed $=\sqrt{7.66^2+18.31^2}=\sqrt{394}=19.8$ m/s (M1) (A1). Direction: $\tan^{-1}\frac{18.31}{7.66}=67.3^\circ$ below the horizontal (B1).

### Example 4 (vector form)

A small drone is at position vector $(2\mathbf{i}+5\mathbf{j})$ m at $t=0$ and moves with velocity $\mathbf{v}=6\mathbf{i}+(8-9.8t)\mathbf{j}$ m/s, where $\mathbf{j}$ is vertical. Find the time and height of its greatest height, and its speed when $t=1$.

1. Position: $\mathbf{r}=(2+6t)\mathbf{i}+(5+8t-4.9t^2)\mathbf{j}$ m (M1) (A1).
2. Greatest height: vertical velocity zero, $8-9.8t=0 \Rightarrow t=0.816$ s (M1) (A1).
3. Height: $y=5+8(0.8163)-4.9(0.8163)^2=5+6.53-3.27=8.27$ m (M1) (A1).
4. At $t=1$: $\mathbf{v}=6\mathbf{i}+(8-9.8)\mathbf{j}=6\mathbf{i}-1.8\mathbf{j}$ m/s (M1), speed $=\sqrt{36+3.24}=6.26$ m/s (M1) (A1).

## Exam technique and mark-scheme wording

- "State the acceleration vector" or "find the acceleration": write $\mathbf{a}=(0\mathbf{i}-9.8\mathbf{j})$ m/s², that is $9.8$ m/s² vertically downwards. Do not write $9.8\mathbf{j}$ upwards.
- "Find the greatest height": show $v_y=0$ and the time at which it occurs, then substitute into the vertical displacement. Award yourself one method mark for the correct vertical suvat equation, one for the substitution and one for the answer.
- "Find the time of flight" or "find the range": you must find the time first, then multiply by $u_x$. Quoting the range formula $R=\frac{u^2\sin2\theta}{g}$ is allowed on level ground but is not valid from a height.
- "Find the speed" (not velocity): compute the magnitude $\sqrt{v_x^2+v_y^2}$. For "direction of motion", give an angle with the horizontal (or a bearing) and say "below the horizontal" when descending (allow "down" or "towards the ground").
- State the value of $g$ you use and keep the signs: taking up as positive, the vertical acceleration is $-9.8$ m/s² and a fall is a negative displacement.
- "Show that…": write the resolved components first, then substitute. A bare final value earns nothing.
- Round speeds to 3 significant figures, times to 3 significant figures, and keep full calculator values in the working. Give units with every answer.
- For an AO3 modelling reason, name the assumption that justifies ignoring a real effect (for example "treat the ball as a particle, so ignore air resistance").

## Common examiner mistakes

1. Using $g$ with the wrong sign. Correct: with up positive, $a_y=-9.8$ m/s², and a downward displacement is negative.
2. Mixing horizontal and vertical quantities in one suvat equation. Correct: keep two separate columns, horizontal and vertical, linked only by $t$.
3. Taking the speed at the greatest height as zero. Correct: at the greatest height only $v_y=0$; the speed is $\lvert u_x\rvert$.
4. Applying the level-ground range formula to a launch from a height. Correct: solve the vertical quadratic for $t$, then use $x=u_xt$.
5. Forgetting to resolve the launch velocity. Correct: $u_x=u\cos\theta$ and $u_y=u\sin\theta$ before substituting.
6. Giving the velocity vector when the question asks for the speed, or omitting the direction when it asks for the direction of motion. Correct: speed $=\sqrt{v_x^2+v_y^2}$; direction from $\tan\theta=\frac{\lvert v_y\rvert}{v_x}$ with "above" or "below" stated.
7. Using degrees and radians settings inconsistently on the calculator. Correct: angles in the question are in degrees, so use degree mode.
8. Rounding the time of flight before finding the range. Correct: keep the full value, round only the final answer.

## Self-check quiz

1. State the acceleration vector for a projectile with $\mathbf{i}$ horizontal and $\mathbf{j}$ vertically upwards.
2. A ball is thrown horizontally at $8$ m/s from a height of $10$ m. With $g=9.8$ m/s², find the time of flight and the horizontal distance.
3. A projectile is launched at $14$ m/s at $45^\circ$ to the horizontal from level ground. Find its greatest height.
4. For the projectile in question 3, find the time of flight and the range (use $g=9.8$ m/s²).
5. A stone is dropped from a low-flying drone that is moving horizontally at $12$ m/s from a height of $30$ m. Describe the path of the stone and find the time to reach the ground ($g=9.8$ m/s²).
6. A particle has position $\mathbf{r}=4t\mathbf{i}+(10t-4.9t^2)\mathbf{j}$ m. Find its speed when $t=2$.
7. A ball is launched at $18$ m/s at $50^\circ$ above the horizontal. Find its speed after $1$ s, using $g=9.8$ m/s².
8. Explain why the horizontal speed of a projectile is constant in the standard model.

```youtube
id: Wkh1szAoFmA
title: Vertical Motion Under Gravity - Year 1 Mechanics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. $\mathbf{a}=-9.8\mathbf{j}$ m/s², that is $9.8$ m/s² vertically downwards (B1).
2. $t=\sqrt{\frac{2(10)}{9.8}}=1.43$ s (M1) (A1); distance $=8(1.4287)=11.4$ m (M1) (A1).
3. $u_y=14\sin45^\circ=9.90$ m/s (M1); $H=\frac{9.90^2}{2(9.8)}=5.00$ m (M1) (A1).
4. $T=\frac{2(9.90)}{9.8}=2.02$ s (M1) (A1); $u_x=9.90$ m/s (B1); range $=9.90(2.020)=20.0$ m (M1) (A1).
5. It falls straight down relative to the drone but moves forward at a constant $12$ m/s, so its path is a parabola that starts horizontally (B1). $t=\sqrt{\frac{2(30)}{9.8}}=2.47$ s (M1) (A1).
6. $v_x=4$, $v_y=10-9.8(2)=-9.6$ m/s (M1) (A1); speed $=\sqrt{16+92.16}=\sqrt{108.16}=10.4$ m/s (M1) (A1).
7. $u_x=18\cos50^\circ=11.57$ m/s, $u_y=18\sin50^\circ=13.79$ m/s (M1). At $t=1$: $v_y=13.79-9.8=3.99$ m/s (M1), speed $=\sqrt{11.57^2+3.99^2}=\sqrt{149.8}=12.2$ m/s (M1) (A1).
8. In the model the only force is weight, which acts vertically (B1); so $a_x=0$ and the horizontal component of velocity stays at $u\cos\theta$ throughout (B1).
