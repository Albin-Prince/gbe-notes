**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DF6.

## What you need to know

### Why linear programming?

A **zero-sum game** with a pay-off matrix $A$ is solved by pure strategies if maximin $=$ minimax (DF3). If there is no saddle point, the players mix (DF5). For a $2\times2$ game there is a formula; for $2\times n$ and $m\times 2$ games there is a graph. For a $3\times3$ or larger game with no saddle point, we need a general method. That method is **linear programming**: R's problem "choose the mix that maximises the worst expected pay-off" is a linear programme, and so is C's. The two programmes are **duals** of each other, and they give the same value.

**Analogy:** R wants to choose shares of a budget (the probabilities) so that every one of C's "tests" (columns) scores at least a target. C wants to choose shares so that every one of R's "tests" (rows) scores at most a target. Both are best-possible budgeting problems, which is exactly what linear programming solves.

### The row player's programme

R chooses probabilities $p_1,\dots,p_m$ and a target $v$ to

$$\text{maximise } v \quad \text{subject to} \quad \sum_{i=1}^{m} p_i a_{ij} \ge v \ \text{for every column } j, \qquad \sum_{i=1}^{m} p_i = 1, \qquad p_i \ge 0.$$

The inequalities say: whatever column C picks, R's expected pay-off is at least $v$. Maximising $v$ gives the value of the game.

### Making the programme standard: the shift and the substitution

The simplex algorithm needs positive right-hand sides and a value that can be divided by. So:

1. **Shift:** if any entry is zero or negative, add a constant $c$ to every entry so that all entries are positive. This adds $c$ to the value and does not change the strategies. Now $v>0$.
2. **Substitute:** let

$$x_i=\frac{p_i}{v} \quad (x_i\ge 0).$$

Then each constraint $\sum_i p_i a_{ij} \ge v$ becomes, after dividing by $v>0$,

$$\sum_{i=1}^{m} a_{ij} x_i \ge 1 \quad \text{for every column } j.$$

And $\sum_i p_i = 1$ becomes $\sum_i x_i = \frac{1}{v}$. So maximising $v$ is the same as **minimising** $S=\sum_i x_i$.

### The row player's standard linear programme

$$\text{minimise } S=x_1+x_2+\dots+x_m \quad \text{subject to} \quad \sum_{i=1}^{m} a_{ij} x_i \ge 1 \ \text{for each column } j, \quad x_i \ge 0.$$

Solve it (by the simplex algorithm, using surplus and artificial variables as in DD3, or from a given final tableau). Then recover

$$v=\frac{1}{S}, \qquad p_i = v\,x_i = \frac{x_i}{S}.$$

### The column player's programme (the dual)

C chooses probabilities $q_1,\dots,q_n$ and a target $w$ to

$$\text{minimise } w \quad \text{subject to} \quad \sum_{j=1}^{n} a_{ij} q_j \le w \ \text{for every row } i, \qquad \sum_{j=1}^{n} q_j = 1, \qquad q_j \ge 0.$$

With $y_j=\frac{q_j}{w}$ (and the same shift), this becomes the **dual programme**

$$\text{maximise } T=y_1+y_2+\dots+y_n \quad \text{subject to} \quad \sum_{j=1}^{n} a_{ij} y_j \le 1 \ \text{for each row } i, \quad y_j \ge 0.$$

Then

$$w=\frac{1}{T}, \qquad q_j = w\,y_j = \frac{y_j}{T}.$$

### The duality facts you use

1. At the optimum, $S=T$: the minimum of the row programme equals the maximum of the dual. So $v=\frac{1}{S}=\frac{1}{T}$: both programmes give the same value.
2. The optimal $x$ gives R's strategy $p=v x$; the optimal $y$ gives C's strategy $q=v y$.
3. If the game was shifted by $c$, subtract $c$ from the value found: value of original game $= v - c$.
4. **Complementary slackness:** if column $j$ is used by C ($q_j>0$), then the $j$th constraint of the row programme is tight (equality); if R gives row $i$ positive probability, then the $i$th constraint of the dual is tight. Use this as a check.

### Method

1. Remove dominated strategies (DF4) and check for a saddle point (DF3).
2. If every entry is not positive, add a constant $c$ to every entry; note that the value must be reduced by $c$ at the end.
3. Write the row player's programme in $x_1,\dots,x_m$ with constraints "$\ge 1$" for each column and objective "minimise $S=\sum x_i$".
4. Solve it. From the solution, $v=\frac{1}{S}$ and $p_i=\frac{x_i}{S}$.
5. Write the dual for the column player in $y_1,\dots,y_n$ with constraints "$\le 1$" for each row and objective "maximise $T=\sum y_j$"; or read $y$ from the dual part of the final tableau.
6. Compute $q_j=\frac{y_j}{T}$, using $T=S$.
7. Check: every expected pay-off against a column with $p$ is $\ge v$, every expected pay-off against a row with $q$ is $\le v$, and equality holds on the strategies used with positive probability.
8. Subtract $c$ from $v$ if a shift was used, and state the strategies and the value in context.

