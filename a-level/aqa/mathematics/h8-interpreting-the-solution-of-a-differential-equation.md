**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, H8.

## What you need to know

**Analogy:** a differential equation is like a speed-limit sign and its solution is the journey map. The sign tells you how fast the car is allowed to change position; the map tells you where the car is at each time. Interpreting the solution means reading the map in real words: where the car starts, how fast it goes, and where it is heading.

### 1. From equation to meaning

A differential equation such as $\frac{dP}{dt}=0.4P$ gives a **rate of change**: the amount of change per unit of time. Its solution, such as $P=500\mathrm{e}^{0.4t}$, gives the **quantity itself** at any time $t$.

To interpret a solution, ask four questions:

1. What are the variables, and what are their units?
2. What does the value at $t=0$ tell you? (the initial value)
3. What does each constant multiply or control? (a rate, a proportion, a starting amount)
4. What happens as $t$ becomes large? (growth, decay, or a limiting value)

### 2. Exponential growth and decay solutions

The two standard first-order models are:

- **Growth:** $\frac{dP}{dt}=kP$ with $k>0$ gives $P=P_0\mathrm{e}^{kt}$.
- **Decay:** $\frac{dP}{dt}=-kP$ with $k>0$ gives $P=P_0\mathrm{e}^{-kt}$.

Here $P_0$ is the initial value, and $k$ is the **growth constant** or **decay constant**. Its units are "per unit time", for example per hour. The rate of change is proportional to the current value: the bigger $P$ is, the faster it grows or falls.

For decay, the **half-life** is the time for the quantity to halve: $t=\frac{\ln 2}{k}$. For growth, the **doubling time** is the same expression $\frac{\ln 2}{k}$.

### 3. Limited growth and limiting values

Not every model grows forever. Consider the cooling model

$$\frac{d\theta}{dt}=-k(\theta-\theta_s),$$

where $\theta$ is the temperature of an object, $\theta_s$ is the surrounding (ambient) temperature and $k>0$. Solving by separating variables gives

$$\theta=\theta_s+(\theta_0-\theta_s)\mathrm{e}^{-kt}.$$

Read it in three parts: $\theta_s$ is the long-term value; $\theta_0-\theta_s$ is the initial **excess** temperature; and $\mathrm{e}^{-kt}$ shrinks to $0$ as $t$ grows. So the object cools towards the surrounding temperature but never drops below it. The same shape appears in Newton's law of cooling questions.

### 4. Terminal velocity

For a particle falling with air resistance, a common model is

$$\frac{dv}{dt}=g-kv,$$

where $v$ is the speed (m s$^{-1}$), $t$ is time (s) and $g=9.8$ m s$^{-2}$. Solving gives $v=\frac{g}{k}\left(1-\mathrm{e}^{-kt}\right)$. The value $\frac{g}{k}$ is the **terminal velocity**: it is where $\frac{dv}{dt}=0$, so the speed stops changing. You can find it directly by setting the acceleration to zero.

### 5. Verifying and reading a solution

If you are given a solution, check it in two steps:

1. Differentiate it and substitute into the differential equation to show the two sides agree.
2. Substitute the initial condition to show the constant is right.

Then read off the meaning: the coefficient in front is the initial value; the number multiplying $t$ in the exponent is the rate constant; a term added outside the exponential is the long-term value.

### 6. Commenting on a model

A model is rarely exact, so interpretation should include a limitation and, where possible, a refinement. Typical points:

- A population cannot grow or decay at a fixed percentage forever: food, space and disease change the rate.
- Cooling stops at room temperature; the model already builds in the limit $\theta_s$.
- Air resistance is not usually proportional to speed over the whole journey; the constant $k$ is a simplification.
- The model says nothing about measurement error or random variation in the data.

## Key terms

