**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, I8.

## What you need to know

**Analogy:** a shop door with a spring closer. If the damper is too weak the door bounces past the frame and swings back a few times (light damping); if it is too strong the door creeps shut slowly (heavy damping); set just right it closes as quickly as it can without bouncing (critical damping).

### 1. The model: spring plus resistance

A particle of mass $m$ on a spring of stiffness $k$ (N m$^{-1}$) also feels a **damping force** that is proportional to its speed and acts against the motion. Write the damping force as $c\dot x$ in the opposite direction, where $c\ge0$ is the damping constant (N s m$^{-1}$). With $x$ the displacement (m) from equilibrium and Newton's second law:

$$m\ddot x=-kx-c\dot x \quad\Rightarrow\quad \ddot x+\frac{c}{m}\dot x+\frac{k}{m}x=0.$$

Divide through and write

$$\ddot x+b\dot x+\omega^2x=0, \qquad b=\frac{c}{m}\ \text{(s}^{-1}\text{)},\quad \omega=\sqrt{\frac{k}{m}}\ \text{(rad s}^{-1}\text{)}.$$

When $c=0$ (or $b=0$) this is the undamped SHM equation $\ddot x+\omega^2x=0$ from I7. Damping **removes** energy, so the amplitude of free motion dies away.

### 2. The auxiliary equation and the discriminant

1. Try $x=e^{\lambda t}$: the **auxiliary equation** is

$$\lambda^2+b\lambda+\omega^2=0.$$

2. Its roots are $\lambda=\dfrac{-b\pm\sqrt{\Delta}}{2}$ with discriminant $\Delta=b^2-4\omega^2$.
3. The **sign of the discriminant** decides the type of damping. Note that $b$ alone does not: compare $b$ with $2\omega$, not with zero.

### 3. The three damping regimes

**Case 1: $\Delta>0$, that is $b>2\omega$ (heavy damping).**
Two distinct real roots $\lambda_1,\lambda_2$. Both are negative because $b>0$ and $\lambda_1\lambda_2=\omega^2>0$. Then

$$x=Ae^{\lambda_1t}+Be^{\lambda_2t}.$$

There is no oscillation: $x\to0$ as $t\to\infty$ without changing sign (at most one crossing for special initial conditions). The particle returns to equilibrium very slowly.

**Case 2: $\Delta=0$, that is $b=2\omega$ (critical damping).**
One repeated root $\lambda=-\dfrac{b}{2}=-\omega$, so

$$x=(A+Bt)e^{-\omega t}.$$

Again the particle does not oscillate, and for a release from rest it stays on one side of the origin. Critical damping gives the **shortest time to return to equilibrium without oscillation** — the dividing line between Cases 1 and 3.

**Case 3: $\Delta<0$, that is $b<2\omega$ (light damping).**
Two complex conjugate roots $\lambda=-\dfrac{b}{2}\pm i\mu$, where $\mu=\dfrac12\sqrt{4\omega^2-b^2}$ (rad s$^{-1}$), so

$$x=e^{-\frac{b}{2}t}\left(A\cos\mu t+B\sin\mu t\right)=Re^{-\frac{b}{2}t}\cos(\mu t-\alpha).$$

The motion **oscillates** with damped angular frequency $\mu$ and damped period $\dfrac{2\pi}{\mu}$, while the amplitude falls like $e^{-\frac{b}{2}t}\to0$. Because $\mu<\omega$, the damped period is longer than the undamped period $2\pi/\omega$. Successive maxima are multiplied by the constant factor $e^{-\frac{b}{2}\cdot\frac{2\pi}{\mu}}=e^{-\frac{b\pi}{\mu}}$.

### 4. Method for a damping problem

1. Write the equation as $\ddot x+b\dot x+\omega^2x=0$ and read off $b$ and $\omega^2$.
2. Write the auxiliary equation and solve it.
3. Use $\Delta$ to name the regime: heavy ($\Delta>0$), critical ($\Delta=0$), light ($\Delta<0$).
4. Write the solution in the matching form above.
5. Use $x(0)$ and $\dot x(0)$ to find the constants, checking the arithmetic in $\dot x(t)$.
6. State the long-term behaviour and any physical consequence, with units.

### 5. Shaping the model to fit the question

- "A damping force of $c\dot x$ newtons per unit speed" means divide $c$ by $m$ to get $b$.
- If the equation is given with $b$ unknown, the **critical** value is $b=2\omega=\dfrac{2k}{m}$ solved for $b$.
- If $b<2\omega$ the oscillation continues for ever in the model, but the amplitude decays quickly; in practice the model assumes the damping stays proportional to velocity.

## Key terms

