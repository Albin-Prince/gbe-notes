**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, I2.

## What you need to know

When you solve a differential equation, you normally find a whole family of functions. For a first-order equation the family contains one arbitrary constant. That family is the **general solution**. Choosing a value of the constant, usually from a given condition such as "when $x=1$, $y=2$", picks out one member of the family. That single function is the **particular solution**.

**Analogy:** the general solution is a set of parallel-looking tracks, all with the same shape but shifted by the constant $C$. The given condition is a starting point, and it tells you which one track passes through that point.

For a first-order linear equation in standard form,

$$\frac{dy}{dx}+P(x)y=Q(x),$$

the integrating factor is $I(x)=e^{\int P(x)\,dx}$ and the general solution is

$$y=\frac{1}{I(x)}\left(\int I(x)Q(x)\,dx+C\right).$$

Every first-order linear equation has exactly one arbitrary constant in its general solution. The constant enters through the indefinite integral on the right-hand side.

**Method for a general solution:**

1. Put the equation in standard form $\frac{dy}{dx}+Py=Q$.
2. Find $I=e^{\int P\,dx}$ and simplify.
3. Multiply by $I$ and write the left side as $\frac{d}{dx}(Iy)$.
4. Integrate: $Iy=\int IQ\,dx+C$.
5. Divide by $I$. State "general solution".

**Method for a particular solution:**

1. Find the general solution first.
2. Substitute the given condition to form an equation for $C$.
3. Solve for $C$ and write the particular solution, simplified and in the requested form.
4. State the **domain of validity**: the interval on which $P$, $Q$ and the solution make sense, containing the condition point. If $P=\frac{1}{x}$, then $x=0$ splits the number line, so you need $x>0$ or $x<0$.
5. **Check** by differentiating your answer and substituting into the original equation.

**Why the domain matters.** The integrating factor and the solution may contain $\ln x$, $\sec x$ or a denominator that vanishes. On the $x>0$ side of a singularity the integrating factor for $P=\frac{1}{x}$ is $I=x$; on $x<0$ it is $I=-x$. The constant $C$ can be different on each side, so always state which interval you are working on.

**Verification step in detail.** Suppose $y=\frac{x^2}{3}+\frac{5}{3x}$. Then $\frac{dy}{dx}=\frac{2x}{3}-\frac{5}{3x^2}$. Substituting into $\frac{dy}{dx}+\frac{y}{x}$ gives

$$\frac{2x}{3}-\frac{5}{3x^2}+\frac{x}{3}+\frac{5}{3x^2}=\frac{2x}{3}+\frac{x}{3}=x,$$

which is the right-hand side. The check cancels the terms with $x^2$ in the denominator.

**General versus particular in modelling.** In a model, the constant is set by an initial condition (start of motion, initial mass, initial temperature). The particular solution then predicts values for later times. The general solution shows how every possible start evolves.

## Key terms

| Term | Meaning |
| --- | --- |
| General solution | The family of all solutions of a differential equation, containing the arbitrary constant $C$. |
| Particular solution | A single solution obtained after $C$ is fixed by a condition. |
| Arbitrary constant | The constant $C$ produced by an indefinite integral. |
| Initial condition | A known value of $y$ at a given value of $x$ (or $v$ at $t=0$). |
| Boundary condition | A given value used to determine a constant, not necessarily at an initial time. |
| Domain of validity | The interval on which the solution is defined, e.g. $x>0$ or $-\frac{\pi}{2}<x<\frac{\pi}{2}$. |
| Singularity | A value of $x$ where $P$, $Q$ or the solution is undefined. |
| Verify | Differentiate the solution and show it satisfies the original equation. |
| Integrating factor | $I=e^{\int P\,dx}$, the multiplier that makes the left side $\frac{d}{dx}(Iy)$. |
| Standard form | $\frac{dy}{dx}+P(x)y=Q(x)$ with coefficient $1$ on $\frac{dy}{dx}$. |
| Parameter | Another name for the constant $C$ that labels members of the family. |
| Family of curves | The graphical picture of the general solution, one curve for each $C$. |

## Worked examples

### Example 1: find the general solution of $\frac{dy}{dx}+\frac{y}{x}=x$ for $x>0$ (4 marks)

