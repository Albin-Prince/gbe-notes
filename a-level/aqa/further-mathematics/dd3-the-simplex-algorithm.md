**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DD3.

## What you need to know

Drawing graphs works for two variables. For three variables (and for many constraints) we use the **simplex algorithm**: an arithmetic method that starts at one feasible corner and moves to a better neighbouring corner until no better move exists. It is repeated row reduction on a table called a **tableau**.

**Analogy:** You are climbing a hill made of flat triangular faces. From the corner where you stand, you look for the steepest edge going up; you walk up that edge to the next corner; then you look again. When no edge goes up, you are at the top.

### 1. Standard form: slack variables

A **$\le$ constraint** becomes an equation by adding a **slack variable**: the slack measures unused resource.

$$2x + y \le 10 \quad \text{becomes} \quad 2x + y + s_1 = 10, \quad s_1 \ge 0.$$

For a maximisation problem "Maximise $P = ax + by$" with all constraints of type $\le$:

1. Add a slack variable to each constraint to make equations.
2. Write the objective as $P - ax - by = 0$.
3. Put the coefficients in a tableau. Rows are the constraints plus the objective row. Columns are the variables, then the slacks, then $P$, then the **value (RHS)** column.
4. The variables with a single $1$ in their column are the **basic variables**; their values are in the RHS. All other variables are **non-basic** and equal $0$.

### 2. The pivot (one iteration)

1. **Entering variable:** look along the objective row. If every entry is $\ge 0$, stop — the tableau is optimal. Otherwise choose the most negative entry (if two tie, choose either, or the left-most); its column is the **pivot column**.
2. **Leaving variable:** for each basic row with a **positive** entry in the pivot column, compute the ratio (RHS) $\div$ (pivot-column entry). **Ignore zero or negative entries** — a negative ratio would make a variable negative. The row with the **smallest ratio** leaves; that row is the **pivot row**.
3. **Pivot element:** the entry at the pivot row and pivot column. Divide the pivot row by the pivot element so that the pivot element becomes $1$.
4. **Clear the pivot column:** for every other row (including the objective row), subtract the right multiple of the new pivot row, so the pivot column entry becomes $0$.
5. The entering variable replaces the leaving variable as the basic variable of the pivot row. Go back to step 1.

### 3. Reading the final tableau

When no entry in the objective row is negative, the tableau is optimal:

- Each basic variable equals the RHS in its row.
- Every non-basic variable is $0$.
- The value of $P$ is the RHS of the objective row (the coefficient $1$ sits in the $P$ column).

If a basic variable is $0$ (a zero ratio was chosen), the solution is **degenerate**; the method still works. If every entry in the pivot column is $\le 0$, the problem is **unbounded** (no maximum exists).

### 4. Three variables

The method is the same; there are simply more columns (one per variable, one per slack). Each pivot step has one entering variable and one leaving variable.

### 5. Two-stage simplex: "$\ge$" constraints and minimisation

A "$\ge$" constraint cannot be fixed with a slack. Subtract a **surplus variable** ($x + y - s_1 = 4$, $s_1 \ge 0$) to make the equation, and add an **artificial variable** ($x + y - s_1 + a_1 = 4$, $a_1 \ge 0$) so that a starting basic solution exists. Artificial variables are not part of the real problem, so they must become $0$.

- **Stage 1:** give each artificial variable an objective "penalty" and maximise $W = -(\text{sum of artificial variables})$. Reduce this row using the constraint rows (a quick way: $W$ row $=$ $W$ column minus the sum of the non-artificial terms in the constraint rows, with RHS $-$ sum of the constants). Run the simplex pivots until no entry in the $W$ row is negative. If $W < 0$ at that point, the artificial variables cannot all reach $0$ and the problem has **no feasible solution**. If $W = 0$, remove the artificial columns.
- **Stage 2:** write the real objective row. For minimising $C$, maximise $W = -C$: start with the row $W + C = 0$, then use the constraint rows to make the basic variables' entries $0$. Run the simplex until no entry is negative. The minimum is $C = -W$.

For "$\le$" constraints in a minimisation, the two-stage method still works; surplus/artificial variables are used whenever there is a "$\ge$" or "$=$".

## Key terms

| Term | Meaning |
|---|---|
| Simplex algorithm | An iterative algebraic method that moves from one feasible corner to a better one until optimal |
| Slack variable | A non-negative variable added to a $\le$ constraint to turn it into an equation; it measures unused resource |
| Surplus variable | A non-negative variable subtracted from a $\ge$ constraint to turn it into an equation; it measures excess |
| Artificial variable | A temporary variable added to give a starting basic solution; it must become $0$ |
| Tableau | The table of coefficients of the constraint equations and the objective |
| Basic variable | A variable with a single $1$ and otherwise $0$ in its column; it equals the RHS in its row |
| Non-basic variable | A variable set to $0$ in the current solution |
| Objective row | The row of the objective equation; negative entries show which variable can still improve $P$ |
| Pivot column | The column of the entering variable |
| Pivot row | The row of the leaving variable, chosen by the smallest non-negative ratio |
| Pivot element | The entry where the pivot row and pivot column meet; it is made $1$ |

