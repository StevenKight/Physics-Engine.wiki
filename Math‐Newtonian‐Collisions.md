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
