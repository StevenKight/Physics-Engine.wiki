# Newtonian Gravity

This section outlines the classical Newtonian model for gravitational force, which forms the basis for gravitational interactions in the engine.

## Gravitational Force Equation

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

### Distance Calculation

The scalar distance $r$ between two bodies is calculated from their positions in 3 dimensional space:

$$
r = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2 + (z_2 - z_1)^2}
$$

Where:
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of body $n$.
- This is the _Euclidean_ distance between the positions of the two bodies.

### Scalar Final Form

Thus, by combining the two above equations into a single equations to calculate the gravity between two bodies can be stated as:

$$
F_{12} = G \frac{m_1 m_2}{\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2 + (z_2 - z_1)^2}^2}
$$

Where:
- $F_{12}$ is the gravitational force exerted on body 1 by body 2.
- $G$ is the _gravitational constant_.
- $m_1$, $m_2$ are the masses of the two bodies.
- $r$ is the scalar distance between the centers of mass of the bodies.
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of body $n$.

### Multi-Body Case

In the case of more than two bodies as discussed above, to calculate the force on a single body, a computation must be done for the force between the body and every other body then sum all the resulting forces together:

$$
F_n = \sum_{k=1}^{N} (1 - \delta_{nk}) \cdot G \frac{m_n m_k}{\sqrt{(x_k - x_n)^2 + (y_k - y_n)^2 + (z_k - z_n)^2}^2}
$$

Where:
- $F_{n}$ is the gravitational force exerted on body $n$.
- $G$ is the _gravitational constant_.
- $m_1$, $m_2$ are the masses of the two bodies.
- $r$ is the scalar distance between the centers of mass of the bodies.
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of body $n$.
- $\delta_{nk}$ is the Kronecker delta, equal to $1$ if $n = k$ and $0$ otherwise — this zeroes out the self-interaction term.

## Matrix Derivations

If instead of $m_n m_k$ we regard $m_n$ as a column vector with a shape of $N \times 1$, where $N$ is the number of bodies, that contains the masses of all desired bodies and $m_k$ as $m_k = m_n^T$ and we regard $r$ as an $N \times N$ matrix of the distance between each body's center of mass, such that the diagonal will be 0, then the equation can be simplified using matrix multiplication to:

$$
F_{N \times N} = G \ ((m_n \times m_n^T ) ⊘ r^2) \odot (J - I)
$$

Where:
- $F_{N \times N}$ is an $N \times N$ matrix with the forces between each body and each other body.
- $G$ is the gravitational constant.
- $m_n$ is a $N \times 1$ column vector containing the mass of each body.
- $r$ is a $N \times N$ matrix of the distance between each body's center of mass and each other body's center of mass.
- $J$ is the $N \times N$ all-ones matrix.
- $I$ is the $N \times N$ identity matrix.
- $(J - I)$ zeros out the diagonal, eliminating self-interaction terms.

Thus the force on an individual body can be found by:

$$
F(i) = \sum_{j=1}^{N} f_{ \ i \ j}
$$

Where:
- $i$ is the body to gather the force for
- $f_{ \ i \ j}$ is the $i\text{th}$ column in the $j\text{th}$ row of the $f$ matrix where $f = F_{N \times N}$ from above

### Distance Calculation

The $N \times N$ matrix of distances, $r$, can be found as the following formula:

$$
r = \begin{bmatrix} 
d(1, 1) & d(1, 2) & \cdots & d(1, N) \\
d(1, 1) & d(1, 2) & \cdots & d(1, N) \\
\vdots & \vdots & \ddots & \vdots \\
d(N, 1) & d(N, 2) & \cdots & d(N, N) \\
\end{bmatrix}
$$

Where $d(x, y)$ is defined as:

$$
d(i, j) = \sqrt{(x_j - x_i)^2 + (y_j - y_i)^2 + (z_j - z_i)^2}
$$

Where:
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of body $n$.