## Worked examples

### Example 1: two variables (8 marks)

Maximise $P = 3x + 2y$ subject to $x + y \le 4$, $x \le 2$, $x, y \ge 0$, using the simplex algorithm.

Solution: Add slack variables: $x + y + s_1 = 4$ and $x + s_2 = 2$. Objective: $P - 3x - 2y = 0$ (M1). Initial tableau:

| Basic | $x$ | $y$ | $s_1$ | $s_2$ | $P$ | RHS |
|---|---|---|---|---|---|---|
| $s_1$ | 1 | 1 | 1 | 0 | 0 | 4 |
| $s_2$ | 1 | 0 | 0 | 1 | 0 | 2 |
| $P$ | $-3$ | $-2$ | 0 | 0 | 1 | 0 |

Entering variable $x$ (most negative, $-3$). Ratios: $4/1 = 4$ and $2/1 = 2$; smallest is $2$, so $s_2$ leaves. Pivot element $1$ (M1). New rows: pivot row unchanged, then $R_{s_1} = R_{s_1} - R_x$ and $R_P = R_P + 3R_x$ (M1):

| Basic | $x$ | $y$ | $s_1$ | $s_2$ | $P$ | RHS |
|---|---|---|---|---|---|---|
| $s_1$ | 0 | 1 | 1 | $-1$ | 0 | 2 |
| $x$ | 1 | 0 | 0 | 1 | 0 | 2 |
| $P$ | 0 | $-2$ | 0 | 3 | 1 | 6 |

Enter $y$ ($-2$). Ratios: $s_1$ gives $2/1 = 2$; the $x$ row has $0$ in the $y$ column, so ignore it. $s_1$ leaves, pivot $1$. New rows: $R_x$ unchanged, $R_P = R_P + 2R_y$ (M1):

| Basic | $x$ | $y$ | $s_1$ | $s_2$ | $P$ | RHS |
|---|---|---|---|---|---|---|
| $y$ | 0 | 1 | 1 | $-1$ | 0 | 2 |
| $x$ | 1 | 0 | 0 | 1 | 0 | 2 |
| $P$ | 0 | 0 | 2 | 1 | 1 | 10 |

No entry in the objective row is negative, so the tableau is optimal (A1). Basic variables: $x = 2$, $y = 2$; non-basic $s_1 = s_2 = 0$ (A1). The maximum is $P = 10$ at $(2, 2)$ (A1), and both resources are fully used (A1). (8 marks)

### Example 2: three variables (9 marks)

Maximise $P = 3x + 2y + 4z$ subject to $x + y + 2z \le 8$, $2x + y + z \le 10$, $x, y, z \ge 0$.

Solution: $x + y + 2z + s_1 = 8$, $2x + y + z + s_2 = 10$, $P - 3x - 2y - 4z = 0$ (M1). Initial tableau:

| Basic | $x$ | $y$ | $z$ | $s_1$ | $s_2$ | $P$ | RHS |
|---|---|---|---|---|---|---|---|
| $s_1$ | 1 | 1 | 2 | 1 | 0 | 0 | 8 |
| $s_2$ | 2 | 1 | 1 | 0 | 1 | 0 | 10 |
| $P$ | $-3$ | $-2$ | $-4$ | 0 | 0 | 1 | 0 |

Enter $z$ ($-4$). Ratios: $8/2 = 4$ and $10/1 = 10$; $s_1$ leaves, pivot $2$ (M1). Pivot row $\div 2$; $R_{s_2} = R_{s_2} - R_z$; $R_P = R_P + 4R_z$ (M1):

| Basic | $x$ | $y$ | $z$ | $s_1$ | $s_2$ | $P$ | RHS |
|---|---|---|---|---|---|---|---|
| $z$ | $1/2$ | $1/2$ | 1 | $1/2$ | 0 | 0 | 4 |
| $s_2$ | $3/2$ | $1/2$ | 0 | $-1/2$ | 1 | 0 | 6 |
| $P$ | $-1$ | 0 | 0 | 2 | 0 | 1 | 16 |

Enter $x$ ($-1$). Ratios: $4 \div \tfrac12 = 8$ and $6 \div \tfrac32 = 4$; $s_2$ leaves, pivot $\tfrac32$ (M1). Pivot row $\times \tfrac23$; $R_z = R_z - \tfrac12 R_x$; $R_P = R_P + R_x$ (M1):

