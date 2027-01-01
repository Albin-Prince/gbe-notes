**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, I11.

## What you need to know

**Analogy:** pushing a shopping trolley and then letting it roll on a rough floor. The faster it rolls, the stronger the friction force slowing it; so a free oscillation on a spring in a fluid loses energy faster when it is moving fastest.

### 1. Resistance proportional to velocity

A body moving through a liquid or through air slowly enough feels a resistance force against its motion whose size is proportional to its speed:

$$R=cv=c\dot x,$$

where $v=\dot x$ is the speed (m s$^{-1}$), $c$ is the **damping constant** or resistance constant in N s m$^{-1}$ (= kg s$^{-1}$), and the force points opposite to the velocity. The negative sign is put in when the force is written as $-c\dot x$ in the positive $x$-direction.

Examples: a mass on a spring in a jar of oil; a pendulum with a light air drag; a car body on its suspension moving slowly through its damper.

### 2. Formulating the equation of motion

1. Take $x$ as the displacement (m) from the equilibrium position, with a chosen positive direction.
2. Write the restoring force, e.g. $-kx$ for a spring of stiffness $k$ (N m$^{-1}$). For a vertical spring, measure $x$ from equilibrium so the weight cancels (see I10).
3. Write the resistance $-c\dot x$, opposite to the velocity.
4. Apply Newton's second law $m\ddot x=(\text{resultant force})$:
   $$m\ddot x=-kx-c\dot x.$$
5. Divide by $m$ and collect terms:
   $$\ddot x+\frac{c}{m}\dot x+\frac{k}{m}x=0.$$
6. Define $b=\dfrac{c}{m}$ (s$^{-1}$) and $\omega=\sqrt{\dfrac{k}{m}}$ (rad s$^{-1}$). Then
   $$\ddot x+b\dot x+\omega^2x=0,$$
   the damped oscillator equation of I8. The restoring part has angular frequency $\omega$ (the natural frequency, what you would get with $c=0$).

### 3. The damping constant and the critical value

Try $x=e^{\lambda t}$: the **auxiliary equation** is

$$\lambda^2+b\lambda+\omega^2=0 \quad\Longleftrightarrow\quad m\lambda^2+c\lambda+k=0,$$

with discriminant $\Delta=b^2-4\omega^2=\dfrac{c^2-4km}{m^2}$. The size of $c$ compared with $2\sqrt{km}$ decides everything:

| Condition on $c$ | Name | Auxiliary equation roots | Solution form |
| --- | --- | --- | --- |
| $c>2\sqrt{km}$ | Heavy damping | Two distinct real negative | $x=Ae^{\lambda_1t}+Be^{\lambda_2t}$ |
| $c=2\sqrt{km}$ | Critical damping | One repeated real negative, $-c/(2m)$ | $x=(A+Bt)e^{-\frac{c}{2m}t}$ |
| $c<2\sqrt{km}$ | Light damping | $-c/(2m)\pm i\mu$ | $x=e^{-\frac{c}{2m}t}(A\cos\mu t+B\sin\mu t)$ |

The **critical value** of the resistance constant is

$$c=2\sqrt{km}=2m\omega.$$

So damping is judged by comparing $c$ with $2\sqrt{km}$, not by the size of $c$ alone. For light damping the **damped angular frequency** is

$$\mu=\frac{1}{2m}\sqrt{4km-c^2}=\frac12\sqrt{4\omega^2-b^2},$$

which is smaller than $\omega$: damping lengthens the period.

### 4. Light damping: decay of the amplitude

For $c<2\sqrt{km}$ write

$$x=e^{-\frac{c}{2m}t}\left(A\cos\mu t+B\sin\mu t\right)=Re^{-\frac{c}{2m}t}\cos(\mu t-\alpha),$$

where $R=\sqrt{A^2+B^2}$ is the initial amplitude and $\tan\alpha=B/A$. The factor $e^{-\frac{c}{2m}t}$ is the **decay envelope**: the amplitude falls to the same fraction every fixed time.

- **Time constant** $\tau=\dfrac{2m}{c}$ s: the envelope falls by a factor $e^{-1}\approx0.368$ in time $\tau$.
- **Halving time:** $e^{-\frac{c}{2m}t}=\dfrac12$ gives $t=\tau\ln2=\dfrac{2m\ln2}{c}$.
- The damped period is $\dfrac{2\pi}{\mu}$ (longer than the undamped $\dfrac{2\pi}{\omega}$).

### 5. Related case: resistance proportional to velocity with no spring

A body falling vertically under gravity with air resistance $kv$ (down positive) has a **first-order** model:

$$m\frac{dv}{dt}=mg-kv \quad\Rightarrow\quad \frac{dv}{dt}=g-\frac{k}{m}v.$$

