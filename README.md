# mncs-engine

<!-- MNCS:generated:begin -->
## Project entry

Machine-native 2D/3D graphics, simulation, and heterogeneous compute engine for MNCS: demanding spatial, numerical, rendering, and parallel workloads as first-class MNCS programs evidencing language, stdlib, compiler, and backend behavior.

```bash
env MNCS_LIBRARY_PATH=language/mncs ../mncs-language/target/release/mncs experiment run language/mncs/engine/math/geometry.mncs --backend mncs-research-bytecode --corpus tests/corpora/math-geometry.json --output-dir target/conformance/math-geometry/mncs-research-bytecode
```

Declared capabilities (declarations do not establish execution health):

- `engine-workloads/0.1` — mncs-library (experimental)

Semantic sources and ownership: `.mncs/projections.json`.
<!-- MNCS:generated:end -->

Machine-native 2D/3D graphics, simulation, and heterogeneous compute engine for MNCS, designed to pressure language semantics and backend correctness across CPU, WASM, CUDA/PTX, and future targets.

`mncs-engine` begins as a language and backend pressure system, not as a conventional game engine. The goal is to make demanding spatial, numerical, rendering, simulation, and massively parallel workloads first-class MNCS programs and use their behavior as evidence about the language, standard library, compiler, runtimes, and backends.

## Principles

- **MNCS all the way down.** Executable implementation, tests, benchmarks, tools, and examples in this repository are MNCS Language. Platform-specific host implementations do not belong here.
- **Pressure before convenience.** When the engine exposes a language or stdlib gap, record and pressure the gap rather than hiding it behind Rust, C, C++, Python, JavaScript, shell, or vendor glue.
- **One semantic program, many machines.** Workloads should be expressible once and evaluated across CPU, WASM, CUDA/PTX, and later backends without embedding target identity into ordinary engine logic.
- **Evidence-backed conformance.** Backend claims require executable evidence: output equivalence, tolerances, visual/reference artifacts, diagnostics, and performance measurements where relevant.
- **Capabilities over device names.** Engine programs describe required and preferred capabilities; Fabric and backend selection resolve those requirements onto available workers.
- **Correctness before acceleration.** A deterministic or well-specified reference path is the oracle from which accelerated implementations are judged.

## Initial architecture

The intended MNCS module tree is:

```text
language/mncs/engine/
  foundation/    semantic primitives and invariant probes
  math/          vectors, matrices, transforms, numeric policy
  image/         pixels, images, color and framebuffer representation
  raster/        software rasterization and reference rendering
  scene/         cameras, meshes and scene representation
  simulation/    particles, boids and procedural fields
  render/        2D primitives (draw2d) independent of a vendor API
language/mncs/pressure/
                 minimized reproducers per ENG-PRESSURE-* ID, the pins
                 regression net, and documented known-failing cases
examples/        standalone MNCS programs (fountain, flock)
benches/         deterministic cost workloads with step budgets
tests/corpora/   expected results for native experiments
docs/            architecture, pressure ledger, benchmarks, guidance
```

Executable MNCS lives in `language/mncs/`, `examples/` and `benches/`. Not yet started: `compute/` (target-neutral parallelism),
`platform/` (window/input/surface contracts), `evidence/` (observation
schema). The repository should not accumulate decorative placeholder modules.

## First pressure ladder

1. **Foundation probes** — numeric and deterministic semantics that compile everywhere.
2. **Compute canvas** — framebuffer creation plus pixel/line/triangle primitives.
3. **Reference rasterizer** — a software pipeline implemented in MNCS.
4. **CUDA/PTX acceleration** — accelerate the same semantic workloads without changing their meaning.
5. **Basic 3D** — transforms, clipping, depth, interpolation, textures, lighting, camera and meshes.
6. **Simulation pressure** — particles, boids, collision, procedural fields and other data-parallel workloads.
7. **Cross-generation CUDA conformance** — run identical workloads on multiple CUDA generations and compare correctness, diagnostics and cost.
8. **Distributed pressure** — use Fabric workers to collect backend and architecture evidence across the MNCS machine fleet.

A long-term canonical test is **the MNCS cube**: the same MNCS source renders a reference scene across supported backends, with evidence showing semantic equivalence within explicitly declared tolerances.

## Repository map

