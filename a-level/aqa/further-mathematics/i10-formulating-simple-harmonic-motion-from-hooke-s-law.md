**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, I10.

## What you need to know

**Analogy:** a guitar string. Stretch it a little and it pulls back with a force in proportion to the stretch; let go and it vibrates about its resting shape with a steady note (period) that does not depend on how hard you pluck it.

### 1. Hooke's law and the modulus of elasticity

For an elastic string or spring of **natural length** $l$ (metres) and **modulus of elasticity** $\lambda$ (newtons), stretched by an **extension** $x$ (metres), the tension is

$$T=\frac{\lambda x}{l}=kx, \qquad k=\frac{\lambda}{l},$$

where $k$ (N m$^{-1}$) is the **stiffness**. The force acts along the string or spring towards the fixed end. This is **Hooke's law**: extension is proportional to tension.

- For a **spring**, $kx$ can pull (in tension) and push (in compression): a compressed spring pushes back.
- For an **elastic string**, the tension can only pull. When the extension falls to zero the string becomes **slack** and exerts no force; it never pushes.
- The restoring force is always directed back towards the point where the string or spring is at its natural length (the **centre of oscillation** for a horizontal one-spring model).

### 2. From Newton's second law to the SHM equation

1. Define a coordinate $x$ along the line of motion and state its origin and positive direction.
2. Write the resultant force towards the origin, using $T=kx$ with the correct sign.
3. Apply $F=ma$: $m\ddot x=(\text{resultant force in the }x\text{-direction})$.
4. Rearrange into the form $\ddot x=-\omega^2 x$ with $\omega^2>0$. The motion is then **simple harmonic motion (SHM)** with $\omega=\sqrt{\omega^2}$ rad s$^{-1}$, and
   $$x=A\cos\omega t+B\sin\omega t, \qquad T=\frac{2\pi}{\omega}, \qquad v_{\max}=R\omega,$$
   where $R$ is the amplitude (see I7).

**Horizontal spring.** A particle of mass $m$ on a smooth horizontal table attached to one spring of stiffness $k$, with $x$ measured from the natural length:

$$m\ddot x=-kx \quad\Rightarrow\quad \ddot x=-\frac{k}{m}x, \qquad \omega=\sqrt{\frac{k}{m}},\quad T=2\pi\sqrt{\frac{m}{k}}.$$

**Vertical spring.** Let the spring have natural length $l$ and let $e$ be its extension in equilibrium, so the tension balances the weight:

$$ke=mg \quad\Rightarrow\quad e=\frac{mg}{k}.$$

Now let $y$ be the displacement **from the equilibrium position**, positive downwards. The extension is $e+y$, so the upward tension is $k(e+y)$. Taking downwards as positive:

$$m\ddot y=mg-k(e+y)=mg-ke-ky=-ky,$$

so $\ddot y=-\dfrac{k}{m}y$: again SHM with $\omega=\sqrt{k/m}$. The weight cancels because it is already balanced by $ke$.

### 3. Springs and strings: the cases that arise

| Arrangement | Restoring force for displacement $x$ | $\omega^2$ |
| --- | --- | --- |
| One spring, horizontal, $x$ from natural length | $kx$ | $k/m$ |
| One spring, vertical, $x$ from equilibrium | $kx$ | $k/m$ |
| Elastic string ($x\ge0$ while taut) | $kx$ | $k/m$ |
| Two identical springs in line, both stretched, pushed apart by $x$ | $2kx$ | $2k/m$ |
| Spring with stiffness $k$ cut in half (same material) | $2kx$ (stiffness $2k$) | $2k/m$ |

For an elastic string the SHM model only holds **while the string is taut**. When the particle reaches the natural length the extension is zero, the string goes slack, and the resultant force along the line is then zero: the particle moves with constant speed until the string becomes taut again, which is not SHM.

### 4. Method for a "formulate the motion" problem

