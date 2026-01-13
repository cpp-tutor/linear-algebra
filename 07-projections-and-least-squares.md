# Lesson 7: Projections and Least Squares

In the real world, we often encounter more equations than variables. This happens when we take many measurements to determine a few physical constants. Usually, these measurements contain noise, meaning the system $Ax=b$ has no solution&mdash;the vector $b$ does not lie in the column space of $A$. In this lesson, we learn how to find the "best possible" solution by projecting $b$ onto the column space. This is the foundation of **Linear Regression** and the **Method of Least Squares**.

---

## 7.1 Projection Onto a Line

Before projecting onto a high-dimensional subspace, we consider the simplest case: projecting a vector $\mathbf{b}$ onto the line spanned by a vector $\mathbf{a}$.

We want to find a point $\mathbf{p}$ on the line that is as close as possible to $\mathbf{b}$. Since $\mathbf{p}$ is on the line, it must be some multiple of $\mathbf{a}$: $\mathbf{p} = \hat{x}\mathbf{a}$.

The error vector $\mathbf{e} = \mathbf{b} - \mathbf{p}$ must be perpendicular to the line (and thus to $\mathbf{a}$). Using the dot product:
$$\mathbf{a}^T (\mathbf{b} - \hat{x}\mathbf{a}) = 0$$
$$\mathbf{a}^T\mathbf{b} - \hat{x}\mathbf{a}^T\mathbf{a} = 0$$
Solving for $\hat{x}$ gives the projection coordinate:
$$\hat{x} = \frac{\mathbf{a}^T\mathbf{b}}{\mathbf{a}^T\mathbf{a}}$$
The projection vector is $\mathbf{p} = \mathbf{a}\hat{x} = \mathbf{a}\frac{\mathbf{a}^T\mathbf{b}}{\mathbf{a}^T\mathbf{a}}$.

---

## 7.2 Projection Onto a Subspace

Now we generalize. Suppose $A$ is an $m \times n$ matrix with independent columns. We want to find the combination of columns $\mathbf{p} = A\mathbf{\hat{x}}$ that is closest to $\mathbf{b}$.

**The Orthogonality Condition:**
The error vector $\mathbf{e} = \mathbf{b} - A\mathbf{\hat{x}}$ must be perpendicular to the column space $C(A)$. This means $\mathbf{e}$ must be perpendicular to every column of $A$:
$$A^T(\mathbf{b} - A\mathbf{\hat{x}}) = 0$$

### 7.2.1 The Normal Equations
Rearranging the orthogonality condition gives the most important equation in this lesson:
$$A^TA\mathbf{\hat{x}} = A^T\mathbf{b}$$
These are called the **Normal Equations**. If the columns of $A$ are independent, then $A^TA$ is a symmetric, invertible $n \times n$ matrix. We can solve for $\mathbf{\hat{x}}$:
$$\mathbf{\hat{x}} = (A^TA)^{-1}A^T\mathbf{b}$$

### 7.2.2 The Projection Matrix
The projection $\mathbf{p}$ is $A\mathbf{\hat{x}}$. Therefore:
$$\mathbf{p} = A(A^TA)^{-1}A^T\mathbf{b}$$
We define the **Projection Matrix $P$** as:
$$P = A(A^TA)^{-1}A^T$$
$P$ is a matrix such that $P\mathbf{b} = \mathbf{p}$. It has two remarkable properties:
1. **Symmetric:** $P^T = P$.
2. **Idempotent:** $P^2 = P$ (Projecting a second time doesn't change anything).

---

## 7.3 Orthonormal Bases and Gram-Schmidt

Projection becomes trivial if the columns of the matrix are **orthonormal** (perpendicular and of unit length). Let $Q$ be a matrix with orthonormal columns. Then $Q^TQ = I$.

The Normal Equations simplify to:
$$\mathbf{\hat{x}} = Q^T\mathbf{b}$$
And the projection matrix becomes:
$$P = QQ^T$$
The **Gram-Schmidt process** is the algorithm used to take a set of independent columns $A$ and turn them into orthonormal columns $Q$. This results in the factorisation **$A = QR$**, where $R$ is upper triangular.

---

## Practice Problem: Least Squares Line Fitting

**Problem:**
Find the "best fit" line $b = C + Dt$ for the following three data points:
$(t, b) = (1, 1), (2, 2), (3, 2)$.

1. Set up the system $Ax = b$ that would exist if the line passed through all points.
2. Construct and solve the Normal Equations $A^TA\mathbf{\hat{x}} = A^T\mathbf{b}$.
3. Write the equation of the resulting line.

### Solution:

**Step 1: Set up the system.**
We want $C + Dt = b$ for each point:
$t=1: C + D(1) = 1$
$t=2: C + D(2) = 2$
$t=3: C + D(3) = 2$

In matrix form $A\mathbf{x} = \mathbf{b}$ where $\mathbf{x} = \begin{bmatrix} C \\ D \end{bmatrix}$:
$$\begin{bmatrix} 1 & 1 \\ 1 & 2 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} C \\ D \end{bmatrix} = \begin{bmatrix} 1 \\ 2 \\ 2 \end{bmatrix}$$
This system is overdetermined (3 equations, 2 unknowns) and has no solution.

**Step 2: Solve the Normal Equations.**
First, compute $A^TA$:
$$A^TA = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 2 & 3 \end{bmatrix} \begin{bmatrix} 1 & 1 \\ 1 & 2 \\ 1 & 3 \end{bmatrix} = \begin{bmatrix} 3 & 6 \\ 6 & 14 \end{bmatrix}$$
Next, compute $A^T\mathbf{b}$:
$$A^T\mathbf{b} = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 2 & 3 \end{bmatrix} \begin{bmatrix} 1 \\ 2 \\ 2 \end{bmatrix} = \begin{bmatrix} 5 \\ 11 \end{bmatrix}$$
Now solve $\begin{bmatrix} 3 & 6 \\ 6 & 14 \end{bmatrix} \begin{bmatrix} \hat{C} \\ \hat{D} \end{bmatrix} = \begin{bmatrix} 5 \\ 11 \end{bmatrix}$:
From Row 1: $3\hat{C} + 6\hat{D} = 5 \implies \hat{C} = \frac{5 - 6\hat{D}}{3}$.
Substitute into Row 2: $6(\frac{5 - 6\hat{D}}{3}) + 14\hat{D} = 11$
$2(5 - 6\hat{D}) + 14\hat{D} = 11 \implies 10 - 12\hat{D} + 14\hat{D} = 11$
$2\hat{D} = 1 \implies \mathbf{\hat{D} = 0.5}$
Substitute $\hat{D}$ back: $\hat{C} = \frac{5 - 3}{3} \implies \mathbf{\hat{C} = 2/3 \approx 0.667}$

**Step 3: The Best Fit Line.**
The least squares regression line is:
$$b = \frac{2}{3} + \frac{1}{2}t$$

---

## Summary of Lesson 7
*   **Least Squares** finds the $\mathbf{\hat{x}}$ that minimizes the squared error $\|\mathbf{b} - A\mathbf{x}\|^2$.
*   The **Normal Equations $A^TA\mathbf{\hat{x}} = A^T\mathbf{b}$** are the standard tool for solving overdetermined systems.
*   The **Projection Matrix $P = A(A^TA)^{-1}A^T$** maps any vector onto the column space of $A$.
*   The **Gram-Schmidt process ($A=QR$)** simplifies projections by creating an orthonormal basis.