1. Standard form with $P=\frac{1}{x}$, $Q=x$. $I=e^{\ln x}=x$. (B1)
2. Multiply by $x$: $\frac{d}{dx}(xy)=x^2$. (M1)
3. Integrate: $xy=\frac{x^3}{3}+C$. (M1, A1)
4. Divide: $y=\frac{x^2}{3}+\frac{C}{x}$ for $x>0$. This is the general solution.

### Example 2: find the particular solution of the same equation with $y(1)=2$ (3 marks)

1. From Example 1, $y=\frac{x^2}{3}+\frac{C}{x}$. (B1)
2. At $x=1$, $y=2$: $2=\frac13+C$, so $C=\frac53$. (M1)
3. $y=\frac{x^2}{3}+\frac{5}{3x}$ for $x>0$. (A1)

### Example 3: solve $\frac{dy}{dx}+2xy=6x$ with $y(0)=1$ (5 marks)

1. $P=2x$, $Q=6x$, so $I=e^{x^2}$. (M1)
2. $\frac{d}{dx}(e^{x^2}y)=6xe^{x^2}$. (M1)
3. Since $\frac{d}{dx}(e^{x^2})=2xe^{x^2}$, $\int 6xe^{x^2}dx=3e^{x^2}$. So $e^{x^2}y=3e^{x^2}+C$. (M1, A1)
4. General solution $y=3+Ce^{-x^2}$. With $y(0)=1$: $1=3+C$, so $C=-2$. (A1)
5. Particular solution $y=3-2e^{-x^2}$ for all real $x$. Check: $\frac{dy}{dx}=4xe^{-x^2}$, and $4xe^{-x^2}+2x(3-2e^{-x^2})=6x$. ✓

### Example 4: the mass $m$ (grams) of a growing culture satisfies $\frac{dm}{dt}-0.1m=0$ with $m=50$ when $t=0$. Find $m(t)$ and the time to double (5 marks)

1. $P=-0.1$, $Q=0$, so $I=e^{-0.1t}$. (M1)
2. $\frac{d}{dt}(e^{-0.1t}m)=0$, so $e^{-0.1t}m=C$ and $m=Ce^{0.1t}$. (A1)
3. $t=0$, $m=50$: $C=50$, so $m=50e^{0.1t}$ grams. (A1)
4. Doubling: $100=50e^{0.1t}$, so $e^{0.1t}=2$ and $t=10\ln 2\approx6.93$. (M1, A1)
5. The mass doubles after about $6.93$ hours, on the model's time unit.

## Exam technique and mark-scheme wording

- **General solution:** the mark scheme wants the constant $C$ visible and the answer in the form "$y=\dots$". An unsimplified expression such as $y=\frac{1}{x}\left(\frac{x^3}{3}+C\right)$ scores the accuracy mark, but "for $x>0$" earns the domain mark where it is asked.
- **Particular solution:** substitute the condition in a clear line such as "when $x=1$, $y=2$: $2=\frac13+C$, so $C=\frac53$". The substitution earns M1 and the correct value of $C$ earns A1.
- **"Given that $y=1$ when $x=0$":** these words identify the condition. If no condition is given, give the general solution; do not invent a constant.
- **"Show that"** forms require the chain of reasoning from standard form to the printed answer, including the integrating factor and the constant.
- **"State the domain"** or "give a reason": mention where $P$ or the solution is undefined (for example $x\ne0$) and choose the interval containing the condition.
- **Verification:** "verify" means show the derivative and substitution explicitly; it is usually worth 1 mark and should not be replaced by "it checks".

## Common examiner mistakes

