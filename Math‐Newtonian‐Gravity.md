# Newtonian Gravity

This section outlines the classical Newtonian model for gravitational force, which forms the basis for gravitational interactions in the engine.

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
> **Note:** This equation will cause a calculation of the force between an object and itself and that value will be undefined. As such, it should be replaced with a 0 (Will update the formula to include this at a later time)

Where:
- $F_{n}$ is the gravitational force exerted on object $n$.
- $G$ is the _gravitational constant_.
- $m_1$, $m_2$ are the masses of the two bodies.
- $r$ is the scalar distance between the centers of mass of the objects.
- $x_n$, $y_n$, $z_n$ are the _Cartesian_ coordinates of the center of mass of object $n$.