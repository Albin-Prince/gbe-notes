**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, F3.

## What you need to know

**Analogy:** a logarithm is the "undo" button for a power. If doubling a number's power gets you from 2 to 8, the logarithm asks "what power did you have to use?" and answers 3.

**1. The definition.** A logarithm answers the question: "what power must I raise the base to, to get this number?"

$$y=\log_a x \quad\text{means the same as}\quad a^y=x.$$

Read $\log_a x$ as "log base $a$ of $x$". The base $a$ must be positive and not $1$ ($a>0$, $a\ne1$), and the input $x$ must be positive ($x>0$). A power $a^y$ is always positive, so a logarithm of zero or of a negative number does not exist.

**2. Two immediate values.** Because $a^1=a$ and $a^0=1$:

- $\log_a a=1$ for every allowed base;
- $\log_a 1=0$ for every allowed base.

For example $\log_5 5=1$ and $\log_{10}1=0$.

**3. The inverse relationship.** The function $\log_a x$ is the inverse function of $a^x$. This means the two "cancel" each other:

$$a^{\log_a x}=x \;\;(x>0), \qquad \log_a(a^x)=x \;\;(\text{all } x).$$

**4. Graphs.** The graph of $y=\log_a x$ is the reflection of $y=a^x$ in the line $y=x$. It has these features:

- it passes through $(1,0)$ because $\log_a 1=0$;
- it has the $y$-axis as a vertical asymptote: as $x\to0^+$, $\log_a x\to-\infty$;
- the domain is $x>0$ and the range is all real numbers;
- if $a>1$ the graph is increasing; if $0<a<1$ it is decreasing.

**5. The natural logarithm.** The special number $e\approx2.71828$ is the base of the natural exponential $e^x$. The natural logarithm is the logarithm with base $e$:

$$\ln x=\log_e x.$$

So $\ln x$ is the inverse of $e^x$: $\ln(e^x)=x$ for all $x$, and $e^{\ln x}=x$ for $x>0$. The graph of $y=\ln x$ passes through $(1,0)$ and $(e,1)$, has the $y$-axis as an asymptote, and is defined only for $x>0$. Useful values: $\ln1=0$, $\ln e=1$, $\ln2\approx0.693$, $\ln0.5\approx-0.693$.

**6. Common logarithm.** On a calculator, $\log$ (or $\log_{10}$) means base $10$ and $\ln$ means base $e$. Base 10 is used for decimal scales such as the Richter scale and pH.

**7. Method: rewrite a logarithm as a power.**

1. Identify the base $a$ and the value $x$.
2. Write $y=\log_a x$ as $a^y=x$.
3. Solve for $y$ by writing $x$ as a power of $a$ (or use a calculator).

**8. Method: solve a simple logarithmic equation.**

1. Rewrite the equation in exponential form: if $\log_a(\text{expression})=c$ then the expression $=a^c$.
2. Solve the resulting equation.
3. Check that the answer makes every logarithm input positive, and reject it if not.

## Key terms

| Term | Meaning |
| --- | --- |
| Logarithm | The power to which a base must be raised to give a number: $\log_a x$ is the $y$ with $a^y=x$ |
| Base | The number $a$ being raised to a power, with $a>0$ and $a\ne1$ |
| Natural logarithm | $\ln x=\log_e x$, the logarithm with base $e$ |
| $e$ | The constant $2.71828\ldots$, base of the natural exponential |
| Inverse function | The function that reverses another; it reflects the graph in $y=x$ |
| Asymptote | A line the curve approaches but never touches |
| Domain | The set of allowed inputs; for $\log_a x$ the domain is $x>0$ |
| Range | The set of possible outputs; for $\log_a x$ it is all real numbers |
| Exponent | The power in $a^y$ |
| Reflection | The mirror image of a graph in a line; $\log_a x$ and $a^x$ are mirror images in $y=x$ |

## Worked examples

### Example 1: evaluating logarithms (3 marks)

Evaluate (a) $\log_3 81$, (b) $\log_5\frac{1}{25}$, (c) $\log_2\sqrt2$.

(a) $81=3^4$, so $\log_3 81=4$ (M1 A1). (b) $\frac{1}{25}=5^{-2}$, so $\log_5\frac{1}{25}=-2$ (A1). (c) $\sqrt2=2^{1/2}$, so $\log_2\sqrt2=\frac12$. Checking all three: total 3 marks.

### Example 2: solving logarithmic equations (4 marks)

Solve (a) $\log_4 x=\frac32$, (b) $\ln(2x-1)=1$.

(a) Rewrite as a power: $x=4^{3/2}=(\sqrt4)^3=2^3=8$ (M1 A1). (b) Rewrite as a power of $e$: $2x-1=e$ (M1), so $x=\frac{e+1}{2}\approx1.859$ (A1). Check: $2x-1=e>0$, so $\ln(2x-1)=1$ is valid.

### Example 3: inverse functions with $e^x$ and $\ln x$ (4 marks)

