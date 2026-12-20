# engine — how the retail engine behaves

**Purpose:** How the retail engine behaves: recovered formulas, what the port is built on,
and the oracles tried against it.

Start with the [research dashboard](../progress.md) for the dated counts.
The runtime observations, port experiments and design notes below have
different scopes.

The [corpus classification](progress-method.md#corpus-classification) covers
this checkout's documents, data tables and finding IDs. The [registry](../assessments/semantics.json)
lists the filenames in [domains](../assessments/domains/); its reviewed claims
are narrower than the search index. Read a record's scope and locator before
relying on its grade. The [citation review](../assessments/citation-review.tsv)
records the decisions on individual leads.

| Document | What |
|---|---|
| [tech-stack.md](tech-stack.md) | What the Linux port is made of, measured from the binary rather than from documentation — 615 dynamic imports, what LGP swapped in for the Windows middleware, and the class information that survived stripping. |
| [combat-formulas.md](combat-formulas.md) | To-hit, ratings, damage, life, progression and art recovery. The presence of a clamp alone did not prove retail used it. |
| [game-wiring.md](game-wiring.md) | Retail call order and historical port integration checks. |
| [seraphim-native-route.md](seraphim-native-route.md) | Historical opening observations and outstanding requirements for a matched native reference. |
| [Native investigations](investigations/) | Dated witness outcomes, corrections and studies of [point release](investigations/native-point-release-handoff-2026-10-18.md), [neutral release](investigations/native-encounter-neutral-release-2026-10-18.md) and [nearpoint braking](investigations/native-held-nearpoint-brake-2026-10-18.md). |
| [engine-revision-2026-09-29.md](engine-revision-2026-09-29.md) | September audit, not a current feature list. |
| [gamepad-and-mobile-touch.md](gamepad-and-mobile-touch.md) | Port input design and separate physical-device acceptance criteria. |
| [dlss-depth-experiment.md](experiments/dlss-depth-experiment.md) | Transporting depth succeeded; the rendered result was unusable. |
| [terrain-discard-experiment.md](experiments/terrain-discard-experiment.md) | Vulkan capture timings and pixel checks for exact-zero terrain discard. The blended shader stays unchanged. |
| [decompilation-coverage.md](decompilation-coverage.md) | How much of the retail binary has a recovered identity (17.6% of callables), which recovery routes are exhausted and which are open, and what a name must survive to count. |
| [granny-runtime-oracle.md](granny-runtime-oracle.md) | Native 1.x control observations, distinct from the blocked Granny 2 converter. |
| [decompilation-corpus.md](decompilation-corpus.md) | Eight original exports: 74,592 records, 73,548 nonempty bodies (38 warned), 1,044 nulls. Includes naming and class comparisons, not semantic certification. |
| [Underworld Quest 32](../formats/script-bytecode.md#underworld-quest-32) | What the Dwarf tree declares, which native owners interpret it and where the mounted fixture stops. |

## Related

This describes the **retail** engine. The reimplementation that consumes these
findings is the [engine](https://github.com/openheilig/engine) repo — same word, different thing.
