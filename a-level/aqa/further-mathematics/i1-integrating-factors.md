**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, I1.

## What you need to know

A **differential equation** is an equation that links an unknown function to one or more of its derivatives. Solving it means finding the function. A **first-order** equation contains only $\frac{dy}{dx}$, not $\frac{d^2y}{dx^2}$.

A first-order equation is **linear** when $y$ and $\frac{dy}{dx}$ both appear to the first power, with no $y^2$, no $\sqrt{y}$ and no $y\frac{dy}{dx}$. The **standard form** is

$$\frac{dy}{dx}+P(x)y=Q(x).$$

Here $P(x)$ and $Q(x)$ are known functions of $x$ only. For example, $x\frac{dy}{dx}+y=x^2$ is linear, but it is not yet in standard form: divide by $x$ to get $\frac{dy}{dx}+\frac{1}{x}y=x$.

**Analogy:** the integrating factor is a matching key. Multiply every term of the equation by the right key, $I(x)$, and the left side suddenly locks together into one tidy derivative, $\frac{d}{dx}(Iy)$, which you can undo with a single integration.

**Why an integrating factor works.** Start with $\frac{dy}{dx}+P y=Q$. Multiply by a positive function $I(x)$:

$$I\frac{dy}{dx}+IPy=IQ.$$

We want the left side to be $\frac{d}{dx}(Iy)$. By the product rule, $\frac{d}{dx}(Iy)=I\frac{dy}{dx}+\frac{dI}{dx}y$. Comparing the two, we need $\frac{dI}{dx}=IP$. This is a separable equation for $I$:

$$\frac{1}{I}\frac{dI}{dx}=P(x)\quad\Longrightarrow\quad \ln I=\int P(x)\,dx\quad\Longrightarrow\quad I=e^{\int P(x)\,dx}.$$

No arbitrary constant is needed in the exponent: any constant just multiplies $I$ by a fixed number, and we may choose $I>0$.

**Method (numbered steps):**

1. Write the equation in standard form $\frac{dy}{dx}+Py=Q$ by dividing by the coefficient of $\frac{dy}{dx}$.
2. Identify $P(x)$ and $Q(x)$.
3. Integrate $P$: compute $\int P(x)\,dx$ (no constant needed).
4. Write the integrating factor $I=e^{\int P\,dx}$ and simplify it (for example $e^{\ln x}=x$ when $x>0$).
5. Multiply both sides by $I$, then rewrite the left side as $\frac{d}{dx}(Iy)$.
6. Integrate both sides: $Iy=\int IQ\,dx+C$. Keep the arbitrary constant $C$.
7. Divide by $I$ to get the **general solution**.
8. If a condition is given, substitute it to find $C$ and state the **particular solution**.
9. State the domain and check that the solution satisfies the original equation.

**Standard integrating factors to recognise:**

| $P(x)$ | $\int P\,dx$ | $I(x)$ |
| --- | --- | --- |
| $k$ (constant) | $kx$ | $e^{kx}$ |
| $\frac{1}{x}$ | $\ln x$ ($x>0$) | $x$ |
| $\frac{2}{x}$ | $2\ln x$ | $x^2$ |
| $n$ (any constant) | $nx$ | $e^{nx}$ |
| $\tan x$ | $\ln(\sec x)$ | $\sec x$ |
| $2x$ | $x^2$ | $e^{x^2}$ |

**A modelling example.** A particle falls and the air resistance is $kv$ per unit mass. Then $\frac{dv}{dt}=g-kv$, which is $\frac{dv}{dt}+kv=g$. Here $P=k$ and $Q=g$, so $I=e^{kt}$ and $\frac{d}{dt}(e^{kt}v)=ge^{kt}$. Integrating gives $v=\frac{g}{k}+Ce^{-kt}$. With $v=0$ at $t=0$, $C=-\frac{g}{k}$, so $v=\frac{g}{k}\left(1-e^{-kt}\right)$. As $t\to\infty$, $e^{-kt}\to0$ and $v\to\frac{g}{k}$, the **terminal velocity**. The equation has constant coefficients, so the same method covers every linear model whose rate of change is linear in the variable.

## Key terms

| Term | Meaning |
| --- | --- |
| Differential equation | An equation involving an unknown function and its derivatives. |
| First-order | Contains only the first derivative, not higher ones. |
| Linear (in $y$) | $y$ and $\frac{dy}{dx}$ appear to the first power only, with no products of them. |
| Standard form | $\frac{dy}{dx}+P(x)y=Q(x)$, with coefficient $1$ on $\frac{dy}{dx}$. |
| $P(x)$ | The coefficient of $y$ after the equation is put in standard form. |
| $Q(x)$ | The right-hand side after the equation is put in standard form. |
| Integrating factor | $I(x)=e^{\int P(x)\,dx}$, the multiplier that turns the left side into $\frac{d}{dx}(Iy)$. |
| Product rule | $\frac{d}{dx}(Iy)=I\frac{dy}{dx}+\frac{dI}{dx}y$. |
| General solution | The family of solutions containing the arbitrary constant $C$. |
| Particular solution | The one solution found by using a given condition to fix $C$. |
| Initial condition | A value such as $y=2$ when $x=1$ used to find $C$. |
| Terminal velocity | The limiting speed $\frac{g}{k}$ reached as $t\to\infty$ in $\frac{dv}{dt}+kv=g$. |
| Domain of validity | The interval on which $P$, $Q$, $I$ and the solution are defined. |

