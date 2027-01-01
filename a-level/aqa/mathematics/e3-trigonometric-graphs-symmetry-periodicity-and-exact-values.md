**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, E3.

## What you need to know

**Analogy:** think of the three trig graphs as three runners on a circular track. Sine and cosine each take one full lap ($2\pi$) to repeat, while tangent repeats after half a lap ($\pi$) and shoots off to infinity at the edges.

### 1. Angles for every size

An angle in radians measures arc length around the unit circle (radius 1). Start at the point $(1,0)$ and walk round the circle: every angle $\theta$ gives a point whose coordinates are $(\cos\theta,\ \sin\theta)$. The tangent is the ratio $\tan\theta=\dfrac{\sin\theta}{\cos\theta}$. This definition works for angles of any size, including negative angles (walk clockwise) and angles bigger than $2\pi$ (more than one lap).

### 2. Graphs of $\sin x$, $\cos x$ and $\tan x$

| Function | Domain | Range | Period |
| --- | --- | --- | --- |
| $\sin x$ | all real $x$ | $-1\le y\le 1$ | $2\pi$ |
| $\cos x$ | all real $x$ | $-1\le y\le 1$ | $2\pi$ |
| $\tan x$ | $x\ne\frac{\pi}{2}+k\pi$ | all real $y$ | $\pi$ |

1. The graph of $y=\sin x$ starts at $(0,0)$, reaches $1$ at $x=\frac{\pi}{2}$, returns to $0$ at $x=\pi$, reaches $-1$ at $x=\frac{3\pi}{2}$ and back to $0$ at $x=2\pi$. It is a smooth wave with amplitude $1$.
2. The graph of $y=\cos x$ has the same shape, shifted left by $\frac{\pi}{2}$: it starts at $(0,1)$, falls to $0$ at $\frac{\pi}{2}$, reaches $-1$ at $x=\pi$, and rises again.
3. The graph of $y=\tan x$ is an increasing curve that repeats every $\pi$. It has vertical asymptotes at $x=\frac{\pi}{2}+k\pi$ (where $\cos x=0$), because $\tan x$ becomes infinitely large there. Its branches lie between the asymptotes and cross the $x$-axis at $x=k\pi$.

**Periodic** means the graph repeats at fixed steps: $f(x+T)=f(x)$ for every $x$. The smallest positive $T$ is the **period**.

### 3. Symmetry and periodicity identities

These follow from the graphs and the circle, and let you shift any angle into the first quadrant:

1. Negative angles: $\sin(-x)=-\sin x$, $\cos(-x)=\cos x$, $\tan(-x)=-\tan x$. Sine and tangent are odd; cosine is even.
2. Staying in the same lap: $\sin(x+2\pi)=\sin x$, $\cos(x+2\pi)=\cos x$, $\tan(x+\pi)=\tan x$ (and every whole number of periods).
3. Supplements: $\sin(\pi-x)=\sin x$, $\cos(\pi-x)=-\cos x$, $\tan(\pi-x)=-\tan x$.
4. Half turn: $\sin(\pi+x)=-\sin x$, $\cos(\pi+x)=-\cos x$, $\tan(\pi+x)=\tan x$.
5. Quarter turn: $\sin\left(x+\frac{\pi}{2}\right)=\cos x$, $\cos\left(x+\frac{\pi}{2}\right)=-\sin x$, and $\cos\left(\frac{\pi}{2}-x\right)=\sin x$.
6. Full circle: $\sin(2\pi-x)=-\sin x$, $\cos(2\pi-x)=\cos x$.

### 4. Exact values

You must know these values without a calculator. They come from the triangles for $\frac{\pi}{4}$ (sides $1,1,\sqrt2$) and for $\frac{\pi}{6},\frac{\pi}{3}$ (sides $\frac12,\frac{\sqrt3}{2},1$).