| Term | Meaning |
| --- | --- |
| Damped oscillation | Motion with a restoring force and a resistance that removes energy |
| Damping constant $c$ | Constant in the resistance $c\dot x$ (N s m$^{-1}$) |
| Coefficient $b$ | $b=c/m$, in s$^{-1}$; compares with $2\omega$ |
| Auxiliary equation | $\lambda^2+b\lambda+\omega^2=0$ for $x=e^{\lambda t}$ |
| Discriminant $\Delta$ | $b^2-4\omega^2$; its sign gives the damping type |
| Heavy damping | $\Delta>0$: two real negative roots, no oscillation, slow return |
| Critical damping | $\Delta=0$: repeated root, fastest return without oscillation |
| Light damping | $\Delta<0$: complex roots, decaying oscillations |
| Damped angular frequency $\mu$ | $\frac12\sqrt{4\omega^2-b^2}$, in rad s$^{-1}$, for light damping |
| Damped period | $2\pi/\mu$ seconds in light damping |
| Decay envelope | $e^{-\frac{b}{2}t}$, the factor reducing amplitude each cycle |
| Long-term behaviour | As $t\to\infty$, $x\to0$ for all three regimes |

## Worked examples

### Example 1: critical damping (4 marks)

Solve $\ddot x+6\dot x+9x=0$ with $x(0)=1$ and $\dot x(0)=0$. State the type of damping and describe the motion.

1. Auxiliary equation $\lambda^2+6\lambda+9=0$, that is $(\lambda+3)^2=0$. Repeated root $\lambda=-3$, so $\Delta=0$: **critical damping**. (M1, A1)
2. Solution $x=(A+Bt)e^{-3t}$. $x(0)=A=1$. (M1)
3. $\dot x=Be^{-3t}-3(A+Bt)e^{-3t}$; $\dot x(0)=B-3A=0$, so $B=3$. Hence $x=(1+3t)e^{-3t}$. (A1)
4. $x=(1+3t)e^{-3t}>0$ for all $t\ge0$ and $x\to0$ as $t\to\infty$: the particle moves steadily back to equilibrium from $x=1$ without crossing it.

### Example 2: heavy damping (4 marks)

Solve $\ddot x+5\dot x+4x=0$ with $x(0)=1$ and $\dot x(0)=0$. State the type of damping.

1. $\lambda^2+5\lambda+4=0$, so $(\lambda+1)(\lambda+4)=0$ and $\lambda=-1,-4$. Two distinct real negative roots: **heavy damping**. (M1, A1)
2. $x=Ae^{-t}+Be^{-4t}$. $A+B=1$; $\dot x=-Ae^{-t}-4Be^{-4t}$ gives $-A-4B=0$. (M1)
3. From $A=-4B$: $-4B+B=1$, so $B=-\frac13$, $A=\frac43$. (A1)
4. $x=\frac43e^{-t}-\frac13e^{-4t}$. Check: $x(0)=\frac43-\frac13=1$ and $\dot x(0)=-\frac43+\frac43=0$. The particle stays positive and tends to $0$ with no oscillation.

### Example 3: light damping (5 marks)

Solve $\ddot x+2\dot x+5x=0$ with $x(0)=0$ and $\dot x(0)=4$. State the damping type, the damped period and the amplitude envelope.

1. $\lambda^2+2\lambda+5=0$ gives $\lambda=\dfrac{-2\pm\sqrt{4-20}}{2}=-1\pm2i$. Complex roots: **light damping** with $\mu=2$ rad s$^{-1}$. (M1, A1)
2. $x=e^{-t}(A\cos2t+B\sin2t)$. $x(0)=A=0$. (M1)
3. $\dot x=e^{-t}(-2A\sin2t+2B\cos2t)-e^{-t}(A\cos2t+B\sin2t)$; at $t=0$, $\dot x(0)=2B-A=4$, so $B=2$. (M1)
4. $x=2e^{-t}\sin2t$ (metres). Damped period $\dfrac{2\pi}{2}=\pi\approx3.14$ s; amplitude envelope $2e^{-t}$ m, which tends to $0$. (A1)

### Example 4: finding the critical value of $b$ (3 marks)

A system is modelled by $\ddot x+b\dot x+9x=0$ with $b>0$. Find the value of $b$ for critical damping, and the range of $b$ for light and for heavy damping.

1. Here $\omega^2=9$, so $\omega=3$ rad s$^{-1}$ and $\Delta=b^2-36$. (M1)
2. Critical damping: $\Delta=0$, so $b^2=36$ and $b=6$ (positive). (A1)
3. Light damping: $\Delta<0$, so $0<b<6$. Heavy damping: $\Delta>0$, so $b>6$. (A1)

## Exam technique and mark-scheme wording

- **"State the type of damping"**: name it and give the reason — quote the discriminant or the roots, e.g. "$\lambda^2+6\lambda+9=0$ has a repeated root, so it is critically damped". A bare name with no working may score nothing.
- **"Show that the damping is light"**: solve or complete the square to show complex roots with a negative real part; state $\mu$ and the factor $e^{-\frac b2t}$.
- The mark scheme expects the matching form: $Ae^{\lambda_1t}+Be^{\lambda_2t}$ (heavy), $(A+Bt)e^{-\frac b2t}$ (critical), $e^{-\frac b2t}(A\cos\mu t+B\sin\mu t)$ (light). Using the wrong form loses the first method mark.
- Use both initial conditions; differentiate carefully, using the product rule for the repeated-root and light cases.
- **"Describe the long-term behaviour"**: say $x\to0$ as $t\to\infty$; for light damping add that it oscillates with amplitude $e^{-\frac b2t}\to0$; for critical damping say it returns fastest without oscillating.
- **"Give the damped period"**: $T=\dfrac{2\pi}{\mu}$ with $\mu=\frac12\sqrt{4\omega^2-b^2}$ — not $2\pi/\omega$.
- State units: $b$ and $\mu$ in s$^{-1}$ or rad s$^{-1}$, period in s, amplitude in m.

