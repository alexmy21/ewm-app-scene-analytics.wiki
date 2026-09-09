# Bridge ↔ Cortex: separation of concerns and instance topology

The separation line between `ewm-fpga-bridge-v2` and `ewm-cortex-fpga-v2`,
including the multi-instance model and the expert-leader role. This document
is the contract; the code follows it.

Status: **decided** (2026-09-08). Execution plan recorded in the collection
roadmap; see also `GOVERNANCE.md` §13 and
`ewm-cortex-fpga-v2/docs/ARCHITECTURE_V2.md`.

---

## 1. The line in one sentence

**The bridge executes; the cortex decides and remembers.**

- `ewm-bridge` = the **executor**: module pipelines over HLLSets, wire
  protocol, FPGA/sim backends. No state of its own, no persistence, no
  expert identity. Governed by algebra — deterministic given its inputs.
- `ewm-cortex` = the **brain**: context, grounding, persistence, expert
  knowledge. It never executes a pipeline itself; it declares pipelines and
  hands them to a bridge.

Everything else follows from this line.

## 2. Instance topology

Both projects are **multi-instance** by design, but with different fan-out:

```text
                 ┌────────────────────────────┐
                 │  ewm-cortex (role=leader)  │   expert-leader:
                 │  registry · routing · gate │   a cortex configured
                 │  merge · lifecycle         │   to lead
                 └──────────┬─────────────────┘
                            │ declares pipelines (ewm-dsl), reads results
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
   │ ewm-cortex  │   │ ewm-cortex  │   │ ewm-cortex  │   experts:
   │ role=expert │   │ role=expert │   │ role=expert │   one cortex per
   │  context    │   │  context    │   │  context    │   MoE expert
   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘
          │                 │                 │  submit pipeline commands
          └─────────────────┼─────────────────┘
                            ▼
                 ┌────────────────────────────┐
                 │      ewm-bridge            │   executor:
                 │  module graph · runner     │   ONE bridge serves
                 │  sim/physical backends     │   MANY experts
                 └────────────────────────────┘
```

Rules of the topology:

1. **One expert = one `ewm-cortex` instance** (role `expert`): it owns its
   context, its LUTs/views, its grounding matrices, and its persistence.
2. **One `ewm-bridge` can serve multiple experts.** The bridge is a
   multi-tenant executor: pipelines are submitted with an explicit session/
   tenant tag, and the bridge keeps no expert state between commands.
3. **The expert-leader is not a new project.** It is an `ewm-cortex`
   instance configured with `role = leader`: expert registry, routing,
   gate computation, output merging, expert lifecycle. The leader is a
   *specialized configuration*, not a new codebase.
4. Cortex instances may use zero, one, or many bridges; a bridge may be
   dedicated or shared. The binding is configuration, not code.

## 3. What belongs to the bridge (execution only)

- `ewm-hostif` — the wire vocabulary: `ModuleCommand` / `ModuleResponse`,
  `ModuleGraphSpec`, `ModuleDriver`, traps, `ExecutionSite { Host, Fpga }`.
- `ewm-modules` — the module node model: `Slice`, `Gate`, `Ground`,
  `Experts`, `Merge`, `Renorm`; the `Module` trait; `step()` over
  `Stream<Packet>`; cycle accounting.
- `ewm-dsl` — pipeline *declaration* (`Slice → Gate`, ports, edges). The
  bridge parses and validates a declared graph; it does not decide the graph.
- `ewm-runner` — lowers a declared graph into wire commands against a driver.
- `ewm-sim` / `ewm-physical` — the two `ModuleDriver` backends.
- `ewm-core` — the bridge vocabulary only: node/port ids, module kinds, the
  stream handshake, traps — plus **re-exports of `hllset-next-v2`** for the
  soldered invariants (`contracts`, `core`, `lut`, `morphisms`, `ranks`).

Explicitly **not** bridge's business: what the pipeline means, which LUTs to
use, what the ground matrix contains, what to remember, where to persist.

## 4. What belongs to the cortex (decisions and memory)

