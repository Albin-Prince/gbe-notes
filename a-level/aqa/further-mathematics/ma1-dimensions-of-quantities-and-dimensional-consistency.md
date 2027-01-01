**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MA1.

## What you need to know

Mechanics measures quantities in units: metres for length, kilograms for mass, seconds for time. Behind the units sits a simpler idea: **dimensions**. The dimensions of a quantity tell you which powers of mass, length and time it is built from, regardless of the units chosen.

**Analogy:** think of a recipe written in "parts". The units are which cup you use (millilitres or pints); the dimensions are the parts themselves: so many of mass, so many of length, so many of time. Change the cup and the numbers change; the parts do not.

### 1. Base dimensions

There are three base dimensions. Each is written in square brackets with a capital letter:

- $[M]$ for mass,
- $[L]$ for length,
- $[T]$ for time.

The dimensions of any quantity $Q$ are written $[Q]$ and have the form $M^a L^b T^c$, where $a$, $b$, $c$ are numbers (positive, negative, zero or fractions). For example, speed is the distance travelled divided by the time taken, so $[v]=[L][T]^{-1}=LT^{-1}$.

### 2. Dimensions of common quantities

Build each one from its defining equation. Force, for instance, is mass times acceleration: $[F]=[M][LT^{-2}]=MLT^{-2}$.

| Quantity | Defining equation | Dimensions |
| --- | --- | --- |
| Speed, velocity | distance / time | $LT^{-1}$ |
| Acceleration | velocity / time | $LT^{-2}$ |
| Force, weight, tension | mass × acceleration | $MLT^{-2}$ |
| Impulse, momentum | force × time, or mass × velocity | $MLT^{-1}$ |
| Work, energy, kinetic energy | force × distance, $\frac12 mv^2$ | $ML^2T^{-2}$ |
| Power | work / time | $ML^2T^{-3}$ |
| Pressure, stress | force / area | $ML^{-1}T^{-2}$ |
| Density | mass / volume | $ML^{-3}$ |
| Moment of a force, torque | force × distance | $ML^2T^{-2}$ |
| Angular speed | angle / time | $T^{-1}$ |
| Frequency | 1 / period | $T^{-1}$ |
| Acceleration due to gravity $g$ | acceleration | $LT^{-2}$ |
| Spring constant (stiffness) | force / extension | $MT^{-2}$ |

Some quantities are **dimensionless**: they are pure numbers with dimensions $M^0L^0T^0$. Angles, $\sin\theta$, $\cos\theta$, $\tan\theta$, ratios such as $e$, all trigonometric values, probabilities and the coefficient of friction are dimensionless. The number $\frac12$ or $\pi$ in a formula is dimensionless too.

### 3. The three rules of dimensions

1. **Multiplication and division combine dimensions.** Multiply: add the powers. Divide: subtract the powers. So $[v^2]=[v]^2=L^2T^{-2}$ and $[m/v]=[M][LT^{-1}]^{-1}=ML^{-1}T$.
2. **Addition and subtraction need identical dimensions.** Every term in a sum, and both sides of an equation, must have the same dimensions. You cannot add a length to a time.
3. **Functions need dimensionless arguments.** The input of $\sin$, $\cos$, $\log$, $e^{\,x}$ and $\sqrt{\phantom{x}}$ must be dimensionless, and a power such as $x^n$ needs $[x]^n$.

### 4. Numbered method: find the dimensions of a quantity

1. Write the quantity as a formula in simpler quantities: momentum $=$ mass $\times$ velocity.
2. Write the dimensions of each simpler quantity: $[m]=M$ and $[v]=LT^{-1}$.
3. Multiply or divide, adding or subtracting the powers of $M$, $L$ and $T$.
4. Write the answer in square brackets: $[p]=MLT^{-1}$.
5. Check that a dimensionless quantity needs no letters, and that negative powers stay in the same line, for example $L^{-1}$.

### 5. Numbered method: check an equation for dimensional consistency

1. Find the dimensions of each separate term in the equation, working one term at a time. Include constants such as $\frac12$ only if they multiply a dimensional quantity.
2. Write the dimensions under each term.
3. Compare the powers of $M$, $L$ and $T$ separately on both sides.
4. If every term has the same dimensions, the equation is **dimensionally consistent**. If any term differs, the equation is **impossible**.
5. State the conclusion: "consistent" or "not consistent" in words.

### 6. What consistency can and cannot prove

