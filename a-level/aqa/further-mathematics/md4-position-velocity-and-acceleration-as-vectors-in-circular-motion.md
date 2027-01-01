**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MD4.

## What you need to know

You can describe circular motion with position vectors and calculus. Start with the position vector of a particle on a circle, differentiate to get the velocity, and differentiate again to get the acceleration. The vector method proves the results of MD3 ($v=r\omega$ and $a=r\omega^2$ towards the centre) and extends them to motion where the speed is not constant. It links to MD1 (constant-speed circular motion), MD6 (motion in a vertical circle) and kinematics with variable acceleration.

**Analogy:** a stone on the end of a string seen from above. Write down where the stone is as a vector, $\mathbf{r}$. Its rate of change is the velocity, always along the tangent. The rate of change of the velocity is the acceleration, always pointing back along the string towards your hand.

### 1. Position vector on a circle

Put the origin $O$ at the centre of the circle, with unit vectors $\mathbf{i}$ along the positive $x$-axis and $\mathbf{j}$ along the positive $y$-axis. For a particle of radius $r$ at angle $\theta$ measured anticlockwise from the $x$-axis:
$$\mathbf{r}=r\cos\theta\,\mathbf{i}+r\sin\theta\,\mathbf{j}.$$
If the angular speed is constant, $\theta=\omega t$ (taking $\theta=0$ at $t=0$), so
$$\mathbf{r}=r\cos(\omega t)\,\mathbf{i}+r\sin(\omega t)\,\mathbf{j}.$$

### 2. Velocity by differentiation

Differentiating each component with respect to $t$, using $\dfrac{d}{dt}\cos(\omega t)=-\omega\sin(\omega t)$ and $\dfrac{d}{dt}\sin(\omega t)=\omega\cos(\omega t)$:
$$\mathbf{v}=\frac{d\mathbf{r}}{dt}=-r\omega\sin(\omega t)\,\mathbf{i}+r\omega\cos(\omega t)\,\mathbf{j}.$$
So:
- Magnitude: $\lvert\mathbf{v}\rvert=\sqrt{(r\omega\sin)^2+(r\omega\cos)^2}=r\omega\sqrt{\sin^2+\cos^2}=r\omega=v$. This is $v=r\omega$.
- Direction: the velocity vector is perpendicular to $\mathbf{r}$. Check the dot product:
$$\mathbf{r}\cdot\mathbf{v}=r\cos(\omega t)(-r\omega\sin(\omega t))+r\sin(\omega t)(r\omega\cos(\omega t))=0.$$
So the velocity is along the **tangent** to the circle, in the direction of increasing $\theta$ (anticlockwise). The speed $v$ is constant, but the velocity vector turns with the particle.

### 3. Acceleration by a second differentiation

Differentiate the velocity:
$$\mathbf{a}=\frac{d\mathbf{v}}{dt}=-r\omega^2\cos(\omega t)\,\mathbf{i}-r\omega^2\sin(\omega t)\,\mathbf{j}=-\omega^2\left(r\cos(\omega t)\,\mathbf{i}+r\sin(\omega t)\,\mathbf{j}\right).$$
Hence
$$\mathbf{a}=-\omega^2\mathbf{r}.$$
So:
- Magnitude: $\lvert\mathbf{a}\rvert=\omega^2\lvert\mathbf{r}\rvert=r\omega^2=\dfrac{v^2}{r}$.
- Direction: $-\mathbf{r}$ is opposite to the position vector, so the acceleration points **towards the origin (the centre)**. It is perpendicular to the velocity.

This vector result $\mathbf{a}=-\omega^2\mathbf{r}$ is the compact statement of centripetal acceleration: for constant-speed circular motion, the acceleration is always towards the centre with magnitude $\omega^2r$.

### 4. Non-constant speed: radial and tangential components

If the angle is a general function $\theta(t)$, then with $\dot\theta=\dfrac{d\theta}{dt}$:
$$\mathbf{v}=r\dot\theta\left(-\sin\theta\,\mathbf{i}+\cos\theta\,\mathbf{j}\right),\qquad \text{speed }v=r\dot\theta,$$
$$\mathbf{a}=r\ddot\theta\left(-\sin\theta\,\mathbf{i}+\cos\theta\,\mathbf{j}\right)-r\dot\theta^2\left(\cos\theta\,\mathbf{i}+\sin\theta\,\mathbf{j}\right).$$
Read this in components along the tangent and the radius:
- **Tangential acceleration** $a_t=r\ddot\theta=\dfrac{dv}{dt}$: it changes the speed.
- **Radial (centripetal) acceleration** $a_r=r\dot\theta^2=\dfrac{v^2}{r}$: it changes the direction, directed towards the centre.