1. Draw a diagram and mark the fixed point, the natural length position and the equilibrium position.
2. Choose the variable: use displacement from the natural length when only one force acts (horizontal); use displacement from equilibrium for a vertical spring, so that weight and equilibrium tension cancel.
3. Write the extension in terms of the variable, then the tension $T=\lambda x/l$ (or $kx$).
4. Write the equation of motion with signs, apply $F=ma$, and simplify to $\ddot x=-\omega^2x$.
5. Identify $\omega^2$, state $\omega$ (rad s$^{-1}$) and the period $T=2\pi/\omega$.
6. Use the initial displacement and speed to find the amplitude and equation of motion.
7. State the modelling assumptions and any condition (e.g. string stays taut).

### 5. Modelling assumptions and limitations

- The spring or string obeys Hooke's law throughout (not true beyond the elastic limit).
- The spring or string is **light** (negligible mass), so the tension is the same throughout.
- No air resistance or friction: the oscillations are undamped.
- The tension is uniform and the motion is one-dimensional along the line of the spring.
- For an elastic string, the model applies only while it is taut.

## Key terms

| Term | Meaning |
| --- | --- |
| Hooke's law | Tension is proportional to extension: $T=\lambda x/l=kx$ |
| Natural length $l$ | Length of the spring or string when it is not stretched, in metres |
| Extension $x$ | Increase in length above the natural length, in metres |
| Modulus of elasticity $\lambda$ | Elastic constant in $T=\lambda x/l$, in newtons |
| Stiffness $k$ | $k=\lambda/l$, the constant in $T=kx$, in N m$^{-1}$ |
| Equilibrium position | Position where the resultant force is zero |
| Centre of oscillation | The point where the acceleration is zero and the speed is greatest |
| Simple harmonic motion | Motion with $\ddot x=-\omega^2x$ about a centre |
| Angular frequency $\omega$ | $\sqrt{\text{restoring constant}/\text{mass}}$, in rad s$^{-1}$ |
| Period $T$ | Time for one complete oscillation, $T=2\pi/\omega$, in seconds |
| Amplitude $R$ | Maximum displacement from the centre, in metres |
| Slack | The state of an elastic string when its extension is zero and tension is zero |
| Light spring | A model in which the spring or string has negligible mass |

## Worked examples

### Example 1: horizontal spring (4 marks)

A particle of mass $0.4$ kg lies on a smooth horizontal table and is attached to a fixed point by a spring of stiffness $10$ N m$^{-1}$. It is pulled to $0.15$ m beyond the natural length and released from rest. Show that the particle moves with SHM, and find $\omega$, the period and the maximum speed.

1. Only the tension acts horizontally: $0.4\ddot x=-10x$, so $\ddot x=-25x$. This is SHM with $\omega^2=25$ and $\omega=5$ rad s$^{-1}$. (M1, A1)
2. $x=0.15\cos5t$ (released from rest at $x=0.15$: amplitude $R=0.15$ m). (M1)
3. Period $T=\dfrac{2\pi}{5}\approx1.26$ s. Maximum speed $v_{\max}=R\omega=0.15\times5=0.75$ m s$^{-1}$, at the natural length. (A1)

### Example 2: vertical spring (5 marks)

A particle of mass $0.5$ kg hangs in equilibrium on a vertical spring of stiffness $20$ N m$^{-1}$. It is pulled $0.1$ m below its equilibrium position and released from rest. Take $g=9.8$ m s$^{-2}$. Find the equilibrium extension, show the motion is SHM, and find the period and maximum speed.

1. Equilibrium: $ke=mg$, so $e=\dfrac{0.5\times9.8}{20}=0.245$ m. (M1, A1)
2. Let $y$ be displacement below equilibrium. Extension is $0.245+y$, so $0.5\ddot y=0.5\times9.8-20(0.245+y)=4.9-4.9-20y=-20y$. (M1)
3. Hence $\ddot y=-40y$: SHM with $\omega=\sqrt{40}\approx6.32$ rad s$^{-1}$. (A1)
4. Amplitude $0.1$ m, so $y=0.1\cos(6.32t)$ m, period $T=\dfrac{2\pi}{6.325}\approx0.993$ s and $v_{\max}=0.1\times6.325\approx0.632$ m s$^{-1}$. (A1)

