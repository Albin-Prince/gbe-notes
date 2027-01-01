**Specification:** OCR A Level Mathematics A H240 — 1.06e Properties of logarithms (Exponentials and logarithms).

## What you need to know

A logarithm is the inverse of an exponential function. This note builds the basic properties of logarithms directly from that definition, including the special cases for base $e$ and how to change from one base to another.

**Analogy:** a logarithm is a question: "what power?". $\log_7 49$ asks "what power of 7 gives 49?", and the answer 2 is just the exponent in $7^2=49$. The properties below are the index laws written in the language of questions.

### 1. Definition and domain

For base $a>0$, $a\neq1$, and argument $x>0$:

$$y=\log_a x \quad \Longleftrightarrow \quad a^{y}=x$$

The argument must be positive, because a positive base raised to any real power is always positive. So the domain of $y=\log_a x$ is $x>0$. The output $y$ can be any real number.

### 2. Properties that follow immediately from the definition

Write $x=a^{m}$ and $y=a^{n}$, so $m=\log_a x$ and $n=\log_a y$. Then:

1. **Log of 1 is 0:** $a^0=1$, so $\log_a 1=0$.
2. **Log of the base is 1:** $a^1=a$, so $\log_a a=1$.
3. **Log of a power of the base is the power:** $\log_a(a^{k})=k$.
4. **The exponential undoes the log:** $a^{\log_a x}=x$ for $x>0$.
5. **The log undoes the exponential:** $\log_a(a^{x})=x$ for all real $x$.

Examples: $\log_5 1=0$; $\log_{10}10=1$; $\log_2(2^{9})=9$; $3^{\log_3 11}=11$; $\log_4(4^{-2})=-2$.

### 3. Values you should be able to evaluate exactly

Using $x=a^y$ directly:

- $\log_2 16=4$ because $2^4=16$.
- $\log_3\left(\frac19\right)=\log_3(3^{-2})=-2$.
- $\log_{16}4=\frac12$ because $16^{1/2}=4$.
- $\log_9 27$: write $9=3^2$ and $27=3^3$, so $(3^2)^y=3^3$, $2y=3$ and $y=\frac32$.
- $\log_{27}9=\frac23$.

For a value that is not an exact power, change to base $e$ and use a calculator.

### 4. The natural logarithm: base $e$

The natural logarithm is the logarithm to base $e$, written $\ln x$:

$$\ln x=\log_e x, \qquad \ln 1=0, \qquad \ln e=1, \qquad \ln(e^{x})=x, \qquad e^{\ln x}=x \ (x>0)$$

On a calculator, the $\ln$ key gives $\log_e$ and the $\log$ key gives $\log_{10}$. The natural logarithm comes up most in A-level because $e^{x}$ has the special derivative $\frac{d}{dx}(e^{x})=e^{x}$, so its inverse $\ln x$ is the standard log in calculus.

### 5. Changing the base

Any logarithm can be written in any other base:

$$\log_a x=\frac{\log_b x}{\log_b a}$$

Proof: let $y=\log_a x$, so $x=a^{y}$. Take $\log_b$ of both sides: $\log_b x=y\log_b a$. Hence $y=\frac{\log_b x}{\log_b a}$.

Useful forms:

- to base $e$: $\log_a x=\frac{\ln x}{\ln a}$;
- to base 10: $\log_a x=\frac{\log_{10}x}{\log_{10}a}$;
- special case: $\log_a b=\frac{1}{\log_b a}$.

So $\log_3 7=\frac{\ln7}{\ln3}=1.771\ldots$ and $\log_5 2=\frac{1}{\log_2 5}$.

### 6. Solving simple equations with the definition

1. Rewrite the logarithm equation in exponential form: $\log_a x=c \Rightarrow x=a^{c}$.
2. Rewrite an exponential equation using logs: $a^{x}=c \Rightarrow x=\log_a c$.
3. If bases are unequal, take $\ln$ of both sides: $x=\frac{\ln c}{\ln a}$.
4. Check the answer lies in the domain ($x>0$ for every log argument).

## Key terms

| Term | Meaning |
| --- | --- |
| Logarithm | $y=\log_a x$ is the power to which $a$ must be raised to give $x$ |
| Base | The number being raised to a power, $a$ in $\log_a x$ |
| Argument | The number inside the log, $x$; it must be positive |
| Common logarithm | $\log_{10}x$, the log key on a calculator |
| Natural logarithm | $\ln x=\log_e x$ |
| Domain | Allowed inputs; for $\log_a x$ it is $x>0$ |
| Inverse | Logs and exponentials are inverses: $\log_a(a^x)=x$ and $a^{\log_a x}=x$ |
| Change of base | $\log_a x=\frac{\log_b x}{\log_b a}$ |
| Exact value | A value found without rounding, using powers of the base |
| Reciprocal identity | $\log_a b=\frac{1}{\log_b a}$ |

