# OpenHeilig — recovery, implementation and retail parity

Generated 2026-12-19 · binary checks run

**The retained inventory is accounted for. The game is not finished.** The 17.6% figure measures recovered Linux callable identities in August, not overall progress.

![Recovery, script coverage, playable reach and retail comparisons](progress.png)

## Source recovery · eight retained builds

| Evidence | Result | Meaning |
|---|---:|---|
| October 19 effective inventory | 74,592 / 74,592 (100%) | Every original record has a source form or an external interface. |
| Executable entries | 73,640 | Includes disassembly where C pseudocode was not appropriate. |
| External imports | 952 | Identified as external, not reconstructed local implementations. |
| Original exports with text | 73,548 / 74,592 (98.6%) | Includes 38 warnings; 1,044 original nulls remain recorded. |

Counts checked against the October 19 verification receipt. This is not a new corpus audit. See [recovery and mapping](../engine/docs/workflow.md#complete-retained-build-recovery-and-mapping), [original exports](engine/decompilation-corpus.md) and [identity methods](engine/decompilation-coverage.md).

## Semantic understanding

**No whole-engine percentage is available.** The static script census covers 1,360,204 records. It does not show which branches execute or whether the port reproduces every effect. [Combat](engine/combat-formulas.md) has live checks for specific calculations. The identity study’s zero confirmed names does not mean zero verified behaviours.

## Implementation · playable early alpha

December 2026 [route evidence](../engine/docs/development-status.md): ordinary Seraphim play reached Ancaria Quest 44; ordinary Dwarf play reached Underworld Quest 32. A prepared 4.8 session verified pirate victory and the Quest 37 reload. Neither campaign ending is qualified.

**[Work queue](../engine/docs/full-reimplementation-work-queue.json):** 1 active  ·  25 blocked  ·  172 done  ·  13 pending. Units vary in size and include research and testing. They are not a percentage of the game.

## Verified retail parity · not qualified

In four matched Linux opening pairs, HP, support and motion agreed in all four. Two middle positions differed by `(1,2)` native units. **0/4 frames matched exactly in RGB.** Repeatable engine runs are not comparisons against retail. See the [parity ledger](../engine/docs/parity-ledger.md).

R0: blocked  ·  C0–C1: blocked  ·  Release: blocked

## Identity coverage — retail Linux engine

Measured against `linux1002 — LGP Linux 1.0.02 patched (install/sacred)`, 2026-08-15.

| | Count |
|---|---:|
| Direct-call targets in `.text`, excluding PLT | 11,406 |
| Virtual targets (vtable slots, deduplicated) | 2,413 |
| **Callables (union)** | **13,716** |
| **With any recovered identity** | **2,413 — 17.6%** |
| With none | 11,303 |

By code volume the unidentified region is **84.1% of the bytes** —
unidentified frames are larger on average than identified ones.

### Identity routes

| Route | Yield | State |
|---|---|---|
| Vtable slots (RTTI walk) | 2,413 virtual targets (deduplicated; raw slots are larger — inherited methods share targets) | **Saturated** — `cCreature` exposes 13 slots, the catalogue names 95 methods; the rest are non-virtual |
| Assert strings (`.rodata`) | 130 addresses named by the wider assert-string scan | Open — reaches 131 non-virtual names across 53 classes |
| Doc-derived roles | 251 (address, role) pairs from 31 research docs, 159 distinct addresses (mixed provenance) | Mixed provenance; a joined role is a lead unless its source doc states `install/sacred`-space provenance |

The assert route's full census: 248 `class::method` strings in `.rodata`, 207 referenced exactly once from `.text`, resolving to 131 distinct names across 53 classes — 133 frames, 7.2% of the code. It is *non-virtual* code, precisely what the vtable route cannot see.

**Cross-source agreement** (the measured error rate of inference):

- Armalion symbol catalogue: 34 of 131 names
- RTTI vtable walk at the same address: 18 of 130 named functions, class agrees in all 18
- String-frame disagreement: 4 of 35 multi-string methods (11%) — inlining and adjacent frames
- **Recovered names confirmed by behaviour in the August census: 0.** This is not a count of all behaviour tests.

## Script bytecode semantics

| | Count |
|---|---:|
| Opcodes total | 141 |
| Named by the behaviour table | 116 |
| Named by the compiler's own keyword table | 120 |
| Unnamed — and with **zero records** in the shipped scripts | 25 |
| Static records counted in shipped scripts | 1,360,204 |
| **Records covered by a recovered meaning** | **100%** |

The three naming oracles (handler dispatch, observed behaviour, compiler keywords)
are deliberately redundant. See the [script findings](formats/script-bytecode.md) for operand and execution limits.

## Decompilation corpus — availability by build

Hex-Rays exports, 2026-08-29 (audit 2026-10-12). Private (`analysis/decomp/`, never published);
the counts here are the published audit. *Best-named* includes imports/RTTI-slot
identities and is not live method-behaviour coverage.

| Build | Funcs | Nonempty text | Nulls | Warned | Best-named | Vtables |
|---|---:|---:|---:|---:|---:|---:|
| `linux1002` | 16,004 | 15,453 | 551 | 5 | 3,794 (23.7%) | 2,413 |
| `win228eng` | 9,642 | 9,621 | 21 | 12 | 2,246 (23.3%) | 328 (1,988) |
| `gold228-rus` | 9,636 | 9,615 | 21 | 15 | 2,277 (23.6%) | 328 (2,072) |
| `sacredserver` | 7,653 | 7,236 | 417 | 1 | 896 | not audited |
| `armalion-dec01` | 8,514 | 8,509 | 5 | 0 | 957 (11.2%) | 145 (935) |
| `armalion-us01` | 7,401 | 7,395 | 6 | 0 | 787 (10.6%) | 127 (736) |
| `armalion-sep01` | 7,388 | 7,384 | 4 | 0 | 786 (10.6%) | 127 (736) |
| `demo-usa` | 8,354 | 8,335 | 19 | 5 | 1,889 (22.6%) | 200 (1,341) |

Null bodies are import-table/relocation joins or truncated SEH prologues — none is
counted as successfully decompiled pseudocode. Exported/header-ok is not usable
pseudocode or semantic recovery.

## Cross-binary class matrix

**439 distinct class names over 6 builds** (one column each, private `analysis/rtti/class-sets/class-matrix.tsv`):

| Build | Classes |
|---|---:|
| `linux1002` (Itanium) | 386 (383 primary, with MI secondaries) |
| `win228eng` (MSVC `.?AV` scan) | 325 |
| `gold228-rus` | 325 — byte-identical class set to win228eng |
| `demo-usa` | 268 |
| `armalion-dec01` | 144 |
| `armalion-sep01` | 126 |

323 of 325 — two independent compilers, same class graph.

## Binary checks · static file measurements, not gameplay

Run 2026-12-19 against `donotpublish/install/sacred` (sha256 `8784ae11f876d1c7…`):

| Oracle | Live | Recorded | Status | Note |
|---|---:|---:|---|---|
| `.eh_frame` frames | 8,530 | 8,530 | agrees | frames ≠ callables — one frame can cover a whole interpreter |
| vtable classes (typeinfo) | 318 | 318 | agrees |  |
| vtable slots (raw) | 3,136 | 3,136 | agrees | raw slots; the deduplicated virtual-target census is 2,413 |
| assert-string names | 130 | 130 | agrees | the wider `ident::ident` scan |

All live oracles agree with the recorded expectations.

## Measurement history

| Date | Binary (sha256) | Frames | Vtable classes | Assert names | Drift |
|---|---|---:|---:|---:|---|
| 2026-12-14 | `8784ae11f876…` | 8,530 | 318 | 130 | none |
| 2026-12-19 | `8784ae11f876…` | 8,530 | 318 | 130 | none |

Full history: [`progress-history.json`](progress-history.json).

---
*Provenance: snapshot from `research/engine/decompilation-coverage.md` (2026-08-15)
and `decompilation-corpus.md` (2026-08-29, audit 2026-10-12); live oracles
`tools/binary/ehframe_funcs.py`, `vtables.py`, `assert_names.py`. Regenerate with
`python3 tools/binary/progress_report.py`. Chart: `research/progress.png` (+ `.svg`, vector).*
