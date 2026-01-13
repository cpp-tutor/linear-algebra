# Lesson 1: Vectors and Linear Combinations

The heart of linear algebra is rooted in two fundamental operations: **vector addition** and **scalar multiplication**. In this introductory lesson, we move beyond the simple arrows of high school geometry to define vectors as the building blocks of $n$-dimensional space. By combining these operations, we arrive at the concept of a **linear combination**, the most important construction in the study of linear systems.

---

## 1.1 Vectors in $n$-Dimensional Space

A vector in $\mathbb{R}^n$ is an ordered list of $n$ real numbers. We typically represent a vector as a column:

$$\mathbf{v} = \begin{bmatrix} v_1 \\ v_2 \\ \vdots \\ v_n \end{bmatrix}$$

The set of all such vectors with $n$ components forms the vector space $\mathbb{R}^n$ (read as "R-n"). 
*   In $\mathbb{R}^2$, a vector $\mathbf{v} = (v_1, v_2)$ corresponds to a point in the xy-plane. 
*   In $\mathbb{R}^3$, a vector $\mathbf{v} = (v_1, v_2, v_3)$ corresponds to a point in three-dimensional space.
*   In $\mathbb{R}^n$, while we cannot easily visualize it, the algebraic rules remain identical.

### 1.1.1 Vector Addition
The sum of two vectors $\mathbf{v}$ and $\mathbf{w}$ is found by adding their corresponding components. This is only possible if $\mathbf{v}$ and $\mathbf{w}$ have the same number of components.

**Definition:** If $\mathbf{v} = \begin{bmatrix} v_1 \\ v_2 \end{bmatrix}$ and $\mathbf{w} = \begin{bmatrix} w_1 \\ w_2 \end{bmatrix}$, then $\mathbf{v} + \mathbf{w} = \begin{bmatrix} v_1 + w_1 \\ v_2 + w_2 \end{bmatrix}$.

**Geometric Interpretation:** Vector addition follows the **Parallelogram Law**. If you place the tail of $\mathbf{w}$ at the head of $\mathbf{v}$, the vector $\mathbf{v}+\mathbf{w}$ is the arrow from the start of $\mathbf{v}$ to the end of $\mathbf{w}$.

### 1.1.2 Scalar Multiplication
A "scalar" is simply a real number (e.g., $c = 2$ or $c = -1$). Multiplying a vector $\mathbf{v}$ by a scalar $c$ results in a vector where every component is multiplied by $c$.

**Definition:** $c\mathbf{v} = \begin{bmatrix} cv_1 \\ cv_2 \\ \vdots \\ cv_n \end{bmatrix}$.

**Geometric Interpretation:** 
*   If $c > 1$, the vector is stretched.
*   If $0 < c < 1$, the vector is shrunk.
*   If $c < 0$, the vector reverses direction.

---

## 1.2 Linear Combinations

The most significant concept in this lesson is the **linear combination**. When we combine addition and scalar multiplication, we can create new vectors from a set of existing vectors.

**Definition:** Given vectors $\mathbf{v}$ and $\mathbf{w}$ and scalars $c$ and $d$, the sum $c\mathbf{v} + d\mathbf{w}$ is a linear combination of $\mathbf{v}$ and $\mathbf{w}$.

By varying $c$ and $d$, we can reach different points in space. 
1.  **A single vector:** All combinations $c\mathbf{v}$ form a **line** through the origin (unless $\mathbf{v} = \mathbf{0}$).
2.  **Two vectors:** All combinations $c\mathbf{v} + d\mathbf{w}$ typically form a **plane** through the origin.
3.  **Three vectors:** All combinations $c\mathbf{u} + d\mathbf{v} + e\mathbf{w}$ typically fill **three-dimensional space** $\mathbb{R}^3$.

*Note: we use the word "typically" because if $\mathbf{w}$ lies on the same line as $\mathbf{v}$, their combinations will only form a line, not a plane.*

---

## 1.3 The Concept of Span

We use the word **Span** to describe the "reach" of a set of vectors.

