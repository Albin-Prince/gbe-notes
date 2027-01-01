**Specification:** OCR A Level Mathematics A H240 — 1.05f Graphs of sin, cos and tan (Trigonometry).

## What you need to know

The graphs of $y=\sin x$, $y=\cos x$ and $y=\tan x$ show how the trigonometric ratios change as the angle $x$ goes round the circle. You must be able to **sketch** each graph quickly, state its **period**, **range**, **symmetry** and **asymptotes**, and use the graph to count and find all the solutions of a trigonometric equation in a given interval.

**Analogy:** these graphs are the "heartbeat" traces of a point moving round a circle. $\sin x$ and $\cos x$ rise and fall smoothly once every full turn ($360^\circ$ or $2\pi$ rad), like a wave, while $\tan x$ repeats every half turn and shoots off to infinity at the walls ($90^\circ$, $270^\circ$, ...).

### 1. The graph of $y=\sin x$

- **Range:** $-1\le\sin x\le1$; the graph oscillates between $-1$ and $1$.
- **Period:** $360^\circ$ (or $2\pi$ rad); it repeats every full turn.
- **Starting point:** passes through $(0,0)$ and rises to a maximum of $1$ at $90^\circ$ ($\frac{\pi}{2}$).
- **Key points in degrees:** $(0,0)$, $(90,1)$, $(180,0)$, $(270,-1)$, $(360,0)$.
- **Key points in radians:** $(0,0)$, $\left(\frac{\pi}{2},1\right)$, $(\pi,0)$, $\left(\frac{3\pi}{2},-1\right)$, $(2\pi,0)$.
- **Symmetry:** the graph is **odd**: $\sin(-x)=-\sin x$, so it has rotational symmetry about the origin. Also $\sin(180^\circ-x)=\sin x$, so the curve is symmetric about $x=90^\circ$.

### 2. The graph of $y=\cos x$

- **Range:** $-1\le\cos x\le1$.
- **Period:** $360^\circ$ (or $2\pi$ rad).
- **Starting point:** starts at its maximum $(0,1)$, falls to $0$ at $90^\circ$, reaches $-1$ at $180^\circ$.
- **Key points in degrees:** $(0,1)$, $(90,0)$, $(180,-1)$, $(270,0)$, $(360,1)$.
- **Key points in radians:** $(0,1)$, $\left(\frac{\pi}{2},0\right)$, $(\pi,-1)$, $\left(\frac{3\pi}{2},0\right)$, $(2\pi,1)$.
- **Symmetry:** the graph is **even**: $\cos(-x)=\cos x$, so it is symmetric about the $y$-axis. Also $\cos(360^\circ-x)=\cos x$, symmetric about $x=0$ and $x=180^\circ$.
- The cosine curve is the sine curve shifted $90^\circ$ to the left: $\cos x=\sin(x+90^\circ)$.

### 3. The graph of $y=\tan x$

- **Range:** all real values; the graph has no maximum or minimum.
- **Period:** $180^\circ$ (or $\pi$ rad); it repeats every half turn.
- **Asymptotes:** vertical lines where $\cos x=0$, at $x=90^\circ,270^\circ,-90^\circ,\dots$ — in general $x=90^\circ+180^\circ n$, or $x=\frac{\pi}{2}+n\pi$ for integer $n$. The curve gets arbitrarily close to these lines but never touches them.
- **Key points in degrees:** $(0,0)$, $(45,1)$, $(180,0)$, $(225,1)$; the curve rises from $-\infty$ to $+\infty$ between consecutive asymptotes, crossing $0$ at $0^\circ,180^\circ,\dots$
- **Key points in radians:** $(0,0)$, $\left(\frac{\pi}{4},1\right)$, $(\pi,0)$; asymptotes at $x=\frac{\pi}{2}+n\pi$.
- **Symmetry:** the graph is odd: $\tan(-x)=-\tan x$.

### 4. Sketching the graphs in a question

1. Decide whether the interval is in degrees or radians and write the axes in the same unit.
2. Mark the key points (intercepts, maxima, minima) and, for $\tan$, the asymptotes as dashed lines.
3. Draw a smooth curve through the key points, repeating for the number of periods asked for.
4. Label the period, range and any asymptotes; add the equation $y=\sin x$ etc.
5. For transformations such as $y=2\sin x$ or $y=\sin2x$, the amplitude or period changes: amplitude $|A|$ in $y=A\sin x$, period $\frac{360^\circ}{B}$ (or $\frac{2\pi}{B}$) in $y=\sin Bx$.

