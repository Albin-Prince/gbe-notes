**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, I3.

## What you need to know

A **differential equation** is an equation that links an unknown function to one or more of its derivatives. In modelling we write such an equation to describe how a quantity changes with time or position, then solve it and interpret the answer in the real situation.

**Analogy:** a bath with the tap running and the plug out. Water level rises quickly at first, but the higher the level the faster it leaks out; the level settles where the leak matches the tap. A first-order linear model behaves the same way: the solution moves towards a steady value.

### 1. Building the model

Work through these numbered steps for any modelling question.

1. **Define the variables** and give units, for example $v$ = velocity in m/s at time $t$ seconds, with $v\ge0$.
2. **State the rate statement in words**, for example "rate of change of momentum = weight − resistance".
3. **Translate each word into an expression** using the constants given ($g=9.8\ \text{m/s}^2$, $m$ kg, $k$ s$^{-1}$).
4. **Write the differential equation** and put it into standard form.
5. **Solve** the equation using the method below.
6. **Use the initial condition** to find the arbitrary constant.
7. **Interpret** the answer: units, long-term behaviour, and which parts of the model are assumptions.

### 2. The standard form and integrating factor

A **first-order linear differential equation** has the form

$$\frac{dy}{dx}+P(x)y=Q(x)$$

where $P(x)$ and $Q(x)$ are functions of $x$ (or constants). To solve it:

1. Make the coefficient of $\frac{dy}{dx}$ equal to $1$ by dividing through.
2. Identify $P(x)$.
3. Find the **integrating factor** $I(x)=e^{\int P(x)\,dx}$ (no constant is needed here).
4. Multiply every term by $I$: the left side becomes $\frac{d}{dx}(Iy)$ because $\frac{d}{dx}(Iy)=I\frac{dy}{dx}+I' y$ and $I'=P I$.
5. Integrate both sides: $Iy=\int I\,Q(x)\,dx+C$.
6. Divide by $I$: $y=\frac{1}{I}\left(\int I\,Q(x)\,dx+C\right)$.
7. Apply the initial condition to find $C$.

Remember that $\int\frac{1}{x}\,dx=\ln\lvert x\rvert$, so $e^{\int(1/x)\,dx}=e^{\ln x}=x$ for $x>0$.

### 3. The model for motion with resistance

A body of constant mass $m$ falls vertically. Its weight is $mg$ and the air resistance is $mkv$ (so $k$ is the resistance per unit mass per unit speed, in s$^{-1}$). Newton's second law gives

$$m\frac{dv}{dt}=mg-mkv.$$

Divide by $m$:

$$\frac{dv}{dt}+kv=g.$$

That is linear with $P=k$ and $Q=g$. The integrating factor is $e^{kt}$. So

$$\frac{d}{dt}\left(e^{kt}v\right)=ge^{kt},\qquad e^{kt}v=\int ge^{kt}\,dt=\frac{g}{k}e^{kt}+C,$$

$$v=\frac{g}{k}+Ce^{-kt}.$$

For a body released from rest, $v(0)=0$ gives $0=\frac{g}{k}+C$, so $C=-\frac{g}{k}$ and

$$v=\frac{g}{k}\left(1-e^{-kt}\right).$$

As $t\to\infty$, $e^{-kt}\to0$, so $v\to\frac{g}{k}$. This limit is the **terminal velocity**. Below, with $g=9.8$ and $k=0.2$: terminal velocity $=\frac{9.8}{0.2}=49\ \text{m/s}$.

| Feature of the model | Symbolic form | Meaning |
| --- | --- | --- |
| Terminal velocity | $v_T=\frac{g}{k}$ | speed where weight = resistance, because then $\frac{dv}{dt}=0$ |
| Time constant | $\tau=\frac{1}{k}$ | time scale for the speed to approach $v_T$; units seconds |
| Starting behaviour | $v\approx gt$ for small $t$ | resistance is small when $v$ is small |
| Units of $k$ | s$^{-1}$ | $kv$ has m/s$^2$, so $k$ has s$^{-1}$ |

### 4. Assumptions, refinement and interpretation

State the assumptions of a model: constant mass, resistance proportional to $v$, constant $g$, one-dimensional motion, no wind. When the model is **refined**, explain what changes and how the solution responds:

- If resistance is proportional to $v^2$ instead, the terminal velocity is where $kv^2=g$, and a larger speed gives a much larger resistance; the approach to terminal velocity is faster near the end.
- If $k$ is larger (a heavier parachute or thicker air), $v_T=g/k$ is smaller and the time constant $1/k$ is shorter.
- If the resistance is neglected ($k=0$), the equation becomes $\frac{dv}{dt}=g$ and $v=gt$, with no terminal velocity.

Long-term behaviour: set $\frac{dv}{dt}=0$ to find the steady state. This is the quickest check for any model: the answer should head to the value that makes the derivative zero.

## Key terms

