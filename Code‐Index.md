# Code and Implementation

The engine is built across three languages, each chosen for a specific role. C/C++ handles structure, memory management, and control flow. CUDA offloads large parallel workloads to the GPU. Fortran is reserved for small, CPU-bound numerical loops where it genuinely outperforms the alternatives. No external simulation libraries are used — every component is implemented directly and tied back to the derivations in the [Math section](Math‐Index).

## Architecture

[Structure](Code‐Structure) $\Rightarrow$ repository layout, CMake build configuration, and how C++, CUDA, and Fortran compile together.

## Language Backends

**CUDA** $\Rightarrow$ GPU kernels, memory model, cuBLAS integration, and when GPU dispatch is used.

**Fortran** $\Rightarrow$ which routines are in Fortran, why, and how they link into the C++ codebase.

**Python** $\Rightarrow$ the ctypes interface for driving simulations from Python without recompiling.

## Core Systems

**Simulation** $\Rightarrow$ `PhysicsObject`, `Vec3`, Velocity Verlet integration, and the `sim_run` loop.

**Forces** $\Rightarrow$ N-body gravity implementation and the adaptive CPU/GPU routing threshold.

**MatrixOps** $\Rightarrow$ the matrix operation suite and how the CUDA and Fortran backends are selected.

## Validation

**Testing** $\Rightarrow$ unit test suite coverage and the rationale behind the cases chosen.