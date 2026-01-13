# Lesson 14: Linear Algebra in Optimisation

In previous lessons, we focused on solving $Ax=b$. But in the real world, we often face a different challenge: we want to find the **best** $x$ among many possible solutions, or the "least bad" $x$ when no perfect solution exists. This is the realm of **Optimisation**. Whether we are training a neural network or managing a financial portfolio, we are essentially trying to minimise a cost function (often a squared error) subject to certain constraints.

---

## 14.1 The Geometry of Minimisation (Gradient and Minimum)

The simplest optimisation problem in linear algebra is finding the shortest vector $\mathbf{x}$ that satisfies the equation $A\mathbf{x} = \mathbf{b}$. 

For a multivariable function $F(x_1, \dots, x_n)$, the **gradient** $\nabla F$ is a vector of partial derivatives:
$$\nabla F = \left( \frac{\partial F}{\partial x_1}, \dots, \frac{\partial F}{\partial x_n} \right)$$
At a minimum (or maximum) of a smooth function, the gradient must be the zero vector: $\nabla F = \mathbf{0}$. 

In linear algebra, we often minimise the **squared norm** (the energy):
$$F(\mathbf{x}) = \|\mathbf{x}\|^2 = x_1^2 + x_2^2 + \dots + x_n^2$$
The gradient is simply $\nabla F = 2\mathbf{x}$. The only way for $2\mathbf{x} = \mathbf{0}$ is if $\mathbf{x} = \mathbf{0}$, which is the trivial minimum at the origin. However, the problem becomes interesting when we add **constraints**.

---

## 14.2 Lagrange Multipliers

How do we minimise $F(\mathbf{x})$ subject to a constraint $g(\mathbf{x}) = 0$? 
Geometrically, the minimum occurs at the point where the level set of $F$ is tangent to the constraint surface $g$. This means their gradients must be parallel.

**The Lagrangian Function:**
To solve this, we introduce a new variable $\lambda$ (the Lagrange Multiplier) and define:
$$L(\mathbf{x}, \lambda) = F(\mathbf{x}) - \lambda(g(\mathbf{x}))$$
We then find where all partial derivatives of $L$ are zero:
1. $\frac{\partial L}{\partial \mathbf{x}} = 0 \implies \nabla F = \lambda \nabla g$
2. $\frac{\partial L}{\partial \lambda} = 0 \implies g(\mathbf{x}) = 0$ (The constraint itself)

---

## 14.3 Minimising $\|\mathbf{x}\|^2$ subject to $A\mathbf{x} = \mathbf{b}$

Suppose $A$ is a short, wide matrix ($m < n$). The system $A\mathbf{x} = \mathbf{b}$ has infinitely many solutions. We want the one with the **minimum length**.

**Using the Row Space Logic:**
From Lesson 6, we know that every $\mathbf{x}$ can be split into $\mathbf{x}_r$ (row space) and $\mathbf{x}_n$ (nullspace). 
* Any solution $\mathbf{x}$ to $A\mathbf{x}=\mathbf{b}$ has the same row space component $\mathbf{x}_r$.
* Adding a nullspace component $\mathbf{x}_n$ makes the vector longer: $\|\mathbf{x}_r + \mathbf{x}_n\|^2 = \|\mathbf{x}_r\|^2 + \|\mathbf{x}_n\|^2$.
* Therefore, the **shortest solution** must have zero nullspace component. **The optimal $\mathbf{x}$ lies entirely in the row space $C(A^T)$.**

**The Solution Formula:**
Since $\mathbf{x}$ is in the row space, $\mathbf{x} = A^T \mathbf{y}$ for some vector $\mathbf{y}$. Substituting this into $A\mathbf{x} = \mathbf{b}$:
$$A(A^T \mathbf{y}) = \mathbf{b} \implies (AA^T) \mathbf{y} = \mathbf{b}$$
Solving for $\mathbf{y}$ and then $\mathbf{x}$:
$$\mathbf{x}_{\text{min}} = A^T (AA^T)^{-1} \mathbf{b}$$
This is the "underdetermined" counterpart to the Least Squares formula from Lesson 7.

