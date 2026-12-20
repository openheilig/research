# Retail Linux identity coverage and behavioural checks

**Status:** Partial
**Purpose:** How much of the retail engine has a recovered identity, which
routes to more of it are open and which are exhausted, and what a claim has to
survive before it counts.

Measured against `install/sacred`, the LGP Linux binary the port is verified
against. Numbers are from 2026-08-15; the method is repeatable and stated so
the numbers can be re-derived rather than believed.

The [dashboard](../progress.md) separates this census from repeat checks of
frame counts, typeinfo classes, raw vtable slots and assert-string names.
Agreement on those counts does not rerun the call-target census or establish
what any function does. The [original export audit](decompilation-corpus.md)
measures something else: pseudocode availability across eight builds.

**December 19 reconciliation.** The [supplements](decompilation-corpus.md#private-index--2026-12-19)
describe existing owners, not new call targets. The original 2,413/13,716
identity result and zero behavioural confirmations remain the dated baseline.
The [dashboard](../progress.md) checks the installed image's
frame, vtable and assert-string measurements, not the whole callable union.
Its installed-image digest is not the staged `linux1002` index key.

The [semantic inventory](../assessments/semantics.json) is a different measure. Its S levels
use one original Linux owner per address, not the call-target union. Byte
weights use native sizes, not pseudocode lengths. A branch observation is
not proof of the rest of the function. [Method](progress-method.md).
Version 2 indexes the full [findings log](../log/README.md) and includes
separate scoped assessments from each study family. Neither address mentions
nor negative or superseded findings automatically add a callable identity.

Version 3 separates **S1a** (structural identity or better) from **S1b**
(identified purpose or better) on eligible staged Linux owners. The
[dashboard](../progress.md#identity-evidence) reconciles the overlapping
sources. This does not revise the August callable census below.

## Coverage

| | Count |
|---|---|
| Direct-call targets in `.text`, excluding PLT | 11,406 |
| Distinct virtual targets (deduplicated across slots) | 2,413 |
| **Callables (union)** | **13,716** |
| **With any recovered identity** | **2,413 — 17.6%** |
| With none | 11,303 |

By code volume the picture is worse: the unidentified region is **84.1% of the
bytes**, because unidentified frames are larger on average than identified
ones.

Even 17.6% flatters us. A vtable-derived name is `class` plus `slot number`;
it says which class owns the method and where it sits in the table, not what
the method does.

> ~~1901 of 8434 functions carry an identity — 22.5%.~~ **The denominator was
> not functions.** `.eh_frame` FDEs are *frames*, and one frame can cover a
> whole switch-driven interpreter. Five addresses recovered by hand in earlier
> work — the script interpreter's tag handlers and its dispatcher — all turned
> out to sit *inside* other entries, three of them within a single 14,827-byte
> frame. The 88,666-byte "largest function" is a frame too. Call targets are
> the honest denominator.

## The vtable route is saturated, not incomplete

`cCreature` exposes **13 virtual slots**. The Armalion symbol catalogue names
**95 `cCreature` methods**. The other 82 are non-virtual: no vtable will ever
contain them. `cQuestMgr`, `cInventory` and `cTrigger` have no vtable at all.

So the 2,413 figure is not a work-in-progress number that patience will grow.
It is approximately everything this technique can produce, and reaching the
rest requires a different one.

## The route that is open

The retail Linux binary carries its own debug strings, and they had never been
measured — the technique was developed on a debug build of a 2001 prerelease
and assumed to need a cross-build transfer to be useful here.

| In `install/sacred` | Count |
|---|---|
| `cClass::method` strings in `.rodata` | 248 |
| **Referenced exactly once from `.text`** | **207** |
| Referenced zero times | 20 |
| Referenced more than once | 21 |

The 207 resolve to **131 distinct `class::method` names across 53 classes**,
and they bind straight to addresses in the binary the port is checked against.
All 207 use sites fall inside a known frame. They reach 133 frames — 436 KB,
7.2% of the code — and it is *non-virtual* code, precisely what the vtable
route cannot see.

The scan is: find `c[A-Z]\w+::\w+` inside `.rodata`, compute each string's
virtual address, and count occurrences of its 4-byte little-endian address in
`.text`. One occurrence means one use site.

> **`c[A-Z]` is a convention, and Sacred breaks it.** Scanning for any
> `identifier::identifier` finds nine more real names —
> `TypeManager::loadItemTypes`, `::loadWeaponInfo`, `::loadSoundProfiles`,
> `::getRandomItem`, `::saveSpawnInfo`, `ItemTypeMgr::makeWeaponInfo`,
> `::getDoorDirection`, `ItemDataMgr::saveHero`, `dxDriver::createSurface` —
> plus every destructor, which `\w` cannot match through the leading `~`. The
> item and weapon **type loaders** are in that list, which is the part worth
> having. `tools/binary/assert_names.py` runs the wider scan and carries the
> run-on guard it needs; see
> [../method/naming-oracle.md](../method/naming-oracle.md).

## What a claim has to survive

**A string's frame is a lead, not a result.** Where a method is named by more
than one string, the strings must agree on a frame. 35 methods qualify:

- 31 agree.
- 4 disagree — `cEngine::cEngine`, `cObjectManager::create` (three frames),
  `cWeapon3D::toggleVisuals`, `cArrow3D::toggleVisuals`.

**11% disagreement** in this multi-string sample, from inlining and adjacent
frames. This is not an error rate for all inferred names. A name needs two
checks:

1. **A second source.** 34 of the 131 also appear in the Armalion symbol
   catalogue of 789 game-class names — an agreement about a **name**.

   A second, stronger one has since been added: the RTTI vtable walk, compared
   at the **same address** rather than by name. Of the 130 functions the wider
   scan names, **18 are also named by the vtable walk and the class agrees in
   all 18, with no disagreement.** The two oracles share no input — one reads
   typeinfo, the other reads strings. It needed the vtable's *ancestry* to be
   carried, because a slot may hold an inherited method (`cWeapon3D`'s slot
   holds `cItemBase::advanceTime`), and case to be ignored, because the engine
   writes `cUI_Blacksmith` in its RTTI and `cUI_BlackSmith` in its own string.
2. **Behaviour.** The named function must be observed doing what the name
   says — reached under a run that should reach it, absent from a run that
   should not.

The 97 names present only in the Linux binary are **not refuted** by their
absence from the 2001 catalogue: that build predates them, and a source that
could not contain the answer cannot argue against it.

## Where the value is

The August ranking compared gaps in the port at that time with the number
of candidate names per subsystem:

| Subsystem | Named methods with an address | Notable |
|---|---|---|
| Objects and placement | 19 | `create`, `allocate`, `load`, `loadHero`, `ParkCreature`, `getHeightInfo` |
| Models and animation | 18 | `getModel`, `getMotion`, `grnUsePak`, `renderShadow`, `bindTextures` |
| Engine core and save | 13 | `simThread`, `initGame`, `save`, `load`, `dropItem` |
| Quests and scripts | 9 | `parseStatement`, `parseResource`, `loadScriptedSequenceR`, `enterRegion` |
| Creatures and combat | 8 | `equipment_equip`, `pickupItem`, `receive_event`, `WakeUp` |
| Inventory | 8 | `moveItem`, `autoSortItems`, `fixInventory`, `getPotionRef` |
| UI | 6 | `runThread`, `executeAction`, `tooltipCreate` |
| Sound | 4 | `playMusic`, `playSFX`, `advanceTime` |

> ~~The script group is the one that unblocks written-down work: the bytecode's
> format is closed and its semantics are not.~~ **Refuted the same day, row
> 844.** Counting the `name` column of the static opcode table alone gives 34
> of 141 and looks like a large gap. Counting the behaviour table with it gives
> **116 opcodes with a recovered meaning and 25 without — and all 25 have zero
> records in the shipped scripts.** All 1,360,204 records in that static
> census therefore have an opcode reading. This is not an execution trace,
> proof of each reading, or coverage of the port's interpreter. The
> [script notes](../formats/script-bytecode.md) distinguish compiler names,
> operand handling, reachability and host effects.

## Open

**No recovered function name in this census has passed the behavioural
test above.** A predicted outcome is not evidence that a specific address
produced it. The startup `makeSpawnInfo` message, for example, is not a
per-spawn trace.

The 2026-08-29 sector walk did provide a separate behavioural check: every
logged script spawn was predicted for its sector, and none occurred in the
six zero-roll sectors of the 18-sector walk. The predicted thief ids 259
and 260 were never drawn, so those cases remain open. The walk does not
prove the proposed relationship between opcodes 115 and 51. The later
[dispatcher analysis](../formats/script-bytecode.md) found that the
observed 115 forms evaluate their operands and then skip in that interpreter.

---
Provenance: `tools/binary/ehframe_funcs.py` and `vtables.py` for the
inventories; the call-target scan and the string-reference scan are described
above in full so they can be re-run; findings log rows 843–844.