| $\theta$ | $0$ | $\frac{\pi}{6}$ | $\frac{\pi}{4}$ | $\frac{\pi}{3}$ | $\frac{\pi}{2}$ |
| --- | --- | --- | --- | --- | --- |
| $\sin\theta$ | $0$ | $\frac12$ | $\frac{\sqrt2}{2}$ | $\frac{\sqrt3}{2}$ | $1$ |
| $\cos\theta$ | $1$ | $\frac{\sqrt3}{2}$ | $\frac{\sqrt2}{2}$ | $\frac12$ | $0$ |
| $\tan\theta$ | $0$ | $\frac{1}{\sqrt3}$ | $1$ | $\sqrt3$ | undefined |

To find an exact value for any other angle: choose the related acute angle (the **reference angle**), decide the sign from the quadrant ($\sin$ and $\cos$ positive in quadrant 1; only $\sin$ in 2; only $\tan$ in 3; only $\cos$ in 4), then apply the symmetry identities above.

### 5. Sketching $y=a\sin(bx+c)+d$ and $y=a\cos(bx+c)+d$

1. **Amplitude** is $\lvert a\rvert$: the wave is stretched vertically by $\lvert a\rvert$; negative $a$ flips it.
2. **Period** is $\dfrac{2\pi}{b}$: the graph makes $b$ full cycles in $0\le x\le 2\pi$.
3. **Principal axis** is $y=d$: the whole graph is shifted up by $d$.
4. Maximum is $d+\lvert a\rvert$, minimum is $d-\lvert a\rvert$.
5. Mark the key points (maximum, crossing the principal axis, minimum) over one cycle, then repeat the shape for as many cycles as the interval needs.

## Key terms

| Term | Meaning |
| --- | --- |
| Radian | The angle whose arc on the unit circle has length equal to the radius; $2\pi$ radians $=360^\circ$. |
| Periodic | A function that repeats exactly after a fixed step: $f(x+T)=f(x)$. |
| Period | The smallest positive repeat step $T$ of a periodic function. |
| Amplitude | Half the distance between the maximum and minimum values of a wave; $\lvert a\rvert$ in $y=a\sin x$. |
| Odd function | A function with $f(-x)=-f(x)$, for example $\sin x$ or $\tan x$. |
| Even function | A function with $f(-x)=f(x)$, for example $\cos x$. |
| Reference angle | The acute angle between the terminal side and the $x$-axis, used with a quadrant sign. |
| Asymptote | A line the graph approaches but never touches, such as $x=\frac{\pi}{2}$ for $y=\tan x$. |
| Exact value | A value written as a surd or fraction (for example $\frac{\sqrt3}{2}$), not a rounded decimal. |
| Principal axis | The mid-line $y=d$ of a wave $y=a\sin(bx+c)+d$. |
| Quadrant | One of the four regions of the coordinate plane, each with a fixed sign pattern for $\sin$, $\cos$ and $\tan$. |
| Supplements | Two angles adding to $\pi$; $\sin(\pi-x)=\sin x$ links them. |

## Worked examples

### Example 1 (4 marks)

Use exact values and symmetry to find the value of $\sin\dfrac{5\pi}{6}+\cos\dfrac{4\pi}{3}-\tan\dfrac{3\pi}{4}$.

Solution:

1. $\dfrac{5\pi}{6}$ is in quadrant 2 with reference angle $\frac{\pi}{6}$, so $\sin\frac{5\pi}{6}=\sin\frac{\pi}{6}=\frac12$. (M1)
2. $\dfrac{4\pi}{3}$ is in quadrant 3 with reference angle $\frac{\pi}{3}$, so $\cos\frac{4\pi}{3}=-\cos\frac{\pi}{3}=-\frac12$. (M1)
3. $\dfrac{3\pi}{4}$ is in quadrant 2 with reference angle $\frac{\pi}{4}$, so $\tan\frac{3\pi}{4}=-\tan\frac{\pi}{4}=-1$. (M1)
4. The sum is $\frac12-\frac12-(-1)=1$. (A1)