| Term | Meaning |
| --- | --- |
| Differential equation | An equation containing a derivative; it gives a rule for a rate of change. |
| Solution | A function that satisfies the differential equation. |
| Interpretation | A statement in the context of the problem of what a term, constant or limit means. |
| Initial value | The value of the quantity when $t=0$, for example $P_0$ in $P=P_0\mathrm{e}^{kt}$. |
| Growth constant | The positive constant $k$ in $\frac{dP}{dt}=kP$; units "per unit time". |
| Decay constant | The positive constant $k$ in $\frac{dP}{dt}=-kP$; units "per unit time". |
| Half-life | The time for a decaying quantity to fall to half its value, $\frac{\ln 2}{k}$. |
| Doubling time | The time for a growing quantity to double, $\frac{\ln 2}{k}$. |
| Ambient temperature | The temperature of the surroundings in a cooling model, the long-term value $\theta_s$. |
| Limiting value | The value the solution approaches as $t$ becomes very large. |
| Terminal velocity | The speed at which acceleration is zero for a falling body with resistance, $\frac{g}{k}$. |
| Steady state | A situation where the rate of change is zero, so the quantity stays constant. |
| Validity | Whether a model or its prediction still describes the real situation. |
| Excess temperature | The difference between an object's temperature and its surroundings, $\theta-\theta_s$. |

## Worked examples

### Example 1: a growing population (5 marks)

The number of bacteria $P$ in a dish after $t$ hours is modelled by $P=500\mathrm{e}^{0.4t}$. State what $500$ represents. Find the number of bacteria after 3 hours, and the rate at which the population is growing at that moment.

Solution: $500$ is the initial number of bacteria, when $t=0$ (B1). At $t=3$: $P=500\mathrm{e}^{1.2}=500\times3.3201=1660$ bacteria, to 3 s.f. (M1 A1). Differentiating: $\frac{dP}{dt}=0.4\times500\mathrm{e}^{0.4t}=0.4P$ (M1), so at $t=3$ the rate is $0.4\times1660=664$ bacteria per hour (A1).

### Example 2: cooling towards room temperature (5 marks)

The temperature $\theta$ °C of a metal block after $t$ minutes is $\theta=20+70\mathrm{e}^{-0.05t}$. State the initial temperature and the temperature of the surroundings. Find the time for the block to cool to $30$ °C.

Solution: At $t=0$, $\theta=20+70=90$ °C (B1). As $t$ grows, $\mathrm{e}^{-0.05t}\to0$, so $\theta\to20$ °C, the room temperature (B1). Set $\theta=30$: $70\mathrm{e}^{-0.05t}=10$ (M1), so $\mathrm{e}^{-0.05t}=\frac17$ and $-0.05t=\ln\frac17=-\ln 7$. Hence $t=\frac{\ln 7}{0.05}=38.9$ minutes, to 3 s.f. (M1 A1).

### Example 3: checking a solution (4 marks)

Show that $y=3\mathrm{e}^{-2x}$ is the solution of $\frac{dy}{dx}+2y=0$ with $y(0)=3$, and state what the constant $2$ means.

Solution: Differentiate: $\frac{dy}{dx}=-6\mathrm{e}^{-2x}$ (M1 A1). Then $\frac{dy}{dx}+2y=-6\mathrm{e}^{-2x}+2(3\mathrm{e}^{-2x})=0$ (A1). Also $y(0)=3\mathrm{e}^{0}=3$ (A1). The constant $2$ is the decay constant: $y$ decreases at a rate $2y$ per unit increase in $x$, so it decays by a factor $\mathrm{e}^{-2}$ for each unit of $x$.

### Example 4: terminal velocity of a falling particle (5 marks)

A particle falls from rest and its speed $v$ m s$^{-1}$ after $t$ seconds satisfies $\frac{dv}{dt}=9.8-2v$. Find the terminal speed. The solution is $v=4.9\left(1-\mathrm{e}^{-2t}\right)$; show that it fits the starting speed and interpret the solution.

Solution: Terminal speed is where $\frac{dv}{dt}=0$: $9.8-2v=0$, giving $v=4.9$ m s$^{-1}$ (M1 A1). Check the start: at $t=0$, $v=4.9(1-1)=0$, which matches "from rest" (B1). The term $\mathrm{e}^{-2t}$ tends to $0$ as $t$ grows, so $v\to4.9$ from below: the speed rises towards the terminal speed and never passes it (M1 A1).

## Exam technique and mark-scheme wording