### Reading a final tableau

If you are given a final simplex tableau for the row programme, the optimal $x_i$ values are in the value column for the $x_i$ variables, and the optimal $y_j$ values appear in the objective row under the slack or surplus variables for the column constraints. Then use $v=1/S$, $p=v x$ and $q=v y$ as above.

## Key terms

| Term | Meaning |
| --- | --- |
| Row player's programme | Minimise $S=\sum x_i$ subject to $\sum_i a_{ij} x_i\ge 1$ for every column. |
| Column player's programme | Maximise $T=\sum y_j$ subject to $\sum_j a_{ij} y_j\le 1$ for every row. |
| Dual programme | The column player's programme, paired with the row player's. |
| Shift constant $c$ | A number added to every entry so all entries are positive; value becomes $v+c$. |
| $x_i=p_i/v$ | Scaled row probability; then $S=\sum x_i=1/v$. |
| $y_j=q_j/w$ | Scaled column probability; then $T=\sum y_j=1/w$. |
| Strong duality | At the optimum $S=T=1/v$, so both programmes give the same value. |
| Complementary slackness | A strategy used with positive probability makes the opponent's matching constraint tight. |
| Slack variable | A variable added to turn a $\le$ constraint into an equation. |
| Surplus variable | A variable subtracted to turn a $\ge$ constraint into an equation. |
| Value of the game | The optimal expected pay-off to R, $v=1/S$ (minus any shift). |
| Active strategy | A row or column with positive probability in the optimal mix. |
| Zero-sum game | A game where R's gain equals C's loss. |

## Worked examples

### Example 1: a two-by-two game by linear programming (5 marks)

Use linear programming to solve $A=\begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$.

**Solution:** There is no saddle point (maximin $2$, minimax $3$). All entries are positive, so no shift is needed. Put $x_i=\frac{p_i}{v}$ and solve

$$\text{minimise } S=x_1+x_2 \quad \text{subject to} \quad 4x_1+2x_2\ge 1, \quad x_1+3x_2\ge 1, \quad x_1,x_2\ge 0.$$

At the optimum both constraints are tight: $4x_1+2x_2=1$ and $x_1+3x_2=1$ (M1). From the second, $x_1=1-3x_2$; substituting gives $4-12x_2+2x_2=1$, so $10x_2=3$, $x_2=\frac{3}{10}$, and $x_1=\frac{1}{10}$ (M1)(A1).

Then $S=\frac{1}{10}+\frac{3}{10}=\frac{2}{5}$, so $v=\frac{1}{S}=\frac{5}{2}$, and $p_1=\frac{x_1}{S}=\frac{1}{4}$, $p_2=\frac{3}{4}$ (A1).

The dual is: maximise $T=y_1+y_2$ subject to $4y_1+y_2\le 1$ and $2y_1+3y_2\le 1$. Both constraints are tight: $4y_1+y_2=1$ and $2y_1+3y_2=1$, giving $y_1=y_2=\frac{1}{5}$, $T=\frac{2}{5}$, $q_1=q_2=\frac{1}{2}$ (A1). The value is $\frac{5}{2}$, which agrees with the $2\times2$ formula.

### Example 2: shifting a game with negative entries (5 marks)

Solve the game $A=\begin{pmatrix} 0 & -1 & 1 \\ 1 & 0 & -1 \\ -1 & 1 & 0 \end{pmatrix}$ using linear programming.

**Solution:** Row minima are $-1,-1,-1$, so maximin $=-1$; column maxima are $1,1,1$, so minimax $=1$. No saddle point (M1). Add $1$ to every entry:

$$B=A+1=\begin{pmatrix} 1 & 0 & 2 \\ 2 & 1 & 0 \\ 0 & 2 & 1 \end{pmatrix}.$$

All entries of $B$ are non-negative and its value is $v_B=v_A+1>0$ (M1). The row programme is: minimise $S=x_1+x_2+x_3$ subject to $x_1+2x_2\ge 1$, $x_2+2x_3\ge 1$ and $2x_1+x_3\ge 1$. By symmetry, try $x_1=x_2=x_3=x$: then $3x\ge 1$, so the smallest $x$ is $\frac13$ (A1). Then $S=1$, so $v_B=1$ and $p_1=p_2=p_3=\frac13$ (A1).

For C, the same matrix and the same programme give $y_1=y_2=y_3=\frac13$ and $q_1=q_2=q_3=\frac13$. Hence the value of the original game is $v_A=v_B-1=0$: it is fair (A1).