### Example 2 (5 marks)

The angle $\theta$ is obtuse and $\sin\theta=\dfrac35$. Find $\cos\theta$ and the exact value of $\tan(\pi+\theta)$.

Solution:

1. $\theta$ is obtuse, so it lies in quadrant 2, where cosine is negative. (B1)
2. Using $\sin^2\theta+\cos^2\theta=1$: $\cos\theta=-\sqrt{1-\left(\frac35\right)^2}=-\sqrt{\frac{16}{25}}=-\dfrac45$. (M1 A1)
3. $\tan(\pi+\theta)=\dfrac{\sin(\pi+\theta)}{\cos(\pi+\theta)}=\dfrac{-\sin\theta}{-\cos\theta}=\tan\theta$: the half turn leaves tangent unchanged. (M1)
4. $\tan(\pi+\theta)=\tan\theta=\dfrac{3/5}{-4/5}=-\dfrac34$. (A1)

### Example 3 (4 marks)

The curve has equation $y=2\sin 3x$ for $0\le x\le 2\pi$. State its period, amplitude and maximum value, and find the first positive value of $x$ at which the curve reaches its maximum.

Solution:

1. Period $=\dfrac{2\pi}{3}$ (it fits three full cycles into $2\pi$). (M1)
2. Amplitude $=2$ and maximum $=2$. (A1)
3. The maximum occurs when $\sin 3x=1$, first at $3x=\frac{\pi}{2}$. (M1)
4. So $x=\dfrac{\pi}{6}$. (A1)

Sketch: start at $(0,0)$, rise to a maximum $2$ at $\left(\frac{\pi}{6},2\right)$, cross the axis at $\left(\frac{\pi}{3},0\right)$, reach a minimum $-2$ at $\left(\frac{\pi}{2},-2\right)$ and return to $0$ at $\frac{2\pi}{3}$; repeat this cycle three times.

### Example 4 (5 marks)

The function $f(x)=4\cos 2x+1$ is defined for $0\le x\le \pi$. State its period, maximum and minimum, and solve $f(x)=3$.

Solution:

1. Period $=\dfrac{2\pi}{2}=\pi$; amplitude $4$; maximum $4+1=5$; minimum $-4+1=-3$. (M1 A1)
2. $4\cos 2x+1=3$ gives $\cos 2x=\dfrac12$. (M1)
3. As $0\le x\le\pi$, we have $0\le 2x\le 2\pi$, so $2x=\frac{\pi}{3}$ or $2x=\frac{5\pi}{3}$ (cosine is positive in quadrants 1 and 4). (M1)
4. Hence $x=\dfrac{\pi}{6}$ or $x=\dfrac{5\pi}{6}$. (A1)

## Exam technique and mark-scheme wording

- **Exact values must be exact.** If the question says "exact value", a decimal such as $0.866$ scores $0$. Write $\frac{\sqrt3}{2}$.
- **Show the reference angle and quadrant.** Write "$\frac{5\pi}{6}=\pi-\frac{\pi}{6}$, so $\sin\frac{5\pi}{6}=\sin\frac{\pi}{6}$". That line is where the method mark (M1) usually sits; the accuracy mark (A1) is for the correct sign and value.
- **Radians versus degrees.** The graphs and identities are written for radians. If the question uses degrees, keep degrees throughout ($\sin(x+360^\circ)=\sin x$); do not mix the two.
- **Sketching marks.** A correct sketch needs the correct shape, the correct number of cycles in the given interval, and key coordinates (intercepts, maxima, minima) labelled.
- **Solving from a graph or symmetry.** For an equation such as $\cos x=-\frac12$ in $0\le x<2\pi$, write both solutions from the graph ($x=\frac{2\pi}{3}$ and $x=\frac{4\pi}{3}$). One solution with no symmetry argument loses the second accuracy mark.
- **Period of $\tan$.** For $y=\tan(bx)$, the period is $\frac{\pi}{b}$, not $\frac{2\pi}{b}$.

