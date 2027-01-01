**Specification:** AQA A-Level Mathematics 7357 — Overarching themes, OT2.

## What you need to know

OT2 is the "mathematical problem solving" theme. Unlike a routine exercise, a problem-solving question does not tell you which method to use. You must recognise the structure of the situation, choose a method, carry out an extended argument, and interpret the answer. The theme is linked to quadratics, indices and surds, trigonometric graphs and equations, functions in modelling, tangents and turning points, arithmetic series, straight lines, solving differential equations, log graphs and exponential models, correlation and regression, quantities and units, locating roots and iteration, the trapezium rule, Newton–Raphson, the general binomial expansion, the normal distribution, trigonometric modelling, sampling and the large data set, representing and interpreting data, forces and Newton's laws, friction and inclined planes, probability and Venn diagrams, and conditional probability.

**Analogy:** problem solving is like finding your way through a maze you have not seen before. You look at the whole maze first, pick a route, notice dead ends, go back, and try a different path. You do not run into the first wall and stop.

### 1. The problem-solving cycle

1. **Specify the problem.** What is given, what is unknown, and what connects them?
2. **Collect and represent the information.** Name variables, draw a diagram, put data in a table, or write equations and inequalities.
3. **Process the information.** Choose a method and carry it out carefully.
4. **Interpret the result.** Say what the answer means in the original situation, with units.
5. **Check and repeat.** Does the answer make sense? If not, go round the cycle again with a better model or method.

### 2. Recognising structure

Most "hard" questions hide a familiar idea behind words. To find the structure:

- Draw a diagram and label everything that is known and unknown.
- Give each unknown quantity a letter, then translate the words into equations.
- Ask "what kind of quantity is this?" A rate suggests differentiation, an area under a rate suggests integration, a total of equal steps suggests an arithmetic series, and "how many ways" suggests counting or the binomial distribution.
- Simplify the numbers first on a small example to see the pattern.

### 3. Constructing an extended argument

An extended argument has a plan. Write down the aim ("we must show that …"), then arrange the steps in logical order, justify each step, and finish with the conclusion. If the question says "show that", the answer is given to you: work from the left-hand side towards it and never assume the result in the first line.

### 4. Numerical methods and accuracy

Some equations cannot be solved exactly. A **numerical method** gives an approximate solution to a required accuracy. Iteration, Newton–Raphson, and the trapezium rule are the main examples in this course. Always state the accuracy: for example, "the root is $1.3247$ to 4 decimal places". If a method keeps changing the digit that is supposed to be settled, the answer is not yet accurate to that many places. Check that the answer makes sense: a length cannot be negative, and a probability cannot exceed $1$.

### 5. Diagrams and checking

A clear diagram often reveals the method. In mechanics, extract the information from the question diagram and draw your own force or motion diagram. After finding an answer, check it against the original question: substitute it back, check units, check the size of the number, and check whether a sensible rounding was used.

## Key terms

| Term | Meaning |
| --- | --- |
| Problem-solving cycle | Specify, collect and represent, process, interpret, repeat |
| Structure | The underlying mathematical pattern (a quadratic, a rate, a series) hiding in the words |
| Variable | A letter standing for an unknown quantity |
| Model | A simplified mathematical description of a real situation |
| Extended argument | A chain of justified steps leading from the given information to the conclusion |
| Numerical method | A method that finds an approximate solution, to a stated accuracy |
| Iteration | Repeated use of a formula to get closer and closer to a root |
| Required accuracy | The number of decimal places or significant figures the answer must be given to |
| Interpretation | Saying what a mathematical answer means in the original context |
| Check | Testing the answer for sense: units, size, sign and substitution back |
| "Show that" question | A question where the result is given and you must derive it, not assume it |
| "Hence" | Use the result you have just found in the next part |
| "Otherwise" / "Hence or otherwise" | "Hence" means use the previous part; "otherwise" allows any valid method |
| Assumption | A fact you treat as true to simplify the problem |

## Worked examples

### Example 1: recognising structure (4 marks)

A rectangle is 3 cm longer than it is wide. Its area is 40 cm². Find its dimensions.

**Solution:** Let the width be $w$ cm, so the length is $w+3$ cm (1 mark). Area gives $w(w+3)=40$, so $w^2+3w-40=0$ (1 mark). Factorising, $(w+8)(w-5)=0$, so $w=5$ or $w=-8$ (1 mark). A width must be positive, so $w=5$ and the length is 8 cm. Check: $5\times8=40$. (1 mark)

