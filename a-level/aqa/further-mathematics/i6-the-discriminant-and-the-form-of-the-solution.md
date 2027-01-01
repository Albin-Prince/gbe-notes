**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, I6.

## What you need to know

A **second order linear differential equation with constant coefficients** has the form

$$y''+ay'+by=f(x).$$

To solve the **homogeneous** case $y''+ay'+by=0$ we try $y=e^{mx}$. Substituting gives $(m^2+am+b)e^{mx}=0$, so $m$ must solve the **auxiliary equation**

$$m^2+am+b=0.$$

The roots of this quadratic decide the shape of the **complementary function** (CF), and the single number that decides the roots is its **discriminant**:

$$\Delta=a^2-4b.$$

**Analogy:** the discriminant is a three-way switch on a door. One position gives two separate keys (two real roots), one gives a single key used twice (repeated root), and one gives a key that turns through a quarter circle every time (complex roots, which produce wave terms). Before you solve anything, read the switch.

### The three cases from the discriminant

The quadratic $m^2+am+b=0$ has roots $m=\dfrac{-a\pm\sqrt{\Delta}}{2}$.

| Discriminant | Roots of the auxiliary equation | Complementary function | Shape of the solution |
| --- | --- | --- | --- |
| $\Delta=a^2-4b>0$ | two distinct real roots $m_1,m_2$ | $y_c=Ae^{m_1x}+Be^{m_2x}$ | two exponentials, no oscillation |
| $\Delta=a^2-4b=0$ | one repeated real root $m=-\dfrac a2$ | $y_c=(A+Bx)e^{mx}$ | one exponential with an $x$ factor |
| $\Delta=a^2-4b<0$ | complex roots $\alpha\pm i\beta$, where $\alpha=-\dfrac a2$, $\beta=\dfrac{\sqrt{-\Delta}}{2}$ | $y_c=e^{\alpha x}(A\cos\beta x+B\sin\beta x)$ | decaying or growing waves |

So the sign of $\Delta$ picks the row. If $\Delta$ is a perfect square, the two roots are rational; that only helps the arithmetic, not the case.

### Numbered method: classify and write the CF

1. Write down $a$ and $b$ from $y''+ay'+by=0$ (or $y''+ay'+by=f(x)$: the CF depends only on the left-hand side).
2. Compute $\Delta=a^2-4b$.
3. If $\Delta>0$: solve the auxiliary equation (factorise, or use the formula), then write $y_c=Ae^{m_1x}+Be^{m_2x}$.
4. If $\Delta=0$: the repeated root is $m=-\frac a2$; write $y_c=(A+Bx)e^{mx}$. Never write $Ae^{mx}+Be^{mx}$ here, because that is still just one function.
5. If $\Delta<0$: compute $\alpha=-\frac a2$ and $\beta=\frac{\sqrt{-\Delta}}{2}$; write $y_c=e^{\alpha x}(A\cos\beta x+B\sin\beta x)$. Keep both the $e^{\alpha x}$ factor and both trig terms.
6. If the right-hand side $f(x)$ is not zero, add a particular integral found from the shape of $f(x)$; the discriminant has nothing to do with the PI.

### Finding unknown constants from the required form

Often a question gives the form of the solution and asks for the constants in the equation.

1. Read the roots from the given CF.
2. Rebuild the auxiliary equation from the roots: if the roots are $m_1,m_2$, the quadratic is $(m-m_1)(m-m_2)=0$; if the roots are $\alpha\pm i\beta$, it is $(m-\alpha)^2+\beta^2=0$.
3. Expand and compare with $m^2+am+b=0$ to read off $a$ and $b$.
4. If a condition such as "repeated root" or "oscillatory" is given instead, write it as a condition on $\Delta$: repeated $\Delta=0$, distinct real $\Delta>0$, complex $\Delta<0$.

### Why the discriminant matters before you choose a particular integral

A trial particular integral must be multiplied by $x$ when it repeats a term already in the CF. The discriminant tells you the CF terms in advance: for $f(x)=e^{\lambda x}$, the trial is $Ce^{\lambda x}$ unless $\lambda$ is a root of the auxiliary equation, which you can test by substituting $m=\lambda$ and checking whether it gives zero. For $f(x)=\cos\beta x$ or $\sin\beta x$, the trial needs $x$ when the auxiliary roots are $\pm i\beta$.

### The same switch in mechanics

In a damped spring–mass model $m\ddot x+c\dot x+kx=0$ the auxiliary equation is $m\lambda^2+c\lambda+k=0$, with discriminant $c^2-4mk$. Then $\Delta>0$ is **heavy damping** (no oscillation), $\Delta=0$ is **critical damping** (quickest return without oscillation) and $\Delta<0$ is **light damping** (oscillations that decay). Remember that the letters $a$ and $b$ above stand for the coefficient of the first derivative and the constant term; in mechanics the mass $m$ is a separate letter from the root $m$, so use $\lambda$ for the root there.

## Key terms

