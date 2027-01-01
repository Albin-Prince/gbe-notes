**Specification:** OCR A Level Mathematics A H240 — 1.05l Double angle and addition formulae (Trigonometry).

## What you need to know

The **addition formulae** express $\sin(A \pm B)$, $\cos(A \pm B)$ and $\tan(A \pm B)$ in terms of $\sin A, \cos A, \sin B, \cos B$ (and $\tan A, \tan B$). Setting $A = B$ turns them into the **double angle formulae**. They are used to simplify expressions, prove identities, solve equations that mix two angles, and write $a\cos\theta + b\sin\theta$ in a single-trig form.

**Analogy:** the addition formulae are a "recipe for combining two angles". On its own, a sauce has its own taste A and a side has its own taste B. Mixing them is not simply adding A + B; the result depends on both flavours together in a fixed way, like $\sin(A+B)$ dipping into both $\sin$ and $\cos$ of each angle.

### 1. The addition formulae (all angles in degrees or radians)

$$\sin(A + B) \equiv \sin A\cos B + \cos A\sin B$$

$$\sin(A - B) \equiv \sin A\cos B - \cos A\sin B$$

$$\cos(A + B) \equiv \cos A\cos B - \sin A\sin B$$

$$\cos(A - B) \equiv \cos A\cos B + \sin A\sin B$$

$$\tan(A \pm B) \equiv \frac{\tan A \pm \tan B}{1 \mp \tan A\tan B}$$

Sign rules to remember:

- For $\sin$ the same signs match: "+" goes with "+" and "-" with "-".
- For $\cos$ the signs are opposite: $\cos(A+B)$ has a MINUS between the terms; $\cos(A-B)$ has a PLUS.
- For $\tan$, the signs on the top and bottom are opposite: $1 \mp \tan A\tan B$.
- The $\tan$ formula needs $\tan A$ and $\tan B$ defined, and $1 \mp \tan A\tan B \ne 0$.

### 2. The double angle formulae

Put $A = B = \theta$ in the addition formulae:

$$\sin 2\theta \equiv 2\sin\theta\cos\theta$$

$$\cos 2\theta \equiv \cos^2\theta - \sin^2\theta \equiv 2\cos^2\theta - 1 \equiv 1 - 2\sin^2\theta$$

$$\tan 2\theta \equiv \frac{2\tan\theta}{1 - \tan^2\theta}$$

- All three forms of $\cos 2\theta$ are equal. Choose the one that matches the rest of the question: use $1 - 2\sin^2\theta$ if the remaining terms are in $\sin\theta$, $2\cos^2\theta - 1$ if they are in $\cos\theta$, or $\cos^2\theta - \sin^2\theta$ if both appear or it is a proof.
- $\tan 2\theta$ is undefined when $\tan\theta$ is undefined or when $\tan^2\theta = 1$, i.e. $\theta = 45^\circ + 90^\circ k$.

### 3. Standard simplifications worth knowing

- $1 + \cos 2\theta \equiv 2\cos^2\theta$ and $1 - \cos 2\theta \equiv 2\sin^2\theta$ (rearrangements of the double angle formula).
- $\frac{\sin 2\theta}{1 + \cos 2\theta} \equiv \tan\theta$ (replace both with double angle forms).
- $\frac{1 - \cos 2\theta}{\sin 2\theta} \equiv \tan\theta$.
- $\sin 2\theta = 2\sin\theta\cos\theta$ is NOT the same as $\sin(\theta + \theta) = \sin\theta + \sin\theta$. The second statement is false.

### 4. Method for equations

1. Look at the angles: if one part is in $2\theta$ and another in $\theta$, replace the double-angle part using the form of $\cos 2\theta$ (or $\sin 2\theta$) that leaves one trigonometric function only.
2. Rearrange to a quadratic in $\sin\theta$, $\cos\theta$ or $\tan\theta$, factorise, and solve each factor.
3. Check each value lies in $[-1, 1]$ for sine and cosine.
4. Find all angles in the interval. For a $\tan 2\theta$ equation, solve for $2\theta$ first, then divide every solution by 2 and take only those lying in the given interval for $\theta$.
5. If the interval for $\theta$ is $0^\circ \le \theta \le 360^\circ$ and the equation involves $2\theta$, then $2\theta$ runs from $0^\circ$ to $720^\circ$ — two full cycles.

### 5. Method for proofs

1. Start from the more complicated side.
2. Replace $\sin 2\theta$, $\cos 2\theta$ or $\tan 2\theta$ with a double-angle form, or split $\sin(A+B)$ etc. using the addition formula.
3. Pick the version of $\cos 2\theta$ that will cancel with the other terms.
4. Factorise or use $\sin^2\theta + \cos^2\theta = 1$, then simplify to the other side.

## Key terms