---

## 14.4 Dual Problems and Linear Programming

In more complex optimisation, like **Linear Programming**, we minimise a linear function $c^T \mathbf{x}$ subject to $A\mathbf{x} = \mathbf{b}$ and $\mathbf{x} \geq 0$. 
Every "Primal" problem has a "Dual" problem involving the Lagrange multipliers $\mathbf{y}$. 
* **Primal:** Minimise cost.
* **Dual:** Maximise the value of the constraints.
At the optimum, the minimum of the primal equals the maximum of the dual. This is the **Strong Duality Theorem**, a cornerstone of economic theory and resource allocation.

---

## Practice Problem: Minimum Norm with a Constraint

**Problem:**
Minimise the squared norm $F(x_1, x_2) = x_1^2 + x_2^2$ subject to the linear constraint $x_1 + 3x_2 = 10$.

1. Solve using the Lagrange Multiplier method.
2. Solve using the Row Space formula $\mathbf{x} = A^T(AA^T)^{-1}b$.
3. Verify the results match.

### Solution:

**Step 1: Lagrange Multipliers.**
The constraint is $g(x_1, x_2) = x_1 + 3x_2 - 10 = 0$.
$$L = x_1^2 + x_2^2 - \lambda(x_1 + 3x_2 - 10)$$
Take partial derivatives:
* $\frac{\partial L}{\partial x_1} = 2x_1 - \lambda = 0 \implies x_1 = \lambda/2$
* $\frac{\partial L}{\partial x_2} = 2x_2 - 3\lambda = 0 \implies x_2 = 3\lambda/2$
Substitute into the constraint:
$(\lambda/2) + 3(3\lambda/2) = 10$
$0.5\lambda + 4.5\lambda = 10 \implies 5\lambda = 10 \implies \mathbf{\lambda = 2}$.
Thus, $x_1 = 2/2 = 1$ and $x_2 = 3(2)/2 = 3$.
**Optimal solution: $\mathbf{x} = \begin{bmatrix} 1 \\ 3 \end{bmatrix}$.**

**Step 2: Row Space Formula.**
Here, $A = \begin{bmatrix} 1 & 3 \end{bmatrix}$ and $b = 10$.
1. Compute $AA^T$:
   $$\begin{bmatrix} 1 & 3 \end{bmatrix} \begin{bmatrix} 1 \\ 3 \end{bmatrix} = [1 + 9] = [10]$$
2. Compute $(AA^T)^{-1}b$:
   $$[10]^{-1} [10] = [1]$$
3. Compute $\mathbf{x} = A^T(AA^T)^{-1}b$:
   $$\mathbf{x} = \begin{bmatrix} 1 \\ 3 \end{bmatrix} [1] = \begin{bmatrix} 1 \\ 3 \end{bmatrix}$$

**Step 3: Verification.**
Both methods yield $\mathbf{x} = (1, 3)$. 
The length squared is $1^2 + 3^2 = 10$. 
Any other point on the line, like $(10, 0)$, would have a much larger norm ($10^2 = 100$). The vector $(1, 3)$ is the unique point on the line closest to the origin.

---

## Summary of Lesson 14
*   **Optimisation** is the search for a vector that minimises a function while obeying constraints.
*   **Lagrange Multipliers** ($\lambda$) convert a constrained problem into an unconstrained one by aligning gradients.
*   The **Shortest Solution** to $A\mathbf{x}=\mathbf{b}$ is always the one that lies in the **Row Space** of $A$.
*   The formula $\mathbf{x} = A^T(AA^T)^{-1}\mathbf{b}$ gives the minimum norm solution for underdetermined systems.
*   **Duality** links the variables $\mathbf{x}$ to the multipliers $\mathbf{y}$, providing two ways to view the same optimal state.
