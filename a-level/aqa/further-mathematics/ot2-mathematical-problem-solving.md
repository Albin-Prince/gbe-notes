**Specification:** AQA A-Level Further Mathematics 7367 — Overarching themes, OT2.

## What you need to know

**Analogy:** solving a problem is like planning a car journey. First you work out where you are and where you are going, then you choose a route (a model), drive it, check the arrival time makes sense, and ask whether roadworks (the assumptions) would have changed the answer. You do not set off without knowing the destination.

Overarching theme **OT2** is about **problem solving**. A-level Further Mathematics papers ask unfamiliar, multi-step questions. OT2 describes how to attack them: recognise the structure, choose a method, carry out an extended argument, interpret the answer and judge its accuracy.

### 1. The problem-solving cycle

1. **Represent**: read the question twice; list what is given and what is wanted; name variables with units (e.g. $t$ in seconds); draw a diagram with every known quantity labelled.
2. **Model / choose a method**: ask "what kind of maths is this?" Is it a sequence, a differential equation, a matrix equation, an optimisation, a probability model, a vector problem?
3. **Solve**: carry out the algebra or calculation step by step, showing each line.
4. **Interpret**: translate the answer back into the context, with units and a sentence.
5. **Evaluate**: is the answer reasonable? Is it accurate enough? Does the model fit the situation?

### 2. Recognising structure

Most "hard" questions are built from familiar pieces. Look for:

- **Patterns**: differences (constant difference → arithmetic; constant ratio → geometric), or a recurrence that defines each term from the last.
- **Known families**: a ball bouncing gives a geometric series; a rate of change proportional to a quantity gives an exponential or a differential equation; "for all values of $x$" suggests an identity; "all possible" suggests a set or inequality.
- **A route to the result**: "show that" gives you a target. Work backwards from the target if stuck.
- **Connected parts**: a later part often uses the answer of an earlier part ("hence"). If you cannot do part (a), state a result and use it in part (b).

### 3. Extended arguments

An extended argument has several linked steps. Marks are given for the **method** (M1), the **accuracy** (A1) and the **reasoning** (AO2/AO3). Write it as:

1. State the definition or formula you will use.
2. Substitute with units.
3. Solve in clear steps; keep exact fractions or surds until the last line.
4. Round only at the end, to the accuracy asked (3 significant figures unless told otherwise).
5. Finish with a sentence in context.

### 4. Numerical methods when an exact solution is impossible

Some equations (e.g. $x^3-x-1=0$, $\int e^{-x^2}dx$) have no exact solution in a simple form. Then use a numerical method:

