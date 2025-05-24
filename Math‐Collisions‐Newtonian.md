# Newtonian Collision Models

This section presents classical approaches to collision modeling based on Newtonian mechanics. These methods are used to simulate interactions between rigid bodies under the assumptions of instantaneous, pairwise collisions and well-defined mass and velocity properties.

Newtonian formulations serve as the foundation for many real-time and physically-based simulations, particularly in environments where computational simplicity and deterministic behavior are prioritized.

All derivations in this section will be constructed from first principles and, where appropriate, restructured to support matrix-based computation and GPU acceleration. These models will form the initial implementation baseline for the High-Performance Physics Engine.

---

## Topics Covered

### Newton’s Third Law of Motion

A fundamental principle of classical mechanics, Newton’s third law governs the mutual interaction of colliding bodies. During a collision, each object exerts an equal and opposite force on the other. This reciprocal force exchange is foundational to both analytical and numerical formulations of collision response.

This principle will underpin all impulse-based derivations and is crucial for ensuring physical consistency in simulation.

### Conservation of Momentum

In the absence of external forces, the total linear momentum of a closed system remains constant through a collision. This law is central to all Newtonian collision models, and it provides the basis for deriving post-collision velocities in both elastic and inelastic cases.

This section will use momentum conservation as a constraint to solve for unknown quantities after impact.

### Types of Collisions

This section will distinguish between several classes of Newtonian collisions:

- **Elastic Collisions**: Both momentum and kinetic energy are conserved. Common in idealized or high-speed collisions.
- **Inelastic Collisions**: Momentum is conserved, but some kinetic energy is lost (typically to deformation or heat).
- **Perfectly Inelastic Collisions**: The colliding objects stick together after impact, resulting in the maximum possible kinetic energy loss consistent with momentum conservation.

Each case will be derived independently and prepared for implementation as part of the simulation engine's modular response system.

---

## Newton’s Third Law of Motion

Newton’s Third Law states that for every action, there is an equal and opposite reaction. In the context of collisions, this means that when one body exerts a force on another during impact, the second body exerts an equal force in the opposite direction.

This principle can be expressed simply as:

> If object 1 exerts a force $\vec{F}_{12}$ on object 2, then object 2 simultaneously exerts a force $\vec{F}_{21} = -\vec{F}_{12}$ on object 1.

### Relevance to Collision Simulation

In a simulation, this law ensures that the mutual forces between two bodies result in equal and opposite impulses. It guarantees conservation of momentum across the system and prevents artificial asymmetries that would violate physical realism.

It also provides a foundation for deriving pairwise interactions during collision response. Whether forces are computed explicitly (in force-based systems) or implicitly via impulses (in impulse-based systems), this law governs how the bodies influence one another.

### Practical Implications

- In a discrete simulation step, Newton’s Third Law ensures that changes in velocity or momentum are symmetrical between colliding pairs.
- It supports the formulation of **impulse-based response equations**, where a single impulse vector applied to one body must be negated and applied to the other.
- In a matrix-based system, this symmetry will emerge as a structural property of the constraint or force matrices, often resulting in block-symmetric or antisymmetric patterns.

This law is particularly important for performance and correctness when computing collision responses in parallel (e.g., on the GPU), where force or impulse computations must maintain consistency across interacting body pairs.

---

## Development Notes

The Newtonian collision models presented here will be the first to be implemented and tested in the simulation environment. They offer an accessible and computationally efficient starting point. More advanced formulations will be introduced in parallel in the [Modern Collision Models](Math-Collisions-Modern) section.

---

**Related Pages**

- [Collisions Overview](Math-Collisions)
- [Newtonian Overview](Math-Newtonian)