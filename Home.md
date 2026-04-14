# High-Performance Physics Engine

A research project building a physics simulation engine from first principles using C/C++, CUDA, and Fortran. Each language was chosen for what it does best. CUDA handles large parallel workloads on the GPU, Fortran handles small, tight numerical loops where it outperforms the alternatives, and C/C++ ties everything together.

The engine avoids prebuilt simulation libraries. Every component is derived from theory, reformulated for matrix computation, and implemented directly. The aim is full control and transparency over how physical systems are modeled and how that modeling maps to hardware.

## What This Wiki Covers

### [Mathematical Foundations](Math‐Index)

Derivations and numerical methods that underpin the engine — starting from first principles, reformulating into matrix form, and working through the computational implications. Currently covers Newtonian mechanics with more to be added as the project develops.

### [Code and Implementation](Code‐Index)

Design and architecture of the codebase: how C++, CUDA, and Fortran are used together, how the build system is configured, and how theoretical models map to working code. Includes the simulation loop, force systems, matrix operation backends, and the Python interface.

## Current State

- Matrix operation suite implemented in both CUDA and Fortran backends
- Newtonian N-body gravity with adaptive CPU/GPU routing (Fortran for ≤64 bodies, CUDA above that threshold)
- `PhysicsObject` with Velocity Verlet integration and a top-level simulation loop
- Python ctypes interface for driving simulations without recompiling
- Unit test suite covering matrix operations, gravity, and integration

See the [main repository](https://github.com/StevenKight/Physics-Engine) for build instructions and source.