- **Change of sign** (bisection): if $f$ is continuous and $f(a)$ and $f(b)$ have opposite signs, a root lies between $a$ and $b$.
- **Iteration**: rearrange $f(x)=0$ to $x=g(x)$ and repeatedly apply it.
- **Newton–Raphson**: $x_{n+1}=x_n-\dfrac{f(x_n)}{f'(x_n)}$.

Always state the **accuracy**: the size of the interval, the number of decimal places, and a check by substitution.

### 5. Error and accuracy

- A rounded answer is not exact. Say "to 3 s.f." or "to 2 d.p.".
- The maximum error in rounding to $d$ decimal places is half a unit in the last place (e.g. $\pm0.005$ for 2 d.p.).
- An interval answer (from change of sign) is accurate to the width of the interval. State the root to the required accuracy only when the interval lies entirely on one side of the rounding boundary.
- Check units: a speed must be in m/s, not m; an area in m².

### 6. Diagrams

Draw a sketch with the axes or forces labelled, not a work of art. A diagram can suggest the method and earns marks in mechanics, geometry and graphs, but it is never a proof on its own. In vector and mechanics questions, add a clear diagram with arrows and angles.

### 7. Sanity checks

Before you finish, run four quick checks:

1. **Size**: is the answer the right order of magnitude? A ball dropped from 5 m cannot bounce to 18 m.
2. **Sign**: is a speed positive, a probability between 0 and 1, a length positive?
3. **Units**: does the unit match the quantity asked for (m/s for speed, m² for area)?
4. **Substitution**: put your answer back into the original equation or formula; it should satisfy it to the stated accuracy.

## Key terms

| Term | Meaning |
| --- | --- |
| Problem-solving cycle | represent, model, solve, interpret, evaluate, refine |
| Structure | the hidden pattern or known type behind an unfamiliar question |
| Model | a simplified mathematical description of a real situation |
| Extended argument | a multi-step solution with linked justification |
| Accuracy | how close an answer is to the exact value (decimal places, significant figures) |
| Interval | the range of $x$ values known to contain a root, e.g. $2<x<2.5$ |
| Change of sign | the rule that a continuous function with opposite signs at $a$ and $b$ has a root between them |
| Iteration | repeatedly applying $x_{n+1}=g(x_n)$ to approach a root |
| Newton–Raphson formula | $x_{n+1}=x_n-\dfrac{f(x_n)}{f'(x_n)}$ |
| Hence | "using the result just obtained", which forces you to link parts |
| Sensible units | units that match the context, with the correct unit symbol |
| Sanity check | a quick test that the answer is reasonable (size, sign, units) |
| Recurrence relation | a rule giving each term from the previous term(s) |
| Geometric series | a sum in which each term is a constant ratio times the last |

## Worked examples

### Example 1 (recognise structure: bouncing ball)

A ball is dropped from rest at height $h=5.0$ m above a hard floor. In the model it bounces with coefficient of restitution $e=0.6$, with $g=9.8$ m/s² and no air resistance.
(a) Find the time to the first impact and the speed just before impact.
(b) Find the maximum height reached after the first bounce.
(c) Find the total distance travelled before the ball comes to rest.

**Solution.**
1. **Model** (structure: free fall under gravity, then a geometric pattern of bounces). Take downwards as positive. With $u=0$, $s=5.0$, $a=9.8$: $s=\frac12gt^2$ gives $t=\sqrt{2h/g}$ (M1).
2. $t=\sqrt{\dfrac{2\times5.0}{9.8}}=\sqrt{1.0204}=1.0102\approx1.01$ s (A1).
3. Speed just before impact: $v=\sqrt{2gh}=\sqrt{2\times9.8\times5.0}=\sqrt{98}=9.8995\approx9.90$ m/s (M1, A1).
4. After the bounce the speed upwards is $u_2=ev=0.6\times9.8995=5.9397$ m/s (M1). Max height $h_2=\dfrac{u_2^2}{2g}=\dfrac{35.280}{19.6}=1.800$ m, or directly $h_2=e^2h=0.36\times5.0=1.80$ m (A1).
5. Each bounce reaches $e^2$ times the previous height, so the heights after bounces form a geometric sequence $h_2=0.36h, h_3=0.36^2h,\dots$ with common ratio $r=0.36$ (M1).
6. After the first fall the ball travels up and down each height twice. Total distance $=h+2(h_2+h_3+\dots)=h+2\dfrac{h_2}{1-r}$ (M1) $=5.0+2\times\dfrac{1.80}{0.64}=5.0+5.625=10.625\approx10.6$ m (A1).
7. **Evaluate**: the model ignores air resistance, floor deformation and spin, so real total time and distance will be slightly smaller; the result is acceptable for a hard floor and short rebounds.

### Example 2 (choose a numerical method and assess accuracy)

$f(x)=x^3-2x-5$. Show that there is a root between 2 and 3, and use Newton–Raphson starting from $x_0=2.1$ to find the root to 3 d.p.

**Solution.**
1. $f(2)=8-4-5=-1$ and $f(3)=27-6-5=16$ (M1). The signs differ and $f$ is continuous, so a root lies between 2 and 3 (A1).
2. $f'(x)=3x^2-2$ (M1). With $x_0=2.1$: $x_0^3=9.261$, so $f(2.1)=9.261-4.2-5=0.061$ and $f'(2.1)=3(4.41)-2=11.23$ (M1).
3. $x_1=x_0-\dfrac{f(x_0)}{f'(x_0)}=2.1-\dfrac{0.061}{11.23}=2.1-0.0054319=2.094568$ (A1).
4. One more step: $f(2.094568)\approx0.000186$ and $f'(2.094568)\approx11.162$, so $x_2\approx2.094568-0.000017=2.094551$ (M1).
5. Both $x_1=2.09457$ and $x_2=2.09455$ round to $2.095$, so the root is $2.095$ to 3 d.p. (A1).
6. **Check**: $f(2.09455)\approx0$, and the root is in the interval $(2,3)$ ✓. **Accuracy**: 3 d.p., error at most $\pm0.0005$.

### Example 3 (interpret and evaluate a model)

A cup of coffee has temperature $T$ °C after $t$ minutes, modelled by $T=20+65e^{-0.08t}$.
(a) Find the time when $T=40$.
(b) Interpret the model and state one limitation.

**Solution.**
1. Set $40=20+65e^{-0.08t}$ (M1), so $65e^{-0.08t}=20$ and $e^{-0.08t}=\dfrac{20}{65}=0.30769$ (A1).
2. Take logs: $-0.08t=\ln 0.30769=-1.17865$ (M1), so $t=\dfrac{1.17865}{0.08}=14.733\approx14.7$ minutes (A1).
3. **Interpret**: the coffee reaches 40 °C after about 14.7 minutes (15 minutes to the nearest minute). The model also says the temperature approaches the room temperature 20 °C as $t\to\infty$.
4. **Evaluate**: the model assumes the room temperature stays at 20 °C, that cooling follows Newton's law of cooling with constant $k=0.08$, and that the cup does not lose heat in other ways. It is a good fit for the middle of the cooling; it may be less reliable for long times if the room temperature changes or a lid is added.

## Exam technique and mark-scheme wording

- **Command words**: "Show that" gives a target; "Hence" forces you to use the previous result; "Find" needs working; "Interpret" needs a sentence in context; "Assess the accuracy" needs a statement of error or decimal places.
- In multi-step questions write **one idea per line**. Markers can then give M1 for each correct step even if a later slip changes the answer.
- Give units in every mechanics/statistics answer, e.g. $9.90$ m/s, $14.7$ minutes. A missing unit can cost an accuracy mark.
- For numerical methods, state the function values with signs explicitly: "$f(2)=-1<0$, $f(3)=16>0$, so a root lies in (2, 3)".
- Round only at the end. Keep 4–5 significant figures in the middle of the calculation and state the final accuracy.
- AO3 modelling questions expect three things: the assumption, its effect on the answer ("so the real value would be smaller"), and a sensible refinement.

## Common examiner mistakes

1. Rounding too early (e.g. $t=1.01$ s used in further steps) and losing accuracy marks. Keep full accuracy until the final line.
2. Writing a number without units in mechanics or statistics. Always add m/s, N, minutes and so on.
3. Using a numerical root without stating its accuracy. Say "to 3 d.p." or give the interval.
4. Treating a model answer as exact. State the limitation and the direction of the error.
5. Not checking the sign change: claiming "root in (2, 3)" without showing $f(2)<0$ and $f(3)>0$.
6. Ignoring "hence" and starting again. Use the previous part's result.
7. Using a diagram alone as the justification. Add the calculation or argument.
8. Not interpreting the answer: ending with "$t=14.7$" instead of "the coffee reaches 40 °C after about 14.7 minutes".

## Self-check quiz

1. State the three steps of the problem-solving cycle after "solve".
2. The ball in Example 1 is dropped from 2.0 m with $e=0.5$. Find the height after the first bounce and the total distance travelled.
3. $f(x)=x^3+x-1$. Show there is a root between 0 and 1, and do one Newton–Raphson step from $x_0=0.7$ (use $f'(x)=3x^2+1$).
4. A model predicts a rebound height of 1.80 m, but a video measures 1.42 m. State two possible reasons and one refinement.
5. State the maximum error if a length is given as 12.3 cm.
6. A cooling model is $T=15+80e^{-0.05t}$. Find $t$ when $T=35$, giving your answer to 3 s.f.
7. Explain why "hence" questions cannot be answered by an independent method.

## Self-check answers

1. Interpret, evaluate, and (if needed) refine the model (1 mark each; 3 marks).
2. $h_2=e^2h=0.25\times2.0=0.50$ m (M1, A1). Total $=h+\dfrac{2h_2}{1-e^2}=2.0+\dfrac{1.0}{0.75}=2.0+1.333=3.33$ m (M1, A1).
3. $f(0)=-1<0$, $f(1)=1>0$, $f$ continuous → root in $(0,1)$ (M1, A1). $f(0.7)=0.343+0.7-1=0.043$, $f'(0.7)=3(0.49)+1=2.47$ (M1). $x_1=0.7-\dfrac{0.043}{2.47}=0.7-0.01741=0.6826$ (A1).
4. Air resistance reduces the rebound speed; energy is lost in deforming the floor or ball (1 mark each). Refinement: include an air-resistance or restitution term that depends on speed (1 mark).
5. Half a unit in the last place: $\pm0.05$ cm (1 mark).
6. $80e^{-0.05t}=20$ (M1) → $e^{-0.05t}=0.25$ → $-0.05t=\ln0.25=-1.38629$ (M1) → $t=27.7258\approx27.7$ minutes (A1).
7. "Hence" requires the result just proved to be used; an independent method earns no marks after the first line, so mark-scheme method marks cannot be awarded (1 mark).