### Example 3: elastic string (5 marks)

A particle of mass $0.2$ kg lies on a smooth horizontal table and is joined to a fixed peg by an elastic string of natural length $0.5$ m and modulus of elasticity $4$ N. It is held $0.8$ m from the peg and released from rest. Show that the motion is SHM while the string is taut, find $\omega$ and the maximum speed, and state what happens once the string becomes slack.

1. Stiffness $k=\dfrac{\lambda}{l}=\dfrac{4}{0.5}=8$ N m$^{-1}$. Let $x$ be the extension beyond $0.5$ m. (M1)
2. Taut string: $0.2\ddot x=-8x$, so $\ddot x=-40x$: SHM with $\omega=\sqrt{40}\approx6.32$ rad s$^{-1}$. (M1, A1)
3. Initial extension $x=0.8-0.5=0.3$ m, released from rest, so amplitude $R=0.3$ m. $v_{\max}=R\omega=0.3\times6.325\approx1.90$ m s$^{-1}$ at the natural-length position $x=0$. (A1)
4. At $x=0$ the string is slack and exerts no force; the particle then moves with constant speed $1.90$ m s$^{-1}$ until the string becomes taut again. The SHM model stops there. (A1)

### Example 4: two springs in line (4 marks)

A particle of mass $0.3$ kg lies on a smooth horizontal table, attached to two identical springs each of stiffness $12$ N m$^{-1}$ fixed at opposite ends of a line. At equilibrium both springs are stretched (each is in tension). The particle is displaced by $x$ along the line and released. Show the motion is SHM and find the period.

1. When displaced by $x$ towards one end, that spring shortens by $x$ and the other lengthens by $x$. Each tension changes by $kx$ in the direction opposing the displacement. (M1)
2. Resultant force $=-kx-kx=-2kx=-24x$, so $0.3\ddot x=-24x$ and $\ddot x=-80x$. (A1)
3. SHM with $\omega^2=80$, $\omega=\sqrt{80}\approx8.94$ rad s$^{-1}$. Period $T=\dfrac{2\pi}{\sqrt{80}}\approx0.702$ s. (M1, A1)

## Exam technique and mark-scheme wording

- **"Show that the motion is simple harmonic"**: write Newton's second law with the resistance or weight terms handled, then reduce to $\ddot x=-\omega^2x$ with $\omega^2>0$. Both the negative sign and a constant positive $\omega^2$ are needed; then state $\omega=\dots$ rad s$^{-1}$ and "SHM".
- **Choose the coordinate carefully**: horizontal one-spring models use extension from natural length; vertical spring models use displacement from equilibrium. If you use displacement from the natural length of a vertical spring the weight appears, and you must show $mg=ke$ before it cancels.
- **"Find the period"**: $T=\dfrac{2\pi}{\omega}$; for a spring $T=2\pi\sqrt{\dfrac{m}{k}}$ and for an elastic string $T=2\pi\sqrt{\dfrac{ml}{\lambda}}$. The mark scheme accepts either form but the units must be seconds.
- **"Find the maximum speed"**: $v_{\max}=R\omega$ (at the centre, where $x=0$); an answer with $R$ taken from the wrong origin loses the accuracy mark.
- **Two springs or a cut spring**: say which spring shortens and which lengthens, and write each tension change; the resultant is $2kx$ when both act.
- **Elastic string questions**: state that the tension is $\lambda x/l$ only while $x\ge0$, and say what happens when it goes slack. "The string is slack" or "tension is zero" earns the explanation mark.
- **AO2/AO3 wording**: quote the assumptions — light spring, Hooke's law holds, no damping — and explain the effect of dropping one ("the model will overestimate the amplitude; air resistance would reduce it").

## Common examiner mistakes

