# ![OpenHeilig Research](https://raw.githubusercontent.com/openheilig/engine/main/docs/screenshots/research-banner.jpg)

[Engine](https://github.com/openheilig/engine) · **Research** · [Tools](https://github.com/openheilig/tools)

**Trace a Sacred Gold file, quest or combat rule back to the evidence.**
Read the format guides, follow a script across the game data or check what
the Godot port reproduces. You don’t need an installation to browse the findings.

[Status](#status) · [Screenshots](#screenshots) · [Start here](#start-here) · [Browse the database](#portable-relations-database) · [Coverage](#coverage) · [Layout](#layout)

## Status

The [dashboard](progress.md) covers **74,592 native records across eight builds**.
A recovered function is not necessarily understood, implemented or verified in play.

| Question | Start with |
|---|---|
| How does the game read a file? | [Format guides](formats/README.md) |
| What does the original engine do with it? | [Engine findings](engine/README.md) |
| What still needs a comparison? | [Open questions](open-questions.md) |

## Screenshots

**Follow a quest.** The Dwarf’s pirate camp calls a regional setup routine.
The two offsets below lead from that routine to the horse trader.
[Run the query](#query-with-sqlite) against the same snapshot.

![Quest call chain from procedure 824 through 678 to 677](https://raw.githubusercontent.com/openheilig/engine/main/docs/screenshots/explorer-quest.png)

<details>
<summary><strong>Compare builds</strong> — follow a movement rule from Linux to Windows.</summary>

![Stair command references and corresponding Windows addresses](https://raw.githubusercontent.com/openheilig/engine/main/docs/screenshots/explorer-references.png)

The [grading method](engine/progress-method.md) explains why a matching
address or a text reference alone cannot establish equivalent behavior.

</details>

## Portable relations database

[Browse the database online](https://oh.rlinev.ru/relationsdb/) in **Research Explorer**.
Search by name or ID, follow references and compare builds without downloading the archive.

[Download the sanitized SQLite snapshot](progress/openheilig-relations.sqlite.gz)
(34 MiB compressed, 119 MiB unpacked). The 40 tables connect native references,
research assessments and game data. The `labels` table pairs names with IDs
and their scope, such as a quest tree or character model. The snapshot
excludes local paths, dialogue, books, code bodies and raw evidence.

Version 6 resolves 27,843 NPC script sites to 690 distinct English names.
Join `placement_name` to `npc` on **tree, file and offset**. A name belongs
to the placement, not necessarily every instance of the type. For example,
[type 146](https://oh.rlinev.ru/relationsdb/npcs?id=146&tree=1) has both
“Ice Elf” and “Captain of the Ice Elves”. Of 24 creature types without a
localized type name, 16 have placement names and eight retain technical identifiers.
[Daemon Projection](https://oh.rlinev.ru/relationsdb/npcs?id=707) is a named
NPC reference, not a new creature definition.

Search [Names](https://oh.rlinev.ru/relationsdb/names?q=Pferdeh%C3%A4ndler)
for `Pferdehändler` or `Pferdehaendler`. German spellings in identifiers
are preserved, not treated as localized names. Inactive slots, unresolved
types and unnamed materials or textures are labeled separately.

Version 5 links 473 [creature types](https://oh.rlinev.ru/relationsdb/creatures),
4,883 [equipment descriptors](https://oh.rlinev.ru/relationsdb/equipment)
and 99,560 [NPC references](https://oh.rlinev.ru/relationsdb/npcs) to the asset catalogue.
References identify script sites by tree, file and offset, not unique characters or live spawns.
[Fading Spirit](https://oh.rlinev.ru/relationsdb/creatures?id=125) uses skin
8041 in place of its model’s default 8040. A texture’s reverse links distinguish
model defaults from the types that actually select them in the catalogue.

Version 4 adds 1,574 models, 25,538 textures and 2,264 model-scoped materials.
Follow [GLADIATOR.GRN](https://oh.rlinev.ru/relationsdb/models?id=589) through
[material 0](https://oh.rlinev.ru/relationsdb/materials?model=589&id=0) to
[texture 7205](https://oh.rlinev.ru/relationsdb/textures?id=7205). The 2,083
model texture lookups include 1,381 archive hits, 20 embedded alternatives and
682 misses without an installed fallback. These are lookup counts, not unique
images. The archive contains metadata only, not meshes or image payloads.

Version 3 preserves the original labels and adds technical references as
separate kinds. `quest_hook`, `spawn_slot`, `portal_source` and
`position_match` describe relationships, not missing titles or place names.
`type_key`, `internal` and `sprite_ref` distinguish identifiers from display
names. An inactive type key identifies a descriptor with an empty item
slot, not evidence that the game uses it. A `vtable_slot` is not a
recovered function name.

**Browse offline** with [Research Explorer](https://github.com/openheilig/tools#portable-relations-database)
and Python 3.11 or newer. Save [explorer.py](https://github.com/openheilig/tools/blob/main/progress/explorer.py)
beside the compressed snapshot and run `python3 explorer.py openheilig-relations.sqlite.gz`.
With `research` and `tools` checked out side by side, run
`python3 ../tools/progress/explorer.py` from `research` instead.
Search functions, follow script calls and inspect recovery and verification
counts without unpacking the archive yourself.

### Query with SQLite

From the research checkout, unpack a copy and follow the two script calls
from the Dwarf’s Quest 32 to the pirate camp trader:

```sh
gzip -dk progress/openheilig-relations.sqlite.gz
sqlite3 -readonly progress/openheilig-relations.sqlite \
  "SELECT caller, callee FROM procedure_edge
   WHERE tree = 20 AND file = 'funkcode' AND offset IN (74493, 57827)
   ORDER BY offset DESC;"
```

The result is `824 → 678 → 677`. These are script references, not proof
that a particular playthrough reached the trader. See the [export and query guide](https://github.com/openheilig/tools#portable-relations-database).

Compressed SHA-256: `20a279b929378969c029dca0f6e8f9ee5880770a1342c24b35cf49c1ad12fe98`

## Coverage

**December 2026 · playable early alpha.** Ordinary play reached Ancaria
Quest 44 as a Seraphim. A Dwarf continuation through [the navigator rescue](formats/script-bytecode.md#underworld-quest-33-and-the-two-ships)
reached Quest 34 and reloaded with all three pieces of Captain Vernon’s amulet.
The Seraphim opening exercises dialogue, quests, combat,
generated loot, equipment and Save/Load/Continue.

The prepared Godot 4.8 check now follows [the key demon and final glyphs](formats/script-bytecode.md#underworld-quest-41-to-51)
to Valor’s Chapter Five dialogue. It does not establish ordinary play
through Quest 51, either campaign ending or parity with the original game.

This repository records why a claim is trusted, not just whether code exists:

| Evidence | What it establishes | What it does not establish |
|---|---|---|
| Format decoding and independent comparisons | Named readers agree on the specified owned input/data shape | Complete campaign coverage or runtime behavior |
| Recovered source contracts | Specific field widths, branches, ownership and rules, with stated limits | A complete native implementation or matched runtime observation |
| Played routes and rendered checks | The stated interaction/state or framebuffer result in its recorded scope | Whole-game gameplay, timing, audio or pixel parity |

Priority gaps include creature/class and campaign-script breadth; remaining art,
item, trade and mount rules; and matched-state presentation/audio comparisons.
The [engine priorities](https://github.com/openheilig/engine#next-priorities)
describe the next playable handoffs.

The [progress dashboard](progress.md) separates source recovery, function
identity, semantic understanding, implementation and retail parity. All
74,592 retained records are accounted for; this includes external interfaces
and disassembly. Its [identity census](engine/decompilation-coverage.md)
counts Linux call targets; the [export audit](engine/decompilation-corpus.md)
counts records across eight builds. Neither measures how much of the game is
implemented. Likewise, a reading for every [script record](formats/script-bytecode.md)
in the census does not mean every hook runs in the port.

See the [grading method](engine/progress-method.md), [semantic registry](assessments/semantics.json)
and [versioned inventory history](progress.md#inventory-history) for S0–S5 and I0–I5.
The dashboard separates inferred assessments from reviewed findings. It
counts observed behaviour units, not work-queue tasks or lines of code.
The [December 20 index report](engine/progress-method.md#workspace-discovery-and-citation-resolution)
measures file discovery, not gameplay.

[Findings 1712–1714](log/autoresearch-results.tsv) distinguish observing
movement and passing intermediate cells from completing the requested move.
Those native attempts did not establish the later encounter or save sequence.

Consult [open questions](open-questions.md) and the
[findings ledger](log/autoresearch-results.tsv) for specific unresolved claims.
Findings 1682 and 1683 document the preserved legacy ledger exceptions. The
paired [log checker](https://github.com/openheilig/tools/blob/main/parity/log_check.py)
checks the original records and validates new entries against the current format.

## Start here

| I want… | Read | Status |
|---|---|---|
| **to know what a file on the disc is** | [formats/install-inventory.md](formats/install-inventory.md) | Read |
| to read a `.pak` | [formats/pak-containers.md](formats/pak-containers.md) | Solved |
| to load the world | [formats/world-sectors.md](formats/world-sectors.md) | Solved |
| sound, music, sound selection | [formats/install-inventory.md](formats/install-inventory.md) | Read |
| models, skeletons, animation | [formats/granny-grn.md](formats/granny-grn.md) | Read |
| hero saves | [formats/pax-saves.md](formats/pax-saves.md) | Read |
| script bytecode and opcodes | [formats/script-bytecode.md](formats/script-bytecode.md) | Read |
| the rules and tunables | [formats/balance-bin.md](formats/balance-bin.md) | Read |
| to draw the interface | [formats/ui-taskbar.md](formats/ui-taskbar.md) | Read |
| how combat resolves | [engine/combat-formulas.md](engine/combat-formulas.md) | Partial |
| the Seraphim quest/encounter/item/save source findings | [engine/seraphim-native-route.md](engine/seraphim-native-route.md) | Native/engine parity remains unqualified |
| what the Linux port is built on | [engine/tech-stack.md](engine/tech-stack.md) | Solved |
| whether RAD's own runtime can check our `.GRN` decode | [engine/granny-runtime-oracle.md](engine/granny-runtime-oracle.md) | Native 1.x controls exercised; Granny 2 conversion blocked |
| which binary to open | [builds/build-survey.md](builds/build-survey.md) | Solved |
| **recovery, implementation and retail parity** | [progress.md](progress.md) | Generated dashboard: dated censuses and repeatable checks |
| how to name a function | [method/naming-oracle.md](method/naming-oracle.md) | Standing |
| which instrument to reach for | [method/instruments.md](method/instruments.md) | Standing |
| **how not to fool yourself** | [method/discipline.md](method/discipline.md) | Standing |
| unresolved claims and corrections | [open-questions.md](open-questions.md) | Index |

Read `method/discipline.md` before doing any measurement. Every rule in it
was learned by getting it wrong first.

## Layout

```
formats/            one document per file format
formats/generated/  machine-written tables -- regenerate, never edit
engine/             engine behaviour: tech stack, recovered formulas, oracles
  investigations/   dated native witness reports and corrections
  experiments/      rendering experiments
assessments/        semantic registry and citation review
  domains/          scoped assessments by subject
builds/             retail/prerelease build roles and independent references
method/             the techniques, and the mistakes that shaped them
log/                the append-only findings log
open-questions.md   index of open items and corrections
progress.md         generated research dashboard
progress/           generated charts and measurement histories
```

## The shape of a document

For a new research note or a [tools](https://github.com/openheilig/tools)
directory `README`, use this format when it fits. Historical reports, generated
tables and dated experiments retain their own structure:

```markdown
# <subject>

**Status:** <one word from the table below>
**Purpose:** one sentence — the question this answers.

…body…

## Open        ← what is still unanswered, or the words "Nothing open"

---
Provenance: the decoders, tools and log rows this rests on.
```

| Status | Means |
|---|---|
| **Solved** | Two independent decoders agree. Nothing open. |
| **Read** | The format has been decoded/read with named gaps; production integration is a separate engine claim. |
| **Partial** | The core is understood; the gaps are named under `## Open`. |
| **Blocked** | A stated obstacle, and what would remove it. |
| **Open** | Not started. |
| **Standing** | Not a result — a rule or a technique that stays true. `method/` only, and exempt from `## Open`. |
| **Generated** | Machine-written. Regenerate it; do not edit it. |

`## Open` is mandatory for every document that reports a result. A document
with neither an open item nor the words "Nothing open" is unfinished, and that
is a checkable claim rather than a matter of taste.

## The findings log

`log/autoresearch-results.tsv` is the append-only findings ledger, one row per
result. Cite the monotonic finding **id**, not the physical line number or a
remembered row total. Rows preserve observations, corrections and refutations;
they do not by themselves establish the current engine's behavior.

**If you are about to test a hypothesis, grep it first.** It may already be
settled, or already dead.

## How to read the distilled documents

These notes draw on a larger private record. Read a measurement with its
original build, inputs and date. Later corrections may appear as blockquotes:

> **Earlier belief.** Why it was wrong, and what measurement refuted it.

Those are kept deliberately. In this project the refutation is often the more
useful half — "do not retry this" saves more time than the original claim
would have.

Anything not stated is not claimed. Open questions are marked as open.

## Related

This is one of three repositories:

- [engine](https://github.com/openheilig/engine) — the reimplementation: an open Sacred Gold engine on
  Godot 4.8 stable that reads your own retail install.
- [tools](https://github.com/openheilig/tools) — the analysis and extraction tools, and the Python half
  of every parity gate.

## Where work belongs

Commit authored runtime code and its tests to `engine`, reusable tooling and
its tests to `tools`, and authored findings to `research`. For a research
pull request, name the build, inputs and method, cite the finding IDs and
describe what remains unverified. The [dashboard](progress.md) is generated
from the full research index. Do not edit the generated report by hand.

Keep source databases, unpacked snapshots, retail assets, saves, raw
captures, memory traces, symbol dumps, decompiler output and credentials
out of Git. Paths to private evidence in dated reports identify the
original inputs, not files included in this repository.

## Licence

CC BY-SA 4.0 — see [LICENSE](LICENSE). Covers our prose and tables only; it
grants no rights in Sacred or Sacred Gold.
