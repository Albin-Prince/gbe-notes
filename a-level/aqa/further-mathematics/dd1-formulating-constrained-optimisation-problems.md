**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DD1.

## What you need to know

A **linear programming (LP) problem** asks you to choose the best value of some quantity (the **objective**) when you cannot choose freely: resources, orders or rules limit what is possible. Each limit is a **constraint**. "Linear" means that every expression is a sum of constants times variables — no $x^2$, no $xy$, no $1/x$.

**Analogy:** Think of packing a rucksack with a weight limit. The weight limit is a constraint, the "most useful items" idea is the objective, and you must decide how many of each item to take. Linear programming does the same with numbers: profit per item, hours per item, materials per item.

### 1. The three ingredients

1. **Decision variables** — the unknown amounts you control, such as "let $x$ be the number of chairs made per week".
2. **Objective function** — a single expression to maximise (usually profit or income) or minimise (usually cost or time).
3. **Constraints** — linear inequalities (or equations) that every allowed choice must satisfy, including **non-negativity** $x \ge 0$, $y \ge 0$ for physical amounts.

### 2. Method for formulating a problem

1. Read the question twice. Underline each amount you must decide, and give each one a letter **with its units** ("$x$ = tonnes by road per day").
2. Decide whether the aim is to **maximise** or **minimise**, and write the objective in those variables, e.g. "Maximise $P = 30x + 40y$", where $P$ is profit in pounds.
3. Go through the question sentence by sentence. Translate each limit into words first, then into symbols. Resources available give "$\le$"; minimum requirements give "$\ge$"; an exact order gives "$=$".
4. Add the non-negativity constraints $x \ge 0$, $y \ge 0$ (and $z \ge 0$ if there are three variables).
5. Add **integer** conditions only if the variables count whole objects (chairs, bags). Tonnes of sand or litres of liquid may be fractional.
6. Test your model: pick a sensible choice and check that each constraint behaves as the words say.

### 3. Translating words into inequalities

| Words | Symbols |
|---|---|
| "at most", "no more than", "a maximum of" | $\le$ |
| "at least", "no fewer than", "a minimum of" | $\ge$ |
| "exactly", "must make", "an order for" | $=$ |
| "$A$ takes twice as long as $B$" | time $= k_A x + k_B y$, with $k_A = 2k_B$ |
| "$y$ is at least half of the total" | $y \ge \tfrac12(x+y)$ |
| "the ratio of $x$ to $y$ is at most $3:2$" | $2x \le 3y$ |
| "each unit of $X$ needs 2 hours, $Y$ needs 3 hours, 40 hours available" | $2x + 3y \le 40$ |

Percentages are safer written as fractions or decimals of the total, e.g. "at most 60% of the total by rail" becomes $y \le 0.6(x+y)$, then $0.4y \le 0.6x$, that is $2y \le 3x$. Clear decimals out of constraints so the numbers are whole.

### 4. Linear programming model and its assumptions

A **two-variable LP model** is: optimise $P = ax + by$ (or $C = ax + by$) subject to linear inequalities $Ax + By \le C$ type, and $x, y \ge 0$.

The basic model assumes:

- **Linearity** — each extra unit costs or earns the same amount (no bulk discounts).
- **Divisibility** — fractional amounts are allowed unless integers are stated.
- **Certainty** — the numbers in the question are known exactly.
- **Additivity** — the total use is the sum of the uses of each item.

State these limitations when the question asks you to criticise a model. A solution that is not integer is still the LP answer; rounding it may not give the true best whole-number answer unless you check.

### 5. Common families of linear programming problem

| Family | Objective | Typical constraints |
|---|---|---|
| Production mix | Maximise profit from $x$ chairs, $y$ tables | hours, materials, minimum orders, integers |
| Diet or blending | Minimise cost of $x$ bags of X, $y$ of Y | minimum nutrients, capacity, proportions |
| Transport or haulage | Minimise cost of moving $x$ by road, $y$ by rail | supply, demand, capacity, share limits |
| Work allocation | Maximise output of $x$ staff on job A, $y$ on job B | hours available, ratios between jobs |

In each family the method is the same: name the variables, state the objective, then turn each fact into one inequality. Three-variable problems (for example three products) are written the same way but are solved later with the simplex algorithm.

### 6. Equality constraints and equations

A sentence such as "the order must be for exactly 100 boxes" gives an equality, e.g. $x + y = 100$. An equality is a valid linear constraint, but it is harder to start from than a "$\le$" constraint: the simplex method needs an artificial variable for it. When a model has both "$\le$" and "$\ge$" constraints, the two-stage simplex method is used.

