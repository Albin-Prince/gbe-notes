**Specification:** OCR A Level Mathematics A H240 — 1.05q Trigonometric functions in context (Trigonometry).

## What you need to know

Many real situations repeat in a regular cycle: tides rise and fall about twice a day, a Ferris wheel goes round and round, outdoor temperature rises and falls over a day, a pendulum swings. These are **periodic** and are modelled with sine or cosine functions of the form

$$y = A\sin(B(t - C)) + D \qquad \text{or} \qquad y = A\cos(B(t - C)) + D$$

where $t$ is time (or another input), $y$ is the quantity being modelled, $A$ is the **amplitude**, $B$ sets the **period**, $C$ is the **phase shift** and $D$ is the **vertical shift** (the midline value).

**Analogy:** a Ferris wheel turns at a steady rate. A passenger's height goes up and down in a smooth wave: the middle of the wheel is the midline $D$, the wheel's radius is the amplitude $A$, the time for one turn is the period, and where the passenger starts on the wheel is the phase shift $C$.

### 1. Reading a trigonometric model

For $y = A\sin(B(t - C)) + D$ (with $A, B > 0$ and angles in degrees):

| Feature | Value | How to find it |
| --- | --- | --- |
| Maximum | $A + D$ | amplitude plus midline |
| Minimum | $D - A$ | midline minus amplitude |
| Midline (mean) | $D$ | halfway between max and min |
| Amplitude | $A$ | half the difference between max and min |
| Period | $\frac{360^\circ}{B}$ | $360^\circ$ divided by the coefficient $B$ |
| First maximum (sine) | $t = C + \frac{90^\circ}{B}$ | sine peaks a quarter of a period after its start |
| First maximum (cosine) | $t = C$ | cosine peaks at the start of its cycle |

In radians replace $360^\circ$ by $2\pi$ and $90^\circ$ by $\frac{\pi}{2}$.

### 2. Building a model from data or a description

1. Find the maximum and minimum values from the data or the description.
2. Midline: $D = \frac{\text{max} + \text{min}}{2}$.
3. Amplitude: $A = \frac{\text{max} - \text{min}}{2}$ (positive).
4. Period: read the time for one complete cycle; then $B = \frac{360^\circ}{\text{period}}$ (or $B = \frac{2\pi}{\text{period}}$ in radians).
5. Choose sine or cosine: use cosine if a maximum occurs at $t = C$; use sine if a value equal to the midline is reached at $t = C$ and rising. Set $C$ to the time of the key point.
6. Write the model and check one data value by substitution.

### 3. Solving equations in context

1. Write the equation to solve, with units (for example $H = 6.5$ metres).
2. Solve for the trigonometric part: $\sin(B(t - C)) = k$ or $\cos(B(t - C)) = k$.
3. Find all solutions for $B(t - C)$ in the scaled interval.
4. Solve for $t$ and keep only values in the practical domain (for example $0 \le t \le 24$ hours).
5. Interpret each value in the context of the question, with units: "the depth is 6.5 m at 01:00 and at 05:00".

### 4. Interpreting and evaluating the model

- State what $A$, $D$ and the period mean in the context, with units.
- An inequality such as "when is the depth at least 6.5 m?" is solved by finding the $t$-values where the model equals 6.5 and choosing the part of the cycle above that value.
- **Limitations** to mention (AO3): the real quantity may not be perfectly sinusoidal; the period may change; weather, weekends or other factors add variation; the model ignores outliers; extrapolating far outside the data is unreliable.
- Assumptions to list: constant period, symmetric rise and fall, constant midline, no other effects.

## Key terms

| Term | Meaning |
| --- | --- |
| Periodic | Repeating in a regular cycle |
| Trigonometric model | A formula using sine or cosine to represent periodic behaviour |
| Amplitude | Half the difference between maximum and minimum; the $A$ in the model |
| Period | Time (or input) for one complete cycle |
| Midline | The average value about which the model oscillates; the vertical shift $D$ |
| Phase shift | Horizontal shift $C$ of the wave; where the cycle "starts" |
| Maximum, minimum | Largest and smallest values of the model ($D + A$, $D - A$) |
| Domain | The allowed set of input values in the context, e.g. $0 \le t \le 24$ |
| Model assumptions | Conditions assumed true, e.g. constant period and pure sine shape |
| Limitation | A way the model fails to match reality |
| Extrapolation | Using the model outside the data range; less reliable |
| Inequality | Statement such as $H \ge 6.5$; solved by finding boundary times |

