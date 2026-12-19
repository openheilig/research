# formats — one document per file format

**Purpose:** One document per retail file format, field by field, with the state of each
decode stated up front.

Read the document before re-deriving anything: most questions here are
already settled, and several were settled twice because nobody looked first.

For the current campaign investigation see [Quest 32](script-bytecode.md#underworld-quest-32).
The [catalogue](../../tools/formats/README.md#offline-retail-catalogue)
keys script relations by tree; equal offsets alone do not identify an event.

| Document | Format | Status |
|---|---|---|
| [pak-containers.md](pak-containers.md) | `.pak` archives, both shapes | Solved |
| [world-sectors.md](world-sectors.md) | `sectors.keyx` / `sectors.wldx` | Solved |
| [granny-grn.md](granny-grn.md) | Granny 1.x `.GRN` models, skeletons, animation | Read — 3,415 of 3,421 motion entries (finding 1235) |
| [creature-pak.md](creature-pak.md) | Creature records, distinct from derived combat stats | Solved |
| [footprints.md](footprints.md) | Movement and cell admission | Partial — Gold transfer reopened |
| [install-inventory.md](install-inventory.md) | Files by purpose, including audio | Read |
| [ui-taskbar.md](ui-taskbar.md) | Taskbar assets and composition | Read |
| [pax-saves.md](pax-saves.md) | `.pax` hero saves | Read |
| [script-bytecode.md](script-bytecode.md) | `StartCode.bin` / `FunkCode.bin` | Read — framing and opcode readings do not establish campaign execution |
| [balance-bin.md](balance-bin.md) | `balance.bin`, the rules dataset | Read |
| [global-res.md](global-res.md) | `global.res`, the text resource tree and its two namespaces | Read |
| [armalion-acs.md](armalion-acs.md) | `ACS` — Armalion's compiled scripts, checked against the source shipped beside them | Read — a vocabulary for retail's opcodes, not a key to them |

See the [status definitions](../README.md). Read the open questions and
dated corrections in each note before assuming a format is finished.

## Generated tables — `generated/`

These live in their own directory because they are **machine output**: the
generator rewrites the whole file, header included, so an edit here survives
until the next run and no longer. Change the generator instead.

| Table | From |
|---|---|
| [script-opcodes.md](generated/script-opcodes.md) / `.json` | `tools/binary/opcodes.py` — handler addresses, strings, RTTI classes |
| [script-opcodes-behaviour.md](generated/script-opcodes-behaviour.md) | `tools/binary/opsem.py` — what the shipped scripts do with each opcode |
| [balance-keymap.tsv](generated/balance-keymap.tsv) / `.json` | `tools/binary/balance_keymap.py` — 361 of the 379 balance fields, resolved to offsets with type and shipped value |
| [balance-globals.tsv](generated/balance-globals.tsv) | `tools/binary/skillmap.py` — each balance key's global, store site and consumers |
| [script-opcode-names.tsv](generated/script-opcode-names.tsv) | `tools/binary/opcode_names.py` — the script compiler's own keyword tables, naming 120 of 141 opcodes |
| [skill-families.tsv](generated/skill-families.tsv) | `tools/binary/skillmap.py` — skill type, resource id and the balance families each one tunes |

Every table here regenerates byte-for-byte from the tool beside it; that was
checked on 2026-08-16, when the last two acquired an entry. Both of those
generators are also gates — they exit non-zero rather than emit a table they
cannot justify. `opcode_names.py` re-checks the seven opcodes that were named
by unrelated routes before the keyword tables were read, and `skillmap.py` the
thirteen jump-table cases that push their own resource id; shift either table
by one slot and the count drops and the run fails.

## Related

Implementations: Python in [tools/formats/](https://github.com/openheilig/tools/tree/main/formats/), GDScript in
[engine/formats/](https://github.com/openheilig/engine/tree/main/formats/). The two are diffed against each
other — that agreement, not either one alone, is why these documents claim
what they claim. The rule is in [../method/discipline.md](../method/discipline.md).
