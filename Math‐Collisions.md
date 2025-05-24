# Collision Formulations

This section introduces the mathematical treatment of collisions within the High-Performance Physics Engine. Collision modeling is a central challenge in physical simulation and must balance accuracy, stability, and computational cost—particularly in high-performance computing contexts.

To maintain clarity and highlight progression in theory, this section is divided into two parts:

- **Newtonian Formulations**: Classical rigid body models using force and impulse-based methods.
- **Modern Formulations**: More advanced techniques derived from Lagrangian mechanics, constraint optimization, and continuous contact theory.

Each formulation will eventually be expressed in a form suitable for implementation with matrix operations and parallel computation on the GPU.

---

## [Newtonian Formulations](Math‐Collisions‐Newtonian)

This section focuses on classical, discrete-time models using rigid body assumptions and Newton’s laws. They are widely used in game engines and real-time simulations.

---

## [Modern Formulations](Math‐Collisions‐Modern)

This section will explore more recent or generalized methods.

These models are typically more accurate or robust, but more computationally intensive and complex to implement.

---

## Development Notes

The Newtonian section will be implemented first to provide a working baseline. Modern formulations will be introduced gradually and may eventually replace classical components as the engine evolves.

All formulations are being developed with GPU parallelism and matrix representation in mind. Derivations are done from first principles, with numerical considerations discussed throughout.

Return to the [Math Overview](Math‐Index).
