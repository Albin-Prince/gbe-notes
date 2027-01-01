**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, G6.

## What you need to know

**Analogy:** a differential equation is a sentence about how fast something changes, written in the language of calculus. "The more people there are, the faster the number grows" becomes "the rate of change of $P$ is proportional to $P$", which is the equation $\frac{dP}{dt}=kP$.

### 1. What a differential equation is

A **differential equation** (DE) is an equation that contains a derivative, such as $\frac{dy}{dx}$ or $\frac{dP}{dt}$. It describes how a quantity changes, not just its value. In AQA 7357 you must:

- **construct** a DE from a statement in words (this note, G6);
- **verify** that a given function satisfies a DE by differentiating and substituting;
- **solve** simple separable DEs later in H7–H8.

### 2. Translating words into derivatives

Start by naming the variables. Let $t$ be time, or $x$ the input, and let the quantity be $y$, $P$, $V$, $\theta$ and so on.

| Words in the question | Mathematics |
| --- | --- |
| rate of change of $P$ | $\frac{dP}{dt}$ |
| rate of increase of $P$ | $\frac{dP}{dt}$, and the right side is positive |
| rate of decrease of $P$ | $-\frac{dP}{dt}$ or a minus sign on the right |
| is proportional to $Q$ | $=kQ$, where $k$ is a positive constant |
| is inversely proportional to $Q$ | $=\frac{k}{Q}$ |
| per unit time, per minute, per year | the derivative is with respect to $t$ |
| the difference between $\theta$ and $20$ | $\theta-20$ (or $20-\theta$) |

Key points:
- "Proportional to" always introduces a **constant of proportionality** $k$; state $k>0$ and explain what it represents.
- A **rate of decrease** can be written in two equivalent ways: $-\frac{dP}{dt}=kP$ or $\frac{dP}{dt}=-kP$.
- Give any **initial condition** as well, for example "$P=100$ when $t=0$", written $P(0)=100$.

### 3. Common sources of differential equations