## Worked examples

### Example 1: tidal depth (4 marks)

The depth of water in a harbour is modelled by $H = 5 + 3\sin(30t^\circ)$ metres, where $t$ is the number of hours after midnight, $0 \le t \le 12$. State the maximum depth, the minimum depth and the period. Find the times when the depth is at least 6.5 m.

1. Amplitude $3$, midline $5$: maximum $5 + 3 = 8$ m, minimum $5 - 3 = 2$ m (A1).
2. Period $= \frac{360^\circ}{30} = 12$ hours (A1).
3. Set $5 + 3\sin(30t^\circ) = 6.5$: $\sin(30t^\circ) = 0.5$ (M1).
4. In one cycle $0^\circ \le 30t \le 360^\circ$: $30t = 30^\circ$ or $150^\circ$, so $t = 1$ or $t = 5$. The depth is at least 6.5 m from $t = 1$ to $t = 5$, that is 01:00 to 05:00 (A1).

### Example 2: Ferris wheel height (4 marks)

A Ferris wheel passenger's height is $h = 30 + 25\sin(12t^\circ)$ metres, where $t$ is in seconds after the ride starts. State the maximum height and the period. Find the first two times at which the height is 40 m, to 3 significant figures.

1. Maximum height $30 + 25 = 55$ m; period $\frac{360^\circ}{12} = 30$ s (A1 each).
2. $30 + 25\sin(12t^\circ) = 40$ gives $\sin(12t^\circ) = 0.4$ (M1).
3. Principal value: $12t = 23.58^\circ$, so $t = 1.96$ s (A1). Second solution: $12t = 180^\circ - 23.58^\circ = 156.42^\circ$, so $t = 13.0$ s (A1).
4. Both lie in the first 30 s cycle: 1.96 s and 13.0 s (3 s.f.).

### Example 3: building a temperature model (4 marks)

The outdoor temperature $T$ °C is modelled by a sine or cosine function of time $t$ hours after midnight. The maximum is 22 °C at 14:00 and the minimum is 14 °C at 02:00. Find a suitable model.

1. Midline $D = \frac{22 + 14}{2} = 18$; amplitude $A = \frac{22 - 14}{2} = 4$ (M1).
2. Period $= 24$ h (from max to max), so $B = \frac{360^\circ}{24} = 15^\circ$ per hour (M1).
3. Use cosine because the maximum occurs at $t = 14$: $T = 18 + 4\cos(15(t - 14)^\circ)$ (A1).
4. Check at $t = 2$: $15(2 - 14) = -180^\circ$, $\cos(-180^\circ) = -1$, $T = 18 - 4 = 14$ °C, which matches the minimum (A1).

### Example 4: solving with the model (3 marks)

Using the model in Example 3, find the times in the day when the temperature is 20 °C according to the model.

1. $18 + 4\cos(15(t - 14)^\circ) = 20$, so $\cos(15(t - 14)^\circ) = 0.5$ (M1).
2. $15(t - 14) = \pm 60^\circ$ within one cycle, so $t - 14 = 4$ or $t - 14 = -4$ (M1).
3. $t = 18$ or $t = 10$; the model gives 20 °C at 10:00 and 18:00 (A1).

## Exam technique and mark-scheme wording

- "**State** the maximum/minimum/period": short answers, one mark each, no method needed but include units if the question gives units.
- "**Interpret the value of $A$**" or "**interpret $D$**": write in the context with units: "the wheel's radius is 25 m" or "the average daily temperature is 18 °C". Marks are lost for a bare number.
- "**Write down a model**": show the stages — $A$, $D$, $B$ from the period, then $C$ from the position of the maximum — to earn method marks.
- "**Using the model**, find..." means substitute and solve; give answers in the practical domain and in context ("at 01:00 and 05:00").
- "**Criticise the model**" or "**state two limitations**": give specific reasons tied to the situation (weather changes, not perfectly sinusoidal, period may drift), not vague statements.
- "**Give answers in radians**" or a period involving $\pi$ means use $B = \frac{2\pi}{\text{period}}$.
- For "**when is ... at least ...**", find boundary times then state the interval between them inside one cycle; do not give single times only.
- AO3 marks reward linking the mathematics to the context: units, meaning of parameters, sensible rounding (e.g. times to the nearest minute).