- `cortex-core` — expert state: context, grounding, routing decisions,
  expert knowledge; the *authoritative* `ContextMatrix` and grounding
  report (the bridge's `Ground` module only executes the declared matrix).
- `context-tree` — the sparse Merkle/atom tree presentation of `S(t)`.
- `lut-view` — views `V_j(H_i) = M(H_i, L_j)` and their cache identity.
- `ewm-git` — persistence: commits of HLLSets + restoration labels.
- `hllset-attn` — attention over the HLLSet context (Q/K/V over the hinge).
- `hllset-repro` — reproducibility/notebook tooling.
- Leader configuration (role `leader`): registry of experts, routing,
  gate computation, merge of expert outputs, lifecycle (spawn/evict).
- The **declaration** of pipelines: cortex builds the `ModuleGraphSpec`
  (which modules, which LUTs, which matrices) and submits it to a bridge.

Explicitly **not** cortex's business: stepping modules, wire handshakes,
simulation cycles, physical backends.

## 5. The communication contract

- Cortex → bridge: `ModuleCommand`s (declare graph, load LUT, step,
  query cycle count). One direction; the bridge never calls back into
  cortex except through responses and traps.
- Bridge → cortex: `ModuleResponse`s (data streams, traps, counts).
- State lives in cortex; the bridge's memory is a scratchpad that may be
  dropped between commands without losing anything that matters.

## 6. Where the current overlap is (and where it goes)

Concrete overlaps found in the gen2 copies, and their resolution:

| Overlap today | Resolution |
| --- | --- |
| `ewm-core::context` (ContextMatrix) and `ewm-core::grounding` live in the bridge | move to `cortex-core` (stage 1 of the bridge sync); the bridge keeps only a `Ground` wire executor |
| `ewm-core` re-implements hashing/inlut/slice/iica/token/key/stream/module | shrink `ewm-core` to bridge vocabulary + re-exports of `hllset-next-v2`; delete the duplicated algebra |
| cortex vendors `hllset-core` and `hllset-materialize` | delete the vendored copies; depend on `hllset-next-v2` path deps (stage 3) |
| cortex builds pipelines ad hoc (`cortex-fpga::golden`) | keep: this is the *declaration* side — legitimate cortex duty, expressed through `ewm-dsl` |
| both talk about "context" (bridge matrix vs cortex tree/views) | bridge: none. cortex: tree + matrix + views, unified in `Context` (stage 4) |

## 7. Definitions

- **Expert** — an `ewm-cortex` instance holding one domain's context and
  knowledge; the unit of specialization in MoE.
- **Leader** — an `ewm-cortex` instance with `role = leader`; owns routing,
  gating, merging, and expert lifecycle. A cortex binary may be expert,
  leader, or both (nested).
- **Bridge** — an `ewm-bridge` instance; a multi-tenant executor of declared
  module graphs, stateless between commands.
- **Session/tenant tag** — the explicit label on every `ModuleCommand` that
  lets one bridge serve many experts without confusion.

## 8. What this means for the two sync projects

- **ewm-fpga-bridge-v2 sync**: remove memory duties (context/grounding out),
  shrink `ewm-core` to vocabulary + re-exports, consume `hllset-next-v2`
  (contracts/core/lut/morphisms/ranks), keep runner/backends/hostif as-is.
- **ewm-cortex-fpga-v2 sync**: add `role` (expert/leader) configuration,
  unify context (tree + matrix + views), de-vendor the foundation crates,
  use the bridge purely as an execution backend, and keep persistence in
  `ewm-git` + `lut-view`.

See the collection roadmap for the step-by-step execution plan.

## 9. The shared substrate — the Apache Arrow case

After the separation, every actor (leader, experts, bridges) can share **the
same memory (or at least the same cache) and the same persistent store**.
Content-addressed IDs make this possible and doable — it is the Apache Arrow
case: an immutable format plus a shared substrate lets actors exchange
*references* instead of *copies*.

### 9.1 Why sharing is safe

Every object in the system is immutable and content-addressed:

- HLLSets → `h:<sha1>` (and `o:`/`r:`/`d:`/`n:` typed prefixes),
- views → `v:<sha1>`,
- LUT nodes → their own typed sketches,
- arbitrary blobs → `hllset-cid` (`h:<sha1>`).

Because nobody can mutate a shared object, there is **no ownership question** —
only references. An actor holds a CID, not a copy. Concurrent readers are
free; concurrent writers are harmless (same content → same key, put is
idempotent and monotone).

### 9.2 The three tiers

```text
L0  actor-local scratch     — a bridge's working memory for one step; disposable
L1  shared cache            — the working set: sketches, LUT nodes, views V(H)
                              eviction = commit to L2 (a local policy, not correctness)
L2  shared persistent store — content-addressed SledStorage / ewm-git; durable truth
```

All tiers are content-addressed. L1 and L2 are shared by all actors; L0 is
private. Nothing in L0 is allowed to be the only copy of anything that
matters.

### 9.3 The zero-copy rule

Actors exchange **CIDs, not payloads**.

- A `ModuleCommand` references its inputs by key (`sketch_key`, `lut_key`);
  the bridge dereferences them from the shared cache/store.
- If the object is resident, no copy happens — the bridge reads it in place
  (or maps it). If not, it is loaded once and cached.
- Payload bytes travel only for ephemeral, not-yet-addressed inputs (the
  first touch during ingest).

This is the wire-protocol consequence of the separation: **the command
vocabulary becomes key-based**, and the bridge becomes a dereferencer of the
shared substrate, not a carrier of data.

### 9.4 What this means for the plan

- **ewm-fpga-bridge-v2 sync**: `ModuleCommand`/`ModuleGraphSpec` gain
  content-key references; the runner resolves keys against the shared store
  (`hllset-storage`); the bridge never owns persistent state, it only
  dereferences.
- **ewm-cortex-fpga-v2 sync**: owns the cache policy (working set, eviction =
  commit) and the store accessor; the leader shares views with experts
  through the same cache — the gate/merge inputs are CIDs, not copies.
- **Coherence**: none needed. Objects never change; only presence changes.
  The store is add-only and content-addressed, so many actors putting the
  same object is idempotent by construction.

## 10. Where state and time live — the loop is stateless too

Every project in the collection is stateless by design, and the Noether
equation is no exception:

```text
H(t) = (S(t), H(t-1), D, R, N)
```

There is no accumulator. `D`, `R`, `N` are **derived** from two snapshots
(the same discipline as "TF stored, rank derived"). `H(t)` is a new
content-addressed value computed from two inputs. Time is a sequence of
immutable snapshots, not a process holding mutable state.

The entire state of the system reduces to two passive things:

1. **the store** — persistent, add-only, content-addressed
   (`hllset-storage` / `ewm-git`); the only component that accumulates, and
   it is data, not a process;
2. **the current pointer** — the CID of the latest `H(t)` (plus per-expert
   keys). That is the whole "memory" an actor needs.

Everything else is recoverable: read the pointer, dereference the store,
resume. Any actor may crash and restart without losing the loop.

Who runs the loop, then? **The driver — the application** (`ewm-app` and its
successors), not a stateful glue:

| Actor | Role in the loop | State |
| --- | --- | --- |
| `hllset-next-v2` | library: pure functions over immutable values | none |
| `ewm-bridge` | executor: dereferences CIDs, steps module graphs | none (L0 scratch only) |
| `ewm-cortex` | pointer holder, cache policy, persistence interface — "remembers" by keeping the current key | the pointer |
| `ewm-app` | **driver**: ingest → `S(t)` → `evolve` → persist → advance the pointer | none (resumes from the pointer) |

Consequence: the driver is stateless between steps. It may be restarted,
replaced, or duplicated; the loop lives in the store, and actors exchange
and advance pointers, not memory. This is the Arrow logic applied to time.

### 10.1 Recovery — the top commit is the pointer

After a crash, resuming is a **read, not a replay**:

```text
1. open the store
2. read the head commit of the commit tree     ← the pointer
3. dereference H(t-1) (and S(t) if persisted)  ← the snapshot
4. resume the loop
```

The pointer is therefore not a process variable — it is the **tip of the
commit DAG** (`ewm-git` head). `D`, `R`, `N` are either persisted as typed
sketches (`r:`/`d:`/`n:`) or derivable from the two commits, so the whole
derivation is reproducible from the tree alone. Restart = checkout head;
there is no replay of events, because every step is already a content-
addressed commit.

## 11. The paramount structure: the content-addressed stack

Everything above reduces to a stack machine, evaluated postfix:

```text
H(t-1) S(t) evolve    →  H(t)         two operands, one function, one result
tokens ingest          →  pr-HLLSet    push data, pop a sketch
sketch LUT materialize →  V(H)         two operands, one result
commit                 →  push onto the commit tree; head = top of stack
crash recovery         →  read the top of the stack
```

- **Evaluation is postfix** — operands first, function, result. The Forth
  frontend (`hllset-forth`) is not an accident: it is the system's native
  syntax. TI calculator, Polish reverse notation, back to the future.
- **Semantics is functional concatenative** — Forth/Joy on immutable values:
  programs are compositions of stack functions; operands are never mutated;
  every operation returns a new content-addressed value. No variables, no
  hidden state — **the stack is the state**.
- **The store is the stack memory**; stack items are CIDs (pointers),
  dereferenced lazily — the Arrow substrate of §9.
- **Time is a stack of snapshots** (§10); recovery is reading the top of the
  stack (§10.1).

Conclusion: the paramount structure of the whole system is the immutable,
content-addressed stack. Everything else — lattices, morphisms, trees,
matrices — is a function this stack applies.

## 12. The Turing machine correspondence

The stack synthesis is the Turing machine decomposition, made immutable and
distributed:

| Turing machine | This system |
| --- | --- |
| tape | the content-addressed store (the commit tree) |
| tape head | the current pointer (head commit / top of stack) |
| state | the current configuration — a CID |
| δ (transition) | the pure stack functions: `evolve`, `ingest`, `materialize`, module steps |
| one step | read (dereference) → compute → write (persist) → advance the head |

Three upgrades beyond the textbook machine:

1. **The tape never erases.** A step does not overwrite; it appends a new
   content-addressed configuration. The entire history *is* the log — no
   separate logging, no undo stack, no journals.
2. **The tape is a memoization table.** Content addressing makes every
   configuration canonical: revisiting it is free, writes are idempotent,
   and there is no coherence problem (§9) — many heads may write the same
   value at once.
3. **The machine is multi-head and distributed.** Leaders, experts, and
   bridges are heads over the same tape; confluence is guaranteed by IICA,
   not by locks.

And recovery is a **head move, not a replay** (§10.1): re-point to any
commit and the machine resumes there. Time travel is a pointer assignment.

Conclusion: we are not merely close to a Turing machine — the system *is* a
Turing machine whose tape never erases. Every step is a theorem — a
content-addressed consequence of the previous configuration — and the
machine's complete history is its own proof.
