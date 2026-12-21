# The decompilation corpus — availability and identity admission

**Status:** Partial
**Purpose:** The machine-readable RE layer under `analysis/decomp/` (private,
never published): per-function exports and manifests, identity joins and a
cross-binary class matrix. This document says what exists, how it was made,
and how to regenerate it. Companion: [decompilation-coverage.md](decompilation-coverage.md)
owns the *naming* question; this one owns the *corpus*.

The [dashboard](../progress.md) reports the **original 2026-08-29 exports**
as audited on **2026-10-12**. The exporter counted null returns as successful
`"None"` text, so the original claim of complete decompilation was wrong.
All 74,592 manifest records match their headers, but 1,044 bodies are null.
Of 73,548 nonempty bodies, 38 carry explicit decompiler warnings. The other
73,510 lack those warning markers; that does not establish correct boundaries,
signatures, control flow or meaning.

The versioned [dashboard](../progress.md#evidence-inventories) joins
semantic notes to original Linux owners in separate `progress_*` relations.
It never upgrades export labels. The other seven builds, supplements and
interior aliases do not multiply the gameplay denominator.
The `progress_native` projection classifies each of the 74,592 originals
by its historical export status, effective form and ownership role. It does
not count the extra cleanup roots as new original functions or change a
warning into a clean export. [Research indexing](progress-method.md#corpus-classification)
uses different units from this build inventory. [Graft discovery](progress-method.md#workspace-discovery-and-citation-resolution) counts files, not recovered native bodies or verified function identities.

Later private supplementary notes are separate evidence. They neither
replace the original bodies nor change these totals. A note or a lookup hit
is not proof that the relevant function is complete or that its behaviour
matches retail.

The new `tools/binary/decompile_audit.py` reports private binary identity,
manifest/header/summary joins, availability, warnings and a targeted repair
queue. `decompile_dump.py` now rejects null/empty returns and records truthful
statuses/exit codes. Original corpora are preserved, not rewritten as green.

## Private index · 2026-12-21

All eight original manifests, 1,082 annotations and 174,744 lexical edges
remain intact. The **55 variants beyond the originals** comprise 22 recovery
supplements (including three truncated demo records), eight December 17
dispatch/group/NPCstate notes, five December 19 mount notes, two December 21
notes on [pirate idle tasks](../formats/script-bytecode.md#underworld-quest-32)
plus eight on the [Chapter Four handoff](../formats/script-bytecode.md#underworld-quest-37-to-41)
and ten on the [key demon reward](../formats/script-bytecode.md#underworld-quest-41-to-51).
These notes describe service flags, gate state, placement and the reward
boundary. They neither replace original pseudocode nor establish a live
identity. The [portable index](../README.md#portable-relations-database)
contains variant metadata, not the underlying bodies.

## The builds

| label | binary | role | funcs | historical header-ok | vftables (slots) | structurally best-named |
|---|---|---|---|---|---|---|
| `linux1002` | staged LGP 1.0.02 patched copy (i386, not ARM) | current live oracle has identical `.text`, different VRAM-cache data; see caveat | 16,004 | 16,004 | 2,413 vmethods via `extract_vtables_elf.py` | 3,794 (23.7%) |
| `win228eng` | Gold 2.28 ENG (`builds/windows-disc/eng/extracted`) | shipping-truth pixel oracle | 9,642 | 9,642 | 328 (1,988) | 2,246 (23.3%) |
| `demo-usa` | 2004 USA demo (`analysis/builds/demo-usa`) | structure oracle (202 vftables, §10) | 8,354 | 8,354 | 200 (1,341) | 1,889 (22.6%) |
| `armalion-sep01` | 2001-09-20 `armalion.exe` | the narrating debug build | 7,388 | 7,388 | 127 (736) | 786 (10.6%) |
| `armalion-us01` | 2001-09-20 `armalion_us.exe` | rules oracle (combat maths named in debug strings) | 7,401 | 7,401 | 127 (736) | 787 (10.6%) |
| `armalion-dec01` | 2001-12-11 `armalion.exe` | source-layout oracle (`_assert` paths) | 8,514 | 8,514 | 145 (935) | 957 (11.2%) |
| `gold228-rus` | Gold 2.28 RUS (`analysis/builds/gold228-rus`) | localization rebuild of the same source tree | 9,636 | 9,636 | 328 (2,072) | 2,277 (23.6%) |
| `sacredserver` | staged LGP server | private server reference; multiplayer outside current release | 7,653 | 7,653 | not audited here | 896 |

`win228rus` is an old alias of the actual `gold228-rus` corpus, not a ninth
dump. The former table duplicated it and omitted sacredserver. Naming above
includes imports/RTTI-slot identities; it is not live method-behaviour coverage.

| build | nonempty text | null text | null size >6 | warning text |
|---|---:|---:|---:|---:|
| linux1002 | 15,453 | 551 | 0 | 5 |
| win228eng | 9,621 | 21 | 21 | 12 |
| gold228-rus | 9,615 | 21 | 20 | 15 |
| demo-usa | 8,335 | 19 | 11 | 5 |
| armalion-sep01 | 7,384 | 4 | 0 | 0 |
| armalion-us01 | 7,395 | 6 | 1 | 0 |
| armalion-dec01 | 8,509 | 5 | 0 | 0 |
| sacredserver | 7,236 | 417 | 1 | 1 |

990 nulls are at most six bytes. Actual import-table/relocation joins now prove
989 external imports or import-bound jumps; RUS00640020 is a truncated SEH
prologue, not a thunk. None is counted as successfully decompiled pseudocode.
The 2026-10-16 review also found that an availability label could coexist
with a truncation marker. Check the actual evidence before relying on it.
All original manifest/header joins still pass. Legacy summaries remain
hash-unbound; current input hashes do not establish historical export provenance.
The 11 earlier patch distributions (10 distinct clients) are **not** dumped.
The old UPX identification based on section names is superseded. The clients
carry VOB ProtectCD/DVD signatures and wrapper builds 1042, 1046, 1050 or
1118. `win_patch_coverage` records the build stamp and client hash separately
from companion server evidence. This does not identify an inner compressor.

## What is on disk

`analysis/decomp/<label>/` (422 MB total; stays in `donotpublish` — Hex-Rays
output is decompiler output, § Publishing):

| file | holds |
|---|---|
| `functions.tsv` | every function: addr, end, size, IDA name, demangled, status, chunk |
| `chunks/NNNN.c` | the pseudocode, 200 functions per file, each introduced by `// ==== addr=... name=... status=...` |
| `summary.json` | totals for the run |
| `vftables.tsv` | MSVC builds: `class, slot, target_addr, target_name` from IDA's RTTI parser |
| `vmethod-names.tsv` | vftables normalized to `addr → class::vfNN` for the join |
| `assert-names.tsv` | linux1002 only: the 130 addresses named by the wider assert-string scan (`tools/binary/assert_names.py`) |
| `doc-roles.tsv` | linux1002 only: historical extraction from 31 documents, 251 pairs at 159 distinct addresses; not a current document count |
| `names.tsv` | the join: addr, end, size, ida_name, best_name, name_sources, roles |

## Identity layers, joined

`tools/binary/identity_join.py` merges, per function: assert-string names
(130, linux only), RTTI vtable methods (2,413 linux / 1,988–2,072 MSVC
slots), IDA's own demangled names, and doc-derived roles. `best_name`
priority: assert > RTTI > IDA; every source that fired is kept in
`name_sources`, nothing silently dropped.

Two denominators, both correct, do not mix: **16,004** is IDA functions for
`linux1002` (thunks, chunks and handler clones included); **13,716** in
[decompilation-coverage.md](decompilation-coverage.md) is distinct call
targets. The 17.6% is the dated identity census (2,413 targets); 23.7%
counts 3,794 `best_name` entries, including imports and structural slot
names. A document role is an annotation, not a `best_name` source. Neither
ratio measures semantic recovery, and subtracting them does not measure
progress.

For the version 3 gameplay inventory, `progress_identity` retains the Linux
name, evidence routes, exclusion status and specific cross-build references.
RTTI-only slots are structural. Assertion-derived purposes are inferred.
Legacy document fragments are not promoted simply because they mention
an address; the scoped assessment records carry the document evidence.

## Cross-binary class matrix

`analysis/rtti/class-sets/class-matrix.tsv` — 439 distinct class names over
six builds, one column each:

| set | classes | linux1002 ∩ | win228eng ∩ |
|---|---|---|---|
| linux1002 (Itanium, `lgp_linux_vtables.json` — 383 primary, 386 with MI secondaries) | 386 | — | 323 |
| win228eng (MSVC `.?AV` scan) | 325 | 323 | — |
| gold228-rus | 325 | — | 325 (identical sets) |
| demo-usa | 268 | 264 | 265 |
| armalion-sep01 | 126 | 85 | 85 |
| armalion-dec01 | 144 | — | — |

ENG and RUS carry byte-identical class sets — the localization-rebuild
verdict (RESEARCH §15.1), now at class granularity. Linux ∩ 2.28 = 323 of
325 class names in common. This comparison does not test class layouts,
inheritance edges or method behaviour.

## Regenerating

```
venv=~/.claude/plugins/cache/mrexodia/ida-pro-mcp/0.1.0/.venv/bin/python
$venv analysis/tools/binary/decompile_dump.py <binary> <outdir>        # 40 s … 7.7 min
$venv analysis/tools/binary/extract_vftables_idalib.py <binary> <outdir>/vftables.tsv
/usr/bin/python3 analysis/tools/binary/assert_names.py install/sacred > <outdir>/assert-names.tsv
/usr/bin/python3 analysis/tools/binary/identity_join.py <outdir>/functions.tsv <outdir>/names.tsv \
    --name assert=... --name rtti=... --role docs=...
```

Binaries are staged copies inside each `analysis/decomp/<label>/` directory
(copied out of `install/`, `builds/`, `analysis/builds/` — nothing in those
trees is written). Dumps close the IDA database **without saving**, so the
pseudocode and TSVs are the artifacts; a re-run is cheap and reproducible.

## Caveats

- `linux1002` was dumped from the then-live patched binary, now retained staged
  with SHA25655ede8a88103672d48ecc28c440f59c92ec4365a77b0399ca95a67bd8681c995.
  Current`install/sacred` has SHA2568784ae11f876d1c7aeb2f9afeb4d721c8c6ac0c1788ac71b5d817095812528a4.
  Same length; only two bytes differ in VRAM-cache dword08835E80:
  staged262144/current256. Entire `.text` is unchanged. Retained IDB bytes at
  that address agree with staged, while survey metadata follows the current
  input file. Neither original nor live binary was altered by qualification.
- Research docs mix two Linux binaries' addressing conventions
  (`sacred_orig` vs `install/sacred`; `.rodata` `0x6ca0`, `.text`
  non-uniform — tools/binary/README.md). The dump, vftables and
  assert-names layers are exact for `install/sacred`; **`doc-roles.tsv` is
  mixed-provenance** — a joined role is a lead unless its source doc states
  `install/sacred`-space provenance (`game-wiring.md` and the Phase-07
  findings do).
- vftable slots occasionally point at adjustor thunks; the slot number is the
  class-layout truth, and the target resolves through `functions.tsv`.
- The MSVC builds have no assert-string oracle (retail release builds carry
  no debug strings); their `names.tsv` is RTTI-slot names plus IDA's own
  names only, and no Armalion-catalogue join has been applied to them.

## Open
- For a source-dependent claim, establish the build and function boundary,
  resolve missing or warned text on that path and check the interpretation
  independently. The 1,082 original null or warned records are not a list of
  prerequisites for every task.
- Gold dispatch44A9D0/44AD80 recovers after independently proven no-argument
  singleton401660 replaces a five-argument type in private copies. Four sector
  accessors recover after independent callee/caller proof establishes variadic
  logging rather than a fixed two-argument prototype.
- Server80553B0 is one94482-byte FDE. Exact Hex-Rays error is`too big function`;
  increasing only that private worker's limit64→128KiB returns unwarned text
  in151.05s, then restores64KiB. Global settings/original databases unchanged.
- Function-boundary repair is stopped, not guessed: Gold19 local-code entries,
  demo5, ArmalionUS4BA080 and truncated RUS640020 remain unavailable. Eight
  other Gold bodies fail call analysis at recorded instructions. Warning
  consumers include movement/idle/retirement, split damage/render ownership
  and save-UI lifetime; library/network roles never waive their warnings.

- The [Linux identity census](decompilation-coverage.md) reports zero
  behaviourally confirmed function names. This is not a count of all runtime
  observations in the project.
- MSVC naming beyond RTTI slots: the two routes that worked on Linux (debug
  strings, `eh_frame`) do not exist in the Windows builds; a third route
  (cross-build structural transfer) is unexplored.

---
Provenance: original exports (2026-08-29), corrected availability audit
(2026-10-12); `decompile_dump.py`, `decompile_audit.py`,
`extract_vftables_idalib.py` and `identity_join.py` in `tools/binary/`.
Historical summaries alone do not distinguish null bodies from usable text.
