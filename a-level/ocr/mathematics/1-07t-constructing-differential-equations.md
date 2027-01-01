**Specification:** OCR A Level Mathematics A H240 — 1.07t Constructing differential equations (Differentiation).

## What you need to know

A **differential equation** is an equation that contains a derivative, such as $\frac{dV}{dt} = kV$. It describes how a quantity *changes*, not its value at one moment. **Constructing** a differential equation means turning a sentence about a rate of change into mathematics, using the derivative to stand for "rate of change".

**Analogy:** a differential equation is like a speedometer sentence. "The tank empties faster when it is fuller" tells you the rule, not the answer; written as a differential equation, $\frac{dV}{dt} = -kV$, it captures the whole process in one line, and everything else (how long it takes, when it is half full) can be worked out from that line.

### 1. The language of rate of change

- "Rate of change of $Q$ with respect to time $t$" is written $\frac{dQ}{dt}$.
- "The rate of change is proportional to $Q$" gives $\frac{dQ}{dt} = kQ$, where $k$ is the **constant of proportionality**.
- "Inversely proportional to $r$" gives $\frac{dQ}{dt} = \frac{k}{r}$.
- "Proportional to the square of $Q$" gives $\frac{dQ}{dt} = kQ^2$; "proportional to $\sqrt{Q}$" gives $\frac{dQ}{dt} = k\sqrt{Q}$.
- "Decreasing", "decay", "losing", "cooling" mean the rate is negative, so write a minus sign: for example $\frac{dm}{dt} = -km$ when the mass decreases.
- "Rate proportional to the difference from a fixed value $L$" gives $\frac{dQ}{dt} = k(L - Q)$ (increasing towards $L$) or $\frac{dQ}{dt} = -k(Q - L)$ (decreasing towards $L$). Both forms are valid, and they are equivalent after renaming constants.

### 2. Method for constructing a differential equation

1. Name the variables and their units: for example $V$ = volume in cm³, $t$ = time in s.
2. Write the left-hand side: the rate of change of the variable that is changing, for example $\frac{dV}{dt}$.
3. Translate the right-hand side: replace "is proportional to" with "$= k \times$" the quantity; use a minus sign if the quantity is decreasing.
4. Add any information about limits or equilibrium; for example growth towards a maximum $L$ gives the factor $(L - Q)$.
5. Use given data to find $k$ (and its units), and write the finished equation.
6. Check the statement against the equation: the sign, the variables and the units of $k$ should all make sense for the context.

### 3. Finding the constant from given data

The constant $k$ is found by substituting one known pair of values. Its **units** come from the equation: if $\frac{dV}{dt}$ is in cm³ s⁻¹ and $V$ in cm³, then $k$ has units s⁻¹. If $\frac{dr}{dt}$ is in m h⁻¹ and is inversely proportional to $r$ (m), then $k$ has units m² h⁻¹.

### 4. Interpreting a differential equation

- The **sign** of the derivative tells you whether the quantity is increasing or decreasing at that moment.
- The **size** of the derivative tells you the rate at that moment; for instance $\frac{dV}{dt} = kV$ means the bigger the volume, the faster it grows.
- An equation of the form $\frac{dy}{dt} = k y$ describes **exponential growth** ($k > 0$) or **exponential decay** ($k < 0$).
- An equation with a factor such as $(1 - P)$ or $(L - Q)$ describes change that slows down as the quantity approaches a limit.
- Initial conditions (such as "when $t = 0$, $P = 100$") are needed later to find the particular solution; at this stage you only need to write them down.

## Key terms

| Term | Meaning |
| --- | --- |
| Differential equation | Equation containing a derivative; connects the rate of change to the quantities in the model |
| Rate of change | How fast a quantity changes with respect to time, written $\frac{dQ}{dt}$ |
| Constant of proportionality | The constant $k$ linking a rate to the quantity it depends on |
| Proportional to | $\propto$; becomes "$= k$ times" the quantity |
| Inversely proportional to | Proportional to $1/$quantity |
| Variable | Quantity that changes, with units, e.g. $V$ (cm³) or $t$ (s) |
| Initial condition | Known value of the quantity at the start (e.g. at $t = 0$) |
| Exponential growth/decay | Model $\frac{dQ}{dt} = kQ$ with $k > 0$ for growth or $k < 0$ for decay |
| Limiting value | The value the quantity approaches as the derivative gets smaller |
| Modelling | Translating a real situation into mathematics with simplifying assumptions |

## Worked examples

### Example 1: proportional growth (3 marks)

A balloon's volume $V$ increases at a rate proportional to its volume. When $V = 200$ cm³, $\frac{dV}{dt} = 12$ cm³ s⁻¹. Write a differential equation for $V$.

1. "Rate proportional to volume": $\frac{dV}{dt} = kV$ (M1).
2. Substitute the data: $12 = k \times 200$, so $k = \frac{12}{200} = 0.06$ s⁻¹ (M1).
3. Hence $\frac{dV}{dt} = 0.06V$ with $V$ in cm³ and $t$ in s (A1). This is exponential growth with $k > 0$.

### Example 2: cooling (3 marks)

A cup of coffee at temperature $\theta$ °C cools in a room at $\theta_0$ °C. The rate of decrease of $\theta$ is proportional to the excess temperature above the room. Write a differential equation.

1. "Rate of decrease of $\theta$": left-hand side $-\frac{d\theta}{dt}$, or use $\frac{d\theta}{dt}$ with a minus sign on the right (M1).
2. "Proportional to the excess above the room": the excess is $\theta - \theta_0$ (M1).
3. So $\frac{d\theta}{dt} = -k(\theta - \theta_0)$, $k > 0$, with $t$ in minutes if $k$ is in min⁻¹ (A1).