## Common examiner mistakes

1. Giving only the amplitude as the maximum. Correct: maximum $= D + A$ (for example $5 + 3 = 8$ m, not 3 m).
2. Computing the period as $360^\circ \times B$ instead of $\frac{360^\circ}{B}$. Correct: period $= \frac{360^\circ}{B}$ for degrees.
3. Using sine instead of cosine (or the wrong sign of $C$) when the maximum is at $t = C$. Correct: a cosine peaks at $t = C$; a sine reaches the midline at $t = C$ and rises.
4. Forgetting to restrict answers to the practical domain (for example giving a time of 25 hours in a 24-hour day). Correct: state the domain and keep only valid times.
5. Mixing degrees and radians (for example $B = 15$ with a period in radians). Correct: match $B$ to the angle unit.
6. Giving a time as a decimal hour without converting to a clock time when asked, or rounding to an unrealistic accuracy (e.g. 1.960384 h). Correct: give times sensibly, e.g. 01:00 or 2.14 h.
7. Treating a model as exact real-world truth and ignoring weather or day-to-day variation. Correct: state assumptions and limitations.
8. Missing the second solution of $\sin$ or $\cos$ in the cycle and so missing part of the interval. Correct: find both values in the cycle, then interpret.

## Self-check quiz

1. For $y = 7 + 4\sin(20t^\circ)$, state the maximum, minimum, amplitude and period.
2. A wave has amplitude 6, midline 10 and period 12 hours, with a maximum at $t = 3$. Write a cosine model.
3. The depth of water is $H = 4 + 2.5\sin(30t^\circ)$ metres, $t$ hours after midnight. Find the times when the depth is 6.25 m, to the nearest minute.
4. Explain why a trigonometric function is a suitable model for the tide.
5. For $T = 15 + 8\sin(15(t - 8)^\circ)$, where $t$ is hours after midnight, state the maximum and minimum temperatures and the time of the first maximum.
6. Using $h = 30 + 25\sin(12t^\circ)$, find the first two times at which $h = 40$ m, to 3 s.f.
7. Give two limitations of a sinusoidal model for outdoor temperature.
8. Explain why the domain of a model should be restricted in a real context.

```youtube
id: 2c4-PvymsHM
title: A level Edexcel June 2022 Paper 2 Q9 - Trigonometric functions - Modelling | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. Maximum $11$, minimum $3$, amplitude $4$, period $\frac{360^\circ}{20} = 18$ (units of $t$) (2 marks).
2. $y = 10 + 6\cos(30(t - 3)^\circ)$ (since $B = \frac{360^\circ}{12} = 30$) (2 marks).
3. $4 + 2.5\sin(30t^\circ) = 6.25 \Rightarrow \sin(30t^\circ) = 0.9$ (1 mark); $30t = 64.16^\circ$ or $115.84^\circ$, so $t = 2.139$ or $3.861$ hours (1 mark), i.e. about 02:08 and 03:52 (1 mark).
4. Tides repeat regularly with a roughly constant period (about 12 hours per cycle) and rise and fall smoothly, which matches the shape of a sine curve (2 marks).
5. Maximum $23$ °C, minimum $7$ °C; the maximum occurs when $\sin(15(t - 8)) = 1$, i.e. $15(t - 8) = 90$, so $t - 8 = 6$ and $t = 14$, i.e. 14:00 (2 marks).
6. $\sin(12t^\circ) = 0.4$ gives $12t = 23.58^\circ$ or $156.42^\circ$, so $t = 1.96$ s or $13.0$ s (3 marks).
7. Real temperature is not perfectly sinusoidal; weather fronts change the pattern; the mean and amplitude vary from day to day; the model ignores seasonal change (any two specific points) (2 marks).
8. Because the model was built for a particular range (e.g. one day or one cycle); outside it the pattern may change and extrapolation is unreliable, and some values (e.g. negative time or depth) have no physical meaning (1 mark).
