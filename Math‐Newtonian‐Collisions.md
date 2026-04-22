# Newtonian Collision Models

Classical collision modeling simulates interactions between rigid bodies under the assumptions of instantaneous, pairwise collisions with well-defined mass and velocity properties. Each collision type is derived from first principles and restructured to support matrix-based computation and GPU acceleration.

## Types of Collisions

- **Elastic Collisions**: Both momentum and kinetic energy are conserved. Common in idealized or high-speed collisions.
- **Inelastic Collisions**: Momentum is conserved, but some kinetic energy is lost (typically to deformation or heat).
- **Perfectly Inelastic Collisions**: The colliding objects stick together after impact, resulting in the maximum possible kinetic energy loss consistent with momentum conservation.

## Foundational Principles

Two laws underpin all collision derivations on this page:

**[Newton's Third Law](Math‐Motion)** — for every action there is an equal and opposite reaction. In collision response, a single impulse applied to one body must be negated and applied to the other. In a matrix-based system this symmetry emerges as a structural property of the constraint or force matrices.

**Conservation of Momentum** — in a closed system with no external forces, total linear momentum is constant across a collision regardless of type. This provides the primary constraint for computing post-collision velocities in all cases below.

## Elastic Collisions

An elastic collision conserves both momentum and kinetic energy — no energy is lost to heat, noise, or deformation.

For one dimension, momentum conservation gives:

$$
m_A v_{A1} + m_B v_{B1} = m_A v_{A2} + m_B v_{B2}
$$

Where:
- $m_x$ is the mass of object $x$
- $v_{x1}$ is the initial velocity of object $x$
- $v_{x2}$ is the final velocity of object $x$

Conservation of kinetic energy gives:

$$
\frac{1}{2} m_A v^2_{A1} + \frac{1}{2} m_B v^2_{B1} = \frac{1}{2} m_A v^2_{A2} + \frac{1}{2} m_B v^2_{B2}
$$

Solving both equations simultaneously for the post-collision velocities:

$$
v_{A2} = \frac{m_A - m_B}{m_A + m_B} v_{A1} + \frac{2 m_B}{m_A + m_B} v_{B1}
$$

$$
v_{B2} = \frac{2 m_A}{m_A + m_B} v_{A1} + \frac{m_B - m_A}{m_A + m_B} v_{B1}
$$

## Inelastic Collisions

An inelastic collision conserves momentum but not kinetic energy — some energy is lost to deformation, heat, or sound. The degree of energy loss is captured by the coefficient of restitution $C_R$, which ranges from $0$ to $1$. A value of $1$ recovers the elastic case; a value of $0$ gives a perfectly inelastic collision where the objects stick together.

The post-collision velocities are:

$$
v_a = \frac{C_R \ m_b \ (u_b - u_a) + m_a \ u_a + m_b \ u_b}{m_a + m_b}
$$

$$
v_b = \frac{C_R \ m_a \ (u_a - u_b) + m_a \ u_a + m_b \ u_b}{m_a + m_b}
$$

Where:
- $v_a$ is the final velocity of the first object after impact
- $v_b$ is the final velocity of the second object after impact
- $u_a$ is the initial velocity of the first object before impact
- $u_b$ is the initial velocity of the second object before impact
- $m_a$ is the mass of the first object
- $m_b$ is the mass of the second object
- $C_R$ is the coefficient of restitution; $C_R = 1$ gives an elastic collision, $C_R = 0$ gives a perfectly inelastic collision

### Collision Force

The average force exerted during a collision can be derived from the change in momentum over the collision duration:

$$
F_{avg} = \frac{\Delta p}{\Delta t} = \frac{m \Delta v}{\Delta t}
$$

Where:
- $F_{avg}$ is the average force exerted during the collision
- $\Delta p$ is the change in momentum
- $\Delta t$ is the time duration of the collision
- $m$ is the mass of the object
- $\Delta v$ is the change in velocity

The change in velocity is:

$$
\Delta v = v_f - v_i
$$

Where:
- $v_f$ is the velocity after the collision
- $v_i$ is the velocity before the collision

### Final Form

Thus, substituting:

$$
F_{avg} = \frac{m (v_f - v_i)}{\Delta t}
$$

Where:
- $F_{avg}$ is the average force exerted during the collision
- $m$ is the mass of the object
- $v_f$ is the velocity after the collision
- $v_i$ is the velocity before the collision

Then $v_f$ for an object can be found through:

$$
v_f = \frac{C_R \ m_b \ (u_b - u_a) + m_a \ u_a + m_b \ u_b}{m_a + m_b}
$$

Where:
- $v_f$ is the final velocity of the object after impact
- $u_a$ is the initial velocity of the object before impact
- $u_b$ is the initial velocity of the other object before impact
- $m_a$ is the mass of the object
- $m_b$ is the mass of the other object
- $C_R$ is the coefficient of restitution; $C_R = 1$ gives an elastic collision, $C_R = 0$ gives a perfectly inelastic collision