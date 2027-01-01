**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DF4.

## What you need to know

### The idea of a dominated strategy

A **zero-sum game** is shown by a pay-off matrix: the row player R picks a row, the column player C picks a column, and the entry where they meet is R's gain. R wants a large entry; C wants a small one.

Sometimes one choice is never better than another choice. If R has a row that gives at most the same pay-off as another row against every column, R never needs to play it. If C has a column that gives at least the same pay-off as another column against every row, C never needs to play it. The worse choice is called **dominated**, and we can cross it out. The matrix gets smaller and easier to solve, and the value of the game does not change.

**Analogy:** Two bus routes go to town. Route B always takes longer than route A, whatever the traffic. A sensible traveller never chooses route B, and deleting route B from the timetable does not change the fastest journey. A dominated strategy is route B.

### Row dominance (for the row player, who maximises)

Row $i$ is **dominated by row $k$** if

$$a_{ij} \le a_{kj} \quad \text{for every column } j.$$

That means row $k$ gives R at least as much as row $i$ whatever C does. So R can delete row $i$.

- If $a_{ij} < a_{kj}$ for every column $j$, the dominance is **strict**.
- If $a_{ij} \le a_{kj}$ for every column and they are equal in some column, the dominance is **weak**. The row can still be deleted for finding the value.

### Column dominance (for the column player, who minimises)

Column $j$ is **dominated by column $l$** if

$$a_{ij} \ge a_{il} \quad \text{for every row } i.$$

That means column $l$ gives R at most as much as column $j$ whatever R does, so C prefers column $l$ and can delete column $j$. Remember: C is the **minimiser**, so a column with **larger** entries is the one that gets deleted.

### Strict and weak dominance: what is kept

- Deleting a dominated strategy never changes the **value** of the game. The reduced game has the same value as the original game.
- Any optimal strategy in the reduced game is also optimal in the original game: just give probability $0$ to every deleted strategy.
- With **weak** dominance (a tie in some column), some optimal strategies of the original game may use the dominated row, but at least one optimal strategy never uses it. For the value, deleting it is safe.
- If two rows are identical, each is weakly dominated by the other. Delete either one; the value does not change, and a mix of the two rows gives nothing new.

### Iterated elimination

After you delete a row or column, a new dominance may appear that was hidden before, because you now compare only the remaining entries. Repeat until no row or column is dominated. The order of deletions does not change the final value.

### Dominance by a mixture (brief)

Sometimes a row is not beaten by a single row, but is beaten by a **mixture** of other rows: if probabilities on other rows give an expected pay-off at least $a_{ij}$ in every column, then row $i$ is never needed either. At AQA level the pure-row and pure-column tests are what is expected; the mixture test only confirms a deletion.

### Worked example of the method

1. Check the rows first, or the columns first; either order works.
2. For rows: find a row that is $\le$ another row in every column. Delete the smaller row.
3. For columns: find a column that is $\ge$ another column in every entry. Delete the larger column.
4. Repeat on the smaller matrix until no deletion is possible.
5. Solve the reduced game (saddle point, $2\times2$ formula, graph or linear programming as in DF2, DF5 and DF6).
6. Write the final strategies with the original row and column labels, putting probability $0$ on every deleted strategy.

### Checks

- Compare entries in the **same position** only: row against row across all columns, column against column across all rows.
- A single smaller entry does not make a row dominated; the row must be $\le$ in **every** column.
- After deleting a row, compare columns using only the remaining rows. After deleting a column, compare rows using only the remaining columns.
- The value of the reduced game must lie between the original maximin and minimax.

## Key terms

| Term | Meaning |
| --- | --- |
| Dominated strategy | A row or column that is never better than another for its player. |
| Row dominance | Row $i$ is dominated by row $k$ if $a_{ij} \le a_{kj}$ for every column $j$. |
| Column dominance | Column $j$ is dominated by column $l$ if $a_{ij} \ge a_{il}$ for every row $i$. |
| Strict dominance | The dominating strategy is better in every column (or row). |
| Weak dominance | The dominating strategy is at least as good in every column (or row), with ties. |
| Dominating strategy | The row or column that beats the dominated one. |
| Iterated elimination | Repeating the deletion of dominated strategies until none remains. |
| Reduced game | The smaller matrix left after deleting dominated strategies. |
| Zero-sum game | A game where R's gain equals C's loss, shown by a pay-off matrix. |
| Value of the game | R's expected gain per play under optimal play; unchanged by deletion. |
| Maximin | The largest row minimum; R's play-safe value. |
| Minimax | The smallest column maximum; C's play-safe value. |

## Worked examples

### Example 1: reducing a four-by-four game (7 marks)

Use dominance to reduce the pay-off matrix

