**Specification:** OCR A Level Mathematics A H240 — 1.08l Interpreting solutions of differential equations (Integration).

## What you need to know

A **differential equation** is an equation that links an unknown function to one or more of its derivatives, for example $\dfrac{dP}{dt}=0.1P$. Solving it gives the function $P(t)$ itself. In pure maths you check the algebra; in applied questions the marks also come from saying what the constants, the domain and the long-term behaviour **mean in the original context**.

**Analogy:** a differential equation is like a rule for how fast a savings account grows. Integrating gives every possible balance curve (a whole family, differing by a constant); one statement of the opening balance picks out your particular account. "Interpreting" the solution is reading what the numbers mean for that account: the opening balance, the growth rate, and where the balance ends up in the long run.

### 1. General solution, particular solution and the constant

1. Solve the differential equation and include one **constant of integration** $C$ (or $c$). This gives the **general solution**: a family of curves, one for each value of $C$.
2. Use the **initial condition** or boundary condition (a known value, such as $y=3$ when $x=1$) to find $C$.
3. Write the **particular solution** with that value of $C$.
4. State the **valid domain** and any restrictions on the variables, for example $t\ge 0$, $y>0$, or where a denominator would be zero.
5. Interpret each constant and term in the context, and check the long-term behaviour and whether the model stays plausible.

The constant $C$ always means a shift fixed by the starting information. In $y=f(x)+C$, $C$ moves the whole graph up or down, so $C$ is the value the model needs to match the data at the chosen starting point.

### 2. Separable differential equations (the method used here)

A **separable** equation can be written $\dfrac{dy}{dx}=f(x)g(y)$, a product of a function of $x$ and a function of $y$.

1. Separate the variables: divide by $g(y)$ and multiply by $dx$ to get $\dfrac{1}{g(y)}\,dy=f(x)\,dx$. State any value of $y$ excluded by the division.
2. Integrate both sides: $\int \dfrac{1}{g(y)}\,dy=\int f(x)\,dx$. Add one constant $c$ to one side only.
3. Use the given point to find $c$ straight away.
4. Rearrange into the form asked for (usually $y$ in terms of $x$ or $t$).
5. Check by differentiating your answer, and state the valid domain.

Worked example in brief: $\dfrac{dy}{dx}=\dfrac{2y}{x}$ with $y=3$ at $x=1$. Separating gives $\int\frac1y\,dy=\int\frac2x\,dx$, so $\ln y=2\ln x+c$ (taking $y>0$), hence $y=Ax^2$. The point $(1,3)$ gives $A=3$, so $y=3x^2$, valid for $x>0$.

### 3. What the constants mean in context

| Model form | What each constant means |
| --- | --- |
| $y=Ae^{kt}$ | $A$ is the starting value $y(0)$; $k$ is the continuous rate constant (growth if $k>0$, decay if $k<0$); $t$ is time |
| $\theta=T+Ae^{-kt}$ (cooling/heating) | $T$ is the surrounding or room temperature; $A=\theta_0-T$ is the starting excess temperature; $k>0$ controls how fast it tends to $T$ |
| $P=\dfrac{L}{1+Ae^{-kt}}$ (logistic) | $L$ is the **carrying capacity** (upper limit); $A=\dfrac{L}{P_0}-1$ fixes the starting value; $k>0$ is the growth constant |
| $y=mx+c$ from a linear trend | $c$ is the intercept (starting value at $x=0$); $m$ is the rate of change |

For $\theta=T+Ae^{-kt}$: at $t=0$, $\theta=T+A$; as $t\to\infty$, $e^{-kt}\to 0$ so $\theta\to T$. The temperature difference from the room, $\theta-T=Ae^{-kt}$, decays exponentially.

### 4. Long-term behaviour (as $t\to\infty$)

- If $k>0$ and $y=Ae^{kt}$: the quantity grows without limit; the rate of growth is proportional to the current amount, so it grows faster as it gets larger.
- If $k<0$ in $y=Ae^{kt}$: $y\to 0$; the quantity decays to zero, never quite reaching it.
- In cooling, $\theta\to T$: the object approaches the room temperature from above.
- In the logistic model $P=\dfrac{L}{1+Ae^{-kt}}$ with $k>0$: $P\to L$. The rate $\dfrac{dP}{dt}=kP\left(1-\dfrac{P}{L}\right)$ is zero at $P=0$ and $P=L$, so $L$ is a **steady-state** (equilibrium) value. The rate is largest when $P=\dfrac{L}{2}$, where $1-\frac{P}{L}$ balances the size of $P$.
- Any steady state $y=a$ satisfies $f(a)=0$ in $\dfrac{dy}{dt}=f(y)$: the rate is zero there, so a system already at $a$ stays at $a$.

### 5. Restrictions and when the model stops being valid