The magnitude of the total acceleration is
$$\lvert\mathbf{a}\rvert=\sqrt{a_r^2+a_t^2}=\sqrt{\left(\frac{v^2}{r}\right)^2+\left(\frac{dv}{dt}\right)^2}.$$
The resultant force has the same two components (multiply by $m$): $F_r=\dfrac{mv^2}{r}$ towards the centre and $F_t=m\dfrac{dv}{dt}$ along the tangent. For motion in a vertical circle the resultant force is not towards the centre, because gravity gives a tangential component.

### 5. Method for vector questions

1. Write $\mathbf{r}$ in component form with $\theta=\omega t$ (or the given $\theta(t)$).
2. Differentiate to get $\mathbf{v}=\dfrac{d\mathbf{r}}{dt}$; substitute the given value of $t$ if needed.
3. Differentiate again to get $\mathbf{a}=\dfrac{d^2\mathbf{r}}{dt^2}$.
4. If asked for speed, take the magnitude $\lvert\mathbf{v}\rvert$; for direction, use $\tan\alpha=\dfrac{v_y}{v_x}$ with the quadrant from the signs.
5. Check: for constant angular speed, $\mathbf{r}\cdot\mathbf{v}=0$, $\lvert\mathbf{a}\rvert=r\omega^2$, and $\mathbf{a}$ is parallel to $-\mathbf{r}$ (opposite direction).
6. For variable speed, split $\mathbf{a}$ into components along the radius (centripetal, $v^2/r$ towards the centre) and along the tangent ($dv/dt$).

### 6. Assumptions and limits

- The circle is fixed, the centre is at the origin, and $\theta$ is measured in radians.
- Constant angular speed means no tangential acceleration; the speed is constant only in this case.
- The particle model ignores the size of the body; a real body may also rotate about its own centre.
- In real situations the speed is not strictly constant (for example a car cornering slowly changes speed), so the tangential term is needed.

## Key terms

| Term | Meaning |
| --- | --- |
| Position vector $\mathbf{r}$ | Vector from the centre of the circle to the particle |
| Unit vectors $\mathbf{i},\mathbf{j}$ | Vectors of length 1 along the positive $x$- and $y$-axes |
| Velocity $\mathbf{v}=\dfrac{d\mathbf{r}}{dt}$ | Rate of change of the position vector; tangent to the circle |
| Speed | Magnitude $\lvert\mathbf{v}\rvert$ of the velocity |
| Acceleration $\mathbf{a}=\dfrac{d\mathbf{v}}{dt}$ | Rate of change of the velocity vector |
| Angular speed $\omega=\dot\theta$ | Rate of change of the angle $\theta$, in rad s$^{-1}$ |
| Angular acceleration $\ddot\theta$ | Rate of change of angular speed, in rad s$^{-2}$ |
| Centripetal acceleration | Radial component, magnitude $v^2/r=r\dot\theta^2$, towards the centre |
| Tangential acceleration | Component along the tangent, $r\ddot\theta=dv/dt$, changing the speed |
| $\mathbf{a}=-\omega^2\mathbf{r}$ | Result for constant-speed circular motion: acceleration opposite to the position vector |
| Orthogonal vectors | Vectors whose dot product is zero; $\mathbf{r}\cdot\mathbf{v}=0$ means $\mathbf{v}$ is perpendicular to $\mathbf{r}$ |
| Component form | Writing a vector as $x\mathbf{i}+y\mathbf{j}$ |
| Radians | The angle unit needed for all calculus formulas here |
| Total acceleration | $\lvert\mathbf{a}\rvert=\sqrt{a_r^2+a_t^2}$ for motion in a circle with changing speed |

## Worked examples

### Example 1: position, velocity and acceleration from a vector (9 marks)

A particle moves so that its position vector at time $t$ seconds is
$$\mathbf{r}=3\cos(2t)\,\mathbf{i}+3\sin(2t)\,\mathbf{j}\ \text{metres}.$$
Find its position, velocity and acceleration at $t=\dfrac{\pi}{6}$. Show that the acceleration is directed towards the origin.