1. Giving the general solution when a condition was given. Correct: use the condition to find $C$ and give the particular solution.
2. Using the condition in the general solution but forgetting to solve for $C$ explicitly. Correct: show the substitution and the value of $C$.
3. Forgetting "for $x>0$" when the solution contains $\frac{C}{x}$ or $\ln x$. Correct: state the domain of validity.
4. Applying $y(0)=1$ to a solution containing $\frac{1}{x}$ at $x=0$. Correct: such a condition is impossible on that branch; check the domain.
5. Leaving the answer as $xy=\frac{x^3}{3}+C$. Correct: divide by the integrating factor and write $y$ as the subject.
6. Writing $+C$ inside the integrating factor, e.g. $I=e^{x+C}$. Correct: no constant in $I$.
7. Differentiating wrongly in the check, for example $\frac{d}{dx}\left(\frac{5}{3x}\right)=\frac{5}{3x^2}$. Correct: $\frac{d}{dx}\left(\frac{5}{3}x^{-1}\right)=-\frac{5}{3x^2}$.
8. Mixing letters: integrating $e^{-0.1t}$ gives $-10e^{-0.1t}$, not $-0.1e^{-0.1t}$. Correct: divide by the coefficient of $t$.

## Self-check quiz

1. Find the general solution of $\frac{dy}{dx}+3y=6$.
2. Find the general solution of $\frac{dy}{dx}-\frac{y}{x}=x$ for $x>0$.
3. Find the particular solution of $\frac{dy}{dx}+2y=4x$ with $y(0)=1$.
4. Solve $\frac{dy}{dx}+y\tan x=1$ with $y(0)=0$ for $-\frac{\pi}{2}<x<\frac{\pi}{2}$.
5. Show that $\frac{dy}{dx}+2xy=4xe^{-x^2}$ has general solution $y=(2x^2+C)e^{-x^2}$.
6. A quantity $N$ satisfies $\frac{dN}{dt}=-0.05N$ with $N(0)=200$. Find $N(t)$, the time to halve, and the long-term behaviour as $t\to\infty$.
7. Explain why the constant $C$ in $y=\frac{x^2}{3}+\frac{C}{x}$ can take different values on $x>0$ and on $x<0$.
8. Verify that $y=3e^x-1$ solves $\frac{dy}{dx}-y=1$ and find the condition it satisfies at $x=0$.

```youtube
id: 30EiUdfJltI
title: A-Level Further Maths I2-01 1st Order Differential Equations: Particular Solution Example 1
channel: TLMaths
```

## Self-check answers

1. $I=e^{3x}$, so $\frac{d}{dx}(e^{3x}y)=6e^{3x}$ and $e^{3x}y=2e^{3x}+C$. General solution $y=2+Ce^{-3x}$. (M1A1A1)
2. $I=e^{-\ln x}=\frac{1}{x}$ ($x>0$). Then $\frac{d}{dx}\left(\frac{y}{x}\right)=1$, so $\frac{y}{x}=x+C$ and $y=x^2+Cx$. (M1A1A1)
3. From the method, $I=e^{2x}$ and $y=2x-1+Ce^{-2x}$. With $y(0)=1$: $1=-1+C$, so $C=2$. Particular solution $y=2x-1+2e^{-2x}$. (M1A1A1)
4. $I=\sec x$, so $\frac{d}{dx}(y\sec x)=\sec x$ and $y\sec x=\ln(\sec x+\tan x)+C$. With $y(0)=0$: $0=0+C$, so $C=0$ and $y=\cos x\,\ln(\sec x+\tan x)$. (M1A1A1A1)
5. $P=2x$, so $I=e^{x^2}$ and $\frac{d}{dx}(e^{x^2}y)=4xe^{-x^2}e^{x^2}=4x$. Then $e^{x^2}y=2x^2+C$, so $y=(2x^2+C)e^{-x^2}$. (B1, M1A1A1)
6. $I=e^{-0.05t}$, so $\frac{d}{dt}(e^{-0.05t}N)=0$ and $N=Ce^{-0.05t}$. $N(0)=200$ gives $N=200e^{-0.05t}$. Halving: $100=200e^{-0.05t}$, $e^{-0.05t}=\frac12$, $t=\frac{\ln2}{0.05}\approx13.9$. As $t\to\infty$, $N\to0$ (the amount never becomes negative and never quite reaches zero). (M1A1A1A1)
7. The solution is found separately on each interval separated by the singularity $x=0$. Each branch has its own arbitrary constant because the general solution is only valid on a single interval on which $P$ is continuous. (E1B1)
8. $\frac{dy}{dx}=3e^x$, so $\frac{dy}{dx}-y=3e^x-(3e^x-1)=1$. ✓ At $x=0$, $y=3-1=2$, so the condition is $y(0)=2$. (B1B1)
