**Specification:** OCR A Level Mathematics A H240 — 1.02z Models using algebra and functions (Algebra and functions).

## What you need to know

A **mathematical model** is a simplified description of a real situation using equations or graphs. In modelling questions you build a model, use it, then judge how good it is. The marks are in the assumptions, the interpretation and the criticism, not only in the algebra.

**Analogy:** a model is like a street map. It keeps the roads and the main turns and throws away the hills, the trees and the potholes. It is perfect for planning a route and useless for describing the scenery — the same map can be "good" for one job and "wrong" for another.

### The modelling cycle

1. **Real problem**: decide what you want to find (a cost, a population, a height).
2. **Assumptions**: list what you are ignoring or taking as constant (no air resistance, constant rate, steady population).
3. **Model**: write a function or equation that fits the assumptions.
4. **Solve**: use calculus, algebra or a graph to answer the question.
5. **Interpret**: translate the number back into the real situation, with units and context.
6. **Check and refine**: compare with data, notice where the model breaks down, suggest a better one.

### Families of functions used as models

| Model | Typical rule | What each symbol means | Shape and use |
| --- | --- | --- | --- |
| Linear | $y=mx+c$ | $m$ = rate, $c$ = starting value | Constant growth; suitable only over a short range |
| Quadratic | $y=ax^2+bx+c$ | $a$ = curvature | Falling or rising objects, area or revenue, optimum via vertex |
| Proportional | $y=kx^n$ | $k$ = constant of proportionality | Planar or volume scaling; $y\propto x^2$ or $y\propto x^3$ |
| Inverse | $y=k/x$ | $k$ = constant | Rate against time, gas pressure against volume |
| Exponential | $y=Ae^{kt}$ | $A$ = start, $k$ = rate constant; $k>0$ growth, $k<0$ decay | Population growth, cooling, radioactive decay |
| Trigonometric | $y=A\sin(bt)+c$ | $A$ = amplitude, $b$ sets period, $c$ = centre line | Tides, seasonal cycles, repeating motion |

Rules for the constants:

- In $y=Ae^{kt}$, $A$ is the value at $t=0$; $k$ is the **continuous rate**: the value grows by factor $e^k$ per unit time. Doubling time is $t=\frac{\ln 2}{k}$.
- In $y=A\sin(bt)+c$, the maximum is $c+A$, the minimum is $c-A$, and the period is $\frac{360^\circ}{b}$ (or $\frac{2\pi}{b}$ radians).
- In $y=ax^2+bx+c$, the vertex is at $x=-\frac{b}{2a}$ and gives the maximum or minimum of the model.
- Proportional statements: "$y$ is inversely proportional to $x$" means $y=\frac{k}{x}$; "$y$ is proportional to $x^2$" means $y=kx^2$.

### Interpreting and evaluating

Every model has a **domain** where it makes sense. Time $t \ge 0$; a length must be positive; a population cannot be negative. Check the model at the edge of that domain: the exponential population model eventually predicts impossibly large numbers, because it ignores food, space and disease. A quadratic model of a thrown ball with no air resistance breaks down when the real ball falls slower than the model.

Good evaluations say:

- **what was assumed** (e.g. constant speed, no air resistance, uniform acceleration);
- **what evidence** supports or contradicts the model (data, given points, the question's own comments);
- **what happens outside the valid range** (extrapolation is risky);
- **a refinement** (add a term, split into intervals, use a different function).

Interpreting a coefficient means saying what it means **in context**: for $C=12n+40$, the gradient 12 is the cost per extra item and 40 is the fixed cost.

## Key terms

| Term | Meaning |
| --- | --- |
| Model | A simplified mathematical description of a real situation |
| Assumption | Something taken as true to make the model simple |
| Variable | A quantity that can change, e.g. time $t$ or population $P$ |
| Parameter | A constant in the model fixed by data, e.g. $k$ in $P=Ae^{kt}$ |
| Domain of a model | The values of the input for which the model makes sense |
| Extrapolation | Using the model outside the data range |
| Proportionality constant | The $k$ in $y=kx$ or $y=kx^n$ |
| Vertex | The turning point of a quadratic model |
| Asymptote | A limiting value the model approaches (e.g. $y\to 0$) |
| Exponential growth | Increase by a constant factor per unit time, $y=Ae^{kt}$, $k>0$ |
| Exponential decay | Decrease by a constant factor per unit time, $k<0$ |
| Refinement | A change that improves the model's fit to reality |

## Worked examples

### Example 1: exponential population model (5 marks)

A population is modelled by $P(t)=100e^{0.2t}$, where $t$ is in years.

(a) Find the population after 5 years. (b) Find the time until the population reaches 500, to 3 significant figures.

1. $P(5)=100e^{1.0}=100\times2.71828\approx272$ (M1, A1).
2. Set $100e^{0.2t}=500$, so $e^{0.2t}=5$ (M1).
3. Take logs: $0.2t=\ln 5=1.6094$ (M1).
4. $t=\frac{1.6094}{0.2}=8.05$ years (3 s.f.) (A1).

### Example 2: quadratic model and its maximum (4 marks)

A company models its revenue (in thousands of pounds) from selling $x$ thousand items by $R(x)=-20x^2+400x$.

(a) Find the value of $x$ that maximises revenue. (b) Find the maximum revenue.

1. The graph is a downward parabola, so the maximum is at the vertex: $x=-\frac{b}{2a}=-\frac{400}{2(-20)}=10$ (M1, A1).
2. So 10 thousand items give the maximum (A1).
3. $R(10)=-20(100)+400(10)=2000$, i.e. 2000 thousand pounds = £2,000,000 (A1).

### Example 3: critiquing a model (4 marks)

A student models the height of a ball thrown upward with $h=30t-5t^2$ metres, where $t$ is in seconds.

(a) Find the maximum height. (b) Give two limitations of the model.

1. Complete the square or use the vertex: $h=-5(t-3)^2+45$, so maximum height 45 m at $t=3$ s (M1, A1).
2. Limitation: the model ignores air resistance, so the real ball rises less high and lands differently (B1).
3. Limitation: it treats $g$ as exactly 10 m/s² and the ball as a particle with the thrower at ground level; it is unrealistic after the ball hits the ground (B1).

### Example 4: trigonometric tide model (4 marks)

The depth of water in a harbour is modelled by $d(t)=3+2\sin(30t)^\circ$ for $t$ in hours after midnight.

(a) State the maximum depth and the time it first occurs. (b) Explain why the model is valid only for a limited time.

1. Maximum of $\sin$ is 1, so maximum depth $=3+2=5$ m (B1).
2. $\sin(30t)=1$ when $30t=90$, so $t=3$ hours (A1).
3. The period is $\frac{360}{30}=12$ hours, matching a tidal cycle, but real tides change with the lunar and solar cycles, so the model becomes inaccurate after days or weeks (B1, B1).

## Exam technique and mark-scheme wording

- "State one assumption made by the model" expects the assumption **in the model's own terms**: e.g. "air resistance is ignored", "the rate stays constant", "population has no limit".
- "Interpret" asks for a full sentence with units and context: "125" alone earns no mark; "the cost per extra unit is £12" does.
- "Criticise the model" / "Give reasons why the model may not be accurate": give one limitation and say **why** it matters, not just "it is not realistic".
- Use "the model predicts…" and "the actual value would be lower because…" — the comparison is where AO3 marks come from.
- Solve $e^{kt}=c$: isolate the exponential, take $\ln$ of both sides, and show $\ln$ not $\log_{10}$.
- Quadratics: completing the square shows the maximum or minimum and reads off the coordinates in one step; mark the vertex and check whether the domain includes it.
- Check whether the question wants the exact form ($\ln 2$), decimals (3 s.f.), or a whole number of items. Round sensibly in the context and say if the model needs rounding.

## Common examiner mistakes

1. Giving the value of a parameter with no interpretation: "12" instead of "£12 per item". Correct: interpret in context.
2. Assuming exponential growth continues forever. Correct: real growth is limited; say that the curve becomes unrealistic.
3. Using $x=0$ or a negative time as a valid answer when the context requires $t>0$ or $x>0$.
4. Confusing amplitude and the centre value in $y=c+A\sin(bt)$: maximum is $c+A$, not $A$.
5. Solving $e^{0.2t}=5$ as $t=\frac{e^5}{0.2}$ or using $\log_{10}$ carelessly. Correct: $t=\frac{\ln 5}{0.2}$.
6. Stating a limitation like "it is only a prediction" without naming what is ignored.
7. Saying a model is "wrong" without saying for which values or why — say the domain where it fails.

## Self-check quiz

1. The cost of producing $n$ items is $C=8n+150$ pounds. Interpret the gradient and the constant in context.
2. A model for a population is $P=Ae^{kt}$. Given $P=200$ at $t=0$ and the population doubles every 10 years, find $k$ (3 s.f.).
3. Find the maximum of $y=-3x^2+12x-5$, and state the value of $x$ at the maximum.
4. The height of a ball is $h=20t-5t^2$ m. Find the maximum height and the time it hits the ground.
5. A wave model is $y=4\sin(60t)^\circ$. State the amplitude, period and range.
6. Give one assumption and one limitation of a quadratic model for the braking distance of a car.
7. The depth of a river is modelled by $d=1.5e^{-0.05t}$ metres $t$ years after 2020. Predict the depth in 2025 and say why the model cannot hold forever.

```youtube
id: BLbR0SWFqdw
title: A-Level Maths: B11-00 Introduction to Modelling
channel: TLMaths
```

## Self-check answers

1. Gradient 8: each item adds £8 to the cost (1 mark); constant 150: fixed cost when $n=0$ is £150 (1 mark).
2. $A=200$ (from $t=0$) (1 mark); doubling: $e^{10k}=2$ (M1); $k=\frac{\ln 2}{10}=0.0693$ (3 s.f.) (A1).
3. Vertex at $x=-\frac{12}{2(-3)}=2$ (M1); $y=-3(4)+12(2)-5=7$ (A1): maximum 7 at $x=2$ (A1).
4. $h=-5(t-2)^2+20$: maximum 20 m at $t=2$ s (M1, A1); $h=0$ when $t(20-5t)=0$, so $t=4$ s (A1).
5. Amplitude 4, period $\frac{360}{60}=6$ (or in seconds if $t$ is in seconds), range $-4 \le y \le 4$ (3 marks).
6. Assumption: braking force and road conditions are constant (1 mark). Limitation: real braking distance increases with speed and depends on reaction time, weather and tyre grip; the quadratic might fit only one type of road (1 mark).
7. $d=1.5e^{-0.05(5)}=1.5e^{-0.25}\approx1.17$ m (M1, A1); the model tends to 0 m, so it predicts the river vanishing, which is unrealistic because it ignores rain and inflow (1 mark).
