# Lesson 2: Solving Linear Equations by Elimination

We can view the equation $Ax = b$ as a quest to find a **linear combination** of the columns of $A$ that produces the vector $b$. While that "column picture" is essential for understanding the geometry, we need a robust computational engine to actually find the values of $x$. That engine is **Gaussian Elimination**.

---

## 2.1 The Geometry of Two Equations

Before calculating, we must understand what we are solving. Consider the system:
$$x - 2y = 1$$
$$3x + 2y = 11$$

1.  **The Row Picture:** Each equation represents a line in $\mathbb{R}^2$. The solution $(x, y)$ is the point where the lines intersect.
2.  **The Column Picture:** We are looking for numbers $x$ and $y$ such that:
    $$x \begin{bmatrix} 1 \\ 3 \end{bmatrix} + y \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}$$

Elimination allows us to reach the solution by systematically transforming the equations into a simpler form.

---

## 2.2 The Algorithm of Elimination

The goal of elimination is to convert a system into an **Upper Triangular** system. For a square matrix $A$, this means producing zeros below the main diagonal.

### 2.2.1 The Augmented Matrix
To keep track of the operations, we append the vector $b$ to the matrix $A$, creating the **augmented matrix** $[A | b]$.

Example:
$$\left[ \begin{array}{cc|c} 1 & -2 & 1 \\ 3 & 2 & 11 \end{array} \right]$$

### 2.2.2 Pivots and Multipliers
1.  **The Pivot:** The first non-zero entry in the first row is the first pivot ($d_1$). In our example, the pivot is **1**.
2.  **The Multiplier:** To eliminate the $3x$ in the second row, we calculate a multiplier $l$.
    $$l_{21} = \frac{\text{entry to be eliminated}}{\text{pivot}} = \frac{3}{1} = 3$$
3.  **The Operation:** Subtract $l_{21}$ times Row 1 from Row 2.

### 2.2.3 Row Echelon Form (REF)
After the operation, the matrix becomes:
$$\text{Row 2} \to \text{Row 2} - 3(\text{Row 1})$$
$$\left[ \begin{array}{cc|c} 1 & -2 & 1 \\ 0 & 8 & 8 \end{array} \right]$$
Now the system is in **Upper Triangular form ($U$)**. The second pivot is **8**.

---

## 2.3 Back Substitution

Once the matrix is in its triangular form $U$, we no longer need complex row operations. We solve the equations from the **bottom up**.

From our transformed augmented matrix:
1.  The second row represents $8y = 8$. Solving for $y$, we get **$y = 1$**.
2.  The first row represents $x - 2y = 1$. 
3.  Substitute $y = 1$ into the first equation: $x - 2(1) = 1 \implies x = 3$.

The solution is the vector $\mathbf{x} = \begin{bmatrix} 3 \\ 1 \end{bmatrix}$.

---

## 2.4 Breakdown of Elimination

Elimination is powerful, but it can "fail" in two ways:

1.  **Temporary Failure (Row Exchange):** If a zero appears in the pivot position, but there is a non-zero entry below it, we swap the rows.
2.  **Permanent Failure (Singular Matrix):** If a zero appears in the pivot position and there are no non-zero entries below it, the matrix is **singular**. This means the equations are not independent, and there is either no solution or infinitely many solutions.

**Theorem:** A system $Ax = b$ has a unique solution if and only if elimination produces a full set of $n$ non-zero pivots.

---

## Practice Problem: $2 \times 2$ Elimination

**Problem:**
Solve the following system using Gaussian elimination:
$$2x + 3y = 8$$
$$4x + 9y = 22$$

1. Identify the first pivot.
2. Calculate the multiplier and perform the row operation to reach form $U$.
3. Identify the second pivot.
4. Use back substitution to find $x$ and $y$.

### Solution:

**Step 1: The Augmented Matrix and First Pivot.**
$$\left[ \begin{array}{cc|c} 2 & 3 & 8 \\ 4 & 9 & 22 \end{array} \right]$$
The first pivot is the entry at $(1,1)$, which is **2**.

**Step 2: Elimination.**
To eliminate the $4$ in the second row, we find the multiplier:
$$l_{21} = \frac{4}{2} = 2$$
Subtract 2 times Row 1 from Row 2:
$$\text{New Row 2} = [4, 9, 22] - 2[2, 3, 8] = [4-4, 9-6, 22-16] = [0, 3, 6]$$
Our new augmented matrix (Upper Triangular) is:
$$\left[ \begin{array}{cc|c} 2 & 3 & 8 \\ 0 & 3 & 6 \end{array} \right]$$

**Step 3: Identify Pivots.**
*   The first pivot was **2**.
*   The second pivot is the first non-zero entry of the new second row: **3**.

**Step 4: Back Substitution.**
1.  From the second row: $3y = 6 \implies \mathbf{y = 2}$.
2.  From the first row: $2x + 3y = 8$.
3.  Substitute $y = 2$: 
    $$2x + 3(2) = 8$$
    $$2x + 6 = 8$$
    $$2x = 2 \implies \mathbf{x = 1}$$

**Verification:**
Plug $x=1, y=2$ into the original second equation: $4(1) + 9(2) = 4 + 18 = 22$. Correct.

---

## Summary of Lesson 2
*   **Elimination** transforms $A$ into an upper triangular matrix $U$.
*   **Pivots** are the crucial non-zero entries on the diagonal of $U$.
*   **Multipliers** are used to create zeros below the pivots.
*   **Back substitution** solves the simplified system starting from the last variable.
*   If we can find $n$ pivots, the matrix is **invertible** and the solution is unique.