## Common examiner mistakes

1. Classifying by the size of $b$ alone instead of comparing $b$ with $2\omega$ (the sign of $\Delta=b^2-4\omega^2$).
2. Forgetting the minus sign in the damping term: damping opposes motion, so the term is $+b\dot x$ on the left when the motion term is $+\ddot x$.
3. Using $x=(A+Bt)e^{\lambda t}$ in the light case, or $e^{-\frac b2t}\cos$ in the heavy case.
4. Thinking critically damped means no damping: critical damping has $b=2\omega>0$; it is the boundary between oscillating and not oscillating.
5. Omitting the decay factor $e^{-\frac b2t}$ in the light-damping solution and so claiming constant amplitude.
6. Using $\omega$ instead of $\mu$ in the damped period: $\mu=\frac12\sqrt{4\omega^2-b^2}<\omega$.
7. Not differentiating $t e^{-\omega t}$ correctly (product rule) when applying the initial speed.
8. Drawing the light-damping graph with growing amplitude or the heavy-damping graph crossing zero repeatedly.

## Self-check quiz

1. State the auxiliary equation and classify the damping of $\ddot x+4\dot x+3x=0$.
2. Classify $\ddot x+10\dot x+25x=0$, then solve it with $x(0)=2$ and $\dot x(0)=0$.
3. Solve $\ddot x+2\dot x+10x=0$ with $x(0)=1$ and $\dot x(0)=0$, and state the damped period.
4. For $\ddot x+b\dot x+16x=0$ with $b>0$, find $b$ for critical damping and state the ranges of $b$ for light and heavy damping.
5. Solve $\ddot x+4\dot x+4x=0$ with $x(0)=0$ and $\dot x(0)=1$. Find the time and value of the maximum displacement.
6. For $\ddot x+2\dot x+2x=0$, state whether the damping is light, heavy or critical, and give the damped angular frequency and damped period.
7. Which damping case gives the fastest return to equilibrium without oscillation, and what is the condition on $b$?
8. Solve $\ddot x+6\dot x+25x=0$ with $x(0)=1$ and $\dot x(0)=0$. State $\mu$ and the amplitude envelope.

```youtube
id: LjPOy1a7Uho
title: A-Level Further Maths I8-02 Damped Oscillations: Overdamping, Underdamping & Critical Damping
channel: TLMaths
```

## Self-check answers

1. $\lambda^2+4\lambda+3=0$, so $(\lambda+1)(\lambda+3)=0$: $\lambda=-1,-3$, two distinct real negative roots, so heavy damping. (M1, A1)
2. $\lambda^2+10\lambda+25=0$ gives $(\lambda+5)^2=0$: repeated root, critical damping. $x=(A+Bt)e^{-5t}$; $A=2$; $\dot x(0)=B-5A=0$ gives $B=10$. $x=(2+10t)e^{-5t}$. (M1, A1, A1)
3. $\lambda^2+2\lambda+10=0$ gives $\lambda=-1\pm3i$, so $\mu=3$ rad s$^{-1}$ and the damped period is $\frac{2\pi}{3}\approx2.09$ s. $x=e^{-t}(A\cos3t+B\sin3t)$; $A=1$; $\dot x(0)=3B-A=0$ gives $B=\frac13$. $x=e^{-t}\left(\cos3t+\frac13\sin3t\right)$. (M1, A1, A1)
4. $\omega=4$, so critical damping at $b=2\omega=8$. Light damping: $0<b<8$; heavy damping: $b>8$. (A1, A1)
5. $\lambda=-2$ repeated (critical). $x=(A+Bt)e^{-2t}$; $A=0$, $\dot x(0)=B=1$, so $x=te^{-2t}$. $\dot x=(1-2t)e^{-2t}=0$ at $t=\frac12$ s, giving $x=\frac12e^{-1}\approx0.184$. (M1, A1, A1, A1)
6. $\lambda^2+2\lambda+2=0$ gives $\lambda=-1\pm i$: complex roots, so light damping. $\mu=1$ rad s$^{-1}$, damped period $2\pi\approx6.28$ s. (M1, A1)
7. Critical damping: $\Delta=0$, that is $b=2\omega$. (A1)
8. $\lambda^2+6\lambda+25=0$ gives $\lambda=\dfrac{-6\pm\sqrt{36-100}}{2}=-3\pm4i$ (light damping). $x=e^{-3t}(A\cos4t+B\sin4t)$; $A=1$; $\dot x(0)=4B-3A=0$ gives $B=\frac34$. $x=e^{-3t}\left(\cos4t+\frac34\sin4t\right)$, so $\mu=4$ rad s$^{-1}$ and the amplitude envelope is $e^{-3t}$. (M1, A1, A1)