**Theorem:** The span of a set of vectors $\{\mathbf{v}_1, \dots, \mathbf{v}_k\}$ is the set of all possible linear combinations:
$$\text{Span}(\mathbf{v}_1, \dots, \mathbf{v}_k) = \{ c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \dots + c_k\mathbf{v}_k \mid c_i \in \mathbb{R} \}$$

In the language of geometry:
*   The span of one non-zero vector is a line.
*   The span of two non-collinear vectors is a plane.
*   The span of $n$ independent vectors in $\mathbb{R}^n$ is the entire space $\mathbb{R}^n$.

---

## 1.4 Lengths and Dot Products

To calculate the geometry of these vectors (like the perimeter of a triangle), we need a way to measure length.

**The Dot Product:** The dot product of $\mathbf{u} = (u_1, u_2)$ and $\mathbf{v} = (v_1, v_2)$ is:
$$\mathbf{u} \cdot \mathbf{v} = u_1v_1 + u_2v_2$$

**The Length (Norm):** The length of a vector, denoted by $\|\mathbf{v}\|$, is the square root of the dot product of the vector with itself:
$$\|\mathbf{v}\| = \sqrt{\mathbf{v} \cdot \mathbf{v}} = \sqrt{v_1^2 + v_2^2 + \dots + v_n^2}$$
This is simply the Pythagorean Theorem generalized to $n$ dimensions.

---

## Practice Problem: The Geometry of Vectors

**Problem:** 
Consider two vectors in $\mathbb{R}^2$:
$$\mathbf{u} = \begin{bmatrix} 5 \\ 0 \end{bmatrix} \quad \text{and} \quad \mathbf{v} = \begin{bmatrix} -5 \\ 12 \end{bmatrix}$$
1. Find the sum $\mathbf{w} = \mathbf{u} + \mathbf{v}$.
2. Calculate the lengths of $\mathbf{u}$, $\mathbf{v}$, and $\mathbf{w}$.
3. Interpret these vectors as the sides of a triangle. Does the triangle inequality $\|\mathbf{w}\| \leq \|\mathbf{u}\| + \|\mathbf{v}\|$ hold?

### Solution:

**Step 1: Calculate the sum.**
$$\mathbf{w} = \mathbf{u} + \mathbf{v} = \begin{bmatrix} 5 \\ 0 \end{bmatrix} + \begin{bmatrix} -5 \\ 12 \end{bmatrix} = \begin{bmatrix} 5 + (-5) \\ 0 + 12 \end{bmatrix} = \begin{bmatrix} 0 \\ 12 \end{bmatrix}$$

**Step 2: Calculate the lengths.**
*   **Length of $\mathbf{u}$:**
    $\|\mathbf{u}\| = \sqrt{5^2 + 0^2} = \sqrt{25} = 5$
*   **Length of $\mathbf{v}$:**
    $\|\mathbf{v}\| = \sqrt{(-5)^2 + 12^2} = \sqrt{25 + 144} = \sqrt{169} = 13$
*   **Length of $\mathbf{w}$:**
    $\|\mathbf{w}\| = \sqrt{0^2 + 12^2} = \sqrt{144} = 12$

**Step 3: Triangle Interpretation.**
The vectors $\mathbf{u}$ and $\mathbf{v}$ can be viewed as two sides of a triangle. The sum $\mathbf{w} = \mathbf{u} + \mathbf{v}$ represents the third side (closing the triangle from the origin).

The **Triangle Inequality** states that the length of one side must be less than or equal to the sum of the lengths of the other two sides:
$$\|\mathbf{w}\| \leq \|\mathbf{u}\| + \|\mathbf{v}\|$$
$$12 \leq 5 + 13$$
$$12 \leq 18$$
This is true. The triangle has side lengths 5, 13, and 12. Interestingly, because $5^2 + 12^2 = 13^2$, this is a right-angled triangle, though the "hypotenuse" here is actually $\mathbf{v}$, not the sum $\mathbf{w}$.

---

## Summary of Lesson 1
*   **Vectors** are lists of numbers; they can be added and scaled.
*   A **linear combination** $c\mathbf{v} + d\mathbf{w}$ is the basic operation of linear algebra.
*   The **Span** is the set of all possible combinations, representing the space reachable by the vectors.
*   The **length** of a vector is calculated using the square root of the sum of the squares of its components.
