**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MD1.

## What you need to know

A particle moving round a circle at constant speed is a key model in mechanics. Its **speed** does not change, but its **velocity** does, because the direction of motion keeps changing. This note builds the kinematics of that motion and shows how Newton's second law gives the force needed to keep a body on a circular path. It links to MD2 (angular speed) and MD3 (the radial acceleration and force).

**Analogy:** a car on a roundabout at a steady speed. The speedometer never moves, yet you feel a steady sideways push towards the centre. Your body is changing direction all the time, and the grip of the tyres provides the force to do it.

### 1. Describing motion in a circle

Let a particle move on a circle of radius $r$, centre $O$, at constant speed $v$. Let $\theta$ be the angle (in radians) that the radius to the particle sweeps out from some starting radius.

- The angle swept per unit time is the **angular speed** $\omega$:
$$\omega=\frac{\theta}{t}\quad\text{for constant angular speed},$$
measured in radians per second (rad s$^{-1}$).
- The arc length travelled is $s=r\theta$ (radians), so the speed is
$$v=\frac{s}{t}=\frac{r\theta}{t}=r\omega.$$
- The time for one full revolution (angle $2\pi$) is the **period** $T$:
$$T=\frac{2\pi}{\omega}=\frac{2\pi r}{v}.$$
- The **frequency** is the number of revolutions per second, $f=\frac{1}{T}=\frac{\omega}{2\pi}$.

### 2. Why there is an acceleration

Velocity is a vector: it has magnitude (the speed $v$) and direction (tangent to the circle). As the particle moves, the tangent direction turns, so the velocity vector turns even though its magnitude stays $v$.

Take two positions a short time $\Delta t$ apart, with a small angle $\Delta\theta$ between their radii. The velocity changes from $\mathbf{v}_1$ to $\mathbf{v}_2$, each of length $v$, with angle $\Delta\theta$ between them. For small $\Delta\theta$ the change in velocity has magnitude
$$\lvert\Delta\mathbf{v}\rvert\approx v\,\Delta\theta,$$
and it points (in the limit) towards the centre $O$, perpendicular to the velocity. The time taken is
$$\Delta t=\frac{\text{arc}}{\text{speed}}=\frac{r\,\Delta\theta}{v}.$$
So the magnitude of the acceleration is
$$a=\frac{\lvert\Delta\mathbf{v}\rvert}{\Delta t}=\frac{v\,\Delta\theta}{r\,\Delta\theta/v}=\frac{v^2}{r}.$$
With $v=r\omega$:
$$a=\frac{v^2}{r}=r\omega^2.$$
The **acceleration is always directed towards the centre** of the circle. It is called the **centripetal acceleration** ("centre-seeking"). It changes the direction of the velocity, not its size. (MD4 proves the same results with position vectors.)

### 3. The force needed: centripetal force

Newton's second law $\mathbf{F}=m\mathbf{a}$ must hold in the radial direction too. So a particle of mass $m$ moving in a circle of radius $r$ at constant speed $v$ needs a resultant force towards the centre of magnitude
$$F=\frac{mv^2}{r}=mr\omega^2=mv\omega.$$
This resultant is called the **centripetal force**. It is not a new kind of force: it must be provided by a real force (tension, friction, normal reaction, weight or a component of one of them). There is **no outward force** on the particle in this fixed (inertial) frame. If the real force towards the centre disappears, the particle flies off along the tangent.

### 4. Horizontal circular motion: standard models

**Method for every horizontal-circle problem:**
1. Draw a large diagram; mark the centre $O$ and the radius $r$ of the circle the particle moves on.
2. Mark the forces on the particle only. Mark the acceleration arrow towards $O$.
3. Resolve vertically and horizontally (or along the radius and tangent). In horizontal circular motion the acceleration is horizontal, so vertical acceleration is zero.
4. Write the radial equation: resultant towards the centre $=m\frac{v^2}{r}=mr\omega^2$.
5. Solve, and check whether the forces can physically supply what the equation assumes (for example, tension cannot be negative and friction has a maximum $F=\mu R$).

**(a) Car on a level circular road.** The only horizontal force is friction, which must point to the centre of the cornering circle: $F\le \mu R$ and vertically $R=mg$. So
$$\frac{mv^2}{r}\le \mu mg\quad\Rightarrow\quad v^2\le \mu r g\quad\Rightarrow\quad v_{\max}=\sqrt{\mu r g}.$$
Notice the mass cancels: the maximum safe speed is the same for a small car and a van.

