# Architecture

## Purpose

`mncs-engine` is an execution pressure system organized around visual, spatial, numerical, and heterogeneous compute workloads. It should remain useful as an engine, but architecture decisions are judged first by whether they let MNCS express those workloads cleanly and portably.

## Semantic layers

### Foundation

Small deterministic semantics used to prove the current compiler/runtime path before higher-level engine code depends on it.

### Math

Scalar policy, vectors, matrices, transforms, quaternions, interpolation and geometry-oriented numeric operations. Math should avoid target-specific spellings unless the language itself defines them as portable semantics.

### Image

Pixels, color representation, images, framebuffers and deterministic artifact/digest behavior.

### Compute

Target-neutral parallel work description, buffers, dispatch, synchronization and capability requirements. CUDA-specific execution details are backend concerns.

### Raster

The correctness-oriented software rendering path. This provides an understandable oracle for later accelerated rendering.

### Geometry / Scene

Meshes, primitives, transforms, cameras and scene representation. Data organization should remain amenable to CPU and GPU execution and should pressure MNCS memory-layout facilities rather than hiding them.

### Simulation

Particles and other data-parallel systems that provide sustained heterogeneous-compute pressure independently of rendering.

### Render

Coordinates rendering work while preserving the distinction between scene semantics, reference rendering and optimized execution.

### Platform boundary

Surfaces, display presentation and input are capabilities needed by interactive examples, not permission to place a conventional host-language platform layer inside this repository. Missing platform primitives should be supplied through reusable MNCS runtime/stdlib boundaries.

### Evidence

Every serious pressure run should be representable as observations: source/workload identity, compiler/backend identity, machine capabilities, outputs, comparison result, tolerances, diagnostics and performance/resource measurements where meaningful.

## Backend model

Backends are implementations of MNCS semantics, not separate engine APIs. Ordinary engine code should not fork into `cpu_engine`, `cuda_engine`, and `wasm_engine` implementations.

Where semantics genuinely differ—for example, availability of a capability—the difference must be explicit in the program contract and evidence rather than inferred from a vendor string.

## Reference vs optimized paths

The reference path is intentionally allowed to be slower. Its job is to make behavior legible and reproducible. Optimized paths may restructure work aggressively, but their acceptance is governed by the conformance contract in RFC 0002.

## Repository boundary

This repository owns engine semantics and engine pressure workloads. It does not own:

- general-purpose compiler semantics;
- CUDA/PTX code generation;
- generic windowing/runtime primitives that belong in reusable MNCS facilities;
- distributed scheduling policy owned by Fabric;
- repository-family conformance orchestration owned by MNCS Actions.

The engine should expose inadequacies in those boundaries with reduced reproducers and evidence.

## Ownership boundaries (2026-09-26 position)

What Engine owns, stated against the current family:

- **Integrated graphics/simulation/compute pressure workloads.** Atlas
  names `mncs-engine` the canonical authority for the
  `graphics-and-simulation` capability; nothing in this campaign moves
  that authority elsewhere.
- **The Q16.16 fixed-point raster pipeline** (`engine.math.*`,
  `engine.image.*`, `engine.raster.*`, `engine.render.*`,
  `engine.scene.*`, `engine.simulation.*`). This is a deliberate
  engine-owned deterministic numeric tier, not a duplicate of the
  family numeric layers: `mncs-numerics`/`mncs-math` implement
  exact-integer, rational, and binary64 tiers at newer profiles, and
  the engine pipeline predates the float tier. Migrating the pipeline
  to `f64` (available since Source Profile 0.12) would requantize
  every golden and is an architectural decision, not a cleanup.
- **The pressure ledger and its reproducers/pins** (`docs/PRESSURE.md`,
  `language/mncs/pressure/`, `tests/corpora/pressure-*.json`), with
  genuinely open gaps published through the canonical Commons
  pressure exchange (see `docs/PRESSURE.md` for record IDs).

What Engine explicitly does not own (and does not duplicate):

- **Foundational numerics** (`mncs-numerics`, decision
  NUMERICS-ARCH-0001): engine math is the raster-specific fixed-point
  tier above; shared helpers (`min`/`max`/`clamp`) stay tiny and local.
- **Reusable geometry/physics libraries**: `mncs-geometry` and
  `mncs-physics` currently ship no consumable `.mncs` library surface,
  so there is nothing to import yet. Engine's `engine.math.geometry`
  (AABBs, exact integer predicates) and simulation pools are
  engine-local by necessity, not by preference. When those libraries
  publish stable MNCS surfaces, Engine should consume them for the
  overlapping primitives rather than extending its own. The Atlas
  `depends_on` edges toward geometry/numerics/physics are aspirational
  until that surface exists; no `use` statement in this repository
  points at them today.
- **Testing/diagnosis/migration semantics** (`mncs-test`,
  `mncs-debug`, `mncs-doctor`): Engine consumes them (Doctor health
  checks run clean except version-drift; corpora stay the execution
  conformance vehicle as in `mncs-math`/`mncs-numerics`), it does not
  reimplement them. `scripts/conformance.py` remains orchestration
  over `mncs experiment run` — every assertion lives in corpora,
  every implementation in `.mncs`.
- **Pressure lifecycle authority** (Commons exchange): the ledger here
  is the engine-local historical source; canonical cross-family state
  lives in `MNCS-Commons/pressures/`.

## Leading debt: profile migration (0.10 → 0.13+)

Engine modules pin `mncs 0.10` (foundation probe `0.8`); Doctor
reports the current toolchain profile as 0.18 with
`version-drift`/`migration-availability` warnings, and the language
has sealed additive profiles through 0.18. The 2026-09-26 campaign
proved that nine ledger entries are already repaired at 0.12/0.13
(float tier, 1024 iteration/sequence ceilings, u64 domains, stdlib
RNG, repeat literals, shadowing, generic inference, lazy `match`)
while still reproducing at the pinned 0.10. A profile migration
dissolves Engine's chained-loop helpers, `as u64` casts,
record-wrapper carriers, spelled-out literals, `v0`/`v1` suffixes,
and explicit generic arguments — but it must rebake all 34 corpora
(and re-run the heavy scene cells, cf. ENG-PRESSURE-0016), so it is a
dedicated migration run with Doctor `migrate --plan`, not a side
effect of this campaign. Do not start it by hand-editing profile
headers: values may hold while step counts, obligations, and
diagnostics shift, and every golden must be re-proven.
