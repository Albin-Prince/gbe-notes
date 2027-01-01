**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, B11.

## What you need to know

A **function model** is a formula that turns an input from a real situation into an output. For example: $C(x)=200+3.5x$ is the cost in pounds of making $x$ items; $h(t)=1.5+20t-4.9t^2$ is the height in metres of a ball $t$ seconds after it is thrown.

**Analogy:** a model is a map of a real road. It shows the main route clearly but leaves out every pothole, sign and side street. A good map answers the question you need; a model is good when it answers the real question to the accuracy needed and you know what it leaves out.

### 1. Building a model

1. Choose a letter for the input (quantity you control or know) and a letter for the output.
2. Write the rule in words, then replace the words by algebra.
3. State the **domain**: the values of the input that make sense in the real situation. Lengths and times are non-negative; often there are upper limits too.
4. State the **range** if it helps.
5. Check the formula on one easy input and check the units are consistent.

### 2. Domain in context

The mathematical formula may allow all real numbers, but the model does not.
- A length must be positive, $x>0$.
- A time starts at $0$, $t\ge 0$.
- A percentage lies between $0$ and $100$.
- A box made from a sheet of card has $0<x<\frac{1}{2}$ (smaller side).

Always give the domain as an inequality in the input letter, for example $0<x<8$, not just "positive".

### 3. Proportion models

- **Direct proportion:** $y=kx^n$ for a constant $k$.
- **Inverse proportion:** $y=\frac{k}{x^n}$.
- Find $k$ from one pair of values, then use the model to predict.
- A graph of $y$ against $x^n$ is a straight line through the origin with gradient $k$.

### 4. Quadratic models

Many models are quadratics, such as profit or height. Complete the square or use $x=-\frac{b}{2a}$ to find the maximum or minimum. Check whether the vertex lies inside the real domain; if not, the best real value is at an endpoint.

### 5. Exponential models

A quantity growing or decaying by a constant factor has the form $A=A_0 e^{-kt}$ (decay) or $A=A_0 e^{kt}$ (growth), where $A_0$ is the starting value. As $t\to\infty$ a decay model tends to $0$; a growth model has no upper limit. A model such as $T(t)=18-6e^{-0.2t}$ tends to a steady value (18 here) rather than to 0.

### 6. Evaluating, refining and criticising a model

A model is a **simplification**. Ask:
- Does the formula fit the data over the whole domain or only part of it?
- Are the assumptions reasonable (for example constant rate, no air resistance, no waste)?
- Does the prediction at an extreme input make sense?
- To **refine** the model, suggest a specific change and say what it improves, for example "add a quadratic term to allow for acceleration" or "use a different function for large $t$".

State **limitations** with reasons in the context, for example "the model predicts a negative area when $x>10$, which is impossible, so it is only valid for $0<x<10$".

## Key terms

| Term | Meaning |
| --- | --- |
| Model | A mathematical description of a real situation |
| Variable | A letter standing for a quantity that can change |
| Parameter | A constant in the model fixed by data, such as $k$ |
| Domain in context | The input values that make sense for the real situation |
| Direct proportion | $y=kx^n$; doubling $x$ scales $y$ by a fixed factor |
| Inverse proportion | $y=k/x^n$ |
| Steady state | The value a model approaches as $t$ becomes large |
| Refinement | A change to a model that makes it fit better |
| Limitation | A specific way the model does not match reality |
| Extrapolation | Using the model outside the range of data it was fitted to |

## Worked examples

### Example 1: volume of a box (4 marks)

A square of side $x$ cm is cut from each corner of a rectangular sheet $20$ cm by $16$ cm, and the flaps are folded up to make an open box. Show that the volume is $V=x(20-2x)(16-2x)$ and state the domain.

1. The base of the box is $(20-2x)$ cm by $(16-2x)$ cm and the height is $x$ cm. (M1)
2. Volume $=$ length $\times$ width $\times$ height $=x(20-2x)(16-2x)=4x^3-72x^2+320x$. (M1 A1)
3. The base sides must be positive: $20-2x>0$ and $16-2x>0$, so $x<8$; also $x>0$. Domain $0<x<8$. (A1)

### Example 2: linear cost model (5 marks)

A workshop has fixed costs of $£200$ per week and costs $£3.50$ for each item made. It can make up to $500$ items a week. The cost is $C(x)=200+3.5x$ pounds for $x$ items.

1. Domain: $0\le x\le 500$. (B1)
2. Cost of $120$ items: $C(120)=200+3.5\times120=200+420=£620$. (M1 A1)
3. Budget $£1000$: $200+3.5x\le 1000$ gives $3.5x\le 800$, so $x\le 228.57$. The number of items is a whole number, so the most items is $228$ (cost $£998$). (M1)(A1)

### Example 3: quadratic profit model (5 marks)

A firm's weekly profit is modelled by $P(x)=-2x^2+80x-600$ pounds, where $x$ is the number of items sold. Find the maximum profit and the range of $x$ for which the profit is positive.

