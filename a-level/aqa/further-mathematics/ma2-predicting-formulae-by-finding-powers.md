**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MA2.

## What you need to know

Every physical quantity has **dimensions**, the powers of mass $[M]$, length $[L]$ and time $[T]$ it is built from: velocity $LT^{-1}$, acceleration $LT^{-2}$, force $MLT^{-2}$, energy $ML^2T^{-2}$. Because any equation must be dimensionally consistent, you can use dimensions backwards: assume a quantity depends on a list of variables, write "power law with unknown indices", and find the indices by matching powers of $M$, $L$ and $T$.

**Analogy:** if a cake costs "so much per kilogram, so much per hour and so much per tray", the bill must balance in each of the three currencies separately. Dimensions are three currencies; every term must have the same number of each.

### 1. The assumption

Suppose a quantity $Q$ depends only on variables $A$, $B$, $C$. Assume

$$Q=kA^aB^bC^c,$$

where $k$ is a **dimensionless constant** and $a$, $b$, $c$ are unknown numbers to be found. $k$ may be a pure number such as $\frac12$ or $2\pi$, or a constant found by experiment.

Write the dimensions of both sides, for example

$$[Q]=[A]^a[B]^b[C]^c.$$

The unknown constant $k$ disappears here: it has no dimensions and cannot affect the comparison.

### 2. Numbered method: predict a formula

1. **List the variables** the quantity could depend on and write each one's dimensions: length $L$, mass $M$, time $T$, or combinations such as $g$ with $LT^{-2}$.
2. **Write the assumed form:** $Q=kA^aB^bC^c$.
3. **Take dimensions of both sides** and replace each quantity by its dimensions.
4. **Compare powers of $M$ separately, $L$ separately and $T$ separately.** Each gives a linear equation in $a$, $b$, $c$. If a letter such as $M$ is missing from one side, its power there is $0$.
5. **Solve the simultaneous equations** for the indices.
6. **Write the result** $Q=kA^aB^bC^c$ with the indices found.
7. **State clearly** that $k$ is dimensionless and must be found by experiment or theory.

### 3. An example of the comparison

For the period of a pendulum, $T=k\,l^a g^b m^c$ with $l$ a length, $g$ $LT^{-2}$ and $m$ a mass:

$$T^1 = L^a (LT^{-2})^b M^c = M^c L^{a+b} T^{-2b}.$$

Compare each dimension:

- $M$: left has $M^0$, right has $M^c$, so $c=0$.
- $L$: left has $L^0$, right has $L^{a+b}$, so $a+b=0$.
- $T$: left has $T^1$, right has $T^{-2b}$, so $-2b=1$.

From the last equation $b=-\frac12$, then $a=-b=\frac12$, and $c=0$. Hence

$$T=k\,l^{1/2}g^{-1/2}m^0=k\sqrt{\frac{l}{g}}.$$

The mass does not appear; the period of a simple pendulum is independent of mass, which agrees with experiment.

### 4. Solving the simultaneous equations reliably

Always write a full set of three equations, one per dimension, even when a dimension is absent:

- missing dimension on the left means power $0$;
- negative powers on the right, such as $T^{-2b}$, become ordinary equations with the right sign;
- the equations are linear in the indices $a$, $b$, $c$, so solve by substitution or elimination.

### 5. What dimensional analysis cannot do

- It cannot find the dimensionless constant $k$. For a small-angle pendulum, $k=2\pi$; for the speed of a wave on a string, $k=1$. Only experiment or a full theory gives these.
- It cannot find the form of a dimensionless part of a formula, such as $\sin\theta$ or $\ln x$, because these do not change dimensions.
- It gives the wrong answer if the list of variables is wrong. Omit a variable that matters, and the prediction will be wrong; include an irrelevant one, and its index comes out as $0$, which is a useful check.
- A dimensionally correct formula can still be out by a dimensionless factor.

## Key terms

| Term | Meaning |
| --- | --- |
| Dimension | The powers of $M$, $L$, $T$ of a quantity, written $M^aL^bT^c$. |
| Predictors | The variables chosen as the only ones the quantity depends on. |
| Power law | An assumed form $Q=kA^aB^bC^c$ with unknown indices. |
| Index | The power $a$, $b$ or $c$ of a variable in the assumed form. |
| Dimensionless constant | A constant with no dimensions, such as $\frac12$ or $2\pi$; not found by dimensional analysis. |
| Dimensional equation | The equation obtained by replacing quantities in the assumed form by their dimensions. |
| Consistency | Every term of an equation has the same dimensions. |
| Simultaneous equations | The equations from comparing powers of $M$, $L$, $T$; solved together for the indices. |
| Empirical constant | A number found by experiment, for example the constant in a drag law. |
| Proportionality | The statement that one quantity is a constant times a power of another; $Q\propto\sqrt{l/g}$. |
| Assumption | A statement taken as true for the model, such as "the period depends only on $l$, $g$ and $m$". |
| Limitation | Something the method cannot do, such as finding the value of $k$. |

