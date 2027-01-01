**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MD3.

## What you need to know

In circular motion the speed $v$, the angular speed $\omega$, the radius $r$ and the acceleration $a$ are tied together by three equations:
$$v=r\omega,\qquad a=\frac{v^2}{r}=r\omega^2=vw.$$
This note proves the acceleration result, rewrites it in every useful form, and applies it with Newton's second law to the standard horizontal-circle models. It links to MD1 (motion in a circle at constant speed) and MD4 (the vector proof).

**Analogy:** a conker on a string whirled in a circle. Double the speed and you need four times the pull; halve the string and you need double the pull for the same speed. That "speed squared over radius" pattern is the whole of the acceleration formula.

### 1. Deriving the acceleration from the geometry

Let the particle move on a circle of radius $r$ at constant speed $v$, with angular speed $\omega$ so that $v=r\omega$. In a short time $\Delta t$ the radius turns through a small angle $\Delta\theta=\omega\,\Delta t$. The velocity vector has length $v$ and turns through the same angle $\Delta\theta$ (both are perpendicular to their radius).

For small $\Delta\theta$ (in radians), the change in velocity has magnitude
$$\lvert\Delta\mathbf{v}\rvert\approx v\,\Delta\theta=v\omega\,\Delta t,$$
and it points towards the centre of the circle. So
$$a=\frac{\lvert\Delta\mathbf{v}\rvert}{\Delta t}=v\omega.$$
Using $v=r\omega$:
$$a=v\omega=r\omega^2=\frac{v^2}{r}.$$
In the limit $\Delta t\to0$ this becomes exact. The direction is **towards the centre**, perpendicular to the velocity. The acceleration does not change the speed; it changes the direction.

### 2. The four equivalent forms

| Quantity | In terms of $v$ and $r$ | In terms of $\omega$ and $r$ | In terms of $v$ and $\omega$ |
| --- | --- | --- | --- |
| Speed | $v$ | $v=r\omega$ | $v$ |
| Angular speed | $\omega=v/r$ | $\omega$ | $\omega$ |
| Acceleration | $a=\dfrac{v^2}{r}$ | $a=r\omega^2$ | $a=v\omega$ |
| Force (mass $m$) | $F=\dfrac{mv^2}{r}$ | $F=mr\omega^2$ | $F=mv\omega$ |
| Radius from $a$ | $r=\dfrac{v^2}{a}$ | $r=\dfrac{a}{\omega^2}$ | $r=\dfrac{v}{\omega}$ |

For constant angular acceleration problems (not needed for constant-speed circles): if the angular speed changes steadily at rate $\alpha$, then $\omega=\omega_0+\alpha t$ and $\theta=\omega_0t+\frac12\alpha t^2$, but the specification only needs constant speed here except where a question gives an average.

### 3. Newton's second law in the radial direction

The resultant force towards the centre must satisfy
$$F_{\text{radial}}=\frac{mv^2}{r}=mr\omega^2=mv\omega.$$
This resultant is the **centripetal force**. It is supplied by one or more real forces:

- **Tension** in a string (particle on a smooth table, pendulum bob, conical pendulum);
- **Friction** between tyres and road, or between a block and a turntable;
- **Normal reaction** from a banked track's component or from the wall of a rotor;
- **Gravity** towards the centre in an orbit;
- **A component** of any of these after resolving.

There is no extra "centripetal force" arrow in a force diagram: you resolve the real forces, find the resultant towards the centre, and set it equal to $mv^2/r$.

### 4. Numbered method for a horizontal-circle problem

1. Draw the particle and the circle; mark the centre $O$, the radius $r$ and the acceleration arrow towards $O$.
2. Mark every real force on the particle (weight, normal reaction, tension, friction).
3. Choose axes: either horizontal and vertical, or along the radius and tangent. In horizontal circular motion the acceleration is horizontal, so the vertical acceleration is zero.
4. Write the vertical equation (resultant $=0$) and the radial equation (resultant towards $O$ $=mv^2/r=mr\omega^2$).
5. Check the physical limits: tension $T\ge0$; friction $F\le\mu R$; normal reaction $R\ge0$.
6. Solve for the unknown, then state the direction or the limiting condition asked for.

### 5. Standard limiting results to recognise

**(a) Car on a flat bend of radius $r$, friction coefficient $\mu$.** Friction alone acts horizontally: $\dfrac{mv^2}{r}\le\mu mg$, so
$$v_{\max}=\sqrt{\mu rg}.$$
The mass cancels; both the maximum speed and the acceleration $a_{\max}=\mu g$ are independent of mass.