1. Complete the square: $P(x)=-2(x^2-40x)-600=-2\left[(x-20)^2-400\right]-600=-2(x-20)^2+200$. (M1 A1)
2. Maximum profit is $£200$ when $x=20$. (A1)
3. Solve $P(x)=0$: $2x^2-80x+600=0$, so $x^2-40x+300=0$ and $(x-10)(x-30)=0$. (M1)
4. Profits are positive for $10<x<30$, with a whole number of items $11\le x\le 29$. (A1)

### Example 4: exponential cooling model (5 marks)

The temperature in °C of a drink after $t$ minutes is modelled by $T(t)=18-6e^{-0.2t}$ for $t\ge 0$. State the starting temperature, find the long-term temperature, and find the time for the drink to reach $15\,$°C.

1. Starting temperature $T(0)=18-6e^0=18-6=12$ °C. (M1 A1)
2. As $t\to\infty$, $e^{-0.2t}\to 0$, so $T\to 18$ °C: the room temperature. (A1)
3. $15=18-6e^{-0.2t}$ gives $e^{-0.2t}=\frac{3}{6}=\frac12$. (M1)
4. Take logs: $-0.2t=\ln(0.5)$, so $t=\frac{\ln 0.5}{-0.2}=3.4657\dots\approx 3.47$ minutes. (A1)

## Exam technique and mark-scheme wording

- "Show that the volume is …" wants the product of the three lengths shown: a method mark for substituting the dimensions and an accuracy mark for the simplified expression.
- "State the domain" needs an inequality in the letter, for example $0<x<8$, not a sentence such as "positive values only". Look for a physical limit in the words, such as "positive area" or "up to 500".
- In modelling questions, AO3 marks come from **interpreting** the answer in context: "the maximum profit is $£200$ a week when 20 items are sold".
- "Evaluate the model" or "give one limitation" needs a specific reason: "the model assumes the temperature drops at a constant exponential rate, so it cannot allow for the drink being heated".
- When solving $P(x)=0$ and items must be whole numbers, round down for "most items" and choose the integers strictly inside an interval for a strict inequality.
- Answer requests for accuracy ("3 significant figures") at the end, and do not round early.

## Common examiner mistakes

1. Not cancelling two negatives in $-2(x-20)^2$; the bracket $-2[(x-20)^2-400]-600$ gives $+800-600=+200$.
2. Forgetting the real domain, or writing $x\ge 0$ when the context requires $x>0$ or an upper limit such as $x<8$.
3. Rounding the number of items up when the question asks for the maximum affordable, or using $228.57$ items (items are whole numbers).
4. Ignoring the sign of $a$ in a quadratic model: $P=-2x^2+\dots$ has a maximum, not a minimum.
5. Assuming every exponential model decays to $0$; $18-6e^{-0.2t}$ tends to $18$.
6. Giving a general "it is only a model" as a limitation instead of naming one specific assumption.
7. Using a value outside the stated domain and forgetting that the model then has no meaning.

## Self-check quiz

1. A sheet is $10$ cm by $12$ cm, with a square of side $x$ cut from each corner. Write the volume as a product and state the domain.
2. A taxi charges $£3$ plus $£2$ per mile. Write the cost $C(m)$ for $m$ miles and find the cost of $7$ miles.
3. $P=-3x^2+24x-20$ is a profit model. Find the maximum profit.
4. An exponential model gives $T(t)=20-8e^{-0.5t}$ for $t\ge 0$. What is the starting temperature and the long-term temperature?
5. The model $y=30-5e^{-0.1t}$ gives the number of shoppers in a shop $t$ minutes after opening. What does the model predict 2 hours after opening, to the nearest whole number?
6. A model says the height of a ball is $h=2+10t-4.9t^2$. Find the height after 1 second.
7. $y$ is directly proportional to $x^2$. When $x=2$, $y=12$. Find $y$ when $x=5$.
8. Give one specific limitation of a simple linear cost model $C=200+3.5x$.

## Self-check answers

1. Base $(10-2x)$ by $(12-2x)$, height $x$: $V=x(10-2x)(12-2x)$ cm³, domain $0<x<5$.
2. $C(m)=3+2m$ pounds, $0\le m$; $C(7)=3+14=£17$.
3. $P=-3(x^2-8x)-20=-3\left[(x-4)^2-16\right]-20=-3(x-4)^2+28$, so the maximum is $28$ (at $x=4$).
4. Start $T(0)=20-8=12$; long-term $20$.
5. $t=120$: $T=30-5e^{-12}=30-5(0.000006144)=30-0.0000307\approx 30$ shoppers.
6. $h=2+10(1)-4.9(1)=7.1$ m.
7. $y=kx^2$: $12=4k$, so $k=3$; then $y=3(25)=75$.
8. It assumes the cost per item is the same for every item (no bulk discount, no overtime rate) and that fixed costs stay at $£200$.