## Worked examples

### Example 1: solve $\frac{dy}{dx}+\frac{y}{x}=x$ for $x>0$ with $y(1)=2$ (6 marks)

1. This is already in standard form with $P=\frac{1}{x}$ and $Q=x$. (B1)
2. $\int P\,dx=\ln x$, so $I=e^{\ln x}=x$ because $x>0$. (M1)
3. Multiply by $x$: $x\frac{dy}{dx}+y=x^2$, that is $\frac{d}{dx}(xy)=x^2$. (M1)
4. Integrate: $xy=\frac{x^3}{3}+C$. (A1)
5. Divide by $x$: $y=\frac{x^2}{3}+\frac{C}{x}$. Use $y(1)=2$: $\frac13+C=2$, so $C=\frac53$. (M1)
6. $y=\frac{x^2}{3}+\frac{5}{3x}$ for $x>0$. (A1)

### Example 2: solve $\frac{dy}{dx}+2y=e^{-2x}$ (4 marks)

1. Standard form with $P=2$, $Q=e^{-2x}$. Integrating factor $I=e^{2x}$. (B1)
2. Multiply by $e^{2x}$: $\frac{d}{dx}(e^{2x}y)=e^{2x}e^{-2x}=1$. (M1)
3. Integrate: $e^{2x}y=x+C$. (M1, A1)
4. $y=(x+C)e^{-2x}$. Check: $\frac{dy}{dx}=e^{-2x}-2(x+C)e^{-2x}$, so $\frac{dy}{dx}+2y=e^{-2x}$. ✓

### Example 3: solve $\frac{dy}{dx}+y\tan x=\sec x$ for $-\frac{\pi}{2}<x<\frac{\pi}{2}$ (5 marks)

1. Here $P=\tan x$, $Q=\sec x$. $\int\tan x\,dx=\ln(\sec x)$, so $I=e^{\ln(\sec x)}=\sec x$. (M1, A1)
2. Multiply: $\frac{d}{dx}(y\sec x)=\sec x\sec x=\sec^2 x$. (M1)
3. Integrate: $y\sec x=\tan x+C$. (A1)
4. So $y=\frac{\tan x+C}{\sec x}=\sin x+C\cos x$. (A1)

### Example 4: a falling particle has $\frac{dv}{dt}=9.8-0.5v$, with $v=0$ at $t=0$ (5 marks)

1. Standard form: $\frac{dv}{dt}+0.5v=9.8$, so $P=0.5$, $Q=9.8$. $I=e^{0.5t}$. (M1)
2. Multiply and rewrite: $\frac{d}{dt}\left(e^{0.5t}v\right)=9.8e^{0.5t}$. (M1)
3. Integrate: $e^{0.5t}v=19.6e^{0.5t}+C$, so $v=19.6+Ce^{-0.5t}$. (A1)
4. $t=0$, $v=0$: $0=19.6+C$, so $C=-19.6$ and $v=19.6\left(1-e^{-0.5t}\right)$ m/s. (A1)
5. Terminal velocity: as $t\to\infty$, $v\to19.6$ m/s. (A1)

## Exam technique and mark-scheme wording

- **Always start with standard form.** If the equation is $x\frac{dy}{dx}+ny=Q$, the mark scheme expects you to divide by $x$ (or the given coefficient) first. The M1 for the integrating factor is only earned from the correct $P$.
- **Show the integrating factor.** Write $I=e^{\int P\,dx}=\dots$ explicitly. A correct $I$ usually earns a B1 or M1 even if later algebra slips.
- **"Show that" questions:** work forwards from the equation, multiply by $I$, write $\frac{d}{dx}(Iy)=IQ$, integrate and rearrange to the printed answer. Every line must be shown.
- **"Find the general solution":** the solution must contain the constant $C$; omitting it loses the final accuracy mark.
- **"Find the particular solution":** substitute the condition and solve for $C$. State the final answer in the form asked, simplified.
- **Modelling questions:** define symbols and units, solve, then interpret: "the speed increases towards a terminal velocity of $19.6$ m/s". AO3 marks go to the interpretation and to the comment on assumptions (for example, resistance taken proportional to speed).
- **Command words:** "hence" means use the previous result; "verify" means substitute your answer back and show both sides agree.

## Common examiner mistakes