**(b) Banked track, no friction, angle $\theta$.** $R\cos\theta=mg$ and $R\sin\theta=\dfrac{mv^2}{r}$, so
$$\tan\theta=\frac{v^2}{rg}.$$

**(c) Mass on a smooth table with a string through a hole to a hanging mass $M$.** Tension $T=Mg$ and $T=mr\omega^2$, so
$$\omega=\sqrt{\frac{Mg}{mr}},\qquad v=\sqrt{\frac{Mgr}{m}}.$$

**(d) Rotor (inside of a smooth vertical cylinder), friction $\mu$.** $R=mr\omega^2$ and $\mu R\ge mg$, so the minimum angular speed is
$$\omega_{\min}=\sqrt{\frac{g}{\mu r}}.$$
The person stays up because the wall's normal reaction is large enough for friction to balance weight.

**(e) Particle on a rotating turntable at radius $r$, friction $\mu$.** At the limit of slipping, friction provides the whole centripetal force:
$$\omega_{\max}=\sqrt{\frac{\mu g}{r}},\qquad v_{\max}=\sqrt{\mu rg}.$$

### 6. Modelling assumptions and checks

- Particle model; the body's own rotation and size are ignored.
- Smooth surfaces have no friction; rough surfaces have friction $F\le\mu R$, with limiting equality when just about to slip.
- Strings are light and inextensible (and stay taut: $T>0$); pulleys smooth.
- Constant speed, fixed radius, horizontal circle; air resistance ignored.
- Limitations: real corners are not exact circles; a car's tyres have less grip in the wet; the rotor's friction coefficient varies; if a limit inequality is violated the model fails (the car skids, the particle slides down, the string goes slack).

## Key terms

| Term | Meaning |
| --- | --- |
| Angular speed $\omega$ | Rate of change of the angle, in rad s$^{-1}$ |
| Centripetal acceleration | Acceleration of magnitude $v^2/r=r\omega^2$ towards the centre |
| Centripetal force | Resultant real force of magnitude $mv^2/r=mr\omega^2$ towards the centre |
| Radial direction | Along the radius, pointing towards the centre of the circle |
| Tangential direction | Along the tangent; the direction of the velocity |
| Resultant force | Vector sum of all real forces on the particle |
| Limiting friction | $F=\mu R$, the greatest friction a surface can provide just before sliding |
| Smooth | No friction between surfaces |
| Banked curve | Track tilted at angle $\theta$ so the normal reaction has a horizontal component towards the centre |
| Rotor | Inner wall of a rotating vertical cylinder; normal reaction acts towards the axis |
| Turntable | Horizontal rotating disc; friction provides the centripetal force on a particle at rest on it |
| Mass independence | Situation where the mass cancels from both sides of the circular-motion equation |
| Check inequality | Condition such as $T\ge0$, $F\le\mu R$ or $\omega\ge\omega_{\min}$ for the model to hold |
| Assumption | Simplifying statement accepted in the model (for example "the track is smooth") |

## Worked examples

### Example 1: mass on a smooth table with a hanging mass (6 marks)

A particle of mass $0.25\,\text{kg}$ moves in a horizontal circle of radius $0.6\,\text{m}$ on a smooth table, attached by a light string through a smooth hole to a hanging mass $M$ in equilibrium. The particle's angular speed is $5\,\text{rad s}^{-1}$. Find the tension in the string and the value of $M$. Use $g=9.8\,\text{m s}^{-2}$.

1. Speed and acceleration: $v=r\omega=0.6\times5=3\,\text{m s}^{-1}$; $a=r\omega^2=0.6\times25=15\,\text{m s}^{-2}$ towards the hole. (M1, A1)
2. Tension provides the centripetal force: $T=ma=0.25\times15=3.75\,\text{N}$. (M1, A1)
3. Hanging mass in equilibrium: $Mg=T$, so $M=\dfrac{3.75}{9.8}=0.383\,\text{kg}$ (3 s.f.). (M1, A1)

### Example 2: roundabout and friction (6 marks)

A car of mass $1200\,\text{kg}$ goes round a level roundabout of radius $30\,\text{m}$ at $12\,\text{m s}^{-1}$. Find the acceleration, the friction needed and the minimum coefficient of friction between tyres and road. Use $g=9.8\,\text{m s}^{-2}$.

