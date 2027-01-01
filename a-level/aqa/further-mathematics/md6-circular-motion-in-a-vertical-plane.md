**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MD6.

## What you need to know

In **circular motion in a vertical plane** a particle moves on a circle of radius $r$ that stands upright, so gravity acts along the plane of the circle. The speed is **not** constant: the particle gains speed going down and loses speed going up. At every point the acceleration has a component $\frac{v^2}{r}$ directed towards the centre (the **centripetal** acceleration) and a tangential component caused by the tangential forces.

**Analogy:** think of a roller-coaster loop or a conker swung in a full vertical circle on a string. At the top of the loop you feel light because gravity and the track both push you round; at the bottom you feel heavy because the seat has to push up harder than your weight to turn you.

### Forces at any point

1. Choose the angle $\theta$ measured from the **upward vertical** through the centre $O$, so the particle is at position $(r\sin\theta,\ r\cos\theta)$ relative to $O$ (or measure from the lowest point if easier — just define it clearly).
2. **Radial direction, towards the centre:** apply Newton's second law:
   $$\text{resultant towards }O = m\frac{v^2}{r}.$$
3. **Tangential direction:** the resultant along the tangent is $m a_t$, where $a_t$ is the rate of change of speed. Gravity's component provides this: for a particle released from rest, the speed changes as it falls.
4. **Energy link:** because the only force doing work is gravity (a conservative force), the speed at two heights is linked by
   $$\frac12 m v_1^2 + m g h_1 = \frac12 m v_2^2 + m g h_2,\qquad\text{that is}\qquad v_2^2 = v_1^2 - 2g(h_2-h_1).$$
   Equivalently "loss of kinetic energy $=$ gain of potential energy". You cannot use $v=u+at$ with constant $a$ here, because the acceleration is not constant.

### The four standard models (learn which condition each gives)

Let $r$ be the radius of the circle, $v_t$ the speed at the highest point and $v_b$ the speed at the lowest point.

| Model | Radial equation at the top | Condition to keep contact / stay taut |
| --- | --- | --- |
| Particle **on a light string** (or on the outside of a smooth circular track) | $T+mg=\dfrac{mv_t^2}{r}$ | $T\ge 0$, so $v_t^2\ge gr$ |
| Particle **inside a smooth sphere / loop track** (contact pushes inwards) | $mg-N=\dfrac{mv_t^2}{r}$ | $N\ge 0$, so $v_t^2\le gr$; the particle **leaves** when $N=0$ |
| Particle **on a smooth wire or threaded bead** (can be pushed or pulled) | any normal force either way | just needs $v^2>0$ at the top to keep moving: $v_t^2>0$ |
| Particle **inside a smooth sphere, general angle $\theta$ from top** | $mg\cos\theta-N=\dfrac{mv^2}{r}$ | leaves where $N=0$, i.e. $v^2=gr\cos\theta$ |

**Proof of the string result.** On a string of radius $r$, to complete a full circle the string must stay taut at the top, where $T+mg=\frac{mv_t^2}{r}$ and $T\ge0$, hence $v_t^2\ge gr$. Energy from the bottom to the top (height $2r$) gives
$$v_b^2=v_t^2+2g(2r)\ge gr+4gr=5gr.$$
So the minimum speed at the lowest point for a full circle on a string is $v_b=\sqrt{5gr}$, and at that speed $T=0$ at the top.

**Inside a smooth sphere released from rest at the top.** With $u\approx0$ at the top, energy from the top (angle $\theta$, height fallen $r(1-\cos\theta)$) gives $v^2=2gr(1-\cos\theta)$. The particle leaves where $N=0$, i.e. $v^2=gr\cos\theta$. Equate:
$$2gr(1-\cos\theta)=gr\cos\theta\ \Rightarrow\ \cos\theta=\tfrac23\ \Rightarrow\ \theta=48.2^\circ\ \text{(3 s.f.)},$$
with speed $v=\sqrt{2gr/3}$ and height $\frac{5}{3}r$ above the lowest point (that is, $\frac23 r$ above the centre).

### Tension in the string at any point

At angle $\theta$ from the top: $T=mg\cos\theta+\dfrac{mv^2}{r}$, and at the bottom $\theta=180^\circ$: $T=\dfrac{mv_b^2}{r}+mg$. The tension is largest at the lowest point, where $T-mg=\frac{mv^2}{r}$.