Consistency is **necessary** but not **sufficient**. The equation $s=ut+at^2$ is dimensionally consistent ($[L]$, and $[at^2]=LT^{-2}\times T^2=L$), yet it is wrong: the correct equation has $\frac12 at^2$. The missing $\frac12$ is dimensionless, so dimensions cannot detect it. Similarly, dimensions cannot find the value of $2\pi$ in the period of a pendulum, nor tell you whether a formula should contain $\sin\theta$ or $1-\cos\theta$.

## Key terms

| Term | Meaning |
| --- | --- |
| Dimension | The powers of mass, length and time that a quantity is built from, written $M^aL^bT^c$. |
| Base dimension | One of $M$, $L$, $T$ from which all others are built. |
| $[Q]$ | Notation meaning "the dimensions of the quantity $Q$". |
| Dimensional consistency | State of an equation in which every term has the same dimensions. |
| Dimensionless | Having dimensions $M^0L^0T^0$; a pure number, such as an angle or a ratio. |
| Derived quantity | A quantity defined by an equation in other quantities, such as force from mass and acceleration. |
| Unit | The scale in which a quantity is measured (metre, newton, second); different from its dimension. |
| Defining equation | The equation used to build a derived quantity's dimensions, for example $F=ma$. |
| Dimensional analysis | Using dimensions to find the dimensions of a quantity, check an equation or predict a formula. |
| Variable force | A force that changes with time or position, so its impulse is found by integration. |

## Worked examples

### Example 1: dimensions of a drag-law constant (4 marks)

A body moving through a fluid experiences a drag force $F$ modelled by $F=kv^2$, where $v$ is the speed and $k$ is a constant. Find the dimensions of $k$.

1. Dimensions of force: $[F]=[m][a]=MLT^{-2}$ (M1).
2. Dimensions of $v^2$: $[v]^2=(LT^{-1})^2=L^2T^{-2}$ (M1).
3. Rearrange: $k=F/v^2$, so $[k]=[F]/[v^2]$ (M1).
4. Substitute and subtract powers: $[k]=\dfrac{MLT^{-2}}{L^2T^{-2}}=ML^{-1}$ (A1).

So $k$ has dimensions $ML^{-1}$, which is mass per unit length.

### Example 2: show that a suvat equation is consistent (3 marks)

Show that $s=ut+\frac12 at^2$ is dimensionally consistent.

1. Left-hand side: $[s]=L$ (B1).
2. First term on the right: $[ut]=[u][t]=(LT^{-1})(T)=L$ (M1).
3. Second term: $[at^2]=[a][t]^2=(LT^{-2})(T^2)=L$ (M1).
4. All three terms have dimensions $L$, so the equation is dimensionally consistent.

### Example 3: a formula that cannot be correct (4 marks)

The period $T$ of a pendulum is proposed as $T=2\pi\sqrt{m/g}$, where $m$ is the mass and $g$ is the acceleration due to gravity. Show that this formula cannot be correct.

1. Dimensions of mass: $[m]=M$. Dimensions of $g$: $[g]=LT^{-2}$ (B1).
2. Dimensions of the ratio: $[m/g]=M/(LT^{-2})=MT^2L^{-1}$ (M1).
3. Take the square root (halve every power): $[m/g]^{1/2}=M^{1/2}T L^{-1/2}$ (M1).
4. The right-hand side has dimensions $M^{1/2}TL^{-1/2}$, but the left-hand side has dimensions $T$. They differ (both in powers of $M$ and $L$), so the formula is impossible (A1).

### Example 4: finding two unknown dimensions (5 marks)

In an energy equation $E=A+Bv^2$, $E$ is energy, $v$ is speed and $A$ and $B$ are constants. Find the dimensions of $A$ and $B$.

1. Energy: $[E]=ML^2T^{-2}$ (B1).
2. Terms added together must have the same dimensions, so $[A]=[E]=ML^2T^{-2}$ (M1, A1).
3. The term $Bv^2$ also has dimensions of energy: $[B][v^2]=ML^2T^{-2}$ (M1).
4. $[v^2]=L^2T^{-2}$, so $[B]=ML^2T^{-2}/L^2T^{-2}=M$ (A1).

## Exam technique and mark-scheme wording

