# Lesson 6: Orthogonality of Vectors and Subspaces

In Lesson 5, we identified the four fundamental subspaces. However, we haven't yet discussed how they are positioned relative to one another. In this lesson, we introduce **Orthogonality**. We will discover that the four subspaces come in two perpendicular pairs, providing a perfect "geographic" map of any linear transformation. This is Part II of the Fundamental Theorem of Linear Algebra.

---

## 6.1 Orthogonal Vectors

Two vectors are orthogonal (perpendicular) if their dot product is zero.

**Definition:** $\mathbf{v}$ and $\mathbf{w}$ in $\mathbb{R}^n$ are orthogonal if $\mathbf{v} \cdot \mathbf{w} = 0$.
In matrix notation, this is written as:
$$\mathbf{v}^T \mathbf{w} = 0$$

**The Pythagorean Theorem:**
Vectors $\mathbf{v}$ and $\mathbf{w}$ are orthogonal if and only if:
$$\|\mathbf{v}\|^2 + \|\mathbf{w}\|^2 = \|\mathbf{v} + \mathbf{w}\|^2$$
*Proof:* $\|\mathbf{v} + \mathbf{w}\|^2 = (\mathbf{v} + \mathbf{w})^T (\mathbf{v} + \mathbf{w}) = \mathbf{v}^T\mathbf{v} + \mathbf{w}^T\mathbf{w} + 2\mathbf{v}^T\mathbf{w}$. This equals $\|\mathbf{v}\|^2 + \|\mathbf{w}\|^2$ only if $\mathbf{v}^T\mathbf{w} = 0$.

---

## 6.2 Orthogonal Subspaces

The concept of perpendicularity extends from individual vectors to entire subspaces.

**Definition:** Two subspaces $V$ and $W$ are **orthogonal** if *every* vector in $V$ is perpendicular to *every* vector in $W$. 
$$\mathbf{v}^T\mathbf{w} = 0 \quad \text{for all } \mathbf{v} \in V, \mathbf{w} \in W$$

**Common Pitfall:** In $\mathbb{R}^3$, the $xy$-plane and the $yz$-plane are **not** orthogonal subspaces. Even though they meet at a $90^\circ$ angle, they share a common line (the $y$-axis). Vectors on that line are not perpendicular to themselves. Orthogonal subspaces can only intersect at the zero vector, $\mathbf{0}$.

---

## 6.3 The Orthogonal Complement

A stronger relationship than mere orthogonality is the **Orthogonal Complement**.

**Definition:** Given a subspace $V$ of $\mathbb{R}^n$, its orthogonal complement $V^\perp$ (pronounced "V-perp") contains **every** vector in $\mathbb{R}^n$ that is perpendicular to $V$.

**The Fundamental Theorem of Linear Algebra (Part II):**
1.  The nullspace is the orthogonal complement of the row space: **$N(A) = (C(A^T))^\perp$**.
2.  The left nullspace is the orthogonal complement of the column space: **$N(A^T) = (C(A))^\perp$**.

### Why $C(A^T) \perp N(A)$?
The equation $A\mathbf{x} = \mathbf{0}$ means that $\mathbf{x}$ is perpendicular to every row of $A$:
$$\begin{bmatrix} \text{&mdash; row 1 &mdash;} \\ \text{&mdash; row 2 &mdash;} \\ \vdots \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ \vdots \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ \vdots \end{bmatrix}$$
Since $\mathbf{x}$ is perpendicular to each row, it is perpendicular to any linear combination of those rows. Therefore, any vector in the nullspace is perpendicular to every vector in the row space.

---

## 6.4 Splitting the Vector: $\mathbf{x} = \mathbf{x}_r + \mathbf{x}_n$

Because the row space and nullspace are orthogonal complements in $\mathbb{R}^n$, they provide a complete coordinate system for the input space. Every vector $\mathbf{x} \in \mathbb{R}^n$ can be decomposed into two unique parts:
$$\mathbf{x} = \mathbf{x}_r + \mathbf{x}_n$$
*   $\mathbf{x}_r$ is the projection of $\mathbf{x}$ into the **row space**.
*   $\mathbf{x}_n$ is the projection of $\mathbf{x}$ into the **nullspace**.