**(b) Car on a banked track with no friction.** The track is inclined at angle $\theta$ to the horizontal; the normal reaction $R$ is perpendicular to the track. Resolving vertically and horizontally:
$$R\cos\theta=mg,\qquad R\sin\theta=\frac{mv^2}{r}.$$
Dividing gives the **banking condition**
$$\tan\theta=\frac{v^2}{rg},$$
which is independent of the mass of the vehicle.

**(c) Mass on a smooth horizontal table attached to a string through a hole.** The particle of mass $m$ moves in a circle of radius $r$ on the table; the string passes through a smooth hole to a hanging mass $M$ at rest. Tension $T$ provides the centripetal force, and the hanging mass is in equilibrium:
$$T=\frac{m v^2}{r}=mr\omega^2,\qquad T=Mg.$$
So $Mg=mr\omega^2$.

**(d) Particle pressed against the inside of a smooth vertical cylinder of radius $r$ (a "rotor").** The wall pushes the particle towards the centre: $R=mr\omega^2$. Vertically, friction balances weight at limiting equilibrium: $\mu R\ge mg$. Hence
$$mr\omega^2\ge\frac{mg}{\mu}\quad\Rightarrow\quad \omega^2\ge\frac{g}{\mu r}.$$

### 5. Modelling assumptions and limits

- The particle model ignores the size and spin of the body.
- Strings are light (no mass) and inextensible; pulleys, tables, tracks and walls are smooth unless stated.
- The road is horizontal or the banking exact; air resistance is ignored.
- If a real force exceeds its maximum (e.g. friction past limiting friction, or tension becomes zero), the circular model breaks down: a car skids, a string goes slack.
- For a real car, the circular path is not exact and speed is not truly constant; the constant-speed model is an approximation.

## Key terms

| Term | Meaning |
| --- | --- |
| Circular motion at constant speed | Motion on a circle where the speed $v$ is constant but the velocity direction changes |
| Angular speed $\omega$ | Angle swept out by the radius per unit time, in rad s$^{-1}$ |
| Radian | The angle subtended at the centre by an arc equal in length to the radius |
| Period $T$ | Time for one complete revolution, $T=2\pi/\omega$ |
| Frequency $f$ | Number of revolutions per second, $f=1/T$ |
| Tangential | Along the tangent to the circle; the direction of the velocity |
| Centripetal acceleration | Acceleration of magnitude $v^2/r=r\omega^2$ directed towards the centre |
| Centripetal force | Resultant force of magnitude $mv^2/r=mr\omega^2$ directed towards the centre |
| Banked track | A track inclined at angle $\theta$ so the normal reaction has a horizontal component |
| Limiting friction | The maximum friction $\mu R$ that a surface can provide |
| Rotor | A rotating vertical cylinder whose wall presses a particle towards the centre |
| Inertial frame | A fixed (non-rotating) frame of reference in which Newton's laws hold in the simple form $F=ma$ |
| Cone / horizontal circle | The path of the particle is a horizontal circle when motion is horizontal circular motion |
| Check equation | Radial equation "resultant towards centre $=mv^2/r$", written on every problem |

## Worked examples

### Example 1: kinematics of a cycle track (5 marks)

A cyclist rides round a circular track of radius $25\,\text{m}$ at a constant speed of $8\,\text{m s}^{-1}$. Find the angular speed, the period and the magnitude of the acceleration.

1. Angular speed: $\omega=\dfrac{v}{r}=\dfrac{8}{25}=0.32\,\text{rad s}^{-1}$. (M1, A1)
2. Period: $T=\dfrac{2\pi}{\omega}=\dfrac{2\pi}{0.32}=19.6\,\text{s}$ (3 s.f.). (M1, A1)
3. Acceleration: $a=\dfrac{v^2}{r}=\dfrac{64}{25}=2.56\,\text{m s}^{-2}$, directed towards the centre of the track. (A1)

### Example 2: car on a level road (5 marks)

A car goes round a level circular bend of radius $60\,\text{m}$. The coefficient of friction between the tyres and the road is $0.7$. Find the maximum speed at which the car can safely take the bend, and state whether the answer depends on the mass of the car.

1. Friction provides the centripetal force: $F=\dfrac{mv^2}{r}$, with $F\le\mu R$. (M1)
2. Vertically $R=mg$, so the maximum friction is $\mu mg$. (M1)
3. $\dfrac{mv^2}{r}\le\mu mg\Rightarrow v^2\le\mu rg$. Mass cancels. (M1)
4. $v_{\max}=\sqrt{0.7\times60\times9.8}=\sqrt{411.6}=20.3\,\text{m s}^{-1}$ (3 s.f.). The answer is independent of the mass. (A1, A1)

### Example 3: banked racing track (5 marks)