| Term | Meaning |
| --- | --- |
| Addition formula | Rule expanding $\sin(A\pm B)$, $\cos(A\pm B)$ or $\tan(A\pm B)$ |
| Compound angle | An angle written as the sum or difference of two angles, e.g. $A+B$ |
| Double angle formula | Special case of the addition formula with $A=B=\theta$ |
| $\sin 2\theta$ | Shorthand for $\sin(2\theta)$, NOT $\sin^2\theta$ or $2\sin\theta$ |
| Equivalent forms of $\cos 2\theta$ | $\cos^2\theta - \sin^2\theta$, $2\cos^2\theta - 1$, $1 - 2\sin^2\theta$ |
| Complementary angles | Angles that add to $90^\circ$; $\sin A = \cos(90^\circ - A)$ |
| Identity | Equality true for all values of the variable in its domain |
| Quadratic in a trigonometric function | Equation of the form $a\sin^2\theta + b\sin\theta + c = 0$ |
| Interval | Range of angles in which solutions are required, e.g. $0^\circ \le \theta < 360^\circ$ |
| Extraneous solution | Root produced by squaring or dividing that is not valid in the original equation |
| Radian | Unit with $180^\circ = \pi$ rad; calculus needs radians |
| Factorising | Writing a sum as a product so each factor can be set to zero |

## Worked examples

### Example 1: exact double angles (3 marks)

Given $\sin\theta = \frac{3}{5}$ and $\theta$ is acute, find the exact values of $\sin 2\theta$, $\cos 2\theta$ and $\tan 2\theta$.

1. $\cos^2\theta = 1 - \frac{9}{25} = \frac{16}{25}$ and $\theta$ is acute, so $\cos\theta = \frac{4}{5}$ (M1).
2. $\sin 2\theta = 2\sin\theta\cos\theta = 2 \times \frac{3}{5} \times \frac{4}{5} = \frac{24}{25}$ (A1).
3. $\cos 2\theta = 1 - 2\sin^2\theta = 1 - 2 \times \frac{9}{25} = \frac{7}{25}$ (M1).
4. $\tan 2\theta = \frac{\sin 2\theta}{\cos 2\theta} = \frac{24/25}{7/25} = \frac{24}{7}$ (A1).

### Example 2: proving an identity (3 marks)

Prove that $\frac{\sin 2\theta}{1 + \cos 2\theta} \equiv \tan\theta$ for $1 + \cos 2\theta \ne 0$.

1. LHS $= \frac{2\sin\theta\cos\theta}{1 + 2\cos^2\theta - 1}$ (M1 for each double-angle substitution).
2. $= \frac{2\sin\theta\cos\theta}{2\cos^2\theta}$ (M1).
3. Cancel $2\cos\theta$: $= \frac{\sin\theta}{\cos\theta} = \tan\theta$ = RHS (A1), valid where $\cos\theta \ne 0$.

### Example 3: solving an equation (4 marks)

Solve $2\cos 2\theta + \cos\theta = 1$ for $0^\circ \le \theta < 360^\circ$, to 1 decimal place.

1. Use $\cos 2\theta = 2\cos^2\theta - 1$: $2(2\cos^2\theta - 1) + \cos\theta = 1$ (M1).
2. $4\cos^2\theta + \cos\theta - 3 = 0$, so $(4\cos\theta - 3)(\cos\theta + 1) = 0$ (M1).
3. $\cos\theta = \frac{3}{4}$ gives $\theta = 41.4^\circ$ and $\theta = 360^\circ - 41.4^\circ = 318.6^\circ$; $\cos\theta = -1$ gives $\theta = 180^\circ$ (A1).
4. All three solutions are in the interval: $\theta = 41.4^\circ, 180^\circ, 318.6^\circ$ (A1).

### Example 4: tan double angle in radians (3 marks)

Solve $\tan 2\theta = 1$ for $0 \le \theta < \pi$. Give exact answers.

1. $\tan 2\theta = 1$ has $2\theta = \frac{\pi}{4}$ or $2\theta = \frac{\pi}{4} + \pi = \frac{5\pi}{4}$ in the range $0 \le 2\theta < 2\pi$ (M1).
2. Divide by 2: $\theta = \frac{\pi}{8}$ or $\theta = \frac{5\pi}{8}$ (M1).
3. Both lie in $[0, \pi)$; $\frac{\pi}{4}$ and $\frac{5\pi}{4}$ are the next possibilities and give $\theta = \frac{9\pi}{8} > \pi$ (A1). Answer: $\theta = \frac{\pi}{8}, \frac{5\pi}{8}$.

## Exam technique and mark-scheme wording

- "**Show that**" with a given answer: every step must be shown. Do not write the given answer as a starting line.
- "**Prove the identity**": manipulate one side only. Marks come from correct substitution of the addition/double-angle formulae and a valid algebraic finish.
- "**Using the identity**" or "**Hence**": use the stated result directly, and say so.
- "**Find the exact value**": give fractions and surds, not decimals. "**Give answers to 1 decimal place**" means use a calculator but keep working visible.
- "**Write down the values of $\sin 2\theta$...**" requires the value with the right sign; justify the sign of $\sin\theta$ or $\cos\theta$ from the quadrant ("$\theta$ is acute, so $\cos\theta > 0$").
- In equation questions, check for lost roots from dividing by a factor such as $\cos\theta$. Write the factor as a product and set each factor to zero.
- Marks are given for the exact form of the double-angle substitution (for example $\cos 2\theta = 2\cos^2\theta - 1$ when the other term is $\cos\theta$).
- For $\tan 2\theta$ questions, a common slip is forgetting to divide the endpoints of the interval by 2 as well. Write the new interval for $2\theta$ explicitly to earn the method mark.

