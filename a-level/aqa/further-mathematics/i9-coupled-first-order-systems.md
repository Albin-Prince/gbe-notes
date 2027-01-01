**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, I9.

## What you need to know

**Analogy:** two neighbours who each turn their heating up or down according to the other's room temperature. You can follow both rooms at once by tracking one room and using the first rule to work out what the other room must be doing.

### 1. What a coupled first-order system is

A **coupled system** is a pair of first-order differential equations in two unknown functions $x(t)$ and $y(t)$ in which each rate of change depends on both functions. With constant coefficients it has the form

$$\dot x = ax + by, \qquad \dot y = cx + dy,$$

where $a,b,c,d$ are constants, $t$ is the independent variable (usually time in seconds), and $\dot x=\dfrac{dx}{dt}$ and $\dot y=\dfrac{dy}{dt}$ are the rates of change.

- The equations are **coupled** when $b\ne0$ and $c\ne0$: each variable affects the other's rate.
- If $b=0$ or $c=0$ the equations separate and are solved one at a time as ordinary first-order equations.

### 2. Method: elimination to a second-order equation

1. Differentiate the first equation with respect to $t$: $\ddot x = a\dot x + b\dot y$.
2. Replace $\dot y$ using the second equation: $\ddot x = a\dot x + b(cx+dy)$.
3. Eliminate $y$. From the first equation, $y=\dfrac{\dot x-ax}{b}$ (this needs $b\ne0$; if $b=0$, start from the other equation instead).
4. Substitute and tidy:

$$\ddot x = a\dot x + bcx + d(\dot x - ax) \quad\Rightarrow\quad \ddot x - (a+d)\dot x + (ad-bc)x = 0.$$

5. Solve this second-order equation for $x(t)$ with its auxiliary equation
   $$\lambda^2 - (a+d)\lambda + (ad-bc) = 0$$
   using the methods of I4 (distinct, repeated or complex roots).
6. Recover $y(t)$ from $y=\dfrac{\dot x-ax}{b}$.
7. Use the initial conditions $x(0)$ and $y(0)$ to find the two constants.
8. Check by substituting both answers into the original pair.

The coefficients have names worth recognising: $a+d$ is the **trace** of the coefficient matrix and $ad-bc$ is its **determinant**, so the quadratic is the characteristic equation $\det(M-\lambda I)=0$ of I10 in matrix form.

### 3. Matrix view and long-term behaviour

Write the system as $\dot{\mathbf x}=M\mathbf x$, where $\mathbf x=(x,y)$ and $M$ has rows $(a,b)$ and $(c,d)$. The eigenvalues of $M$ are the roots of the same quadratic as in step 5. The behaviour as $t\to\infty$ depends only on those eigenvalues:

| Eigenvalues of $M$ | Behaviour of $x$ and $y$ as $t\to\infty$ |
| --- | --- |
| Two distinct real, both negative | Both tend to $0$ without oscillating (stable node) |
| Repeated real negative | Both tend to $0$ (decay; one contains a $t e^{\lambda t}$ term) |
| Complex $\alpha\pm i\beta$ with $\alpha<0$ | Both tend to $0$ with decaying oscillations (stable spiral) |
| Pure imaginary $\pm i\beta$ | Sustained oscillations of constant amplitude, period $2\pi/\beta$ |
| Any eigenvalue with positive real part | Solutions grow without bound (unstable) |

The equilibrium position is always the origin $(0,0)$: put $\dot x=\dot y=0$ and solve the two linear equations (if $ad-bc\ne0$ the only solution is $x=y=0$).

### 4. Interpreting and modelling with coupled systems

- **Sustained cycles:** $x$ and $y$ oscillate with constant amplitude when the eigenvalues are purely imaginary. For example the pair $\dot x=\alpha y$, $\dot y=-\beta x$ (with $\alpha,\beta>0$) gives $\ddot x=-\alpha\beta x$, which is simple harmonic motion with period $T=2\pi/\sqrt{\alpha\beta}$.
- **Predator–prey:** in a linearised model, $x$ is the number of prey and $y$ the number of predators, both measured as small deviations from the equilibrium populations. The linear model predicts steady cycles; real populations also show damping, thresholds and non-linear effects, which is a limitation of the model.
- **Approach to equilibrium:** two linked systems (two tanks mixing water, two rooms, two coupled circuits) settle down when both eigenvalues are negative or have negative real parts.
- **Method for a modelling question:** (1) name the variables and units; (2) check the signs — which variable increases the rate of the other; (3) write the pair; (4) solve by elimination; (5) state the long-term behaviour in words about the original situation.

