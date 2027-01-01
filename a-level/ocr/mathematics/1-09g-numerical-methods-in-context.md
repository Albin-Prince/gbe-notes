**Specification:** OCR A Level Mathematics A H240 — 1.09g Numerical methods in context (Numerical methods).

## What you need to know

Some equations cannot be solved exactly by algebra (for example $xe^x=2$, or a high-degree polynomial), and some integrals cannot be evaluated exactly with the functions you know. **Numerical methods** give a value as accurate as you need by repeated approximation, and in applied questions you must also choose a sensible method, carry it out carefully, and **interpret and evaluate the result in the original context**.

**Analogy:** estimating the length of a winding river on a map. You cannot measure it with a ruler directly, so you walk along it in straight steps with a pedometer, check you are heading the right way, and report a sensible length with a stated accuracy. The answer depends on your step size and assumptions, so you say what you did and how reliable it is.

### 1. The modelling cycle for a numerical question

1. **Set up the function.** Rearrange the equation as $f(x)=0$, or identify the definite integral $\int_a^b f(x)\,dx$; name the variable and its units.
2. **Locate.** Sketch or use a change of sign to find a rough interval containing the root (for an integral, the limits are given).
3. **Choose the method** that fits the situation (Section 2).
4. **Choose the accuracy.** Decide the interval size, the starting value, the number of decimal places, or the number of strips, to match the accuracy asked for.
5. **Calculate carefully.** Use a calculator, tabulate values, do not round intermediate answers too early.
6. **Check.** Substitute the root into the original equation; check an integral against bounds or an exact value where possible; check the sign of the error (over/underestimate).
7. **Interpret.** Write a sentence in context: what the number means, with units, rounded to a sensible accuracy.
8. **Evaluate.** State the main assumption or limitation and its effect: model assumptions, discretisation error, rounding, convergence, the range of the data.

### 2. Choosing a method

| Method | Use it for | Needs | Weakness |
| --- | --- | --- | --- |
| Change of sign | Finding a bracket, locating a root to a few d.p. | Continuity on $[a,b]$ | Misses repeated roots or two roots in one interval; slow to many d.p. |
| Iteration $x_{n+1}=g(x_n)$ | Simple calculator iteration | A convergent rearrangement, $\lvert g'(a)\rvert<1$, start near root | May diverge or cycle; different rearrangements behave differently |
| Newton–Raphson | Fast root finding when a derivative is easy | $f'(x)$, good start near the root | Fails if $f'=0$; can cycle or jump to another root |
| Trapezium rule | Estimating a definite integral, or integrating data | Values of $f$ at equally spaced points | Approximate (over/under) depending on convexity; error falls with more strips |

### 3. Accuracy and stopping rules

- For a root to $k$ d.p., keep iterating until consecutive values agree to $k$ d.p. (and the values are not close to a rounding boundary); quote the root to $k$ d.p.
- For a trapezium estimate, use at least 4 d.p. in the table and round the final answer to the accuracy asked for.
- The accuracy of the data limits the accuracy of the answer: you cannot credibly quote more significant figures than the inputs justify.
- Code the result into context: round the number sensibly (for example, a population to the nearest whole animal, a length to 3 s.f. with units).

### 4. Interpreting and evaluating

- **State the sentence in context:** "$x=0.853$ is the value of ..." (name the quantity and its units), not just "0.853".
- **Say what can and cannot be concluded:** a numerical value of a root or an integral is an approximation; give the size of the uncertainty or direction of the error where known.
- **Limitations to comment on:** the model's assumptions (e.g. constant acceleration between readings, a rate proportional to amount); discretisation (chords vs curve); stopping the iteration at finite accuracy; rounding; extrapolating beyond the data; the possibility of another root elsewhere.
- **Justify improvement:** more strips/smaller interval/more iterations/more accurate input data reduces the error, and the error is usually reduced in a stated way (e.g. "the chords follow the curve more closely").

### 5. Example of the choice: solving $xe^x=2$

$xe^x=2$ has no algebraic solution in terms of simple functions. Several numerical attacks work:

- Define $f(x)=xe^x-2$ and use change of sign or Newton–Raphson.
- Or rearrange to an iteration $x_{n+1}=g(x_n)$; but the form must converge. For example $x=2e^{-x}$ has $g'(x)=-2e^{-x}=-x$ at a fixed point, and at the root $|g'|\approx0.853<1$, so it converges (alternating). The form $x=\ln(2/x)$ has $g'(x)=-1/x\approx-1.17$ in modulus greater than 1 at the root, so that form **diverges** (this is tested in the worked examples).
- The root is about $0.8526$ (4 d.p.).

