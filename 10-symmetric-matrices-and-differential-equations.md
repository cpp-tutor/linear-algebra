# Lesson 10: Symmetric Matrices and Differential Equations

In the previous lesson, we learned that diagonalizing a matrix $A = X \Lambda X^{-1}$ allows us to compute powers of matrices and understand long-term discrete growth. In this lesson, we transition to continuous change. We focus on the most important class of matrices in applied mathematics&mdash;**Symmetric Matrices**&mdash;and use their remarkable properties to solve systems of **Linear Differential Equations**.

---

## 10.1 Symmetric Matrices and the Spectral Theorem

A matrix is symmetric if $A = A^T$. While this seems like a simple algebraic requirement (the entry $a_{ij}$ must equal $a_{ji}$), it guarantees three "mathematical miracles" that form the **Spectral Theorem**.

**The Spectral Theorem:**
Every real symmetric matrix $A$ has the following properties:
1.  **Real Eigenvalues:** All eigenvalues $\lambda_1, \dots, \lambda_n$ are real numbers (not complex).
2.  **Orthonormal Eigenvectors:** The eigenvectors $\mathbf{q}_1, \dots, \mathbf{q}_n$ can be chosen to be perpendicular to each other and of unit length ($\mathbf{q}_i \cdot \mathbf{q}_j = 0$ for $i \neq j$ and $\|\mathbf{q}_i\| = 1$).
3.  **Orthogonal Diagonalization:** The matrix $X$ of eigenvectors is an **orthogonal matrix**, denoted by $Q$. Since $Q^{-1} = Q^T$, the diagonalization becomes:
    $$A = Q \Lambda Q^T$$

This is the "crown jewel" of matrix factorizations. It means a symmetric matrix can be broken down into a sum of projections onto its eigenvector directions: $A = \lambda_1 \mathbf{q}_1\mathbf{q}_1^T + \dots + \lambda_n \mathbf{q}_n\mathbf{q}_n^T$.

---

## 10.2 Linear Differential Equations: $\frac{du}{dt} = Au$

In calculus, the solution to the scalar equation $\frac{dy}{dt} = ay$ is $y(t) = e^{at}y(0)$. In linear algebra, we solve a **system** of equations:
$$\frac{d\mathbf{u}}{dt} = A\mathbf{u}$$
where $\mathbf{u}(t)$ is a vector of functions.

### 10.2.1 The General Solution
If $A$ has $n$ independent eigenvectors $\mathbf{x}_i$ and eigenvalues $\lambda_i$, the general solution is a linear combination of "pure exponential" solutions:
$$\mathbf{u}(t) = c_1 e^{\lambda_1 t} \mathbf{x}_1 + c_2 e^{\lambda_2 t} \mathbf{x}_2 + \dots + c_n e^{\lambda_n t} \mathbf{x}_n$$
*   If $\text{Re}(\lambda) < 0$, the solution decays to zero (**Stability**).
*   If $\text{Re}(\lambda) > 0$, the solution blows up (**Instability**).
*   If $\lambda = 0$, the solution reaches a steady state.

### 10.2.2 The Matrix Exponential $e^{At}$
We can also write the solution using the matrix exponential:
$$\mathbf{u}(t) = e^{At}\mathbf{u}(0)$$
Just as $A = X \Lambda X^{-1}$, the matrix exponential is defined as:
$$e^{At} = X e^{\Lambda t} X^{-1}$$
where $e^{\Lambda t}$ is a diagonal matrix with entries $e^{\lambda_1 t}, \dots, e^{\lambda_n t}$.

---

## Practice Problem: Rabbit-Wolf Population Dynamics

**Problem:**
Consider a simplified ecosystem where the change in the population of rabbits ($R$) and wolves ($W$) is governed by the following symmetric system:
$$\frac{dR}{dt} = 3R + 1W$$
$$\frac{dW}{dt} = 1R + 3W$$
Given the initial population $\mathbf{u}(0) = \begin{bmatrix} R(0) \\ W(0) \end{bmatrix} = \begin{bmatrix} 100 \\ 20 \end{bmatrix}$:
1. Find the eigenvalues and orthonormal eigenvectors of $A = \begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}$.
2. Write the general solution for $\mathbf{u}(t)$.
3. Solve for the specific populations at time $t$.

### Solution:

**Step 1: Find Eigenvalues.**
$$\det(A - \lambda I) = \det \begin{bmatrix} 3-\lambda & 1 \\ 1 & 3-\lambda \end{bmatrix} = (3-\lambda)^2 - 1 = 0$$
$$\lambda^2 - 6\lambda + 8 = 0 \implies (\lambda-4)(\lambda-2) = 0$$
The eigenvalues are **$\lambda_1 = 4$** and **$\lambda_2 = 2$**. Both are positive, meaning both populations will grow exponentially.

**Step 2: Find Orthonormal Eigenvectors.**
For $\lambda_1 = 4$:
$$(A - 4I)\mathbf{x} = \begin{bmatrix} -1 & 1 \\ 1 & -1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = 0 \implies x_1 = x_2 \implies \mathbf{x}_1 = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$$
Normalizing: $\mathbf{q}_1 = \frac{1}{\sqrt{2}}\begin{bmatrix} 1 \\ 1 \end{bmatrix}$.

For $\lambda_2 = 2$:
$$(A - 2I)\mathbf{x} = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = 0 \implies x_1 = -x_2 \implies \mathbf{x}_2 = \begin{bmatrix} 1 \\ -1 \end{bmatrix}$$
Normalizing: $\mathbf{q}_2 = \frac{1}{\sqrt{2}}\begin{bmatrix} 1 \\ -1 \end{bmatrix}$.

*Note: As expected for a symmetric matrix, $\mathbf{q}_1 \cdot \mathbf{q}_2 = 1(1) + 1(-1) = 0$ (perpendicular).*

**Step 3: General Solution.**
$$\mathbf{u}(t) = c_1 e^{4t} \begin{bmatrix} 1 \\ 1 \end{bmatrix} + c_2 e^{2t} \begin{bmatrix} 1 \\ -1 \end{bmatrix}$$

**Step 4: Solve for Constants using Initial Conditions.**
At $t = 0$:
$$\begin{bmatrix} 100 \\ 20 \end{bmatrix} = c_1 \begin{bmatrix} 1 \\ 1 \end{bmatrix} + c_2 \begin{bmatrix} 1 \\ -1 \end{bmatrix}$$
This gives the system:
1) $c_1 + c_2 = 100$
2) $c_1 - c_2 = 20$
Adding them: $2c_1 = 120 \implies \mathbf{c_1 = 60}$.
Subtracting them: $2c_2 = 80 \implies \mathbf{c_2 = 40}$.

**Final Result:**
$R(t) = 60e^{4t} + 40e^{2t}$
$W(t) = 60e^{4t} - 40e^{2t}$

*Interpretation: Over time, the $e^{4t}$ term dominates, and the ratio of rabbits to wolves will approach $1:1$.*

---

## Summary of Lesson 10
*   **Symmetric Matrices** ($A=A^T$) always have real eigenvalues and orthogonal eigenvectors.
*   The **Spectral Theorem** allows the factorization **$A = Q \Lambda Q^T$**.
*   The system $\mathbf{u}' = A\mathbf{u}$ has the solution $\mathbf{u}(t) = e^{At}\mathbf{u}(0)$.
*   The **Matrix Exponential** is $e^{At} = Q e^{\Lambda t} Q^T$ for symmetric matrices.
*   Positive eigenvalues lead to growth; negative eigenvalues lead to decay.
