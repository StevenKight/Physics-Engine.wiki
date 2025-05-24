# Newtonian Gravity

This section outlines the classical Newtonian model for gravitational force, which forms the basis for gravitational interactions in the engine.

---

## Gravitational Force Equation

> **Note:** This force must be computed for every unique pair of objects in the system. A naïve implementation will result in a time complexity of approximately $O(N^2)$, where $N$ is the number of bodies in the simulation.

$$
F_{12} = G \frac{m_1 m_2}{r^2}
$$

Where:
- $F_{12}$ is the gravitational force exerted on object 1 by object 2.
- $G$ is the _gravitational constant_.
- $m_1$, $m_2$ are the masses of the two bodies.
- $r$ is the scalar distance between the centers of mass of the objects.

By Newton's third law, the force on object 2 from object 1 is equal in magnitude and opposite in direction to $F_{12}$.

### Distance Calculation

The scalar distance $r$ between two bodies is calculated from their positions in 3D space:

$$
r = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2 + (z_2 - z_1)^2}
$$

Where:
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of object $n$.
- This is the _Euclidean_ distance between the positions of the two bodies.

### Scalar Final Form

Thus, by combining the two above equations into a single equations to calculate the gravity between two bodies can be stated as:

$$
F_{12} = G \frac{m_1 m_2}{\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2 + (z_2 - z_1)^2}}
$$

Where:
- $F_{12}$ is the gravitational force exerted on object 1 by object 2.
- $G$ is the _gravitational constant_.
- $m_1$, $m_2$ are the masses of the two bodies.
- $r$ is the scalar distance between the centers of mass of the objects.
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of object $n$.

### Multi-Body Case

In the case of more than two bodies as discussed above, to calculate the force on a single object, a computation must be done for the force between the object and every other object then sum all the resulting forces together:

$$
F_n = \sum_{k=1}^{N} G \frac{m_n m_k}{\sqrt{(x_k - x_n)^2 + (y_k - y_n)^2 + (z_k - z_n)^2}}
$$
> **Note:** This equation will cause a calculation of the force between an object and itself and that value will be undefined as the distance is 0. As such, it should be replaced with a 0 (Will update the formula to include this at a later time)

Where:
- $F_{n}$ is the gravitational force exerted on object $n$.
- $G$ is the _gravitational constant_.
- $m_1$, $m_2$ are the masses of the two bodies.
- $r$ is the scalar distance between the centers of mass of the objects.
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of object $n$.

---

## Matrix Derivations

If instead of $m_n m_k$ we regard $m_n$ as a column vector with a shape of $N \times 1$, where $N$ is the number of objects, that contains the masses of all desired objects and $m_k$ as $m_k = m_n^T$ and we regard $r$ as an $N \times N$ matrix of the distance between each object's center of mass, such that the diagonal will be 0, then the equation can be simplified using matrix multiplication to:

$$
F_{N \times N} = G \ ((m_n \times m_n^T ) ⊘ r^2)
$$
> **Note:** This equation will cause a calculation of the force between an object and itself and that value will be undefined as the distance is 0. As such, it should be replaced with a 0 (Will update the formula to include this at a later time)

Where:
- $F_{N \times N}$ is an $N \times N$ matrix with the forces between each object and each other object.
- $G$ is the gravitational constant.
- $m_n$ is a $N \times 1$ column vector containing the mass of each object.
- $r$ is a $N \times N$ matrix of the distance between each objects center of mass and each other objects.

Thus the force on an individual object can be found by:

$$
F(i) = \sum_{j=1}^{N} f_{ \ i \ j}
$$

Where:
- $i$ is the object to gather the force for
- $f_{ \ i \ j}$ is the $i$th column in the $j$th row of the $f$ matrix where $f = F_{N \times N}$ from above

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
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of object $n$.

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

As such, this can allow the values of $(x_j - x_i)$, $(y_j - y_i)$, and $(z_j - z_i)$ to be converted to matrix operations on a list of $x$, $y$. and $z$ values of the objects.

This allows the $r$ matrix to be simplified as:

$$
r = \sqrt{(x_{1 \times N} 1^T - 1 x_{1 \times N}^T)^2 + (y_{1 \times N} 1^T - 1 y_{1 \times N}^T)^2 + (z_{1 \times N} 1^T - 1 z_{1 \times N}^T)^2}
$$

Where:
- $x_{1 \times N}$, $x_{1 \times N}$, $x_{1 \times N}$ are $1 \times N$ matrices of the _Cartesian_ coordinates of the center of mass of all objects.

### Matrix Final Form

Thus, by applying all the above matrix formulations, we can arrive at a final form for Newtonian gravity using matrices as:

$$
F_{N \times N} = G \ ((m_n \times m_n^T ) ⊘ r^2)
$$

Where:
- $F_{N \times N}$ is an $N \times N$ matrix with the forces between each object and each other object.
- $G$ is the gravitational constant.
- $m_n$ is a $N \times 1$ column vector containing the mass of each object.
- $r$ is a $N \times N$ matrix of the distance between each objects center of mass and each other objects.

And the $r$ distance matrix can be found using broadcasting by:

$$
r = \sqrt{(x_{1 \times N} 1^T - 1 x_{1 \times N}^T)^2 + (y_{1 \times N} 1^T - 1 y_{1 \times N}^T)^2 + (z_{1 \times N} 1^T - 1 z_{1 \times N}^T)^2}
$$

Where:
- $x_{1 \times N}$, $x_{1 \times N}$, $x_{1 \times N}$ are $1 \times N$ matrices of the _Cartesian_ coordinates of the center of mass of all objects.

---

Back to [Newtonian Overview](Math‐Newtonian).