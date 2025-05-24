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

## Development Notes

The Newtonian collision models presented here will be the first to be implemented and tested in the simulation environment. They offer an accessible and computationally efficient starting point. More advanced formulations will be introduced in parallel in the [Modern Collision Models](Math-Collisions-Modern) section.

---

**Related Pages**

- [Collisions Overview](Math-Collisions)
- [Newtonian Overview](Math-Newtonian)