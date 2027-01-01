**Specification:** OCR A Level Mathematics A H240 — 1.06g Solving equations involving exponentials and logarithms (Exponentials and logarithms).

## What you need to know

This note explains how to solve equations where the unknown is in an exponent, and equations containing logarithms. The main tools are taking logarithms of both sides, rewriting a log equation in exponential form, and recognising a "hidden quadratic".

**Analogy:** to get an unknown out of an exponent, take logarithms of both sides: it is like unlocking a door from inside. $\ln$ peels the power down in front, turning $x\ln3$ into an ordinary multiple of $x$ that you can divide by.

### 1. The tools

- $y=\log_a x \iff a^{y}=x$: convert between log form and exponential form.
- $\ln(e^{x})=x$ and $e^{\ln x}=x$: taking $\ln$ of both sides removes $e$.
- $\log_a(x^{k})=k\log_a x$: brings an exponent down in front.
- For $a>0$, $a\neq1$: $a^{x}=a^{y}$ means $x=y$.
- Any argument of a logarithm must be positive: check every answer in the original equation.

### 2. Method A: solve $a^{x}=b$ (unknown in the exponent, unequal bases)

1. If $a$ and $b$ are powers of the same number, write both with that base and equate powers (for example $2^{x}=8 \Rightarrow 2^{x}=2^{3} \Rightarrow x=3$).
2. Otherwise take $\ln$ of both sides: $x\ln a=\ln b$.
3. Divide: $x=\frac{\ln b}{\ln a}$.
4. If the question asks for a decimal, give it to 3 significant figures unless told otherwise.

For example $3^{2x}=7$ gives $2x\ln3=\ln7$, so $x=\frac{\ln7}{2\ln3}=0.886$ (3 s.f.).

### 3. Method B: solve $e^{f(x)}=b$ (natural exponential)

1. Take $\ln$ of both sides: $f(x)=\ln b$.
2. Solve the resulting equation for $x$.
3. Check whether any extra condition applies (for example $x>0$ if $x$ is inside a log elsewhere).

For example $e^{2x-1}=5$ gives $2x-1=\ln5$, so $x=\frac{1+\ln5}{2}$.

### 4. Method C: hidden quadratic

An equation such as $e^{2x}-5e^{x}+6=0$ is a quadratic in $e^{x}$, because $e^{2x}=(e^{x})^{2}$. Use a letter for the exponential:

1. Let $u=e^{x}$ (or $u=a^{x}$). Then $u^{2}=e^{2x}$.
2. Solve the quadratic in $u$.
3. For each positive root, solve $e^{x}=u$ by $x=\ln u$.
4. Reject any non-positive root, because $e^{x}>0$ for every real $x$.

For $e^{2x}-5e^{x}+6=0$: $u^{2}-5u+6=(u-2)(u-3)=0$, so $e^{x}=2$ or $e^{x}=3$, giving $x=\ln2$ or $x=\ln3$.

Similarly $e^{2x}-4e^{x}=0$ gives $e^{x}(e^{x}-4)=0$, so $e^{x}=4$ (since $e^{x}\neq0$) and $x=\ln4$.

### 5. Method D: logarithm equations

1. Combine the logarithms on each side into a single logarithm using the laws of logarithms, if there is more than one on a side.
2. Rewrite in exponential form: $\log_a X=c \Rightarrow X=a^{c}$; or if $\log_a X=\log_a Y$, then $X=Y$.
3. Solve the resulting algebraic equation.
4. Check every answer in the original equation: reject any that makes an argument zero or negative, and say why.

For example $\log_2(x+3)-\log_2 x=2$: $\log_2\frac{x+3}{x}=2$, so $\frac{x+3}{x}=4$, giving $x+3=4x$ and $x=1$. Check: $\log_2 4-\log_2 1=2-0=2$, valid.

### 6. Equations mixing logs and exponentials

