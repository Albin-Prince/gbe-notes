**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MD5.

## What you need to know

A **conical pendulum** is a particle of mass $m$ at the end of a light, inextensible string of length $L$ fixed at a point $O$. The particle moves in a horizontal circle at constant angular speed $\omega$, so the string sweeps out the curved surface of a cone with its axis vertical through $O$. This topic applies Newton's second law in circular motion ($F=mr\omega^2= m v^2/r$ towards the centre) to that geometry.

**Analogy:** picture the ride at a fairground where chairs hang on chains from a rotating canopy. Each chair rides in a horizontal circle and its chain tilts outward and swings round, tracing an invisible cone. The faster the ride turns, the wider the angle and the higher the chair rises.

### The geometry first

1. The string is fixed at $O$ and makes a constant angle $\theta$ with the **downward vertical** $OH$.
2. The particle $P$ moves in a horizontal circle of radius $r$ centred at the point $H$ on the vertical through $O$.
3. From the right-angled triangle $OHP$: $r=L\sin\theta$ and $OH=L\cos\theta$. Write $h=L\cos\theta$ for the depth of the circle below $O$.
4. The acceleration of $P$ is $\omega^2 r$ directed horizontally towards $H$ (the centre of the circle). There is no vertical acceleration, so the vertical acceleration is $0$.

### The two equations

The only forces on the particle are the tension $T$ along the string (towards $O$) and the weight $mg$ vertically down. Resolve along the string's directions.

1. **Vertically** (no acceleration): the upward component of $T$ balances the weight.
   $$T\cos\theta = mg.$$
2. **Horizontally, towards $H$:** the horizontal component of $T$ provides the centripetal resultant.
   $$T\sin\theta = mr\omega^2 = \frac{mv^2}{r}.$$
3. **Divide** the second equation by the first to eliminate $T$ and $m$:
   $$\tan\theta = \frac{r\omega^2}{g} = \frac{v^2}{rg}.$$

### The standard results

From the equations above, and using $r=L\sin\theta$:

| Quantity | Formula | Notes |
| --- | --- | --- |
| Tension | $T=\dfrac{mg}{\cos\theta}$ | Always greater than $mg$; grows as $\theta$ grows |
| Angular speed | $\omega=\sqrt{\dfrac{g\tan\theta}{r}}=\sqrt{\dfrac{g}{h}}$ | Uses $\tan\theta=r/h$, so $h=L\cos\theta$ |
| Speed | $v=r\omega=\sqrt{gr\tan\theta}$ | Along the tangent to the circle |
| Period | $\tau=\dfrac{2\pi}{\omega}=2\pi\sqrt{\dfrac{h}{g}}=2\pi\sqrt{\dfrac{L\cos\theta}{g}}$ | Time for one full circle |

**Key observation:** $\omega^2=g/h$ depends only on the depth $h$ of the circle below $O$. It does **not** depend on the mass $m$ of the particle, so a heavy and a light bob on strings of the same depth have the same period.

### Limits of the model

- As $\theta\to 90^\circ$, $h\to 0$ and $\omega\to\infty$: a string cannot be horizontal and still support the weight (it would need infinitely large tension).
- For small $\theta$, $h\approx L$ and $\omega\approx\sqrt{g/L}$: the pendulum behaves like a simple pendulum making small swings.
- The angular speed must be **strictly** $\omega=\sqrt{g/h}$ for the given angle: too fast and the particle rises (angle increases), too slow and it falls (angle decreases).

### Two-string version (particle tied to two light strings)

When a particle is attached to two light inextensible strings fixed at $A$ (above) and $B$ (below) on the same vertical line, both strings pull the particle towards their fixed points, and a string can only pull (its tension cannot be negative). Let the upper string make angle $\alpha$ with the vertical and the lower string make angle $\beta$ with the vertical, and let the common circle have radius $r$.

1. Draw the diagram with both strings, mark the centre of the circle and the radius $r$ horizontally.
2. Vertically (no acceleration): $T_1\cos\alpha = mg + T_2\cos\beta$.
3. Horizontally towards the centre: $T_1\sin\alpha + T_2\sin\beta = mr\omega^2$.
4. Geometry fixes the angles and $r$ (for example if both strings have the same length $a$ and the fixing points are $d$ apart, the particle sits halfway between them so $r=\sqrt{a^2-(d/2)^2}$).
5. Solve the two linear equations for $T_1$ and $T_2$, then impose $T_2\ge 0$: if your solution gives $T_2<0$, the lower string is slack and only the upper-string (single conical pendulum) equations apply.

### Numbered method for any conical pendulum question

