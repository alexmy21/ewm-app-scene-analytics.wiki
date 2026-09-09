# Letter to the next session — ewm-app integration testing

**Date:** 2026-09-09 (end of the gen2 sync session)
**From:** the session that de-vendored `ewm-cortex-fpga-v2`, landed the
roles + `SimModuleDriver`, and unified the cortex `Context`.
**To:** the session that runs `ewm-app` end-to-end against a real LLM.

Welcome back. This file is the session boundary: read it first, then restore
the rest of the context from the disk in the order given in §1. The disk is
our shared memory — do not trust a summary; the documents below are the
contract.

---

## 1. Context-restore chain (read in this order)

```text
1. this file                                    — what to do next
2. GOVERNANCE.md                                — the collection's rules (repo root)
3. BRIDGE_CORTEX_SEPARATION.md                  — §1–§12: the line, the stack,
                                                 the Turing machine, the shared
                                                 substrate (repo root)
4. ewm-cortex-fpga-v2/docs/ALGEBRAIC_FOUNDATION.md  — the algebra (incl. LUT lattice)
5. hllset-next-v2/_DOCS/dev/HLLSET_DEVELOPER_GUIDE.md — operational contracts
6. ewm-cortex-fpga-v2/docs/ARCHITECTURE_V2.md   — target architecture + session status
7. per-project READMEs                          — crate maps and quickstarts
```

Collection root: `/home/alexmy/SGS/SGS_lib/fractal_manifold_gen2`.
All four projects are committed and pushed (SSH remotes):

```text
hllset-next-v2             git@github.com:alexmy21/hllset-next-v2.git
hllset-fpga-simulator-v2   git@github.com:alexmy21/hllset-fpga-simulator-v2.git
ewm-fpga-bridge-v2         git@github.com:alexmy21/ewm-fpga-bridge-v2.git
ewm-cortex-fpga-v2         git@github.com:alexmy21/ewm-cortex-fpga-v2.git
```

**Baseline to verify first** (all were green at handoff):

```text
hllset-next-v2            cargo test --workspace              → 245 passed
hllset-fpga-simulator-v2  cargo test --workspace              → 101 passed
                          (crosscheck features: hllset 34, ingest 20, materialize 14)
ewm-fpga-bridge-v2        cargo test --workspace              →  59 passed
ewm-cortex-fpga-v2        cargo test --workspace              → 149 passed
```

If any number is lower, something regressed; fix that before starting new work.

---

## 2. The next task

**Integration testing by running `ewm-app`.**

`ewm-app` = an LLM + `ewm-cortex-fpga-v2`, composed as:

```text
        ┌────────────────────────────┐
        │  LLM                       │  DeepSeek-OCR · LeCun JEPA · local DeepSeek coder
        │  (produces tokens)         │
        └────────────┬───────────────┘
                     │ token stream (fire-and-forget, never blocking)
        ┌────────────▼───────────────┐
        │  ewm-app (the driver)      │  stateless; runs the Noether loop
        │  ingest → S(t) → evolve    │
        │  → persist → advance head  │
        └────────────┬───────────────┘
                     │ CIDs, wire commands
        ┌────────────▼───────────────┐
        │  ewm-cortex-fpga-v2        │  side-car: context management +
        │  (Context, ewm-git, views) │  historical memory / persistence
        └────────────────────────────┘
```

**The side-car role** (the sentence to keep in front of you): ewm-cortex
stays *behind* the LLM. The LLM never waits on it; the cortex never sits in
the inference path. It serves as the context manager and the historical
memory/persistence back-end — it decides and remembers (separation contract
§1); the bridge (under it) executes when a pipeline is declared.

---

## 3. The contract the integration test must obey

These are non-negotiable; they are the algebra we spent the session proving.

1. **The loop is stateless** (§10). `H(t) = (S(t), H(t-1), D, R, N)` is a
   pure function between snapshots. The only state is the **store + the
   current pointer**; the pointer is the **head of the commit tree** (§10.1).
   Crash recovery = read the head, dereference, resume. No replay.
2. **Actors exchange CIDs, not payloads** (§9). LUTs, sketches, and views
   travel by content address; payload bytes only on first touch (ingest).
3. **The bridge executes; the cortex decides and remembers** (§1). The app
   must go through `SimModuleDriver` wire commands — never step a module
   directly (the wiring already does this in `cortex-fpga`; keep it).