1. At $t=\dfrac{\pi}{6}$, $2t=\dfrac{\pi}{3}$: $\cos\dfrac{\pi}{3}=\dfrac12$, $\sin\dfrac{\pi}{3}=\dfrac{\sqrt3}{2}$, so $\mathbf{r}=\dfrac32\mathbf{i}+\dfrac{3\sqrt3}{2}\mathbf{j}$ m (that is $(1.5,2.60)$ m). (M1, A1)
2. $\mathbf{v}=\dfrac{d\mathbf{r}}{dt}=-6\sin(2t)\,\mathbf{i}+6\cos(2t)\,\mathbf{j}$. (M1)
3. At $t=\dfrac{\pi}{6}$: $\mathbf{v}=-6\times\dfrac{\sqrt3}{2}\mathbf{i}+6\times\dfrac12\mathbf{j}=-3\sqrt3\,\mathbf{i}+3\mathbf{j}=(-5.20\,\mathbf{i}+3\,\mathbf{j})\ \text{m s}^{-1}$. Speed $=\sqrt{27+9}=6\,\text{m s}^{-1}$. (A1, A1)
4. $\mathbf{a}=\dfrac{d\mathbf{v}}{dt}=-12\cos(2t)\,\mathbf{i}-12\sin(2t)\,\mathbf{j}$. At $t=\dfrac{\pi}{6}$: $\mathbf{a}=-6\,\mathbf{i}-6\sqrt3\,\mathbf{j}=(-6,-10.4)\ \text{m s}^{-2}$. (M1, A1)
5. $\lvert\mathbf{a}\rvert=\sqrt{36+108}=12\,\text{m s}^{-2}=r\omega^2=3\times2^2$. (A1)
6. $\mathbf{a}=-6\mathbf{i}-6\sqrt3\mathbf{j}=-4\left(\dfrac32\mathbf{i}+\dfrac{3\sqrt3}{2}\mathbf{j}\right)=-\omega^2\mathbf{r}$ with $\omega=2$. So $\mathbf{a}$ is opposite in direction to $\mathbf{r}$, that is towards the origin. (B1)

### Example 2: speed and period from a vector (4 marks)

A particle moves so that $\mathbf{r}=5\cos(4t)\,\mathbf{i}+5\sin(4t)\,\mathbf{j}$, with $t$ in seconds and length in metres. State the radius and angular speed, and find the speed, the acceleration magnitude and the period.

1. Comparing with $r\cos(\omega t)\,\mathbf{i}+r\sin(\omega t)\,\mathbf{j}$: radius $r=5\,\text{m}$, $\omega=4\,\text{rad s}^{-1}$. (B1)
2. Speed $v=r\omega=20\,\text{m s}^{-1}$; acceleration $r\omega^2=5\times16=80\,\text{m s}^{-2}$, directed towards the origin. (M1, A1)
3. Period $T=\dfrac{2\pi}{\omega}=\dfrac{2\pi}{4}=\dfrac{\pi}{2}=1.57\,\text{s}$ (3 s.f.). (B1)

### Example 3: motion in a circle with changing speed (5 marks)

At a moment when a particle moves on a circle of radius $2\,\text{m}$, its speed is $4\,\text{m s}^{-1}$ and its speed is increasing at $3\,\text{m s}^{-2}$. Find the radial component, the tangential component and the magnitude of the acceleration.

1. Radial (centripetal) component: $a_r=\dfrac{v^2}{r}=\dfrac{16}{2}=8\,\text{m s}^{-2}$, directed towards the centre. (M1, A1)
2. Tangential component: $a_t=\dfrac{dv}{dt}=3\,\text{m s}^{-2}$, along the tangent in the direction of motion. (B1)
3. The two components are perpendicular, so $\lvert\mathbf{a}\rvert=\sqrt{8^2+3^2}=\sqrt{73}=8.54\,\text{m s}^{-2}$ (3 s.f.). (M1, A1)

### Example 4: when is the velocity parallel to $\mathbf{i}$? (5 marks)

A particle moves so that $\mathbf{r}=5\cos(3t)\,\mathbf{i}+5\sin(3t)\,\mathbf{j}$, where $t\ge0$ is in seconds. Find the first time after $t=0$ at which the velocity is parallel to $\mathbf{i}$, and find the velocity and acceleration at that instant.

1. $\mathbf{v}=\dfrac{d\mathbf{r}}{dt}=-15\sin(3t)\,\mathbf{i}+15\cos(3t)\,\mathbf{j}$. (M1)
2. Velocity parallel to $\mathbf{i}$ needs the $\mathbf{j}$ component zero: $\cos(3t)=0\Rightarrow 3t=\dfrac{\pi}{2}$ for the first positive time, so $t=\dfrac{\pi}{6}=0.524\,\text{s}$ (3 s.f.). (M1, A1)
3. Then $\sin(3t)=1$, so $\mathbf{v}=-15\,\mathbf{i}$, speed $15\,\text{m s}^{-1}=r\omega=5\times3$. (A1)
4. $\mathbf{a}=-45\cos(3t)\,\mathbf{i}-45\sin(3t)\,\mathbf{j}=-45\,\mathbf{j}$ m s$^{-2}$. At this instant $\mathbf{r}=5\mathbf{j}$ (at the top of the circle) and $\mathbf{a}=-45\mathbf{j}=-\omega^2\mathbf{r}$, towards the centre, as expected. (A1)