### Example 2: an iterative numerical method (5 marks)

The equation $x^3-x-1=0$ has a root near $1.3$. Use $x_{n+1}=(x_n+1)^{1/3}$ with $x_0=1$ to find the root to 4 decimal places, and state why the answer is accurate to 4 decimal places.

**Solution:** $x_1=(1+1)^{1/3}=1.2599$ (1 mark). $x_2=(1.2599+1)^{1/3}=1.3123$, $x_3=1.3224$ (1 mark). Continuing: $x_4=1.3243$, $x_5=1.3246$, $x_6=1.3247$, $x_7=1.3247$ (2 marks). Two successive values round to the same 4 decimal places, so the root is $1.3247$ to 4 d.p. (1 mark).

### Example 3: structure and interpretation (5 marks)

The sum of two numbers is 10 and the sum of their squares is 58. Find the two numbers.

**Solution:** Let the numbers be $x$ and $y$. Then $x+y=10$ and $x^2+y^2=58$ (1 mark). Using $(x+y)^2=x^2+2xy+y^2$: $100=58+2xy$, so $xy=21$ (2 marks). Then $x$ and $y$ are the roots of $t^2-10t+21=0$, that is $(t-3)(t-7)=0$ (1 mark). The numbers are 3 and 7. Check: $3+7=10$ and $9+49=58$. (1 mark)

## Exam technique and mark-scheme wording

- **Start with a plan, and show it.** Marks are given for defining variables, drawing the diagram and writing the equation, not only for the final answer.
- **Do not lose the context.** Give units, round to a sensible accuracy for the situation, and write a sentence interpreting the answer when the question is set in a real context.
- **"Show that" means derive, not assume.** Start from the given expression and work towards the printed result. Copying the given result into your first line earns no marks.
- **State accuracy in numerical methods.** Write "to 3 decimal places" or "to 3 significant figures", and say how you know (for example, two successive iterations give the same rounded value).
- **Check the answer is possible.** Reject negative lengths, probabilities above 1, and speeds that are negative when the direction is fixed.
- **"Hence" links the parts.** Use the previous part; if the link is not obvious, look at what the previous part produced.

## Common examiner mistakes

1. Not defining the unknown: writing an equation in $x$ with no statement of what $x$ represents loses a mark.
2. Assuming the "show that" result in the first line instead of deriving it.
3. Giving a numerical answer with no stated accuracy or no reason why it is accurate enough.
4. Keeping a negative root for a length, time or other positive quantity, or failing to reject a probability above 1.
5. Ignoring "hence" and starting again by a long method, which wastes time and can lose marks.
6. Writing an answer to more decimal places than the input data could support.
7. Leaving the answer as an equation or decimal with no interpretation sentence when the question asks for a meaning in context.

## Self-check quiz

1. List the five stages of the problem-solving cycle.
2. A rectangle has perimeter 26 cm and area 36 cm². What equations can you write, and what kind of equation results?
3. In a numerical method, why does finding the same rounded value twice make the answer reliable?
4. What does "show that" tell you about the answer?
5. The equation $x^3+x-5=0$ has a root near $1.5$. With $x_{n+1}=(5-x_n)^{1/3}$ and $x_0=1$, find $x_1$ and $x_2$ to 4 decimal places.
6. A student finds $p=1.4$ for a probability and says "this is close enough". Explain why this is wrong.
7. The sum of two numbers is 8 and their product is 12. Form a quadratic equation for one of the numbers.
8. Give two checks you can make on any final answer.

## Self-check answers

1. Specify the problem; collect and represent the information; process it; interpret the results; repeat if needed.
2. Let the sides be $a$ and $b$ cm. Then $2a+2b=26$ (so $a+b=13$) and $ab=36$. Using $b=13-a$ gives $a(13-a)=36$, or $a^2-13a+36=0$: a quadratic equation.
3. The digits that have settled do not change when the process continues, so the iteration has converged to the value shown.
4. That the answer is given, so you must work from the given information to reach it and must not assume it in the first line.
5. $x_1=(5-1)^{1/3}=4^{1/3}=1.5874$; $x_2=(5-1.5874)^{1/3}=3.4126^{1/3}=1.5055$.
6. A probability must satisfy $0\le p\le1$, so $1.4$ cannot be a probability; it is not a rounding issue but a wrong answer.
7. With $x+y=8$ and $xy=12$, $y=8-x$ gives $x(8-x)=12$, so $x^2-8x+12=0$.
8. Substitute the answer back into the original equation or situation; check units, sign and size; check the degree of accuracy.