### 5. Solving equations from the graph

The graph shows how many solutions to expect. The same sine value occurs twice in each full turn (once on the way up, once on the way down); the same cosine value also occurs twice; the same tangent value once per period of $180^\circ$.

**Method:**

1. Find the **principal value** from the calculator (in the correct mode).
2. Use the symmetry of the graph to find the other value in the first period: for $\sin$, the partner is $180^\circ-x$; for $\cos$, the partner is $360^\circ-x$; for $\tan$, add $180^\circ$.
3. Add or subtract multiples of the period ($360^\circ$ or $180^\circ$; in radians $2\pi$ or $\pi$) to find every solution in the required interval.
4. Check the number of solutions against a quick sketch.

The **CAST** diagram summarises the signs in the four quadrants: **A**ll positive in quadrant 1, **S**ine positive in quadrant 2, **T**angent positive in quadrant 3, **C**osine positive in quadrant 4 (Q1 = A, Q2 = S, Q3 = T, Q4 = C).

## Key terms

| Term | Meaning |
| --- | --- |
| Period | The length of an interval over which the graph repeats |
| Amplitude | Half the distance between the maximum and minimum values |
| Asymptote | A line the curve approaches but never touches |
| Principal value | The angle returned by the inverse trigonometric function on a calculator |
| Range | The set of output values the function takes |
| Symmetry | Whether the graph is a mirror image (even) or has rotational symmetry (odd) |
| Odd function | $f(-x)=-f(x)$; symmetric about the origin |
| Even function | $f(-x)=f(x)$; symmetric about the $y$-axis |
| CAST diagram | A quadrant sign rule for $\sin$, $\cos$ and $\tan$ |
| Interval | The range of values the question asks for solutions in, e.g. $0\le x<360^\circ$ |
| Transformation | A shift, stretch or reflection of the basic graph |
| Asymptote line | A vertical line $x=\frac{\pi}{2}+n\pi$ where $\tan x$ is undefined |

## Worked examples

### Example 1: solving a sine equation (2 marks)

Solve $\sin x=\frac12$ for $0\le x<360^\circ$.

1. Principal value: $x=\sin^{-1}(0.5)=30^\circ$ (A1).
2. The sine graph is symmetric about $90^\circ$, so the second value is $180^\circ-30^\circ=150^\circ$ (A1). No other solution in the interval.

### Example 2: solving a tangent equation (3 marks)

Solve $\tan x=-1$ for $0^\circ\le x\le360^\circ$.

1. Principal value: $\tan^{-1}(-1)=-45^\circ$ (M1).
2. Add the period $180^\circ$: $-45^\circ+180^\circ=135^\circ$ (A1).
3. Add another $180^\circ$: $135^\circ+180^\circ=315^\circ$ (A1). Solutions: $x=135^\circ,315^\circ$.

### Example 3: solving a cosine equation in radians (3 marks)

Solve $\cos x=-\frac{\sqrt3}{2}$ for $0\le x<2\pi$, giving exact answers.

1. Principal value: $\cos^{-1}\left(-\frac{\sqrt3}{2}\right)=\dfrac{5\pi}{6}$ (M1, A1).
2. The second value by symmetry about $0$ or $360^\circ$: $2\pi-\dfrac{5\pi}{6}=\dfrac{7\pi}{6}$ (A1).
3. Sketch confirms two solutions in $[0,2\pi)$.

### Example 4: sketching a transformed sine graph (3 marks)

Sketch $y=2\sin x$ for $0\le x\le360^\circ$, stating its amplitude and period.

1. The graph has the same shape as $y=\sin x$, stretched vertically by a factor of $2$ (M1).
2. Amplitude $=2$, range $-2\le y\le2$, period $=360^\circ$ (A1).
3. Key points: $(0,0)$, $(90,2)$, $(180,0)$, $(270,-2)$, $(360,0)$ drawn on the sketch (A1).

## Exam technique and mark-scheme wording