## Key terms

| Term | Meaning |
| --- | --- |
| Coupled system | Two differential equations where each variable's rate depends on both variables |
| $\dot x,\ \dot y$ | First derivatives with respect to $t$ |
| Elimination | Reducing the pair to one second-order equation in one variable |
| Trace $a+d$ | Sum of the two eigenvalues of the coefficient matrix |
| Determinant $ad-bc$ | Product of the two eigenvalues of the coefficient matrix |
| Characteristic equation | $\lambda^2-(a+d)\lambda+(ad-bc)=0$; its roots are the eigenvalues |
| Eigenvalue | A value $\lambda$ for which $M\mathbf x=\lambda\mathbf x$ has a non-zero solution |
| Stable node | Two distinct real negative eigenvalues: decay to $0$ without oscillation |
| Stable spiral | Complex eigenvalues with negative real part: decaying oscillation to $0$ |
| Centre | Purely imaginary eigenvalues: constant-amplitude oscillation |
| Unstable | At least one eigenvalue with positive real part: growth |
| Linearised predator–prey model | Small deviations from equilibrium satisfying a linear coupled system |

## Worked examples

### Example 1: simple oscillation (4 marks)

Solve $\dot x=y$, $\dot y=-4x$ with $x(0)=1$ and $y(0)=0$. State the period.

1. Differentiate the first equation and substitute the second: $\ddot x=\dot y=-4x$, so $\ddot x+4x=0$. This is SHM with $\omega^2=4$, $\omega=2$ rad s$^{-1}$. (M1, A1)
2. General solution $x=A\cos2t+B\sin2t$, so $y=\dot x=-2A\sin2t+2B\cos2t$. (M1)
3. $x(0)=A=1$; $y(0)=2B=0$, so $B=0$. Hence $x=\cos2t$, $y=-2\sin2t$. (A1)
4. Check: $\dot y=-4\cos2t=-4x$. The period is $\dfrac{2\pi}{2}=\pi$ seconds.

### Example 2: real eigenvalue growth (5 marks)

Solve $\dot x=2x+y$, $\dot y=x+2y$ with $x(0)=2$ and $y(0)=0$.

1. From the first equation, $y=\dot x-2x$. Differentiating the first equation gives $\ddot x=2\dot x+\dot y$. (M1)
2. Now $\dot y=x+2y=x+2(\dot x-2x)=2\dot x-3x$, so $\ddot x=2\dot x+2\dot x-3x$, that is $\ddot x-4\dot x+3x=0$. (M1, A1)
3. Auxiliary equation $\lambda^2-4\lambda+3=0$, so $(\lambda-1)(\lambda-3)=0$ and $\lambda=1,3$. Then $x=Ae^{t}+Be^{3t}$. (M1)
4. $y=\dot x-2x=(Ae^t+3Be^{3t})-(2Ae^t+2Be^{3t})=-Ae^t+Be^{3t}$.
5. $x(0)=A+B=2$ and $y(0)=-A+B=0$, so $A=B=1$. Hence $x=e^t+e^{3t}$, $y=-e^t+e^{3t}$. (A1)
6. Check: $\dot x=e^t+3e^{3t}=2x+y$. The eigenvalue $3>0$ means both variables grow as $t\to\infty$.

### Example 3: damping to the origin (5 marks)

Solve $\dot x=-x+y$, $\dot y=-4x-y$ with $x(0)=1$ and $y(0)=0$. Describe the behaviour as $t\to\infty$.

1. From the first equation, $y=\dot x+x$. Differentiating the first equation: $\ddot x=-\dot x+\dot y=-\dot x-4x-y$. (M1)
2. Substitute $y$: $\ddot x=-\dot x-4x-(\dot x+x)=-2\dot x-5x$, so $\ddot x+2\dot x+5x=0$. (M1, A1)
3. $\lambda^2+2\lambda+5=0$ gives $\lambda=\dfrac{-2\pm\sqrt{4-20}}{2}=-1\pm2i$, so $x=e^{-t}(A\cos2t+B\sin2t)$. (M1)
4. $x(0)=A=1$. Differentiating, $\dot x=e^{-t}\big((-A+2B)\cos2t+(-B-2A)\sin2t\big)$, so
   $$y=\dot x+x=e^{-t}(2B\cos2t-2A\sin2t).$$
   Then $y(0)=2B=0$, so $B=0$. Hence $x=e^{-t}\cos2t$, $y=-2e^{-t}\sin2t$. (A1)