## Common examiner mistakes

1. Writing $\sin(A+B) = \sin A + \sin B$. Correct: $\sin(A+B) = \sin A\cos B + \cos A\sin B$.
2. Using a plus sign in $\cos(A+B)$. Correct: $\cos(A+B) = \cos A\cos B - \sin A\sin B$.
3. Writing $\sin 2\theta = 2\sin\theta$. Correct: $\sin 2\theta = 2\sin\theta\cos\theta$.
4. Using $\cos 2\theta = 1 - 2\cos^2\theta$. Correct forms: $2\cos^2\theta - 1$, $\cos^2\theta - \sin^2\theta$, $1 - 2\sin^2\theta$.
5. Solving $\tan 2\theta = \dots$ for $2\theta$ and forgetting to divide every solution by 2. Correct: divide all of them, and check the original interval.
6. Dividing an equation by $\cos\theta$ and losing solutions where $\cos\theta = 0$. Correct: factorise instead.
7. Giving a decimal when asked for an exact value (or vice versa). Correct: read the "exact" or "3 significant figures" instruction.
8. Mixing degrees and radians in the same solution set. Correct: write the interval units first.

## Self-check quiz

1. Write down the four addition formulae for $\sin(A\pm B)$ and $\cos(A\pm B)$, with correct signs.
2. Use the addition formulae to derive $\sin 2\theta$ and $\cos 2\theta$ in all three forms.
3. Given $\sin\theta = \frac{5}{13}$ and $90^\circ < \theta < 180^\circ$, find the exact values of $\sin 2\theta$ and $\cos 2\theta$.
4. Simplify $\frac{1 - \cos 2\theta}{1 + \cos 2\theta}$.
5. Solve $\sin 2\theta = \cos\theta$ for $0^\circ \le \theta < 360^\circ$.
6. Solve $\cos 2\theta - \cos\theta = 0$ for $0^\circ \le \theta < 360^\circ$.
7. Prove that $\cos(A + B) + \cos(A - B) \equiv 2\cos A\cos B$.
8. Given $\tan\theta = \frac{3}{4}$ and $\theta$ is acute, find the exact value of $\sin 2\theta$.

```youtube
id: 9GmeJEPTXJo
title: A-Level Maths: E6-11 Compound Angles: Introducing the Double Angle Formulae
channel: TLMaths
```

## Self-check answers

1. $\sin(A+B) = \sin A\cos B + \cos A\sin B$; $\sin(A-B) = \sin A\cos B - \cos A\sin B$; $\cos(A+B) = \cos A\cos B - \sin A\sin B$; $\cos(A-B) = \cos A\cos B + \sin A\sin B$ (1 mark each).
2. Put $A = B = \theta$: $\sin 2\theta = 2\sin\theta\cos\theta$; $\cos 2\theta = \cos^2\theta - \sin^2\theta$; using $\sin^2\theta = 1 - \cos^2\theta$ gives $2\cos^2\theta - 1$; using $\cos^2\theta = 1 - \sin^2\theta$ gives $1 - 2\sin^2\theta$ (1 mark each).
3. $\cos\theta = -\frac{12}{13}$ (negative in quadrant 2); $\sin 2\theta = 2\left(\frac{5}{13}\right)\left(-\frac{12}{13}\right) = -\frac{120}{169}$ (1 mark); $\cos 2\theta = 1 - 2\left(\frac{25}{169}\right) = \frac{119}{169}$ (1 mark).
4. $\frac{2\sin^2\theta}{2\cos^2\theta} = \tan^2\theta$ (1 mark).
5. $2\sin\theta\cos\theta = \cos\theta$, so $\cos\theta(2\sin\theta - 1) = 0$. $\cos\theta = 0$ gives $90^\circ, 270^\circ$; $\sin\theta = \frac{1}{2}$ gives $30^\circ, 150^\circ$. Answer: $30^\circ, 90^\circ, 150^\circ, 270^\circ$ (2 marks).
6. $2\cos^2\theta - 1 - \cos\theta = 0$, so $(2\cos\theta + 1)(\cos\theta - 1) = 0$. $\cos\theta = -\frac{1}{2}$ gives $120^\circ, 240^\circ$; $\cos\theta = 1$ gives $0^\circ$. Answer: $0^\circ, 120^\circ, 240^\circ$ (2 marks).
7. $\cos(A+B) + \cos(A-B) = (\cos A\cos B - \sin A\sin B) + (\cos A\cos B + \sin A\sin B) = 2\cos A\cos B$ (2 marks).
8. $\sin\theta = \frac{3}{5}$, $\cos\theta = \frac{4}{5}$, so $\sin 2\theta = 2 \times \frac{3}{5} \times \frac{4}{5} = \frac{24}{25}$ (2 marks).
