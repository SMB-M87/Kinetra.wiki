# Independent 2D engine and simulation modules

*Moved from [`docs/wiki/2026-11-15-decision-0001-independent-2d-foundation.md`](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/docs/wiki/2026-11-15-decision-0001-independent-2d-foundation.md) at commit 47087e7.*

Historical decision. The current repository boundary is defined by [0009](https://github.com/SMB-M87/Kinetra/wiki/2026-11-15-decision-0009-core-and-lab); application sources, tests and behavior guides now belong to Kinetra-Lab. The platform line is amended by [0020](https://github.com/SMB-M87/Kinetra/wiki/2026-11-30-decision-0020-windows-supported-with-gcc-and-clang): Windows is supported.


## Table of contents

- [Context](#context)
- [Decision](#decision)
- [Consequences](#consequences)

[Directory guide](https://github.com/SMB-M87/Kinetra/wiki/2026-12-01-decision-index) · [Project overview](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/README.md) · [Documentation index](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/docs/README.md)

## Context

Kinetra provides reusable C++20 simulation and an SDL2/OpenGL runtime on Linux. Demo and Dotio own their application policy. The simulation target depends only on the standard library.

## Decision

Circles and oriented rectangles use a uniform-grid broad phase, discrete linear/angular contact response, and fixed timesteps. Body motion modes select fixed, controlled or dynamic response. Gravity is optional. Engine geometry and steering are independently callable. Application rules remain in the examples; the original sibling repositories are not dependencies.

## Consequences

The self-developed solver supports the tested 2D contracts and simple contacts. It has discrete collision and single-contact manifold limits. Linux is the supported platform; no Windows/macOS or 3D support is claimed. Consumers link checkout CMake targets.