1. Acceleration: $a=\dfrac{v^2}{r}=\dfrac{12^2}{30}=\dfrac{144}{30}=4.8\,\text{m s}^{-2}$, directed towards the centre. (M1, A1)
2. Friction needed: $F=ma$ (the only horizontal force is friction) $=1200\times4.8=5760\,\text{N}$. (M1, A1)
3. Vertically $R=mg$, so the minimum coefficient satisfies $F\le\mu R$: $\mu\ge\dfrac{ma}{mg}=\dfrac{a}{g}=\dfrac{4.8}{9.8}=0.4897$. So $\mu\ge0.49$ (2 s.f.). (M1, A1)

### Example 3: rotor (4 marks)

A rotor of radius $2.5\,\text{m}$ has coefficient of friction $0.35$ between the wall and a rider. Find the minimum angular speed and the minimum rim speed so that the rider does not slide down. Use $g=9.8\,\text{m s}^{-2}$.

1. Normal reaction: $R=mr\omega^2$. (M1)
2. Friction balances weight at least: $\mu R\ge mg\Rightarrow \mu mr\omega^2\ge mg\Rightarrow\omega^2\ge\dfrac{g}{\mu r}$. (M1)
3. $\omega_{\min}=\sqrt{\dfrac{9.8}{0.35\times2.5}}=\sqrt{\dfrac{9.8}{0.875}}=\sqrt{11.2}=3.35\,\text{rad s}^{-1}$ (3 s.f.). (A1)
4. Minimum rim speed: $v=r\omega=2.5\times3.347=8.37\,\text{m s}^{-1}$ (3 s.f.). (A1)

### Example 4: banked track with no friction (5 marks)

A car of mass $1400\,\text{kg}$ takes a banked bend of radius $150\,\text{m}$ at $30\,\text{m s}^{-1}$ with no dependence on friction. Find the angle of banking $\theta$ and the normal reaction on the car. Use $g=9.8\,\text{m s}^{-2}$.

1. No friction: $R\cos\theta=mg$ and $R\sin\theta=\dfrac{mv^2}{r}$. (M1)
2. Divide: $\tan\theta=\dfrac{v^2}{rg}=\dfrac{30^2}{150\times9.8}=\dfrac{900}{1470}=0.6122$. (M1)
3. $\theta=\arctan(0.6122)=31.5^\circ$ (1 d.p.). (A1)
4. $R=\dfrac{mg}{\cos\theta}=\dfrac{1400\times9.8}{\cos31.5^\circ}=\dfrac{13720}{0.8526}=1.61\times10^4\,\text{N}$ (3 s.f.). (M1, A1)

## Exam technique and mark-scheme wording

- **Always state the radial equation in words or symbols first.** "Resultant towards the centre $=\dfrac{mv^2}{r}=mr\omega^2$" is the method mark.
- **The acceleration points to the centre.** Write "acceleration $4.8\,\text{m s}^{-2}$ towards the centre of the roundabout". Answers that say "outwards" score 0 for the direction.
- **Pick the right form of $a$.** Use $v^2/r$ when speed is given, $r\omega^2$ when angular speed is given, $v\omega$ when both are known.
- **Mass cancels only when it multiplies both sides.** In car-on-bend questions, write "maximum speed is independent of the mass" when asked to explain; in the rotor the same cancellation gives an angular speed independent of the rider's mass.
- **Limiting friction means equality.** "On the point of slipping" gives $F=\mu R$; "does not slip" gives $F\le\mu R$.
- **"Show that" questions.** Rearrange the general equations algebraically to the printed result, quoting $a=r\omega^2$ or $a=v^2/r$ as the starting point.
- **AO2/AO3 wording.** Explain physically: "the wall pushes the rider towards the centre of the cylinder with force $mr\omega^2$; the friction this permits balances the weight". State the assumption you rely on ("the wall is smooth apart from friction", "the bend is horizontal").
- **Allow**: the value $g=9.8$ or $9.81$ unless stated; **do not accept** treating $\omega$ in rpm as rad s$^{-1}$.
- **Final answer form.** Give 3 s.f. unless told otherwise, with units; a vector answer needs both magnitude and direction.

## Common examiner mistakes