### 7. Criticising a model

When a question asks for limitations, link each assumption to the practical situation:

- Fractional solutions (for example 4.3 chairs) are not possible, so an integer condition or a rounded check is needed.
- Linear cost per unit ignores bulk discounts and overtime rates.
- Fixed numbers ignore uncertainty in demand, prices or machine breakdowns.
- Proportion constraints assume the mix is adjustable, which may not be true for a fixed contract.

## Key terms

| Term | Meaning |
|---|---|
| Decision variable | The unknown amount you choose, written as a letter, with units |
| Objective | The single quantity to make as large or as small as possible |
| Objective function | The algebraic expression for the objective, such as $P = 30x + 40y$ |
| Constraint | A linear inequality or equation that a valid choice must satisfy |
| Feasible | A choice that satisfies every constraint |
| Feasible region | The set of all feasible choices |
| Non-negativity | The constraints $x \ge 0$, $y \ge 0$ for physical quantities |
| Integer constraint | A rule that a variable must be a whole number |
| Linear | Every term is a constant or a constant times one variable to the first power |
| Minimisation | An objective you want as small as possible, usually cost |
| Maximisation | An objective you want as large as possible, usually profit |
| Resource constraint | A limit on what is available, written with $\le$ |
| Requirement constraint | A minimum that must be met, written with $\ge$ |
| Relaxation | Allowing fractional values and ignoring integrality |

## Worked examples

### Example 1: furniture workshop (3 marks)

A carpenter makes $x$ chairs and $y$ tables each week. Each chair takes 2 hours to cut and 1 hour to assemble; each table takes 1 hour to cut and 2 hours to assemble. At most 60 hours of cutting and 48 hours of assembling are available each week. A council contract requires at least 10 items in total. Each chair gives a profit of £30 and each table £40. Formulate this as a linear programming problem. Do not solve it.

Solution: Let $x$ be the number of chairs and $y$ the number of tables made each week. Maximise profit $P = 30x + 40y$ (M1 objective). Cutting: $2x + y \le 60$ (A1). Assembling: $x + 2y \le 48$ (A1). Contract: $x + y \ge 10$, with $x, y \ge 0$ and $x, y$ integers (A1). Check: $(24, 12)$ uses $48 + 12 = 60$ cutting hours, $24 + 24 = 48$ assembling hours and $36 \ge 10$ items. (3 marks)

### Example 2: diet supplement (4 marks)

A vet makes a supplement from $x$ bags of mix X and $y$ bags of mix Y. Each bag of X gives 2 units of protein and 1 unit of vitamins and costs £5; each bag of Y gives 1 unit of protein and 3 units of vitamins and costs £4. The supplement must give at least 12 units of protein and at least 15 units of vitamins, and may contain at most 12 bags in total. Formulate a linear programming problem to minimise the cost.

Solution: Let $x$ and $y$ be the numbers of bags of X and Y. Minimise cost $C = 5x + 4y$ (M1). Protein: $2x + y \ge 12$; vitamins: $x + 3y \ge 15$ (M1, A1). Total bags: $x + y \le 12$, with $x, y \ge 0$ and integers (A1). Check: $(3, 4)$ costs £31, gives $6 + 4 = 10$ protein units — not enough, so the protein constraint matters. (4 marks)

### Example 3: three variables — fertiliser works (5 marks)

A factory makes $x$, $y$ and $z$ tonnes of three fertilisers in a week. Profits are £20, £30 and £40 per tonne. Each tonne needs 2, 1 and 1 hours of machine time respectively, and there are 40 machine hours per week. Labour need is 1, 2 and 3 hours per tonne, with 60 hours available. Total output cannot exceed 24 tonnes, and at least 6 tonnes of the first fertiliser must be made. Formulate this as a linear programming problem.

Solution: Let $x, y, z$ be tonnes of the three fertilisers. Maximise $P = 20x + 30y + 40z$ (M1). Machine time: $2x + y + z \le 40$ (A1). Labour: $x + 2y + 3z \le 60$ (A1). Output and minimum: $x + y + z \le 24$ and $x \ge 6$, with $x, y, z \ge 0$ (A1). The tonnes need not be integers, so no integer condition is added (A1). (5 marks)

### Example 4: a proportion constraint — haulage (4 marks)

