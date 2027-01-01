**Specification:** OCR A Level Mathematics A H240 — 1.05p Proof involving trigonometric functions (Trigonometry).

## What you need to know

A **trigonometric identity** is a statement such as $\tan\theta + \cot\theta \equiv \sec\theta\operatorname{cosec}\theta$ that is true for every angle where both sides are defined. To **prove** an identity, you transform one side into the other using known identities and algebra. You must not treat it as an equation to solve, and you must not assume the result you are proving.

**Analogy:** proving an identity is like showing that two recipes make the same cake. You do not change both recipes at once; you take the messy recipe (one side), simplify it step by step, and keep going until it matches the simple recipe (the other side).

### 1. The toolkit you may quote

- $\sin^2\theta + \cos^2\theta \equiv 1$ and its rearrangements.
- $\tan\theta \equiv \frac{\sin\theta}{\cos\theta}$ for $\cos\theta \ne 0$.
- $\sec\theta \equiv \frac{1}{\cos\theta}$, $\operatorname{cosec}\theta \equiv \frac{1}{\sin\theta}$, $\cot\theta \equiv \frac{\cos\theta}{\sin\theta}$ for denominators not zero.
- $\sec^2\theta \equiv 1 + \tan^2\theta$ and $\operatorname{cosec}^2\theta \equiv 1 + \cot^2\theta$.
- $\sin 2\theta \equiv 2\sin\theta\cos\theta$; $\cos 2\theta \equiv \cos^2\theta - \sin^2\theta \equiv 2\cos^2\theta - 1 \equiv 1 - 2\sin^2\theta$.
- $\tan 2\theta \equiv \frac{2\tan\theta}{1 - \tan^2\theta}$.

You may quote these without proving them. You may not quote the identity you are asked to prove.

### 2. Method for proving "LHS ≡ RHS"

1. Write down the identity and label the sides LHS and RHS.
2. Choose the side to attack: usually the one with more terms, fractions, or the more awkward functions ($\sec$, $\operatorname{cosec}$, $\cot$).
3. Rewrite everything in $\sin$ and $\cos$ if that helps, or replace squared reciprocal functions using $\sec^2 = 1 + \tan^2$ etc.
4. Simplify: common denominators, factorising, multiplying numerator and denominator by the same expression (for example a conjugate $1 - \cos\theta$), cancelling common factors.
5. Use $\sin^2\theta + \cos^2\theta = 1$, $\sin 2\theta$ or $\cos 2\theta$ to reduce.
6. Keep going until the expression is exactly the other side. End with "= RHS" and a sentence such as "therefore LHS ≡ RHS".
7. State the values of $\theta$ for which both sides are defined (for example $\cos\theta \ne 0$).

### 3. Useful moves

- **Conjugate trick:** multiply numerator and denominator of $\frac{\sin\theta}{1 + \cos\theta}$ by $1 - \cos\theta$ to get $\frac{\sin\theta(1 - \cos\theta)}{1 - \cos^2\theta} = \frac{1 - \cos\theta}{\sin\theta}$.
- **Factorising:** $\cos^4\theta - \sin^4\theta = (\cos^2\theta - \sin^2\theta)(\cos^2\theta + \sin^2\theta) = \cos 2\theta$.
- **Adding fractions with different denominators:** $1 \pm \cos 2\theta$ become $2\cos^2\theta$ and $2\sin^2\theta$.
- **Working on a given answer:** if the question says "show that LHS equals (given expression)", start from LHS and end with the given expression; never start from the given answer.

### 4. "Show that" equations

A question may say "show that the equation $\dots$ can be written as $\dots$". Here you are allowed to start from the given equation and work to the required form, but you must keep the implications careful: say "the equation is equivalent to" or "rearranging" at each step, and do not multiply by an expression that can be zero.

### 5. Restrictions on $\theta$

- $\cos\theta \ne 0$ whenever $\sec\theta$ or $\tan\theta$ appears.
- $\sin\theta \ne 0$ whenever $\operatorname{cosec}\theta$ or $\cot\theta$ appears.
- $1 + \cos\theta \ne 0$ if you multiply by $1 + \cos\theta$; check your final identity's domain.

## Key terms