**The mapping $A\mathbf{x}$:**
Since $A\mathbf{x}_n = \mathbf{0}$, we have:
$$A\mathbf{x} = A(\mathbf{x}_r + \mathbf{x}_n) = A\mathbf{x}_r + \mathbf{0} = A\mathbf{x}_r$$
This reveals a beautiful truth: The matrix $A$ ignores the nullspace component entirely. It carries the row space component $\mathbf{x}_r$ to the column space $C(A)$.

---

## Practice Problem: Decomposing a Vector

**Problem:**
Consider the matrix $A = \begin{bmatrix} 1 & 1 \end{bmatrix}$ and the vector $\mathbf{x} = \begin{bmatrix} 4 \\ 2 \end{bmatrix}$.
1. Find the row space $C(A^T)$ and the nullspace $N(A)$.
2. Split $\mathbf{x}$ into $\mathbf{x}_r$ and $\mathbf{x}_n$.
3. Verify that $\mathbf{x}_r \perp \mathbf{x}_n$ and $A\mathbf{x} = A\mathbf{x}_r$.

### Solution:

**Step 1: Identify the subspaces.**
*   **Row Space:** The rows are multiples of $\begin{bmatrix} 1 & 1 \end{bmatrix}$. So $C(A^T)$ is the line $y=x$.
*   **Nullspace:** We solve $\begin{bmatrix} 1 & 1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = 0 \implies x_1 + x_2 = 0$. So $N(A)$ is the line $y=-x$, spanned by $\mathbf{s} = \begin{bmatrix} 1 \\ -1 \end{bmatrix}$.

**Step 2: Split the vector.**
We want $\mathbf{x} = \begin{bmatrix} 4 \\ 2 \end{bmatrix} = c_1 \begin{bmatrix} 1 \\ 1 \end{bmatrix} + c_2 \begin{bmatrix} 1 \\ -1 \end{bmatrix}$.
This is a small system of equations:
1. $c_1 + c_2 = 4$
2. $c_1 - c_2 = 2$
Adding them: $2c_1 = 6 \implies c_1 = 3$.
Subtracting them: $2c_2 = 2 \implies c_2 = 1$.

So:
$$\mathbf{x}_r = 3 \begin{bmatrix} 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 3 \\ 3 \end{bmatrix}, \quad \mathbf{x}_n = 1 \begin{bmatrix} 1 \\ -1 \end{bmatrix} = \begin{bmatrix} 1 \\ -1 \end{bmatrix}$$

**Step 3: Verification.**
*   **Orthogonality:** $\mathbf{x}_r \cdot \mathbf{x}_n = (3)(1) + (3)(-1) = 3 - 3 = 0$. Correct.
*   **Matrix Mapping:** 
    $A\mathbf{x} = \begin{bmatrix} 1 & 1 \end{bmatrix} \begin{bmatrix} 4 \\ 2 \end{bmatrix} = 6$.
    $A\mathbf{x}_r = \begin{bmatrix} 1 & 1 \end{bmatrix} \begin{bmatrix} 3 \\ 3 \end{bmatrix} = 6$.
    The nullspace component $\begin{bmatrix} 1 \\ -1 \end{bmatrix}$ was indeed "killed" by the matrix.

---

## Summary of Lesson 6
*   **Orthogonal Subspaces** mean every vector in one is perpendicular to every vector in the other.
*   **$N(A)$ and $C(A^T)$** are orthogonal complements in $\mathbb{R}^n$.
*   **$N(A^T)$ and $C(A)$** are orthogonal complements in $\mathbb{R}^m$.
*   Every vector $\mathbf{x}$ has a "row space part" and a "nullspace part."
*   The matrix $A$ acts as an isomorphism (a perfect one-to-one mapping) between the row space and the column space.