1. Draw the side view: vertical axis, string at angle $\theta$, horizontal circle of radius $r$ drawn as a dashed horizontal line, and mark the centre $H$.
2. Write down $r=L\sin\theta$ and $h=L\cos\theta$ (or use whatever lengths the question gives).
3. Resolve vertically: $T\cos\theta=mg$ (add any other vertical forces if the question adds e.g. a horizontal string or a rough contact).
4. Resolve horizontally towards the centre: horizontal resultant $=mr\omega^2$.
5. Solve for the unknown ($T$, $\omega$, $\theta$, $r$, $L$ or period). Use $v=r\omega$ and $\omega=2\pi/\text{period}$ as needed.
6. Check the answer makes sense: $\theta<90^\circ$, $T>mg$, and $\omega$ consistent with $\omega^2=g/h$.

## Key terms

| Term | Meaning |
| --- | --- |
| Conical pendulum | Particle on a string moving in a horizontal circle so the string traces a cone |
| Angular speed $\omega$ | Rate of change of angle, in radians per second ($\text{rad s}^{-1}$) |
| Period $\tau$ | Time for one complete revolution, $\tau=2\pi/\omega$ |
| Centripetal resultant | The resultant force directed towards the centre of the circular path, magnitude $mr\omega^2$ |
| Radius of the circle $r$ | Horizontal distance from the particle to the vertical axis, $r=L\sin\theta$ |
| Depth $h$ | Vertical distance from the fixing point to the plane of the circle, $h=L\cos\theta$ |
| Tension $T$ | Pull along the string, directed from the particle towards the fixing point |
| Light inextensible string | String of negligible mass that does not stretch; it can only pull, never push |
| Particle model | Body treated as a point mass, so there are no rotational or size effects |
| Revolutions per minute (rpm) | Number of full turns per minute; convert with $\omega=2\pi\times\text{rpm}/60$ |
| Equilibrium in the vertical direction | Vertical forces balance because the motion is horizontal |
| Slack string | String with zero tension; it stops pulling if the equations give a negative tension |

## Worked examples

### Example 1 (4 marks)
A conical pendulum has string length $L=2\,\text{m}$ and the string makes $30^\circ$ with the downward vertical. Find the radius of the circle, the angular speed $\omega$, and the tension as a multiple of the weight $mg$. Take $g=9.8\,\text{m s}^{-2}$.

1. Radius: $r=L\sin 30^\circ=2\times 0.5=1\,\text{m}$. (A1)
2. Resolve vertically and horizontally: $T\cos30^\circ=mg$ and $T\sin30^\circ=mr\omega^2$. (M1 for both equations)
3. Divide: $\tan30^\circ=\dfrac{r\omega^2}{g}$, so $\omega^2=\dfrac{g\tan30^\circ}{r}=\dfrac{9.8\times\frac{1}{\sqrt3}}{1}=5.658$. (M1)
4. $\omega=\sqrt{5.658}=2.38\,\text{rad s}^{-1}$ (3 s.f.). (A1)
5. Tension: $T=\dfrac{mg}{\cos30^\circ}=\dfrac{mg}{0.866}=1.15\,mg$ (3 s.f.).

### Example 2 (5 marks)
A conical pendulum of length $L=1.5\,\text{m}$ makes $30$ revolutions per minute. Find the angular speed, the depth of the circle, the angle $\theta$ and the speed of the particle.

1. Angular speed: $30$ rpm is $30/60=0.5$ revolutions per second, so $\omega=2\pi\times0.5=\pi\,\text{rad s}^{-1}=3.14\,\text{rad s}^{-1}$. (M1)
2. Depth: $\omega^2=g/h$, so $h=\dfrac{g}{\omega^2}=\dfrac{9.8}{\pi^2}=0.993\,\text{m}$. (M1, A1)
3. Angle: $\cos\theta=\dfrac{h}{L}=\dfrac{0.993}{1.5}=0.662$, so $\theta=48.6^\circ$ (3 s.f.). (A1)
4. Radius: $r=L\sin\theta=1.5\times0.750=1.125\,\text{m}$.
5. Speed: $v=r\omega=1.125\times\pi=3.53\,\text{m s}^{-1}$. (A1) Check: $gr\tan\theta=9.8\times1.124\times1.132=12.47=v^2$. ✓

### Example 3 (5 marks)
A particle of mass $0.5\,\text{kg}$ on a string of length $1.2\,\text{m}$ is swung as a conical pendulum. The string will break if the tension exceeds $8\,\text{N}$. Find the greatest possible angular speed and the corresponding angle with the vertical.