5. Check: $\dot y=2e^{-t}\sin2t-4e^{-t}\cos2t=-4x-y$. Both variables oscillate with period $\pi$ and amplitude shrinking like $e^{-t}$, so $x\to0$ and $y\to0$ as $t\to\infty$.

### Example 4: approach to equilibrium without oscillation (4 marks)

For $\dot x=-2x+y$, $\dot y=x-2y$ with $x(0)=1$ and $y(0)=0$, solve the system and show that $x\to0$ and $y\to0$ without oscillating.

1. $y=\dot x+2x$, so $\ddot x=-2\dot x+\dot y=-2\dot x+x-2y=-2\dot x+x-2(\dot x+2x)=-4\dot x-3x$. Hence $\ddot x+4\dot x+3x=0$. (M1, A1)
2. $(\lambda+1)(\lambda+3)=0$, so $\lambda=-1,-3$ and $x=Ae^{-t}+Be^{-3t}$. (M1)
3. $y=\dot x+2x=(-Ae^{-t}-3Be^{-3t})+(2Ae^{-t}+2Be^{-3t})=Ae^{-t}-Be^{-3t}$.
4. $x(0)=A+B=1$, $y(0)=A-B=0$: $A=B=\tfrac12$. Hence $x=\tfrac12(e^{-t}+e^{-3t})$, $y=\tfrac12(e^{-t}-e^{-3t})$. (A1)
5. Both $e^{-t}$ and $e^{-3t}$ tend to $0$, so $x\to0$ and $y\to0$ with no oscillation. Also $y=\tfrac12e^{-t}(1-e^{-2t})\ge0$ for $t\ge0$: $y$ only touches $0$ at $t=0$.

## Exam technique and mark-scheme wording

- **"Solve the system"**: show the elimination step explicitly. The method mark (M1) is for differentiating one equation and substituting the other; the accuracy mark (A1) is for the correct second-order equation in the single variable.
- **State the second-order equation** when asked: give the form $\ddot x-(a+d)\dot x+(ad-bc)x=0$ with the numbers substituted, then the auxiliary equation.
- **Recover the other variable**: always use the simpler original equation, e.g. $y=\dfrac{\dot x-ax}{b}$, and show the substitution. A correct $x$ with an unrelated $y$ loses the final accuracy mark.
- **Initial conditions**: use both, one for each constant. The error "$\dot x(0)=$ coefficient of the $\sin$ term" is easy to avoid by writing $\dot x(t)$ in full first.
- **"Describe the long-term behaviour"**: name the eigenvalues and translate them, e.g. "the eigenvalues are $-1\pm2i$, so both variables tend to $0$ with decaying oscillations of period $\pi$". A bare "it tends to zero" without the eigenvalue reason may not earn the explanation mark.
- **"Show that $x$ satisfies SHM"**: reach $\ddot x=-\omega^2x$ with $\omega^2>0$ and state $\omega$, as in Example 1.
- **Units and context**: give $t$ in the given time unit, say "rad s$^{-1}$" for $\omega$, and translate back to the model ("the deviations from equilibrium die away within about ...").
- **AO2/AO3 wording**: interpret signs and equilibrium — "the only equilibrium is $(0,0)$ because the determinant is non-zero".

## Common examiner mistakes

