# Lesson 13: Linear Transformations and Change of Basis

Up to this point, we have treated matrices primarily as rectangular arrays of numbers used to solve systems of equations. In this lesson, we shift our perspective: a matrix is actually the numerical representation of a **Linear Transformation**. 

A transformation (or "mapping") $T$ takes an input $\mathbf{v}$ and produces an output $T(\mathbf{v})$. If we change the coordinate system (the basis) we use to describe our vectors, the matrix representing $T$ will change, but the transformation itself remains the same physical or geometric act.

---

## 13.1 The Definition of Linearity

A transformation $T$ from a vector space $V$ to a vector space $W$ is **linear** if it preserves the two fundamental operations of linear algebra: addition and scalar multiplication.

**Definition:** $T$ is linear if, for all vectors $\mathbf{u}, \mathbf{v}$ and all scalars $c, d$:
$$T(c\mathbf{u} + d\mathbf{v}) = cT(\mathbf{u}) + dT(\mathbf{v})$$

*   **Linear examples:** Rotations, reflections, projections, and (crucially) differentiation and integration of polynomials.
*   **Non-linear examples:** $T(x) = x^2$ (squaring), $T(x) = x + 1$ (shifting&mdash;because $T(0) \neq 0$), and $T(x) = \sin(x)$.

---

## 13.2 How to Construct the Matrix $A$

To represent a linear transformation $T$ as a matrix $A$, we must first choose a **basis** for the input space ($\mathbf{v}_1, \dots, \mathbf{v}_n$) and a basis for the output space ($\mathbf{w}_1, \dots, \mathbf{w}_m$).

**The Recipe for Matrix $A$:**
1. Apply the transformation $T$ to the first input basis vector: $T(\mathbf{v}_1)$.
2. Express the result $T(\mathbf{v}_1)$ as a linear combination of the output basis vectors $\mathbf{w}_i$.
3. The coefficients of that combination become the **first column** of $A$.
4. Repeat for all $n$ basis vectors.

Mathematically, if $T(\mathbf{v}_j) = \sum a_{ij}\mathbf{w}_i$, then $a_{ij}$ is the entry in row $i$, column $j$.

---

## 13.3 Change of Basis

Suppose we have a matrix $A$ representing a transformation in the standard basis. If we decide to use a new basis (like a basis of eigenvectors), how does the matrix change?

Let $M$ be the **Change of Basis Matrix** (the columns of $M$ are the new basis vectors expressed in the old basis).
*   If $\mathbf{x}_{\text{old}} = M\mathbf{x}_{\text{new}}$, then the transformation in the new basis is represented by:
    $$B = M^{-1}AM$$

Two matrices $A$ and $B$ are called **similar** if $B = M^{-1}AM$ for some invertible $M$. Similar matrices represent the *same* linear transformation, just viewed from different perspectives. 

*Note: Diagonalization ($A = X \Lambda X^{-1}$) is simply a change of basis to the basis of eigenvectors, where the transformation becomes a simple diagonal scaling.*

---

## Practice Problem: The Derivative as a Matrix

Linear algebra isn't just for vectors of numbers; it applies to functions. Consider the space of polynomials of degree 2 or less: $P_2 = \{a + bx + cx^2\}$.

**Problem:**
Find the matrix $A$ representing the **derivative transformation** $T = \frac{d}{dx}$ using the standard basis $\mathbf{v}_1 = 1, \mathbf{v}_2 = x, \mathbf{v}_3 = x^2$.

### Solution:

**Step 1: Identify the Basis.**
Our input and output spaces are the same ($P_2$), and our basis is $\{1, x, x^2\}$.
*   $n = 3$ (The space is 3-dimensional).

**Step 2: Apply $T$ to each basis vector.**
1.  **First basis vector ($\mathbf{v}_1 = 1$):**
    $T(1) = \frac{d}{dx}(1) = 0$.
    Express 0 in the basis: $0(1) + 0(x) + 0(x^2)$.
    **First column of $A$:** $\begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}$.

2.  **Second basis vector ($\mathbf{v}_2 = x$):**
    $T(x) = \frac{d}{dx}(x) = 1$.
    Express 1 in the basis: $1(1) + 0(x) + 0(x^2)$.
    **Second column of $A$:** $\begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix}$.

3.  **Third basis vector ($\mathbf{v}_3 = x^2$):**
    $T(x^2) = \frac{d}{dx}(x^2) = 2x$.
    Express $2x$ in the basis: $0(1) + 2(x) + 0(x^2)$.
    **Third column of $A$:** $\begin{bmatrix} 0 \\ 2 \\ 0 \end{bmatrix}$.

**Step 3: Construct the matrix $A$.**
$$A = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{bmatrix}$$

**Step 4: Verification.**
Let's differentiate $p(x) = 3 + 4x + 5x^2$ using this matrix.
The coordinate vector is $\mathbf{p} = \begin{bmatrix} 3 \\ 4 \\ 5 \end{bmatrix}$.
$$A\mathbf{p} = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{bmatrix} \begin{bmatrix} 3 \\ 4 \\ 5 \end{bmatrix} = \begin{bmatrix} 4 \\ 10 \\ 0 \end{bmatrix}$$
The resulting vector corresponds to the polynomial $4(1) + 10(x) + 0(x^2) = 4 + 10x$.
Calculation check: $\frac{d}{dx}(3 + 4x + 5x^2) = 4 + 10x$.
The matrix multiplication perfectly replicates the calculus operation.

---

## Summary of Lesson 13
*   A **Linear Transformation** follows the rule $T(c\mathbf{u} + d\mathbf{v}) = cT(\mathbf{u}) + dT(\mathbf{v})$.
*   Every linear transformation can be written as a **Matrix $A$** once bases are chosen.
*   The **columns of $A$** are the results of $T$ acting on the input basis vectors.
*   **Change of Basis** results in a **Similarity Transformation** $B = M^{-1}AM$.
*   Matrices are the "language" used to calculate the effects of abstract linear operators.