Check: R's mix gives $\frac13(0)+\frac13(1)+\frac13(-1)=0$ against every column; C's mix gives $0$ against every row.

### Example 3: a three-by-three game (6 marks)

Use linear programming to solve $A=\begin{pmatrix} 1 & 2 & 0 \\ 2 & 0 & 3 \\ 0 & 3 & 1 \end{pmatrix}$.

**Solution:** Row minima are all $0$, so maximin $=0$; column maxima are $2,3,3$, so minimax $=2$. No saddle point, and the value is positive (M1). Solve

$$\text{minimise } S=x_1+x_2+x_3 \quad \text{subject to} \quad x_1+2x_2\ge 1, \quad 2x_1+3x_3\ge 1, \quad 3x_2+x_3\ge 1.$$

Solving by the simplex algorithm gives $x_1=\frac{5}{13}$, $x_2=\frac{4}{13}$, $x_3=\frac{1}{13}$ (M1)(A1). Check the constraints: $x_1+2x_2=\frac{13}{13}=1$; $2x_1+3x_3=\frac{10+3}{13}=1$; $3x_2+x_3=\frac{12+1}{13}=1$ (A1).

So $S=\frac{10}{13}$, $v=\frac{1}{S}=\frac{13}{10}$, and $p_1=\frac{5}{10}=\frac12$, $p_2=\frac{4}{10}=\frac25$, $p_3=\frac{1}{10}$ (A1).

For C, solve the dual: maximise $T=y_1+y_2+y_3$ subject to $y_1+2y_2\le 1$, $2y_1+3y_3\le 1$, $3y_2+y_3\le 1$. The optimum is $y_1=\frac{5}{13}$, $y_2=\frac{4}{13}$, $y_3=\frac{1}{13}$, with $T=\frac{10}{13}$, so $q_1=\frac12$, $q_2=\frac25$, $q_3=\frac{1}{10}$ (A1).

Check: against each column, R's mix gives $\frac12(1)+\frac25(2)+\frac{1}{10}(0)=\frac{13}{10}$; $\frac12(2)+\frac25(0)+\frac{1}{10}(3)=\frac{13}{10}$; $\frac12(0)+\frac25(3)+\frac{1}{10}(1)=\frac{13}{10}$. The value $1.3$ lies between $0$ and $2$.

### Example 4: a game where the two players' optimal mixes differ (6 marks)

Solve the game $A=\begin{pmatrix} 0 & 2 & 1 \\ 1 & 0 & 3 \\ 2 & 1 & 0 \end{pmatrix}$ by linear programming and its dual.

**Solution:** Row minima are all $0$, so maximin $=0$; column maxima are $2,2,3$, so minimax $=2$. No saddle point (M1). The row programme is: minimise $S=x_1+x_2+x_3$ subject to

$$x_2+2x_3\ge 1, \quad 2x_1+x_3\ge 1, \quad x_1+3x_2\ge 1, \quad x_i\ge 0.$$

The simplex algorithm gives $x_1=\frac{4}{13}$, $x_2=\frac{3}{13}$, $x_3=\frac{5}{13}$ (M1)(A1). Check: $x_2+2x_3=\frac{3+10}{13}=1$; $2x_1+x_3=\frac{8+5}{13}=1$; $x_1+3x_2=\frac{4+9}{13}=1$ (A1).

Then $S=\frac{12}{13}$, so $v=\frac{1}{S}=\frac{13}{12}$, and the row probabilities are $p_1=\frac{4}{12}=\frac13$, $p_2=\frac{3}{12}=\frac14$, $p_3=\frac{5}{12}$ (A1).

The dual is: maximise $T=y_1+y_2+y_3$ subject to $2y_2+y_3\le 1$, $y_1+3y_3\le 1$, $2y_1+y_2\le 1$ (one constraint for each row of $A$). Its optimum is $y_1=\frac{4}{13}$, $y_2=\frac{5}{13}$, $y_3=\frac{3}{13}$, with $T=\frac{12}{13}$ (A1). So the column probabilities are $q_1=\frac{4}{12}=\frac13$, $q_2=\frac{5}{12}$, $q_3=\frac{3}{12}=\frac14$, and the value is $\frac{13}{12}$.

Check: against R's mix, column pay-offs are $0(\frac13)+1(\frac14)+2(\frac{5}{12})=\frac{13}{12}$; $2(\frac13)+0+\frac{5}{12}=\frac{13}{12}$; $\frac13+3(\frac14)+0=\frac{13}{12}$. Against C's mix, row pay-offs are $2(\frac{5}{12})+\frac14=\frac{13}{12}$; $\frac13+3(\frac14)=\frac{13}{12}$; $2(\frac13)+\frac{5}{12}=\frac{13}{12}$. Note that R and C use different mixes here: $p\ne q$ in general for games larger than $2\times2$.

