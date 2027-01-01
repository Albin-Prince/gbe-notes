**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, E9.

## What you need to know

**Analogy:** resolving a force or a velocity is like splitting a diagonal walk into "so many steps east" and "so many steps north". Trigonometry gives the two legs of the walk from the length and the angle.

### 1. Resolving a vector or force into components

A **vector** has size (magnitude) and direction. Any vector of magnitude $F$ at angle $\theta$ to the horizontal is the sum of:

- a **horizontal component** $F\cos\theta$,
- a **vertical component** $F\sin\theta$.

This comes from a right-angled triangle with hypotenuse $F$, adjacent side $F\cos\theta$ and opposite side $F\sin\theta$. If the angle is measured from the vertical, swap sin and cos. Always draw a diagram, mark the angle against the horizontal, and give the direction of each component (for example "to the right" or "downwards").

If a vector is given as components $(x,y)$, its magnitude is $\sqrt{x^2+y^2}$ and its direction to the horizontal is $\tan^{-1}(y/x)$, choosing the correct quadrant.

### 2. Bearings and directions

A **bearing** is measured clockwise from north and written with three figures, e.g. $060^\circ$. A bearing of $\theta$ gives a displacement of magnitude $d$ with north component $d\cos\theta$ and east component $d\sin\theta$. A direction can also be given as an angle above or below the horizontal; in every case the component along the direction of the angle uses cos.

### 3. Trigonometry in triangles in context

- **Sine rule**: $\dfrac{a}{\sin A}=\dfrac{b}{\sin B}=\dfrac{c}{\sin C}$.
- **Cosine rule**: $a^2=b^2+c^2-2bc\cos A$.
- **Area of a triangle**: $\tfrac12ab\sin C$.

Use these for non-right-angled triangles in bearings, distances and areas. The largest side faces the largest angle, which is a useful check.

### 4. Kinematics: splitting velocity into components

For **projectile motion** the velocity at launch is split into a horizontal component $u_x=u\cos\theta$ and a vertical component $u_y=u\sin\theta$.

1. **Horizontal motion:** ignore air resistance, so acceleration is $0$ and the horizontal velocity stays $u\cos\theta$. Displacement is $x=(u\cos\theta)t$.
2. **Vertical motion:** acceleration is $g=9.8\text{ m s}^{-2}$ downwards. Use the constant-acceleration formulae with $a=-g$ and $u=u\sin\theta$.
3. **Time of flight** on level ground: vertical displacement $0$ gives $t=\dfrac{2u\sin\theta}{g}$.
4. **Maximum height:** the vertical velocity is zero at the top, so $h=\dfrac{(u\sin\theta)^2}{2g}$.
5. **Horizontal range:** substitute the time of flight into $x=(u\cos\theta)t$, giving $\dfrac{u^2\sin2\theta}{g}$.
6. **At any time** the speed is $\sqrt{v_x^2+v_y^2}$ and the direction is $\tan^{-1}(v_y/v_x)$.

### 5. Forces, inclined planes and equilibrium

For a particle on a **plane inclined at $\theta$** to the horizontal:

- the component of the weight $mg$ **down the slope** is $mg\sin\theta$;
- the component of the weight **perpendicular to the slope** is $mg\cos\theta$;
- the **normal reaction** $R$ from a smooth plane equals $mg\cos\theta$.

If the particle is in **equilibrium**, resolve in two perpendicular directions and set the sum of components in each direction to zero. With friction present, the component up the plane balances $mg\sin\theta$ up to the limiting value $\mu R$.

### 6. Trigonometric models in context

Quantities that repeat, such as tide depth, temperature or a Ferris wheel height, can be modelled by $h=a+b\sin(\omega t)$ or $h=a+b\cos(\omega t)$. Here $a$ is the central value, $b$ is the **amplitude**, and the **period** is $360^\circ/\omega$ when $\omega$ is in degrees per unit time (or $2\pi/\omega$ in radians). Solve questions about the model by solving the trig equation and keeping answers in the stated time interval.

## Key terms

