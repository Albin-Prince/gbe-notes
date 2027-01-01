**Specification:** OCR A Level Mathematics A H240 — 3.03v Motion of a body on a rough surface (Forces and Newton's laws).

## What you need to know

**Analogy:** once a box is already sliding across a carpet, you cannot choose how hard the carpet grips: the grip is fixed and acts straight back along the motion. That fixed grip is the friction $\mu R$ in a motion problem.

### 1. Friction while the body moves

When a body is **sliding** on a rough surface, friction acts at its maximum value:

$$F=\mu R$$

opposite to the velocity. The force is the same size whether the body speeds up or slows down; only its direction follows the motion.

On a slope of angle $\theta$ with no other perpendicular force, $R=mg\cos\theta$, so $F=\mu mg\cos\theta$.

### 2. Moving on a rough horizontal surface

For a body of mass $m$ moving along a rough horizontal floor, with a horizontal driving force $P$ in the direction of motion:

1. Upward: $R=mg$ (or $R=mg-P_v$ if a pull has an upward component).
2. Along the floor: $P-\mu R=ma$.
3. So $a=\frac{P-\mu mg}{m}$ when moving forwards.

If there is no driving force and the body is slowing down, the only horizontal force is friction and $a=-\frac{\mu R}{m}$. On a level floor that gives $a=-\mu g$. The body stops after a distance $s$ found from $v^2=u^2+2as$ with $v=0$:

$$s=\frac{u^2}{2\mu g}$$

### 3. Moving on a rough slope

Resolve along and perpendicular to the slope.

- **Sliding down:** weight component $mg\sin\theta$ down, friction $\mu mg\cos\theta$ up.
$$mg\sin\theta-\mu mg\cos\theta=ma\quad\Rightarrow\quad a=g(\sin\theta-\mu\cos\theta)$$
The body only slides down if this is positive, that is $\tan\theta>\mu$.
- **Sliding up:** weight component and friction both act down the slope.
$$-mg\sin\theta-\mu mg\cos\theta=ma\quad\Rightarrow\quad a=-g(\sin\theta+\mu\cos\theta)$$
The body slows down with deceleration $g(\sin\theta+\mu\cos\theta)$.

### 4. After it stops on a slope

When a body moving up a slope comes to rest, do not assume it stays there. Compare $\tan\theta$ with $\mu$:

- If $\tan\theta\le\mu$: it stays at rest (friction can balance the weight component).
- If $\tan\theta>\mu$: it slides back down with $a=g(\sin\theta-\mu\cos\theta)$.

### 5. Steps for every problem

1. Draw the force diagram; mark a positive direction along the motion.
2. Resolve perpendicular to the surface to find $R$.
3. Write friction as $\mu R$ opposite to the motion.
4. Write $F_{\text{net}}=ma$ along the direction of motion.
5. Use constant-acceleration equations for speed, distance and time: $v=u+at$, $s=ut+\frac12at^2$, $v^2=u^2+2as$.
6. State units (m/s², m/s, m, N). Always keep the sign convention consistent.

### 6. Checks and modelling notes

- Check that $R>0$. If a pull lifts the body, $R=0$ and the rough-surface model no longer applies.
- The model assumes $\mu$ is constant, the surface is flat and no air resistance acts. Real friction changes with speed and heating.
- If the computed acceleration is negative, the body is decelerating, not moving backwards.

## Key terms

| Term | Meaning |
|---|---|
| Friction | Along-surface force opposing the sliding, of size $\mu R$ when moving. |
| Normal reaction $R$ | Perpendicular force of the surface on the body, in N. |
| Coefficient of friction $\mu$ | Number with no units in $F=\mu R$. |
| Deceleration | Negative acceleration; the body is slowing down. |
| Constant acceleration | Acceleration with fixed size and direction. |
| Inclined plane | A slope making angle $\theta$ with the horizontal. |
| Line of greatest slope | The straight line straight up or down the slope. |
| $v^2=u^2+2as$ | Constant-acceleration equation linking speed and distance. |
| Limiting friction | The friction reached while sliding, $\mu R$. |
| Driving force | The applied force in the direction of motion, in N. |
| Stopping distance | Distance travelled while slowing to rest. |
| Modelling assumption | Simplification assumed true, such as constant $\mu$ and no air resistance. |

## Worked examples

### Example 1 (4 marks)
A 10 kg block on a rough horizontal floor with $\mu=0.25$ is pulled by a horizontal force of 30 N. Find its acceleration ($g=9.8$ m/s²).

1. $R=10g=98$ N (M1).
2. Friction $=\mu R=0.25\times98=24.5$ N, opposite to the motion (M1).
3. Along the floor: $30-24.5=10a$ (M1), so $a=0.55\ \text{m/s}^2$ (A1).

### Example 2 (4 marks)
An 8 kg block slides with speed 12 m/s on a rough horizontal floor with $\mu=0.3$. Find the distance it travels before stopping ($g=9.8$ m/s²).

1. $R=78.4$ N; friction $=0.3\times78.4=23.52$ N (M1).
2. $a=-\frac{23.52}{8}=-2.94\ \text{m/s}^2$ (M1).
3. $v^2=u^2+2as$: $0=144+2(-2.94)s$ (M1), so $s=24.5$ m (A1).

### Example 3 (5 marks)
A 5 kg block is released from rest on a rough plane inclined at $30^\circ$ with $\mu=0.2$. Find its acceleration and its speed after 2 s ($g=9.8$ m/s²).

1. $R=5g\cos30^\circ=49\times0.8660=42.44$ N (M1).
2. Friction $=\mu R=0.2\times42.44=8.487$ N up the slope; weight component down the slope $=49\times0.5=24.5$ N (M1 A1).
3. $24.5-8.487=5a$, so $a=3.20\ \text{m/s}^2$ (M1 A1).
4. $v=u+at=0+3.20\times2=6.40$ m/s (A1).

### Example 4 (6 marks)
A 2 kg block is projected up a rough plane inclined at $20^\circ$ with $\mu=0.3$ at a speed of 10 m/s. Find how far it travels up the plane, and determine its motion afterwards ($g=9.8$ m/s²).

1. $R=2g\cos20^\circ=19.6\times0.93969=18.42$ N; friction $=0.3\times18.42=5.525$ N down the plane, and weight component $=19.6\sin20^\circ=6.704$ N down the plane (M1 A1).
2. Deceleration: $a=-\frac{6.704+5.525}{2}=-6.11\ \text{m/s}^2$ (M1 A1).
3. Going up: $0=10^2+2(-6.11)s$, so $s=8.18$ m (M1 A1).
4. Compare $\tan20^\circ=0.364$ with $\mu=0.3$: since $0.364>0.3$, the block slides back down, with $a=9.8(0.3640-0.3\times0.93969)=0.589\ \text{m/s}^2$ (M1 A1).

## Exam technique and mark-scheme wording

- "Find the acceleration": a numeric answer with m/s², sign or direction stated. "Find the distance": metres to 3 s.f.
- M marks come from $R=mg$ or $mg\cos\theta$, from friction $=\mu R$, and from setting up $F_{\text{net}}=ma$. A marks come from the value with units.
- Use "while it is moving" wording: "Since the block is sliding, friction takes its maximum value $\mu R$."
- On a slope, draw the positive direction along the motion: up the slope for up-motion, down for down-motion.
- "Show that the particle comes to rest" or "Show that it does not slide back": compare $\tan\theta$ with $\mu$ and give the conclusion.
- AO3: "state one limitation of the model" — friction is taken as constant, and the block is treated as a particle; in reality $\mu$ depends on speed and surface.

## Common examiner mistakes

1. Using the wrong sign for friction: friction always opposes the current velocity, not the acceleration.
2. Writing $R=mg$ on a slope: $R=mg\cos\theta$.
3. Taking friction as $\mu mg$ on a slope instead of $\mu mg\cos\theta$.
4. Assuming a body that stops on a slope stays there: check $\tan\theta$ against $\mu$.
5. Mixing directions in $F_{\text{net}}=ma$ when going up a slope: weight component and friction both act down the slope, so both are negative.
6. Using $a$ as a positive deceleration without a sign and then using it in $v^2=u^2+2as$: choose a sign convention and keep it.
7. Forgetting that a pull at an angle changes $R$ and hence friction.

## Self-check quiz

1. A 10 kg block on a rough horizontal floor ($\mu=0.2$) is pulled by a horizontal force of 40 N. Find its acceleration.
2. A 5 kg block slides on a rough horizontal floor ($\mu=0.4$) with speed 10 m/s. Find the distance travelled before it stops.
3. A 6 kg block is released from rest on a rough plane inclined at $25^\circ$ with $\mu=0.3$. Find its acceleration and its speed after 3 s.
4. A 3 kg block is projected up a rough plane at $30^\circ$ with $\mu=0.25$ at 12 m/s. Find how far it goes up the plane, and determine whether it slides back.
5. A block is placed on a rough slope of $15^\circ$. Explain the condition on $\mu$ for it to stay at rest.
6. A 2 kg block on a rough horizontal floor ($\mu=0.3$) is pulled by a force of 20 N at $30^\circ$ above the horizontal. Find its acceleration.
7. A 7 kg crate on a rough horizontal floor ($\mu=0.25$) is pushed by a horizontal force of 25 N. Find its acceleration.
8. Explain why the friction on a block sliding down a slope is $\mu mg\cos\theta$ and not $\mu mg$.

```youtube
id: D4VCy9H7duM
title: Newton's Law of Motion, F=ma on a rough horizontal plane : example 1 : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $R=98$ N; friction $=0.2\times98=19.6$ N (M1); $40-19.6=10a$, so $a=2.04\ \text{m/s}^2$ (M1, A1).
2. $a=-\mu g=-0.4\times9.8=-3.92\ \text{m/s}^2$; $s=\frac{10^2}{2\times3.92}=12.8$ m (M1, M1, A1).
3. $a=9.8(\sin25^\circ-0.3\cos25^\circ)=9.8(0.42262-0.27189)=1.48\ \text{m/s}^2$ (M1, A1); $v=1.48\times3=4.43$ m/s (M1, A1).
4. Deceleration $=9.8(\sin30^\circ+0.25\cos30^\circ)=9.8(0.5+0.21651)=7.02\ \text{m/s}^2$ (M1, A1); $s=\frac{144}{2\times7.02}=10.3$ m (M1, A1). Since $\tan30^\circ=0.577>0.25$, it slides back (A1).
5. It stays at rest if the needed friction $mg\sin\theta\le\mu mg\cos\theta$, that is $\mu\ge\tan15^\circ=0.268$ (M1, A1).
6. $R=2\times9.8-20\sin30^\circ=19.6-10=9.6$ N; friction $=0.3\times9.6=2.88$ N (M1, A1). Along floor: $20\cos30^\circ-2.88=17.32-2.88=14.44$ N; $a=\frac{14.44}{2}=7.22\ \text{m/s}^2$ (M1, A1).
7. $R=7\times9.8=68.6$ N; friction $=0.25\times68.6=17.15$ N; $a=\frac{25-17.15}{7}=1.12\ \text{m/s}^2$ (M1, A1, A1).
8. The normal reaction on a slope is the component of weight perpendicular to the slope, $mg\cos\theta$, not the full weight. Since friction is $\mu R$, it equals $\mu mg\cos\theta$ (B1, B1).