## Exam technique and mark-scheme wording

- State the shift if you use one, and remember to subtract it from the value at the end. A common mark is for "value of original game $=v-c$".
- Write the linear programme clearly: objective, constraints labelled by column (or row), and non-negativity. Label constraints "$\ge 1$" for R and "$\le 1$" for C.
- Show how the variables were defined: "$x_i=p_i/v$". Then the recovery formulas $v=1/S$, $p_i=x_i/S$ earn accuracy marks.
- If you are told to "use the simplex algorithm", set out the tableau; if a final tableau is given, read $x$ and $y$ from it and say which column gives which.
- Verify with at least one expected-pay-off calculation, and quote the maximin and minimax to confirm the value lies between them.
- Interpret the value in context and give the strategies as probabilities that sum to 1.
- If a game has a dominated strategy, delete it first and solve the smaller game; a full-size LP earns no marks if the reduced game is what is needed.

## Common examiner mistakes

1. Forgetting the shift when an entry is zero or negative, or forgetting to subtract $c$ from the final value.
2. Writing the constraints the wrong way round. R's programme has "$\ge 1$" for each **column**; C's dual has "$\le 1$" for each **row**.
3. Using $p_i$ where $x_i$ belongs. The LP variables are $x_i=p_i/v$; the probabilities need dividing by $S$.
4. Swapping the objectives. R's programme **minimises** $\sum x_i$; the dual **maximises** $\sum y_j$. Both give $v=1/S=1/T$.
5. Assuming $p=q$ for a $3\times3$ game. In general the row and column optimal mixes are different; they agree only when the matrix is symmetric or the value happens to force it.
6. Dividing the wrong way: $v=S$ or $v=T$. The value is the reciprocal: a larger $S$ means a smaller value.
7. Not checking the answer. Substitute $p$ and $q$ back into the matrix: column expected pay-offs must be at least $v$, row expected pay-offs at most $v$.
8. Forgetting to remove dominated strategies or to check for a saddle point first, which wastes time and can hide a simple answer.

## Self-check quiz

1. Why do we convert a zero-sum game into a linear programme?
2. State the row player's programme in $p$ and $v$ before any substitution.
3. What substitution makes the row player's programme standard, and what is $S$ in terms of $v$?
4. A row programme gives $x_1=\frac14$, $x_2=\frac12$, $x_3=\frac12$. Find $S$, $v$ and the probabilities $p_i$.
5. For the game $\begin{pmatrix} 0 & -1 & 1 \\ 1 & 0 & -1 \\ -1 & 1 & 0 \end{pmatrix}$, what shift do you apply and what is the value of the shifted game?
6. State the column player's dual programme in $y$: objective and constraints.
7. A dual solution is $y=\left(\frac29,\frac13,\frac13\right)$. Find $T$, the value $v$ and the column probabilities $q_j$.
8. In a shifted $2\times3$ game the row programme gives minimal $S=\frac35$ with $x=\left(\frac15,\frac25\right)$. Find the value of the shifted game and R's strategy.

## Self-check answers

1. Because a $3\times3$ or larger game with no saddle point cannot be solved by the $2\times2$ formula or the graph method; linear programming solves any size systematically. (1 mark)
2. Maximise $v$ subject to $\sum_i p_i a_{ij}\ge v$ for every column $j$, $\sum_i p_i=1$ and $p_i\ge 0$. (1 mark)
3. $x_i=p_i/v$; then the constraints become $\sum_i a_{ij} x_i\ge 1$ and $S=\sum x_i=\frac1v$. (1 mark)
4. $S=\frac14+\frac12+\frac12=\frac54$, so $v=\frac{4}{5}$. Then $p_1=\frac{1/4}{5/4}=\frac15$, $p_2=\frac{1/2}{5/4}=\frac25$, $p_3=\frac25$. (M1 A1 A1)
5. Add $1$ to every entry, giving $B=\begin{pmatrix} 1 & 0 & 2 \\ 2 & 1 & 0 \\ 0 & 2 & 1 \end{pmatrix}$, with value $v_B=1$; the original value is $v_B-1=0$. (M1 A1)
6. Maximise $T=\sum_j y_j$ subject to $\sum_j a_{ij} y_j\le 1$ for every row $i$, $y_j\ge 0$. (1 mark)
7. $T=\frac29+\frac13+\frac13=\frac89$, so $v=\frac{9}{8}$. Then $q_1=\frac{2/9}{8/9}=\frac14$, $q_2=\frac{1/3}{8/9}=\frac38$, $q_3=\frac38$. (M1 A1 A1)
8. $v=\frac{1}{S}=\frac53$ for the shifted game, and $p_1=\frac{1/5}{3/5}=\frac13$, $p_2=\frac{2/5}{3/5}=\frac23$. (M1 A1 A1)