| Term | Meaning |
| --- | --- |
| Component | The part of a vector or force in one chosen direction |
| Resolve | Split a vector into two perpendicular components |
| Resultant | The single vector with the same effect as two or more vectors combined |
| Bearing | Direction measured clockwise from north, written with three figures |
| Projectile | An object moving under gravity only, with no air resistance |
| Time of flight | Total time a projectile stays in the air |
| Range | Horizontal distance travelled by a projectile on landing |
| Inclined plane | A flat surface at an angle to the horizontal |
| Normal reaction | The force from a surface, perpendicular to the surface |
| Equilibrium | The state when the resultant force on a particle is zero |
| Amplitude | Half the difference between the maximum and minimum of a periodic model |
| Period | Time taken for a periodic model to repeat |

## Worked examples

### Example 1 (4 marks)

A force of $20\text{ N}$ acts at $35^\circ$ above the horizontal. Find its horizontal and vertical components, to 3 s.f.

Horizontal component: $20\cos35^\circ=16.4\text{ N}$ (M1 A1). Vertical component: $20\sin35^\circ=11.5\text{ N}$ (M1 A1). Both act through the same point; the horizontal part is to the right and the vertical part is upwards.

### Example 2 (5 marks)

A ball is kicked from level ground with speed $15\text{ m s}^{-1}$ at $40^\circ$ to the horizontal. Find its time of flight and horizontal range. Take $g=9.8\text{ m s}^{-2}$.

1. Vertical velocity: $u_y=15\sin40^\circ=9.642\text{ m s}^{-1}$ (M1).
2. Time of flight from $s=u_yt-\tfrac12gt^2=0$: $t=\dfrac{2u_y}{g}=\dfrac{2(9.642)}{9.8}=1.968\text{ s}$ (M1 A1).
3. Horizontal velocity: $u_x=15\cos40^\circ=11.491\text{ m s}^{-1}$ (M1).
4. Range: $x=u_xt=11.491\times1.968=22.6\text{ m}$ to 3 s.f. (A1).

### Example 3 (5 marks)

A particle of mass $5\text{ kg}$ rests in equilibrium on a smooth plane inclined at $20^\circ$ to the horizontal, held by a force $P$ acting up the slope. Find $P$ and the normal reaction $R$. Take $g=9.8\text{ m s}^{-2}$.

1. Weight: $mg=5\times9.8=49\text{ N}$ (M1).
2. Resolve along the slope: $P=mg\sin20^\circ$ (M1) $=49\times0.3420=16.8\text{ N}$ to 3 s.f. (A1).
3. Resolve perpendicular to the slope: $R=mg\cos20^\circ$ (M1) $=49\times0.9397=46.0\text{ N}$ to 3 s.f. (A1).

### Example 4 (5 marks)

The depth of water at a harbour is modelled by $h=4+3\sin(30^\circ t)$ metres, where $t$ is hours after midnight.

1. State the maximum depth and the first time it occurs (M1). Maximum $=4+3=7\text{ m}$ when $\sin(30^\circ t)=1$, so $30^\circ t=90^\circ$ and $t=3$ (A1).
2. Find the times in $0\le t<12$ when $h=5.5$ (M1). Then $\sin(30^\circ t)=0.5$, so $30^\circ t=30^\circ$ or $150^\circ$ (A1). Hence $t=1$ or $t=5$ (A1). Check: the next solutions are $t=13$ and $t=17$, outside the interval.

## Exam technique and mark-scheme wording

- Draw a clear diagram before any calculation and mark the angle against the horizontal or along the slope. A correctly labelled diagram is often the first method mark.
- For projectiles, write two separate columns, horizontal and vertical, and state the acceleration in each direction: $a=0$ horizontally and $-9.8\text{ m s}^{-2}$ vertically.
- Use $g=9.8\text{ m s}^{-2}$ unless told otherwise. Give units with every answer.
- For an inclined plane, state the direction you resolve in: "along the slope" and "perpendicular to the slope". A method mark is earned for $mg\sin\theta$ or $mg\cos\theta$ in the right place.
- In equilibrium problems, write "$\sum F=0$" in each direction before substituting.
- For a periodic model solve the trig equation in the given time interval and check each time against the range in the question.
- Give bearings as three figures and quote the compass direction; angles from trigonometric equations should be given to 1 d.p. or 3 s.f. if not exact.