- `language/mncs/` — all executable project implementation.
- `examples/` — executable MNCS examples and pressure programs.
- `rfcs/` — design decisions and proposed engine contracts.
- `docs/` — architecture, pressure ledger, evidence model and project guidance.
- `AGENTS.md` — constraints for human and agent contributors.
- `ROADMAP.md` — staged pressure and implementation sequence.

## RFCs

The bootstrap RFC set defines the project before large implementation begins:

- **RFC 0000 — Engine Charter and Boundaries**
- **RFC 0001 — Execution, Capability and Memory-Space Abstraction**
- **RFC 0002 — Backend Conformance and Reference Rendering**
- **RFC 0003 — Fabric Multi-Worker Pressure and CUDA Generation Testing**
- **RFC 0004 — Verifier Evidence and Micro-Model Feedback Loops**

See [`rfcs/README.md`](rfcs/README.md).

## Relationship to the MNCS family

`mncs-engine` is a consumer and pressure source for `mncs-language` and its stdlib/backends. It should integrate with Fabric for heterogeneous execution and with MNCS Actions for evidence-backed conformance once those boundaries are wired. Micro-verifiers and learned advisory components may consume engine evidence, but correctness must not depend on an opaque model prediction.

## Native conformance

The project entry runs one quick geometry check from the repository root.
The complete matrix lives in [the manifest](.mncs/project.json) under
`contracts.tests`. Each of the 30 corpora has five independent commands
for research bytecode, portable WASM, LLVM IR, C11 and Cranelift.
Select a cell by its `<corpus>-<backend>` name or run every command
through a family manifest consumer. Each command has a 1,200 second
budget. The environment setting supplies the engine import root and,
for the image bridge, the sibling standard library. Use the release CLI
from the sibling language checkout.

Require a successful exit and a matching result for every case in the
corpus. Missing results, timeouts and mismatches fail the cell. There
are no exceptions. Inspect the individual results in
`target/conformance/<corpus>/<backend>/result.json`. A single passing
entry does not establish matrix coverage. Register any new corpus for
all five backends.

## Exporting reference frames

The Profile 0.16 [export module](language/mncs/export.mncs) writes the
renderer's header and payload directly. Grant an existing, empty output
directory. Each call creates one file exclusively and returns its size.
Use a fresh directory after an interrupted write.

```bash
../mncs-language/target/release/mncs call language/mncs/export.mncs --module export --function rect8 --args tests/no-args.json --library language/mncs --grant-fs fs_root=target/frame --no-cache
../mncs-language/target/release/mncs call language/mncs/export.mncs --module export --function blank16 --args tests/no-args.json --library language/mncs --grant-fs fs_root=target/frame --no-cache
```

Compare `rect8.ppm` (203 bytes) and `blank16.ppm` (781 bytes) byte for
byte with the fixtures in `evidence/c02/`. The rendering probes remain
pure and run without filesystem grants across all five backends.

## Current status

