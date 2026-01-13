# Lesson 3: Matrix Algebra and LU Factorisation

In Lesson 2, we used elimination to solve $Ax=b$. In this lesson, we look at that same process through the lens of **Matrix Algebra**. We will discover that the steps of elimination can be archived inside two triangular matrices, $L$ and $U$. This factorisation, $A=LU$, is the matrix form of Gaussian elimination and is one of the most important concepts in numerical linear algebra.

---

## 3.1 The Rules of Matrix Algebra

Before factorising matrices, we must define how they interact. A matrix $A$ with $m$ rows and $n$ columns is an $m \times n$ matrix.

The product $C = AB$ is defined only if the number of columns in $A$ equals the number of rows in $B$. If $A$ is $m \times n$ and $B$ is $n \times p$, then $C$ is $m \times p$.

There are two primary ways to view $(AB)_{ij}$:
1.  **The Dot Product View:** The entry in row $i$ and column $j$ of $C$ is the dot product of the $i$-th row of $A$ and the $j$-th column of $B$.
2.  **The Column View:** Each column of $AB$ is a linear combination of the columns of $A$. The weights for those combinations are provided by the columns of $B$.

**Key Properties:**
*   **Non-Commutative:** Generally, $AB \neq BA$. The order of operations matters.
*   **Associative:** $A(BC) = (AB)C$. You can group multiplications however you like.
*   **Distributive:** $A(B+C) = AB + AC$.

---

## 3.2 Elimination Matrices

Every step of Gaussian elimination (like "subtract 3 times row 1 from row 2") can be performed by multiplying $A$ on the left by an **Elementary Matrix** $E$.

**Example:** To subtract $l$ times row 1 from row 2 in a $2 \times 2$ matrix, we use:
$$E_{21} = \begin{bmatrix} 1 & 0 \\ -l & 1 \end{bmatrix}$$
If we apply this to $A$, the result is the upper triangular matrix $U$:
$$E_{21}A = U$$

---

## 3.3 The LU Factorisation

If we can move from $A$ to $U$ using elimination, we can reverse the process to go from $U$ back to $A$. Inverting the operation "subtract $l$ times row 1" gives us "add $l$ times row 1."

The inverse of $E_{21}$ is $L$:
$$L = E_{21}^{-1} = \begin{bmatrix} 1 & 0 \\ l & 1 \end{bmatrix}$$

From $E_{21}A = U$, we multiply both sides by $L$ to get:
$$A = LU$$

### 3.3.1 Defining L and U
*   **$U$ (Upper Triangular):** This is the matrix produced after elimination. It has the **pivots** on its diagonal.
*   **$L$ (Lower Triangular):** This matrix has **1s on the diagonal**. The entries below the diagonal are exactly the **multipliers** $l_{ij}$ used during elimination.

**Theorem:** If elimination is completed without row exchanges, then $A$ can be factored into $A=LU$, where $L$ is unit lower triangular (1s on diagonal) and $U$ is upper triangular.

---

## 3.4 Why Factorize?
You might ask: why bother with $L$ and $U$ if we already have the solution?
1.  **Efficiency:** If we want to solve $Ax=b$ for many different $b$ vectors, we don't need to repeat elimination. We solve $Lc=b$ (forward substitution) and then $Ux=c$ (back substitution).
2.  **Structure:** $L$ and $U$ store the "history" of elimination in an organized way.

---

## Practice Problem: Finding L and U

**Problem:**
Find the $L$ and $U$ factorisation for the matrix:
$$A = \begin{bmatrix} 2 & 1 \\ 6 & 8 \end{bmatrix}$$

1. Perform elimination to find the upper triangular matrix $U$.
2. Identify the multiplier $l_{21}$.
3. Construct the lower triangular matrix $L$.
4. Verify that $LU = A$.

### Solution:

**Step 1: Perform Elimination to find $U$.**
The first pivot is **2**. To eliminate the **6** in the second row, we need a multiplier:
$$l_{21} = \frac{\text{Entry to eliminate}}{\text{Pivot}} = \frac{6}{2} = 3$$
Subtract $3 \times (\text{Row 1})$ from $(\text{Row 2})$:
$$\text{Row 2}_{\text{new}} = [6, 8] - 3[2, 1] = [0, 5]$$
The resulting upper triangular matrix is:
$$U = \begin{bmatrix} 2 & 1 \\ 0 & 5 \end{bmatrix}$$

**Step 2: Identify the Multiplier.**
We found that $l_{21} = 3$.

**Step 3: Construct $L$.**
$L$ is lower triangular with 1s on the diagonal and our multiplier $l_{21}$ in the bottom-left slot:
$$L = \begin{bmatrix} 1 & 0 \\ l_{21} & 1 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 3 & 1 \end{bmatrix}$$

**Step 4: Verify the result.**
Multiply $L$ and $U$:
$$LU = \begin{bmatrix} 1 & 0 \\ 3 & 1 \end{bmatrix} \begin{bmatrix} 2 & 1 \\ 0 & 5 \end{bmatrix}$$
*   Top-left: $(1 \times 2) + (0 \times 0) = 2$
*   Top-right: $(1 \times 1) + (0 \times 5) = 1$
*   Bottom-left: $(3 \times 2) + (1 \times 0) = 6$
*   Bottom-right: $(3 \times 1) + (1 \times 5) = 8$

$$LU = \begin{bmatrix} 2 & 1 \\ 6 & 8 \end{bmatrix} = A$$
The factorisation is correct.

---

## Summary of Lesson 3
*   **Matrix multiplication** is the combination of rows and columns; it is associative but not commutative.
*   **Elimination** steps are equivalent to multiplying by elementary matrices $E_{ij}$.
*   **$A = LU$** is the algebraic equivalent of Gaussian elimination.
*   **$L$** stores the multipliers, and **$U$** is the final triangular form.
*   This decomposition is the standard way computers solve large systems of linear equations.
