<!--
  GEN2 LINE — the ONLY development environment as of 2026-09-07.

  The original collection (`../fractal_manifold/`) is frozen: it remains for
  promotion, demos, and small-scale client installations, and will eventually
  be archived. All new development, refactoring stages, and the migration of
  the application-level projects (ewm-nanolm, ewm-jepa, ewm-vla, …) happen
  here. Unfinished developments from the original line are not carried over
  unless explicitly revived.
-->
# Cross-Project Development Governance

> Status: **active development line (gen2)**. Borrows the
> abstraction from Enzo Lombardi's "Giving a Terminal Agent a Plugin System"
> (one SPI, one manifest, one permission model, one place to reason about
> reach) — *without* its WASM machinery. Our "sandbox" is the Cargo
> dependency graph, feature flags, and the type system.

## 1. The one insight

> plank had five extension points, each solved differently, none aware of the
> others… each is the same shape: run someone else's code, at a moment the
> host chooses, with a defined set of things it may touch.

We have the same disease in workspace form. Every integration point we have —
apps→pipeline, bridge→reference, simulator→reference, app→vendored reference,
backend substitution — is the same shape: **run someone else's code, at a
moment the host chooses, with a defined set of things it may touch.** In Rust
that shape is a **trait + manifest + reach rule**. This document makes all
instances of that shape *one system*.

## 2. Current state: the five pockets

| Extension point | Mechanism today | Problem |
| --- | --- | --- |
| apps → pipeline | path dep on `ewm-dsl` | reach enforced by ad-hoc CI grep |
| bridge ↔ hllset-next-v2 | `crosscheck` feature + private path dep | one-way, but undocumented as a system |
| simulator ↔ hllset-next-v2 | `crosscheck` feature | second, parallel mechanism |
| ewm-cortex-fpga-v2 → reference | **vendored** `hllset-core` copy | nothing checks drift |
| backend substitution | `sim` feature + golden registry | manifest/versioning absent |

Shared components live in four homes and can drift independently:

- hashing constants + murmur3 (`ewm-core`, vendored `hllset-core`,
  `hllset-next-v2/hllset-core`, simulator `fpga-hash`);
- content-key conventions (`content_addr`, `lut-view::view_digest`,
  `ewm-core::ContentKey`);
- token encodings (LE vs `tid{n}`, parsers in three places);
- InLUT models (`ewm-core::InLut`, vendored `materialize::TokenLUT`,
  simulator LUT tiles — some of these are *intentional* golden models);
- two parallel SPIs (`ewm-hostif` high-level, `fpga-hostif` low-level).

## 3. The model: four layers, one direction

```text
┌────────────────────────────────────────────────────────┐
│  CONTRACTS (leaf, std-only, versioned)                 │
│  soldered invariants: P, M, BITS_PER_REG, hashing,     │
│  encodings, Stream/Packet/ModuleKind, port signatures, │
│  content-key conventions, PROTOCOL_VERSION             │
└───────────────────────────┬────────────────────────────┘
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
   hllset-next-v2        ewm-fpga-bridge-v2     hllset-fpga-simulator-v2
   (REFERENCE)        (SPI: ewm-hostif)   (BACKEND: golden FPGA model)
        │                   │
        │     BACKENDS ─────┤  golden registry, sim, physical
        │     (plugins of   │  — each with a manifest
        │      the SPI)     │
        │                   │
        └───────┬───────────┘
                ▼
             ewm-dsl (apps see ONLY this)
                ▼
        apps: ewm-cortex-fpga-v2, ewm-nanolm-fpga, …
```

Layers:

1. **CONTRACTS** — the leaf crate(s). Nothing above may re-declare a soldered
   invariant. One `PROTOCOL_VERSION` (wire) and one `CONTRACT_VERSION`
   (vocabulary) live here.
2. **REFERENCE** — `hllset-next-v2` is the library of record; it depends on
   contracts and implements the algebra.
3. **SPI** — `ewm-hostif` (`Module`, `ModuleDriver`, wire types) depends on
   contracts only.
4. **BACKENDS (plugins)** — golden module registry, `SimModuleDriver`,
   physical driver. Each exposes a **manifest**; selected through one
   `BackendRegistry`. Backends may re-implement internals (the simulator's
   whole point is a golden hardware model) but must **crosscheck** against the
   reference; their re-implementations must never become a second source of
   truth for contracts.
5. **DSL / APPS** — `ewm-dsl` depends on contracts; apps depend on the DSL and
   app-layer crates only. An app never imports a backend, never imports the
   reference.

## 4. One manifest

Every backend crate exposes, in the contracts vocabulary:

```rust
pub struct BackendManifest {
    pub name: &'static str,          // "golden", "sim", "physical"
    pub kind: BackendKind,           // Golden | Sim | Physical
    pub spi_version: u32,            // which ewm-hostif SPI it implements
    pub contract_version: u32,       // which contracts it was built against
    pub capabilities: &'static [Capability],
    // Capability: Configure | Feed | Step | Commit | Evict | Recall | Status
}
```

`BackendRegistry::select(capabilities)` is the **only** place a backend is
chosen. The DSL-first rule becomes a capability rule: an app asks for
capabilities, never for a crate.

## 5. One permission model (reach)

Dependency direction is the permission system. The table below is **normative**
and is checked mechanically in CI (see §7).

| Crate layer | May depend on | May NOT depend on |
| --- | --- | --- |
| contracts | nothing (std-only) | anything |
| reference (hllset-next-v2) | contracts (+ its own crates) | SPI, backends, apps |
| SPI (ewm-hostif) | contracts | reference, backends, apps |
| modules (ewm-modules) | contracts + SPI | backends, apps |
| DSL (ewm-dsl) | contracts | SPI, backends, apps |
| backends | SPI + reference (reference only behind `crosscheck`, test-gated) | DSL, apps |
| apps | DSL + app-layer crates | SPI internals, backends, reference |

Invariants:

- **crosscheck deps are feature-gated, test-only, one-way.** No production
  path from an app to the reference, and no cycle.
- **contracts stay std-only.** This is what lets every workspace share them
  without feature negotiation.
- **vendoring is forbidden unless a copy carries a provenance field** (source
  repo + commit + the crosscheck that pins it). The `ewm-cortex-fpga-v2` vendored
  `hllset-core` is the current example to migrate.
- **apps may depend on the reference algebra library** (`hllset-core`,
  `hllset-materialize`) **for structural types and crosscheck tests, but never
  on operational backends** (bridge module executors, simulator drivers).
  Using an HLLSet *type* to present or persist a sketch is not executing an
  operation (ARCHITECTURE_V2 §4).

## 6. Change propagation

1. **Build order is upstream-first, mechanically:** contracts → reference →
   SPI/modules → backends → DSL → apps. A change in layer N is landed and
   tested before layer N+1 consumes it.
2. **Version policy.** Contract change ⇒ `CONTRACT_VERSION` bump; wire change
   ⇒ `PROTOCOL_VERSION` bump. Additive changes bump the patch component;
   breaking changes bump the minor. Backends declare the versions they target;
   `BackendRegistry` rejects mismatches.
3. **Development mode = path deps.** All three workspaces pin the contracts
   crate by path while the layers are in flux.
4. **Stabilized mode = semver publish.** When a layer freezes, publish to
   crates.io (or a git tag) and switch consumers to version requirements.
5. **One change set may touch multiple workspaces** — the lockfiles of all
   affected workspaces are updated in the same commit.

## 7. One place to reason: the compatibility matrix

A shared CI workflow (one file, run by all three repos, or a separate
`ewm-integration` repo) asserts the reach table (§5) and runs:

| Gate | What it proves |
| --- | --- |
| `contracts` unit tests | the soldered invariants are self-consistent |
| reference × contracts | hllset-next-v2 builds and passes against the pinned contract version |
| bridge `crosscheck` | ewm-core hashing/InLUT bit-exact vs reference |
| simulator `crosscheck` | FPGA golden tiles bit-exact vs reference |
| bridge default | SPI + golden modules + DSL laws, no hostif leakage |
| app × DSL | every app builds against the DSL without seeing a backend |
| matrix sweep | on contract change, all of the above run together |

