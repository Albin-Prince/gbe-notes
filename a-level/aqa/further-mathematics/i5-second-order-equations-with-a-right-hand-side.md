**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, I5.

## What you need to know

A **differential equation** links an unknown function $y(x)$ with its derivatives. A **second order linear differential equation with constant coefficients** has the form

$$y''+ay'+by=f(x),$$

where $a$ and $b$ are given constants and $f(x)$ is a given function of $x$, called the **right-hand side**. Equation (1) is **homogeneous** when $f(x)=0$: its solutions are found from the **complementary function** (CF). When $f(x)$ is not zero the equation is **non-homogeneous**, and we add a **particular integral** (PI), which is one function that satisfies the full equation.

**Analogy:** think of tapping a radio. Tap the set and it rings at its own natural pitch — that is the CF, the part that ignores the right-hand side. Switch on the broadcast and the speaker gives out a steady sound driven by the signal — that is the PI. With both happening you hear the sum.

### Why the general solution is $y=y_c+y_p$

1. Differentiation is linear: the derivative of a sum is the sum of the derivatives.
2. If $y_c$ makes the left-hand side zero and $y_p$ makes the left-hand side equal to $f(x)$, then $y_c+y_p$ makes the left-hand side equal to $f(x)$.
3. The difference of any two solutions solves the homogeneous equation, so every solution has the form $y=y_c+y_p$.
4. The general solution is $y=y_c+y_p$. The two arbitrary constants $A$ and $B$ live in the CF only.

### Step 1: find the CF from the auxiliary equation

1. Write the homogeneous version $y''+ay'+by=0$.
2. Try $y=e^{mx}$. Then $(m^2+am+b)e^{mx}=0$, so $m$ must satisfy the **auxiliary equation** $m^2+am+b=0$.
3. Solve it and write the CF from the roots:
   - distinct real roots $m_1,m_2$: $y_c=Ae^{m_1x}+Be^{m_2x}$;
   - repeated root $m$: $y_c=(A+Bx)e^{mx}$;
   - complex roots $\alpha\pm i\beta$: $y_c=e^{\alpha x}(A\cos\beta x+B\sin\beta x)$.

The discriminant $\Delta=a^2-4b$ decides which case you are in (see the I6 note).

### Step 2: choose a trial form for the PI

The trial depends only on the shape of $f(x)$.

| Right-hand side $f(x)$ | First trial for $y_p$ |
| --- | --- |
| polynomial of degree $n$ | a polynomial of degree $n$ with all lower terms, for example $Cx+D$ for $4x+1$ or $Cx^2+Dx+E$ for $3x^2-1$ |
| $ke^{\lambda x}$ | $Ce^{\lambda x}$ |
| $k\cos\lambda x$ or $k\sin\lambda x$ | $C\cos\lambda x+D\sin\lambda x$ (always include both) |
| a sum of such terms | add the separate trials, one for each term |

### Step 3: adjust the trial when it clashes with the CF

If the trial contains a term that already appears in $y_c$, substituting it gives $0=f(x)$ and fails. Multiply the trial by $x$.

- $f(x)=e^{x}$ and $e^{x}$ is in the CF: try $y_p=Cxe^{x}$.
- $f(x)=xe^{mx}$ and $m$ is a repeated root: try $y_p=Cx^2e^{mx}$.
- $f(x)=\cos\beta x$ and $\cos\beta x$ is in the CF: try $y_p=Cx\cos\beta x+Dx\sin\beta x$.
- If $x$ times the trial still clashes (a repeated root and the same exponential), multiply by $x^2$.

### Step 4: substitute, equate coefficients and solve

1. Differentiate the trial twice. Use the product rule if the trial has an $x$ factor.
2. Put $y_p$, $y_p'$ and $y_p''$ into the full equation.
3. Collect the coefficient of each independent function ($e^{3x}$, $x$, a constant, $\cos x$, $\sin x$, and so on) on the left.
4. Equate those coefficients to the numbers on the right and solve for the unknowns in the trial.

### Step 5: write the general solution and apply conditions