- **"Determine the dimensions of ..."**: write $[Q]=$ first, then show the formula you use. Each correct dimension symbol earns a method mark; the final answer earns accuracy.
- **"Show that the equation is dimensionally consistent"**: show all three (or both) terms with their dimensions. Write a final sentence, for example "all terms have dimensions $L$, so the equation is dimensionally consistent".
- **"Show that the equation cannot be correct"**: show the dimensions of both sides, compare the powers of $M$, $L$ and $T$, then write "the dimensions differ, so the equation is not dimensionally consistent".
- **"Explain why dimensional analysis cannot check the constant"**: say that dimensionless constants, such as $\frac12$ or $2\pi$, do not change dimensions, so consistency cannot verify them.
- Do not write units as dimensions: $[F]=MLT^{-2}$, not N. Units may be stated separately, for example "the unit is N m$^{-1}$".
- **Allow** equivalent notation such as $[F]=MLT^{-2}=[M][L][T]^{-2}$. **Do not accept** an answer that gives only units when dimensions are requested.
- AO2 questions often ask you to criticise a student's statement; a full answer says "consistent but not necessarily correct" and gives a reason.

## Common examiner mistakes

1. Writing units instead of dimensions: "N" or "kg m s$^{-2}$" is not a dimension. Correct: $[F]=MLT^{-2}$.
2. Giving $g$ the dimensions $LT^{-1}$. Correct: $g$ is an acceleration, so $[g]=LT^{-2}$.
3. Thinking that dimensionless constants such as $\frac12$, $\pi$ or $\sin\theta$ affect the dimensions. Correct: they have no dimensions and are ignored.
4. Adding terms with different dimensions and calling the result consistent. Correct: every term must match.
5. Putting a dimensional quantity inside $\sin$, $\log$ or $e^{\,x}$. Correct: the argument must be dimensionless, for example in $e^{-kt}$ the constant $k$ needs dimensions $T^{-1}$.
6. Saying "the equation is dimensionally consistent, so it is correct". Correct: consistency is necessary, not sufficient.
7. Making a sign error when dividing powers, writing $[1/g]=LT^{-2}$. Correct: $[1/g]=L^{-1}T^{2}$.
8. Treating an angle in radians as having dimensions. Correct: angles are dimensionless.

## Self-check quiz

1. Find the dimensions of (a) momentum, (b) weight.
2. Find the dimensions of the spring constant $k$ in the equation $F=kx$.
3. Show that $T=2\pi\sqrt{m/k}$ is dimensionally consistent when $m$ is a mass and $k$ has dimensions $MT^{-2}$.
4. Show that $v^2=u^2+2as$ is dimensionally consistent.
5. Show that $E=\frac12 mv^2+mgh$ is dimensionally consistent.
6. In the equation $s=A\sin(\omega t)$, $s$ is a length. Find the dimensions of $A$ and of $\omega$.
7. In Newton's law of gravitation $F=Gm_1m_2/r^2$, find the dimensions of $G$.
8. An equation is dimensionally consistent. Does this prove that the equation is correct? Explain.

```youtube
id: EjowjKnrQMk
title: OCR MEI Mechanics Minor H: Dimensional Analysis: 05 Introducing Dimensional Consistency
channel: TLMaths
```

## Self-check answers

1. (a) Momentum $=m v$: $[p]=M\times LT^{-1}=MLT^{-1}$ (B1, B1). (b) Weight is a force: $[W]=MLT^{-2}$ (B1).
2. From $k=F/x$: $[k]=MLT^{-2}/L=MT^{-2}$ (M1, A1).
3. $[m/k]=M/(MT^{-2})=T^{2}$ (M1); square root gives $T$ (M1), matching $[T]=T$, so consistent (A1).
4. $[v^2]=[u^2]=L^2T^{-2}$ (B1); $[as]=LT^{-2}\times L=L^2T^{-2}$ (B1); all terms match, so consistent.
5. $[v^2]=L^2T^{-2}$, so $\frac12 mv^2$ has dimensions $ML^2T^{-2}$ (M1). $[mgh]=M\times LT^{-2}\times L=ML^2T^{-2}$ (M1). Both match $[E]$, so consistent (A1).
6. $[A]=[s]=L$ (B1). The argument $\omega t$ must be dimensionless, so $[\omega]=T^{-1}$ (M1, A1).
7. $G=Fr^2/(m_1m_2)$ so $[G]=\dfrac{MLT^{-2}\times L^2}{M^2}=M^{-1}L^3T^{-2}$ (M1, M1, A1).
8. No. Consistency is necessary but not sufficient: dimensionless constants such as $\frac12$ or $2\pi$ cannot be checked, so a consistent equation can still be wrong in those constants (B1, B1).