## Common examiner mistakes

1. Writing a rounded decimal for an exact value, for example $0.866$ instead of $\frac{\sqrt3}{2}$. Exact means surds and fractions.
2. Forgetting the sign: $\cos\frac{2\pi}{3}$ is $-\frac12$, not $\frac12$. Decide the quadrant first, then apply the reference angle.
3. Using the wrong period for tangent: $y=\tan 2x$ has period $\frac{\pi}{2}$, not $\pi$.
4. Mixing degrees and radians, for example writing $x=\frac{\pi}{2}+90^\circ$; or leaving the calculator in degree mode while working in radians.
5. Drawing the wrong number of cycles: $y=\cos 3x$ on $[0,2\pi]$ has three full waves, not one.
6. Dropping the vertical shift in $y=a\sin(bx)+d$: the range is $[d-\lvert a\rvert,\ d+\lvert a\rvert]$, not $[-\lvert a\rvert,\lvert a\rvert]$.
7. Giving only one solution of a trig equation in an interval when the symmetry gives two or more.
8. Treating $\sin^{-1}$ as "one divided by $\sin$" when working with exact values; $\sin^{-1}x$ is the inverse function and only returns one principal value.

## Self-check quiz

1. State the period and the range of $y=\tan x$.
2. Write down the exact value of $\sin\dfrac{2\pi}{3}$.
3. Write down the exact value of $\cos\dfrac{7\pi}{6}$.
4. Simplify $\tan(\pi-\theta)$.
5. Find the exact value of $\cos\dfrac{\pi}{4}+\sin\dfrac{\pi}{4}$.
6. Given $\cos\theta=\dfrac{5}{13}$ with $0<\theta<\dfrac{\pi}{2}$, find $\sin\theta$ and $\tan(\pi+\theta)$.
7. How many solutions does $\sin x=0$ have for $0\le x\le 2\pi$?
8. State the period of $y=4\cos\left(2x-\dfrac{\pi}{3}\right)$.

```youtube
id: 4cOYQE6qUFg
title: A-Level Maths: E1-06 [Trigonometry: Finding Exact Values of sin(x), cos(x) & tan(x)]
channel: TLMaths
```

```youtube
id: VvcQOIsr6iU
title: Trigonometric Graphs
channel: Maths Genie
```

## Self-check answers

1. Period $\pi$; range all real numbers. (2 marks)
2. $\frac{2\pi}{3}=\pi-\frac{\pi}{3}$, so $\sin\frac{2\pi}{3}=\sin\frac{\pi}{3}=\frac{\sqrt3}{2}$. (2 marks)
3. $\frac{7\pi}{6}=\pi+\frac{\pi}{6}$, so $\cos\frac{7\pi}{6}=-\cos\frac{\pi}{6}=-\frac{\sqrt3}{2}$. (2 marks)
4. $\tan(\pi-\theta)=-\tan\theta$, because $\sin(\pi-\theta)=\sin\theta$ and $\cos(\pi-\theta)=-\cos\theta$. (1 mark)
5. $\cos\frac{\pi}{4}=\frac{\sqrt2}{2}$ and $\sin\frac{\pi}{4}=\frac{\sqrt2}{2}$, so the sum is $\sqrt2$. (2 marks)
6. $\sin\theta=\sqrt{1-\left(\frac{5}{13}\right)^2}=\frac{12}{13}$ (positive because $\theta$ is acute). $\tan(\pi+\theta)=\tan\theta=\frac{12/13}{5/13}=\frac{12}{5}$. (3 marks)
7. Three: $x=0,\ \pi,\ 2\pi$. (1 mark)
8. Period $=\frac{2\pi}{2}=\pi$. (1 mark)
