**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, I4.

## What you need to know

**Analogy:** an architect cannot measure the area of a curved lake with a ruler. They walk round it taking straight-line measurements and add up simple shapes. The answer is close enough for the job, and taking more measurements makes it closer.

**1. What "in context" means.** The exam tests the same numerical methods (change of sign, iteration, Newton–Raphson and the trapezium rule) inside a real or modelled problem. You must choose the method, carry it out accurately, say what the number means in the situation (with units), and comment on the accuracy or the limitation of the answer.

**2. When a numerical method is needed.**

1. The equation has no simple exact solution (for example $x^3+x-10=0$, or $\cos x=x$).
2. The integral has no simple antiderivative (for example $\int_0^1 e^{x^2}\,dx$).
3. You have only measured data or a graph, not a formula.
4. An exact answer exists but needs too much work for the marks available.

**3. Choosing the method.** If the question asks for a *root* (a value where an expression equals zero), use change of sign to locate it, then iteration or Newton–Raphson to improve it. If it asks for an *area* under a curve or a *distance* from a speed–time graph, use the trapezium rule.

**4. Setting up a context problem.**

1. Write down the equation or integral the question means. For example, "find the speed $v$ when $v^3+2v=10$" means solve $f(v)=v^3+2v-10=0$.
2. Check the unit of the answer: seconds, metres, litres and so on.
3. Carry out the method, keeping full working to avoid premature rounding.
4. Give the answer to the accuracy asked for (decimal places or significant figures), then state it in a sentence with units.
5. Comment on the accuracy: the sign of the error (over- or under-estimate), the effect of more strips or more iterations, or an assumption of the model.

**5. Newton–Raphson in context.** The iteration is
$$x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}.$$
Differentiate by hand, substitute the starting value, and keep at least 6 decimal places at each step. Stop when two successive values agree to the accuracy asked for. State the final value to the required accuracy.

**6. The trapezium rule in context.** For a measured rate such as a speed $v(t)$ in m s$^{-1}$ at times $t$ in seconds,
$$\int_a^b v\,dt\approx\frac{h}{2}\bigl[y_0+y_n+2(y_1+\cdots+y_{n-1})\bigr],$$
and the integral equals the distance travelled in metres. For measured data the value is always an estimate: the real curve between the readings is unknown.

**7. Comparing with an exact value.** If the exact value is known (for example $\int_0^1\frac{1}{1+x^2}\,dx=\frac{\pi}{4}$), find
$$\text{error}=\text{estimate}-\text{exact},$$
and say whether the estimate is too high or too low. A percentage error is $\frac{\text{error}}{\text{exact}}\times100\%$.

**8. Limitations.** A numerical method gives an approximation, not an exact value. Its accuracy depends on the number of strips or iterations, the starting value, and the accuracy of the data. Change of sign can miss a root where the curve touches the axis, and Newton–Raphson can fail if $f'(x_n)=0$ or the starting value is poor.

## Key terms

| Term | Meaning |
| --- | --- |
| Numerical method | A method that finds an approximate answer by repeated arithmetic, not exact algebra |
| Root of an equation | A value of $x$ where $f(x)=0$ |
| Change of sign | If $f$ is continuous and $f(a)$ and $f(b)$ have opposite signs, a root lies between $a$ and $b$ |
| Newton–Raphson | Iteration $x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}$ |
| Trapezium rule | Estimate $\frac{h}{2}[y_0+y_n+2(\text{interior ordinates})]$ for $\int_a^b y\,dx$ |
| Ordinate | A recorded or calculated height $y_i$ at a dividing point |
| Error | Estimate minus exact value |
| Over-estimate | An estimate larger than the exact value |
| Under-estimate | An estimate smaller than the exact value |
| Accuracy | The number of decimal places or significant figures to which an answer is reliable |
| Model assumption | A simplification taken for the context, such as ignoring air resistance |
| Radians | The angle unit needed with trigonometric functions in numerical work |
| Data table | Measured values of a quantity, used directly as ordinates |

## Worked examples

### Example 1 (5 marks)

The speed $v$ m s$^{-1}$ of a particle satisfies $v^3+2v=10$. Starting with $v_0=2$, use the Newton–Raphson method twice to find $v$ to 4 decimal places, and give the speed in context.

**Solution:**
1. Let $f(v)=v^3+2v-10$, so $f'(v)=3v^2+2$ (M1).
2. $v_0=2$: $f(2)=8+4-10=2$ and $f'(2)=14$, so $v_1=2-\frac{2}{14}=1.857143$ (A1).
3. $v=1.857143$: $f(v)=6.40525+3.71429-10=0.11954$ and $f'(v)=3(3.44898)+2=12.34694$, so $v_2=1.857143-\frac{0.11954}{12.34694}=1.847461$ (M1) (A1).
4. One more step gives $v_3=1.847419$, stable to 4 decimal places. The speed is $v=1.8474$ m s$^{-1}$ (A1).

### Example 2 (4 marks)

Water flows into a tank. The rate of flow $r$ litres per hour is measured every hour.

| $t$ (hours) | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $r$ (litres per hour) | 3.0 | 5.5 | 7.2 | 6.8 | 4.0 |

Use the trapezium rule to estimate the total volume of water that flows in over the 4 hours.

**Solution:**
1. There are 4 strips, so $h=1$ hour (M1).
2. Volume $=\int_0^4 r\,dt\approx\frac{1}{2}\bigl[3.0+4.0+2(5.5+7.2+6.8)\bigr]$ (M1).
3. $=\frac{1}{2}\bigl[7.0+2(19.5)\bigr]=\frac{1}{2}(46.0)=23$ (A1).
4. About $23$ litres flows into the tank in the 4 hours (A1, units in context).