1. Tension: $T=\dfrac{mg}{\cos\theta}\le 8$, so $\cos\theta\ge \dfrac{0.5\times9.8}{8}=0.6125$. The largest $\theta$ (and fastest motion) occurs when $T=8\,\text{N}$. (M1, A1)
2. Angle: $\theta=\arccos(0.6125)=52.2^\circ$. (A1)
3. Depth: $h=L\cos\theta=1.2\times0.6125=0.735\,\text{m}$.
4. Angular speed: $\omega=\sqrt{\dfrac{g}{h}}=\sqrt{\dfrac{9.8}{0.735}}=\sqrt{13.33}=3.65\,\text{rad s}^{-1}$. (M1, A1)
5. Speed: $v=L\sin\theta\,\omega=1.2\times0.7906\times3.65=3.46\,\text{m s}^{-1}$.

### Example 4 (6 marks)
A particle of mass $0.4\,\text{kg}$ is attached to two light inextensible strings, each of length $0.5\,\text{m}$, fixed at points $A$ and $B$ on a vertical line with $AB=0.6\,\text{m}$. The particle moves in a horizontal circle about $AB$ with angular speed $\omega$. The strings are taut and make angles $\alpha$ (upper) and $\beta$ (lower) with the vertical. (a) Show that $\cos\alpha=\cos\beta=0.6$ and find the radius. (b) Find the greatest $\omega$ for which both strings remain taut.

1. Equal string lengths make the particle lie at the midpoint of $AB$, $0.3\,\text{m}$ below $A$ and $0.3\,\text{m}$ above $B$. (M1)
2. $\cos\alpha=\dfrac{0.3}{0.5}=0.6$ and $\sin\alpha=0.8$; by symmetry $\cos\beta=0.6$ and $\sin\beta=0.8$. (A1)
3. Radius: $r=0.5\sin\alpha=0.5\times0.8=0.4\,\text{m}$. (A1)
4. Vertically: $0.6T_1=mg+0.6T_2$, so $0.6(T_1-T_2)=0.4\times9.8=3.92$ and $T_1-T_2=6.533$. (M1)
5. Horizontally: $0.8T_1+0.8T_2=mr\omega^2$, so $T_1+T_2=\dfrac{0.4\times0.4\,\omega^2}{0.8}=0.2\,\omega^2$. (M1)
6. The lower string is just taut when $T_2=0$. Then $T_1=6.533$ and $T_1+T_2=6.533=0.2\,\omega^2$, giving $\omega^2=32.67$ and $\omega=5.72\,\text{rad s}^{-1}$. So both strings are taut for $0<\omega\le 5.72\,\text{rad s}^{-1}$ (for larger $\omega$ the particle rises and only the upper string supports it). (A1)

## Exam technique and mark-scheme wording

- **Always draw a diagram.** In MD questions a clear side view with $\theta$, $r$, $L$, $T$ and $mg$ marked is usually worth a mark and prevents sign errors.
- **Write the two resolution equations separately** and say which direction each is along: "vertically, there is no acceleration, so $T\cos\theta=mg$" and "towards the centre of the circle, the resultant is $mr\omega^2$". These two statements earn the method marks.
- The phrase "**the resultant force towards the centre** is $mr\omega^2$" is the required wording; never write "centrifugal force" or "$mv^2/r$ acting outwards" in an inertial frame.
- If you are asked to "**show that** $\omega=\sqrt{g/h}$", derive it: divide the equations and substitute $r=h\tan\theta$. Do not simply quote it.
- When the question gives rpm, show the conversion $\omega=\frac{2\pi N}{60}$ explicitly.
- For "**greatest speed for which both strings are taut**", the final mark is for the **condition** $T_2\ge 0$ (or $T_2=0$ at the limit) and a clear statement that a string cannot push. Say "the lower string becomes slack when $T_2=0$".
- For "**state the modelling assumptions**" answers accept: light inextensible string, particle model, no air resistance, string taut, motion in a horizontal circle at constant angular speed. AO3 marks come from **criticising or refining** the model, e.g. real strings stretch, the bob has size, air resistance damps the motion and makes a true horizontal circle hard to maintain.
- Keep answers to 3 significant figures unless the question says otherwise; keep radians for $\omega$ and seconds for period.

## Common examiner mistakes