## Worked examples

### Example 1: period of a simple pendulum (6 marks)

The period $T$ of a simple pendulum may depend on its length $l$, the acceleration due to gravity $g$ and the mass $m$. Assume $T=k\,l^a g^b m^c$ and find $T$.

1. Dimensions: $[T]=T$, $[l]=L$, $[g]=LT^{-2}$, $[m]=M$ (B1).
2. Substitute: $T=k(L)^a(LT^{-2})^b(M)^c=M^cL^{a+b}T^{-2b}$ (M1).
3. Compare $M$: $c=0$ (B1).
4. Compare $L$: $a+b=0$ (B1).
5. Compare $T$: $-2b=1$, so $b=-\frac12$ and $a=\frac12$ (M1).
6. Hence $T=k\sqrt{l/g}$, where $k$ is a dimensionless constant found by experiment (for small oscillations $k=2\pi$) (A1).

### Example 2: mass on a spring (5 marks)

The period $T$ of oscillation of a mass $m$ on a spring of stiffness $k_s$ (force per unit extension) depends only on $m$ and $k_s$. Show that $T=C\sqrt{m/k_s}$.

1. $[m]=M$ and $[k_s]=[F]/[x]=MLT^{-2}/L=MT^{-2}$ (B1).
2. Assume $T=C\,m^a k_s^b$: $T=M^a(MT^{-2})^b=M^{a+b}T^{-2b}$ (M1).
3. Powers of $M$: $a+b=0$. Powers of $T$: $-2b=1$ (M1).
4. So $b=-\frac12$ and $a=\frac12$ (A1).
5. Hence $T=C\,m^{1/2}k_s^{-1/2}=C\sqrt{m/k_s}$ (A1).

### Example 3: speed of waves on a string (5 marks)

The speed $v$ of a transverse wave on a string depends on the tension $F$ and the mass per unit length $\mu$. Find the form of $v$.

1. $[v]=LT^{-1}$, $[F]=MLT^{-2}$, $[\mu]=[m]/[l]=ML^{-1}$ (B1).
2. Assume $v=KF^a\mu^b$: $LT^{-1}=(MLT^{-2})^a(ML^{-1})^b=M^{a+b}L^{a-b}T^{-2a}$ (M1).
3. Compare $T$: $-2a=-1$, so $a=\frac12$ (M1).
4. Compare $M$: $a+b=0$, so $b=-\frac12$ (A1).
5. Check $L$: $a-b=\frac12-(-\frac12)=1$, which matches. Hence $v=K\sqrt{F/\mu}$ (A1).

### Example 4: drag force on a body (5 marks)

The drag force $F$ on a body moving through a fluid depends on the fluid density $\rho$, the speed $v$ and the cross-sectional area $A$. Assume $F=k\rho^a v^b A^c$ and find the formula.

1. $[F]=MLT^{-2}$, $[\rho]=ML^{-3}$, $[v]=LT^{-1}$, $[A]=L^2$ (B1).
2. Substitute: $MLT^{-2}=(ML^{-3})^a(LT^{-1})^b(L^2)^c=M^aL^{-3a+b+2c}T^{-b}$ (M1).
3. Compare $M$: $a=1$. Compare $T$: $-b=-2$, so $b=2$ (M1).
4. Compare $L$: $-3a+b+2c=1$, so $-3+2+2c=1$ and $c=1$ (A1).
5. Hence $F=k\rho v^2A$, where $k$ is a dimensionless constant such as $\frac12 C_D$ for a given shape (A1).

## Exam technique and mark-scheme wording

- **"Assuming that $T$ depends only on ..., use dimensional analysis to find the form of $T$."** Start with the stated assumption: write $T=k\,l^a g^b m^c$. State the dimensions of each variable. Compare $M$, $L$ and $T$ in separate lines and label each line ($M$: ..., $L$: ..., $T$: ...).
- The method marks are for the dimensional equation and for at least one correct comparison; the accuracy marks are for the indices and the final formula.
- **Always state that $k$ is dimensionless.** An answer such as "$T=\sqrt{l/g}$" loses a mark if it silently drops the constant; write "$T=k\sqrt{l/g}$, where $k$ is a dimensionless constant to be found by experiment".
- If an index comes out as $0$, say what it means: "the quantity is independent of mass". This earns the interpretation mark.
- **"Explain why dimensional analysis cannot give the value of $k$."** Answer: $k$ has no dimensions, so it cancels from the dimensional equation and cannot be found by comparing dimensions.
- **"Criticise the model."** Say that dimensional analysis assumes the listed variables are the only ones that matter, that the constant is unknown and that dimensionless factors cannot be checked.
- AO3 questions often ask you to use the result: for example, "Hence explain why the period on the Moon is longer". Since $T\propto g^{-1/2}$, a smaller $g$ gives a longer period.