A racing track of radius $120\,\text{m}$ is banked at $20^\circ$ to the horizontal. (a) Find the speed at which a car can take the bend with no reliance on friction. (b) Find the angle of banking needed for the same car to take the bend at $25\,\text{m s}^{-1}$ with no friction. Use $g=9.8\,\text{m s}^{-2}$.

(a) 1. Normal reaction $R$ at angle $\theta$ to the vertical; no friction: $R\cos\theta=mg$ and $R\sin\theta=\dfrac{mv^2}{r}$. (M1)
2. Divide: $\tan\theta=\dfrac{v^2}{rg}$, so $v=\sqrt{rg\tan\theta}$. (M1)
3. $v=\sqrt{120\times9.8\times\tan20^\circ}=\sqrt{1176\times0.36397}=\sqrt{428.0}=20.7\,\text{m s}^{-1}$ (3 s.f.). (A1)

(b) 4. $\tan\theta=\dfrac{v^2}{rg}=\dfrac{25^2}{120\times9.8}=\dfrac{625}{1176}=0.5315$. (M1)
5. $\theta=\arctan(0.5315)=28.0^\circ$ (1 d.p.). (A1)

### Example 4: mass on a smooth table (6 marks)

A particle of mass $0.5\,\text{kg}$ rests on a smooth horizontal table and is attached to one end of a light inextensible string. The string passes through a smooth hole in the table and a mass of $0.3\,\text{kg}$ hangs in equilibrium at the other end. The particle moves in a circle of radius $0.4\,\text{m}$ on the table. Find the tension in the string, the angular speed of the particle and its speed. Use $g=9.8\,\text{m s}^{-2}$.

1. The hanging mass is in equilibrium: $T=Mg=0.3\times9.8=2.94\,\text{N}$. (M1, A1)
2. On the table, the tension is the only horizontal force and provides the centripetal force: $T=mr\omega^2$. (M1)
3. $\omega^2=\dfrac{T}{mr}=\dfrac{2.94}{0.5\times0.4}=\dfrac{2.94}{0.2}=14.7$, so $\omega=\sqrt{14.7}=3.83\,\text{rad s}^{-1}$ (3 s.f.). (M1, A1)
4. Speed: $v=r\omega=0.4\times3.83=1.53\,\text{m s}^{-1}$ (3 s.f.). (A1)

## Exam technique and mark-scheme wording

- **Draw a diagram.** Show the circle, its centre and radius, the particle, all real forces on the particle, and the acceleration arrow pointing to the centre. A clear diagram usually earns a method mark when the question says "show" or "find" a force.
- **Quote the radial equation first.** Write "resultant force towards the centre $=\dfrac{mv^2}{r}$" before substituting. This is where the M1 comes from.
- **State the direction.** "Directed towards the centre of the circle" earns the accuracy or explanation mark; "inwards" alone is often accepted, "outwards" is wrong.
- **Radians.** $\omega$ in rad s$^{-1}$ gives $v=r\omega$ directly. If an angular speed is given in revolutions per minute, convert first (see MD2).
- **Vertical equilibrium.** In horizontal circular motion, resolve vertically separately ($R=mg$ or $R\cos\theta=mg$) and set the radial resultant equal to $mr\omega^2$. Do not mix the two directions.
- **No friction or smooth surfaces.** If the question says "smooth", omit friction; if "rough" or "limiting equilibrium", use $F=\mu R$.
- **Command word "show that".** Start from the general equation and rearrange to the given result; show every algebraic step and do not substitute numbers mid-way if symbols were requested.
- **"Explain" or "state" questions (AO2/AO3).** Say why the force is centripetal: for example "the friction between the tyres and the road provides the resultant force towards the centre of the bend, which is needed because the velocity direction is changing".
- **Allow** $g=9.8$ or $9.81$ unless the question states otherwise; **do not accept** answers left as fractions when a decimal to 3 s.f. is asked.
- **Units.** Use m s$^{-2}$ for acceleration and N for force. A missing unit on a final answer costs the accuracy mark when units are requested.

## Common examiner mistakes

1. **Writing an outward "centrifugal" force on the particle.** In the fixed frame there is no outward force; the resultant force is towards the centre. (Only in a rotating frame does an outward pseudo-force appear, and the syllabus mechanics questions use the fixed frame.)
2. **Using $\omega$ in revolutions per second in $v=r\omega$ or $a=r\omega^2$.** Convert to rad s$^{-1}$ first: $\omega=2\pi\times\text{(rev s}^{-1})$.
3. **Forgetting that speed can be constant while acceleration is not zero.** Candidates write "$a=0$ because speed is constant". Correct: the direction of the velocity changes, so there is a centripetal acceleration.
4. **Dividing the resultant by $m$ twice.** In $F=mv^2/r$, $F$ is the resultant (net) force towards the centre; never include an extra $mv^2/r$ term when resolving.
5. **Treating friction as unlimited.** Friction must obey $F\le\mu R$. If the required centripetal force exceeds $\mu R$, the car skids and the circular model fails.
6. **In banking problems, using $R=mg$ vertically instead of $R\cos\theta=mg$.** The normal reaction has a vertical component $R\cos\theta$ and a horizontal component $R\sin\theta$.
7. **Mixing the radius of the circle with the length of a string.** On a table with a hole through the centre the radius of the circle is the length of the string on the table; check the geometry before substituting.
8. **Missing units or rounding too early.** Carry at least 4 significant figures through the working ($0.383$ rad s$^{-1}$ etc.) then round the final answer to 3 s.f.