### Numbered method

1. Draw the vertical circle, mark the centre $O$, the radius $r$ and the angle $\theta$ you will use (say from the upward vertical).
2. At the position required, resolve **towards the centre**: write "resultant towards the centre $=mv^2/r$", taking care with the signs: weight points down, so at the top it points **towards** the centre and adds to $T$ (or $N$); at the bottom it points **away** from the centre.
3. Use energy to relate speeds at two heights: $v_2^2=v_1^2-2g\Delta h$.
4. Apply the model's condition: string $T\ge0$; inside a sphere $N\ge0$ (leaves at $N=0$); wire $v^2>0$.
5. Solve for the unknown speed, tension, normal reaction or angle.
6. Check the answer physically: $T\ge0$, $N\ge0$, $v^2>0$, and the energy equation satisfied.

## Key terms

| Term | Meaning |
| --- | --- |
| Vertical circle | Circular path whose plane includes the vertical, so weight acts in the plane of motion |
| Centripetal acceleration | Acceleration $v^2/r$ towards the centre of the circle |
| Radial direction | Along the radius, pointing towards the centre |
| Tangential direction | Along the tangent to the circle; the direction of the velocity |
| Tension $T$ | Pull in a string; cannot be negative, so a string cannot push |
| Normal reaction $N$ | Push from a smooth surface; cannot be negative, so a particle loses contact when $N=0$ |
| Smooth track | Frictionless surface; the reaction is perpendicular to the surface |
| Top of the circle | Highest point of the path, where the weight points towards the centre |
| Bottom of the circle | Lowest point of the path, where the weight points away from the centre |
| Just completes the circle | Limiting case where the string or contact is about to go slack: $T=0$ or $N=0$ at the top |
| Levelling off / leaves the surface | Normal reaction falls to zero and the particle alone follows a projectile path |
| Energy conservation | $\frac12mu^2+mgh_1=\frac12mv^2+mgh_2$ with only gravity doing work |

## Worked examples

### Example 1 (4 marks)
A particle of mass $0.5\,\text{kg}$ on a light string of length $0.8\,\text{m}$ is swung in a vertical circle. Find the least speed at the lowest point needed to complete the circle, and the tension in the string at the lowest point at that speed. Take $g=9.8\,\text{m s}^{-2}$.

1. At the top, for the string to stay taut: $T+mg=\dfrac{mv_t^2}{r}$ with $T\ge0$, so $v_t^2\ge gr=9.8\times0.8=7.84$. (M1 for $T+mg=mv_t^2/r$, A1 for $v_t^2=gr$)
2. Energy from bottom to top (rise $2r=1.6\,\text{m}$): $v_b^2=v_t^2+4gr=7.84+31.36=39.2$. (M1)
3. $v_b=\sqrt{39.2}=6.26\,\text{m s}^{-1}$ (3 s.f.). (A1)
4. At the bottom: $T-mg=\dfrac{mv_b^2}{r}$, so $T=0.5\times\dfrac{39.2}{0.8}+0.5\times9.8=24.5+4.9=29.4\,\text{N}$. (A1)

### Example 2 (5 marks)
A particle of mass $0.2\,\text{kg}$ on a string of length $0.5\,\text{m}$ is given a horizontal speed of $6\,\text{m s}^{-1}$ at the lowest point. Show that it completes the circle. Find its speed and the tension at the highest point, and the tension at the lowest point.

1. Minimum speed at the lowest point: $v_b^2\ge 5gr=5\times9.8\times0.5=24.5$, i.e. $v_b\ge4.95\,\text{m s}^{-1}$. Since $6>4.95$ it completes the circle. (M1, A1)
2. Speed at the top: $v_t^2=6^2-4gr=36-19.6=16.4$, so $v_t=4.05\,\text{m s}^{-1}$. (M1, A1)
3. At the top: $T+mg=\dfrac{mv_t^2}{r}$, so $T=\dfrac{0.2\times16.4}{0.5}-0.2\times9.8=6.56-1.96=4.6\,\text{N}$. (A1)
4. At the bottom: $T-mg=\dfrac{mv_b^2}{r}$, so $T=\dfrac{0.2\times36}{0.5}+1.96=14.4+1.96=16.4\,\text{N}$. (A1)