- **Population or money:** "the rate of increase of $P$ is proportional to $P$" gives $\frac{dP}{dt}=kP$.
- **Cooling (Newton's law of cooling):** "the rate of decrease of the temperature $\theta$ is proportional to the excess over room temperature $T_0$" gives $\frac{d\theta}{dt}=-k(\theta-T_0)$.
- **Radioactive decay:** the rate of decrease of mass is proportional to the mass, $\frac{dm}{dt}=-km$.
- **Limited growth:** "the rate of increase of $x$ is proportional to $x$ and to $(N-x)$" gives $\frac{dx}{dt}=kx(N-x)$.
- **A shrinking or growing shape:** use the chain rule. For a sphere of radius $r$, volume $V=\frac43\pi r^3$ and surface area $A=4\pi r^2$. If the volume falls at a rate proportional to the surface area, then $\frac{dV}{dt}=-kA$. Since $\frac{dV}{dt}=\frac{dV}{dr}\frac{dr}{dt}=4\pi r^2\frac{dr}{dt}$, this becomes $4\pi r^2\frac{dr}{dt}=-k(4\pi r^2)$, so $\frac{dr}{dt}=-k$.
- **Kinematics:** velocity $v=\frac{ds}{dt}$ and acceleration $a=\frac{dv}{dt}=\frac{d^2s}{dt^2}$. "The acceleration is proportional to the velocity" gives $\frac{dv}{dt}=kv$; "air resistance gives a deceleration proportional to $v^2$" gives $\frac{dv}{dt}=-kv^2$.
- **Newton's second law:** $F=m\frac{dv}{dt}$ when $F$ is the resultant force.

### 4. Method for constructing a differential equation

1. Define every variable with its units, for example "$t$ = time in seconds".
2. Write the word statement in symbols: replace "rate of change of $y$" by $\frac{dy}{dt}$.
3. Replace "proportional to" by $k$ times the quantity, with $k>0$.
4. Decide the sign: increasing terms are positive, decreasing terms are negative.
5. Use the chain rule if the rate given is not the rate you need.
6. Write down any initial or boundary condition from the question.
7. Check the units and say what $k$ means.

### 5. Verifying a solution

To show that a given function satisfies a DE, differentiate it and substitute both sides:

- For $y=Ae^{2x}$: $\frac{dy}{dx}=2Ae^{2x}=2y$, so it satisfies $\frac{dy}{dx}=2y$ for any constant $A$.
- For $y=x^2+5$: $\frac{dy}{dx}=2x$, which is not $2y$, so it does not satisfy $\frac{dy}{dx}=2y$.

A **particular solution** also satisfies the initial condition; the constant is chosen to match it.

Most DEs in this note cannot be solved with the methods you have met so far. Solving them is in H7–H8 with the separation of variables method.

## Key terms

| Term | Meaning |
| --- | --- |
| Differential equation | An equation containing a derivative, describing a rate of change |
| Rate of change | How fast a quantity changes with respect to the variable, e.g. $\frac{dP}{dt}$ |
| Proportional | Changing by a constant multiple: $y\propto Q$ means $y=kQ$ |
| Constant of proportionality | The constant $k$ linking two proportional quantities |
| Excess temperature | The difference $\theta-T_0$ between a body and its surroundings |
| Initial condition | The value of the quantity when $t=0$, e.g. $P=100$ at $t=0$ |
| First-order | A DE with only the first derivative $\frac{dy}{dx}$ |
| Second-order | A DE that also contains $\frac{d^2y}{dx^2}$ |
| Solution | A function that satisfies the DE when substituted |
| Particular solution | A solution that also meets the given initial condition |
| Chain rule | $\frac{dV}{dt}=\frac{dV}{dr}\frac{dr}{dt}$, used when the rate given is for another variable |
| Modelling assumption | A simplification, e.g. no resistance or constant temperature, stated when forming the model |

## Worked examples

### Example 1: cooling model (3 marks)

A cup of coffee has temperature $\theta^{\circ}$C in a room of temperature $20^{\circ}$C. The rate of decrease of $\theta$ is proportional to the difference between $\theta$ and the room temperature. Write a differential equation for $\theta$ and state what its constant means.

Solution: the rate of decrease of $\theta$ is $-\frac{d\theta}{dt}$ (M1). The difference is $\theta-20$, so the proportional relationship gives $-\frac{d\theta}{dt}=k(\theta-20)$, i.e. $\frac{d\theta}{dt}=-k(\theta-20)$ with $k>0$ (M1). Here $k$ measures how quickly the coffee approaches room temperature; a larger $k$ means faster cooling (A1).

### Example 2: verifying a solution (3 marks)

A population $P$ satisfies $\frac{dP}{dt}=kP$, where $k$ is a constant. Show that $P=P_0\mathrm{e}^{kt}$, where $P_0$ is a constant, satisfies the equation and that $P(0)=P_0$.

Solution: differentiate: $\frac{dP}{dt}=kP_0\mathrm{e}^{kt}$ (M1). This equals $kP$ because $P=P_0\mathrm{e}^{kt}$ (A1). At $t=0$, $P=P_0\mathrm{e}^0=P_0$ (A1).

### Example 3: a shrinking sphere (5 marks)

A spherical balloon deflates so that its volume $V$ decreases at a rate proportional to its surface area $A$. The volume and surface area are $V=\frac43\pi r^3$ and $A=4\pi r^2$. Show that the radius decreases at a constant rate.

Solution: the statement gives $\frac{dV}{dt}=-kA$ with $k>0$ (M1). Differentiate $V$ with respect to $r$: $\frac{dV}{dr}=4\pi r^2$ (M1). By the chain rule, $\frac{dV}{dt}=\frac{dV}{dr}\frac{dr}{dt}=4\pi r^2\frac{dr}{dt}$ (M1). So $4\pi r^2\frac{dr}{dt}=-k(4\pi r^2)$ (A1). Since $r>0$, divide by $4\pi r^2$: $\frac{dr}{dt}=-k$. The rate of change of the radius is constant (A1).

### Example 4: limited growth and initial condition (3 marks)

In a reaction the amount $x$ of product forms so that its rate of increase is proportional to $x(500-x)$. When $t=0$, $x=10$. Write a differential equation and initial condition for $x$.

Solution: the rate of increase is $\frac{dx}{dt}$ (M1). Proportional to $x(500-x)$ gives $\frac{dx}{dt}=kx(500-x)$ with $k>0$ (M1). The initial condition is $x=10$ when $t=0$ (A1).

## Exam technique and mark-scheme wording

- Write a short sentence defining each variable before the equation: "Let $V$ be the volume in cm$^3$ and $t$ the time in seconds". It earns a mark and keeps units clear.
- State "$k>0$ is a constant" after writing a proportional DE. The word "positive" or "$k>0$" earns the accuracy mark in many mark schemes.
- For "rate of decrease", write either $-\frac{d\theta}{dt}=k(\theta-20)$ or $\frac{d\theta}{dt}=-k(\theta-20)$, but not both minus signs on the same side twice.
- When a question says "show that", the direction is given: start from the stated law, use the chain rule, and arrive at the given result; do not assume the result.
- Do not confuse "per minute" (divide by minutes) with "per minute per minute" (a second derivative).
- The formulae needed here (chain rule, $V=\frac43\pi r^3$, $A=4\pi r^2$) are not all given: recall the chain rule and the sphere formulae.

## Common examiner mistakes

1. Writing "proportional to" as $=k+Q$ or $=k^Q$ instead of $=kQ$.
2. Leaving the sign wrong for a decreasing quantity: a rate of decrease proportional to $y$ is $\frac{dy}{dt}=-ky$, not $\frac{dy}{dt}=ky$.
3. Forgetting to include the constant $k$ and writing $\frac{dP}{dt}=P$, which describes a fixed rate and not a proportional one.
4. Using $\frac{dV}{dt}$ for the rate of change of the radius instead of $\frac{dr}{dt}$, or missing the chain rule $\frac{dV}{dt}=\frac{dV}{dr}\frac{dr}{dt}$.
5. Omitting the initial condition when the question gives one.
6. Using $x$ as the time variable when the rate is with respect to time; choose a letter for time and keep it.
7. Believing a function satisfies a DE without differentiating and substituting; a statement such as "$y=x^2$ satisfies $\frac{dy}{dx}=2y$" must be checked, and here it fails.

## Self-check quiz

1. Write a differential equation for: "the rate of increase of a population $P$ is proportional to $P$".
2. A radioactive mass $m$ decreases at a rate proportional to $m$. Write a differential equation for $m$.
3. The temperature $\theta$ of a body cools in surroundings at $15^{\circ}$C. The rate of decrease of $\theta$ is proportional to the excess temperature. Write a differential equation.
4. Write a differential equation for: "the rate of increase of $x$ is proportional to $x(200-x)$", given $x=5$ when $t=0$.
5. Show that $y=5\mathrm{e}^{3x}$ satisfies $\frac{dy}{dx}=3y$.
6. A particle moves with velocity $v$ and acceleration proportional to $v^2$, acting against the motion. Write a differential equation for $v$.
7. Write down $v$ and $a$ in terms of the displacement $s$ and time $t$.
8. A cube of side $x$ has volume $V=x^3$. Its volume decreases at a rate proportional to its surface area $A=6x^2$. Show that $\frac{dx}{dt}$ is constant.

```youtube
id: EtWKWmEqNe8
title: A-Level Maths: G6-02 Differential Equations: Examples of Forming DEs
channel: TLMaths
```

## Self-check answers

1. $\frac{dP}{dt}=kP$ with $k>0$ a constant. (1 mark)
2. $\frac{dm}{dt}=-km$ with $k>0$. (1 mark)
3. $\frac{d\theta}{dt}=-k(\theta-15)$ with $k>0$. (1 mark)
4. $\frac{dx}{dt}=kx(200-x)$ with $k>0$, and $x=5$ when $t=0$. (2 marks)
5. $\frac{dy}{dx}=15\mathrm{e}^{3x}=3(5\mathrm{e}^{3x})=3y$. (1 mark)
6. $\frac{dv}{dt}=-kv^2$ with $k>0$. (1 mark)
7. $v=\frac{ds}{dt}$ and $a=\frac{dv}{dt}=\frac{d^2s}{dt^2}$. (1 mark)
8. $\frac{dV}{dt}=-kA$ and $\frac{dV}{dx}=3x^2$, so by the chain rule $3x^2\frac{dx}{dt}=-k(6x^2)$; dividing by $3x^2$ gives $\frac{dx}{dt}=-2k$, a constant. (3 marks)