## Self-check quiz

1. A particle moves in a circle of radius $0.8\,\text{m}$ at a constant speed of $4\,\text{m s}^{-1}$. Find its angular speed, period and acceleration.
2. A wheel of radius $0.35\,\text{m}$ rotates at $12\,\text{rad s}^{-1}$. Find the speed of a point on the rim and its acceleration towards the axle.
3. A car rounds a level circular bend of radius $45\,\text{m}$ with coefficient of friction $0.8$. Find the maximum safe speed. Use $g=9.8\,\text{m s}^{-2}$.
4. A track of radius $80\,\text{m}$ is banked at angle $\theta$ to the horizontal so that a car can take the bend at $22\,\text{m s}^{-1}$ with no friction. Find $\theta$.
5. A rotor of radius $3\,\text{m}$ has coefficient of friction $0.4$ between the wall and a person on it. Find the minimum angular speed so that the person does not slide down. Use $g=9.8\,\text{m s}^{-2}$.
6. A particle of mass $0.6\,\text{kg}$ is on a smooth horizontal table attached by a string through a central hole to a hanging mass of $0.2\,\text{kg}$ at rest. The particle circles at radius $0.5\,\text{m}$. Find the angular speed of the particle.
7. A particle moves round a circle at constant speed. Explain why its acceleration is not zero, and state the direction of the acceleration.
8. A particle completes 5 revolutions in $4\,\text{s}$ on a circle of radius $0.5\,\text{m}$. Find its angular speed, period and acceleration.

## Self-check answers

1. $\omega=\dfrac{v}{r}=\dfrac{4}{0.8}=5\,\text{rad s}^{-1}$; $T=\dfrac{2\pi}{5}=1.26\,\text{s}$; $a=\dfrac{v^2}{r}=\dfrac{16}{0.8}=20\,\text{m s}^{-2}$ towards the centre. (M1 for each formula, A1 for answers)
2. $v=r\omega=0.35\times12=4.2\,\text{m s}^{-1}$; $a=r\omega^2=0.35\times144=50.4\,\text{m s}^{-2}$ towards the axle. (A1, A1)
3. $v_{\max}=\sqrt{\mu rg}=\sqrt{0.8\times45\times9.8}=\sqrt{352.8}=18.8\,\text{m s}^{-1}$ (3 s.f.). (M1 for $mv^2/r\le\mu mg$, A1)
4. $\tan\theta=\dfrac{v^2}{rg}=\dfrac{22^2}{80\times9.8}=\dfrac{484}{784}=0.6173$, so $\theta=\arctan(0.6173)=31.7^\circ$ (1 d.p.). (M1, A1)
5. Wall gives $R=mr\omega^2$; friction balances weight: $\mu R\ge mg$, so $\omega^2\ge\dfrac{g}{\mu r}=\dfrac{9.8}{0.4\times3}=\dfrac{9.8}{1.2}=8.167$. $\omega\ge2.86\,\text{rad s}^{-1}$ (3 s.f.). (M1, A1)
6. $T=Mg=0.2\times9.8=1.96\,\text{N}$; $\omega^2=\dfrac{T}{mr}=\dfrac{1.96}{0.6\times0.5}=\dfrac{1.96}{0.3}=6.533$; $\omega=2.56\,\text{rad s}^{-1}$ (3 s.f.). (M1, A1)
7. The speed is constant but the direction of the velocity is always changing along the tangent, so the velocity vector changes and there is an acceleration. The acceleration is directed towards the centre of the circle (centripetal). (B1, B1)
8. Angle $=5\times2\pi=10\pi$ rad in $4\,\text{s}$: $\omega=\dfrac{10\pi}{4}=7.85\,\text{rad s}^{-1}$; $T=\dfrac{2\pi}{\omega}=\dfrac{2\pi}{10\pi/4}=0.8\,\text{s}$; $a=r\omega^2=0.5\times(7.85)^2=30.8\,\text{m s}^{-2}$. (M1, A1, A1)
