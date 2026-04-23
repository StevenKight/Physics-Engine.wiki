# Project Structure and Build System

The engine is built across C, C++, Fortran, and CUDA, compiled together through a modular CMake build system. Each language serves a specific role: C/C++ provides structure and coordination, CUDA handles large parallel GPU workloads, and Fortran handles small tight numerical loops on the CPU. OpenMP is used for additional CPU-level parallelism in specific hot paths.

## Repository Layout

```
Physics-Engine/
├── src/                        — core engine source
│   ├── math/                   — matrix operation API and backends
│   │   ├── cuda/               — CUDA GPU kernels
│   │   └── fortran/            — Fortran CPU implementations
│   ├── models/                 — PhysicsObject data model
│   ├── logic/                  — physics systems
│   │   ├── collision/          — two-phase collision detection
│   │   └── forces/             — gravity and collision response
│   └── main.cpp                — entry point
├── interface/                  — language bindings
│   └── nbody.py                — Python ctypes interface
├── blender/                    — Blender addon
├── scripts/                    — build and packaging utilities
├── test/                       — unit tests mirroring src/ structure
│   ├── framework/              — minunit test framework
│   ├── math/                   — matrix operation tests
│   ├── logic/                  — physics system tests
│   └── models/                 — object integration tests
├── docs/                       — wiki submodule
├── CMakeLists.txt              — root build configuration
└── Makefile                    — convenience targets
```

## Build System

The root `CMakeLists.txt` configures all four languages in a single project and includes each subdirectory as a module:

```cmake
project(Physics_Engine LANGUAGES C CXX Fortran CUDA)
```

**Language standards enforced:**
- C++17
- Fortran 2003
- CUDA 14 (native architecture targeting)
- OpenMP (required)

Each subdirectory (`src/math`, `src/models`, `src/logic`) compiles into its own static library (`math_lib`, `models_lib`, `logic_lib`), which are linked into the main executable in `src/CMakeLists.txt`. This keeps compilation units isolated and allows each module to be tested independently.

The `Makefile` wraps common workflows so raw CMake invocations aren't required day-to-day:

| Target | Action |
|---|---|
| `make build` | Configure and compile |
| `make test` | Run the full test suite via CTest |
| `make package` | Package the Blender addon into `physics_engine.zip` |
| `make clean` | Remove the build directory |

## Module Responsibilities

**`src/math/`** — Backend-agnostic matrix operation API. `matrix.h`/`matrix.c` expose a unified interface where every operation accepts a `use_gpu` flag that routes the call to either the `cuda/` or `fortran/` backend at runtime. Also contains `vec3.h`/`vec3.c`, a lightweight 3D double-precision vector type used throughout the engine.

**`src/models/`** — Defines `PhysicsObject`: mass, position, velocity, acceleration, and force (all `Vec3`), plus an optional convex mesh (up to 64 vertices, 32 triangular faces). `object_step()` advances an object by one Velocity Verlet step and resets its accumulated force. Objects with no mesh vertices are treated as point masses and bypass collision detection.

**`src/logic/`** — Physics systems built on the math layer. `sim_run()` in `sim.c` drives the top-level simulation loop: accumulate forces, detect collisions, apply responses, advance objects.

**`interface/`** — Language bindings for the compiled shared library. Currently contains the Python ctypes interface (`nbody.py`), which mirrors the C structs and exposes `sim_run()` for driving simulations from Python without recompiling.

**`blender/`** — Blender addon that integrates the engine into Blender's physics system, allowing simulations to be baked as keyframe animations directly in the Blender scene.

## Adaptive Backend Routing

A core design principle is that each subsystem independently selects CPU or GPU execution based on problem scale, passing the appropriate `use_gpu` flag down to the math layer. This avoids GPU dispatch overhead for small problems while still leveraging parallelism when it pays off.

The gravity subsystem currently uses:
- **≤ 64 bodies** → Fortran (CPU): tight-loop optimisations outperform GPU dispatch cost at this scale
- **> 64 bodies** → CUDA (GPU): parallelism benefits exceed overhead

Additional subsystems follow the same pattern with thresholds tuned to their specific computational characteristics. See [Code-Forces-Gravity](Code‐Forces‐Gravity) for the gravity threshold derivation and [Code-MatrixOps](Code‐MatrixOps) for how the routing works at the math layer.
