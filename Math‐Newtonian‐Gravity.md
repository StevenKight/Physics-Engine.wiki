# Newtonian Gravity

This section outlines the classical Newtonian model for gravitational force, which forms the basis for gravitational interactions in the engine.

## Gravitational Force Scalar Equation

> **Note:** This force must be computed for every unique pair of bodies in the system. A naive implementation will result in a time complexity of approximately $O(N^2)$ at best, where $N$ is the number of bodies in the simulation.

$$
F_{12} = G \frac{m_1 m_2}{r^2}
$$

Where:
- $F_{12}$ is the gravitational force exerted on body 1 by body 2.
- $G$ is the _gravitational constant_.
- $m_1$, $m_2$ are the masses of the two bodies.
- $r$ is the scalar distance between the centers of mass of the bodies.

By Newton's third law, the force on body 2 from body 1 is equal in magnitude and opposite in direction to $F_{12}$.

#### Distance Calculation

The scalar distance $r$ between two bodies is calculated from their positions in 3 dimensional space:

$$
r = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2 + (z_2 - z_1)^2}
$$

Where:
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of body $n$.
- This is the _Euclidean_ distance between the positions of the two bodies.

#### Scalar Final Form

Substituting the distance equation directly into the force equation:

$$
F_{12} = G \frac{m_1 m_2}{(x_2 - x_1)^2 + (y_2 - y_1)^2 + (z_2 - z_1)^2}
$$

Where:
- $F_{12}$ is the gravitational force exerted on body 1 by body 2.
- $G$ is the _gravitational constant_.
- $m_1$, $m_2$ are the masses of the two bodies.
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of body $n$.

#### Multi-Body Case

In the case of more than two bodies, to calculate the net force on a single body, a computation must be done for the force between that body and every other body, then all resulting forces summed:

$$
F_n = \sum_{k=1}^{N} (1 - \delta_{nk}) \cdot G \frac{m_n m_k}{(x_k - x_n)^2 + (y_k - y_n)^2 + (z_k - z_n)^2}
$$

Where:
- $F_{n}$ is the gravitational force exerted on body $n$.
- $G$ is the _gravitational constant_.
- $m_n$, $m_k$ are the masses of bodies $n$ and $k$.
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of body $n$.
- $\delta_{nk}$ is the Kronecker delta, equal to $1$ if $n = k$ and $0$ otherwise — this zeroes out the self-interaction term.

### Matrix Derivations

If instead of $m_n m_k$ we regard $m_n$ as a column vector with a shape of $N \times 1$, where $N$ is the number of bodies, that contains the masses of all desired bodies and $m_k = m_n^T$, and we regard $r$ as an $N \times N$ matrix of the distance between each body's center of mass, such that the diagonal will be 0, then the equation can be simplified using matrix multiplication to:

$$
F_{N \times N} = G \left( (m_n \times m_n^T) \oslash r^2 \right) \odot (J - I)
$$

Where:
- $F_{N \times N}$ is an $N \times N$ matrix with the forces between each body and each other body.
- $G$ is the gravitational constant.
- $m_n$ is a $N \times 1$ column vector containing the mass of each body.
- $r$ is a $N \times N$ matrix of the distance between each body's center of mass and each other body's center of mass.
- $J$ is the $N \times N$ all-ones matrix.
- $I$ is the $N \times N$ identity matrix.
- $(J - I)$ zeros out the diagonal, eliminating self-interaction terms.

The force on an individual body can then be found by summing its row:

$$
F(i) = \sum_{j=1}^{N} f_{ij}
$$

Where:
- $i$ is the index of the body to gather the force for.
- $f_{ij}$ is the element at row $i$, column $j$ of $F_{N \times N}$.

#### Distance Calculation

The $N \times N$ matrix of distances, $r$, is defined as:

$$
r = \begin{bmatrix} 
d(1, 1) & d(1, 2) & \cdots & d(1, N) \\
d(2, 1) & d(2, 2) & \cdots & d(2, N) \\
\vdots & \vdots & \ddots & \vdots \\
d(N, 1) & d(N, 2) & \cdots & d(N, N) \\
\end{bmatrix}
$$

Where $d(i, j)$ is defined as:

$$
d(i, j) = \sqrt{(x_j - x_i)^2 + (y_j - y_i)^2 + (z_j - z_i)^2}
$$

Where:
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of body $n$.

##### Optimization