1. **Adding an outward force to the diagram.** Only real forces go on the diagram; the resultant is towards the centre. An outward "centrifugal" arrow loses marks.
2. **Using $a=v^2/r$ with $r$ equal to the wrong length.** $r$ is the radius of the circle the particle moves on, not the whole length of the string unless the geometry says so.
3. **Writing $R=mg$ on a banked track.** The normal reaction is tilted: $R\cos\theta=mg$. Only the vertical component equals the weight.
4. **Writing $a=0$ because the speed is constant.** The direction of the velocity changes, so there is a centripetal acceleration $v^2/r$.
5. **Treating friction as unlimited.** The condition is $F\le\mu R$; if the required force is bigger, the model fails (the car skids).
6. **Mixing up the limits in the rotor or turntable.** For the rotor, normal reaction $R=mr\omega^2$ and friction holds the weight: $\mu R\ge mg$; for a turntable, friction itself is the horizontal centripetal force: $F=mr\omega^2\le\mu mg$.
7. **Forgetting the acceleration of the hanging mass on a table.** If the question says the hanging mass is in equilibrium, $T=Mg$. If the system accelerates (a different model), $T\ne Mg$.
8. **Dropping units.** Acceleration in m s$^{-2}$, force in N, angular speed in rad s$^{-1}$; a missing unit can cost the accuracy mark.

## Self-check quiz

1. A particle moves in a circle of radius $4\,\text{m}$ at $6\,\text{m s}^{-1}$. Find its acceleration and angular speed, and check that $r\omega^2$ gives the same acceleration.
2. A particle moves in a circle of radius $2\,\text{m}$ with angular speed $3\,\text{rad s}^{-1}$. Find its speed and acceleration.
3. A particle of mass $0.4\,\text{kg}$ on a smooth horizontal table is held in a circle of radius $0.8\,\text{m}$ by a tension of $5\,\text{N}$. Find its angular speed and speed.
4. A car rounds a level bend of radius $50\,\text{m}$ with coefficient of friction $0.6$. Find the maximum safe speed. Use $g=9.8\,\text{m s}^{-2}$.
5. A rotor of radius $4\,\text{m}$ rotates at $4\,\text{rad s}^{-1}$. Find the minimum coefficient of friction needed for a rider not to slide down. Use $g=9.8\,\text{m s}^{-2}$.
6. A truck of mass $3000\,\text{kg}$ takes a level bend of radius $80\,\text{m}$ at $15\,\text{m s}^{-1}$. Find the acceleration and the friction force needed.
7. A banked track of radius $100\,\text{m}$ lets a car take the bend at $20\,\text{m s}^{-1}$ with no friction. Find the banking angle. Use $g=9.8\,\text{m s}^{-2}$.
8. A particle on a smooth horizontal table is attached by a string through a central hole to a hanging mass. The string breaks. State what happens to the particle's motion and why.

```youtube
id: pCOcstF1DTo
title: Circular motion - Acceleration : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $a=\dfrac{v^2}{r}=\dfrac{36}{4}=9\,\text{m s}^{-2}$; $\omega=\dfrac{v}{r}=\dfrac{6}{4}=1.5\,\text{rad s}^{-1}$; $r\omega^2=4\times2.25=9\,\text{m s}^{-2}$. (M1, A1 each)
2. $v=r\omega=2\times3=6\,\text{m s}^{-1}$; $a=r\omega^2=2\times9=18\,\text{m s}^{-2}$ towards the centre. (A1, A1)
3. $T=mr\omega^2\Rightarrow\omega^2=\dfrac{T}{mr}=\dfrac{5}{0.4\times0.8}=\dfrac{5}{0.32}=15.625$; $\omega=3.95\,\text{rad s}^{-1}$; $v=r\omega=0.8\times3.953=3.16\,\text{m s}^{-1}$. (M1, A1, A1)
4. $v_{\max}=\sqrt{\mu rg}=\sqrt{0.6\times50\times9.8}=\sqrt{294}=17.1\,\text{m s}^{-1}$ (3 s.f.). (M1, A1)
5. $\mu\ge\dfrac{g}{r\omega^2}=\dfrac{9.8}{4\times16}=\dfrac{9.8}{64}=0.153$ (3 s.f.). (M1, A1)
6. $a=\dfrac{v^2}{r}=\dfrac{225}{80}=2.8125\,\text{m s}^{-2}$; $F=ma=3000\times2.8125=8438\,\text{N}=8.44\times10^3\,\text{N}$ (3 s.f.). (M1, A1, A1)
7. $\tan\theta=\dfrac{v^2}{rg}=\dfrac{400}{100\times9.8}=\dfrac{400}{980}=0.4082$; $\theta=\arctan(0.4082)=22.2^\circ$ (1 d.p.). (M1, A1)
8. With the tension gone there is no horizontal force, so by Newton's first law the particle carries on in a straight line along the tangent to its circle at its speed at that instant (a frictionless table cannot pull it back). It is no longer in circular motion because the centripetal force has vanished. (B1, B1)