### Example 3 (5 marks)
A particle slides from rest just inside the top of a smooth sphere of radius $r$. Find the angle $\theta$ from the top at which it leaves the surface, its speed there, and the height above the centre at which this happens.

1. At angle $\theta$ from the upward vertical, resolving towards the centre: $mg\cos\theta-N=\dfrac{mv^2}{r}$. (M1)
2. The particle leaves where $N=0$: $v^2=gr\cos\theta$. (M1)
3. Energy from the top (fall $r(1-\cos\theta)$): $v^2=2gr(1-\cos\theta)$. (M1)
4. Equate: $2gr(1-\cos\theta)=gr\cos\theta\ \Rightarrow\ 3\cos\theta=2$, so $\cos\theta=\frac23$ and $\theta=48.2^\circ$. (A1)
5. Speed: $v=\sqrt{gr\cos\theta}=\sqrt{2gr/3}$. Height above the centre is $r\cos\theta=\frac23 r$ (above the bottom it is $r+\frac23r=\frac53r$). (A1)

### Example 4 (5 marks)
A bead threaded on a smooth circular wire of radius $0.3\,\text{m}$ is given speed $3\,\text{m s}^{-1}$ at the lowest point. Show that it reaches every point of the wire and find its speed at the top.

1. For a bead on a wire the normal reaction can act in either direction, so there is no $T\ge0$ or $N\ge0$ restriction; the only requirement is that the speed stays positive at the top. (A1)
2. Energy from the bottom to the top (rise $2r=0.6\,\text{m}$): $v_t^2=u^2-4gr=9-4\times9.8\times0.3=9-11.76=-2.76<0$. (M1, A1)
3. Since $v_t^2<0$ is impossible, the bead does **not** reach the top: its speed becomes zero when the rise is $h=\dfrac{u^2}{2g}=\dfrac{9}{19.6}=0.459\,\text{m}$ (less than $0.6\,\text{m}$), and it then slides back. (M1, A1)
4. So $3\,\text{m s}^{-1}$ at the lowest point is not enough: it needs $u^2>4gr=11.76$, i.e. $u>3.43\,\text{m s}^{-1}$.

## Exam technique and mark-scheme wording

- **Draw a large clear diagram** and mark the level of the centre. Calculating heights above the centre avoids many errors.
- **Write the radial equation in words first:** "towards the centre, resultant $=mv^2/r$". At the top of a string circle the weight acts towards the centre so the equation is $T+mg=\frac{mv^2}{r}$; at the bottom it is $T-mg=\frac{mv^2}{r}$. Getting these signs right is where the method marks are won or lost.
- **Say which condition your limit uses.** "The string remains taut provided $T\ge0$" or "the particle stays in contact provided $N\ge0$". For "just completes the circle", state "$T=0$ at the highest point".
- **Energy, not $v=u+at$.** Do not use constant-acceleration formulae in a vertical circle; the acceleration changes. Show the heights explicitly: "rise from bottom to top is $2r$".
- For "**show that it leaves at ...**" answers expect the three steps: radial equation with $N=0$, energy equation, and elimination of $v^2$ to give $\cos\theta$.
- The phrase "**show that the bead completes the circle**" on a wire needs the criterion $v^2>0$ at the top; if the result is negative, say clearly that it does not complete the circle.
- AO3 marks come from **interpreting the model**: a string cannot push; a track supplies a one-sided push; a real string stretches, air resistance reduces speed; the bead on a wire is an idealisation because a real wire has friction.
- Keep answers to 3 significant figures, use radians only if the question gives radians, and give the angle as "the angle from the upward vertical" (state the reference direction).

## Common examiner mistakes