Solve by separating variables: $v=\dfrac{mg}{k}\left(1-e^{-\frac{kt}{m}}\right)$, so as $t\to\infty$ the **terminal speed** is $v_T=\dfrac{mg}{k}$. There is no restoring force, so there is no oscillation: resistance proportional to velocity alone does not make SHM; it survives only while gravity keeps pulling. This model is Newton's second law with a variable force (gravity constant, resistance depending on speed).

### 6. Method for a damping problem

1. Draw the body, mark the equilibrium position and the positive direction.
2. Write the forces: restoring force (with sign) and resistance $-c\dot x$ (with sign).
3. Apply $F=ma$, divide by $m$, and write the equation as $\ddot x+b\dot x+\omega^2x=0$; state $b=c/m$ and $\omega=\sqrt{k/m}$.
4. Compare $b$ with $2\omega$, or $c$ with $2\sqrt{km}$, and name the damping.
5. Write the solution form for that case, use $x(0)$ and $\dot x(0)$, and state the behaviour as $t\to\infty$ with units.
6. For light damping, give the damped period $2\pi/\mu$ and the envelope details when asked.

### 7. Modelling assumptions and limitations

- The resistance is proportional to speed (only reasonable at low speeds; at high speed air drag is closer to $kv^2$).
- $c$ is constant: it ignores the shape of the body, changes in the fluid and the direction of motion.
- The restoring force is linear (Hooke's law); the spring is light and the motion is one-dimensional.
- The body is treated as a particle; in a real damper the resistance may depend on position or speed squared.

## Key terms

| Term | Meaning |
| --- | --- |
| Damping constant $c$ | Constant in the resistance $R=cv$, in N s m$^{-1}$ |
| Resistance / damping force | Force $c v$ opposing the velocity |
| Coefficient $b$ | $b=c/m$, in s$^{-1}$, in $\ddot x+b\dot x+\omega^2x=0$ |
| Natural angular frequency $\omega$ | $\sqrt{k/m}$, in rad s$^{-1}$ (the value without damping) |
| Auxiliary equation | $m\lambda^2+c\lambda+k=0$, or $\lambda^2+b\lambda+\omega^2=0$ |
| Critical damping | $c=2\sqrt{km}=2m\omega$: fastest return without oscillation |
| Heavy damping | $c>2\sqrt{km}$: no oscillation, slow return |
| Light damping | $c<2\sqrt{km}$: decaying oscillations |
| Damped angular frequency $\mu$ | $\frac{1}{2m}\sqrt{4km-c^2}$, in rad s$^{-1}$ |
| Damped period | $2\pi/\mu$ seconds |
| Decay envelope | $e^{-\frac{c}{2m}t}$, the factor reducing the amplitude |
| Time constant $\tau$ | $2m/c$ seconds; envelope falls by $e^{-1}$ in time $\tau$ |
| Terminal speed | $mg/k$ for a falling body with resistance $kv$ |

## Worked examples

### Example 1: light damping with initial displacement (5 marks)

A particle of mass $2$ kg on a spring of stiffness $8$ N m$^{-1}$ moves in a fluid that exerts a resistance of $4v$ N, where $v$ is its speed. It is released from rest $1$ m from equilibrium. Formulate and solve the equation of motion, and state the damped period and the time constant.

1. Forces: $-8x-4\dot x$. Newton's second law: $2\ddot x=-8x-4\dot x$, so $\ddot x+2\dot x+4x=0$. (M1, A1)
2. $b=2$ s$^{-1}$, $\omega=2$ rad s$^{-1}$, so $2\omega=4$ and $b<2\omega$: **light damping**. (M1)
3. $\lambda^2+2\lambda+4=0$ gives $\lambda=\dfrac{-2\pm\sqrt{4-16}}{2}=-1\pm i\sqrt3$, so $\mu=\sqrt3$ rad s$^{-1}$ and $x=e^{-t}(A\cos\sqrt3 t+B\sin\sqrt3 t)$. (M1)
4. $x(0)=A=1$. Differentiate: $\dot x=e^{-t}\big((-A+\sqrt3 B)\cos\sqrt3 t+(-\sqrt3 A-B)\sin\sqrt3 t\big)$, so $\dot x(0)=-1+\sqrt3 B=0$ and $B=\dfrac{1}{\sqrt3}\approx0.577$.
   Hence $x=e^{-t}\left(\cos\sqrt3 t+\dfrac{1}{\sqrt3}\sin\sqrt3 t\right)$ m. (A1)
5. Damped period $\dfrac{2\pi}{\sqrt3}\approx3.63$ s; time constant $\tau=\dfrac{2m}{c}=\dfrac{4}{4}=1$ s. (The initial amplitude is $\sqrt{1+\frac13}=\frac{2}{\sqrt3}\approx1.15$ m.)

### Example 2: critical value and a lighter damper (4 marks)

A particle of mass $0.5$ kg is on a spring of stiffness $18$ N m$^{-1}$ and is damped by a resistance $cv$. Find the value of $c$ for critical damping, and find the damped period when $c=3$ N s m$^{-1}$.

1. $k=18$, $m=0.5$, so $\omega^2=\dfrac{18}{0.5}=36$ and $\omega=6$ rad s$^{-1}$. (M1)
2. Critical damping: $c=2\sqrt{km}=2\sqrt{18\times0.5}=2\sqrt9=6$ N s m$^{-1}$. (A1)
3. With $c=3$: $b=\dfrac{c}{m}=6$ s$^{-1}$ and $2\omega=12$, so $b<2\omega$: light damping. (M1)
4. $\mu=\frac12\sqrt{4\omega^2-b^2}=\frac12\sqrt{144-36}=\frac12\sqrt{108}=3\sqrt3\approx5.20$ rad s$^{-1}$, so the damped period is $\dfrac{2\pi}{3\sqrt3}\approx1.21$ s. (A1)

### Example 3: vertical spring in a fluid (5 marks)

A particle of mass $0.2$ kg hangs in equilibrium on a vertical spring of stiffness $5$ N m$^{-1}$ inside a fluid that exerts a resistance of $0.8v$ N. It is pulled $0.1$ m below its equilibrium position and released from rest. Formulate the equation of motion, find the damped period and the time constant, and write the solution.

1. Taking $x$ downwards from equilibrium, the weight cancels with the equilibrium tension (I10). Forces: $-5x-0.8\dot x$ and $0.2\ddot x=-5x-0.8\dot x$, so $\ddot x+4\dot x+25x=0$. (M1, A1)
2. $b=4$ s$^{-1}$, $\omega=5$ rad s$^{-1}$, $2\omega=10>b$: light damping. (M1)
3. $\lambda^2+4\lambda+25=0$ gives $\lambda=-2\pm\sqrt{4-25}=-2\pm i\sqrt{21}$, so $\mu=\sqrt{21}\approx4.58$ rad s$^{-1}$ and the damped period is $\dfrac{2\pi}{\sqrt{21}}\approx1.37$ s. (A1)
4. $x=e^{-2t}(A\cos\sqrt{21}t+B\sin\sqrt{21}t)$. $x(0)=A=0.1$; $\dot x(0)=-2A+\sqrt{21}B=0$ gives $B=\dfrac{0.2}{\sqrt{21}}\approx0.0436$. So
   $$x=e^{-2t}\left(0.1\cos\sqrt{21}t+0.0436\sin\sqrt{21}t\right)\text{ m}.$$ (A1)
5. The time constant is $\tau=\dfrac{2m}{c}=\dfrac{0.4}{0.8}=0.5$ s; the amplitude envelope is $0.109e^{-2t}$ m and tends to $0$.

### Example 4: choosing a damper for a car (3 marks)

The body of a car of mass $250$ kg is modelled as sitting on a spring of stiffness $15000$ N m$^{-1}$ with a damper that gives a resistance $cv$. Find the value of $c$ for critical damping. Explain one reason why a designer might choose a value a little below this.

1. $\omega^2=\dfrac{15000}{250}=60$, so $\omega=\sqrt{60}\approx7.75$ rad s$^{-1}$. (M1)
2. Critical damping: $c=2m\omega=2\times250\times7.746\approx3.87\times10^3$ N s m$^{-1}$ (or kg s$^{-1}$). (A1)
3. A slightly smaller $c$ gives light damping: the body returns towards equilibrium faster at first, with a small overshoot, which helps the car settle after a bump and keeps some spring compliance; a larger $c$ would be heavy damping and would be slow to return. (E1)

## Exam technique and mark-scheme wording

- **"Write down a differential equation for the motion"**: the method mark is for using Newton's second law with both forces (restoring and resistance) in consistent signs, the accuracy mark for the simplified equation $\ddot x+\dfrac{c}{m}\dot x+\dfrac{k}{m}x=0$.
- **"State the type of damping"**: do the comparison and say it. "Here $b=4$ and $2\omega=10$, so $b<2\omega$: the damping is light." Naming without the comparison can lose the reason mark.
- **"Find the value of $c$ for critical damping"**: quote $c=2\sqrt{km}$ (learn it; it follows from $\Delta=0$) and substitute. State units N s m$^{-1}$.
- **Light-damping solution form**: $e^{-\frac{c}{2m}t}(A\cos\mu t+B\sin\mu t)$ with $\mu=\frac{1}{2m}\sqrt{4km-c^2}$. A wrong $\mu$ (for example using $\omega$) loses the accuracy mark.
- **Initial conditions**: differentiate the product carefully; the mark scheme looks for $\dot x(0)=-\dfrac{c}{2m}A+\mu B$.
- **"Find the time constant" or "the time for the amplitude to halve"**: use $\tau=\dfrac{2m}{c}$ and $t=\tau\ln2$; these follow from the envelope $e^{-\frac{c}{2m}t}$.
- **Vertical springs**: say that $x$ is measured from the equilibrium position and that the weight and equilibrium tension cancel.
- **AO3 modelling wording**: give both the reason and its effect, e.g. "resistance is taken proportional to speed, which overestimates the drag at high speed, so the real amplitude would fall more slowly than the model predicts".

## Common examiner mistakes

1. Writing the resistance with the same sign as the velocity: damping opposes motion, so the term is $-c\dot x$ on the force side and $+\dfrac{c}{m}\dot x$ after rearranging.
2. Comparing $c$ with $0$ (or $c$ with $k$) instead of with $2\sqrt{km}$ to judge heavy, critical or light.
3. Using $\omega$ in the damped period instead of $\mu=\frac{1}{2m}\sqrt{4km-c^2}$.
4. Forgetting to divide $c$ by $m$: the equation is $\ddot x+\dfrac{c}{m}\dot x+\dfrac{k}{m}x=0$, so $b=c/m$ has units s$^{-1}$.
5. Omitting the exponential envelope $e^{-\frac{c}{2m}t}$ and claiming constant amplitude.
6. Using displacement from the natural length for a vertical damped spring and then mis-handling the weight.
7. Confusing critical damping with "no damping": critical damping has $c=2\sqrt{km}>0$.
8. Treating a falling body with resistance proportional to speed as an oscillator: without a restoring force the motion is not SHM; it simply approaches the terminal speed.

## Self-check quiz

1. A particle of mass $0.4$ kg moves on a spring of stiffness $10$ N m$^{-1}$ with resistance $1.6v$ N. Write the equation of motion in the form $\ddot x+b\dot x+\omega^2x=0$ and state $b$ and $\omega$.
2. Classify the damping in Question 1 and find the damped angular frequency $\mu$.
3. For Question 1, find the damped period and the time constant $\tau=2m/c$.
4. Find the resistance constant $c$ for critical damping of a mass $2$ kg on a spring of stiffness $50$ N m$^{-1}$.
5. A particle of mass $1$ kg on a spring of stiffness $3$ N m$^{-1}$ has resistance $cv$ with $c=4$ N s m$^{-1}$. Classify the damping.
6. A mass of $0.5$ kg on a spring of stiffness $8$ N m$^{-1}$ has resistance $cv$ with $c=4$ N s m$^{-1}$. Classify the damping.
7. A body of mass $60$ kg falls from rest with resistance $12v$ N. Taking $g=9.8$ m s$^{-2}$, find the terminal speed.
8. A lightly damped oscillator has $m=4$ kg and $c=2$ N s m$^{-1}$. Find the time for its amplitude envelope to halve.

```youtube
id: mSNDzGZi-do
title: AQA A-Level Further Maths I11-01 Damping Force: Introduction
channel: TLMaths
```

## Self-check answers

1. $0.4\ddot x=-10x-1.6\dot x$, so $\ddot x+4\dot x+25x=0$: $b=\dfrac{1.6}{0.4}=4$ s$^{-1}$, $\omega=\sqrt{\dfrac{10}{0.4}}=5$ rad s$^{-1}$. (M1, A1)
2. $2\omega=10>b=4$, so the damping is light. $\mu=\frac12\sqrt{4(25)-16}=\frac12\sqrt{84}=\sqrt{21}\approx4.58$ rad s$^{-1}$. (M1, A1)
3. Damped period $T=\dfrac{2\pi}{\sqrt{21}}\approx1.37$ s; time constant $\tau=\dfrac{2\times0.4}{1.6}=0.5$ s. (A1, A1)
4. $c=2\sqrt{km}=2\sqrt{50\times2}=2\sqrt{100}=20$ N s m$^{-1}$. (M1, A1)
5. $\omega^2=\dfrac31=3$, $2\omega=2\sqrt3\approx3.46$; $b=\dfrac41=4>3.46$, so heavy damping. (M1, A1)
6. $\omega^2=\dfrac{8}{0.5}=16$, $\omega=4$ rad s$^{-1}$; $2\sqrt{km}=2\sqrt{8\times0.5}=4=c$, so critical damping. (M1, A1)
7. At terminal speed the forces balance: $mg=kv_T$, so $v_T=\dfrac{mg}{k}=\dfrac{60\times9.8}{12}=49$ m s$^{-1}$. (M1, A1)
8. $\tau=\dfrac{2m}{c}=\dfrac{8}{2}=4$ s; halving time $=\tau\ln2=4\ln2\approx2.77$ s. (M1, A1)
