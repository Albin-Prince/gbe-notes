**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DD4.

## What you need to know

After the simplex algorithm has finished, the tableau holds much more than the optimal value. It tells you the best amounts to produce, which resources are unused, how much each resource is worth (**shadow price**), and whether the problem is optimal or has **multiple optima**. In an exam you often read these facts straight from a tableau you are given.

**Analogy:** A final tableau is like a payslip. It shows what you earned (the objective), what each item was (the basic variables), what was left over (the unused slacks), and the rate for extra hours (the shadow prices).

### 1. What each part of a tableau means

- **Columns:** one per variable, then the slack (and surplus) variables, then the objective, then the **value column** (RHS).
- **Rows:** one per basic variable. The left-hand label names that basic variable.
- **Basic variable:** has $1$ in its own row and $0$ everywhere else; its value is the RHS of that row.
- **Non-basic variable:** not named in the left column; its value is $0$.
- **Objective row:** the RHS is the value of the objective. If any entry in the non-basic columns is negative, the tableau is **not** optimal.

### 2. Reading the solution in four steps

1. Look at the basic variables (left column). Read each value from the RHS of its row.
2. Set every non-basic variable to $0$.
3. Read the objective value from the RHS of the objective row.
4. Check the tableau is optimal: no negative entries in the objective row among the non-basic columns.

### 3. Interpreting the slacks

A **slack variable** measures unused resource. In the final tableau:

- $s_i = 0$ means resource $i$ is fully used — it limits the answer.
- $s_i > 0$ means resource $i$ has that many units left over — it is not limiting.

For a minimisation problem, a **surplus variable** with a positive value means the requirement is exceeded by that amount; a surplus of $0$ means the requirement is exactly met.

### 4. Shadow prices (dual values)

The entry in the **objective row under a slack column** is the **shadow price** of that resource: the amount the optimal value of the objective rises when the resource increases by one unit, as long as the same variables stay basic. Equivalently, it is the most you should pay for one extra unit of the resource.

- A slack that is **basic** with value $> 0$ (resource not fully used) always has shadow price **$0$**.
- A slack that is **non-basic** (resource fully used) has a positive shadow price in the final objective row.
- Shadow prices are unchanged only over a range. For a change $\Delta$ in resource $i$, add $\Delta \times$ (column of $s_i$ in the basic rows) to the RHS values. The basis stays optimal while every RHS stays $\ge 0$; beyond that the tableau must be re-worked.

### 5. Other things a tableau tells you

- **Not yet optimal:** if the objective row has a negative entry, the variable in that column enters; find the leaving row by the smallest positive ratio. The current RHS values give the present basic solution.
- **Multiple optima:** if a non-basic variable has a $0$ entry in the final objective row, the objective is parallel to an edge: there are other optimal solutions. Pivot on that variable (smallest positive ratio) to find a second optimal vertex; the objective value does not change.
- **Degenerate solution:** a basic variable equals $0$. The solution is still optimal if the objective row has no negatives.
- **New product check:** a new product using $a_i$ units of resource $i$ per unit and giving profit $c$ is worth making if $c > \sum a_i \times (\text{shadow price of resource } i)$.
- **Two-stage tableaus:** after Stage 1, a value of $W = 0$ means feasible; $W < 0$ means no feasible solution. Artificial variables must be $0$ before Stage 2.

## Key terms

| Term | Meaning |
|---|---|
| Value column | The RHS column of a tableau; holds the values of the basic variables and of the objective |
| Basic variable | A variable named in the left column of a tableau; it equals the RHS in its row |
| Non-basic variable | A variable not in the left column; it equals $0$ |
| Objective row | The row for $P$ (or $W$ or $C$); its RHS is the current objective value |
| Optimal tableau | A final tableau with no negative entries in the objective row |
| Shadow price | The change in the optimal objective per unit increase in a resource; the entry under its slack in the objective row |
| Unused resource | A slack variable that is basic with a positive value; its shadow price is $0$ |
| Binding constraint | A constraint with slack $0$ in the optimal solution |
| Multiple optima | A non-basic variable has $0$ in the final objective row; more than one optimal solution exists |
| Degenerate | A basic variable has value $0$ in the current solution |
| Ratio test | The rule that chooses the leaving row: smallest positive RHS $\div$ pivot-column entry |
| Sensitivity | How the solution changes when a resource or coefficient changes |
| Surplus variable | A variable subtracted from a $\ge$ constraint; positive means the requirement is exceeded |
| Artificial variable | A temporary variable used in Stage 1; it must equal $0$ in a feasible problem |

