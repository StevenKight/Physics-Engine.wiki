# Newtonian Motion Models

## Newton’s Laws of Motion

Newton’s Laws of Motion are the foundation of classical (Newtonian) mechanics. They describe the relationship between the forces acting on a body and the motion of that body. 
### First Law - Inertia
A body at rest will remain at rest, and a body in uniform motion will continue in uniform motion unless acted upon by an external force.

This law defines the concept of inertia: objects resist changes to their velocity unless a net external force is applied.

### Second Law - Force and Acceleration
At any moment in time, the total (net) force acting on a body is equal to the product of its mass and its acceleration:
$$
\vec{F_{\text{net}}} = m \vec{a}
$$
Where:
- $\vec{F_{net}}$ is the total force vector acting on a body

This is the central equation governing motion in Newtonian mechanics and serves as the basis for numerical integration.

Alternatively, the second law can be described as the rate of change of the body's momentum over time. Expressed as: 
$$
\vec{F_{\text{net}}} = \frac{\Delta p}{\Delta t}
$$
$$
p = m v
$$

This form is especially useful when dealing with systems where mass is not constant or when expressing impulse-based interactions.

### Third Law — Action and Reaction
For every action, there is an equal and opposite reaction. If body 1 exerts a force on body 2, then body 2 simultaneously exerts a force of equal magnitude and opposite direction on body 1:
$$
\vec{F_{12}} = -\vec{F_{21}}
$$
Where:
- $\vec{F_{ij}}$ is the force exerted on body $i$ by body $j$.

This principle ensures that interactions between bodies conserve momentum and supports the symmetric treatment of forces in both analytical derivations and numerical computation.

---
## Force Accumulation and Superposition

In Newtonian mechanics, the net force acting on a body is the **vector sum** of all individual forces applied to it. This principle is known as the **superposition of forces**.

If multiple forces $( \vec{F}_1, \vec{F}_2, \dots, \vec{F}_n )$ act on a single body, the total (net) force is given by:
$$
\vec{F_{\text{total}}} = \sum_{i=1}^{N}\vec{F_i}
$$
This superposition principle applies to all force types, including but not limited to:
- [Gravitational forces](Math‐Newtonian‐Gravity)
- Contact forces (normal, frictional)
- Applied or external forces
- Electromagnetic forces (if present)

Each force contributes independently to the net force, and their vector sum determines the resulting acceleration of the body through Newton’s Second Law:
$$
\vec{F}_{\text{net}} = m \vec{a}
$$

This additive behavior is fundamental to all multi-force systems and provides the basis for both analytical formulations and computational models in classical mechanics.

---
## Kinematics: Position, Velocity, Acceleration

Kinematics describes the motion of bodies without reference to the forces that cause it. In Newtonian mechanics, the motion of a body is characterized by three time-dependent vector quantities:
- **Position** \( $\vec{x}(t)$ \)
- **Velocity** \( $\vec{v}(t)$ \)
- **Acceleration** \( $\vec{a}(t)$ \)
### Velocity
Velocity is the time derivative of position:
$$
\vec{v}(t) = \frac{d\vec{x}(t)}{dt}
$$
### Acceleration
Acceleration is the time derivative of velocity and, thus, the second time derivative of the position:
$$
\vec{a}(t) = \frac{d\vec{v}(t)}{dt} = \frac{d^2\vec{x}(t)}{dt^2}
$$

---

Back to [Newtonian Overview](Math‐Newtonian).