1. **Using the wrong angle.** The angle $\theta$ must be measured from the **downward vertical**, not the horizontal. If the question gives the angle with the horizontal, take the complement first.
2. **Putting $r=L$.** The radius of the circle is $r=L\sin\theta$. Writing $r=L$ is a common slip and loses accuracy marks.
3. **Writing $T=mg$ vertically and inventing a horizontal force.** With one string the vertical equation is $T\cos\theta=mg$, not $T=mg$.
4. **Adding an outward centrifugal force.** Correct version: in an inertial frame the resultant towards the centre equals $mr\omega^2$.
5. **Accepting a negative tension.** If solving the two-string equations gives $T_2<0$, the model has broken down: the lower string is slack and you must switch to the single-string equations.
6. **Mixing units.** rpm is not $\text{rad s}^{-1}$. Convert with $\omega=\frac{2\pi N}{60}$ before substituting.
7. **Using $\omega^2 r$ as the acceleration vertically.** $\omega^2r$ is horizontal; a conical pendulum has no vertical acceleration.
8. **Quoting the period with the wrong $L$.** For the simple pendulum approximation $\tau\approx2\pi\sqrt{L/g}$ holds only for small $\theta$; the exact result is $\tau=2\pi\sqrt{L\cos\theta/g}$.

## Self-check quiz

1. State the radius and the depth of the circle of a conical pendulum of string length $0.8\,\text{m}$ at $25^\circ$ to the vertical.
2. A conical pendulum has string length $1\,\text{m}$ and the string makes $60^\circ$ with the vertical. Find the tension as a multiple of $mg$ and the angular speed (take $g=9.8\,\text{m s}^{-2}$).
3. Show that the period of a conical pendulum is $2\pi\sqrt{L\cos\theta/g}$.
4. A conical pendulum of length $0.5\,\text{m}$ has a period of $1.2\,\text{s}$. Find the depth of the circle, the angle with the vertical and the radius.
5. A particle on a string of length $2\,\text{m}$ moves as a conical pendulum with angular speed $4\,\text{rad s}^{-1}$. Find the depth of the circle, the angle $\theta$ and the speed of the particle.
6. A particle of mass $m$ is held by two light strings attached to points $A$ and $B$ on a vertical line. Explain why only one of the strings can be slack and why the lower string cannot be the only taut string.
7. A fairground chair ride has a chain of length $4\,\text{m}$ and turns at $18$ rpm. Find the depth of the circle, the angle the chain makes with the downward vertical and the speed of the rider.
8. Explain the effect on the angle and the tension if the mass of the bob of a conical pendulum is doubled while the angular speed is kept the same.

```youtube
id: Io1L0DCT19Y
title: Circular Motion : Conical Pendulum (example) : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $r=0.8\sin25^\circ=0.338\,\text{m}$; $h=0.8\cos25^\circ=0.725\,\text{m}$.
2. $T=\dfrac{mg}{\cos60^\circ}=2mg$. Then $T\cos60^\circ=mg$ checks ✓. Depth $h=L\cos60^\circ=0.5\,\text{m}$; $\omega=\sqrt{g/h}=\sqrt{19.6}=4.43\,\text{rad s}^{-1}$.
3. $\omega=\sqrt{g/h}$ with $h=L\cos\theta$, and the period is $\tau=2\pi/\omega=2\pi\sqrt{h/g}=2\pi\sqrt{L\cos\theta/g}$. (M1 for $\omega=\sqrt{g/h}$, M1 for substituting $h$, A1)
4. $\omega=2\pi/1.2=5.236\,\text{rad s}^{-1}$; $h=g/\omega^2=9.8/27.42=0.357\,\text{m}$; $\cos\theta=h/L=0.357/0.5=0.715$, so $\theta=44.4^\circ$; $r=0.5\sin44.4^\circ=0.350\,\text{m}$.
5. $h=g/\omega^2=9.8/16=0.6125\,\text{m}$; $\cos\theta=h/L=0.6125/2=0.306$, so $\theta=72.2^\circ$; $r=2\sin72.2^\circ=1.90\,\text{m}$; $v=r\omega=1.90\times4=7.62\,\text{m s}^{-1}$.
6. Both strings pull towards their fixing points; the upper string pulls up and can balance the weight, but the lower string pulls **down**, so it can never balance the weight alone. It can only add to the downward pull, which the upper string and the centripetal requirement may absorb; hence when $\omega$ is too large the lower string goes slack ($T_2=0$) while the upper string stays taut.
7. $\omega=2\pi\times18/60=1.885\,\text{rad s}^{-1}$; $h=g/\omega^2=9.8/3.553=2.76\,\text{m}$; $\cos\theta=h/L=2.758/4=0.690$, so $\theta=46.4^\circ$; $r=4\sin46.4^\circ=2.90\,\text{m}$; $v=r\omega=2.897\times1.885=5.46\,\text{m s}^{-1}$.
8. With $\omega$ fixed, $\omega^2=g/h$ fixes $h$ and hence $\theta$ has the same value: the angle is unchanged (the mass cancels from $T\sin\theta=mr\omega^2$ and $T\cos\theta=mg$). The tension doubles, because $T=mg/\cos\theta$ is proportional to $m$.