1. Writing $m\ddot x=+kx$ with the wrong sign: the tension pushes towards the natural length or equilibrium position, so the ratio of acceleration to displacement must be negative.
2. Measuring a vertical spring's displacement from its natural length and forgetting the weight: measure from equilibrium, or include $mg-ke=0$ before cancelling.
3. Confusing extension $x$ with length: the extension is the length minus the natural length $l$.
4. Using $T=2\pi\omega$ instead of $T=2\pi/\omega$.
5. Treating an elastic string as a spring that can push: once $x=0$ the string is slack and there is no force.
6. Forgetting the initial condition that gives the amplitude: released from rest at extension $0.3$ m means $R=0.3$ m, not $v_{\max}=\omega$ or $R=0$.
7. Using the wrong stiffness: $k=\lambda/l$, not $\lambda$, so a longer string is less stiff.
8. Adding the two spring forces for a single spring cut in half: cutting a spring doubles the stiffness, $k'=2k$; two identical springs in line each act separately.

## Self-check quiz

1. A mass of $0.2$ kg is attached to a horizontal spring of stiffness $45$ N m$^{-1}$ on a smooth table. Find $\omega$ and the period.
2. For the particle in Question 1, the amplitude is $0.04$ m. Find the maximum speed, and state where it occurs.
3. A particle of mass $0.5$ kg hangs in equilibrium on a vertical spring of stiffness $30$ N m$^{-1}$. Take $g=9.8$ m s$^{-2}$. Find the equilibrium extension.
4. For the spring in Question 3, the mass is pulled $0.08$ m below equilibrium and released from rest. Show the motion is SHM and find its period.
5. An elastic string has natural length $0.8$ m and modulus of elasticity $6$ N. Find its stiffness.
6. A particle of mass $0.15$ kg on a smooth horizontal table is attached to a fixed point by an elastic string of natural length $0.6$ m and modulus $9$ N. It is held $0.75$ m from the fixed point and released. Find $\omega$ and the maximum speed.
7. For Question 6, explain what happens after the string becomes slack.
8. A particle of mass $0.25$ kg lies between two identical springs in line, each of stiffness $10$ N m$^{-1}$, both stretched at equilibrium, on a smooth table. Find the period of small oscillations along the line.

```youtube
id: Kvp0r0LHpSk
title: AQA A-Level Further Maths I10-01 Hooke’s Law: Introduction
channel: TLMaths
```

## Self-check answers

1. $\omega=\sqrt{\dfrac{45}{0.2}}=\sqrt{225}=15$ rad s$^{-1}$; $T=\dfrac{2\pi}{15}\approx0.419$ s. (A1, A1)
2. $v_{\max}=R\omega=0.04\times15=0.6$ m s$^{-1}$, at the natural length (centre of the motion). (A1, A1)
3. $e=\dfrac{mg}{k}=\dfrac{0.5\times9.8}{30}=\dfrac{4.9}{30}\approx0.163$ m (3 s.f.). (M1, A1)
4. With $y$ from equilibrium: $0.5\ddot y=mg-k(e+y)=-ky$, so $\ddot y=-60y$: SHM with $\omega=\sqrt{60}\approx7.75$ rad s$^{-1}$ and $T=\dfrac{2\pi}{7.746}\approx0.811$ s. (M1, A1, A1)
5. $k=\dfrac{\lambda}{l}=\dfrac{6}{0.8}=7.5$ N m$^{-1}$. (A1)
6. $k=\dfrac{9}{0.6}=15$ N m$^{-1}$, $\omega=\sqrt{\dfrac{15}{0.15}}=\sqrt{100}=10$ rad s$^{-1}$; initial extension $0.75-0.6=0.15$ m $=R$; $v_{\max}=0.15\times10=1.5$ m s$^{-1}$. (M1, A1, A1)
7. At the natural length the string becomes slack and the tension is zero; the particle moves with constant speed $1.5$ m s$^{-1}$ until the string becomes taut again. The SHM model is not valid in that phase. (A1, A1)
8. Restoring force $=2kx=20x$ (both springs act), so $0.25\ddot x=-20x$, $\ddot x=-80x$, $\omega=\sqrt{80}\approx8.94$ rad s$^{-1}$, $T=\dfrac{2\pi}{\sqrt{80}}\approx0.702$ s. (M1, A1, A1)