The functions are $f(x)=e^x$ for all real $x$ and $g(x)=\ln x$ for $x>0$. Find $f(g(x))$, $g(f(x))$, and state any domain restrictions.

$f(g(x))=e^{\ln x}=x$ for $x>0$ (M1 A1). $g(f(x))=\ln(e^x)=x$ for all real $x$ (M1 A1). So each function undoes the other, but $f(g(x))$ is only defined where $g$ is defined, namely $x>0$.

### Example 4: graph of a logarithm (4 marks)

Describe the graph of $y=\ln(x-2)$. State the asymptote, the intercepts with the axes, the domain and the range.

The graph is $y=\ln x$ translated $2$ units to the right (M1). The vertical asymptote is $x=2$ (A1). It crosses the $x$-axis where $\ln(x-2)=0$, so $x-2=1$ and $x=3$ (A1); it never crosses the $y$-axis because $x=0$ is outside the domain. Domain $x>2$, range all real numbers (A1).

## Exam technique and mark-scheme wording

- "Write in logarithmic form" and "write in exponential form" are accuracy marks. Write the whole link clearly, for example $y=\ln x\iff e^y=x$, and state $x>0$.
- For "sketch" questions, mark on the sketch the intercept $(1,0)$, the asymptote $x=0$ and the point $(e,1)$. A correct shape without the asymptote loses the explanation mark.
- The domain of $f(g(x))$ must satisfy the domain of the inner function $g$ first. Say "requires $x>0$" explicitly.
- For a "show" question, start from one side of the equation and work to the other, with a reason at each step.
- "Give an exact answer" means leave $\ln$ or $e$ in the answer, for example $x=\frac{e+1}{2}$; do not round it.
- AO2 marks come from linking $\log_a x$ to the inverse of $a^x$; AO3 marks from interpreting a log scale in context (for example a pH value or a Richter magnitude).

## Common examiner mistakes

1. Writing the logarithm of a negative number or of zero, such as $\ln(-3)$ or $\log_2 0$. Correct: the input must be positive; for $\ln(-3)$ there is no real answer.
2. Mixing up base and input: saying $\log_2 8=3$ is fine, but writing $\log_8 2=3$. Correct: $8=2^3$, so $\log_2 8=3$ and $\log_8 2=\frac13$.
3. Treating $\ln(e^x)$ and $e^{\ln x}$ as identical for all $x$. Correct: $\ln(e^x)=x$ for all $x$, but $e^{\ln x}=x$ only for $x>0$.
4. Thinking $\log_a x$ can be negative or zero. Correct: the output can be any real number; only the input must be positive.
5. Writing the inverse of $e^x$ as $\frac{1}{e^x}$ or $-e^x$. Correct: the inverse is $\ln x$.
6. Forgetting the vertical asymptote when sketching $y=\ln x$, or drawing it on the $x$-axis. Correct: the asymptote is the $y$-axis, $x=0$.
7. Solving $\log_4 x=\frac32$ as $x=4\cdot\frac32=6$. Correct: rewrite as $x=4^{3/2}=8$.
8. Writing $\ln(e^2+1)=2+\ln1=2$. Correct: $\ln(e^2+1)$ does not simplify, since the input is a sum.

## Self-check quiz

1. Write $3^4=81$ in logarithmic form.
2. Evaluate $\log_7 49$.
3. Evaluate $\log_4 \frac{1}{16}$.
4. Evaluate $\ln 1$ and $\ln e^5$.
5. Solve $\log_3 x=2$.
6. Solve $\ln(3x+1)=2$, giving the exact value and the value to 3 significant figures.
7. State the domain, range and vertical asymptote of $y=\log_2 x$.
8. For $f(x)=e^{2x}$ and $g(x)=\ln x$, find $f(g(x))$ and state the domain.

```youtube
id: F492MeO74fE
title: A-Level Maths: F3-01 [Logarithms: Introducing Logarithms]
channel: TLMaths
```

```youtube
id: AZNOpZZZe_U
title: A-Level Maths: F3-13 [Logarithms: Introducing The Natural Logarithm ln(x)]
channel: TLMaths
```

## Self-check answers

1. $\log_3 81=4$ (1 mark).
2. $49=7^2$, so $\log_7 49=2$ (1 mark).
3. $\frac{1}{16}=4^{-2}$, so $\log_4\frac{1}{16}=-2$ (1 mark).
4. $\ln1=0$; $\ln e^5=5$ (1 mark each, 2 marks).
5. $x=3^2=9$ (1 mark).
6. $3x+1=e^2$, so $x=\frac{e^2-1}{3}\approx2.13$ (M1, A1, A1: 3 marks).
7. Domain $x>0$, range all real numbers, vertical asymptote $x=0$ (the $y$-axis) (3 marks).
8. $f(g(x))=e^{2\ln x}=e^{\ln(x^2)}=x^2$ for $x>0$ (M1 A1); domain $x>0$ because of $g$ (A1).
