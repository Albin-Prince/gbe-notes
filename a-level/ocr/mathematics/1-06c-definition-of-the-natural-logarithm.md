**Specification:** OCR A Level Mathematics A H240 — 1.06c Definition of the natural logarithm (Exponentials and logarithms).

## What you need to know

A logarithm answers the question "what power do I need?". This note defines the logarithm as the inverse of an exponential function and introduces the natural logarithm $\ln x$, which is the inverse of $e^x$.

**Analogy:** a logarithm is the undo button for a power. If doubling repeatedly takes you from 1 to 8 in three steps ($2^3=8$), then $\log_2 8=3$ tells you how many steps it took. The question "what power of 2 gives 8?" and the answer "3" are the same statement.

### 1. The definition of a logarithm

For a base $a>0$, $a\neq1$, and a positive number $x$:

$$y=\log_a x \quad \Longleftrightarrow \quad a^{y}=x$$

Read $\log_a x$ as "log base $a$ of $x$": it is the power to which $a$ must be raised to give $x$. The two statements in the definition are equivalent; one can always be swapped for the other.

Examples:

- $\log_2 8=3$ because $2^3=8$.
- $\log_5 25=2$ because $5^2=25$.
- $\log_4\left(\frac14\right)=-1$ because $4^{-1}=\frac14$.
- $\log_9 3=\frac12$ because $9^{1/2}=3$.

The **argument** $x$ must be positive: there is no power of a positive base that gives a negative number or zero. So $\log_a x$ is defined only for $x>0$. The logarithm of 1 is 0 (since $a^0=1$) and the logarithm of the base is 1 (since $a^1=a$).

### 2. The natural logarithm

The **natural logarithm** is the logarithm to base $e$. It is written $\ln x$:

$$\ln x=\log_e x \quad \Longleftrightarrow \quad e^{\ln x}=x \quad (x>0)$$

and also

$$\ln(e^{x})=x \quad \text{for all real } x$$

So $y=\ln x$ and $y=e^x$ are inverse functions: each undoes the other. The natural logarithm is the inverse that calculus uses, because $\frac{d}{dx}(e^x)=e^x$.

Key values: $\ln1=0$, $\ln e=1$, $\ln\left(\frac1e\right)=-1$, and $\ln(e^{3x})=3x$.

### 3. The graph of $y=\ln x$

The graph of an inverse function is the reflection of the original graph in the line $y=x$. Reflecting $y=e^{x}$ gives $y=\ln x$, so:

- the domain of $\ln x$ is $x>0$ and its range is all real $y$;
- it passes through $(1,0)$, because $\ln1=0$;
- the $y$-axis ($x=0$) is a vertical asymptote;
- it is increasing for all $x>0$, but it grows slowly: $\ln100\approx4.61$.

To sketch $y=\ln x$: table of values ($x=\frac1e,1,e,e^2$ give $y=-1,0,1,2$); draw axes; plot; smooth curve; mark the asymptote $x=0$.

### 4. Changing the base

Any logarithm can be changed to any other base by

$$\log_a x=\frac{\log_b x}{\log_b a}$$

In particular, to use a calculator, change to base $e$ or base 10:

$$\log_a x=\frac{\ln x}{\ln a}=\frac{\log_{10}x}{\log_{10}a}$$

For example $\log_3 7=\frac{\ln7}{\ln3}=1.771\ldots$. The formula follows by writing $x=a^{y}$ and taking $\log_b$ of both sides.

### 5. Using the definition to solve equations

A logarithm equation is solved by rewriting it in exponential form, and an exponential equation is solved by taking logarithms of both sides:

1. For $\ln x=c$, rewrite as $x=e^{c}$.
2. For $e^{x}=c$ with $c>0$, rewrite as $x=\ln c$.
3. For $\log_a x=c$, rewrite as $x=a^{c}$.
4. For $a^{x}=b$ with bases unequal, take $\ln$ of both sides and use $\ln(a^{x})=x\ln a$.
5. Check every answer is in the domain ($x>0$ for any logarithm).

## Key terms

| Term | Meaning |
| --- | --- |
| Logarithm | The power to which a base must be raised: $y=\log_a x \iff a^y=x$ |
| Base | The number being raised to a power, $a$ in $\log_a x$ |
| Argument | The number inside the logarithm, $x$ in $\log_a x$; must be positive |
| Natural logarithm | $\ln x=\log_e x$, the logarithm to base $e$ |
| Inverse function | A function that undoes another; $\ln$ and $\exp$ are inverses |
| Domain | Allowed inputs; for $\ln x$ it is $x>0$ |
| Range | Possible outputs; for $\ln x$ it is all real numbers |
| Asymptote | A line the curve approaches: $x=0$ for $y=\ln x$ |
| Change of base | $\log_a x=\frac{\log_b x}{\log_b a}$ |
| Exponential form | The equivalent statement $a^y=x$ of $y=\log_a x$ |
| Reflection in $y=x$ | How the graph of an inverse function is obtained |

## Worked examples

### Example 1: evaluate logarithms (2 marks)