## Key terms

| Term | Meaning |
| --- | --- |
| Numerical solution | Approximate value found by repeated arithmetic |
| Bracket | Interval with a sign change, containing a root |
| Stopping rule | Condition for ending an iteration (successive values agree to the required family of d.p.) |
| Discretisation | Replacing a continuous curve or process by discrete steps (strips, iterates) |
| Context | The real situation the model describes; answers need units and meaning |
| Model assumption | Simplifying condition built into the model (e.g. constant rate) |
| Accuracy | Required number of d.p./s.f.; limited by data |
| Evaluate | Judge the quality of the model/result and its limitations |
| Extrapolation | Use outside the data range; least reliable |
| Iteration | Repeated use of a formula to approach a root |
| Newton–Raphson | Tangent-based fast root-finding iteration |
| Trapezium rule | Numerical estimate of a definite integral |
| Loss of significance | Error caused by too-early rounding |

## Worked examples

### Example 1: a root by change of sign and Newton–Raphson (8 marks)

$f(x)=xe^x-2$. (a) Show that $f(x)=0$ has a root between $0.8$ and $0.9$. (b) Use Newton–Raphson with $x_0=0.9$ to find the root to 4 decimal places. (c) Interpret the root if the equation models when a population reaches 2 million.

1. (a) $f(0.8)=0.8e^{0.8}-2=-0.2196<0$ and $f(0.9)=0.9e^{0.9}-2=0.2136>0$ (M1); $f$ is continuous, so by the change-of-sign rule there is a root in $(0.8,0.9)$ (A1).
2. (b) $f'(x)=e^x(x+1)$ (M1). $x_{n+1}=x_n-\dfrac{x_ne^{x_n}-2}{e^{x_n}(x_n+1)}$ (M1).
3. $x_1=0.8542839$, $x_2=0.8526077$, $x_3=0.8526055$ (M1 A1).
4. $x_3$ and $x_4$ agree to 6 d.p., so the root is $0.8526$ to 4 d.p. (A1).
5. (c) In context, $x=0.8526$ is the value of the input (e.g. time in the model's units) at which the modelled quantity equals 2 million; it is an approximation found numerically because the equation has no simple algebraic solution (B1).

### Example 2: two rearrangements for the same equation (5 marks)

The same equation $xe^x=2$ is to be solved by iteration. (i) $x_{n+1}=2e^{-x_n}$ with $x_0=0.9$. (ii) $x_{n+1}=\ln\left(\dfrac2{x_n}\right)$ with $x_0=0.9$. Use $g'(a)$ at the root $a\approx0.8526$ to decide which converges.

1. (i) $g(x)=2e^{-x}$, $g'(x)=-2e^{-x}$ (M1); at the root, $2e^{-a}=a$ so $g'(a)=-a\approx-0.8526$ (M1); $|-0.8526|<1$, and the negative sign means alternating convergence (cobweb) (A1).
2. (ii) $g(x)=\ln(2/x)$, $g'(x)=-\frac1x$ (M1); at the root, $|g'(a)|=\frac{1}{0.8526}\approx1.173>1$, so this form diverges (A1).
3. So choose (i): the iterates are $0.9,\ 0.8131,\ 0.8869,\ 0.8238,\ 0.8775,\ldots$ slowly settling to $0.8526$.

### Example 3: a trapezium estimate from data (6 marks)

A car's speed $v$ (m/s) is recorded every 2 seconds:

| $t$ (s) | 0 | 2 | 4 | 6 | 8 |
| --- | --- | --- | --- | --- | --- |
| $v$ (m/s) | 0 | 8 | 15 | 21 | 25 |

Use the trapezium rule to estimate the distance travelled in the first 8 seconds. State one assumption and one limitation.

1. $h=2$ and the ordinates are $0,8,15,21,25$ (M1).
2. Distance $=\int_0^8 v\,dt\approx\dfrac22[0+25+2(8+15+21)]=1\times[25+88]=113$ (M1 A1).
3. The distance travelled is approximately $113$ m (3 s.f.) (A1).
4. Assumption: the speed changes at a constant rate (uniform acceleration) between readings, which justifies straight chords; the trapezium rule over- or underestimates depending on the true shape (B1).
5. Limitation: the data were recorded only every 2 s; the actual speed may vary within each interval, so the estimate is not exact, and the trapezium rule cannot tell the direction of the error without knowing the curve's shape (B1).

### Example 4: interpreting a result in context (2 marks)

A numerical method gives the root of $P(t)=0$ as $t=12.36$ hours, where $P$ is the amount of a drug (mg), to 4 s.f. A model of how the drug is cleared gives a continuous function.

1. $t=12.36$ hours is the time at which the model predicts the amount of drug is zero: from then on the model predicts no drug remains (B1).
2. The value is an approximation and a continuous model predicts an asymptote or smooth changes, while in reality the last traces fall below measurability; so quoting 4 s.f. implies more precision than the model supports (B1).

## Exam technique and mark-scheme wording

- "Show that the equation $f(x)=0$ has a root between $a$ and $b$": values of $f(a)$, $f(b)$ with signs, continuity, conclusion. (Not just the two values.)
- "Use the method ... with $x_0=\ldots$ to find the root to 3 d.p.": M1 for the formula, A1 for correct successive values, A1 for the rounded root; show the table of values.
- "Estimate the integral using the trapezium rule with ... strips": show $h$, the ordinates in a table, the bracket formula and the answer with units if given.
- "Interpret your answer": one sentence with the quantity, value, units and the accuracy actually supported (round sensibly). "The number is 0.853" earns nothing.
- "Give one assumption / limitation of the model": name the specific assumption (for example "constant speed between readings", "the rate is proportional to the amount") and say its effect, not "the model is not exact".
- "State, with a reason, whether the estimate is an overestimate or underestimate": state convex/concave or where chords lie relative to the curve.
- Give the sensible accuracy and state the rounding; do not give more significant figures than the data support.

## Common examiner mistakes

1. Forgetting the continuity condition when using change of sign, or writing only one function value.
2. Using a divergent rearrangement for the iteration (for example $x=\ln(2/x)$ for $xe^x=2$); check $|g'(a)|<1$ or test the iterates.
3. Rounding intermediate values too early, so the final digit is wrong.
4. Not stating units or the context in the final sentence.
5. Quoting an answer to more precision than the data or method supports.
6. Giving a generic "the model is not accurate" instead of naming the assumption/limitation.
7. Mixing up the direction of the trapezium error for convex and concave curves.
8. Treating a numerical answer as exact (for example relying on the rounded value for later substitution).

## Self-check quiz

1. State the name of the numerical method used to estimate a definite integral from a set of function values.
2. For $f(x)=xe^x-2$, evaluate $f(0.8)$ and $f(0.9)$ and state what they show.
3. In the same example, which iteration converges faster at the root: $x_{n+1}=2e^{-x_n}$ or $x_{n+1}=\ln(2/x_n)$? Use $g'(a)$.
4. A trapezium estimate of a distance is 113 m using readings every 2 s. Give one assumption of this calculation.
5. Why should a final answer in a context question be rounded and given with units?
6. Give one limitation of Newton–Raphson in context.
7. The trapezium rule gives 0.948 for $\int_0^{\pi/2}\sin x\,dx$. State whether this is an overestimate or underestimate and give a reason.

```youtube
id: _xFRKA9BbcE
title: Numerical methods video
channel: corbettmaths
```

## Self-check answers

1. The trapezium rule (numerical integration) (B1).
2. $f(0.8)=-0.2196$ and $f(0.9)=0.2136$ (B1); sign change with continuity, so a root lies in $(0.8,0.9)$ (B1).
3. $x_{n+1}=2e^{-x_n}$ converges since $|g'(a)|=a\approx0.853<1$ (M1 A1); $x=\ln(2/x_n)$ diverges since $|g'(a)|=1/a\approx1.173>1$ (A1).
4. Speed changes at a constant rate (uniform acceleration) between consecutive readings, so straight chords are a reasonable model (B1).
5. The data and method give only limited precision, and the number represents a physical quantity so units are needed to give it meaning; rounding avoids false precision (B1 B1).
6. It may fail if $f'(x)=0$ at the start or an iterate, may cycle, or converge to a different root; a poor start can cause a huge jump (B1 B1 for two points).
7. Underestimate (B1); the sine curve is concave downwards on $[0,\frac{\pi}{2}]$ so the chords lie below the curve (B1).