- **Domain:** time is usually $t\ge 0$; if the solution contains $\ln y$, then $y>0$; if a variable is divided, it cannot be zero.
- **Denominators:** if the solution has a denominator $1+Ae^{-kt}$ that could become zero (possible when $A<-1$), the model breaks down at that value of $t$.
- **Growth without limit:** an exponential growth model predicts an impossible value in the long run (for example a population larger than the available food allows); the model only applies for a limited time. A logistic model adds a carrying capacity $L$ to fix this.
- **Physical limits:** a cooling model tends to the room temperature but predicts it takes infinite time to arrive; a variable that must be a whole number, or must stay positive, may be predicted to be negative outside the fitted range.
- **Extrapolation:** the further you go outside the data used to find $k$ (or $C$), the less reliable the prediction.
- **Simultaneous failure:** the differential equation itself is only a model (for example "rate proportional to amount"); real systems also have randomness, lag and other effects.

### 6. Evaluating the model in words

A good evaluation names the assumption in the equation, gives a specific situation where it fails, and says how the answer is affected. For example: "The model assumes the rate of cooling is proportional only to the temperature difference. In the first minute the flask may also lose heat to the bench; this would make the real liquid cool faster than the model predicts, so the model underestimates the time to reach 30 °C."

## Key terms

| Term | Meaning |
| --- | --- |
| Differential equation | Equation relating a function to its derivatives |
| General solution | Family of solutions containing arbitrary constant(s) |
| Particular solution | One member of the family fixed by initial conditions |
| Separable variables | Method: write $\frac{dy}{dx}=f(x)g(y)$ and integrate both sides |
| Constant of integration | +c from integrating, fixed by a given point; a vertical shift or scale |
| Initial condition | Known value of the solution at a starting value, used to find the constant |
| Steady state | Value where the rate of change is zero |
| Carrying capacity | Upper limit $L$ in a logistic model toward which the solution tends |
| Continuous rate constant | $k$ in $e^{kt}$; rate proportional to current value |
| Domain | Set of valid values of the independent variable |
| Plausibility | Whether the solution's values make sense in the real context |
| Extrapolation | Using the model outside the range of data it was built on |

## Worked examples

### Example 1: exponential growth with an initial condition (6 marks)

A population $P$ is modelled by $\dfrac{dP}{dt}=0.1P$, with $P=50$ when $t=0$. Find $P$ in terms of $t$, state the meaning of each constant, and find the time for the population to double.

1. Separate: $\int\frac{1}{P}\,dP=\int 0.1\,dt$, so $\ln P=0.1t+c$ for $P>0$ (M1).
2. So $P=Ae^{0.1t}$ (M1). Put $t=0$, $P=50$: $A=50$ (A1).
3. Hence $P=50e^{0.1t}$. The 50 is the starting population; the 0.1 is the continuous growth rate (10% per unit time) (B1).
4. Doubling: $50e^{0.1t}=100$, so $e^{0.1t}=2$, $t=\ln 2/0.1=6.93$ (3 s.f.) (M1 A1).

### Example 2: logistic model and long-term behaviour (6 marks)

A population is modelled by $P=\dfrac{600}{1+5e^{-0.1t}}$ ($t$ in years, $t\ge 0$). State the initial population and the long-term limit, and find when $P=300$.

1. At $t=0$: $P=\dfrac{600}{1+5}=\dfrac{600}{6}=100$ (M1 A1).
2. As $t\to\infty$, $e^{-0.1t}\to 0$, so $P\to 600$. The carrying capacity (long-term limit) is 600 (B1).
3. Solve $\dfrac{600}{1+5e^{-0.1t}}=300$: $1+5e^{-0.1t}=2$ (M1), so $e^{-0.1t}=0.2$, $t=\ln 5/0.1=16.1$ years (cf. 3 s.f.) (A1).
4. Interpretation (A1): the population starts at 100, rises fastest at half the limit (300, after about 16 years) and levels off towards 600 as the rate tends to zero. Note $P$ stays positive and below 600, so the solution is plausible for all $t\ge 0$.

### Example 3: cooling and the meaning of the constant (6 marks)

An object's temperature $\theta$ °C at time $t$ minutes obeys $\dfrac{d\theta}{dt}=-0.05(\theta-20)$, with $\theta=80$ at $t=0$. Solve the equation and interpret the constants. Find when $\theta=30$.

1. Separate: $\int\frac{1}{\theta-20}\,d\theta=-0.05\int dt$, so $\ln(\theta-20)=-0.05t+c$ for $\theta>20$ (M1).
2. So $\theta-20=Ae^{-0.05t}$ (M1); at $t=0$, $\theta=80$ gives $A=60$ (A1).
3. Hence $\theta=20+60e^{-0.05t}$. The 20 is the room (surrounding) temperature: as $t\to\infty$, $\theta\to 20$ (B1).
4. When $\theta=30$: $60e^{-0.05t}=10$, so $e^{-0.05t}=\frac16$, $t=\ln 6/0.05=35.8$ minutes (3 s.f.) (M1 A1).

### Example 4: explaining why a model may fail for large $t$ (3 marks)