- $\ln(e^{x}+1)=2$: rewrite as $e^{x}+1=e^{2}$, so $e^{x}=e^{2}-1$ and $x=\ln(e^{2}-1)$.
- $e^{x}=5$ shown as $\ln x$: solve for $x$ first by taking $\ln$.
- $2\ln x=\ln(x+6)$: $x^{2}=x+6$, so $(x-3)(x+2)=0$. Reject $x=-2$ because $\ln x$ needs $x>0$; $x=3$ is valid.

## Key terms

| Term | Meaning |
| --- | --- |
| Exponential equation | An equation with the unknown in an exponent, such as $3^{2x}=7$ |
| Logarithmic equation | An equation containing a logarithm of the unknown |
| Natural logarithm | $\ln x=\log_e x$; taking it removes $e$ |
| Hidden quadratic | An equation that becomes a quadratic after a substitution such as $u=e^{x}$ |
| Extraneous solution | An algebra root that fails the domain and must be rejected |
| Domain | Allowed inputs; log arguments must be positive |
| Exponential form | The equivalent statement $a^{y}=x$ of $\log_a x=y$ |
| Power law | $\log_a(x^{k})=k\log_a x$ |
| Significant figures | The number of meaningful digits in a rounded answer (usually 3 here) |
| Compound growth/decay | Repeated multiplication described by $e^{kx}$ or $a^{kx}$ |

## Worked examples

### Example 1: solve $3^{2x}=7$ (3 marks)

1. Take natural logs: $2x\ln3=\ln7$ (M1).
2. $x=\frac{\ln7}{2\ln3}$ (A1).
3. $x=\frac{1.94591}{2\times1.09861}=0.88562\ldots=0.886$ to 3 s.f. (A1).

### Example 2: solve a hidden quadratic (4 marks)

Solve $e^{2x}-5e^{x}+6=0$, giving answers in exact form.

1. Let $u=e^{x}$: $u^{2}-5u+6=0$ (M1).
2. $(u-2)(u-3)=0$, so $u=2$ or $u=3$ (A1).
3. $e^{x}=2 \Rightarrow x=\ln2$; $e^{x}=3 \Rightarrow x=\ln3$ (A1 for both).
4. Check both roots are positive, so no root is rejected; check by substitution in the original equation (A1).

### Example 3: solve a log equation and check for extraneous roots (4 marks)

Solve $\log_2(x+3)-\log_2 x=2$.

1. Combine: $\log_2\left(\frac{x+3}{x}\right)=2$ (M1).
2. Exponential form: $\frac{x+3}{x}=2^{2}=4$ (M1).
3. $x+3=4x$, so $x=1$ (A1).
4. Check: arguments $1+3=4>0$ and $1>0$, so $x=1$ is valid (A1).

### Example 4: logs on both sides (3 marks)

Solve $2\ln x=\ln(x+6)$, giving exact answers.

1. $2\ln x=\ln(x^{2})$ (M1).
2. $\ln(x^{2})=\ln(x+6)$ gives $x^{2}=x+6$ (A1).
3. $x^{2}-x-6=0$, $(x-3)(x+2)=0$; reject $x=-2$ because $\ln x$ needs $x>0$, so $x=3$ (A1).

### Example 5: exponential and log together (3 marks)

Solve $\ln(e^{x}+1)=2$, giving $x$ in exact form.

1. Rewrite: $e^{x}+1=e^{2}$ (M1).
2. $e^{x}=e^{2}-1$ (A1).
3. $x=\ln(e^{2}-1)$ (A1). This is valid because $e^{2}-1>0$.

## Exam technique and mark-scheme wording

- Any exponential equation with unequal bases needs a visible "take logs" line: $x\ln a=\ln b$. That is the M1; the A1 is for the exact quotient.
- Exact answers use $\ln$ and $e$: write $x=\ln3$, $x=\frac{1+\ln5}{2}$, not decimals, unless the question asks for a decimal accuracy.
- For hidden quadratics, state the substitution ($u=e^{x}$) and explicitly say $e^{x}>0$, so you reject any negative root for a reason.
- Always check a solution to a log equation in the arguments of the original logs. "Reject $x=-2$ because the argument must be positive" earns the accuracy mark.
- "Show that" questions give the answer: work forward from the equation and show each algebraic step, for example $\frac{x+3}{x}=4$ and not just $x=1$.
- For solutions in exact form, do not simplify to a decimal; for a solution in terms of $\ln$, write it as one fraction where possible.

