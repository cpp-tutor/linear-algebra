# Lesson 12: Applications of SVD&mdash;PCA and Compression

In Lesson 11, we mastered the Singular Value Decomposition (SVD), which factors any matrix $A$ into $U \Sigma V^T$. While the SVD is a mathematical masterpiece, its true power lies in its applications to data science and engineering. In this lesson, we explore how to use the SVD to "simplify" a matrix by extracting its most important features. This leads us to **Low-Rank Approximation** (used in image compression) and **Principal Component Analysis (PCA)** (the standard tool for high-dimensional data analysis).

---

## 12.1 The Geometry of Information: Sum of Rank-1 Matrices

The SVD formula $A = U \Sigma V^T$ can be rewritten as a sum of individual matrices:
$$A = \sigma_1 \mathbf{u}_1 \mathbf{v}_1^T + \sigma_2 \mathbf{u}_2 \mathbf{v}_2^T + \dots + \sigma_r \mathbf{u}_r \mathbf{v}_r^T$$

Each term $\mathbf{u}_i \mathbf{v}_i^T$ is a **rank-1 matrix**. These terms are ordered by the size of the singular values $\sigma_i$. Because $\sigma_1 \geq \sigma_2 \geq \dots$, the first terms in the sum contain the most "information" (the greatest variance) about the matrix.

---

## 12.2 Low-Rank Approximation and Compression

If we want to compress an image represented by a large matrix $A$, we don't need all $r$ terms. We can keep only the first $k$ terms (where $k < r$):
$$A_k = \sum_{i=1}^k \sigma_i \mathbf{u}_1 \mathbf{v}_1^T$$

**The Eckart-Young Theorem:**
The matrix $A_k$ is the **best possible** rank-$k$ approximation of $A$. In other words, $A_k$ is the matrix of rank $k$ that minimizes the error $\|A - A_k\|$.

*   **Application in Images:** If $A$ is a $1000 \times 1000$ grayscale image, it has $1,000,000$ pixels. If we store the first 50 singular values and their corresponding vectors, we only need to store $50 \times (1000 + 1000 + 1)$ values. This reduces storage by $90\%$ while retaining the essential visual features.

---

## 12.3 Principal Component Analysis (PCA)

PCA is the application of SVD to statistics. Suppose we have a data matrix $X$ where each column is an observation and each row is a variable (e.g., height, weight, age).

### 12.3.1 Step 1: Centering the Data
Before applying SVD, we must subtract the average of each row from every entry in that row. This ensures the data is "centered" at the origin. Let the centered matrix be $A$.

### 12.3.2 Step 2: The Sample Covariance Matrix
The sample covariance matrix $S$ measures how the variables change together:
$$S = \frac{AA^T}{n-1}$$
*   The diagonal entries $s_{ii}$ are the **variances** of each variable.
*   The off-diagonal entries $s_{ij}$ are the **covariances**.

### 12.3.3 Step 3: Finding the Principal Components
Since $S$ is proportional to $AA^T$, its eigenvectors are the columns of $U$ from the SVD of $A$. 
*   **The first Principal Component ($\mathbf{u}_1$):** The direction in which the data has the greatest variance.
*   **The second Principal Component ($\mathbf{u}_2$):** The direction perpendicular to $\mathbf{u}_1$ with the next highest variance.

PCA allows us to reduce a dataset with 100 variables down to 2 or 3 principal components while losing very little information.

---

## Practice Problem: PCA on a 2D Dataset

**Problem:**
Consider a dataset with three points in $\mathbb{R}^2$: $(1, 2), (2, 4), \text{and } (3, 6)$.
1. Center the data.
2. Construct the $2 \times 2$ sample covariance matrix $S$.
3. Find the first Principal Component (the primary axis of the data).

### Solution:

**Step 1: Center the Data.**
*   Calculate the mean of $x$-coordinates: $(1+2+3)/3 = 2$.
*   Calculate the mean of $y$-coordinates: $(2+4+6)/3 = 4$.
Subtract the mean from each point:
Points: $(1-2, 2-4) = (-1, -2)$; $(2-2, 4-4) = (0, 0)$; $(3-2, 6-4) = (1, 2)$.

The centered data matrix $A$ is:
$$A = \begin{bmatrix} -1 & 0 & 1 \\ -2 & 0 & 2 \end{bmatrix}$$

**Step 2: Construct the Covariance Matrix $S$.**
Using $n=3$, so $n-1 = 2$:
$$S = \frac{1}{2} AA^T = \frac{1}{2} \begin{bmatrix} -1 & 0 & 1 \\ -2 & 0 & 2 \end{bmatrix} \begin{bmatrix} -1 & -2 \\ 0 & 0 \\ 1 & 2 \end{bmatrix}$$
$$S = \frac{1}{2} \begin{bmatrix} 2 & 4 \\ 4 & 8 \end{bmatrix} = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$$

**Step 3: Find the First Principal Component.**
We find the eigenvalues of $S = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$:
$\det(S - \lambda I) = (1-\lambda)(4-\lambda) - 4 = 0$
$\lambda^2 - 5\lambda + 4 - 4 = 0 \implies \lambda^2 - 5\lambda = 0$
Eigenvalues: $\lambda_1 = 5, \lambda_2 = 0$.

The first Principal Component corresponds to $\lambda_1 = 5$:
$(S - 5I)\mathbf{u}_1 = \begin{bmatrix} -4 & 2 \\ 2 & -1 \end{bmatrix} \begin{bmatrix} u_x \\ u_y \end{bmatrix} = 0 \implies 2u_x = u_y$
The first Principal Component is $\mathbf{u}_1 = \frac{1}{\sqrt{5}} \begin{bmatrix} 1 \\ 2 \end{bmatrix}$.

**Interpretation:**
The data points $(1,2), (2,4), (3,6)$ all lie exactly on the line $y=2x$. Therefore, the variance is entirely concentrated in the direction of the vector $(1, 2)$. The second eigenvalue is 0 because there is zero variance perpendicular to that line.

---

## Summary of Lesson 12
*   **Low-Rank Approximation** $A_k$ keeps only the $k$ largest singular values to compress data.
*   **The Eckart-Young Theorem** proves that SVD provides the mathematically "best" compression.
*   **PCA** identifies the directions of maximum variance in a dataset.
*   The **Principal Components** are the eigenvectors of the covariance matrix $S = AA^T/(n-1)$.
*   By projecting data onto the first few principal components, we can visualize high-dimensional data in 2D or 3D.