1. Not dividing by the coefficient of $\frac{dy}{dx}$ first. Correct: divide so that $P$ is the coefficient of $y$ in standard form.
2. Using the wrong sign for $P$ in $\frac{dy}{dx}-2y=\dots$. Correct: $P=-2$, so $I=e^{-2x}$.
3. Forgetting $e^{\ln x}=x$ and leaving $I=e^{\ln x}$ unsimplified. Correct: simplify $I$ for $x>0$.
4. Adding a constant inside the exponent, such as $I=e^{x+C}$. Correct: $I=e^{\int P\,dx}$ with no constant; the constant belongs on the right after integrating.
5. Dropping the arbitrary constant $C$ after integrating. Correct: keep it until a condition fixes it.
6. Forgetting to divide the whole right side by $I$ at the end. Correct: $y=\frac{1}{I}\left(\int IQ\,dx+C\right)$.
7. Treating $\int IQ\,dx$ as $\int I\,dx\cdot\int Q\,dx$. Correct: form the product $IQ$ first, then integrate.
8. Ignoring the domain when $P$ has a singularity such as $P=\frac{1}{x}$. Correct: state the interval containing the condition, for example $x>0$.

## Self-check quiz

1. Solve $\frac{dy}{dx}+2y=4x$.
2. Solve $\frac{dy}{dx}+\frac{y}{x}=x^2$ for $x>0$.
3. Solve $\frac{dy}{dx}-2y=e^{3x}$.
4. Solve $\frac{dy}{dx}+\frac{2y}{x}=4x$ for $x>0$.
5. Solve $\frac{dy}{dx}-y=1$ with $y(0)=2$.
6. Show that the integrating factor for $\frac{dy}{dx}+2xy=x$ is $e^{x^2}$, and hence solve the equation.
7. A body moves so that $\frac{dv}{dt}=4-0.2v$ with $v=0$ at $t=0$. Find $v$ in terms of $t$, the terminal velocity, and the time when $v$ reaches half the terminal velocity.
8. Explain why the integrating factor method requires a domain such as $x>0$ when $P(x)=\frac{1}{x}$.

```youtube
id: pOzYB0FnfN0
title: A-Level Further Maths I1-05 1st Order Differential Equations: Integrating Factors
channel: TLMaths
```

## Self-check answers

1. $I=e^{2x}$, so $\frac{d}{dx}(e^{2x}y)=4xe^{2x}$. Integration by parts gives $\int 4xe^{2x}dx=2xe^{2x}-e^{2x}+C$. Hence $y=2x-1+Ce^{-2x}$. (B1 for $I$, M1A1 for integral, A1)
2. $I=x$, so $\frac{d}{dx}(xy)=x^3$ and $xy=\frac{x^4}{4}+C$. Hence $y=\frac{x^3}{4}+\frac{C}{x}$. (M1A1A1)
3. $I=e^{-2x}$, so $\frac{d}{dx}(e^{-2x}y)=e^{x}$ and $e^{-2x}y=e^x+C$. Hence $y=e^{3x}+Ce^{2x}$. (M1A1A1)
4. $I=e^{\int \frac{2}{x}dx}=e^{2\ln x}=x^2$. Then $\frac{d}{dx}(x^2y)=4x^3$, so $x^2y=x^4+C$ and $y=x^2+\frac{C}{x^2}$. (M1A1A1)
5. $I=e^{-x}$, so $\frac{d}{dx}(e^{-x}y)=e^{-x}$ and $e^{-x}y=-e^{-x}+C$, giving $y=Ce^x-1$. With $y(0)=2$: $C-1=2$, so $C=3$ and $y=3e^x-1$. (M1A1A1)
6. $\int 2x\,dx=x^2$, so $I=e^{x^2}$. Then $\frac{d}{dx}(e^{x^2}y)=xe^{x^2}$, and $\int xe^{x^2}dx=\frac12 e^{x^2}$. So $e^{x^2}y=\frac12 e^{x^2}+C$ and $y=\frac12+Ce^{-x^2}$. (B1, M1A1A1)
7. Standard form $\frac{dv}{dt}+0.2v=4$: $I=e^{0.2t}$ and $v=20+Ce^{-0.2t}$. $v(0)=0$ gives $C=-20$, so $v=20\left(1-e^{-0.2t}\right)$ m/s. Terminal velocity $20$ m/s. Half of it: $1-e^{-0.2t}=0.5$, $e^{-0.2t}=0.5$, $t=\frac{\ln 2}{0.2}\approx3.47$ s. (M1A1A1A1)
8. $\int\frac{1}{x}dx=\ln\lvert x\rvert$, which is only $\ln x$ for $x>0$; there $I=e^{\ln x}=x$. On $x<0$, $I=-x$. The solution can contain $\ln x$ or a denominator with $x$, so the interval must not cross $x=0$. State $x>0$ (the interval containing the initial condition). (E1B1)
