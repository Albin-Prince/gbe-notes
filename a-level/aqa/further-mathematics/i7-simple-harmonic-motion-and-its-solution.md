**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, I7.

## What you need to know

**Analogy:** a child on a swing pushed and then left alone swings back and forth about the same middle point, with the same time for each swing. The further from the middle, the stronger the pull back towards it.

### 1. What simple harmonic motion is

**Simple harmonic motion (SHM)** is motion along a straight line about a fixed **equilibrium position** in which the acceleration is:
1. always directed towards the equilibrium position, and
2. proportional to the displacement from it.

Take the origin at the equilibrium position, let $x$ be the displacement (metres), and take positive $x$ in one chosen direction. The condition is the **SHM equation**:

$$\ddot x=-\omega^2x.$$

Here $\ddot x=\dfrac{d^2x}{dt^2}$ is the acceleration (m s$^{-2}$), $x$ is the displacement (m) and $\omega$ (omega) is a positive constant called the **angular frequency**, measured in rad s$^{-1}$. Because $\ddot x$ and $x$ have opposite signs, the acceleration always points back to $x=0$.

### 2. Where the equation comes from: Hooke's law

A particle of mass $m$ on a light spring or elastic string with stiffness $k$ (N m$^{-1}$) experiences a tension of magnitude $kx$ when extended by $x$ metres (**Hooke's law**; for an elastic string, $k=\frac{\lambda}{l}$ where $\lambda$ is the modulus of elasticity in N and $l$ the natural length in m). With $x$ measured from equilibrium and the only horizontal force being the tension:

$$m\ddot x=-kx \quad\Rightarrow\quad \ddot x=-\frac{k}{m}x, \qquad \omega=\sqrt{\frac{k}{m}}.$$

**Vertical spring:** measure the displacement $y$ from the **equilibrium** position (not from the natural length). At equilibrium the tension already balances the weight, and the constant weight cancels, leaving $\ddot y=-\frac{k}{m}y$ with the same $\omega=\sqrt{k/m}$. The period is

$$T=\frac{2\pi}{\omega}=2\pi\sqrt{\frac{m}{k}}.$$

A larger mass gives a longer period; a stiffer spring gives a shorter one.

### 3. Solving the SHM equation

1. Write the equation as $\ddot x+\omega^2x=0$.
2. The auxiliary equation is $\lambda^2+\omega^2=0$, so $\lambda=\pm i\omega$ (a complex conjugate pair with real part $0$).
3. The general solution is

$$x=A\cos\omega t+B\sin\omega t$$

with real constants $A,B$ and $t$ in seconds.
4. Use the initial conditions: $x(0)=A$ and $\dot x(0)=\omega B$, so

$$A=x(0),\qquad B=\frac{\dot x(0)}{\omega}.$$

### 4. Amplitude, period and phase

The same solution can be written in **amplitude–phase form**:

$$x=R\cos(\omega t-\alpha),\qquad R=\sqrt{A^2+B^2},\qquad \tan\alpha=\frac{B}{A}.$$

Here $R$ is the **amplitude** (m), the largest displacement from the equilibrium position, and $\alpha$ is the **phase** (radians), chosen in the correct quadrant so that $\cos\alpha=A/R$ and $\sin\alpha=B/R$.

- **Period** $T=\dfrac{2\pi}{\omega}$ seconds; **frequency** $f=\dfrac1T=\dfrac{\omega}{2\pi}$ Hz.
- **Speed:** differentiate: $\dot x=-A\omega\sin\omega t+B\omega\cos\omega t$. Adding $\dot x^2$ and $\omega^2x^2$ gives the useful identity

$$\dot x^2+\omega^2x^2=\omega^2R^2 \quad\Rightarrow\quad v=\pm\omega\sqrt{R^2-x^2}.$$

- Maximum speed $v_{\max}=R\omega$, at the centre $x=0$.
- Speed is zero at the ends $x=\pm R$; the particle stops and reverses there.
- Maximum acceleration magnitude is $\omega^2R$, at the ends $|x|=R$.
- The **maximum** displacement occurs where $\cos(\omega t-\alpha)=1$, i.e. $\omega t-\alpha=0,2\pi,\dots$, so the first maximum is at $t=\alpha/\omega$ if $\alpha\ge0$.

### 5. Method for an SHM problem

1. Check the equation is of the form $\ddot x=-\omega^2x$ and write down $\omega$ (with units rad s$^{-1}$).
2. Write $x=A\cos\omega t+B\sin\omega t$.
3. Substitute $t=0$ and $\dot x(0)$ to find $A$ and $B$.
4. Convert to $R\cos(\omega t-\alpha)$ if the question asks for amplitude or phase.
5. Answer with units and the accuracy asked for.

## Key terms

| Term | Meaning |
| --- | --- |
| Simple harmonic motion | Motion with $\ddot x=-\omega^2x$ about an equilibrium position |
| Equilibrium position | The point $x=0$ where acceleration is zero |
| Displacement $x$ | Signed distance from the equilibrium position, in metres |
| Angular frequency $\omega$ | Positive constant in $\ddot x=-\omega^2x$, in rad s$^{-1}$ |
| Amplitude $R$ | Maximum displacement from equilibrium, in metres |
| Period $T$ | Time for one complete oscillation, $T=2\pi/\omega$, in seconds |
| Frequency $f$ | Oscillations per second, $f=\omega/2\pi$, in Hz |
| Phase $\alpha$ | Angle in $x=R\cos(\omega t-\alpha)$, in radians |
| Hooke's law | Tension $=kx$ for extension $x$, stiffness $k$ in N m$^{-1}$ |
| Modulus of elasticity $\lambda$ | Elastic constant in $T=\lambda x/l$, in newtons |
| Natural length $l$ | Length of the elastic string or spring when untensioned |
| Maximum speed | $R\omega$, at the equilibrium position |

## Worked examples

### Example 1: solving with zero initial speed (3 marks)

Solve $\ddot x+4x=0$ with $x(0)=3$ and $\dot x(0)=0$. State the amplitude and period.

1. $\omega^2=4$, so $\omega=2$ rad s$^{-1}$. The general solution is $x=A\cos2t+B\sin2t$. (M1)
2. $x(0)=A=3$. Differentiate: $\dot x=-6\sin2t+2B\cos2t$, so $\dot x(0)=2B=0$, giving $B=0$. (M1)
3. $x=3\cos2t$. Amplitude $3$, period $T=2\pi/2=\pi$ s. (A1)

### Example 2: starting from equilibrium (4 marks)

Solve $\ddot x+9x=0$ with $x(0)=0$ and $\dot x(0)=6$, $x$ in m and $t$ in s. Write $x$ in amplitude–phase form and find the maximum speed.

1. $\omega=3$ rad s$^{-1}$, so $x=A\cos3t+B\sin3t$. (M1)
2. $x(0)=A=0$; $\dot x(0)=3B=6$, so $B=2$ and $x=2\sin3t$ (metres). (A1)
3. $2\sin3t=2\cos\left(3t-\frac{\pi}{2}\right)$, so $R=2$ m and $\alpha=\frac{\pi}{2}$. (M1)
4. Maximum speed $=R\omega=2\times3=6$ m s$^{-1}$, at $x=0$. (A1)

### Example 3: amplitude–phase form and first maximum (4 marks)

A particle has displacement $x=3\cos2t+4\sin2t$ (metres, $t$ in seconds). Express $x$ as $R\cos(2t-\alpha)$ with $\alpha$ in radians, and find the first time it reaches its maximum displacement.

1. $R=\sqrt{3^2+4^2}=5$ m. (M1)
2. $\tan\alpha=\frac{4}{3}$, and $A=3>0$, $B=4>0$, so $\alpha$ is in the first quadrant: $\alpha=0.9273$ rad. (M1, A1)
3. $x=5\cos(2t-0.9273)$. The maximum ($x=5$) occurs when $2t-0.9273=0$, so $t=\frac{0.9273}{2}=0.464$ s (to 3 s.f.). (A1)

### Example 4: mass on a spring (5 marks)

A particle of mass $0.5$ kg lies on a smooth horizontal table attached to a spring of stiffness $8$ N m$^{-1}$. It is pulled $0.1$ m from equilibrium and released from rest. Show the motion is SHM and find its period and maximum speed.

1. Only the spring force acts horizontally: $m\ddot x=-kx$, so $0.5\ddot x=-8x$ and $\ddot x=-16x$. This is SHM with $\omega^2=16$, $\omega=4$ rad s$^{-1}$. (M1, A1)
2. $x=A\cos4t+B\sin4t$. Released from rest at $x=0.1$: $A=0.1$, $B=0$, so $x=0.1\cos4t$ (metres). (M1)
3. Period $T=\frac{2\pi}{4}=\frac{\pi}{2}\approx1.57$ s. (A1)
4. Maximum speed $R\omega=0.1\times4=0.4$ m s$^{-1}$ at $x=0$. (A1)

## Exam technique and mark-scheme wording

- **"Show that the motion is simple harmonic"**: write Newton's second law in the form $\ddot x=-\omega^2x$ with a positive $\omega^2$, then state $\omega=\dots$ rad s$^{-1}$ and SHM. Both the negative sign and the constant $\omega^2$ are needed for the mark.
- **"Find the equation of motion"**: quote $x=A\cos\omega t+B\sin\omega t$, use both initial conditions, then give the final equation with $x$ in metres.
- **"Write in the form $R\cos(\omega t-\alpha)$"**: compute $R=\sqrt{A^2+B^2}$ (M1) and $\tan\alpha=B/A$ with the correct quadrant (A1). An answer with the wrong sign of $\alpha$ loses the accuracy mark.
- **Speed marks**: use $v=R\omega$ for maximum speed, or $v^2=\omega^2(R^2-x^2)$ for the speed at a given displacement. State units (m s$^{-1}$).
- **Hooke's law models**: measure extension from natural length, or displacement from equilibrium, consistently. For a vertical spring, say that the weight is balanced by the tension at equilibrium so that it cancels.
- **AO2/AO3 wording**: interpret the constants — "the amplitude is $\dots$ m so the particle stays within $\dots$ m of the equilibrium position".
- Keep radians unless degrees are asked for; show $\omega$ in rad s$^{-1}$.

## Common examiner mistakes

1. Writing $\ddot x=\omega^2x$ (positive): the minus sign is the restoring nature of SHM and is required.
2. Using $x(0)=A$ and $\dot x(0)=B$: actually $\dot x(0)=\omega B$, so $B=\dot x(0)/\omega$.
3. Mixing units: period in seconds, $\omega$ in rad s$^{-1}$, displacement in metres.
4. Measuring a vertical spring's displacement from its natural length: the constant weight then appears in the equation; measure from equilibrium instead.
5. Giving $\alpha=\arctan(B/A)$ without choosing the quadrant: check the signs of $A$ and $B$.
6. Forgetting that maximum speed is at the centre, not at the ends; at the ends the speed is $0$ and the acceleration is greatest.
7. Saying the period depends on the amplitude: in SHM the period $2\pi/\omega$ is independent of amplitude.
8. Using $T=2\pi\omega$ instead of $T=2\pi/\omega$.

## Self-check quiz

1. Solve $\ddot x+25x=0$ with $x(0)=2$ and $\dot x(0)=0$. State the amplitude and the period.
2. Solve $\ddot x+9x=0$ with $x(0)=0$ and $\dot x(0)=12$ (x in m). State the amplitude and the maximum speed.
3. Write $x=3\cos2t+4\sin2t$ in the form $R\cos(2t-\alpha)$ with $\alpha$ in $[0,\pi/2)$.
4. A particle moves with SHM about $O$ with amplitude $0.08$ m and period $0.5$ s. Find $\omega$ and the maximum speed.
5. Find the speed of the particle in Question 4 when it is $0.04$ m from $O$.
6. A mass of $0.2$ kg hangs on a vertical spring of stiffness $45$ N m$^{-1}$. Show the motion is SHM and find the period.
7. A particle in SHM has amplitude $0.05$ m and maximum speed $0.6$ m s$^{-1}$. Find $\omega$ and the period.
8. Solve $\ddot x+16x=0$ with $x(0)=0.3$ and $\dot x(0)=-2.4$ (x in m, t in s). Find the amplitude and the first time the particle reaches the equilibrium position.

```youtube
id: wWAnslf_km0
title: A-Level Further Maths I7-01 Simple Harmonic Motion: Introduction
channel: TLMaths
```

## Self-check answers

1. $\omega=5$, $x=A\cos5t+B\sin5t$; $A=2$, $\dot x(0)=5B=0$ so $B=0$. $x=2\cos5t$, amplitude $2$, period $2\pi/5\approx1.26$ s. (M1, A1, A1)
2. $\omega=3$; $A=0$, $3B=12$ so $B=4$. $x=4\sin3t$ m, amplitude $4$ m, maximum speed $R\omega=4\times3=12$ m s$^{-1}$. (M1, A1, A1)
3. $R=\sqrt{3^2+4^2}=5$; $\tan\alpha=4/3$, first quadrant, so $\alpha=0.927$ rad. $x=5\cos(2t-0.927)$. (M1, A1)
4. $\omega=\frac{2\pi}{0.5}=4\pi\approx12.6$ rad s$^{-1}$; maximum speed $R\omega=0.08\times4\pi=0.32\pi\approx1.01$ m s$^{-1}$. (A1, A1)
5. $v=\omega\sqrt{R^2-x^2}=4\pi\sqrt{0.08^2-0.04^2}=4\pi\sqrt{0.0048}=4\pi(0.06928)\approx0.871$ m s$^{-1}$. (M1, A1)
6. Let $y$ be displacement from equilibrium. The weight is balanced at equilibrium, so $0.2\ddot y=-45y$, giving $\ddot y=-225y$: SHM with $\omega=15$ rad s$^{-1}$. (M1, A1) $T=\frac{2\pi}{15}\approx0.419$ s. (A1)
7. $R\omega=0.05\omega=0.6$, so $\omega=12$ rad s$^{-1}$; $T=\frac{2\pi}{12}=\frac{\pi}{6}\approx0.524$ s. (A1, A1)
8. $\omega=4$; $A=0.3$, $4B=-2.4$ so $B=-0.6$. $x=0.3\cos4t-0.6\sin4t$; $R=\sqrt{0.3^2+0.6^2}=\sqrt{0.45}\approx0.671$ m. (M1, A1) Equilibrium: $0.3\cos4t=0.6\sin4t$, so $\tan4t=0.5$, $4t=0.4636$, $t=0.116$ s. (M1, A1)