## Worked examples

### Example 1: reading a final tableau (5 marks)

A firm maximises daily profit $P = 6x + 2y$, where $x$ and $y$ are units of two products. Resource A (kg of metal) gives $2x + y \le 10$; resource B (hours of labour) gives $x + 2y \le 20$. The final tableau is:

| Basic | $x$ | $y$ | $s_1$ | $s_2$ | $P$ | RHS |
|---|---|---|---|---|---|---|
| $x$ | 1 | $1/2$ | $1/2$ | 0 | 0 | 5 |
| $s_2$ | 0 | $3/2$ | $-1/2$ | 1 | 0 | 15 |
| $P$ | 0 | 1 | 3 | 0 | 1 | 30 |

State the optimal production plan, the maximum profit, and the amount of each resource left unused. Interpret the tableau.

Solution: Basic variables are $x = 5$ and $s_2 = 15$; non-basic $y = 0$ and $s_1 = 0$ (M1). So make $5$ units of $x$ and $0$ units of $y$, giving a maximum profit $P = 30$ (A1). $s_1 = 0$: all 10 kg of metal are used, so metal is binding (A1). $s_2 = 15$: 15 of the 20 labour hours are left unused, so labour is not binding (A1). The objective row has no negative entries, so the tableau is optimal (A1). Check: $2(5) = 10 \le 10$ and $5 + 0 = 5 \le 20$, giving $P = 6(5) = 30$. (5 marks)

### Example 2: shadow prices and a new product (6 marks)

Use the final tableau of Example 1. (a) State the shadow prices of resources A and B and explain what they mean. (b) A new product would use 2 kg of metal and 1 hour of labour and give £7 profit per unit. Explain, using shadow prices, whether the firm should make it.

Solution: (a) The shadow price is the entry under the slack in the objective row (M1). For A: $3$ (M1, A1). Each extra kg of metal would raise the maximum daily profit by £3, as long as the same variables stay basic. For B: $0$ (A1), because labour is not fully used ($s_2 = 15 > 0$); an extra labour hour adds nothing. (b) The profit needed to cover the resources used is $2 \times 3 + 1 \times 0 = 6$ (M1). The new product gives £7, which is more than £6, so it should be made (A1): it earns £1 per unit more than the resources could earn in the current plan. (6 marks)

### Example 3: a tableau that is not yet optimal (5 marks)

The tableau below comes from a maximisation problem with constraints $x + y \le 4$ and $x \le 2$.

| Basic | $x$ | $y$ | $s_1$ | $s_2$ | $P$ | RHS |
|---|---|---|---|---|---|---|
| $s_1$ | 0 | 1 | 1 | $-1$ | 0 | 2 |
| $x$ | 1 | 0 | 0 | 1 | 0 | 2 |
| $P$ | 0 | $-2$ | 0 | 3 | 1 | 6 |

(a) Write down the current values of $x$, $y$, $s_1$, $s_2$ and $P$. (b) State which variable enters and which leaves in the next iteration, and the pivot element.

Solution: (a) Basic: $s_1 = 2$ and $x = 2$; non-basic: $y = 0$ and $s_2 = 0$; objective RHS: $P = 6$ (M1, A1). (b) The objective row has a negative entry $-2$ in the $y$ column, so the tableau is not optimal and $y$ enters (M1). Ratios: $s_1$ row: $2/1 = 2$; the $x$ row has $0$ in the $y$ column so it is ignored (M1). $s_1$ leaves and the pivot element is $1$ (A1). The next pivot will give $y = 2$, $x = 2$, $P = 10$. (5 marks)

### Example 4: sensitivity — changing a resource (6 marks)

Use the final tableau of Example 1 again. Let metal (resource A) increase from 10 kg to 14 kg. (a) Use the tableau to find the new optimal plan and profit. (b) Find the largest increase in metal for which the same basis stays optimal, and the corresponding profit.

Solution: (a) Increasing resource A by $\Delta = 4$ changes the RHS of the $x$ row by $\tfrac12 \Delta = 2$ and the RHS of the $s_2$ row by $-\tfrac12 \Delta = -2$, using the $s_1$ column (M1). New values: $x = 5 + 2 = 7$, $s_2 = 15 - 2 = 13$, $y = 0$ (A1). Profit $= 30 + 3 \times 4 = 42$ (A1). Check directly: $2(7) + 0 = 14$ kg, $7 + 0 = 7 \le 20$ hours, $P = 6(7) = 42$. (b) The basis stays optimal while $x \ge 0$ and $s_2 \ge 0$: $x = 5 + \tfrac12\Delta \ge 0$ gives $\Delta \ge -10$; $s_2 = 15 - \tfrac12\Delta \ge 0$ gives $\Delta \le 30$ (M1). So metal can rise by at most 30 kg, from 10 kg to 40 kg (A1). At $\Delta = 30$: $x = 20$, $s_2 = 0$ and $P = 30 + 3(30) = 120$ (A1). (6 marks)