Pressure campaign 01 (this run): 25 corpora, all passing on
`mncs-research-bytecode`, covering math (scalar/vec2/vec3/vec4/mat4/
transform/quat/geometry), image (color/framebuffer), render/draw2d,
rasterizer, scene (mesh/camera/cube scene), simulation
(particles/boids/fields), two rendered examples, one cost benchmark,
and the pressure regression pins. The September 5-backend matrix
(25 corpora × reference/WASM/LLVM-IR/C11/Cranelift = 125 cells) stood
at 121 PASS + 4 classified known divergences, zero unclassified
failures; the 2026-09-26 re-verification re-ran those 4 divergent
cells on the current toolchain and all pass with no exceptions, so
`tests/known-divergences.json` is now empty. See [Native conformance](#native-conformance) for the current matrix. The pressure ledger (`docs/PRESSURE.md`)
holds ENG-PRESSURE-0001..0017 with minimized reproducers; two entries
were refined by evidence this run (0006 is u64 argument high-bit loss,
not isqrt; 0011 is elaboration rejection, not corruption) and one did
not reproduce (0003). Deliberately unproven: PTX/GPU execution, Fabric
distribution, verifier loops, window/input boundaries.

Pressure campaign 02 (merged to `main` as `67c65ba`):
generic/large/bridge image modules, native PPM artifacts
(`evidence/c02/*.ppm`), NDC clip + perspective-correct texturing in the
rasterizer (reference-exact vs independent models), ledger extended to
ENG-PRESSURE-0023 with reproducers (`pressure/rejected/n0018..n0021`)
and three new regression pins, 0012 closed (clip built), 0011/0017
refined with second instances, 0022 (`select` strictness, minimized
runtime probe) and 0023 (`fx_narrow_trunc` negative rounding, pinned by
the new 8-disc circle-collision module, 9/9 model-exact on reference).
Final matrix for the new corpora: 9 corpora × 5 backends = 45/45 PASS
(image-generic 4, image-large 6, image-bridge 4, render-ppm 6,
raster-rasterizer 16, scene-scene 14, scene-camera 5, pressure-pins 18,
simulation-collision 9), zero divergences. Evidence under
`MNCS_EVIDENCE_DIR` (`/home/epi13/mncs-engine-evidence/c02-matrix`).

Modernization campaign 03 (2026-09-26, this run): every ledger entry
re-verified against the current toolchain (`mncs 0.1.0`) at engine's
pinned `mncs 0.10` profile. Eight entries no longer reproduce
(0001/0005/0006/0007/0008/0009/0011/0017 — fixed upstream); the repaired
frontend reproducers are promoted to passing pins
(`pressure.shift_op`, `pressure.enum_seq`, `pressure.enum_record`,
`pressure.nest_arg`, `pressure.nest_result`, plus operator-form
`bitops` probes and the `nested_seq` import), taking
`tests/corpora/pressure-pins.json` from 18 to 27 cases — PASS(27) on
`mncs-research-bytecode` and `mncs-llvm-ir`. All four previously
classified divergences now pass with no exceptions, so
`tests/known-divergences.json` is empty (`pressure-shr-u64` PASS(2) on
WASM; `math-scalar` PASS(30) on LLVM-IR and C11). Nine further entries
are repaired upstream at Source Profile 0.12/0.13 but still reproduce
at the pinned 0.10 (float tier, iteration/sequence ceilings, u64
domains, stdlib RNG, repeat literals, shadowing, generic inference,
lazy `match`); the profile migration that consumes them is the leading
remaining debt (see `docs/ARCHITECTURE.md`). Genuinely open at every
profile: unbounded sequences, maps/spatial index, cost-unit/scale,
generic record declarations — published through the canonical Commons
pressure exchange (see `docs/PRESSURE.md`) — plus engine-internal 0023.
The September matrices above stand as historical evidence; only the
cells listed in this paragraph were re-run on the current toolchain.
Deliberately unproven: PTX/GPU execution, Fabric distribution,
verifier loops, window/input boundaries.

## License

Apache-2.0, consistent with the MNCS project family.

### Binary64 motion and picking

The `engine.simulation.motion` module provides capped acceleration, sinusoidal
motion, and bounded proportional steering. `engine.math.picking` tests a
point against an axis-aligned ellipse with inclusive edges. It also projects
points onto closed segments, interpolates coordinates, and tests ray crossings
with half-open endpoints. For a normalized polyline, begin with
`start_projection`, fold consecutive vertices through `edge`, and call
`finish_projection`. Include the final edge to the first vertex for a
closed polygon. Interior points and points within 1e-9 of its boundary
stay in place. Edges of squared length at most 1e-9 reduce to their
first vertex. Ties retain the earliest segment. An empty path returns
a negative squared distance. Supply finite coordinates. Oscillation takes time
in seconds and angular frequency in radians per second. These
modules use profile 0.12. The portable WebAssembly target imports
`mncs.sin` for oscillation.

Run the native tests from this repository with the language CLI and a
sibling mncs-test checkout.

```sh
mncs test tests/motion.mncs --library language/mncs --library ../mncs-test/native --format text
```

### Spatial audio on a native surface

For mono one-shots, surface.spatial takes a sound command, pan in
[-1, 1], linear level, low-pass cutoff in Hz and source sample rate.
It encodes equal-power stereo gains and second-order Butterworth
coefficients. Start each clip with surface.silence(), then pass each
mono sample and the previous StereoFrame to surface.stereo with the
command's x, y, width and height. Read left and right from the result.
Continue with the same history across decoder blocks. Cutoffs at or above Nyquist bypass the filter.
The SDL3 provider requires MNCS_SPATIAL_AUDIO for these commands.

Use surface.voices to set a per-resource one-shot limit of 1–8 before
or after spatialization. Keep that limit fixed for the resource. The
surface.playback callback rotates through stream slots in start order.
Muted requests do not consume a slot. For continuous channels, playback
chooses stop, gain adjustment, refill or replacement from the current
resource and queue state. SDL owns the stream handles.