A haulier must move at least 50 tonnes of stone per day. Up to 40 tonnes per day can go by road at £12 per tonne; the rest goes by rail at £8 per tonne. Company policy allows at most 60% of the total tonnage to go by rail. Write a linear programming model that minimises daily cost.

Solution: Let $x$ be tonnes by road and $y$ tonnes by rail per day. Minimise $C = 12x + 8y$ (M1). At least 50 tonnes: $x + y \ge 50$ (A1). Road limit: $x \le 40$. Rail at most 60% of total: $y \le 0.6(x+y)$, so $0.4y \le 0.6x$, giving $2y \le 3x$ (M1, A1). With $x, y \ge 0$, the model is complete. (4 marks)

## Exam technique and mark-scheme wording

- **Define the variables first, with units.** Write "Let $x$ be the number of … per week". A mark is often given for this, and an unlabelled $x$ can cost later interpretation marks.
- Use the command word exactly: "formulate" means write the objective and constraints only — do not solve. "Solve" means find the optimal value and location, and state it in context.
- Write the objective as a labelled equation ("Maximise $P = 30x + 40y$"). Do not just write "maximise $30x + 40y$": a named objective makes final interpretation easy.
- **Always include non-negativity.** It is a separate mark in many mark schemes, and its absence is a standard "do not accept" when the variable is a physical quantity.
- Convert every sentence of the question into exactly one constraint. If the question gives 4 facts, expect 4 constraints plus non-negativity.
- For percentages, show the rearrangement: $y \le 0.6(x+y)$ then $2y \le 3x$. The intermediate line can earn a method mark if the final form is equivalent and correct.
- If the answer is in "context", name the units: "a weekly profit of £1200", "30 chairs and 20 tables".
- Integer conditions earn a mark only when the question counts whole items. "Tonnes", "litres" and "hours" do not need them unless stated.

## Common examiner mistakes

1. Writing $x + y = 10$ for "at least 10 items". Correct: $x + y \ge 10$. Check the direction of every inequality with a quick test point.
2. Forgetting non-negativity. Correct: always add $x \ge 0$, $y \ge 0$ (and $z \ge 0$).
3. Writing a proportion as a difference: "at most 60% by rail" is $y \le 0.6(x+y)$, not $y \le 0.6x$ and not $y \le x - 0.6$.
4. Putting the profit and cost in the same expression. Correct: one objective only — maximise profit **or** minimise cost.
5. Mixing units: "2 hours per chair" must be paired with the 60 in hours, not with 60 minutes. Convert everything to the same unit.
6. Adding an integer condition to tonnes or litres, or leaving it out for chairs. Correct: integers only for countable items.
7. Moving terms wrongly when clearing decimals: from $y \le 0.6(x+y)$ the correct next line is $0.4y \le 0.6x$, then $2y \le 3x$.
8. Solving the problem when the question says "formulate". Correct: stop at the model and say what each variable represents.

## Self-check quiz

1. State the three ingredients of a linear programming model.
2. A firm makes $x$ chairs and $y$ tables. Write the objective for a weekly profit of £25 per chair and £35 per table, and state whether it is maximised or minimised.
3. Write the constraint for "no more than 40 hours of machine time, where each chair needs 2 hours and each table needs 1 hour".
4. Write the constraint for "at least 12 units of protein, where X gives 2 units and Y gives 1 unit per bag".
5. A blend contains $x$ litres of A and $y$ litres of B. "A must be at least one third of the total." Write this as a linear constraint in whole numbers.
6. Why is $x \ge 0$ always needed for a quantity of goods?
7. When should you add "$x$ and $y$ are integers" to a model?
8. "An order requires exactly 100 boxes." Write the constraint.

```youtube
id: IOLIMr5hnPk
title: AQA Decision 1 9.02 Linear Programming: Finding the Inequalities from a worded problem
channel: TLMaths
```

## Self-check answers

1. Decision variables, an objective function (maximise or minimise), and constraints (including non-negativity). (2 marks)
2. Maximise $P = 25x + 35y$, where $P$ is weekly profit in pounds. (1 mark)
3. $2x + y \le 40$. (1 mark)
4. $2x + y \ge 12$. (1 mark)
5. $x \ge \tfrac13(x+y)$, so $3x \ge x + y$, that is $2x \ge y$. (2 marks)
6. You cannot make or sell a negative amount; non-negativity is a constraint of the physical problem. (1 mark)
7. Only when the variables count whole objects (chairs, bags, machines), not when they measure continuous amounts such as tonnes or litres. (1 mark)
8. $x + y = 100$. (1 mark)