$$A = \begin{pmatrix} 4 & 1 & 5 & 1 \\ 2 & 3 & 4 & 4 \\ 1 & 0 & 2 & 0 \\ 2 & 2 & 3 & 2 \end{pmatrix},$$

then solve the reduced game. Give the optimal strategies in terms of the original rows and columns.

**Solution:** Row 3 is $\le$ row 2 in every column ($1\le2$, $0\le3$, $2\le4$, $0\le4$), so row 3 is dominated by row 2 and is deleted (A1). Row 4 is $\le$ row 2 in every column ($2\le2$, $2\le3$, $3\le4$, $2\le4$), so row 4 is dominated by row 2 and is deleted (A1).

The remaining rows are row 1 and row 2. Column 3 is $\ge$ column 1 and $\ge$ column 2 in both rows, so column 3 is dominated and is deleted (A1). Column 4 ($1$ and $4$) is $\ge$ column 2 ($1$ and $3$) in both rows, so column 4 is dominated by column 2 and is deleted (A1).

The reduced game is

$$B = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$$

with rows 1, 2 and columns 1, 2 (M1). For a $2\times2$ game with no saddle point, let R choose row 1 with probability $p$. Equate the expected pay-offs against the two columns: $4p+2(1-p)=p+3(1-p)$, so $2+2p=3-2p$ and $p=\tfrac14$ (A1). For C, let $q$ be the probability of column 1 and equate R's pay-offs for the two rows: $4q+(1-q)=2q+3(1-q)$, so $1+3q=3-q$ and $q=\tfrac12$. The value is $4(\tfrac14)+2(\tfrac34)=\tfrac52$ (A1).

In the original game: R plays row 1 with probability $\tfrac14$, row 2 with probability $\tfrac34$, and never rows 3 or 4. C plays column 1 with probability $\tfrac12$, column 2 with probability $\tfrac12$, and never columns 3 or 4. The value is $2.5$.

### Example 2: repeated elimination revealing a stable game (5 marks)

Show that the game with pay-off matrix

$$A = \begin{pmatrix} 5 & 2 & 9 \\ 3 & 1 & 6 \\ 1 & 0 & 4 \end{pmatrix}$$

can be solved by eliminating dominated strategies, and find its value.

**Solution:** Row 3 is $\le$ row 2 in every column ($1\le3$, $0\le1$, $4\le6$), so row 3 is dominated by row 2 and is deleted (A1). Now column 3 ($9$ and $6$ in the remaining rows) is $\ge$ column 2 ($2$ and $1$), so column 3 is dominated by column 2 and is deleted (A1). Now, using columns 1 and 2 only, row 2 ($3,1$) is $\le$ row 1 ($5,2$), so row 2 is dominated by row 1 and is deleted (A1).

Only row 1 and column 2 remain, so the reduced game is the single entry $2$: R plays row 1 and C plays column 2, giving value $2$ (M1). Check in the original matrix: row 1 has minimum $2$, and column 2 has maximum $2$, so (row 1, column 2) is a saddle point and the value is $2$ (A1).

### Example 3: a worded game (6 marks)

Two rival firms R and C choose one of three plans. The entries show R's gain over a week, in hundreds of pounds.

$$A = \begin{pmatrix} 4 & 1 & 5 \\ 2 & 3 & 4 \\ 1 & 0 & 2 \end{pmatrix}.$$

Use dominance to simplify the game, then find both optimal strategies and the value.

**Solution:** Column 3 is $\ge$ column 1 in every row ($5\ge4$, $4\ge2$, $2\ge1$), so column 3 is dominated by column 1 and C never plays it (A1). Row 3 is $\le$ row 2 in every remaining column ($1\le2$, $0\le3$), so row 3 is dominated by row 2 (A1).

The reduced game is $\begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$ on rows 1, 2 and columns 1, 2 (M1). Let $p$ be the probability R plays row 1. Equate expected pay-offs: $4p+2(1-p)=p+3(1-p)$, so $p=\tfrac14$ (A1). Let $q$ be the probability C plays column 1. Equate R's expected pay-offs for the two rows: $4q+(1-q)=2q+3(1-q)$, so $1+3q=3-q$, giving $q=\tfrac12$, and the value is $4(\tfrac14)+2(\tfrac34)=\tfrac52$ (A1).

So R plays plan 1 with probability $\tfrac14$ and plan 2 with probability $\tfrac34$; C plays plan 1 with probability $\tfrac12$ and plan 2 with probability $\tfrac12$; neither ever plays plan 3. R's expected gain is £250 per week (A1).

### Example 4: weak dominance with a tie (4 marks)

Find all dominated strategies in

$$A = \begin{pmatrix} 6 & 5 \\ 6 & 2 \end{pmatrix}$$