## Common examiner mistakes

1. Leaving the dimensionless constant out of the final formula. Correct: write $T=k\sqrt{l/g}$ and define $k$.
2. Treating $k$ as having dimensions and trying to find its value. Correct: $k$ is dimensionless and cancels from the comparison.
3. Writing the wrong dimensions for $g$ or for a spring constant: $[g]=LT^{-2}$ and $[k_s]=MT^{-2}$, not $LT^{-1}$ or $MLT^{-2}$.
4. Failing to write an equation for the missing dimension. Correct: if $M$ does not appear on the left, its power there is $0$, giving an equation such as $a+b=0$.
5. Sign errors when comparing powers: $T^{-2b}=T^1$ gives $b=-\frac12$, not $b=\frac12$.
6. Assuming the formula is proved once the indices are found. Correct: dimensional analysis only finds the form up to the dimensionless constant.
7. Including a variable that does not matter and not noticing that its index is $0$. Correct: state that the quantity is independent of it.
8. Forgetting to check the third dimension after finding two indices. Correct: substitute back to confirm the last equation is satisfied.

## Self-check quiz

1. The period $T$ of a simple pendulum depends on length $l$ and $g$. Use dimensions to find the form of $T$.
2. The speed $v$ of a wave on a string depends on tension $F$ and mass per unit length $\mu$. Show that $v\propto\sqrt{F/\mu}$.
3. The period $T$ of a mass $m$ on a spring of stiffness $k_s$ is $T=C m^a k_s^b$. Find the indices.
4. The drag force $F$ on a body depends on density $\rho$, speed $v$ and area $A$. Show that $F\propto\rho v^2A$.
5. Explain why dimensional analysis cannot find the dimensionless constant $k$.
6. In question 1 the derivation gives the power of mass as $c=0$. What does this tell you physically?
7. A quantity $Q$ is $Q=k\,a^p b^q$, where $a$ is a length, $b$ is a time and $Q$ is an acceleration. Find $p$ and $q$.
8. On the Moon $g$ is about $\frac16$ of its value on Earth. A pendulum has period $T$ on Earth. Find its period on the Moon in terms of $T$.

```youtube
id: cAk0P4RlpfI
title: OCR MEI Mechanics Minor H: Dimensional Analysis: 08 Finding the Form of a Relationship Example 1
channel: TLMaths
```

## Self-check answers

1. $T=k\,l^a g^b$: $T=L^{a+b}T^{-2b}$, so $a+b=0$ and $-2b=1$ (M1). Hence $b=-\frac12$, $a=\frac12$ and $T=k\sqrt{l/g}$ (A1, A1).
2. $[v]=LT^{-1}$, $[F]=MLT^{-2}$, $[\mu]=ML^{-1}$ (B1). $LT^{-1}=M^{a+b}L^{a-b}T^{-2a}$ gives $a=\frac12$, $b=-\frac12$ (M1, A1); check $L$: $\frac12+\frac12=1$ ✓, so $v=K\sqrt{F/\mu}$ (A1).
3. $T=M^{a+b}T^{-2b}$: $a+b=0$ and $-2b=1$ (M1), so $a=\frac12$, $b=-\frac12$; $T=C\sqrt{m/k_s}$ (A1).
4. $MLT^{-2}=M^aL^{-3a+b+2c}T^{-b}$ (M1): $a=1$, $b=2$ (B1), $-3+2+2c=1$ gives $c=1$ (A1), so $F=k\rho v^2A$.
5. $k$ is dimensionless (power $0$ of each of $M$, $L$, $T$), so it does not appear in the dimensional equation and cannot be found from it (B1, B1).
6. The period does not depend on the mass; mass cancels out of the formula (B1).
7. $[Q]=LT^{-2}=L^p T^q$, so $p=1$ and $q=-2$ (M1, A1).
8. $T=k\sqrt{l/g}$ so $T\propto g^{-1/2}$ (M1). With $g$ divided by 6, $T$ is multiplied by $\sqrt6\approx2.45$ (M1, A1): $T_{\text{Moon}}=\sqrt6\,T$.