Write $y=y_c+y_p$. Use initial conditions (values of $y$ and $y'$ at $x=0$) or boundary conditions (values of $y$ at two values of $x$) only after the general solution is complete.

## Key terms

| Term | Meaning |
| --- | --- |
| Differential equation | An equation relating an unknown function to its derivatives. |
| Second order | The highest derivative present is $y''=\frac{d^2y}{dx^2}$. |
| Linear | $y$, $y'$ and $y''$ appear to the first power, with no products of them. |
| Constant coefficients | The numbers $a$ and $b$ in $y''+ay'+by$ do not depend on $x$. |
| Homogeneous equation | An equation with right-hand side $0$. |
| Non-homogeneous equation | An equation with a non-zero right-hand side $f(x)$. |
| Auxiliary equation | The quadratic $m^2+am+b=0$ whose roots build the CF. |
| Complementary function (CF) | The general solution of the homogeneous equation, containing $A$ and $B$. |
| Particular integral (PI) | One function that satisfies the full equation; it has no arbitrary constants. |
| Trial form | The shape of $y_p$ chosen from $f(x)$, with unknown coefficients to find. |
| Resonance clash | A trial that repeats a term of the CF; it must be multiplied by $x$ (or $x^2$). |
| Initial conditions | Given values of $y$ and $y'$ at one point, used to fix $A$ and $B$. |
| Boundary conditions | Given values of $y$ at two different points, used to fix $A$ and $B$. |
| General solution | $y=y_c+y_p$, containing two arbitrary constants. |

## Worked examples

### Example 1: exponential right-hand side (3 marks)

Solve $y''-3y'+2y=e^{3x}$.

1. $m^2-3m+2=(m-1)(m-2)=0$, so $m=1$ and $m=2$. CF: $y_c=Ae^{x}+Be^{2x}$. (M1 roots, A1 CF)
2. $3$ is not a root, so try $y_p=ke^{3x}$. Then $y_p'=3ke^{3x}$ and $y_p''=9ke^{3x}$. (M1)
3. Substitute: $9ke^{3x}-9ke^{3x}+2ke^{3x}=e^{3x}$, so $2ke^{3x}=e^{3x}$ and $k=\frac12$. (A1)
4. General solution: $y=Ae^{x}+Be^{2x}+\frac12 e^{3x}$. (A1)

### Example 2: polynomial right-hand side with initial conditions (7 marks)

Solve $y''+y'-2y=4x+1$ with $y(0)=0$ and $y'(0)=0$.

1. $m^2+m-2=(m+2)(m-1)=0$, so $y_c=Ae^{-2x}+Be^{x}$. (M1 roots, A1 CF)
2. Try $y_p=cx+d$. Then $y_p'=c$ and $y_p''=0$. Substitute: $c-2(cx+d)=-2cx+(c-2d)$. (M1)
3. Equate to $4x+1$: $-2c=4$, so $c=-2$; then $c-2d=1$ gives $-2-2d=1$, so $d=-\frac32$. (A1, A1)
4. General solution: $y=Ae^{-2x}+Be^{x}-2x-\frac32$.
5. $y(0)=0$ gives $A+B-\frac32=0$, so $A+B=\frac32$. Also $y'=-2Ae^{-2x}+Be^{x}-2$, so $y'(0)=0$ gives $-2A+B-2=0$. (M1)
6. Subtract: $3A=-\frac12$, so $A=-\frac16$, and $B=\frac32+\frac16=\frac53$. Check: $-2(-\frac16)+\frac53-2=\frac13+\frac53-2=0$. (M1, A1)
7. Answer: $y=-\frac16 e^{-2x}+\frac53 e^{x}-2x-\frac32$. (A1)

### Example 3: trigonometric right-hand side (4 marks)

Solve $y''-y'-2y=\cos x$.

1. $m^2-m-2=(m-2)(m+1)=0$, so $y_c=Ae^{2x}+Be^{-x}$. (M1 roots, A1 CF)
2. Try $y_p=C\cos x+D\sin x$. Then $y_p'=-C\sin x+D\cos x$ and $y_p''=-C\cos x-D\sin x$. (M1)
3. Substitute: $(-C-D-2C)\cos x+(-D+C-2D)\sin x=\cos x$, that is $(-3C-D)\cos x+(C-3D)\sin x=\cos x$. (M1)
4. Equate coefficients: $-3C-D=1$ and $C-3D=0$. From the second, $C=3D$; then $-9D-D=1$, so $D=-\frac1{10}$ and $C=-\frac3{10}$. (A1, A1)
5. General solution: $y=Ae^{2x}+Be^{-x}-\frac3{10}\cos x-\frac1{10}\sin x$.

### Example 4: resonance clash (6 marks)

Solve $y''-3y'+2y=e^{x}$.

1. As in Example 1, $m=1$ and $m=2$, so $y_c=Ae^{x}+Be^{2x}$. (M1, A1)
2. $e^x$ is already in the CF, so the trial must be $y_p=Cxe^{x}$. (B1)
3. $y_p'=C(1+x)e^{x}$ and $y_p''=C(2+x)e^{x}$. (M1)
4. Substitute: $Ce^{x}[(x+2)-3(x+1)+2x]=Ce^{x}[-1]$. Equate to $e^{x}$: $C=-1$. (A1)
5. General solution: $y=Ae^{x}+Be^{2x}-xe^{x}$. (A1)

## Exam technique and mark-scheme wording

- Solve the auxiliary equation first and write the CF on its own line; that usually earns the first method mark before you think about $f(x)$.
- Name the trial explicitly: "Try $y_p=Ce^{3x}$" earns the trial mark. If the trial clashes, say so: "Since $m=1$ is a root of the auxiliary equation, try $y_p=kxe^{x}$."
- Differentiate the trial twice and show the substitution. The substitution equation earns an M1 even if the algebra afterwards slips.
- Equate coefficients for every independent function present. If $f(x)$ is $4x+1$, you need two equations; if it is $\cos x$, you need the $\sin x$ coefficient set to $0$ as well.
- "Find the general solution" means $y=y_c+y_p$ with both arbitrary constants. "Particular integral" means the no-constants function $y_p$ only.
- For a sum right-hand side such as $f(x)=4x+1+e^{3x}$, find a PI for each part and add them; say "PI for $4x+1$ is ... and PI for $e^{3x}$ is ...".
- With initial conditions, substitute into the general solution and into its derivative. "Find the particular solution" means apply the conditions and give the final constants.
- Reasoning (AO2) marks come from explaining why the trial is multiplied by $x$; use the words "because $e^x$ is a term of the complementary function, $Ce^x$ would give zero".

## Common examiner mistakes

1. **Missing lower terms in a polynomial trial.** For $4x+1$ the trial must be $cx+d$, and for $x^2$ it must be $cx^2+dx+e$; never just $cx^2$.
2. **Using only $C\cos x$ for a cosine right-hand side.** The $\sin x$ term appears on differentiating, so use $C\cos x+D\sin x$; also match the zero coefficient of $\sin x$.
3. **Ignoring a clash with the CF.** Trying $y_p=ke^{x}$ for $y''-3y'+2y=e^x$ gives $0=e^x$; multiply by $x$ to get $kxe^x$.
4. **Multiplying by $x$ when there is no clash.** This wastes time and gives the wrong PI; check the roots of the auxiliary equation first.
5. **Putting arbitrary constants into the PI.** Constants belong in the CF only; the PI has none.
6. **Applying initial conditions before adding the PI.** The conditions apply to the full general solution $y_c+y_p$.
7. **Forgetting the product rule** when differentiating $kxe^{x}$ or $kx\cos\beta x$.
8. **Adding a constant to a non-homogeneous equation thinking it solves it.** A constant adds $bc$ to the left-hand side, so it is only useful when it matches a polynomial part of $f(x)$.

## Self-check quiz

1. State the form of the complementary function for $y''+y'-6y=0$.
2. Write down a trial particular integral for $y''+4y=3x^2-1$.
3. Explain why $y_p=Ce^{2x}$ cannot be used for $y''-y'-2y=e^{2x}$ and give the correct trial.
4. Solve $y''-4y=e^{2x}$.
5. Find a particular integral of $y''+2y'+y=4e^{-x}$.
6. Find a particular integral of $y''+y=\sin x$.
7. Solve $y''-3y'+2y=5$ with $y(0)=1$ and $y'(0)=0$.
8. Find the general solution of $y''+2y'+5y=10$.

```youtube
id: b94NLEP4TiE
title: A-Level Further Maths I5-01 2nd Order Differential Equations: Introducing Non-Homogeneous DEs
channel: TLMaths
```

```youtube
id: nU0O5ZXjifM
title: A-Level Further Maths I5-10 2nd Order Differential Equations: Particular Integrals Overview
channel: TLMaths
```

## Self-check answers

1. $m^2+m-6=(m+3)(m-2)$, so $m=-3,2$ and $y_c=Ae^{-3x}+Be^{2x}$.
2. $y_p=ax^2+bx+c$ (a full quadratic, degree 2).
3. $m^2-m-2=(m-2)(m+1)$ has root $m=2$, so $e^{2x}$ is in the CF and $Ce^{2x}$ gives $0=e^{2x}$. The trial must be $y_p=Cxe^{2x}$.
4. $m^2-4=0$, so $m=\pm2$ and $y_c=Ae^{2x}+Be^{-2x}$. Since $e^{2x}$ is in the CF, try $y_p=Cxe^{2x}$: $y_p'=C(1+2x)e^{2x}$, $y_p''=C(4+4x)e^{2x}$. Then $y_p''-4y_p=Ce^{2x}[(4+4x)-4x]=4Ce^{2x}$. Set $4C=1$, $C=\frac14$. (M1, A1, M1, A1) Answer $y=Ae^{2x}+Be^{-2x}+\frac14 xe^{2x}$.
5. $m^2+2m+1=(m+1)^2$, repeated root $-1$, and $e^{-x}$ is in the CF, so try $y_p=Cx^2e^{-x}$. Then $y_p'=C(2x-x^2)e^{-x}$ and $y_p''=C(2-4x+x^2)e^{-x}$. The left-hand side is $Ce^{-x}[(2-4x+x^2)+(4x-2x^2)+x^2]=2Ce^{-x}$. Set $2C=4$, $C=2$. (M1, A1, M1, A1) Answer $y_p=2x^2e^{-x}$.
6. $m^2+1=0$ gives $m=\pm i$, and $\sin x$ is in the CF, so try $y_p=Cx\cos x+Dx\sin x$. Then $y_p'=(C+Dx)\cos x+(D-Cx)\sin x$ and $y_p''=(2D-Cx)\cos x+(-2C-Dx)\sin x$. So $y_p''+y_p=2D\cos x-2C\sin x=\sin x$. Hence $D=0$ and $C=-\frac12$. (M1, A1, M1, A1) Answer $y_p=-\frac12 x\cos x$.
7. For $f(x)=5$ try $y_p=k$: $0+0+2k=5$, so $k=\frac52$ and $y_p=\frac52$. CF: $m^2-3m+2=(m-1)(m-2)$, so $y=Ae^{x}+Be^{2x}+\frac52$. $y(0)=1$: $A+B+\frac52=1$, so $A+B=-\frac32$. $y'=Ae^{x}+2Be^{2x}$; $y'(0)=0$ gives $A+2B=0$, so $B=\frac32$ and $A=-3$. (M1, A1, M1, M1, A1) Answer $y=-3e^{x}+\frac32 e^{2x}+\frac52$.
8. CF: $m^2+2m+5=0$ gives $m=-1\pm2i$, so $y_c=e^{-x}(A\cos2x+B\sin2x)$. For $f(x)=10$ try $y_p=k$: $0+0+5k=10$, so $k=2$. (M1, A1) Answer $y=e^{-x}(A\cos2x+B\sin2x)+2$.