| Term | Meaning |
| --- | --- |
| Identity | Equality true for all angles where both sides are defined |
| LHS, RHS | Left-hand side and right-hand side of the identity |
| Prove | Show the truth of a statement by a logical chain of steps |
| Conjugate | An expression with the sign changed, e.g. $1 - \cos\theta$ pairs with $1 + \cos\theta$ |
| Common denominator | A single fraction with a common bottom term, used to add fractions |
| $\sec\theta$ | $\frac{1}{\cos\theta}$ |
| $\operatorname{cosec}\theta$ | $\frac{1}{\sin\theta}$ |
| $\cot\theta$ | $\frac{\cos\theta}{\sin\theta}$ |
| Domain restriction | A value of $\theta$ where an expression is not defined |
| Reciprocal | The number you multiply by to get 1 |
| Equivalent | Having the same truth or the same solutions |
| Double angle identity | $\sin 2\theta = 2\sin\theta\cos\theta$; $\cos 2\theta = \cos^2\theta - \sin^2\theta$ |

## Worked examples

### Example 1: sum of tan and cot (3 marks)

Prove that $\tan\theta + \cot\theta \equiv \sec\theta\operatorname{cosec}\theta$ for $\sin\theta \ne 0$ and $\cos\theta \ne 0$.

1. LHS $= \frac{\sin\theta}{\cos\theta} + \frac{\cos\theta}{\sin\theta}$ (M1).
2. Common denominator $\sin\theta\cos\theta$: $= \frac{\sin^2\theta + \cos^2\theta}{\sin\theta\cos\theta}$ (M1).
3. $\sin^2\theta + \cos^2\theta = 1$, so the expression is $\frac{1}{\sin\theta\cos\theta} = \frac{1}{\cos\theta} \cdot \frac{1}{\sin\theta} = \sec\theta\operatorname{cosec}\theta$ = RHS (A1).

### Example 2: double angle identity (3 marks)

Prove that $\frac{1 - \cos 2\theta}{\sin 2\theta} \equiv \tan\theta$ for $\sin 2\theta \ne 0$.

1. LHS $= \frac{1 - (1 - 2\sin^2\theta)}{2\sin\theta\cos\theta} = \frac{2\sin^2\theta}{2\sin\theta\cos\theta}$ (M1, M1).
2. Cancel $2\sin\theta$: $= \frac{\sin\theta}{\cos\theta} = \tan\theta$ = RHS (A1), valid for $\sin\theta \ne 0$ and $\cos\theta \ne 0$.

### Example 3: difference of fourth powers (2 marks)

Prove that $\cos^4\theta - \sin^4\theta \equiv \cos 2\theta$.

1. Difference of two squares: $(\cos^2\theta - \sin^2\theta)(\cos^2\theta + \sin^2\theta)$ (M1).
2. $\cos^2\theta + \sin^2\theta = 1$ and $\cos^2\theta - \sin^2\theta = \cos 2\theta$, so the product is $\cos 2\theta$ = RHS (A1).

### Example 4: reciprocal difference (3 marks)

Prove that $\sec^2\theta - \operatorname{cosec}^2\theta \equiv \tan^2\theta - \cot^2\theta$ for $\sin\theta\cos\theta \ne 0$.

1. Use the identities $\sec^2\theta = 1 + \tan^2\theta$ and $\operatorname{cosec}^2\theta = 1 + \cot^2\theta$ (M1).
2. LHS $= (1 + \tan^2\theta) - (1 + \cot^2\theta)$ (M1).
3. $= \tan^2\theta - \cot^2\theta$ = RHS (A1).

## Exam technique and mark-scheme wording

- "**Prove the identity**": marks come from the method (correct substitutions, common denominator, factorising) and the accuracy (reaching the other side). A single jump with no reasons earns nothing.
- "**Show that** LHS can be written as (given answer)": transform LHS into the given form. Writing the given answer first loses the proof.
- "**Hence**": use the identity just proved; name it in the next line.
- State the restriction on $\theta$ when you cancel or divide by $\cos\theta$, $\sin\theta$ or $1 + \cos\theta$. This is an A-level explanation mark.
- Do not write "$\text{LHS} = \text{RHS}$" and then rearrange; that assumes the statement. Work from one side only.
- If you multiply numerator and denominator by an expression such as $1 - \cos\theta$, say "multiply by" and keep the restriction $1 - \cos\theta \ne 0$.
- AO2 reasoning marks are given for naming the identity used: "using $\sin^2\theta + \cos^2\theta = 1$" or "using $\sec^2\theta = 1 + \tan^2\theta$".

## Common examiner mistakes