### Example 3: inverse proportionality (3 marks)

The radius $r$ of an oil slick grows at a rate inversely proportional to $r$. When $r = 8$ m, $\frac{dr}{dt} = 0.05$ m h⁻¹. Write the differential equation and find the rate when $r = 10$ m.

1. $\frac{dr}{dt} = \frac{k}{r}$ (M1).
2. $0.05 = \frac{k}{8}$, so $k = 0.4$ m² h⁻¹ (M1). Hence $\frac{dr}{dt} = \frac{0.4}{r}$.
3. When $r = 10$: $\frac{dr}{dt} = \frac{0.4}{10} = 0.04$ m h⁻¹ (A1). The rate slows as the radius grows.

### Example 4: a limiting factor model (3 marks)

A population $P$ (in thousands) grows at a rate proportional to $P(1 - P)$ for $0 < P < 1$. Write a differential equation and explain what happens as $P$ approaches $1$.

1. "Rate proportional to $P(1 - P)$": $\frac{dP}{dt} = kP(1 - P)$, $k > 0$ (M1, A1).
2. When $P$ is close to $1$, $(1 - P)$ is close to zero, so $\frac{dP}{dt}$ becomes small and the growth slows (A1). $P = 1$ is a limiting (equilibrium) value.

### Example 5: reading a differential equation (2 marks)

A radioactive sample has mass $m$ grams at time $t$ years, with $\frac{dm}{dt} = -0.02\,m$. State what this tells you about the sample.

1. The negative sign shows the mass is decreasing (decay); the rate is proportional to the mass, so it halves in a constant time (exponential decay) (M1).
2. At a moment when $m = 50$ g, $\frac{dm}{dt} = -0.02 \times 50 = -1$ g per year, so it is losing 1 g per year at that instant (A1).

## Exam technique and mark-scheme wording

- "Write down a differential equation for …": the marks are for the derivative on the left, the constant $k$ and the correct function on the right, including any minus sign. Define your variables and units in words first.
- Use "$\frac{dV}{dt} = kV$" style notation; do not use "$\Delta V / \Delta t$" unless the question explicitly asks for a rate over an interval.
- If the question gives data, find $k$ and write the particular equation; keep units of $k$ consistent with the units in the question (cm³, s, minutes, hours).
- "Explain what the differential equation predicts": refer to the sign (increasing/decreasing) and to what happens as the variable gets large or small.
- When a phrase says "rate of decrease", it is safest to write the left side as $-\frac{dQ}{dt}$ or to put a minus sign on the right and say why; an answer with the wrong sign loses the accuracy mark.
- Allow equivalent forms of the right-hand side, such as $kP - kP^2$ for $kP(1-P)$; do not accept a missing $k$ or an upside-down proportion.
- AO3 marks come from interpreting the model in context and stating its assumptions or limitations (for example, the model may only hold for small $t$).

## Common examiner mistakes

1. Leaving out the minus sign for a decreasing quantity. Correct: write $\frac{dm}{dt} = -km$ for decay or loss.
2. Writing the proportionality the wrong way up, for example $\frac{dr}{dt} = kr$ when the rate is inversely proportional to $r$. Correct: $\frac{dr}{dt} = \frac{k}{r}$.
3. Using $\Delta Q / \Delta t$ for an instantaneous rate. Correct: use the derivative $\frac{dQ}{dt}$.
4. Forgetting to find $k$ when data are given, and leaving the answer as $\frac{dV}{dt} = kV$. Correct: substitute and state the value (and units) of $k$.
5. Using different time units in the rate and in the data (hours versus seconds). Correct: convert so the units match.
6. Writing $\frac{dV}{dt} = k$ when the rate is proportional to $V$. Correct: the constant alone is only for a constant rate.
7. Ignoring the limiting factor, for example writing $\frac{dP}{dt} = kP$ instead of $kP(1-P)$ when the statement says the growth slows as $P \to 1$. Correct: include the factor $(1-P)$.

## Self-check quiz

1. Write "the rate of change of $Q$ is proportional to $Q$" as a differential equation.
2. Write a differential equation for a mass $m$ decreasing at a rate proportional to $m$.
3. A quantity $y$ grows at a rate proportional to $\sqrt{y}$. Write the differential equation.
4. A tank's depth $h$ decreases at a rate proportional to $h$. Write the equation with a positive constant $k$.
5. In a model $\frac{dP}{dt} = 0.4P$ with $P$ in thousands and $t$ in years, what is $\frac{dP}{dt}$ when $P = 25$?
6. A volume grows with $\frac{dV}{dt} = kV$. Given $\frac{dV}{dt} = 9$ cm³ s⁻¹ when $V = 150$ cm³, find $k$.
7. Explain why $\frac{d\theta}{dt} = -k(\theta - 20)$ stops changing when $\theta = 20$.

```youtube
id: l8ij0oTW45E
title: Forming Differential Equations (Direct Proportion) : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\frac{dQ}{dt} = kQ$ (1 mark).
2. $\frac{dm}{dt} = -km$ with $k > 0$ (1 mark).
3. $\frac{dy}{dt} = k\sqrt{y}$ (1 mark).
4. $\frac{dh}{dt} = -kh$ with $k > 0$ (1 mark).
5. $\frac{dP}{dt} = 0.4 \times 25 = 10$ thousand per year (1 mark).
6. $9 = 150k$, so $k = 0.06$ s⁻¹ (1 mark).
7. When $\theta = 20$, $\theta - 20 = 0$, so $\frac{d\theta}{dt} = 0$: the coffee is at room temperature and has stopped cooling (1 mark).