| Term | Meaning |
| --- | --- |
| Auxiliary equation | The quadratic $m^2+am+b=0$ from $y''+ay'+by=0$. |
| Discriminant | $\Delta=a^2-4b$, the number that tells you which type of roots the auxiliary equation has. |
| Distinct real roots | Two different real numbers, when $\Delta>0$. |
| Repeated root | The single real root $m=-\frac a2$ used twice, when $\Delta=0$. |
| Complex roots | The conjugate pair $\alpha\pm i\beta$ with $\beta\ne0$, when $\Delta<0$. |
| Complementary function (CF) | The general solution of the homogeneous equation, with constants $A$ and $B$. |
| Oscillatory | A solution containing $\cos\beta x$ and $\sin\beta x$, so it repeats. |
| Resonant (clash) case | A trial PI that duplicates a CF term and so must be multiplied by $x$. |
| Heavy damping | $\Delta>0$ in the damped spring–mass model: two real negative roots, no oscillation. |
| Critical damping | $\Delta=0$: repeated negative root, the fastest non-oscillatory return to equilibrium. |
| Light damping | $\Delta<0$ with negative real part: decaying oscillations. |
| Rebuilding the equation | Forming $m^2+am+b$ from given roots to find unknown constants. |

## Worked examples

### Example 1: classify three equations and write each CF (4 marks)

Write down the form of the complementary function for (a) $y''-5y'+6y=0$, (b) $y''+6y'+9y=0$, (c) $y''+2y'+5y=0$.

1. (a) $a=-5$, $b=6$: $\Delta=(-5)^2-4(6)=25-24=1>0$. Roots from $m^2-5m+6=(m-2)(m-3)=0$: $m=2,3$. (M1 for $\Delta$, A1 roots) CF: $y_c=Ae^{2x}+Be^{3x}$.
2. (b) $a=6$, $b=9$: $\Delta=36-36=0$. Repeated root $m=-\frac{6}{2}=-3$. (M1) CF: $y_c=(A+Bx)e^{-3x}$. (A1)
3. (c) $a=2$, $b=5$: $\Delta=4-20=-16<0$. Then $\alpha=-\frac{2}{2}=-1$ and $\beta=\frac{\sqrt{16}}{2}=2$. (M1) CF: $y_c=e^{-x}(A\cos 2x+B\sin 2x)$. (A1)

### Example 2: find the constants from the required form (4 marks)

The equation $y''+ky'+4y=0$ has constant $k$. Find the values of $k$ for which the general solution (a) has a repeated root, (b) oscillates, (c) is the sum of two distinct exponentials.

1. Here $a=k$ and $b=4$, so $\Delta=k^2-16$. (M1)
2. (a) Repeated root: $\Delta=0$, so $k^2-16=0$ and $k=\pm4$. (A1) Check: $k=4$ gives $(m+2)^2$, repeated root $-2$; $k=-4$ gives $(m-2)^2$, repeated root $2$.
3. (b) Oscillatory: $\Delta<0$, so $k^2<16$, that is $-4<k<4$. (A1)
4. (c) Two distinct real roots: $\Delta>0$, so $k<-4$ or $k>4$. (A1)

### Example 3: rebuild the equation from the CF (4 marks)

A solution of $y''+ay'+by=0$ has the form $y=e^{-2x}(A\cos 3x+B\sin 3x)$. Find $a$ and $b$.

1. Compare with $e^{\alpha x}(A\cos\beta x+B\sin\beta x)$: $\alpha=-2$ and $\beta=3$, so the roots are $m=-2\pm 3i$. (M1)
2. The auxiliary equation is $(m+2)^2+3^2=0$. (M1)
3. Expand: $m^2+4m+4+9=m^2+4m+13=0$. (A1)
4. Compare with $m^2+am+b=0$: $a=4$, $b=13$. (A1)
5. Check with the discriminant: $\Delta=4^2-4(13)=16-52=-36<0$, and $\alpha=-\frac{4}{2}=-2$, $\beta=\frac{\sqrt{36}}{2}=3$, as required.

### Example 4: damping switch in a spring–mass model (4 marks)

A mass of $1$ kg on a spring of stiffness $9$ N/m moves on a smooth horizontal surface with damping constant $c$ N s/m. Its displacement $x$ satisfies $\ddot x+c\dot x+9x=0$. Find the value of $c$ for critical damping, and classify $c=2$ and $c=8$.

1. The auxiliary equation is $\lambda^2+c\lambda+9=0$, so $\Delta=c^2-4(1)(9)=c^2-36$. (M1)
2. Critical damping: $\Delta=0$, so $c^2=36$ and $c=6$ (take the positive value, since $c\ge0$). (A1)
3. $c=2$: $\Delta=4-36=-32<0$, so light damping: decaying oscillations. (A1)
4. $c=8$: $\Delta=64-36=28>0$, so heavy damping: no oscillation. (A1)

## Exam technique and mark-scheme wording