## Common examiner mistakes

1. Swapping sin and cos for components. Correct: $F\cos\theta$ is along the direction from which $\theta$ is measured (the horizontal); $F\sin\theta$ is perpendicular to it.
2. Treating the horizontal velocity of a projectile as changing. Correct: with air resistance ignored, the horizontal acceleration is zero.
3. Using $+9.8\text{ m s}^{-2}$ for upward motion. Correct: take upward as positive and $a=-9.8\text{ m s}^{-2}$ throughout.
4. Writing $mg\cos\theta$ down the slope. Correct: the component down the slope is $mg\sin\theta$; perpendicular is $mg\cos\theta$.
5. Forgetting the normal reaction is perpendicular to the plane, not vertical. Correct: $R=mg\cos\theta$ on a smooth incline.
6. Mixing degree and radian mode when solving a model equation. Correct: match the mode to the formula, e.g. $\sin(30^\circ t)$ needs degree mode.
7. Giving only one time in a periodic model. Correct: find every solution in the stated interval.
8. Rounding values too early, so the final range or reaction is inaccurate. Correct: keep full calculator accuracy and round at the end.

## Self-check quiz

1. A force of $50\text{ N}$ acts at $25^\circ$ to the horizontal. Find its horizontal and vertical components to 3 s.f.
2. A particle has velocity $12\text{ m s}^{-1}$ at $30^\circ$ to the horizontal. Find its horizontal and vertical components.
3. A stone is thrown at $20\text{ m s}^{-1}$ at $60^\circ$ to the horizontal from level ground. Find its time of flight and range, taking $g=9.8\text{ m s}^{-2}$.
4. A $2\text{ kg}$ mass rests on a smooth plane inclined at $30^\circ$. Find the component of its weight down the slope and the normal reaction. Take $g=9.8\text{ m s}^{-2}$.
5. A boat travels $12\text{ km}$ on a bearing of $060^\circ$. How far north and how far east does it go?
6. A tide model is $H=10+4\cos(60^\circ t)$ metres, where $t$ is hours after midnight. Find the maximum depth, the minimum depth and the period.
7. A $5\text{ kg}$ box rests on a smooth plane inclined at $15^\circ$, held by a force up the slope. Find the force. Take $g=9.8\text{ m s}^{-2}$.
8. A sledge is pulled by a rope with force $80\text{ N}$ at $20^\circ$ above the horizontal. Find the horizontal and vertical components of the force to 3 s.f.

## Self-check answers

1. Horizontal: $50\cos25^\circ=45.3\text{ N}$; vertical: $50\sin25^\circ=21.1\text{ N}$. (2 marks)
2. Horizontal: $12\cos30^\circ=10.4\text{ m s}^{-1}$; vertical: $12\sin30^\circ=6\text{ m s}^{-1}$. (2 marks)
3. $u_y=20\sin60^\circ=17.32\text{ m s}^{-1}$, so $t=\dfrac{2(17.32)}{9.8}=3.53\text{ s}$; $u_x=20\cos60^\circ=10\text{ m s}^{-1}$, so range $=10\times3.53=35.4\text{ m}$ (3 s.f.). (3 marks)
4. Down the slope: $mg\sin30^\circ=19.6\times0.5=9.8\text{ N}$; normal reaction: $mg\cos30^\circ=19.6\times0.866=17.0\text{ N}$ (3 s.f.). (2 marks)
5. North: $12\cos60^\circ=6\text{ km}$; east: $12\sin60^\circ=10.4\text{ km}$ (3 s.f.). (2 marks)
6. Maximum $=10+4=14\text{ m}$; minimum $=10-4=6\text{ m}$; period $=360^\circ/60^\circ=6$ hours. (2 marks)
7. $P=mg\sin15^\circ=5\times9.8\times0.2588=12.7\text{ N}$ (3 s.f.). (2 marks)
8. Horizontal: $80\cos20^\circ=75.2\text{ N}$; vertical: $80\sin20^\circ=27.4\text{ N}$. (2 marks)