### Example 3 (4 marks)

Use the trapezium rule with 2 strips to estimate $\displaystyle\int_0^1\frac{1}{1+x^2}\,dx$, and compare it with the exact value $\frac{\pi}{4}$.

**Solution:**
1. $h=0.5$ and the ordinates are $y_0=1$, $y_1=\frac{1}{1+0.25}=0.8$, $y_2=0.5$ (M1).
2. Estimate $=\frac{0.5}{2}\bigl[1+0.5+2(0.8)\bigr]=0.25(3.1)=0.775$ (M1) (A1).
3. Exact value $\frac{\pi}{4}=0.7854$ to 4 decimal places. The estimate is low by $0.7854-0.775=0.0104$ (about $1.3\%$) (A1).

### Example 4 (3 marks)

Explain why a numerical method is needed to evaluate $\displaystyle\int_0^1 e^{x^2}\,dx$. Give one way to make a trapezium rule estimate of this integral more accurate.

**Solution:**
1. The function $e^{x^2}$ has no antiderivative that can be written in terms of standard functions, so the Fundamental Theorem of Calculus cannot give an exact value (A1).
2. Use more strips, so that each chord follows the curve over a shorter interval (B1).
3. Keep every ordinate to at least 4 significant figures and round only the final answer, so that rounding does not add to the error (B1).

## Exam technique and mark-scheme wording

- Write down the function $f(x)$ and its derivative before starting Newton–Raphson. The first method mark is usually for the correct $f$ and $f'$, and the second for the substitution.
- Show each iterate to at least 6 decimal places, then round the final answer. A common accuracy mark is for a value correct to the requested 4 decimal places.
- In a context answer, finish with a sentence that names the quantity and its unit: "the speed is $1.8474$ m s$^{-1}$" or "about 23 litres".
- For "estimate" questions with measured data, do not claim the value is exact. Say "approximately" and give the reason when asked: the data are readings, and the true curve between readings is unknown.
- When comparing with an exact value, subtract in a clear order and state the direction: "the estimate is $0.0104$ below the exact value".
- Words such as "explain" and "give a reason" need a mathematical cause: concavity for over- or under-estimates, more strips for accuracy, or an assumption of the model.
- If a context gives units in different scales (minutes and hours, grams and kilograms), convert first and state the conversion.
- Check that your calculator is in radian mode before any trigonometric evaluation.

## Common examiner mistakes

1. Forgetting to differentiate $f$ correctly in Newton–Raphson. Correct: write $f'(x)$ clearly, including the chain rule for terms such as $e^{2x}$ or $\sin 3x$.
2. Rounding each iterate to 3 decimal places too early. Correct: keep 6 or more decimal places at every step.
3. Stating a numerical answer with no context or units. Correct: give the value in a sentence with its unit.
4. Saying a trapezium estimate from a data table is exact. Correct: it is an estimate because the values between readings are unknown.
5. Finding only the size of the error and not its direction. Correct: state "too high" or "too low" as well as the value.
6. Using degrees in a trigonometric function inside a numerical method. Correct: use radians.
7. Reporting an answer to more decimal places than the data justify. Correct: round to the accuracy asked for, or to a sensible number of significant figures.
8. Giving "more strips" as the only reason for accuracy without saying why. Correct: more strips make each chord a better fit to the curve, so the strip area is closer to the true area.

## Self-check quiz

1. Give one reason why a numerical method may be needed to solve an equation.
2. Explain why a trapezium estimate from measured data is not exact.
3. For $f(x)=x^3+2x-10$ with $x_0=2$, find $x_1$ by the Newton–Raphson method.
4. Continue the iteration to find $x_2$, to 4 decimal places.
5. Use the trapezium rule with 2 strips to estimate $\int_0^1\frac{1}{1+x^2}\,dx$.
6. The exact value of the integral in question 5 is $\frac{\pi}{4}=0.7854$ (4 d.p.). Is the estimate too high or too low, and by how much?
7. The rate $r$ (litres per hour) at $t=0,1,2$ hours is $4,6,5$. Estimate $\int_0^2 r\,dt$.
8. Why should ordinates be kept to at least 4 significant figures?

```youtube
id: PwHIWoJsjoo
title: A-Level Maths: I4-01 Numerical Methods: Contextual Problem 1
channel: TLMaths
```

```youtube
id: gersaQznLcs
title: A-Level Maths: I4-02 Numerical Methods: Contextual Problem 2
channel: TLMaths
```

## Self-check answers

1. The equation may have no exact solution in simple form, or the data may be measured values only (1 mark).
2. The true curve between the readings is unknown; the straight chords only approximate it (1 mark).
3. $f(2)=2$, $f'(2)=14$, so $x_1=2-\frac{2}{14}=1.857143$ (2 marks).
4. $f(1.857143)=0.11954$, $f'(1.857143)=12.34694$, so $x_2=1.857143-\frac{0.11954}{12.34694}=1.8475$ to 4 decimal places (2 marks).
5. $h=0.5$, ordinates $1,0.8,0.5$: $\frac{0.5}{2}[1+0.5+2(0.8)]=0.775$ (2 marks).
6. Too low, by $0.7854-0.775=0.0104$ (about 1.3%) (2 marks).
7. $h=1$: $\frac{1}{2}[4+5+2(6)]=0.5(21)=10.5$ litres (2 marks).
8. Rounding every ordinate loses accuracy that adds up through the sum; rounding only the final answer keeps the estimate as accurate as possible (1 mark).