#### Optimization
For high performance, [**broadcasting**](https://openxla.org/xla/broadcasting) can be used when subtracting matrices from themselves. Broadcasting is defined as "the process of making arrays with different shapes have compatible shapes for arithmetic operations" (https://openxla.org/xla/broadcasting). The formulation for subtraction can be written as:

$$
S = v 1^T - 1 v^T
$$

Where:
- $v$ is the vector of size $1 \times N$ of values to subtract the elements of
- $1$ is a column vector of ones in size $N \times 1$

Doing this provides an $N \times N$ matrix where each element is defined as:

$$
S[i,j] = v_i - v_j
$$

As such, this can allow the values of $(x_j - x_i)$, $(y_j - y_i)$, and $(z_j - z_i)$ to be converted to matrix operations on a list of $x$, $y$. and $z$ values of the bodies.

This allows the $r$ matrix to be simplified as:

$$
r = \sqrt{(x_{1 \times N} 1^T - 1 x_{1 \times N}^T)^2 + (y_{1 \times N} 1^T - 1 y_{1 \times N}^T)^2 + (z_{1 \times N} 1^T - 1 z_{1 \times N}^T)^2}
$$

Where:
- $x_{1 \times N}$, $x_{1 \times N}$, $x_{1 \times N}$ are $1 \times N$ matrices of the _Cartesian_ coordinates of the center of mass of all bodies.

#### Numerical Safety

Since the diagonal of $r$ is $0$, evaluating $r^2$ on the diagonal produces $0$, causing division by zero. To avoid this, a safe variant is defined by adding the identity matrix to $r^2$:

$$
r^2_{\text{safe}} = r^2 + I
$$

This replaces each zero diagonal entry with $1$, making division well-defined. The $\odot (J - I)$ mask in the force equation zeros out those diagonal entries afterward, so the added $I$ has no effect on the final result.

### Matrix Final Form

Thus, by applying all the above matrix formulations, we can arrive at a final form for Newtonian gravity using matrices as:

$$
F_{N \times N} = G \ ((m_n \times m_n^T ) ⊘ r^2_{\text{safe}}) \odot (J - I)
$$

Where:
- $F_{N \times N}$ is an $N \times N$ matrix with the forces between each body and each other body.
- $G$ is the gravitational constant.
- $m_n$ is a $N \times 1$ column vector containing the mass of each body.
- $r$ is a $N \times N$ matrix of the distance between each body's center of mass and each other body's center of mass.
- $r^2_{\text{safe}} = r^2 + I$ is the numerically safe variant of $r^2$ that prevents division by zero on the diagonal.
- $J$ is the $N \times N$ all-ones matrix.
- $I$ is the $N \times N$ identity matrix.

And the $r$ distance matrix can be found using broadcasting by:

$$
r = \sqrt{(x_{1 \times N} 1^T - 1 x_{1 \times N}^T)^2 + (y_{1 \times N} 1^T - 1 y_{1 \times N}^T)^2 + (z_{1 \times N} 1^T - 1 z_{1 \times N}^T)^2}
$$

Where:
- $x_{1 \times N}$, $y_{1 \times N}$, $z_{1 \times N}$ are $1 \times N$ matrices of the _Cartesian_ coordinates of the center of mass of all bodies.

#### Simplified

One final simplification is to substitute the distance matrix equation in and simplify $\sqrt{...}^2$ to $...$.

Thus, the simplified form of the equation for Newtonian gravity in matrix form can be expressed as:

$$
F_{N \times N} = \left[ G \ ((m_n \times m_n^T ) ⊘ ((x_{1 \times N} 1^T - 1 x_{1 \times N}^T)^2 + (y_{1 \times N} 1^T - 1 y_{1 \times N}^T)^2 + (z_{1 \times N} 1^T - 1 z_{1 \times N}^T)^2 + I)) \right] \odot (J - I)
$$

Where:
- $F_{N \times N}$ is an $N \times N$ matrix with the forces between each body and each other body.
- $G$ is the gravitational constant.
- $m_n$ is a $N \times 1$ column vector containing the mass of each body.
- $x_{1 \times N}$, $y_{1 \times N}$, $z_{1 \times N}$ are $1 \times N$ matrices of the _Cartesian_ coordinates of the center of mass of all bodies.
- $J$ is the $N \times N$ all-ones matrix and $I$ is the $N \times N$ identity matrix — $+ I$ prevents division by zero on the diagonal, and $\odot (J - I)$ zeroes those entries out in the result.

---
Back to [Newtonian Overview](Math‐Newtonian).