| Basic | $x$ | $y$ | $z$ | $s_1$ | $s_2$ | $P$ | RHS |
|---|---|---|---|---|---|---|---|
| $z$ | 0 | $1/3$ | 1 | $2/3$ | $-1/3$ | 0 | 2 |
| $x$ | 1 | $1/3$ | 0 | $-1/3$ | $2/3$ | 0 | 4 |
| $P$ | 0 | $1/3$ | 0 | $5/3$ | $2/3$ | 1 | 20 |

No negative entries in the objective row, so the maximum is $P = 20$ at $x = 4$, $y = 0$, $z = 2$ (A1, A1). Check: $4 + 0 + 2(2) = 8$ and $2(4) + 0 + 2 = 10$ (A1), and $P = 3(4) + 4(2) = 20$ (A1). (9 marks)

### Example 3: two-stage simplex for a minimisation (9 marks)

Minimise $C = 3x + 2y$ subject to $x + y \ge 4$, $x + 3y \ge 6$, $x, y \ge 0$, using the two-stage simplex method.

Solution: Subtract surplus variables and add artificial variables: $x + y - s_1 + a_1 = 4$, $x + 3y - s_2 + a_2 = 6$ (M1). **Stage 1:** maximise $W = -a_1 - a_2$. Eliminating $a_1$ and $a_2$ gives the $W$ row $W - 2x - 4y + s_1 + s_2 = -10$ (M1):

| Basic | $x$ | $y$ | $s_1$ | $s_2$ | $a_1$ | $a_2$ | $W$ | RHS |
|---|---|---|---|---|---|---|---|---|
| $a_1$ | 1 | 1 | $-1$ | 0 | 1 | 0 | 0 | 4 |
| $a_2$ | 1 | 3 | 0 | $-1$ | 0 | 1 | 0 | 6 |
| $W$ | $-2$ | $-4$ | 1 | 1 | 0 | 0 | 1 | $-10$ |

Enter $y$ ($-4$). Ratios: $4/1 = 4$ and $6/3 = 2$; $a_2$ leaves, pivot $3$. After the pivot (M1):

| Basic | $x$ | $y$ | $s_1$ | $s_2$ | $a_1$ | $a_2$ | $W$ | RHS |
|---|---|---|---|---|---|---|---|---|
| $a_1$ | $2/3$ | 0 | $-1$ | $1/3$ | 1 | $-1/3$ | 0 | 2 |
| $y$ | $1/3$ | 1 | 0 | $-1/3$ | 0 | $1/3$ | 0 | 2 |
| $W$ | $-2/3$ | 0 | 1 | $-1/3$ | 0 | $4/3$ | 1 | $-2$ |

Enter $x$ ($-2/3$). Ratios: $2 \div \tfrac23 = 3$ and $2 \div \tfrac13 = 6$; $a_1$ leaves, pivot $\tfrac23$ (M1). After the pivot:

| Basic | $x$ | $y$ | $s_1$ | $s_2$ | $a_1$ | $a_2$ | $W$ | RHS |
|---|---|---|---|---|---|---|---|---|
| $x$ | 1 | 0 | $-3/2$ | $1/2$ | $3/2$ | $-1/2$ | 0 | 3 |
| $y$ | 0 | 1 | $1/2$ | $-1/2$ | $-1/2$ | $1/2$ | 0 | 1 |
| $W$ | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 |

No negative entries in the $W$ row and $W = 0$, so both artificial variables are $0$: the problem is feasible. Delete the artificial columns. **Stage 2:** maximise $W = -C$, so the row is $W + 3x + 2y = 0$; using the rows to remove $x$ and $y$ gives $W + \tfrac72 s_1 - \tfrac12 s_2 = -11$ (M1):

| Basic | $x$ | $y$ | $s_1$ | $s_2$ | $W$ | RHS |
|---|---|---|---|---|---|---|
| $x$ | 1 | 0 | $-3/2$ | $1/2$ | 0 | 3 |
| $y$ | 0 | 1 | $1/2$ | $-1/2$ | 0 | 1 |
| $W$ | 0 | 0 | $7/2$ | $-1/2$ | 1 | $-11$ |

Enter $s_2$ ($-1/2$). Ratios: $3 \div \tfrac12 = 6$; the $y$ row entry is negative, so ignore it. $x$ leaves, pivot $\tfrac12$ (M1). After the pivot:

| Basic | $x$ | $y$ | $s_1$ | $s_2$ | $W$ | RHS |
|---|---|---|---|---|---|---|
| $s_2$ | 2 | 0 | $-3$ | 1 | 0 | 6 |
| $y$ | 1 | 1 | $-1$ | 0 | 0 | 4 |
| $W$ | 1 | 0 | 2 | 0 | 1 | $-8$ |

