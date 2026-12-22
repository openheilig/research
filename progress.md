# OpenHeilig — recovery, implementation and retail parity

Generated 2026-12-22 · binary checks run

**The retained inventory is accounted for. The game is not finished.** The 17.6% figure measures recovered Linux callable identities in August, not overall progress.

![Recovery, script coverage, playable reach and retail comparisons](progress/progress.png)

## Evidence inventories

S/I versions **4/4** · snapshot `24ac75bdd9da` · 2026-12-22

These are **documented lower bounds**, not estimates of game completion. Supported counts include inferred assessments. Reviewed counts are separate. A dash means no denominator. Unmapped owners stay in the global total.

[Semantic evidence](assessments/semantics.json) · [Method](engine/progress-method.md) · [Behaviour catalogue](https://github.com/openheilig/engine/blob/main/docs/behaviours.json) · [History](#inventory-history)

| Threshold | Supported / inventory | Reviewed | Native bytes / inventory | Reviewed bytes |
|---|---:|---:|---:|---:|
| S0+ Recovered | 14,740/14,740 (100%) | 242/14,740 (1.6%) | 6,726,015/6,726,015 (100%) | 881,045/6,726,015 (13.1%) |
| S1a+ Structural identity | 2,848/14,740 (19.3%) | 242/14,740 (1.6%) | 2,196,329/6,726,015 (32.7%) | 881,045/6,726,015 (13.1%) |
| S1b+ Purpose identified | 473/14,740 (3.2%) | 242/14,740 (1.6%) | 1,358,837/6,726,015 (20.2%) | 881,045/6,726,015 (13.1%) |
| S2+ Mapped | 26/14,740 (0.2%) | 26/14,740 (0.2%) | 25,640/6,726,015 (0.4%) | 25,640/6,726,015 (0.4%) |
| S3+ Understood | 17/14,740 (0.1%) | 17/14,740 (0.1%) | 1,975/6,726,015 (<0.1%) | 1,975/6,726,015 (<0.1%) |
| S4+ Verified | 3/14,740 (<0.1%) | 3/14,740 (<0.1%) | 143/6,726,015 (<0.1%) | 143/6,726,015 (<0.1%) |
| S5+ Specified | 1/14,740 (<0.1%) | 1/14,740 (<0.1%) | 10/6,726,015 (<0.1%) | 10/6,726,015 (<0.1%) |
| I0+ Assessed | 67/68 (98.5%) | 0/68 (0%) | — | — |
| I1+ Partial | 63/68 (92.6%) | 0/68 (0%) | — | — |
| I2+ Functional | 57/68 (83.8%) | 0/68 (0%) | — | — |
| I3+ Integrated | 25/68 (36.8%) | 0/68 (0%) | — | — |
| I4+ Regression tested | 15/68 (22.1%) | 0/68 (0%) | — | — |
| I5+ Retail verified | 0/68 (0%) | 0/68 (0%) | — | — |

### Identity evidence

**2,375 structural only · 473 with an identified purpose.** S1a includes S1b. Class and virtual slot alone never establish purpose. An inferred name is not a verified behaviour.

The original Linux export has 3,794 best-named records. 1,261 are outside the gameplay cohort. Documented roles also cover unnamed owners. Overlapping sources on eligible owners: Armalion name: 52, RTTI: 2,410, assert: 130, cross-build: 6, documented: 377, symbol: 11.

The August call-target census uses a different denominator. Earlier snapshots did not split S1.

### Research corpus

**75 research files · 1,708 findings · 74,592 original records in 8 builds.** Only explicit assessments contribute above S1b. The index includes negative and superseded results.

**426 positive assessments across 377 distinct Linux owners.** Each owner contributes its bytes once. Branch assessments by scope, including overlapping studies: S1: 88, S2: 145, S3: 121, S4: 26, S5: 1.

Of 408 eligible exact-start candidates, 4 await triage. [Citation review](assessments/citation-review.tsv) withheld credit for 55 ambiguous or negative leads. Interior references alone do not qualify.

Inferred finding categories (one per log entry): correction: 175, implementation: 83, measurement: 317, method: 32, missing body: 2, negative result: 183, open or proposed: 36, reported observation: 878, retrospective: 2.

<details><summary>Source families, research units and overlapping signals</summary>

Source files: assessment registry: 7, build comparison: 5, correction: 1, design: 1, engine study: 7, experiment: 2, findings: 1, format study: 12, generated catalogue: 11, index: 6, method: 4, native investigation: 15, open questions: 1, proposal: 2.

Indexed units: assessment: 302, balance consumer: 348, balance field: 361, balance offset: 361, citation review: 179, combat art: 152, compiler keyword: 120, cross-build role: 6, dialogue: 1,026, dispatch case: 124, finding: 1,708, later reading: 10, method: 259, opcode profile: 254, prose: 4,604, resource comparison: 8, script API: 62, setting: 56, skill family: 32, topic: 8.

2,001 references to log IDs. Finding signals (overlapping, not verdicts): correction: 356, descriptive: 139, empty: 2, implementation: 476, negative: 855, open: 547, profile: 119, proposal: 434, runtime: 417, static: 389, verification: 701.

**113 opcodes occur in the static records.** The 116 combined readings include unused opcodes. Compiler names and later proposed readings are indexed separately.

Balance keys: 343 with file offset and global, 18 offset only, 5 global only.

Finding topics (overlapping): ai: 56, arts: 250, audio: 115, build: 365, campaigns: 545, characters: 1,094, combat: 379, execution: 368, format: 1,010, identity: 284, items: 424, lifetime: 158, method: 871, mounts: 44, movement: 805, npcs: 353, platform: 565, rendering: 1,028, saves: 388, tooling: 792, ui: 366, world: 752.

</details>

Code references: interior: 1,596, start: 894, unresolved: 620. 552 distinct candidate Linux owners. An address inside a span is not an entry point or proof that the builds match.

See [classification rules](engine/progress-method.md#corpus-classification) and the [findings log](log/README.md).

**11,892 eligible owners have no credit beyond recovery.** An S4 or S5 count of zero means no whole-function evidence at that level in this inventory, not zero research.

Original Linux owners only. Other builds and supplements do not add gameplay units. Excluded: aliases: 2, imports/PLT: 1,099, runtime: 163.

Indexed examples, not exhaustive totals: constant: 1, correspondence: 1, field: 1, format: 2, opcode: 1, state: 2.

Owners graded from branch evidence only (capped at S1): S1: 81, S2: 130, S3: 104, S4: 23, S5: 1.

138 explicit function-to-behaviour links. Evidence modes: fixture: 17, isolated: 2, ordinary: 46, unknown: 3.

Documented differences: **20**. Context only (no automatic credit): queue: 211, regression: 3, scenario: 4.

### Subsystem coverage

S columns count assigned native owners, not every function a subsystem might need. I columns count catalogued behaviours. Unknown I levels have no credit and are not proven missing.

| System | S1a+ | S1b+ | S3+ | S4+ | S5+ | I2+ | I3+ | I4+ | I5 | Unknown I |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| world | 36/36 | 36/36 | 2/36 (5.6%) | 0/36 (0%) | 0/36 (0%) | 3/4 (75.0%) | 2/4 (50.0%) | 2/4 (50.0%) | 0/4 (0%) | 0 |
| movement | 33/33 | 33/33 | 2/33 (6.1%) | 0/33 (0%) | 0/33 (0%) | 5/5 (100%) | 2/5 (40.0%) | 1/5 (20.0%) | 0/5 (0%) | 0 |
| combat | 16/16 | 16/16 | 2/16 (12.5%) | 0/16 (0%) | 0/16 (0%) | 4/5 (80.0%) | 2/5 (40.0%) | 2/5 (40.0%) | 0/5 (0%) | 0 |
| characters | 34/34 | 34/34 | 2/34 (5.9%) | 0/34 (0%) | 0/34 (0%) | 4/4 (100%) | 2/4 (50.0%) | 1/4 (25.0%) | 0/4 (0%) | 0 |
| arts | 18/18 | 18/18 | 2/18 (11.1%) | 0/18 (0%) | 0/18 (0%) | 4/5 (80.0%) | 2/5 (40.0%) | 2/5 (40.0%) | 0/5 (0%) | 0 |
| items | 41/41 | 41/41 | 2/41 (4.9%) | 0/41 (0%) | 0/41 (0%) | 4/4 (100%) | 3/4 (75.0%) | 1/4 (25.0%) | 0/4 (0%) | 0 |
| ai | 11/11 | 11/11 | 0/11 (0%) | 0/11 (0%) | 0/11 (0%) | 3/4 (75.0%) | 1/4 (25.0%) | 0/4 (0%) | 0/4 (0%) | 0 |
| campaigns | 28/28 | 28/28 | 1/28 (3.6%) | 1/28 (3.6%) | 1/28 (3.6%) | 9/12 (75.0%) | 6/12 (50.0%) | 3/12 (25.0%) | 0/12 (0%) | 1 |
| npcs | 6/6 | 6/6 | 1/6 (16.7%) | 0/6 (0%) | 0/6 (0%) | 2/3 (66.7%) | 1/3 (33.3%) | 1/3 (33.3%) | 0/3 (0%) | 0 |
| mounts | 6/6 | 6/6 | 0/6 (0%) | 0/6 (0%) | 0/6 (0%) | 3/4 (75.0%) | 0/4 (0%) | 0/4 (0%) | 0/4 (0%) | 0 |
| saves | 22/22 | 22/22 | 0/22 (0%) | 0/22 (0%) | 0/22 (0%) | 2/3 (66.7%) | 2/3 (66.7%) | 1/3 (33.3%) | 0/3 (0%) | 0 |
| rendering | 49/49 | 49/49 | 2/49 (4.1%) | 1/49 (2.0%) | 0/49 (0%) | 5/5 (100%) | 0/5 (0%) | 0/5 (0%) | 0/5 (0%) | 0 |
| audio | 8/8 | 8/8 | 0/8 (0%) | 0/8 (0%) | 0/8 (0%) | 5/5 (100%) | 0/5 (0%) | 0/5 (0%) | 0/5 (0%) | 0 |
| ui | 69/69 | 69/69 | 1/69 (1.4%) | 1/69 (1.4%) | 0/69 (0%) | 4/5 (80.0%) | 2/5 (40.0%) | 1/5 (20.0%) | 0/5 (0%) | 0 |
| unmapped | 2,471/14,363 | 96/14,363 | 0/14,363 (0%) | 0/14,363 (0%) | 0/14,363 (0%) | — | — | — | — | 0 |

### Graft file coverage

**1,539/1,539 (100%)** eligible files at the 2026-12-22 index snapshot. engine 1,232/1,232 · research 83/83 · tools 224/224.

This counts hash-matched files across the three private integrations, including metadata-only records. It excludes the separate private allowlist. It does not measure resolved links, native ownership, understanding or parity. Run `./doctor graft` for live coverage.

### Source resolution

**7,195 source mentions** at the 2026-12-22 index snapshot. Status and category count the same mentions. Neither adds S/I credit.

Queue: 137 of 892 distinct declared evidence paths need review. Counted 603 mirrored mentions once. This snapshot includes logs, text and directories omitted by earlier filename scans. Examples are not dependencies.

Status: ambiguous 47 · archived 96 · example 11 · external 138 · generated 3 · historical 2,000 · inferred 1,090 · missing 6 · retail 39 · unresolved 1,177 · verified 2,588

Category: ambiguous 3 · archived 96 · debug-name 55 · example 11 · external 138 · git-path 94 · historical 1,860 · inferred 1,015 · local-directory 1 · missing 6 · outside-scope 25 · retail 39 · retained-scratch 34 · rtti-export 9 · run-digest 2 · run-relative 66 · stale-anchor 7 · unbound-artifact 536 · unbound-basename 325 · unbound-digest 2 · unbound-path 140 · unverified-scratch 142 · verified 2,586 · withdrawn-export 3


### Armalion evidence rechecks

Of 21 historical claims selected for follow-up: 15 reproduced, 5 partially supported, 1 open. These are new observations, not restored originals, semantic credit or retail parity. The original path gaps remain visible.

Second pass on 6 partial claims: 1 reproduced, 5 partial, 0 open. These results are included above, not added to the total.

**Port repeatability, not native parity.** Two isolated runs matched across 18 frames, 8 equipped orientations and 10 movement requests. These two runs sampled only the port.

**Mesh directory verification complete:** both historical readers were tested on all 440 non-sentinel meshes. The old reader accepted none; the corrected reader accepted all. The identities of the original seven samples remain unknown.

### Armalion baseline: release position unrecorded

Scenery displacement in pixels after a click at (660, 395) on a 1024×768 viewport. Original Windows builds ran under Wine. This measures screen motion, not world speed or pause timing.

| Build | Original (x, y) | Port (x, y) |
|---|---:|---:|
| September | (-153, -9) | (-135, -12) |
| December | (-154, -9) | (-135, -12) |

### Armalion: matched release view

At (660, 395), compare scenery displacement in pixels when the camera has moved the same distance at button release. The original held the button for 120 ms. Matching the view does not establish equal elapsed time or general movement parity.

| Build | Camera x at release (px from start) | Original (x, y) | Port (x, y) |
|---|---:|---:|---:|
| September | 7 | (-154, -9) | (-154, -9) |
| December | 0 | (-148, -9) | (-148, -9) |

### Armalion: elapsed road movement

Replay starts from the measured pre-click clock. Input and raw frame intervals drive the port, not the original positions. Times are relative to the pre-click frame. The check covers the selected road and builds, not host performance or other routes.

| Build | Frames | First / last motion (ms) | Position / camera errors | Speed and distance pairs | Float32 errors | Clean exit |
|---|---:|---:|---:|---:|---:|---|
| September | 60 | 103.4 / 1270.8 | 0 / 0 | 49 | 0 | Yes |
| December | 60 | 116.6 / 959.5 | 0 / 0 | 52 | 0 | Yes |


### Inventory history

Compare within a version. A version change can add units without a regression. Full cumulative counts, review status and byte weights for each subsystem are in the history file.

| Date | S/I versions | S1a+ | S1b+ | S3+ | S4+ | S5+ | I2+ | I3+ | I4+ | I5 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-21 | 3/2 | 2,844/14,740 | 469/14,740 | 17/14,740 (0.1%) | 3/14,740 (<0.1%) | 1/14,740 (<0.1%) | 55/66 (83.3%) | 22/66 (33.3%) | 13/66 (19.7%) | 0/66 (0%) |
| 2026-12-21 | 4/3 | 2,848/14,740 | 473/14,740 | 17/14,740 (0.1%) | 3/14,740 (<0.1%) | 1/14,740 (<0.1%) | 56/67 (83.6%) | 23/67 (34.3%) | 13/67 (19.4%) | 0/67 (0%) |
| 2026-12-21 | 4/3 | 2,848/14,740 | 473/14,740 | 17/14,740 (0.1%) | 3/14,740 (<0.1%) | 1/14,740 (<0.1%) | 56/67 (83.6%) | 23/67 (34.3%) | 13/67 (19.4%) | 0/67 (0%) |
| 2026-12-21 | 4/4 | 2,848/14,740 | 473/14,740 | 17/14,740 (0.1%) | 3/14,740 (<0.1%) | 1/14,740 (<0.1%) | 57/68 (83.8%) | 24/68 (35.3%) | 13/68 (19.1%) | 0/68 (0%) |
| 2026-12-21 | 4/4 | 2,848/14,740 | 473/14,740 | 17/14,740 (0.1%) | 3/14,740 (<0.1%) | 1/14,740 (<0.1%) | 57/68 (83.8%) | 24/68 (35.3%) | 13/68 (19.1%) | 0/68 (0%) |
| 2026-12-21 | 4/4 | 2,848/14,740 | 473/14,740 | 17/14,740 (0.1%) | 3/14,740 (<0.1%) | 1/14,740 (<0.1%) | 57/68 (83.8%) | 24/68 (35.3%) | 13/68 (19.1%) | 0/68 (0%) |
| 2026-12-21 | 4/4 | 2,848/14,740 | 473/14,740 | 17/14,740 (0.1%) | 3/14,740 (<0.1%) | 1/14,740 (<0.1%) | 57/68 (83.8%) | 24/68 (35.3%) | 13/68 (19.1%) | 0/68 (0%) |
| 2026-12-21 | 4/4 | 2,848/14,740 | 473/14,740 | 17/14,740 (0.1%) | 3/14,740 (<0.1%) | 1/14,740 (<0.1%) | 57/68 (83.8%) | 24/68 (35.3%) | 13/68 (19.1%) | 0/68 (0%) |
| 2026-12-22 | 4/4 | 2,848/14,740 | 473/14,740 | 17/14,740 (0.1%) | 3/14,740 (<0.1%) | 1/14,740 (<0.1%) | 57/68 (83.8%) | 24/68 (35.3%) | 13/68 (19.1%) | 0/68 (0%) |
| 2026-12-22 | 4/4 | 2,848/14,740 | 473/14,740 | 17/14,740 (0.1%) | 3/14,740 (<0.1%) | 1/14,740 (<0.1%) | 57/68 (83.8%) | 24/68 (35.3%) | 13/68 (19.1%) | 0/68 (0%) |
| 2026-12-22 | 4/4 | 2,848/14,740 | 473/14,740 | 17/14,740 (0.1%) | 3/14,740 (<0.1%) | 1/14,740 (<0.1%) | 57/68 (83.8%) | 24/68 (35.3%) | 13/68 (19.1%) | 0/68 (0%) |
| 2026-12-22 | 4/4 | 2,848/14,740 | 473/14,740 | 17/14,740 (0.1%) | 3/14,740 (<0.1%) | 1/14,740 (<0.1%) | 57/68 (83.8%) | 25/68 (36.8%) | 15/68 (22.1%) | 0/68 (0%) |

Changes since the previous snapshot (supported counts, not percentage points):

| System | Eligible owners | S3+ | S4+ | S5+ | Behaviours | I2+ | I3+ | I4+ | I5 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| all | +0 | +0 | +0 | +0 | +0 | +0 | +1 | +2 | +0 |
| campaigns | +0 | +0 | +0 | +0 | +0 | +0 | +0 | +1 | +0 |
| movement | +0 | +0 | +0 | +0 | +0 | +0 | +1 | +1 | +0 |

## Source recovery · eight retained builds

| Evidence | Result | Meaning |
|---|---:|---|
| October 19 effective inventory | 74,592 / 74,592 (100%) | Every original record has a source form or an external interface. |
| Executable entries | 73,640 | Includes disassembly where C pseudocode was not appropriate. |
| External imports | 952 | Identified as external, not reconstructed local implementations. |
| Original exports with text | 73,548 / 74,592 (98.6%) | Includes 38 warnings; 1,044 original nulls remain recorded. |

Counts checked against the October 19 verification receipt. This is not a new corpus audit. See [recovery and mapping](engine/progress-method.md#keep-the-evidence-layers-separate), [original exports](engine/decompilation-corpus.md) and [identity methods](engine/decompilation-coverage.md).

## Semantic understanding

**No whole-engine percentage is available.** The static script census covers 1,360,204 records. It does not show which branches execute or whether the port reproduces every effect. [Combat](engine/combat-formulas.md) has live checks for specific calculations. The identity study’s zero confirmed names does not mean zero verified behaviours.

## Implementation · playable early alpha

December 2026 [route evidence](https://github.com/openheilig/engine): ordinary Seraphim play reached Ancaria Quest 44; the Dwarf rescued the navigator and accepted Vernon's amulet hunt in Underworld Quest 34. A prepared 4.8 session verified the key demon reward, the last two glyphs and Valor’s Quest 51 dialogue after reload. Neither campaign ending is qualified.

**Work queue:** 1 active  ·  25 blocked  ·  172 done  ·  13 pending. Units vary in size and include research and testing. They are not a percentage of the game.

## Verified retail parity · not qualified

In four matched Linux opening pairs, HP, support and motion agreed in all four. Two middle positions differed by `(1,2)` native units. **0/4 frames matched exactly in RGB.** Repeatable engine runs are not comparisons against retail. See the [parity ledger](https://github.com/openheilig/engine/blob/main/docs/parity-ledger.md).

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

Run 2026-12-22 against `sacred` (sha256 `8784ae11f876d1c7…`):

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
| 2026-12-20 | `8784ae11f876…` | 8,530 | 318 | 130 | none |
| 2026-12-21 | `8784ae11f876…` | 8,530 | 318 | 130 | none |
| 2026-12-22 | `8784ae11f876…` | 8,530 | 318 | 130 | none |

Full history: [`progress-history.json`](progress/progress-history.json).

---
*Provenance: snapshot from `research/engine/decompilation-coverage.md` (2026-08-15)
and `decompilation-corpus.md` (2026-08-29, audit 2026-10-12); live oracles
`tools/binary/ehframe_funcs.py`, `vtables.py`, `assert_names.py`. Regenerate with
`python3 tools/progress/progress_report.py`. Chart: `research/progress/progress.png` (+ `.svg`, vector).*