1. Starting from LHS = RHS and moving terms across. Correct: transform one side only.
2. Proving an identity by testing $\theta = 30^\circ$ or $45^\circ$. Correct: algebraic proof is required; a check confirms but does not prove.
3. Writing $\sin^2\theta = \sin(\theta^2)$ or $\cos 2\theta = 2\cos\theta$. Correct: $\sin^2\theta = (\sin\theta)^2$; $\cos 2\theta = \cos^2\theta - \sin^2\theta$.
4. Cancelling $\cos\theta$ without stating $\cos\theta \ne 0$. Correct: quote the restriction.
5. Sign error in $\cos 2\theta$: writing $1 - 2\sin^2\theta$ as $2\sin^2\theta - 1$. Correct: $\cos 2\theta = 1 - 2\sin^2\theta = 2\cos^2\theta - 1$.
6. Forgetting that $\sec^2\theta - \tan^2\theta = 1$, not $-1$. Correct: rearrange $\sec^2\theta = 1 + \tan^2\theta$.
7. Using $\cot\theta = \frac{\sin\theta}{\cos\theta}$. Correct: $\cot\theta = \frac{\cos\theta}{\sin\theta}$.
8. Failing to finish: stopping at a simplified form that is not yet the other side. Correct: keep working until the two sides are identical, then conclude.

## Self-check quiz

1. State the rule about which side of an identity you should work on, and why.
2. Prove that $\frac{\sin\theta}{1 + \cos\theta} \equiv \frac{1 - \cos\theta}{\sin\theta}$ for $\sin\theta \ne 0$ and $\cos\theta \ne -1$.
3. Prove that $(1 - \cos^2\theta)(1 + \cot^2\theta) \equiv 1$ for $\sin\theta \ne 0$.
4. Prove that $\sec\theta - \cos\theta \equiv \sin\theta\tan\theta$ for $\cos\theta \ne 0$.
5. Prove that $\frac{1 - \tan^2\theta}{1 + \tan^2\theta} \equiv \cos 2\theta$ for $\cos\theta \ne 0$.
6. Prove that $\frac{1 + \cos 2\theta}{\sin 2\theta} \equiv \cot\theta$ for $\sin\theta \ne 0$.
7. Prove that $\cot\theta + \tan\theta \equiv 2\operatorname{cosec} 2\theta$ for $\sin\theta\cos\theta \ne 0$.
8. Explain what is wrong with "proof" by checking $\theta = 45^\circ$.

```youtube
id: -HAJ7VnzRrc
title: A-Level Maths: E8-01 Proving Trigonometric Identities: The Methods
channel: TLMaths
```

## Self-check answers

1. Work on the more complicated side (usually the one with fractions or more terms) and transform it into the other; this avoids assuming the result you must prove (1 mark).
2. Multiply numerator and denominator by $1 - \cos\theta$: $\frac{\sin\theta(1 - \cos\theta)}{(1 + \cos\theta)(1 - \cos\theta)} = \frac{\sin\theta(1 - \cos\theta)}{1 - \cos^2\theta} = \frac{\sin\theta(1 - \cos\theta)}{\sin^2\theta} = \frac{1 - \cos\theta}{\sin\theta}$ (3 marks).
3. $1 - \cos^2\theta = \sin^2\theta$ and $1 + \cot^2\theta = \operatorname{cosec}^2\theta = \frac{1}{\sin^2\theta}$; product $= 1$ (2 marks).
4. $\frac{1}{\cos\theta} - \cos\theta = \frac{1 - \cos^2\theta}{\cos\theta} = \frac{\sin^2\theta}{\cos\theta} = \sin\theta \cdot \frac{\sin\theta}{\cos\theta} = \sin\theta\tan\theta$ (2 marks).
5. Write $\tan\theta = \frac{\sin\theta}{\cos\theta}$: $\frac{1 - \sin^2\theta/\cos^2\theta}{1 + \sin^2\theta/\cos^2\theta} = \frac{\cos^2\theta - \sin^2\theta}{\cos^2\theta + \sin^2\theta} = \cos 2\theta$ (2 marks).
6. $1 + \cos 2\theta = 2\cos^2\theta$ and $\sin 2\theta = 2\sin\theta\cos\theta$; ratio $= \frac{2\cos^2\theta}{2\sin\theta\cos\theta} = \frac{\cos\theta}{\sin\theta} = \cot\theta$ (2 marks).
7. $\cot\theta + \tan\theta = \frac{\cos\theta}{\sin\theta} + \frac{\sin\theta}{\cos\theta} = \frac{\cos^2\theta + \sin^2\theta}{\sin\theta\cos\theta} = \frac{1}{\sin\theta\cos\theta}$. Since $\sin 2\theta = 2\sin\theta\cos\theta$, $\frac{1}{\sin\theta\cos\theta} = \frac{2}{\sin 2\theta} = 2\operatorname{cosec} 2\theta$ (3 marks).
8. Checking one value only shows the two sides agree at that angle; an identity must hold for all angles where both sides are defined, so a single check is evidence but not a proof (1 mark).
