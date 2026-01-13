# Lesson 5: Rank, Dimension, and the Four Subspaces

In previous lessons, we learned how to perform elimination and how to define the nullspace. However, we have not yet discussed the "true size" of a matrix. A $10 \times 10$ matrix might contain only one independent piece of information if all its rows are multiples of each other. In this lesson, we formalize the concept of **Rank** and explore the **Four Fundamental Subspaces** that define the structure of any linear transformation.

---

## 5.1 The Four Fundamental Subspaces

For any $m \times n$ matrix $A$, there are four subspaces&mdash;two in $\mathbb{R}^n$ (the input space) and two in $\mathbb{R}^m$ (the output space). These subspaces tell us everything about the solvability and uniqueness of $Ax=b$.

1.  **The Column Space, $C(A)$:** The span of the columns of $A$. It is a subspace of $\mathbb{R}^m$.
2.  **The Nullspace, $N(A)$:** All vectors $x$ such that $Ax = 0$. It is a subspace of $\mathbb{R}^n$.
3.  **The Row Space, $C(A^T)$:** The span of the rows of $A$ (which are the columns of $A^T$). It is a subspace of $\mathbb{R}^n$.
4.  **The Left Nullspace, $N(A^T)$:** All vectors $y$ such that $A^Ty = 0$ (or $y^TA = 0^T$). It is a subspace of $\mathbb{R}^m$.

---

## 5.2 Independence, Basis, and Dimension

To understand these spaces, we need three precise definitions:

*   **Linear Independence:** A set of vectors is independent if no vector in the set can be written as a linear combination of the others. Algebraically, $c_1v_1 + \dots + c_kv_k = 0$ only has the solution $c_i = 0$.
*   **Basis:** A basis for a subspace is a set of vectors that are both linearly independent and span the subspace. 
*   **Dimension:** The dimension of a subspace is the number of vectors in any basis for that space.

---

## 5.3 Rank and the Reduced Row Echelon Form (RREF)

The **Rank** ($r$) of a matrix is the number of pivots produced during elimination. It represents the number of independent rows and the number of independent columns.

When we take $A$ to its **Reduced Row Echelon Form ($R$)**, the structure of the subspaces becomes clear. 
*   **Pivot Columns:** The columns containing the pivots.
*   **Free Columns:** The columns without pivots (these correspond to free variables).

**Theorem: Dimension of the Four Subspaces**
1.  $\dim C(A) = r$ (The number of pivot columns).
2.  $\dim C(A^T) = r$ (The number of pivot rows).
3.  $\dim N(A) = n - r$ (The number of free variables).
4.  $\dim N(A^T) = m - r$ (The number of "zero rows" in $R$).

---

## 5.4 The Rank-Nullity Theorem

This is Part I of the **Fundamental Theorem of Linear Algebra**. It relates the dimensions of the column space and the nullspace to the total number of columns.

**Theorem:** For any $m \times n$ matrix $A$ with rank $r$:
$$\dim C(A) + \dim N(A) = n$$
In plain English: (Number of Pivot Variables) + (Number of Free Variables) = Total Variables.

---

## Practice Problem: Finding a Basis for the Subspaces

**Problem:**
Given the $3 \times 4$ matrix $A$:
$$A = \begin{bmatrix} 1 & 3 & 3 & 2 \\ 2 & 6 & 9 & 7 \\ -1 & -3 & 3 & 4 \end{bmatrix}$$

1. Reduce $A$ to Row Echelon Form (REF) and identify the rank $r$.
2. Find a basis for the column space $C(A)$.
3. Find a basis for the row space $C(A^T)$.
4. Verify the Rank-Nullity Theorem.

### Solution:

**Step 1: Elimination.**
*   Row 2 $- 2 \times$ Row 1: $[0, 0, 3, 3]$
*   Row 3 $+ 1 \times$ Row 1: $[0, 0, 6, 6]$
*   Now, Row 3 $- 2 \times$ Row 2: $[0, 0, 0, 0]$

The echelon form $U$ is:
$$U = \begin{bmatrix} 1 & 3 & 3 & 2 \\ 0 & 0 & 3 & 3 \\ 0 & 0 & 0 & 0 \end{bmatrix}$$
*   **Pivots:** The pivots are the **1** in Col 1 and the **3** in Col 3.
*   **Rank:** There are 2 pivots, so **$r = 2$**.

**Step 2: Basis for the Column Space $C(A)$.**
The basis for $C(A)$ is formed by the **pivot columns of the original matrix $A$** (not $U$!).
Since pivots are in columns 1 and 3, the basis is:
$$\text{Basis for } C(A) = \left\{ \begin{bmatrix} 1 \\ 2 \\ -1 \end{bmatrix}, \begin{bmatrix} 3 \\ 9 \\ 3 \end{bmatrix} \right\}$$
*Note: $\dim C(A) = 2$.*

**Step 3: Basis for the Row Space $C(A^T)$.**
A basis for the row space is simply the **non-zero rows of $U$** (or $R$):
$$\text{Basis for } C(A^T) = \left\{ \begin{bmatrix} 1 & 3 & 3 & 2 \end{bmatrix}, \begin{bmatrix} 0 & 0 & 3 & 3 \end{bmatrix} \right\}$$
*Note: $\dim C(A^T) = 2$.*

**Step 4: Verify Rank-Nullity.**
*   $n$ (total columns) = 4.
*   $r$ (rank) = 2.
*   $\dim N(A)$ should be $n - r = 4 - 2 = 2$.
Indeed, the variables $x_2$ and $x_4$ are free, meaning there will be 2 special solutions in the nullspace.
$$2 (\text{rank}) + 2 (\text{nullity}) = 4 \text{ (total columns)}$$

---

## Summary of Lesson 5
*   The **Rank $r$** is the most fundamental number of a matrix; it equals the number of pivots.
*   The **Column Space** and **Row Space** always have the same dimension ($r$).
*   The **Nullspace** dimension is the number of free variables ($n-r$).
*   To find a basis for $C(A)$, pick the pivot columns of the **original** matrix.
*   To find a basis for $C(A^T)$, pick the non-zero rows of the **reduced** matrix.