## Exam technique and mark-scheme wording

- **Show the differentiation.** Write "$\mathbf{v}=\dfrac{d\mathbf{r}}{dt}$" and differentiate component by component; a line of a correct velocity scores M1 even if a later substitution fails.
- **Use radians.** In $\dfrac{d}{dt}\cos(\omega t)=-\omega\sin(\omega t)$ the angle $\omega t$ is in radians; if a question gives $t$ in seconds with $\omega$ in rad s$^{-1}$, this is automatic. A question using degrees is not used in this calculus context.
- **Answer "directed towards the centre"** or "opposite to $\mathbf{r}$", not just "negative". If asked to show it is towards the origin, use $\mathbf{a}=-\omega^2\mathbf{r}$.
- **Speed is the magnitude.** When asked for "speed", take $\lvert\mathbf{v}\rvert=\sqrt{v_x^2+v_y^2}$, not a component. If asked for "velocity", give the vector, or magnitude and direction.
- **Show the check** $\mathbf{r}\cdot\mathbf{v}=0$ if the question asks to show the velocity is perpendicular to the position vector; expand the dot product explicitly.
- **Non-constant speed.** Write "acceleration has two components: $\dfrac{v^2}{r}$ towards the centre and $\dfrac{dv}{dt}$ along the tangent" and combine them with Pythagoras.
- **AO2/AO3 wording.** State the link: "differentiating the position vector gives the velocity; the second derivative is $-\omega^2\mathbf{r}$, so the acceleration is towards the centre with magnitude $\omega^2r$". 
- **Allow**: equivalent unit-vector notation ($\mathbf{i},\mathbf{j}$ or column vectors); **do not accept** a vector written with the wrong sign when the question asks for the acceleration at a specified instant, because the direction marks depend on it.
- **Accuracy.** Keep exact values such as $3\sqrt3$ in the working and give a decimal to 3 s.f. at the end when required.

## Common examiner mistakes

1. **Confusing speed and velocity.** Speed $=r\omega$ is constant; velocity is a vector that changes direction, so the velocity is not constant.
2. **Forgetting the chain-rule factor $\omega$ when differentiating.** $\dfrac{d}{dt}\cos(\omega t)=-\omega\sin(\omega t)$, not $-\sin(\omega t)$.
3. **Differentiating with degrees.** All formulas here need $\theta$ in radians; with degrees the $\omega$ factor is wrong by $\pi/180$.
4. **Writing $\mathbf{a}$ parallel to $\mathbf{v}$.** For constant speed the acceleration is perpendicular to the velocity (towards the centre), not along it.
5. **Taking the wrong sign for the acceleration.** $\mathbf{a}=-\omega^2\mathbf{r}$ has an explicit minus sign, pointing from the particle back to the centre. Writing $+\omega^2\mathbf{r}$ points away from the centre.
6. **Missing the tangential term when the speed is not constant.** Total acceleration is not just $v^2/r$; include $dv/dt$ along the tangent and combine by Pythagoras.
7. **Computing magnitude with one component missing.** For $\mathbf{v}=v_x\mathbf{i}+v_y\mathbf{j}$, speed is $\sqrt{v_x^2+v_y^2}$; a single component is not the speed.
8. **Dropping units.** Position in m, velocity in m s$^{-1}$, acceleration in m s$^{-2}$; include the unit on the final vector answer when the question gives units.

## Self-check quiz

