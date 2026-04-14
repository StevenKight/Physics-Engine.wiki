# Mathematical Foundations

Physical models are derived from first principles and reformulated as matrix operations suitable for GPU execution. Each topic covers the scalar derivation, the matrix reformulation, and the numerical considerations that carry through to implementation.

## [Motion Models](Math‐Motion)

Equations of motion and numerical integration schemes that apply across physical frameworks.

## [Newtonian Mechanics](Math‐Newtonian)

Classical foundation for the engine. All equations are recast into matrix form to enable parallel computation where possible.

- [Collisions](Math‐Newtonian‐Collisions) $\Rightarrow$ elastic collision derivation using momentum and kinetic energy conservation; inelastic cases in progress
- [Gravity](Math‐Newtonian‐Gravity) $\Rightarrow$ full N-body gravitational force derivation in scalar and matrix form, including broadcasting-based distance computation and numerical safety handling