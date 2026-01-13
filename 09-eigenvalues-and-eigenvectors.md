# Lesson 9: Eigenvalues and Eigenvectors

Up to this point, our study of linear algebra has focused on the equation $Ax=b$. We viewed the matrix $A$ as an action that moves a vector $x$ from the input space to a vector $b$ in the output space. In this lesson, we look for "special" vectors that $A$ does not rotate. These are the **eigenvectors**. When $A$ acts on an eigenvector, the result is simply the same vector scaled by a factor $\lambda$.

---

## 9.1 The Eigenvalue Equation

For a square $n \times n$ matrix $A$, we seek a non-zero vector $\mathbf{x}$ and a scalar $\lambda$ such that:
$$A\mathbf{x} = \lambda \mathbf{x}$$

*   **$\mathbf{x}$** is the **eigenvector**.
*   **$\lambda$** is the **eigenvalue**.

**Geometric Meaning:** Most vectors change direction when multiplied by $A$. Eigenvectors stay on the same line. The matrix $A$ only stretches, shrinks, or reverses them. If $\lambda = 1$, the vector is unchanged ($A\mathbf{x} = \mathbf{x}$). If $\lambda = 0$, the vector is in the nullspace ($A\mathbf{x} = \mathbf{0}$).

---

## 9.2 Finding Eigenvalues: The Characteristic Equation

To find $\lambda$, we rewrite the equation as $(A - \lambda I)\mathbf{x} = \mathbf{0}$. For a non-zero solution $\mathbf{x}$ to exist, the matrix $(A - \lambda I)$ must be **singular** (not invertible). From Lesson 8, we know that a matrix is singular if its determinant is zero.

**The Characteristic Equation:**
$$\det(A - \lambda I) = 0$$

This is a polynomial equation of degree $n$ in $\lambda$. Its roots are the eigenvalues of $A$.

### 9.2.1 Two Essential Checks
Once you find the eigenvalues $\lambda_1, \dots, \lambda_n$:
1.  **The Trace:** The sum of the eigenvalues equals the sum of the diagonal entries of $A$: $\sum \lambda_i = \text{Tr}(A)$.
2.  **The Determinant:** The product of the eigenvalues equals the determinant of $A$: $\prod \lambda_i = \det(A)$.

---

## 9.3 Finding Eigenvectors: The Eigenspace

Once an eigenvalue $\lambda$ is known, the corresponding eigenvectors are found by solving the nullspace of $(A - \lambda I)$. We perform elimination on $(A - \lambda I)$ to find the special solutions.

Because $(A - \lambda I)$ is singular, there will always be at least one free variable, and thus at least one non-zero eigenvector.

---

## 9.4 Diagonalization ($A = X\Lambda X^{-1}$)

If an $n \times n$ matrix $A$ has $n$ linearly independent eigenvectors, we can put them into the columns of a matrix $X$. Then:
$$AX = A[x_1 \ x_2 \ \dots \ x_n] = [\lambda_1 x_1 \ \lambda_2 x_2 \ \dots \ \lambda_n x_n]$$
The right side can be factored into $X$ times a diagonal matrix $\Lambda$:
$$AX = X \Lambda \implies A = X \Lambda X^{-1}$$

**Why Diagonalize?**
This factorisation is incredibly powerful for calculating powers of a matrix.
$$A^2 = (X\Lambda X^{-1})(X\Lambda X^{-1}) = X\Lambda^2 X^{-1}$$
For any power $k$:
$$A^k = X\Lambda^k X^{-1}$$
Since $\Lambda$ is diagonal, $\Lambda^k$ is simply the diagonal entries raised to the power $k$. This is how we solve systems that evolve over time (like population growth or Markov chains).

---

## Practice Problem: Companion Matrices

A **Companion Matrix** is a specific matrix structure designed to have eigenvalues that match the roots of a specific polynomial.

**Problem:**
Find the eigenvalues of the companion matrix $A = \begin{bmatrix} 0 & 1 \\ -6 & 5 \end{bmatrix}$. 
Show that they are the roots of the polynomial $P(\lambda) = \lambda^2 - 5\lambda + 6$.

### Solution:

**Step 1: Set up the Characteristic Equation.**
$$\det(A - \lambda I) = \det \begin{bmatrix} 0 - \lambda & 1 \\ -6 & 5 - \lambda \end{bmatrix} = 0$$

**Step 2: Calculate the Determinant.**
$$\det \begin{bmatrix} -\lambda & 1 \\ -6 & 5 - \lambda \end{bmatrix} = (-\lambda)(5 - \lambda) - (1)(-6)$$
$$= -5\lambda + \lambda^2 + 6$$
$$= \lambda^2 - 5\lambda + 6$$

**Step 3: Find the Roots.**
We solve $\lambda^2 - 5\lambda + 6 = 0$ by factoring:
$$(\lambda - 2)(\lambda - 3) = 0$$
The eigenvalues are **$\lambda_1 = 2$** and **$\lambda_2 = 3$**.

**Step 4: Verification.**
*   **Trace Check:** $\text{Tr}(A) = 0 + 5 = 5$. Sum of eigenvalues = $2 + 3 = 5$. (Correct)
*   **Determinant Check:** $\det(A) = (0)(5) - (1)(-6) = 6$. Product of eigenvalues = $2 \times 3 = 6$. (Correct)

**Step 5: Finding Eigenvectors (Optional extension).**
For $\lambda_1 = 2$, we solve $(A - 2I)x = 0$:
$$\begin{bmatrix} -2 & 1 \\ -6 & 3 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix} \implies -2x_1 + x_2 = 0 \implies \mathbf{x}_1 = \begin{bmatrix} 1 \\ 2 \end{bmatrix}$$
For $\lambda_2 = 3$, we solve $(A - 3I)x = 0$:
$$\begin{bmatrix} -3 & 1 \\ -6 & 2 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix} \implies -3x_1 + x_2 = 0 \implies \mathbf{x}_2 = \begin{bmatrix} 1 \\ 3 \end{bmatrix}$$

The matrix $X = \begin{bmatrix} 1 & 1 \\ 2 & 3 \end{bmatrix}$ would diagonalize $A$.

---

## Summary of Lesson 9
*   **Eigenvectors** are directions where the matrix action is simple scaling.
*   **Eigenvalues** are the scaling factors, found via $\det(A - \lambda I) = 0$.
*   **Diagonalization ($A = X\Lambda X^{-1}$)** decouples the matrix into independent components.
*   A matrix is **diagonalizable** if it has a full set of $n$ independent eigenvectors. *Note: This is always possible if all eigenvalues are distinct.*
