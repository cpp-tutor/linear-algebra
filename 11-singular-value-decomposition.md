# Lesson 11: The Singular Value Decomposition (SVD)

In Lesson 9, we learned how to diagonalize a matrix using $A = X \Lambda X^{-1}$. However, that factorization has two major limitations: it only works for square matrices, and it requires a full set of $n$ independent eigenvectors. In this lesson, we introduce the **Singular Value Decomposition (SVD)**. The SVD is the "ultimate" factorization because it applies to **any** matrix&mdash;square or rectangular, symmetric or unsymmetric, full rank or singular.

---

## 11.1 The SVD Factorization: $A = U \Sigma V^T$

The SVD expresses an $m \times n$ matrix $A$ as the product of three specific matrices:
$$A = U \Sigma V^T$$

1.  **$U$ ($m \times m$):** An orthogonal matrix. Its columns are called **left singular vectors**. They provide an orthonormal basis for the output space $\mathbb{R}^m$.
2.  **$\Sigma$ ($m \times n$):** A diagonal matrix (of the same shape as $A$). Its diagonal entries $\sigma_1, \sigma_2, \dots, \sigma_r$ are called **singular values**. They are always real and non-negative, usually ordered such that $\sigma_1 \geq \sigma_2 \geq \dots \geq 0$.
3.  **$V$ ($n \times n$):** An orthogonal matrix. Its columns are called **right singular vectors**. They provide an orthonormal basis for the input space $\mathbb{R}^n$.

**The Geometric Interpretation:**
The SVD tells us that any linear transformation can be broken down into three simple steps:
1.  **Rotate** the input space (multiply by $V^T$).
2.  **Stretch** along the axes by factors of $\sigma_i$ (multiply by $\Sigma$).
3.  **Rotate** the result in the output space (multiply by $U$).

---

## 11.2 Connecting SVD to Symmetric Matrices

To find $U, \Sigma,$ and $V$, we look at the symmetric matrices $A^TA$ and $AA^T$.

*   **Finding $V$ and $\Sigma$:** 
    Consider $A^T A$. Since it is symmetric, we can diagonalize it as $Q \Lambda Q^T$. 
    Substituting $A = U \Sigma V^T$:
    $$A^T A = (V \Sigma^T U^T)(U \Sigma V^T) = V (\Sigma^T \Sigma) V^T$$
    This reveals that **$V$ contains the eigenvectors of $A^T A$**, and the singular values are the square roots of the eigenvalues: **$\sigma_i = \sqrt{\lambda_i(A^T A)}$**.

*   **Finding $U$:** 
    Similarly, $AA^T = (U \Sigma V^T)(V \Sigma^T U^T) = U (\Sigma \Sigma^T) U^T$.
    Thus, **$U$ contains the eigenvectors of $AA^T$**.

---

## 11.3 SVD and the Four Subspaces

The SVD is the perfect tool for identifying the four fundamental subspaces from Lesson 5. If $A$ has rank $r$:
*   The first $r$ columns of $U$ are an orthonormal basis for the **Column Space $C(A)$**.
*   The last $m-r$ columns of $U$ are an orthonormal basis for the **Left Nullspace $N(A^T)$**.
*   The first $r$ columns of $V$ are an orthonormal basis for the **Row Space $C(A^T)$**.
*   The last $n-r$ columns of $V$ are an orthonormal basis for the **Nullspace $N(A)$**.

---

## Practice Problem: Computing the SVD

**Problem:**
Compute the SVD ($A = U \Sigma V^T$) for the $2 \times 2$ matrix:
$$A = \begin{bmatrix} 3 & 3 \\ -1 & 1 \end{bmatrix}$$

### Solution:

**Step 1: Compute $A^T A$ and find its eigenvalues and $V$.**
$$A^T A = \begin{bmatrix} 3 & -1 \\ 3 & 1 \end{bmatrix} \begin{bmatrix} 3 & 3 \\ -1 & 1 \end{bmatrix} = \begin{bmatrix} 10 & 8 \\ 8 & 10 \end{bmatrix}$$
Find eigenvalues of $\begin{bmatrix} 10 & 8 \\ 8 & 10 \end{bmatrix}$:
$\det \begin{bmatrix} 10-\lambda & 8 \\ 8 & 10-\lambda \end{bmatrix} = (10-\lambda)^2 - 64 = 0$
$(10-\lambda) = \pm 8 \implies \lambda_1 = 18, \lambda_2 = 2$.

Find eigenvectors (columns of $V$):
*   For $\lambda_1 = 18$: $\begin{bmatrix} -8 & 8 \\ 8 & -8 \end{bmatrix} \mathbf{v}_1 = 0 \implies \mathbf{v}_1 = \frac{1}{\sqrt{2}}\begin{bmatrix} 1 \\ 1 \end{bmatrix}$
*   For $\lambda_2 = 2$: $\begin{bmatrix} 8 & 8 \\ 8 & 8 \end{bmatrix} \mathbf{v}_2 = 0 \implies \mathbf{v}_2 = \frac{1}{\sqrt{2}}\begin{bmatrix} 1 \\ -1 \end{bmatrix}$
$$V = \frac{1}{\sqrt{2}}\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$$

**Step 2: Find the singular values ($\Sigma$).**
$\sigma_1 = \sqrt{\lambda_1} = \sqrt{18} = 3\sqrt{2}$
$\sigma_2 = \sqrt{\lambda_2} = \sqrt{2}$
$$\Sigma = \begin{bmatrix} 3\sqrt{2} & 0 \\ 0 & \sqrt{2} \end{bmatrix}$$

**Step 3: Find $U$ using the formula $\mathbf{u}_i = \frac{A \mathbf{v}_i}{\sigma_i}$.**
*   $\mathbf{u}_1 = \frac{1}{3\sqrt{2}} \begin{bmatrix} 3 & 3 \\ -1 & 1 \end{bmatrix} \begin{bmatrix} 1/\sqrt{2} \\ 1/\sqrt{2} \end{bmatrix} = \frac{1}{3\sqrt{2}} \begin{bmatrix} 6/\sqrt{2} \\ 0 \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$
*   $\mathbf{u}_2 = \frac{1}{\sqrt{2}} \begin{bmatrix} 3 & 3 \\ -1 & 1 \end{bmatrix} \begin{bmatrix} 1/\sqrt{2} \\ -1/\sqrt{2} \end{bmatrix} = \frac{1}{\sqrt{2}} \begin{bmatrix} 0 \\ -2/\sqrt{2} \end{bmatrix} = \begin{bmatrix} 0 \\ -1 \end{bmatrix}$
$$U = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$$

**Final Verification:**
$U \Sigma V^T = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix} \begin{bmatrix} 3\sqrt{2} & 0 \\ 0 & \sqrt{2} \end{bmatrix} \frac{1}{\sqrt{2}} \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$
$= \begin{bmatrix} 3\sqrt{2} & 0 \\ 0 & -\sqrt{2} \end{bmatrix} \frac{1}{\sqrt{2}} \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix} = \begin{bmatrix} 3 & 3 \\ -1 & 1 \end{bmatrix} = A$.

---

## Summary of Lesson 11
*   **SVD** works for every matrix: $A = U \Sigma V^T$.
*   **$V$** comes from the eigenvectors of $A^T A$ (right singular vectors).
*   **$U$** comes from the eigenvectors of $AA^T$ (left singular vectors).
*   **$\Sigma$** contains the singular values $\sigma_i = \sqrt{\lambda_i(A^TA)}$.
*   The SVD explicitly identifies the **orthonormal bases** for the four fundamental subspaces.