- "Interpret" and "explain" questions want a **sentence in context with units**. "The initial population is 500 bacteria" earns the mark; "500 is the constant" does not.
- When asked for a rate, differentiate the solution and evaluate it. Mention the units of the rate, such as "bacteria per hour".
- For limiting values, write the reason: "as $t\to\infty$, $\mathrm{e}^{-kt}\to0$, so $\theta\to\theta_s$". The limit without the reason loses the explanation mark.
- For terminal speed, set the acceleration to zero and solve. That is the quickest route and earns the method mark.
- "Show that" solution questions need the derivative and the substitution shown in full.
- For comment questions (AO3), give one limitation and one refinement, and tie it to the context: "the model assumes a constant decay rate; in practice food shortage slows the decay".
- Remember units of the rate constant: if $t$ is in hours, $k$ has units "per hour".
- Nothing is printed in the exam for 7357; know the standard solutions $P_0\mathrm{e}^{kt}$ and the cooling form.

## Common examiner mistakes

1. **Interpreting a constant as a rate.** In $P=500\mathrm{e}^{0.4t}$, $500$ is the initial number of bacteria, not the growth rate.
2. **Giving a number with no context.** "It is 20" earns nothing; "the surroundings are at 20 °C" earns the mark.
3. **Writing the wrong units for a rate constant.** If $t$ is in minutes, $k$ is per minute, not per hour.
4. **Stating a limit with no reason.** Show that $\mathrm{e}^{-kt}\to0$ as $t\to\infty$.
5. **Not checking the starting value.** Always substitute $t=0$ to confirm the initial condition.
6. **Confusing the order of magnitude of the limit.** In $\theta=20+70\mathrm{e}^{-0.05t}$, the limit is $20$ °C, not $70$ °C; $70$ is the initial excess.
7. **Giving no limitation for a model.** Comment questions expect a weakness or refinement in context.
8. **Dropping units.** Speeds, temperatures and populations need units in the answer.

## Self-check quiz

1. The number of fish in a lake after $t$ years is $N=800\mathrm{e}^{-0.2t}$. What does $800$ represent?
2. In question 1, what does the constant $0.2$ represent, and what are its units?
3. For $N=800\mathrm{e}^{-0.2t}$, find $N$ when $t=5$, to 3 significant figures.
4. A cup of tea has temperature $\theta=15+60\mathrm{e}^{-0.1t}$ °C after $t$ minutes. State the initial temperature and the room temperature.
5. Find the time for the tea in question 4 to reach $30$ °C, to 3 significant figures.
6. A parachutist's speed satisfies $\frac{dv}{dt}=9.8-0.5v$. Find the terminal speed.
7. Show that $y=4\mathrm{e}^{3x}$ satisfies $\frac{dy}{dx}=3y$ and $y(0)=4$.
8. Give one limitation of the model $N=800\mathrm{e}^{-0.2t}$ for the fish population.

```youtube
id: v66blKhKN4g
title: A-Level Maths: H8-01 Differential Equations: A Worded Example 1
channel: TLMaths
```

## Self-check answers

1. $800$ is the initial number of fish, when $t=0$. (1 mark)
2. $0.2$ is the decay constant: the population decreases at a rate $0.2N$ per year, with units "per year". (1 mark)
3. $N=800\mathrm{e}^{-1}=800\times0.3679=294$ fish, to 3 s.f. (2 marks)
4. Initial temperature: $15+60=75$ °C at $t=0$; room temperature: $15$ °C, the limit as $t\to\infty$. (2 marks)
5. $60\mathrm{e}^{-0.1t}=15$ gives $\mathrm{e}^{-0.1t}=0.25$, so $t=\frac{\ln 4}{0.1}=13.9$ minutes, to 3 s.f. (3 marks)
6. Terminal speed is where $\frac{dv}{dt}=0$: $9.8-0.5v=0$, so $v=19.6$ m s$^{-1}$. (2 marks)
7. $\frac{dy}{dx}=12\mathrm{e}^{3x}=3(4\mathrm{e}^{3x})=3y$, and $y(0)=4\mathrm{e}^{0}=4$. (2 marks)
8. The model assumes a constant percentage decay every year and predicts the population tends to zero but never quite reaches it; real populations are affected by food, disease and breeding limits, so the data may not fit for long periods. (1 mark)