## Exam technique and mark-scheme wording

- **Name the basic variables first:** "The basic variables are $x$ and $s_2$, so $x = 5$ and $s_2 = 15$; non-basic variables $y = s_1 = 0$." This sentence pattern earns method and accuracy marks.
- "State" questions need only the value, but "interpret" questions need the units and the meaning: "$s_2 = 15$ means 15 of the 20 labour hours are unused".
- For shadow prices, say where you read it: "the entry in the objective row under $s_1$ is 3, so the shadow price of metal is £3 per kg". A bare "$3$" without units can lose an accuracy mark.
- Explain a zero shadow price: "labour is not fully used, so extra hours add no profit".
- Sensitivity answers need the two inequalities: show how the RHS values change with $\Delta$, then solve each $\ge 0$.
- When a question says "explain why the tableau is not optimal", mention the negative entry in the objective row and name the entering variable.
- Use "do not accept" habits: do not say "one extra unit always adds £3" without the range condition; the shadow price holds only while the same basis is optimal.

## Common examiner mistakes

1. Reading the objective value from the wrong row. Correct: it is the RHS of the objective row, not a basic row.
2. Treating a non-basic variable as unknown. Correct: every non-basic variable equals $0$.
3. Saying "resource A has 0 units left" without meaning: $s_1 = 0$ means the resource is fully used (binding), not that none is available.
4. Giving a shadow price for a resource with unused slack. Correct: if the slack is basic and positive, the shadow price is $0$.
5. Claiming a negative entry in the objective row is fine. Correct: a negative entry among the non-basic columns means the tableau is not optimal.
6. Forgetting units or the direction of the shadow price ("£3 per kg of metal increases maximum profit by £3").
7. Using a shadow price beyond its range. Correct: state the range; beyond it, re-work the tableau.
8. Missing multiple optima when the final objective row has a $0$ under a non-basic variable. Correct: say there are alternative optimal solutions along that edge.

## Self-check quiz

1. In a final tableau, which variables are zero and which are read from the RHS?
2. A final maximisation tableau has $s_1 = 0$ and $s_2 = 8$. What do these two values mean?
3. The objective row of a final tableau has entries $0, 0, 4, 0$ under the columns $x, y, s_1, s_2$. State the shadow prices of resources 1 and 2 and explain the zero.
4. What does a negative entry in the objective row tell you about a tableau?
5. A final tableau has a $0$ in the objective row under a non-basic variable $z$. What does this mean?
6. In a final maximisation tableau, $P = 24$ and the shadow price of labour is $5$, with labour currently 12 hours. What is the new maximum if 15 hours are available (assume the basis stays optimal)?
7. In a two-stage tableau after Stage 1, $W = -2$. What can you conclude?
8. A basic variable in the optimal tableau has value $0$. What is this called, and is the solution still optimal?

```youtube
id: R3_CC2O6wks
title: OCR MEI MwA J: Simplex Algorithm: 07 Interpreting Tableaus
channel: TLMaths
```

## Self-check answers

1. Non-basic variables are zero; basic variables are read from the RHS of their rows (the objective from the RHS of the objective row). (1 mark)
2. $s_1 = 0$: resource 1 is fully used (binding). $s_2 = 8$: 8 units of resource 2 are unused. (2 marks)
3. Shadow price of resource 1 is $4$; shadow price of resource 2 is $0$, because resource 2 is unused ($s_2$ would be basic and positive). (2 marks)
4. The tableau is not optimal: the variable in that column should enter, so the objective can still improve. (1 mark)
5. There are multiple optima: the objective is parallel to an edge, so other solutions give the same optimal value. (1 mark)
6. Extra $= 3$ hours; profit increases by $3 \times 5 = 15$, so new maximum $= 24 + 15 = 39$. (2 marks)
7. The artificial variables cannot all be zero, so the original problem has no feasible solution. (1 mark)
8. The solution is degenerate; yes, it is still optimal if there are no negative entries in the objective row. (1 mark)