1. Not differentiating the first equation before substituting: the bare $\dot x=ax+by$ cannot be solved on its own.
2. Forgetting to substitute for $y$ after replacing $\dot y$: the second-order equation must contain only $x$, $\dot x$ and $\ddot x$.
3. Using $y=\dot x-ax$ when the first equation is $\dot x=ax+by$: it must be divided by $b$, $y=\dfrac{\dot x-ax}{b}$.
4. Choosing the wrong sign in $y$ and so failing the check: always substitute both solutions back into one original equation.
5. Claiming oscillation when the eigenvalues are real: oscillation needs complex eigenvalues; a repeated real root gives a $te^{\lambda t}$ term, not a sine or cosine.
6. Saying "the eigenvalues are negative so it oscillates": negative real eigenvalues mean decay without oscillation; complex eigenvalues with negative real part mean decaying oscillation.
7. Using $T=\pi/\beta$ instead of $T=2\pi/\beta$ for a pure imaginary pair $\pm i\beta$.
8. Writing $\ddot x-(a+d)\dot x+(ad-bc)x=0$ with the wrong sign on the determinant term (forgetting $ad-bc$ not $bc-ad$).

## Self-check quiz

1. Solve $\dot x=y$, $\dot y=-9x$ with $x(0)=2$ and $y(0)=0$. State the period.
2. Solve $\dot x=x+2y$, $\dot y=2x+y$ with $x(0)=1$ and $y(0)=0$.
3. For $\dot x=-x+2y$, $\dot y=-2x-y$, find the eigenvalues and describe the behaviour as $t\to\infty$.
4. Write down the second-order equation satisfied by $x$ for $\dot x=5x-3y$, $\dot y=2x+y$.
5. Solve $\dot x=2x+y$, $\dot y=x+2y$ with $x(0)=1$ and $y(0)=0$.
6. A predator–prey model for small deviations $x$ (prey) and $y$ (predators) from equilibrium gives $\dot x=0.3y$, $\dot y=-0.6x$, with $t$ in years. Show that $x$ satisfies SHM and find the period of the cycle.
7. Which condition on the eigenvalues of the coefficient matrix means both variables approach $0$ without oscillating?
8. A system has eigenvalues $1\pm2i$. Describe the behaviour of the solutions as $t\to\infty$.

```youtube
id: Cs0jFEs2Bvo
title: A-Level Further Maths I9-01 Systems of Differential Equations: Introduction
channel: TLMaths
```

## Self-check answers

1. $\ddot x=\dot y=-9x$, so $\ddot x+9x=0$: $\omega=3$ rad s$^{-1}$, $x=A\cos3t+B\sin3t$, $y=-3A\sin3t+3B\cos3t$. $x(0)=A=2$, $y(0)=3B=0$ so $B=0$. $x=2\cos3t$, $y=-6\sin3t$; period $\dfrac{2\pi}{3}$ s. (M1, A1, A1)
2. $y=\frac12(\dot x-x)$; $\ddot x=\dot x+2\dot y=\dot x+2(2x+y)=\dot x+4x+(\dot x-x)=2\dot x+3x$, so $\ddot x-2\dot x-3x=0$. $\lambda=3,-1$: $x=Ae^{3t}+Be^{-t}$ and $y=\frac12(\dot x-x)=Ae^{3t}-Be^{-t}$. $A+B=1$, $A-B=0$: $A=B=\frac12$, so $x=\frac12(e^{3t}+e^{-t})$, $y=\frac12(e^{3t}-e^{-t})$. (M1, A1, M1, A1)
3. Trace $=-2$, determinant $=5$: $\lambda^2+2\lambda+5=0$, so $\lambda=-1\pm2i$. Complex with negative real part: both variables tend to $0$ with decaying oscillations. (A1, A1)
4. Trace $=5+1=6$, determinant $=5\cdot1-(-3)\cdot2=11$: $\ddot x-6\dot x+11x=0$. (A1)
5. Trace $=4$, determinant $=3$: $\lambda^2-4\lambda+3=0$, $\lambda=1,3$; $y=\dot x-2x$, so $x=Ae^{3t}+Be^t$, $y=Ae^{3t}-Be^t$. $A+B=1$, $A-B=0$: $x=\frac12(e^{3t}+e^t)$, $y=\frac12(e^{3t}-e^t)$. (M1, A1, A1)
6. $\ddot x=0.3\dot y=0.3(-0.6x)=-0.18x$, so $\ddot x+0.18x=0$: SHM with $\omega=\sqrt{0.18}\approx0.424$ yr$^{-1}$. Period $T=\dfrac{2\pi}{0.424}\approx14.8$ years. (M1, A1, A1)
7. Both eigenvalues real and negative. (A1)
8. Complex eigenvalues with positive real part: solutions oscillate with amplitude growing like $e^t$; the system is unstable. (A1)