| Term | Meaning |
| --- | --- |
| Differential equation | An equation containing derivatives of an unknown function. |
| Model | A mathematical description of a real situation, with simplifying assumptions. |
| First-order | The highest derivative is $\frac{dy}{dx}$ (or $\frac{dv}{dt}$). |
| Linear | The unknown $y$ and its derivative appear with power 1 and are not multiplied together. |
| Standard form | $\frac{dy}{dx}+P(x)y=Q(x)$ with coefficient 1 on $\frac{dy}{dx}$. |
| Integrating factor | $I=e^{\int P\,dx}$, which turns the left side into $\frac{d}{dx}(Iy)$. |
| Arbitrary constant | The constant $C$ from integration, fixed by an initial condition. |
| Initial condition | A known value such as $v(0)=0$ used to find $C$. |
| Terminal velocity | The limiting speed $v_T$ reached when acceleration is zero: $v_T=g/k$. |
| Time constant | $\tau=1/k$: the time scale over which the solution approaches the steady state. |
| Steady state | Long-term behaviour found by setting the derivative equal to zero. |
| Assumption | A simplification (for example resistance proportional to $v$) that limits the model. |
| Refinement | A change to the model (for example resistance $\propto v^2$) made to fit reality better. |

## Worked examples

### Example 1: solve a first-order linear model (7 marks)

Solve $\frac{dy}{dx}+\frac{y}{x}=x$ for $x>0$ with $y(1)=2$.

1. The equation is already in standard form with $P=\frac{1}{x}$, $Q=x$ (B1).
2. Integrating factor: $I=e^{\int\frac{1}{x}\,dx}=e^{\ln x}=x$ (M1, A1).
3. Multiply by $x$: $x\frac{dy}{dx}+y=x^2$, that is $\frac{d}{dx}(xy)=x^2$ (M1).
4. Integrate: $xy=\frac{x^3}{3}+C$, so $y=\frac{x^2}{3}+\frac{C}{x}$ (A1).
5. Substitute $y(1)=2$: $\frac{1}{3}+C=2$, so $C=\frac{5}{3}$ (M1).
6. Answer: $y=\frac{x^2}{3}+\frac{5}{3x}$ for $x>0$ (A1).

### Example 2: velocity with resistance and terminal velocity (10 marks)

A particle of mass $m$ falls from rest under gravity $g$ against a resistance $mkv$, where $k>0$ is constant. Find $v(t)$ and the terminal velocity. Given $g=9.8$ and $k=0.2$, find the terminal velocity and the time to reach 90% of it.

1. Newton's second law: $m\frac{dv}{dt}=mg-mkv$ (M1).
2. Divide by $m$: $\frac{dv}{dt}+kv=g$ (A1).
3. Integrating factor $I=e^{kt}$ (M1).
4. $\frac{d}{dt}(e^{kt}v)=ge^{kt}$, so $e^{kt}v=\frac{g}{k}e^{kt}+C$ and $v=\frac{g}{k}+Ce^{-kt}$ (M1, A1).
5. $v(0)=0$ gives $C=-\frac{g}{k}$, so $v=\frac{g}{k}\left(1-e^{-kt}\right)$ (A1).
6. As $t\to\infty$, $e^{-kt}\to0$, so the terminal velocity is $v_T=\frac{g}{k}$ (M1).
7. Numerically $v_T=\frac{9.8}{0.2}=49\ \text{m/s}$ (B1).
8. 90% of terminal velocity: $1-e^{-0.2t}=0.9$, so $e^{-0.2t}=0.1$, $0.2t=\ln10$, $t=\frac{\ln10}{0.2}=11.5\ \text{s}$ (3 s.f.) (M1, A1).

### Example 3: interpretation and refinement (5 marks)

Using the model $v=\frac{g}{k}\left(1-e^{-kt}\right)$, explain why the speed can never exceed $g/k$, and state one way the model could be refined for a skydiver before the parachute opens.

1. The bracket $\left(1-e^{-kt}\right)$ is always less than $1$ for $t>0$ because $e^{-kt}>0$ (M1).
2. So $v$ is always below $g/k$; at that speed the resistance $mkv$ equals the weight $mg$, so the acceleration is zero and the speed cannot increase further (A1).
3. The model used for the skydiver may take $m$ to include the parachute and assume constant mass (B1).
4. A refinement is resistance proportional to $v^2$ (a more realistic law at high speed), which gives a different terminal velocity and a different curve but the same steady-state idea; the solution would then no longer be found by integrating factor (M1, A1).

## Exam technique and mark-scheme wording