1. **Omitting the weight from the radial equation at the top.** Correct: $T+mg=\frac{mv^2}{r}$, because at the top the weight points towards the centre.
2. **Using $T-mg=\frac{mv^2}{r}$ at the top.** That form is for the lowest point only.
3. **Assuming the speed is constant around the circle.** In a vertical circle the speed changes; only the centripetal component of acceleration is $v^2/r$.
4. **Using $v^2=u^2+2as$ with constant acceleration.** Correct: use energy $\frac12mu^2+mgh_1=\frac12mv^2+mgh_2$ between two heights.
5. **Taking the minimum speed at the bottom as $\sqrt{gr}$.** On a string the top condition $v_t^2\ge gr$ gives $v_b^2\ge5gr$; the $\sqrt{gr}$ result applies at the **top**.
6. **Treating a bead on a wire like a string.** A wire can push or pull, so the condition is just $v^2>0$ at the top; requiring $v_t^2\ge gr$ would wrongly reject valid motions.
7. **Using the wrong condition for the inside of a sphere.** A particle inside a smooth sphere leaves the surface when the normal reaction $N=0$, giving $v^2=gr\cos\theta$, not $v^2=gr$.
8. **Forgetting the height change when going between top and bottom.** The vertical distance is $2r$ (top to bottom), and $r(1-\cos\theta)$ from the top to the point at angle $\theta$.

## Self-check quiz

1. State the radial equation at the top and at the bottom for a particle on a light string of length $r$.
2. A particle of mass $0.1\,\text{kg}$ on a string of length $0.6\,\text{m}$ completes a vertical circle with speed $5\,\text{m s}^{-1}$ at the top. Find the tension at the top and the speed at the bottom.
3. Find the minimum speed at the lowest point for a particle on a string of length $0.4\,\text{m}$ to complete a vertical circle. Take $g=9.8\,\text{m s}^{-2}$.
4. A particle on a string of length $1\,\text{m}$ is given speed $8\,\text{m s}^{-1}$ at the bottom. Find its speed at the top and the tension there for a mass of $0.2\,\text{kg}$.
5. A particle slides from rest inside a smooth sphere of radius $0.5\,\text{m}$. Find the angle from the top where it leaves the sphere and its speed there.
6. A bead on a smooth vertical wire circle of radius $0.2\,\text{m}$ is given speed $2.5\,\text{m s}^{-1}$ at the bottom. Does it reach the top? Show your working.
7. Explain why the tension in the string is greatest at the lowest point.
8. A student writes "$T=\frac{mv^2}{r}$ at the top of the circle". Explain what is wrong and write the correct equation.

```youtube
id: zI4D2pkAeZY
title: Motion in a vertical circle - particle on a string : ExamSolutions Maths Revision
channel: ExamSolutions
```

```youtube
id: DylRR4kOeH8
title: Motion in a vertical circle - Particle on a string when it goes slack : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. At the top: $T+mg=\dfrac{mv^2}{r}$ (weight towards the centre). At the bottom: $T-mg=\dfrac{mv^2}{r}$ (weight away from the centre).
2. Top: $T=\dfrac{0.1\times25}{0.6}-0.1\times9.8=4.167-0.98=3.19\,\text{N}$ (3 s.f.). Energy (rise $2r=1.2\,\text{m}$): $v_b^2=25+4\times9.8\times0.6=25+23.52=48.52$, $v_b=6.97\,\text{m s}^{-1}$.
3. $v_b^2=5gr=5\times9.8\times0.4=19.6$, $v_b=4.43\,\text{m s}^{-1}$.
4. $v_t^2=8^2-4\times9.8\times1=64-39.2=24.8$, $v_t=4.98\,\text{m s}^{-1}$. Tension: $T=\dfrac{0.2\times24.8}{1}-0.2\times9.8=4.96-1.96=3.00\,\text{N}$.
5. $\cos\theta=\frac23$, $\theta=48.2^\circ$; $v=\sqrt{2gr/3}=\sqrt{2\times9.8\times0.5/3}=\sqrt{3.267}=1.81\,\text{m s}^{-1}$.
6. $v_t^2=u^2-4gr=6.25-4\times9.8\times0.2=6.25-7.84=-1.59<0$: impossible, so it does not reach the top. It stops after rising $h=u^2/(2g)=6.25/19.6=0.319\,\text{m}$, which is less than the $0.4\,\text{m}$ needed to reach the top from the bottom.
7. At the bottom the weight points away from the centre, so the tension has to provide the centripetal acceleration **and** support the weight: $T=mg+\frac{mv^2}{r}$. The speed is also greatest at the bottom by energy conservation, so both terms are largest there.
8. The weight must be included: at the top gravity already points towards the centre, so $T+mg=\frac{mv^2}{r}$, giving $T=\frac{mv^2}{r}-mg$. Writing $T=\frac{mv^2}{r}$ understates the required tension and is only valid if gravity is ignored.