4. **One bridge serves many experts; the leader is a cortex configuration**
   (§2, §7). Roles exist: `cortex_core::{Role, CortexConfig, Leader}`.
5. **Every token collection has its HLLSet; every HLLSet declares its
   restoration rule** (correspondence rule, ALGEBRAIC_FOUNDATION §1.3).
6. **Immutability at boundaries** — mutation only inside procedures; values
   crossing a boundary are content-addressed (procedure-scope rule).
7. **Dual token encodings are both first-class**: `tid{n}` (nanoLM/cortex)
   and 4-byte LE (notebook-08). Be explicit in every test which one you use.
8. **TF is stored, ranks are derived; D/R/N are derived, never accumulated.**

---

## 4. Draft integration test plan (in order)

1. **Deterministic LLM stub first.** Do not start with a real model. A
   scripted token stream (`Vec<Vec<TokenId>>` turns) makes every assertion
   reproducible. Local DeepSeek coder is the first *real* candidate;
   DeepSeek-OCR and JEPA only if they are actually available locally.
2. **Smoke loop.** App ingests one turn → cortex commits to `ewm-git` →
   head advances → `Context::full_image_tokens()` is non-empty. Assert the
   commit exists and `view(repo, head)` agrees with the tree diff.
3. **Recovery test.** Kill the side-car mid-stream, restart, read the head,
   resume. Assert no replay and no duplicated commits (same content = same
   key ⇒ idempotent).
4. **Side-car async test.** The LLM produces N turns while the cortex is
   still committing; the LLM never blocks. Sync barrier only inside the test
   harness.
5. **Multi-instance test.** One leader + two experts + one bridge. One
   bridge serves both experts (tenant isolation via the `ModuleGraphSpec`
   per submission). Leader `route` returns both, `merge` returns the sorted
   union.
6. **Grounding test.** Run a turn through `ContextMatrix` + `recommend`;
   assert novel tokens are flagged and τ/ρ land in the report; declare the
   report into a bridge `GroundModule` config and assert the wire executor
   passes it through verbatim.
7. **Zero-copy check.** Two app processes (or two threads) share one store;
   both address the same view by CID; no bytes are copied for already
   resident objects.

---

## 5. Recommended decisions for the new session

Adopt these or consciously override them; they mirror the TRANSITION.md
pattern. Recommendations first.

- **Q1 — Which LLM first?**
  *Recommended:* a deterministic scripted token stream, then local DeepSeek
  coder. Only then DeepSeek-OCR / JEPA if locally real.
- **Q2 — Where does `ewm-app` live?**
  *Recommended:* a new **binary crate inside `ewm-cortex-fpga-v2`**
  (`crates/ewm-app`) for now — fastest path to an integration harness. A
  separate `ewm-app` project can be split out later when the app-level line
  starts (governance migration stages).
- **Q3 — Side-car protocol: sync or async?**
  *Recommended:* **async fire-and-forget** from the LLM's point of view;
  the app polls the commit head. A synchronous barrier exists only in tests.
- **Q4 — How often to persist?**
  *Recommended:* every turn. Ingestion is the only automatic commit
  (`ewm-git` already skips no-change passes).
- **Q5 — Leader routing increment?**
  *Recommended:* keep "route to all experts + lattice-join merge" for this
  session. TF-weighted routing is a later increment and must be derived,
  not stored.

---

## 6. Working rules and pitfalls (from this session)

- **Code is disposable; the algebra is the contract.** When in doubt,
  re-derive from `ALGEBRAIC_FOUNDATION.md`, not from an old function body.
- **Matrix equality is semantic.** `ContextMatrix` merge can produce
  different node insertion orders; compare sorted node sets and cell
  weights, not raw `==` (we fixed this twice — bridge CRDT test, then the
  unified `Context::join` test).
- **`hllset_core::HLLSet` has no `PartialEq`.** Compare bitmaps/popcounts,
  or content keys — never `==` on sketches (this bit the de-vendor).
- **The vendored copies are gone.** If you see `crates/hllset-core` or
  `crates/hllset-materialize` anywhere under `ewm-cortex-fpga-v2`, that is
  a regression. The foundation lives only in `hllset-next-v2`.
- **Notebooks are discharged** from gen2 until crate/module discussions
  produce new ones aligned with the gen2 architecture.