No entry in the objective row is negative, so this is optimal. $x = 0$, $y = 4$, $s_2 = 6$, $W = -8$, so the minimum cost is $C = 8$ at $(0, 4)$ (A1, A1). Check: $0 + 4 = 4 \ge 4$ and $0 + 12 = 12 \ge 6$ (A1). (9 marks)

## Exam technique and mark-scheme wording

- **Show every tableau.** AQA method marks are for correct entering variable, correct leaving variable (ratio test shown) and correct new rows. A wrong tableau with correct method still earns most of the marks.
- State the rule you use: "enter $x$ (most negative entry $-3$)", "leave $s_2$ (smallest ratio $2$)", "pivot on $1$". This wording earns the method marks and makes the ratio test easy to see.
- Write the ratio test as a short list, e.g. $4/1 = 4$, $2/1 = 2$. Do not divide by a negative or zero entry. If you do, you lose the accuracy marks.
- If a pivot gives fractions, keep them as fractions (not decimals) so the arithmetic stays exact.
- "Interpret" means say what the numbers mean: "$s_2 = 6$ means 6 units of the second requirement are exceeded".
- For the two-stage method: name Stage 1 and Stage 2, state $W = 0$ (feasible) or $W < 0$ (no feasible solution), delete artificial columns before Stage 2, and state "minimum cost $C = 8$, so $W = -8$".

## Common examiner mistakes

1. Choosing the most positive entry in the objective row as the entering variable. Correct: for the convention $P - ax - by = 0$, choose the **most negative** entry (for a maximisation).
2. Using a negative or zero entry in the ratio test. Correct: use only positive entries of the pivot column; if none are positive, the problem is unbounded.
3. Pivoting on a negative entry. Correct: the pivot element must be positive; it comes from the row with the smallest non-negative ratio.
4. Forgetting to update the objective row. Correct: every row, including the objective row, must be cleared in the pivot column at every iteration.
5. Stopping too early: stopping when the objective row has a negative entry, or continuing when it has none. Correct: stop exactly when all entries in the objective row are $\ge 0$.
6. Reading the value of $P$ from the wrong place. Correct: $P$ is the RHS of the objective row in the final tableau (when the $P$ column has a single $1$).
7. In the two-stage method, leaving artificial variables in the tableau for Stage 2, or forgetting to set $W = 0$ before Stage 2. Correct: check $W = 0$, delete the artificial columns, then write the real objective.
8. Adding a slack variable to a "$\ge$" constraint. Correct: subtract a surplus variable and add an artificial variable.

## Self-check quiz

1. Write $3x + 2y \le 18$ in standard form with a slack variable $s_1 \ge 0$.
2. In the tableau for maximising $P$, the objective row is $[\,0,\ -2,\ -5,\ 3,\ 0,\ 1\ \mid\ 12\,]$ with columns $x, y, z, s_1, s_2, P$. Which variable enters?
3. In a tableau, the pivot column is $x$ with entries $2$, $4$ and $-1$ in the basic rows, and RHS values $8$, $12$ and $20$. Which row leaves, and what is the pivot element?
4. What do you do when a basic row has a negative entry in the pivot column?
5. When is a tableau optimal for a maximisation problem (with the convention $P - ax - by = 0$)?
6. In the final tableau, basic variables are $x = 6$ and $s_2 = 4$, with objective RHS $30$. State the value of $P$, $y$, and $s_1$.
7. Why must a "$\ge$" constraint have an artificial variable in the two-stage method?
8. In Stage 1 the best value is $W = -3$. What does this tell you?

```youtube
id: nIIJ1y_Vxzc
title: OCR MEI MwA J: Simplex Algorithm: 01 Introduction
channel: TLMaths
```

```youtube
id: gSHgzykntk0
title: OCR MEI MwA J: Simplex Algorithm: 04 Simplex Tableau Example
channel: TLMaths
```

## Self-check answers

1. $3x + 2y + s_1 = 18$, $s_1 \ge 0$. (1 mark)
2. $z$, because its entry $-5$ is the most negative in the objective row. (1 mark)
3. Row 2 leaves, because $12/4 = 3$ is the smallest ratio ($8/2 = 4$; the row with $-1$ is ignored). Pivot element $4$. (2 marks)
4. Ignore that row in the ratio test: the ratio would be negative, which would make a variable negative. (1 mark)
5. When there are no negative entries in the objective row. (1 mark)
6. $P = 30$; the non-basic variable $y = 0$; the non-basic variable $s_1 = 0$. (2 marks)
7. The surplus form $x + y - s_1 = 4$ has no variable with a single $1$ in its column to serve as a starting basic variable, so an artificial variable $a_1$ is added; it must end at $0$. (2 marks)
8. The artificial variables cannot all be reduced to $0$, so the problem has no feasible solution. (1 mark)