- **"Write down a differential equation"**: define the variables first and check units; the mark is for the correct rate equation, for example $m\frac{dv}{dt}=mg-mkv$.
- **"By first finding an integrating factor"**: show $I$ and the multiplication step; method marks are lost if the left side is not turned into $\frac{d}{dx}(Iy)$.
- **"Hence find the particular solution"**: use the initial condition after the general solution, and state the constant clearly.
- **"Find the terminal velocity"**: the accepted reason is "set $\frac{dv}{dt}=0$" or "as $t\to\infty$". Give the value with units.
- Command word "interpret": give the meaning in the context (speed, metres per second, approaches a limit), not just an equation.
- **"Criticise the model"**: say which assumption is unrealistic and the effect on the solution. "Resistance proportional to $v$ ignores the $v^2$ effect at high speed" earns more than "air resistance is ignored" when resistance is already in the model.
- AO3 modelling marks come from the steps: definition, rate equation, solution, interpretation. Keep every part visible.
- Where a question gives numerical values, substitute at the end and give units; an exact answer is a multiple of $g/k$.

## Common examiner mistakes

1. Not dividing by $m$ before finding the integrating factor, so the coefficient of $\frac{dv}{dt}$ is $m$, not $1$. Correct: divide through first.
2. Taking $I=e^{\int P\,dx}$ without integrating: writing $I=e^{1/x}$ instead of $I=e^{\ln x}=x$.
3. Forgetting the arbitrary constant after integrating, so the initial condition cannot be applied. Correct: include $C$ and find it.
4. Leaving out the minus sign: writing $v=\frac{g}{k}\left(1+e^{-kt}\right)$, which makes $v$ decrease from $\frac{g}{k}$. Correct: $v(0)=0$ gives the minus sign.
5. Confusing the terminal velocity with $g$ or with $gk$. Correct: $v_T=\frac{g}{k}$ (units m/s), found by setting $\frac{dv}{dt}=0$.
6. Giving $k$ no units or the wrong units. Correct: $kv$ is an acceleration, so $k$ has units s$^{-1}$.
7. Saying "the model is wrong" without an effect on the solution. Correct: name the assumption and say how the answer would change.
8. Using $t\to\infty$ jargon with no meaning: say the speed approaches the terminal velocity.

## Self-check quiz

1. State the integrating factor for $\frac{dy}{dx}+\frac{2y}{x}=x$.
2. Solve $\frac{dy}{dx}+y=e^{-x}$, given $y(0)=1$.
3. Solve $\frac{dy}{dx}+\frac{2y}{x}=4$ with $y(1)=3$.
4. A body falls from rest with $\frac{dv}{dt}+0.5v=9.8$. Find the terminal velocity and state its units.
5. For that model, find the time taken to reach half the terminal velocity.
6. Explain why the solution $v=\frac{g}{k}\left(1-e^{-kt}\right)$ starts with acceleration almost equal to $g$.
7. A model uses resistance $mkv^2$ instead of $mkv$, giving $\frac{dv}{dt}+kv^2=g$. Find the terminal velocity in terms of $g$ and $k$.
8. A question asks for a "criticism of the model". Give two sensible points for the falling-body model.

```youtube
id: PST6ZfSPvwk
title: A-Level Further Maths I3-01 1st Order Differential Equations: Modelling Example 1
channel: TLMaths
```

## Self-check answers

1. $I=e^{\int\frac{2}{x}\,dx}=e^{2\ln x}=x^2$ (for $x>0$). (A1)
2. $P=1$, $I=e^x$. Multiply: $\frac{d}{dx}(e^x y)=1$, so $e^x y=x+C$ and $y=(x+C)e^{-x}$. $y(0)=1$ gives $C=1$, so $y=(x+1)e^{-x}$. (M1, A1, A1)
3. $I=e^{2\ln x}=x^2$. $\frac{d}{dx}(x^2y)=4x^2$, so $x^2y=\frac{4x^3}{3}+C$ and $y=\frac{4x}{3}+\frac{C}{x^2}$. $y(1)=3$: $\frac43+C=3$, $C=\frac53$. So $y=\frac{4x}{3}+\frac{5}{3x^2}$. (M1, A1, A1)
4. $v_T=\frac{g}{k}=\frac{9.8}{0.5}=19.6\ \text{m/s}$ (setting $\frac{dv}{dt}=0$ gives $0.5v=9.8$). Units m/s. (M1, A1)
5. Half the terminal velocity: $1-e^{-0.5t}=0.5$, so $e^{-0.5t}=0.5$, $0.5t=\ln 2$, $t=2\ln2=1.39\ \text{s}$ (3 s.f.). (M1, A1)
6. For small $t$, $e^{-kt}\approx1-kt$, so $v\approx\frac{g}{k}(kt)=gt$ and $\frac{dv}{dt}\approx g$. The resistance $mkv$ is small while $v$ is small, so initially the only significant force is the weight. (M1, A1)
7. Set $\frac{dv}{dt}=0$: $kv^2=g$, so $v_T=\sqrt{g/k}$. With $g=9.8$ and $k=0.002$ (units m$^{-1}$), $v_T=\sqrt{4900}=70\ \text{m/s}$. (M1, A1)
8. Any two: constant mass (fuel loss or a changing parachute ignored); resistance taken as proportional to $v$ when it depends on $v^2$ and on cross-sectional area; $g$ taken constant when it varies slightly with height; no wind or updraft; body treated as a particle so no spin or lift. (B1 each)