## Common examiner mistakes

1. Writing $\ln(x+3)=\ln x+\ln3$ when solving a log equation. Correct: combine with the product law, not a sum law.
2. Taking the log of a sum: $\ln(e^{2x}+e^{x})=\ln e^{2x}+\ln e^{x}$. Correct: factorise or substitute; there is no such law.
3. Forgetting to reject a root that makes an argument negative, for example keeping $x=-2$ in Example 4. Correct: state the rejection.
4. Solving $a^{x}=b$ as $x=\ln b-\ln a$ or $x=\frac{\ln a}{\ln b}$. Correct: $x=\frac{\ln b}{\ln a}$.
5. Accepting a negative root for $e^{x}=u$, for example $e^{x}=-3$. Correct: $e^{x}>0$, so no real solution.
6. Losing solutions when dividing by a factor such as $e^{x}$ without care. Correct: factorise or state $e^{x}\neq0$.
7. Writing $x\ln a=\ln b$ then forgetting to divide: giving $x=\ln b$ instead of $\frac{\ln b}{\ln a}$.
8. Using degrees when solving a trig-related equation with logs: $\ln$ and $e$ work with real numbers; keep all calculus and trig in radians.

## Self-check quiz

1. Solve $5^{x}=12$, giving $x$ to 3 significant figures.
2. Solve $e^{3x}=4$, giving $x$ in exact form.
3. Solve $e^{2x}-7e^{x}+12=0$, giving exact answers.
4. Solve $\log_3(x+6)=2$.
5. Solve $\log_2 x+\log_2(x+6)=4$.
6. Solve $\ln(x)\;+\ln(x-3)=\ln10$, giving exact answers.
7. Solve $e^{x}-e^{-x}=0$ for the real value of $x$ (Hint: let $u=e^{x}$ and multiply by $u$).
8. Solve $2^{2x}-9\cdot2^{x}+8=0$, giving exact answers in terms of $\ln$.

```youtube
id: Z4jtwG-Esko
title: Logs - How to solve equations where x is in the power : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $x\ln5=\ln12$ (M1); $x=\frac{\ln12}{\ln5}=1.54396\ldots=1.54$ to 3 s.f. (A1).
2. $3x=\ln4$ (M1); $x=\frac{\ln4}{3}$ (A1).
3. $u=e^{x}$: $(u-3)(u-4)=0$ (M1); $x=\ln3$ or $x=\ln4$ (A1, A1).
4. $x+6=3^{2}=9$ (M1); $x=3$ (A1). Check $x+6=9>0$.
5. $\log_2(x(x+6))=4$ (M1), so $x^{2}+6x=16$, $x^{2}+6x-16=0$, $(x+2)(x-8)=0$ (A1); reject $x=-2$ since $\log_2 x$ needs $x>0$; $x=8$ (A1).
6. $\ln(x(x-3))=\ln10$ (M1), so $x^{2}-3x-10=0$, $(x-5)(x+2)=0$; $x=5$, rejecting $x=-2$ as the arguments must be positive (A1).
7. $e^{x}\neq0$, so multiplying by $e^{x}$ gives $e^{2x}-1=0$, $e^{2x}=1$, $2x=0$, $x=0$ (M1, A1; A1 for the check that $e^{0}-e^{0}=0$).
8. $u=2^{x}$: $u^{2}-9u+8=0$, $(u-1)(u-8)=0$, so $u=1$ or $u=8$ (M1, A1). $2^{x}=1 \Rightarrow x=0$; $2^{x}=8 \Rightarrow x=3$ (or $x=\frac{\ln8}{\ln2}=3$); answers $x=0$ and $x=3$ (A1, A1).