Without a calculator, evaluate (a) $\log_3 81$, (b) $\log_2\left(\frac18\right)$.

1. (a) $81=3^4$, so $\log_3 81=4$ (1 mark).
2. (b) $\frac18=2^{-3}$, so $\log_2\left(\frac18\right)=-3$ (1 mark).

### Example 2: solve an exponential equation (3 marks)

Solve $e^{x}=7$, giving your answer to 3 significant figures.

1. Take natural logs of both sides: $\ln(e^{x})=\ln7$ (M1).
2. Use $\ln(e^x)=x$: $x=\ln7$ (A1).
3. $x=1.94591\ldots=1.95$ to 3 s.f. (A1).

### Example 3: solve a logarithm equation (3 marks)

Solve $\ln(x+2)=1$, giving your answer in exact form.

1. Rewrite in exponential form: $x+2=e^{1}=e$ (M1, A1).
2. $x=e-2$ (A1). This is positive in context: $x+2=e>0$, so the solution is valid.

### Example 4: change of base (3 marks)

Solve $5^{x}=2$, giving your answer to 3 significant figures.

1. Take natural logs: $x\ln5=\ln2$ (M1).
2. $x=\frac{\ln2}{\ln5}$ (A1).
3. $x=0.430676\ldots=0.431$ to 3 s.f. (A1).

### Example 5: exact logarithm value (2 marks)

Show that $\log_{27}9=\frac23$.

1. Let $y=\log_{27}9$, so $27^{y}=9$.
2. Write both sides as powers of 3: $3^{3y}=3^{2}$ (M1).
3. So $3y=2$ and $y=\frac23$ (A1).

## Exam technique and mark-scheme wording

- Any logarithm equation starts by rewriting it in exponential form (or by combining logs first); show that line, because it is usually a method mark.
- State the domain restriction $x>0$ for a logarithm and reject any solution that makes an argument zero or negative. Say "rejected $x=\ldots$ because the argument must be positive" for the reasoning mark.
- Exact answers use $e$ and $\ln$: write $x=e-2$ or $x=\frac{\ln2}{\ln5}$, not decimals, unless a decimal accuracy is asked for.
- For "show that", start from the definition ($27^y=9$) and write the matching powers; do not just quote the answer.
- When changing the base, write $\log_a x=\frac{\ln x}{\ln a}$; this is the standard route to a calculator value.
- A common command word is "deduce": for example, from $e^{x}=7$ deduce $x=\ln7$ without further working.

## Common examiner mistakes

1. Writing $\ln(x+y)=\ln x+\ln y$. Correct: there is no such law; $\ln(xy)=\ln x+\ln y$.
2. Taking logarithms of a negative number or zero. Correct: the argument must be positive.
3. Writing $e^{x}=7$ as $x=e^{7}$ or $x=\ln 7$ wrongly as $7e$. Correct: $x=\ln7$.
4. Thinking $\ln$ means $\log_{10}$. Correct: $\ln$ is $\log_e$; $\log_{10}$ is written $\log$ or $\lg$.
5. Solving $\ln(x+2)=1$ as $x+2=1^{e}$ or $x+2=e^{-1}$. Correct: $x+2=e^{1}=e$.
6. Believing $\ln(e^{x})=e\ln x$ or similar. Correct: $\ln(e^{x})=x$ and $\ln(e^{x})=x\ln e=x$.
7. Forgetting to check a solution to a log equation lies in the domain, for example accepting $x=-2$ from $\ln(x+2)=1$.
8. Giving a rounded value when exact form is requested: $\ln7$ not $1.95$.

## Self-check quiz

1. Evaluate $\log_4 64$.
2. Evaluate $\log_2\left(\frac{1}{16}\right)$.
3. Write $y=\ln x$ in exponential form.
4. Solve $e^{x}=5$, giving $x$ in exact form and to 3 significant figures.
5. Solve $\ln(3x)=2$, giving $x$ in exact form.
6. Solve $2^{x}=9$, giving $x$ to 3 significant figures.
7. Show that $\log_{8}4=\frac23$.
8. Explain why $\ln(-3)$ is not defined.

```youtube
id: AZNOpZZZe_U
title: A-Level Maths: F3-13 [Logarithms: Introducing The Natural Logarithm ln(x)]
channel: TLMaths
```

## Self-check answers

1. $3$ (1 mark), since $4^3=64$.
2. $-4$ (1 mark), since $2^{-4}=\frac1{16}$.
3. $x=e^{y}$ (1 mark).
4. $x=\ln5$ (1 mark); $\ln5=1.6094\ldots=1.61$ to 3 s.f. (A1).
5. $3x=e^{2}$ (M1); $x=\frac{e^{2}}{3}$ (A1).
6. $x\ln2=\ln9$ (M1); $x=\frac{\ln9}{\ln2}=3.1699\ldots=3.17$ (A1).
7. Let $y=\log_8 4$, so $8^{y}=4$ (1 mark); $2^{3y}=2^{2}$, so $y=\frac23$ (A1).
8. There is no real power of $e$ that gives a negative number, so the argument must be positive (1 mark).