1. A particle has $\mathbf{r}=4\cos(5t)\,\mathbf{i}+4\sin(5t)\,\mathbf{j}$ (metres, $t$ in seconds). Find its speed, period and the magnitude of its acceleration.
2. A particle has $\mathbf{r}=2\cos(\pi t)\,\mathbf{i}+2\sin(\pi t)\,\mathbf{j}$. Find its velocity at $t=\dfrac13$, its speed and the magnitude of its acceleration at that time.
3. Show that for $\mathbf{r}=R\cos(\omega t)\,\mathbf{i}+R\sin(\omega t)\,\mathbf{j}$, the position and velocity vectors satisfy $\mathbf{r}\cdot\mathbf{v}=0$.
4. A particle is at the point $(3,4)$ moving on a circle centred at the origin of radius $5\,\text{m}$ with angular speed $2\,\text{rad s}^{-1}$ anticlockwise. Find its velocity and acceleration vectors and the magnitude of the acceleration.
5. At an instant a particle moves on a circle of radius $4\,\text{m}$ with speed $10\,\text{m s}^{-1}$ and tangential acceleration $6\,\text{m s}^{-2}$. Find the radial component and the magnitude of the total acceleration.
6. A particle has $\mathbf{r}=3\cos(2t)\,\mathbf{i}+3\sin(2t)\,\mathbf{j}$. Find the first time after $t=0$ when the position vector is parallel to $\mathbf{j}$, and the velocity at that time.
7. A particle has $\mathbf{r}=7\cos(4t)\,\mathbf{i}+7\sin(4t)\,\mathbf{j}$. Find its period and the magnitude of its acceleration.
8. A particle moves so that its acceleration is always perpendicular to its velocity. Describe the motion and find the radius if its speed is $8\,\text{m s}^{-1}$ and the magnitude of its acceleration is $32\,\text{m s}^{-2}$.

## Self-check answers

1. $r=4$, $\omega=5$: $v=r\omega=20\,\text{m s}^{-1}$; $T=\dfrac{2\pi}{5}=1.26\,\text{s}$; $\lvert\mathbf{a}\rvert=r\omega^2=4\times25=100\,\text{m s}^{-2}$. (M1, A1 each)
2. $\mathbf{v}=-2\pi\sin(\pi t)\,\mathbf{i}+2\pi\cos(\pi t)\,\mathbf{j}$. At $t=\dfrac13$: $\mathbf{v}=-2\pi\sin\dfrac{\pi}{3}\,\mathbf{i}+2\pi\cos\dfrac{\pi}{3}\,\mathbf{j}=-\pi\sqrt3\,\mathbf{i}+\pi\,\mathbf{j}$. Speed $=\sqrt{3\pi^2+\pi^2}=2\pi=6.28\,\text{m s}^{-1}$. Acceleration magnitude $=\pi^2r=2\pi^2=19.7\,\text{m s}^{-2}$. (M1, A1, A1, A1)
3. $\mathbf{v}=-R\omega\sin(\omega t)\,\mathbf{i}+R\omega\cos(\omega t)\,\mathbf{j}$. Then $\mathbf{r}\cdot\mathbf{v}=R\cos(\omega t)(-R\omega\sin(\omega t))+R\sin(\omega t)(R\omega\cos(\omega t))=-R^2\omega\sin\cos+R^2\omega\sin\cos=0$. (M1, A1, B1)
4. Radius $5$, speed $v=5\times2=10\,\text{m s}^{-1}$. At $(3,4)$ the tangent direction is perpendicular to $(3,4)$, so along $(-4,3)$ (anticlockwise) of length $5$: $\mathbf{v}=10\times\dfrac{(-4,3)}{5}=(-8\,\mathbf{i}+6\,\mathbf{j})\ \text{m s}^{-1}$. $\mathbf{a}=-\omega^2\mathbf{r}=-4(3\mathbf{i}+4\mathbf{j})=(-12\,\mathbf{i}-16\,\mathbf{j})\ \text{m s}^{-2}$, magnitude $20\,\text{m s}^{-2}$. (M1, A1, A1, A1)
5. $a_r=\dfrac{v^2}{r}=\dfrac{100}{4}=25\,\text{m s}^{-2}$; total $=\sqrt{25^2+6^2}=\sqrt{661}=25.7\,\text{m s}^{-2}$ (3 s.f.). (M1, A1, M1, A1)
6. Position parallel to $\mathbf{j}$ needs the $\mathbf{i}$ component zero: $\cos(2t)=0\Rightarrow 2t=\dfrac{\pi}{2}\Rightarrow t=\dfrac{\pi}{4}=0.785\,\text{s}$ (3 s.f.). Then $\mathbf{v}=-6\sin\dfrac{\pi}{2}\,\mathbf{i}+6\cos\dfrac{\pi}{2}\,\mathbf{j}=-6\,\mathbf{i}\,\text{m s}^{-1}$. (M1, A1, A1)
7. $\omega=4$: $T=\dfrac{2\pi}{4}=\dfrac{\pi}{2}\approx1.57\,\text{s}$; $\lvert\mathbf{a}\rvert=r\omega^2=7\times16=112\,\text{m s}^{-2}$. (A1, A1)
8. Acceleration perpendicular to velocity means the speed is constant and only the direction changes: uniform circular motion (or a circle arc). $a=\dfrac{v^2}{r}\Rightarrow r=\dfrac{v^2}{a}=\dfrac{64}{32}=2\,\text{m}$. (B1, B1, M1, A1)