- **Always write $\Delta=a^2-4b$ explicitly** before quoting the CF form; that line is often the first method mark, and it shows the examiner which row of the table you are using.
- Say "The auxiliary equation is $m^2+am+b=0$" and "$\Delta=\dots>0$, so the roots are real and distinct". Naming the case earns explanation credit and protects the accuracy marks that follow.
- Write the CF with a full sentence: "Hence $y_c=Ae^{2x}+Be^{3x}$". If you only write the roots, you can lose the accuracy mark for the CF.
- In the repeated-root case write $(A+Bx)e^{mx}$, **not** $Ae^{mx}+Be^{mx}$; a repeated root gives one independent exponential and the second solution comes from $x$ times it.
- In the complex case keep $e^{\alpha x}$ as well as $\cos\beta x$ and $\sin\beta x$. A CF with only $\cos$ and $\sin$ is wrong when $\alpha\ne0$.
- When a question says "state the form of the complementary function", you only need the shape with $A$ and $B$; when it says "find the general solution", you must also include the particular integral and any constants required by initial conditions.
- For "find $k$ such that the solution oscillates", write the inequality $\Delta<0$ and solve it; do not test sample values and hope.
- When building an equation from a CF, show $(m-m_1)(m-m_2)=0$ or $(m-\alpha)^2+\beta^2=0$ before expanding. This earns the method mark even if the expansion slips.
- AO2 reasoning marks come from linking the discriminant to the meaning: "$\Delta<0$, so the roots are complex and the solution contains sine and cosine terms, so the motion oscillates".

## Common examiner mistakes

1. **Using the wrong discriminant.** It is $a^2-4b$ for $m^2+am+b=0$, not $b^2-4ac$ copied from a different context, and not $a^2+4b$.
2. **Writing $Ae^{mx}+Be^{mx}$ for a repeated root.** This collapses to $(A+B)e^{mx}$, which has only one constant; use $(A+Bx)e^{mx}$.
3. **Dropping $e^{\alpha x}$ in the complex case.** For roots $-1\pm2i$ the CF is $e^{-x}(A\cos2x+B\sin2x)$, not $A\cos2x+B\sin2x$.
4. **Wrong $\beta$ from $\Delta<0$.** With $\Delta<0$, $\beta=\frac{\sqrt{-\Delta}}{2}$; for example $\Delta=-16$ gives $\beta=2$, not $4$ or $16$.
5. **Sign error in $\alpha$.** $\alpha=-\frac a2$: for $a=4$ the roots have real part $-2$, not $+2$.
6. **Forgetting that $\Delta>0$ includes negative roots.** Two distinct real roots may both be negative, zero or of opposite sign; "distinct" does not mean "positive".
7. **Mixing the discriminant with the PI.** The discriminant decides the CF only; the trial particular integral depends on $f(x)$ and whether it clashes with a CF term.
8. **Quoting $\Delta$ without the equation.** In $y''+ky'+4y=0$ the constant $b$ is $4$ even though $k$ multiplies $y'$; match coefficients to the template $y''+ay'+by=0$ first.

## Self-check quiz

1. State $\Delta$ and the form of the complementary function for $y''-4y'+3y=0$.
2. Write down the complementary function for $y''+4y'+4y=0$.
3. Find the range of values of $k$ for which $y''+ky'+9y=0$ has complex roots.
4. Find $k$ so that $y''-6y'+ky=0$ has a repeated root.
5. Write down the complementary function for $y''+y=0$.
6. The equation $y''+ay'+by=0$ has complementary function $y_c=(A+Bx)e^{4x}$. Find $a$ and $b$.
7. Solve $y''+4y'+13y=0$.
8. For $\ddot x+c\dot x+4x=0$, classify the damping when $c=2$, $c=4$ and $c=6$.

```youtube
id: xH4APTnKj_A
title: A-Level Further Maths I4-09 2nd Order Differential Equations: Homogeneous Equation Cases
channel: TLMaths
```

## Self-check answers

1. $a=-4$, $b=3$: $\Delta=16-12=4>0$, roots $m=1$ and $m=3$, so $y_c=Ae^{x}+Be^{3x}$. (M1 $\Delta$, A1 CF)
2. $\Delta=16-16=0$, repeated root $m=-2$, so $y_c=(A+Bx)e^{-2x}$. (M1, A1)
3. $\Delta=k^2-36<0$, so $k^2<36$ and $-6<k<6$. (M1, A1)
4. $\Delta=36-4k=0$, so $k=9$. (M1, A1)
5. $\Delta=0-4=-4<0$, $\alpha=0$, $\beta=1$, so $y_c=A\cos x+B\sin x$. (M1, A1)
6. Repeated root $4$: auxiliary equation $(m-4)^2=m^2-8m+16=0$, so $a=-8$ and $b=16$. (M1, A1, A1)
7. $\Delta=16-52=-36<0$, $\alpha=-2$, $\beta=3$, so $y=e^{-2x}(A\cos3x+B\sin3x)$. (M1 for $\Delta$, A1 $\alpha$, A1 $\beta$, A1 answer)
8. $\Delta=c^2-16$. $c=2$: $\Delta=-12<0$, light damping (oscillatory). $c=4$: $\Delta=0$, critical damping. $c=6$: $\Delta=20>0$, heavy damping. (M1, A1, A1, A1)