`cargo tree` assertions implement §5: for each crate layer, fail if a
forbidden edge appears (this replaces today's ad-hoc greps).

## 8. Where each shared component lives

| Component | Canonical home | Consumers | Notes |
| --- | --- | --- | --- |
| P, M, BITS_PER_REG, hashing | **contracts** | all | simulator keeps `fpga-hash` as a golden model, crosschecked |
| token encodings + parsers | **contracts** | all | LE and `tid{n}` both first-class |
| `Stream`/`Packet`/`ModuleKind`/ports | **contracts** | SPI, modules, DSL, apps | wire vocabulary, one definition |
| content-key conventions | **contracts** | all | `h:`/`v:`/`o:`/`d:`/`r:`/`n:` prefixes |
| `PROTOCOL_VERSION` | **contracts** | SPI + backends | bumped on wire change |
| InLUT | reference + golden models | bridge, apps | re-implementations must crosscheck |
| `Module`/`ModuleDriver` SPI | `ewm-hostif` | backends, apps | high-level SPI |
| low-level FPGA SPI | `fpga-hostif` | bridge wrapper | merge with ewm-hostif is a later decision |
| LatticeState/CommitView/Noether | `ewm-git` (app-layer) | apps | above the bridge, store-agnostic |

## 9. What we deliberately do NOT borrow

- **WASM sandboxing, process isolation, hot-swap.** Compile-time dependency
  discipline + features + the type system are our sandbox.
- **Runtime plugin loading.** Backends are chosen at compile time (features)
  or through the registry in-process; no dynamic linking.
- **A monorepo workspace.** The three workspaces stay separate — their
  isolation is the architecture's core value. The contracts crate is the
  bridge between them.

## 10. Migration stages

1. **[x] This document** — the agreed model.
2. **[~] Extract the contracts crate** (in `hllset-next-v2`, upstream-first).
   Done so far: `hllset-next-v2/crates/hllset-contracts` created (hashing,
   encodings, module vocabulary, `Stream`, `BitAddress`, `PROTOCOL_VERSION`,
   `CONTRACT_VERSION = 2`) with 20 tests; `ewm-core` re-exports it;
   **`hllset-core` re-exports it** (73 tests, constants aliased, plus
   `HLLSet::bit_addresses()`); the **vendored `hllset-core` in
   `ewm-cortex-fpga-v2` re-exports it** (73 tests); bridge crosscheck 35/35.
   Remaining: simulator `soldered.rs`.
3. **[ ] Backend manifests + `BackendRegistry`** in `ewm-hostif`; golden/sim
   expose manifests; apps select by capability.
4. **[ ] Shared CI** — reach assertions (`cargo tree`) + the compatibility
   matrix, replacing the ad-hoc grep checks.
5. **[ ] Publish path** — when a layer freezes, semver it and switch consumers
   from path to version.

## 11. Notebooks

The legacy notebooks (14–17) were **discharged** from the gen2 line on
2026-09-07; they remain available in the frozen collection for promotion and
demos. A new notebook set will be authored **aligned with the gen2
architecture** — its number and contents follow the crates/modules as they
land (design and implementation notes for some crates/modules are still to be
discussed and will drive those notebooks).

The gen2 set (`hllset-next-v2/_DOCS/notebooks/01..06`, Rust/evcxr) is the
**system** notebook set. Application-level demos live in their own projects,
not in `hllset-next-v2`. The first one, on 2026-09-09, is the Python notebook
**`ewm-app-scene-analytics/notebooks/01_vllm_scene_change_hllset.ipynb`**
(new project `ewm-app-scene-analytics`) — a demo of LMM ↔ ewm-app
collaboration. It extracts 100 frames from a 10-scene clip, runs the **vLLM
line** (DeepSeek-OCR's CLIP-L vision tower in the `deepseek-ocr` conda env;
per-frame patch encodings → centered cosine similarity) and the **HLLSet
lattice line** (patch quantization to `tid{n}` tokens → `HLLSet` per frame
through the gen2 `hllset` CLI → BSSτ between consecutive frames), and plots
both `[0,1]` similarity series — the lowest points mark the scene changes.
It then adds the **moving-average model** (the stock-trading trick in HLLSet
space): n-gram trailing unions of HLLSets as short/long moving averages, with
the fast 1-gram line crossing below the slow 5-gram MA at every scene cut
(9/9 detected). Run it with the `deepseek-ocr` Jupyter kernel.

## 12. Operational vs structural/persistence (2026-09-07)

Operational duties belong to the trio (`hllset-next-v2`,
`hllset-fpga-simulator-v2`, `ewm-fpga-bridge-v2`) — governed by algebra.
Structural and persistence duties belong to `ewm-cortex-fpga-v2` —
presenting and persisting algebraic structures in memory and in a persistent
store. The target architecture, the app crate map, the GroundModule
option-A decision, and the migration stages are recorded in
`ewm-cortex-fpga-v2/docs/ARCHITECTURE_V2.md`.

## 13. Bridge ↔ Cortex separation (2026-09-08)

`ewm-fpga-bridge-v2` executes; `ewm-cortex-fpga-v2` decides and remembers.
Both are multi-instance: one expert = one cortex instance (`role = expert`);
one bridge serves many experts; the expert-leader is a cortex instance
configured with `role = leader` — not a new project. The separation contract,
instance topology, communication rules, and the overlap-resolution table are
recorded in `BRIDGE_CORTEX_SEPARATION.md` (collection root).

## 14. Next session (2026-09-09)

The session boundary and the orientation for the next session — `ewm-app`
integration testing (an LLM + `ewm-cortex-fpga-v2` as the side-car context/
memory back-end) — are recorded in `NEXT_SESSION.md` (collection root). It
is the first file to read on restart, before this document.
