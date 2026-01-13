# Lesson 4: Vector Spaces and the Nullspace

In the previous lessons, we focused on the mechanics of vectors and the algorithm of elimination. Now, we shift from "how" to "where." We define the environment in which these vectors live: the **Vector Space**. Understanding the geometry of these spaces&mdash;specifically the **Nullspace**&mdash;is the key to understanding why some equations have infinitely many solutions while others have none.

---

## 4.1 The Definition of a Vector Space

A vector space is a collection of vectors that is "closed" under the two fundamental operations: addition and scalar multiplication. 

While $\mathbb{R}^n$ is the most common vector space, the concept is broader. Any set that satisfies the eight formal axioms (commutativity, associativity, existence of a zero vector, etc.) is a vector space. For our purposes, the most vital requirement is **Closure**:
1.  If you add any two vectors $\mathbf{u}$ and $\mathbf{v}$ in the space, the sum $\mathbf{u} + \mathbf{v}$ must also be in the space.
2.  If you multiply any vector $\mathbf{v}$ in the space by a scalar $c$, the result $c\mathbf{v}$ must also be in the space.

A **subspace** is a vector space that is contained inside a larger vector space (like a plane through the origin inside $\mathbb{R}^3$). 
To prove a subset is a subspace, you must verify three things:
1.  The **Zero Vector** $\mathbf{0}$ is in the set.
2.  The set is closed under addition.
3.  The set is closed under scalar multiplication.

*Crucial Note: Every subspace must pass through the origin $(0,0,\dots,0)$. If a line or plane does not contain the zero vector, it is not a subspace.*

---

## 4.2 The Column Space $C(A)$

We have already encountered the first fundamental subspace. For an $m \times n$ matrix $A$, the **Column Space** $C(A)$ is the set of all linear combinations of the columns of $A$.
*   $C(A)$ is a subspace of $\mathbb{R}^m$.
*   The system $Ax = b$ is solvable **if and only if** the vector $b$ lies in the column space of $A$.

---

## 4.3 The Nullspace $N(A)$

The **Nullspace** of a matrix $A$ consists of all solutions to the "homogeneous" equation $Ax = \mathbf{0}$. 

**Definition:** $N(A) = \{ \mathbf{x} \in \mathbb{R}^n \mid A\mathbf{x} = \mathbf{0} \}$.

Unlike the column space, which is built from the columns themselves, the nullspace is hidden. You must solve the system to find it.

We can prove the nullspace is a subspace using the distributive property of matrix multiplication:
1.  **Zero vector:** $A\mathbf{0} = \mathbf{0}$ is always true, so $\mathbf{0} \in N(A)$.
2.  **Addition:** If $\mathbf{x} \in N(A)$ and $\mathbf{y} \in N(A)$, then $A\mathbf{x}=0$ and $A\mathbf{y}=0$. 
    Therefore, $A(\mathbf{x}+\mathbf{y}) = A\mathbf{x} + A\mathbf{y} = 0 + 0 = 0$. (Closed)
3.  **Scalar multiplication:** If $A\mathbf{x}=0$, then $A(c\mathbf{x}) = c(A\mathbf{x}) = c(0) = 0$. (Closed)

---

## 4.4 Special Solutions and Free Variables

To find the nullspace of a rectangular matrix, we use elimination to reach the **Reduced Row Echelon Form (RREF)**.
Consider $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$. Elimination (Row 2 - 2 $\times$ Row 1) gives:
$$\begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix}$$
*   **Pivot Variable:** $x_1$ (it has a pivot in its column).
*   **Free Variable:** $x_2$ (no pivot).

We assign a value to the free variable (e.g., $x_2 = 1$) and solve for the pivot variable:
$x_1 + 2(1) = 0 \implies x_1 = -2$.
The **special solution** is $\mathbf{s} = \begin{bmatrix} -2 \\ 1 \end{bmatrix}$. The entire nullspace is the span of this vector: $N(A) = c \begin{bmatrix} -2 \\ 1 \end{bmatrix}$.

---

## Practice Problem: Identifying Subspaces

**Problem 1: Diagonal Matrices**
Let $M$ be the vector space of all $2 \times 2$ matrices. Let $S$ be the set of all $2 \times 2$ **diagonal matrices** (matrices where all entries off the main diagonal are zero). 
Is $S$ a subspace of $M$?

**Problem 2: Calculating $N(A)$**
Find the nullspace of $A = \begin{bmatrix} 1 & 3 & 5 \end{bmatrix}$.

### Solution to Problem 1:
To check if the set of diagonal matrices $S = \{ \begin{bmatrix} a & 0 \\ 0 & d \end{bmatrix} \}$ is a subspace:
1.  **Zero Vector:** Does $S$ contain the zero matrix? Yes, $\begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}$ is diagonal (take $a=0, d=0$).
2.  **Addition:** If we add two diagonal matrices:
    $$\begin{bmatrix} a_1 & 0 \\ 0 & d_1 \end{bmatrix} + \begin{bmatrix} a_2 & 0 \\ 0 & d_2 \end{bmatrix} = \begin{bmatrix} a_1+a_2 & 0 \\ 0 & d_1+d_2 \end{bmatrix}$$
    The result is still diagonal. (Closed)
3.  **Scalar Multiplication:**
    $$c \begin{bmatrix} a & 0 \\ 0 & d \end{bmatrix} = \begin{bmatrix} ca & 0 \\ 0 & cd \end{bmatrix}$$
    The result is still diagonal. (Closed)
**Conclusion:** $S$ is a valid subspace.

### Solution to Problem 2:
We want to solve $\begin{bmatrix} 1 & 3 & 5 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} = 0$, which is the equation $x_1 + 3x_2 + 5x_3 = 0$.
1.  **Pivots:** The first entry '1' is the pivot. $x_1$ is the pivot variable.
2.  **Free Variables:** $x_2$ and $x_3$ are free.
3.  **Special Solutions:**
    *   Set $x_2=1, x_3=0$: $x_1 + 3(1) + 5(0) = 0 \implies x_1 = -3$. $\mathbf{s}_1 = \begin{bmatrix} -3 \\ 1 \\ 0 \end{bmatrix}$.
    *   Set $x_2=0, x_3=1$: $x_1 + 3(0) + 5(1) = 0 \implies x_1 = -5$. $\mathbf{s}_2 = \begin{bmatrix} -5 \\ 0 \\ 1 \end{bmatrix}$.
4.  **The Nullspace:** $N(A)$ is the plane in $\mathbb{R}^3$ spanned by these two vectors:
    $$N(A) = c_1 \begin{bmatrix} -3 \\ 1 \\ 0 \end{bmatrix} + c_2 \begin{bmatrix} -5 \\ 0 \\ 1 \end{bmatrix}$$

---

## Summary of Lesson 4
*   A **Vector Space** must be closed under addition and scalar multiplication.
*   The **Column Space $C(A)$** contains all combinations of columns; it lives in the output space $\mathbb{R}^m$.
*   The **Nullspace $N(A)$** contains all solutions to $Ax=0$; it lives in the input space $\mathbb{R}^n$.
*   To find the nullspace, identify **free variables** and solve for the **pivot variables** to find special solutions.
