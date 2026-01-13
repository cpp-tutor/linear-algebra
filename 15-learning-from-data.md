# Lesson 15: Learning from Data

In this final lesson, we bridge the gap between classical linear algebra and the modern frontier of **Data Science** and **Deep Learning**. In previous lessons, matrices were often given to us. In "Learning from Data," the goal is to *find* the right matrix (or weights) that best describes a dataset. This process relies on two pillars: **Statistics** (to describe the data) and **Piecewise Linear Functions** (to model complex relationships).

---

## 15.1 The Statistics of a Vector

When we look at a vector $\mathbf{x} = (x_1, \dots, x_n)$ as a collection of $n$ samples, we use two primary numbers to summarize it.

### 15.1.1 The Sample Mean ($\bar{x}$)
The mean is the average value. It is the "center of gravity" of the data.
$$\bar{x} = \frac{x_1 + x_2 + \dots + x_n}{n}$$
In vector notation, if $\mathbf{1}$ is the "ones vector" $(1, 1, \dots, 1)$, then $\bar{x} = \frac{\mathbf{x} \cdot \mathbf{1}}{n}$.

### 15.1.2 The Centered Vector ($\mathbf{e}$)
To understand the spread of data, we subtract the mean from every component. This results in the **centered vector** $\mathbf{e}$:
$$\mathbf{e} = \mathbf{x} - \bar{x}\mathbf{1} = \begin{bmatrix} x_1 - \bar{x} \\ \vdots \\ x_n - \bar{x} \end{bmatrix}$$
*Property:* The sum of the components of a centered vector is always zero ($\mathbf{e} \cdot \mathbf{1} = 0$).

### 15.1.3 Sample Variance ($s^2$) and Standard Deviation ($s$)
The variance measures the average squared distance from the mean. It is essentially the squared length of the centered vector, divided by $n-1$:
$$s^2 = \frac{\|\mathbf{e}\|^2}{n-1} = \frac{(x_1-\bar{x})^2 + \dots + (x_n-\bar{x})^2}{n-1}$$
The **Standard Deviation** is the square root $s = \sqrt{s^2}$. It has the same units as the original data.

---

## 15.2 Covariance and Correlation

When we have two vectors $\mathbf{x}$ and $\mathbf{y}$ (e.g., study hours and test scores), we want to know if they move together.

**Sample Covariance ($s_{xy}$):**
$$s_{xy} = \frac{\mathbf{e}_x \cdot \mathbf{e}_y}{n-1}$$
If $s_{xy} > 0$, the variables tend to increase together. If $s_{xy} < 0$, one increases as the other decreases.

**Sample Correlation ($\rho$):**
This is the "normalized" version of covariance, representing the cosine of the angle $\theta$ between the centered vectors $\mathbf{e}_x$ and $\mathbf{e}_y$:
$$\rho = \frac{s_{xy}}{s_x s_y} = \cos \theta$$
*   $\rho = 1$: Perfect linear relationship.
*   $\rho = 0$: No linear relationship (the centered vectors are orthogonal).
*   $\rho = -1$: Perfect inverse relationship.

---

## 15.3 Deep Learning: Piecewise Linear Functions

Deep learning (Neural Networks) is often viewed as a "black box," but at its core, it is a sequence of matrix multiplications followed by simple non-linear steps.

### 15.3.1 The Architecture
A simple neural network layer computes:
$$\mathbf{y} = F(A\mathbf{x} + \mathbf{b})$$
1.  **$A\mathbf{x} + \mathbf{b}$:** A linear transformation (matrix multiplication plus a shift called "bias").
2.  **$F$ (Activation Function):** The most common choice is the **ReLU** (Rectified Linear Unit).

### 15.3.2 ReLU: $\max(0, v)$
The ReLU function is defined as:
$$F(v) = \begin{cases} v & \text{if } v > 0 \\ 0 & \text{if } v \leq 0 \end{cases}$$
By combining many linear functions with ReLUs, we create a **Piecewise Linear Function**. Even though each piece is a flat plane, with enough pieces (neurons), the network can approximate any continuous curved function. This is the "Universal Approximation Theorem."

---

## 15.4 Learning as Optimization

The "Learning" in Deep Learning is the process of finding the entries of the matrices $A_1, A_2, \dots$ that minimize the error between the network's output and the true data.

We use **Gradient Descent**:
$$\mathbf{A}_{\text{new}} = \mathbf{A}_{\text{old}} - \eta \frac{\partial \text{Loss}}{\partial \mathbf{A}}$$
Linear Algebra provides the "Backpropagation" algorithm, which is a clever use of the **Chain Rule** from calculus to compute these gradients across many layers of matrices.

---

## Practice Problem: Calculating Sample Variance

**Problem:**
A small dataset contains the following five values: $\{2, 4, 6, 8, 10\}$.
1. Calculate the sample mean $\bar{x}$.
2. Find the centered vector $\mathbf{e}$.
3. Calculate the sample variance $s^2$.
4. Calculate the standard deviation $s$.

### Solution:

**Step 1: Calculate the mean.**
$$\bar{x} = \frac{2 + 4 + 6 + 8 + 10}{5} = \frac{30}{5} = \mathbf{6}$$

**Step 2: Find the centered vector $\mathbf{e}$.**
Subtract the mean (6) from each value:
$e_1 = 2 - 6 = -4$
$e_2 = 4 - 6 = -2$
$e_3 = 6 - 6 = 0$
$e_4 = 8 - 6 = 2$
$e_5 = 10 - 6 = 4$
$$\mathbf{e} = \begin{bmatrix} -4 \\ -2 \\ 0 \\ 2 \\ 4 \end{bmatrix}$$
*(Check: $-4 - 2 + 0 + 2 + 4 = 0$. Correct.)*

**Step 3: Calculate the sample variance $s^2$.**
Square the components of $\mathbf{e}$ and sum them:
$$\|\mathbf{e}\|^2 = (-4)^2 + (-2)^2 + 0^2 + 2^2 + 4^2$$
$$\|\mathbf{e}\|^2 = 16 + 4 + 0 + 4 + 16 = 40$$
For sample variance, divide by $n-1 = 4$:
$$s^2 = \frac{40}{4} = \mathbf{10}$$

**Step 4: Calculate the standard deviation $s$.**
$$s = \sqrt{10} \approx \mathbf{3.16}$$

---

## Summary of Lesson 15
*   **Mean and Variance** describe the center and spread of a vector of data.
*   **Correlation** is the cosine of the angle between centered vectors.
*   **Deep Learning** uses layers of matrix multiplication ($A\mathbf{x} + \mathbf{b}$).
*   **ReLU** introduces non-linearity, allowing networks to form **Piecewise Linear** approximations of complex data.
*   **Linear Algebra** is the language that allows computers to process millions of data points and optimize complex models via gradient descent.
