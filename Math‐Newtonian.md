# Newtonian Physics in Matrix Form

Classical Newtonian mechanics is scalar in its original form. This section reformulates it using linear algebra — recasting forces, velocities, and accelerations as vectors and matrices to enable high-throughput parallel computation. It serves as the classical foundation for the engine, and is designed so that individual components (forces, constraints, integration steps) can later be replaced with Lagrangian, Hamiltonian, or other formulations without restructuring the rest of the system.

## Guiding Principles

1. **Start simple, scale later**  
   Begin with basic particle systems and rigid body mechanics, introducing complexity progressively.

2. **Matrix-first design**  
   All physics equations are recast into matrix form early in the derivation to facilitate GPU acceleration.

3. **Modularity of physics**  
   Forces, constraints, and integration steps are designed to be swappable — Newtonian dynamics can be replaced with an alternative model without restructuring the engine.

4. **Numerical stability as a priority**  
   Stability is treated as a first-class concern, especially under lower-precision GPU arithmetic.

## Topics

- [Collisions](Math‐Newtonian‐Collisions)
- [Gravity](Math‐Newtonian‐Gravity)