- "Sketch" means show the shape with the important features (intercepts, max/min, asymptotes, period) labelled; a plot from a calculator without labels does not earn all the marks.
- "State the period and range" expects exact values; give both units if the question uses degrees and radians.
- For an equation, a marked sketch can earn a method mark and helps you check how many solutions to list. "Find all solutions" means you must list every one in the interval; a missing or extra solution loses the accuracy mark.
- Give exact values (multiples of $\frac{\pi}{6}$, $\frac{\pi}{4}$, $\frac{\pi}{3}$) when the question says exact or when the data use $\sqrt3$, $\frac12$ etc.
- If the equation is in the form $\sin kx=\cdot$, solve for $kx$ first over the stretched interval, then divide by $k$; the interval must be scaled too.
- Check your calculator mode: degree answers in a radian question (or the reverse) lose all accuracy marks.
- If the question says "show that there are exactly two solutions", quote the sketch and the relevant symmetries.

## Common examiner mistakes

1. Giving only the principal value from a calculator (for example only $x=30^\circ$ for $\sin x=\frac12$). Correct: use symmetry to find the partner solution, $150^\circ$, then add periods.
2. Using the wrong symmetry: pairing $\sin x=\frac12$ with $360^\circ-30^\circ=330^\circ$. Correct: $\sin(180^\circ-x)=\sin x$ gives $150^\circ$.
3. Drawing the tangent graph with no asymptotes, or with asymptotes at $0^\circ,180^\circ$. Correct: asymptotes at $90^\circ+180^\circ n$.
4. Claiming the range of $\tan x$ is $[-1,1]$ or that it has a maximum. Correct: the range is all real numbers.
5. Confusing period and amplitude: saying $y=\sin2x$ has period $720^\circ$. Correct: period $=\frac{360^\circ}{2}=180^\circ$; the amplitude is still $1$.
6. Mixing degrees and radians in the same solution list. Correct: convert all solutions to the unit of the interval.
7. Missing a solution when $2x$ has been solved: forgetting to divide or to scale the interval. Correct: if $0\le x<360^\circ$, then $0\le2x<720^\circ$.
8. Writing $\cos^{-1}$ answers outside the principal range in a sketch: the calculator gives one value and symmetry gives the rest; do not reject valid solutions.

## Self-check quiz

1. State the range and period of $y=\cos x$ in radians.
2. Write the equations of the asymptotes of $y=\tan x$ for $0\le x\le360^\circ$.
3. Solve $\sin x=\frac{\sqrt2}{2}$ for $0\le x<360^\circ$.
4. Solve $\cos x=-\frac12$ for $0\le x<2\pi$, in exact form.
5. Solve $\tan x=\sqrt3$ for $0^\circ\le x\le360^\circ$.
6. Sketch $y=\sin2x$ for $0\le x\le360^\circ$ and state its period.
7. How many solutions does $\sin3x=\frac12$ have in $0^\circ\le x\le360^\circ$?
8. Explain why the sine graph is symmetric about $x=90^\circ$.

```youtube
id: VvcQOIsr6iU
title: Trigonometric Graphs
channel: Maths Genie
```

## Self-check answers

1. Range $-1\le y\le1$; period $2\pi$ radians (1 mark).
2. $x=90^\circ$ and $x=270^\circ$ (1 mark each).
3. Principal value $45^\circ$; second value $180^\circ-45^\circ=135^\circ$ (M1, A1). Solutions $45^\circ,135^\circ$.
4. Principal value $\cos^{-1}\left(-\frac12\right)=\frac{2\pi}{3}$ (M1); second value $2\pi-\frac{2\pi}{3}=\frac{4\pi}{3}$ (A1). Solutions $\frac{2\pi}{3},\frac{4\pi}{3}$.
5. Principal value $60^\circ$; add $180^\circ$ to get $240^\circ$ (M1, A1). Solutions $60^\circ,240^\circ$.
6. Graph is $y=\sin x$ compressed horizontally by factor $2$; period $=180^\circ$ (M1 for shape, A1 for period). Key points $(0,0),(45,1),(90,0),(135,-1),(180,0)$.
7. $3x$ runs over $0^\circ\le3x\le1080^\circ$, which is three full turns of sine; two solutions per turn, so 6 solutions (M1, A1).
8. $\sin(180^\circ-x)=\sin x$: angles at equal distances before and after $90^\circ$ have the same sine, so the curve is a mirror image in the vertical line $x=90^\circ$ (1 mark).