For high performance, [**[broadcasting](https://openxla.org/xla/broadcasting)**](https://openxla.org/xla/broadcasting) can be used when subtracting matrices from themselves. Broadcasting is defined as "the process of making arrays with different shapes have compatible shapes for arithmetic operations". The formulation for subtraction can be written as:

$$
S = v \mathbf{1}_N^T - \mathbf{1}_N v^T
$$

Where:
- $v$ is a column vector of size $N \times 1$ of values to compute differences over.
- $\mathbf{1}_N$ is a column vector of ones of size $N \times 1$.

This produces an $N \times N$ matrix where each element is:

$$
S[i,j] = v_i - v_j
$$

As such, this allows $(x_j - x_i)$, $(y_j - y_i)$, and $(z_j - z_i)$ to be computed as matrix operations on column vectors of $x$, $y$, and $z$ values. Note that the sign convention here gives $v_i - v_j$; to obtain $v_j - v_i$ (as needed for $d(i,j) = x_j - x_i$), negate $S$ or swap the operands.

This allows the $r$ matrix to be written as:

$$
r = \sqrt{(x \mathbf{1}^T - \mathbf{1} x^T)^2 + (y \mathbf{1}^T - \mathbf{1} y^T)^2 + (z \mathbf{1}^T - \mathbf{1} z^T)^2}
$$

Where:
- $x$, $y$, $z$ are $N \times 1$ column vectors of the _Cartesian_ coordinates of the center of mass of all bodies.

##### Numerical Safety

Since the diagonal of $r$ is $0$, evaluating $r^2$ on the diagonal produces $0$, causing division by zero. To avoid this, a safe variant is defined by adding the identity matrix to $r^2$:

$$
r^2_{\text{safe}} = r^2 + I
$$

This replaces each zero diagonal entry with $1$, making division well-defined. The $\odot (J - I)$ mask in the force equation zeros out those diagonal entries afterward, so the added $I$ has no effect on the final result.

#### Matrix Final Form

Applying all of the above matrix formulations yields:

$$
F_{N \times N} = G \left( (m_n \times m_n^T) \oslash r^2_{\text{safe}} \right) \odot (J - I)
$$

Where:
- $F_{N \times N}$ is an $N \times N$ matrix with the forces between each body and each other body.
- $G$ is the gravitational constant.
- $m_n$ is a $N \times 1$ column vector containing the mass of each body.
- $r^2_{\text{safe}} = r^2 + I$ is the numerically safe variant of $r^2$ that prevents division by zero on the diagonal.
- $J$ is the $N \times N$ all-ones matrix.
- $I$ is the $N \times N$ identity matrix.

The $r$ distance matrix is computed via broadcasting as:

$$
r = \sqrt{(x \mathbf{1}^T - \mathbf{1} x^T)^2 + (y \mathbf{1}^T - \mathbf{1} y^T)^2 + (z \mathbf{1}^T - \mathbf{1} z^T)^2}
$$

Where:
- $x$, $y$, $z$ are $N \times 1$ column vectors of the _Cartesian_ coordinates of the center of mass of all bodies.

##### Simplified

Substituting the distance matrix expression into the force equation and simplifying $\sqrt{\cdots}^2$ to $\cdots$:

$$
F_{N \times N} = \left[ G \left( (m_n \times m_n^T) \oslash \left( (x \mathbf{1}^T - \mathbf{1} x^T)^2 + (y \mathbf{1}^T - \mathbf{1} y^T)^2 + (z \mathbf{1}^T - \mathbf{1} z^T)^2 + I \right) \right) \right] \odot (J - I)
$$

Where:
- $F_{N \times N}$ is an $N \times N$ matrix with the forces between each body and each other body.
- $G$ is the gravitational constant.
- $m_n$ is a $N \times 1$ column vector containing the mass of each body.
- $x$, $y$, $z$ are $N \times 1$ column vectors of the _Cartesian_ coordinates of the center of mass of all bodies.
- $J$ is the $N \times N$ all-ones matrix and $I$ is the $N \times N$ identity matrix — $+ I$ prevents division by zero on the diagonal, and $\odot (J - I)$ zeroes those entries out in the result.

---

## Force Direction Vector

For a direction between points in 3D space, a simple equation can be utilized:

$$
\langle x_2 - x_1, y_2 - y_1, z_2 - z_1 \rangle
$$

Where:
- $x_n$, $y_n$, and $z_n$ are the $x$, $y$, and $z$ coordinates of point $n$.

This can be scaled to a unit vector by normalizing the vector as:

$$
L = \sqrt{x^2 + y^2 + z^2}
$$

$$
\left\langle \frac{x}{L}, \frac{y}{L}, \frac{z}{L} \right\rangle
$$

Where:
- $x$, $y$, and $z$ are the components of the direction vector between the two points.

Generalizing to points $i$ and $j$, this becomes $\langle x_j - x_i, y_j - y_i, z_j - z_i \rangle$.

### Matrix Derivations

The $N \times N$ matrix of x-component differences, $\Delta X$, can be found as:

$$
\Delta X = \begin{bmatrix} 
\Delta x(1, 1) & \Delta x(1, 2) & \cdots & \Delta x(1, N) \\
\Delta x(2, 1) & \Delta x(2, 2) & \cdots & \Delta x(2, N) \\
\vdots & \vdots & \ddots & \vdots \\
\Delta x(N, 1) & \Delta x(N, 2) & \cdots & \Delta x(N, N) \\
\end{bmatrix}
$$

Where $\Delta x(i, j)$ is defined as:

$$
\Delta x(i, j) = x_j - x_i
$$

Where:
- $x_i$ is the $x$ component of the $i$th point.
- $x_j$ is the $x$ component of the $j$th point.

This can then be extended to all components to yield:

$$
\Delta X_{ij} = x_j - x_i \qquad \Delta Y_{ij} = y_j - y_i \qquad \Delta Z_{ij} = z_j - z_i
$$

Which can then be computed through broadcasting subtraction (see the Optimization section above):

$$
\Delta X = \mathbf{1}_N x^T - x \mathbf{1}_N^T
$$

Where $x$ is the $N \times 1$ column vector of x-coordinates. Same for $\Delta Y$ and $\Delta Z$.

We can then stack these into a rank-3 tensor:

$$
\mathbf{D} \in \mathbb{R}^{N \times N \times 3}, \qquad \mathbf{D}_{ij} = [\Delta X_{ij},\ \Delta Y_{ij},\ \Delta Z_{ij}]
$$

The scalar distance $r_{ij}$ between each pair of points is as derived in the distance calculation above:

$$
r_{ij} = \sqrt{\Delta X_{ij}^2 + \Delta Y_{ij}^2 + \Delta Z_{ij}^2}
$$

### Final Form

Normalizing $\mathbf{D}$ elementwise by $r$ yields the unit direction tensor:

$$
\hat{\mathbf{D}}_{ij} = \frac{\mathbf{D}_{ij}}{r_{ij}} = \frac{1}{r_{ij}}[\Delta X_{ij},\ \Delta Y_{ij},\ \Delta Z_{ij}]
$$

Note that $\hat{\mathbf{D}}_{ii}$ is undefined since $r_{ii} = 0$; these diagonal entries should be masked in any downstream calculation.

### Optimization

When only $r^2$ is needed (e.g. to normalize $\mathbf{D}$) and not the full difference tensor, the squared distances can be computed more efficiently by expanding the dot product directly. Starting from:

$$
r_{ij}^2 = (x_j - x_i)^2 + (y_j - y_i)^2 + (z_j - z_i)^2
$$

Expanding and grouping by point:

$$
r_{ij}^2 = \underbrace{(x_i^2 + y_i^2 + z_i^2)}_{\|\mathbf{p}_i\|^2} - 2\underbrace{(x_ix_j + y_iy_j + z_iz_j)}_{(\mathbf{PP}^T)_{ij}} + \underbrace{(x_j^2 + y_j^2 + z_j^2)}_{\|\mathbf{p}_j\|^2}
$$

In matrix form, letting $\|\mathbf{P}\|^2$ be the $N \times 1$ column vector of squared norms $\|\mathbf{p}_i\|^2 = x_i^2 + y_i^2 + z_i^2$:

$$
r^2 = \|\mathbf{P}\|^2 \mathbf{1}^T + \mathbf{1}\|\mathbf{P}\|^{2T} - 2\mathbf{PP}^T
$$

Where:
- $\|\mathbf{P}\|^2 \mathbf{1}^T$ broadcasts $\|\mathbf{p}_i\|^2$ across all columns, contributing the $i$-indexed term.
- $\mathbf{1}\|\mathbf{P}\|^{2T}$ broadcasts $\|\mathbf{p}_j\|^2$ across all rows, contributing the $j$-indexed term.
- $\mathbf{PP}^T$ computes all pairwise dot products in a single matrix multiply.

This avoids explicitly forming the $N \times N \times 3$ tensor $\mathbf{D}$ to compute $r^2$, replacing three outer-difference matrices with a single GEMM plus two broadcasts. Note that $\mathbf{D}$ is still required separately to compute the unit direction tensor $\hat{\mathbf{D}}_{ij}$.

---

Back to [Newtonian Overview](Math-Newtonian).