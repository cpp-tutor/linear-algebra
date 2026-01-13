# Lesson 8: Determinants and Cramer&apos;s Rule

To every square matrix $A$, there is a single number that summarizes its properties: the **Determinant**, denoted as $\det(A)$ or $|A|$. This number tells us whether a system of equations is solvable, how a transformation scales volume, and later, it will provide the "characteristic equation" for finding eigenvalues. 

Historically, determinants were studied before matrices themselves. Today, we view them as a bridge between the algebraic properties of elimination and the geometric properties of space.

---

## 8.1 The Three Fundamental Properties

Rather than starting with a complex formula, it is best to define the determinant by the three properties that characterize it. All other rules follow from these three.

1.  **The determinant of the identity matrix is 1:** $\det(I) = 1$.
2.  **The determinant changes sign when two rows are exchanged:** A single row swap multiplies the determinant by $-1$.
3.  **The determinant is a linear function of each row separately:** 
    *   If we multiply one row by $t$, the determinant is multiplied by $t$.
    *   If we add a row to itself, the determinant behaves linearly (distributive property).

**Key Derivations:**
*   If two rows of $A$ are equal, $\det(A) = 0$. (A swap would make it $-\det(A)$, but the matrix remains identical).
*   Subtracting a multiple of one row from another (the basic elimination step) **does not change** the determinant.
*   If $A$ is triangular, $\det(A)$ is the product of the diagonal entries.
*   **$A$ is invertible if and only if $\det(A) \neq 0$.**

---

## 8.2 Methods of Calculation

### 8.2.1 The Pivot Formula
From Lesson 2, we know that elimination takes $A$ to an upper triangular matrix $U$. If there are no row swaps, the determinant is simply the product of the pivots:
$$\det(A) = d_1 \cdot d_2 \cdot \dots \cdot d_n$$
If there were $k$ row swaps to reach $U$, then:
$$\det(A) = (-1)^k (\text{product of the pivots})$$
This is the most efficient way to compute determinants for large matrices.

### 8.2.2 The Cofactor Formula (Laplace Expansion)
For small matrices, we often use cofactors. For a $3 \times 3$ matrix, we expand along the first row:
$$\det(A) = a_{11}C_{11} + a_{12}C_{12} + a_{13}C_{13}$$
The **cofactor** $C_{ij}$ is the determinant of the "minor" matrix (the matrix left over when you delete row $i$ and column $j$), multiplied by $(-1)^{i+j}$.

---

## 8.3 Geometry: Determinant = Volume

The determinant has a profound geometric meaning. In $\mathbb{R}^2$, the determinant of a $2 \times 2$ matrix is the **area** of the parallelogram whose sides are the rows (or columns) of the matrix. 

In $\mathbb{R}^3$, the determinant of a $3 \times 3$ matrix is the **volume** of the parallelepiped formed by its rows.

*   If $\det(A) = 1$, the transformation preserves volume.
*   If $\det(A) = 0$, the matrix is singular; it "squashes" the space into a lower dimension (a line or a point), resulting in zero volume.
*   A negative determinant indicates that the space has been "flipped" (a change in orientation).

---

## 8.4 Cramer&apos;s Rule and Inverses

Determinants provide an explicit (though computationally expensive) formula for the inverse of a matrix:
$$A^{-1} = \frac{1}{\det(A)} C^T$$
where $C$ is the matrix of cofactors. 

**Cramer's Rule** uses this to solve $Ax=b$. Each component $x_i$ is given by:
$$x_i = \frac{\det(B_i)}{\det(A)}$$
where $B_i$ is the matrix $A$ with the $i$-th column replaced by the vector $b$. 

---

## Practice Problem: Area of a Parallelogram

**Problem:**
Calculate the area of the parallelogram in $\mathbb{R}^2$ with vertices at $(0,0)$, $(4,1)$, $(2,5)$, and $(6,6)$. 

1. Identify the two vectors that form the sides of the parallelogram from the origin.
2. Place these vectors into a $2 \times 2$ matrix.
3. Calculate the determinant.
4. Interpret the result.

### Solution:

**Step 1: Identify the vectors.**
The parallelogram starts at $(0,0)$. The two sides extending from the origin are:
$$\mathbf{u} = \begin{bmatrix} 4 \\ 1 \end{bmatrix}, \quad \mathbf{v} = \begin{bmatrix} 2 \\ 5 \end{bmatrix}$$
*Note: The fourth vertex $(6,6)$ is simply the linear combination $\mathbf{u} + \mathbf{v}$.*

**Step 2: Create the matrix.**
We place these vectors into the rows (or columns) of matrix $A$:
$$A = \begin{bmatrix} 4 & 1 \\ 2 & 5 \end{bmatrix}$$

**Step 3: Calculate the determinant.**
For a $2 \times 2$ matrix $\begin{bmatrix} a & b \\ c & d \end{bmatrix}$, the determinant is $ad - bc$:
$$\det(A) = (4 \times 5) - (1 \times 2)$$
$$\det(A) = 20 - 2 = 18$$

**Step 4: Interpret.**
The area of the parallelogram is exactly **18**. Because the determinant is positive, the vectors $\mathbf{u}$ and $\mathbf{v}$ follow the "right-hand rule" orientation in the plane. If we had swapped the rows, the determinant would be $-18$, but the area (the absolute value) would remain 18.

---

## Summary of Lesson 8
*   The **Determinant** is a single number associated with a square matrix.
*   It is zero if and only if the matrix is **singular** (not invertible).
*   **$|AB| = |A||B|$**: The determinant of a product is the product of the determinants.
*   **$|A^T| = |A|$**: Transposing a matrix does not change its determinant.
*   The **absolute value** of the determinant represents the volume of the box formed by the matrix rows.
