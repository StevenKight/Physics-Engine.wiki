# Mathematical Foundations

This section of the Wiki focuses on the mathematical theory, derivations, and reformulations that guide the structure and functionality of the physics engine.

The goal is to derive each model from first principles and restructure it in a form suitable for numerical simulation—especially matrix-based computation optimized for GPU acceleration.

Although implementation is still in early stages, this section will document the full theoretical development as it evolves.

## Planned Topics

The following categories will eventually contain detailed derivations and explanations:

### 1. Newtonian Mechanics and Matrix Reformulation
- Translating classical equations of motion into matrix form
- Rigid body dynamics and constraint modeling

_(Page to be added: Math-Newtonian-Matrix)_

### 2. Force Models
- Gravity, springs, and user-defined forces
- Matrix representation of spatially varying forces

_(Page to be added: Math-Forces)_

### 3. Collision Theory
- Continuous and discrete collision models
- Derivation of impulse and restitution methods

_(Page to be added: Math-Collisions)_

### 4. Numerical Integration Methods
- Time-stepping schemes: Euler, semi-implicit Euler, Verlet, Runge-Kutta
- Stability and error analysis in the context of HPC

_(Page to be added: Math-Numerics)_

### 5. General Matrix Techniques and Optimization Theory
- Sparse vs dense matrix operations
- Decomposition techniques
- Conditioning and numerical accuracy in simulation contexts

_(Page to be added: Math-Matrix-Techniques)_

## Status

The mathematics behind this project is currently in development. As derivations are completed and validated, they will be documented here with references, diagrams, and commentary.

Each page will aim to:
- Derive the concept from first principles
- Show how it can be expressed in matrix form
- Discuss numerical and computational considerations
- Link directly to corresponding code (when available)

Return to the [Wiki Home](Home).