- **Push after each phase**; remotes are SSH (the HTTPS auth failure is a
  known trap).
- **`ewm-app` must not import bridge internals** beyond the DSL + hostif
  wire vocabulary (the CI dependency-graph rule applies to apps too).

## 7. Handoff checklist (what "done" means)

- `ewm-app` runs against a deterministic stub AND one real local LLM.
- Crash/restart test passes (recovery = read head, no replay).
- Multi-instance test passes (1 leader, 2 experts, 1 shared bridge).
- Grounding report passes through the bridge's `GroundModule` wire executor.
- All four workspaces still green at the baselines above.
- This file's §5 decisions recorded (accepted or overridden) in the session
  notes appended to `GOVERNANCE.md` or `ARCHITECTURE_V2.md`.

Good luck — the machine is built; now it needs a driver.

---

## Session result (2026-09-09 — executed)

This session ran the plan. Done:

- **ewm-app** landed as `ewm-cortex-fpga-v2/crates/ewm-app` (lib + CLI).
  Driver = `CortexApp`: ingest → S(t) → evolve → persist → advance head,
  recovery = `CortexApp::open` (read head, no replay). Runs against the
  deterministic stub AND `ollama run deepseek-coder:6.7b`.
- **cortex-fpga** gained `BridgeExecutor` (one bridge serves many
  submissions), `run_ground_passthrough` (GroundModule wire executor,
  verbatim), and `LutFamily`.
- **Integration tests** (all green, §4 order): smoke loop, recovery,
  side-car async, multi-instance, grounding pass-through, zero-copy, plus
  dual-encoding and stub-replay.
- **Baselines:** 245 / 101 / 59 green; ewm-cortex-fpga-v2 now **158**
  (149 + 9 ewm-app).
- **§5 decisions:** accepted as recommended (recorded in
  `ewm-cortex-fpga-v2/docs/ARCHITECTURE_V2.md`).
- **Pushed:** all four repos are committed and pushed to their SSH remotes
  (the bridge and simulator sync passes were committed in this session —
  they had been left in the working trees).

---

## Session result (2026-09-09 — scene-analytics demo, second phase)

Follow-up assignment: demo LMM/vLLM ↔ ewm-app collaboration as a notebook.

- Built **`ewm-app-scene-analytics`** (new project, public GitHub repo,
  SSH remote) — `hllset-next-v2` stays clean (system notebooks only).
- Notebook: `ewm-app-scene-analytics/notebooks/01_vllm_scene_change_hllset.ipynb`
  (deepseek-ocr kernel, executed green, figures embedded). Contents:
  1. vLLM line — DeepSeek-OCR CLIP-L vision tower, 256×1024 patch encodings
     per frame, centered cosine → [0,1] (Pearson 0.94 with the lattice line).
  2. HLLSet lattice line — patch quantization → tid tokens → HLLSet/frame
     via the gen2 hllset CLI → BSSτ (9/9 cuts).
  3. Moving-average (stock-trading) model — n-gram trailing unions of
     HLLSets; fast 1-gram crosses below the slow 5-gram MA at cuts (9/9).
  4. Noether D/R/N multi-expert model — H(t) = (S(t), H(t-1), D, R, N)
     decomposition as three experts (|D|/|R∪N|, 1−BSS(R_t,R_{t-1}),
     |N|/|R∪D|), ranked by separation accuracy, weighted into one decision
     line (z-scores) — 9/9 cuts.
  5. Real-footage run (cat clip) as the secondary sanity check.
- Recorded in GOVERNANCE.md §11: application notebooks live in their own
  projects; hllset-next-v2 is the system notebook set.

### Open directions (user's closing observation, to pick up later)

HLLSet is a set by behaviour, so it extends naturally to:

- **Bayesian analysis** — BSSτ = |A∩B|/|B| is already a conditional measure;
  lattice union/intersection are the evidence combinators; inscribe =
  likelihood, materialize = posterior over the token space.
- **Markov chains** — content-addressed keys are the states; the Noether
  D/R/N counts give the empirical transition matrices; the Noether loop is a
  walk on the lattice.
- Statistical methods on top: entropy over popcounts, Jaccard/BSS metric
  spaces (clustering, kernels, graphs), bitwise OR/AND as the Boolean
  lattice's fuzzy-logic/tropical-algebra basis.

No code written for these yet — the notebook stops at the three experts by
agreement ("enough for this notebook").