## Worked examples

### Example 1: evaluate exactly (2 marks)

Without a calculator, evaluate (a) $\log_9 27$, (b) $\log_{16} 2$.

1. (a) Let $\log_9 27=y$, so $(3^2)^y=3^3$, giving $2y=3$ and $y=\frac32$ (1 mark).
2. (b) $16^{y}=2$ means $2^{4y}=2^{1}$, so $y=\frac14$ (1 mark).

### Example 2: use the inverse properties (2 marks)

Simplify (a) $e^{\ln 6}$, (b) $\ln(e^{4x})$.

1. (a) $e^{\ln6}=6$ by the inverse property (1 mark).
2. (b) $\ln(e^{4x})=4x$ (1 mark).

### Example 3: change of base (3 marks)

Solve $6^{x}=11$, giving $x$ to 3 significant figures.

1. Take logs to base $e$: $x\ln6=\ln11$ (M1).
2. $x=\frac{\ln11}{\ln6}$ (A1).
3. $x=\frac{2.39790}{1.79176}=1.33830\ldots=1.34$ to 3 s.f. (A1).

### Example 4: solve a logarithm equation (3 marks)

Solve $\log_x 49=2$.

1. Rewrite in exponential form: $x^{2}=49$ (M1).
2. $x=7$ or $x=-7$ (A1).
3. The base must be positive, so $x=7$ (A1).

### Example 5: reciprocal identity (2 marks)

Given $\log_2 5\approx2.322$, write down $\log_5 2$ to 3 decimal places.

1. $\log_5 2=\frac{1}{\log_2 5}$ (1 mark).
2. $\frac{1}{2.322}=0.4307\ldots=0.431$ to 3 d.p. (1 mark).

## Exam technique and mark-scheme wording

- Any exact evaluation starts with the definition: write "$a^y=x$" or "let $y=\ldots$". This is the method mark; the correct fraction is the accuracy mark.
- Do not use a calculator for a "without a calculator" question; show the power matching, for example $27=3^3$ and $9=3^2$.
- Exact forms keep the logarithm: $\log_2 5$, $\ln 3$, not decimals, unless a decimal accuracy is requested.
- State domain restrictions: an argument must be positive and a base must be positive and not 1. Reject a negative base or a negative argument with a reason.
- "Show that" for the change of base formula means writing $x=a^y$ and taking logs of both sides, not just quoting the formula.
- Be careful between $\ln$ (base $e$) and $\log$ (base 10 on a calculator); in calculus questions use $\ln$.

## Common examiner mistakes

1. Writing $\log_a(x+y)=\log_a x+\log_a y$. Correct: no such rule exists; the product law is $\log_a(xy)=\log_a x+\log_a y$.
2. Taking the log of a negative number or zero. Correct: the argument must be positive.
3. Writing $\ln(e^{x})=e\ln x$ or $\ln(e^{x})=e^{x}$. Correct: $\ln(e^{x})=x$.
4. Confusing $\ln$ with $\log_{10}$ and pressing the wrong calculator key. Correct: $\ln$ is base $e$.
5. Accepting a negative base, such as $x=-7$ from $\log_x 49=2$. Correct: the base must be positive and not 1.
6. Writing $\log_a 1=a$ or $\log_a a=0$. Correct: $\log_a 1=0$ and $\log_a a=1$.
7. Applying the reciprocal identity wrongly: $\log_5 2=\log_2 5$ or $-\log_2 5$. Correct: $\log_5 2=\frac{1}{\log_2 5}$.

## Self-check quiz

1. Evaluate $\log_3 1$.
2. Evaluate $\log_7 7$.
3. Evaluate $\log_5 125$.
4. Evaluate $\log_4 2$.
5. Simplify $e^{\ln 9}$.
6. Solve $\log_x 81=4$.
7. Given $\log_3 2\approx0.631$, write down $\log_2 3$ to 3 decimal places.
8. Solve $4^{x}=13$, giving $x$ to 3 significant figures.

```youtube
id: GJJUsvDOksQ
title: Proofs of Logarithm rules : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $0$ (1 mark), since $3^0=1$.
2. $1$ (1 mark), since $7^1=7$.
3. $3$ (1 mark), since $5^3=125$.
4. $\frac12$ (1 mark), since $4^{1/2}=2$.
5. $9$ (1 mark), by the inverse property.
6. $x^{4}=81$ (M1), so $x=3$ (A1), rejecting $x=-3$ because the base must be positive.
7. $\frac{1}{0.631}=1.58478\ldots=1.585$ to 3 d.p. (1 mark for the reciprocal, A1).
8. $x\ln4=\ln13$ (M1), so $x=\frac{\ln13}{\ln4}=1.8502\ldots=1.85$ to 3 s.f. (A1).