and solve the game.

**Solution:** Compare the rows: $6\le6$ and $2\le5$, so row 2 is weakly dominated by row 1 (they tie in column 1) and R never needs row 2 (A1). Compare the columns in the original matrix: column 1 is $(6,6)$ and column 2 is $(5,2)$. Since $6\ge5$ and $6\ge2$, column 1 is dominated by column 2 and C never needs column 1 (A1).

Only the entry $5$ remains, at row 1 and column 2, so this is a saddle point with value $5$ (A1). Check in the original: row minima are $5$ and $2$ (maximin $5$), column maxima are $6$ and $5$ (minimax $5$), so the game is stable with value $5$ (A1).

## Exam technique and mark-scheme wording

- Name the player and the strategy: "row 3 is dominated by row 2", "column 1 is dominated by column 2". State the comparison: "row 3 is less than or equal to row 2 in every column".
- Do not just cross out a row; write the reason. The reasoning mark is for showing the comparison in every column (or every row).
- Remember the direction for C: C deletes the column with the **larger** entries, because C wants small numbers.
- After reducing, write down the reduced matrix before solving it. If the reduced game is $2\times2$ with no saddle point, use the mixed-strategy formula or equate expected pay-offs.
- Give the final strategies with the **original labels**: "R plays row 1 with probability $\tfrac14$ and row 2 with probability $\tfrac34$; rows 3 and 4 are never played."
- If the reduced game is stable, check it against the original: show the maximin and minimax agree.
- If a question asks "explain why R will never play row $i$", answer with the definition: another row gives at least as much against every column.
- Keep units and context in the final value sentence.

## Common examiner mistakes

1. Deleting the better row. R deletes the row with **smaller** entries; C deletes the column with **larger** entries.
2. Checking only one entry. A row is dominated only if it is $\le$ the other row in **every** column.
3. Comparing rows across a column that has already been deleted, or columns across a deleted row. Compare only the remaining entries.
4. Mixing up rows and columns: rows are compared using columns, and columns are compared using rows.
5. Saying the value changes after deleting a row or column. The value of the reduced game equals the value of the original game.
6. Forgetting that a dominated row may contain one entry that is larger than the other row's entry in a different column; that does not save it, only a higher entry in the **same** column does.
7. Not repeating the check. Eliminating one strategy can expose a new dominance; keep going until none is left.
8. Giving the final probabilities without saying which rows and columns are used in the original game, or without noting that deleted strategies have probability $0$.

## Self-check quiz

1. Define "row $i$ is dominated by row $k$".
2. For $A = \begin{pmatrix} 3 & 4 \\ 1 & 2 \end{pmatrix}$, which row is dominated and by which row?
3. For $A = \begin{pmatrix} 2 & 5 \\ 3 & 6 \end{pmatrix}$, which column is dominated and by which column?
4. What happens to the value of a game when a dominated strategy is deleted?
5. For $A = \begin{pmatrix} 7 & 1 & 4 \\ 3 & 2 & 6 \\ 2 & 0 & 3 \end{pmatrix}$, which row is dominated and by which rows?
6. Explain why the row player can ignore a dominated row.
7. Decide if row 2 is dominated in $A = \begin{pmatrix} 5 & 2 \\ 5 & 2 \end{pmatrix}$, and say what you can do.
8. Reduce $\begin{pmatrix} 4 & 1 & 5 \\ 2 & 3 & 4 \\ 1 & 0 & 2 \end{pmatrix}$ and state the value of the game.

## Self-check answers

1. Row $i$ is dominated by row $k$ if $a_{ij} \le a_{kj}$ for every column $j$: row $k$ gives R at least as much whatever C does. (1 mark)
2. $1\le3$ and $2\le4$, so row 2 is dominated by row 1. (1 mark)
3. $5\ge2$ and $6\ge3$, so column 2 is dominated by column 1: C wants small entries, so C keeps column 1 and deletes column 2. (1 mark)
4. Nothing: the reduced game has the same value as the original game. (1 mark)
5. Row 3 ($2,0,3$) is $\le$ row 1 ($7,1,4$) and $\le$ row 2 ($3,2,6$) in every column, so row 3 is dominated by both row 1 and row 2. (2 marks)
6. Against every column, the dominating row gives at least as much as the dominated row, so playing the dominated row can never improve R's pay-off. (1 mark)
7. The rows are identical, so each is weakly dominated by the other. Delete either row; the value is unchanged (a mix of the two rows adds nothing). (2 marks)
8. Column 3 is dominated by column 1; row 3 is dominated by row 2. This leaves $\begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$, with $p=\tfrac14$, $q=\tfrac12$ and value $\tfrac52$. (3 marks)