The number of fish in a pond is modelled by $P=\dfrac{500}{1+4e^{-0.2t}}$, where $t$ is in years from the start of the study. Explain one reason why the model may not be valid for very large $t$.

1. As $t\to\infty$, $e^{-0.2t}\to 0$, so $P\to 500$: the model predicts that the population levels off at 500 and stays there for ever (B1).
2. The model assumes the carrying capacity is fixed at 500. In reality food supply, disease, fishing or weather can change the capacity (B1).
3. So the model is only reliable while conditions stay close to those when it was fitted; beyond the range of the data the prediction may be too high or too low, and the logistic curve cannot predict a sudden crash (B1).

## Exam technique and mark-scheme wording

- **Command words.** "Find the solution", "given that $y=\ldots$ when $x=\ldots$, find $y$" require the general solution then the constant. "State the meaning of the constant" wants a sentence in context with units, not just a number. "Show that" asks for full method with the result given; do not re-derive the printed result, start from it if it is given. "Interpret your answer" asks for a sentence about the real quantity.
- **Method marks (M1)** go to the separation step and to substituting the initial condition to find $c$; **accuracy marks (A1)** go to the particular solution and the numerical answer; **B1** marks often go to the interpretation.
- Work in exact form until the constant is found: finding $c$ early makes later algebra simpler and avoids picking up a wrong constant.
- Always include the domain or restriction when the solution contains a logarithm or a division (for example $t\ge 0$, $P>0$, $x>0$).
- Give numerical answers to 3 significant figures unless told otherwise; say "as $t\to\infty$" when giving a limit.
- To explain a failure of a model: name the assumption, give a physical reason it fails, and state the effect (overestimate or underestimate).

## Common examiner mistakes

1. Writing $\ln y=2\ln x+c$ and then giving $y=2x^2$ — the constant in exponent form is $A=e^c$: $y=Ax^2$ (correct).
2. Forgetting the constant of integration, or adding $+c$ to both sides, then losing it when finding $A$.
3. Dividing by $y$ without noting $y\neq 0$, or taking $\ln$ of a possibly negative quantity without modulus signs or a stated reason.
4. Saying "the rate is 0.1" without units/meaning: in $P=Ae^{0.1t}$, $0.1$ is the continuous rate constant, not the percentage per step; the percentage increase per unit time is not exactly 10%.
5. Giving the long-term value by substitution of $t=0$ (that is the initial value, not the limit). As $t\to\infty$, $e^{-kt}\to 0$ gives the limit.
6. Ignoring the valid domain: a logistic solution with $P<0$ or a cooling solution below room temperature is outside the model.
7. Saying "the model is wrong" without naming the assumption or the effect on the answer.
8. Choosing degrees for time or temperature incorrectly, or mixing units when finding a time.

## Self-check quiz

1. State the meaning of the constant $A$ in $y=Ae^{kt}$ and of $k$ when $k<0$.
2. Solve $\dfrac{dy}{dx}=\dfrac{2y}{x}$ with $y=3$ when $x=1$, giving your answer in the form $y=f(x)$.
3. A model has $\theta=20+60e^{-0.05t}$. State the room temperature and the initial temperature, and find the limit of $\theta$ as $t\to\infty$.
4. For $P=\dfrac{600}{1+5e^{-0.1t}}$, state the initial value, the carrying capacity and the value of $P$ when the growth rate is largest.
5. The logistic rate is $\dfrac{dP}{dt}=0.1P\left(1-\dfrac{P}{500}\right)$. Write down the two steady-state values of $P$.
6. A model gives $y=200e^{0.2t}$ for a population. Give one reason why the model is not valid for large $t$.
7. In $\theta=20+60e^{-0.05t}$, find the time when $\theta=30$ °C, to 3 significant figures.

```youtube
id: H7RUfjoBmj0
title: A-Level Maths: H7-03 Differential Equations: Examples of Finding General Solutions
channel: TLMaths
```

## Self-check answers

1. $A$ is the starting value ($y(0)$) (B1). $k$ is the continuous decay rate constant: when $k<0$ the quantity decays, the rate of decrease being proportional to the current value (B1).
2. Separating: $\ln y=2\ln x+c$ (M1); $y=Ax^2$ (M1); $3=A$ (A1); $y=3x^2$ (A1), valid for $x>0$.
3. Room temperature $20$ °C (B1); $\theta(0)=20+60=80$ °C (B1); $\theta\to 20$ °C as $t\to\infty$ (B1).
4. $P(0)=600/6=100$ (B1); carrying capacity $600$ (B1); growth rate is largest when $P=L/2=300$ (B1).
5. $P=0$ and $P=500$ (B1 each).
6. Exponential growth is unbounded (grows without limit), so eventually it predicts an impossible population; real populations are limited by food, space or disease (or the model ignores a carrying capacity). (B1 for a valid limitation with a reason.)
7. $60e^{-0.05t}=10$ (M1), $e^{-0.05t}=1/6$ (M1), $t=\ln 6/0.05=35.8$ minutes (A1).
