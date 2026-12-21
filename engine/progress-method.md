# Measuring research and reimplementation progress

The [semantic registry](../assessments/semantics.json) describes selected original Linux functions and individual research findings. It measures what can be explained or specified, not how much of the game works.

## File coverage snapshots

`progress_graft` stores the date, current file count and eligible file count
per integration. The private evidence refresh
records the measurement before generating the dashboard. Plain evidence
sync keeps that measurement, not a claim that today's files still match.
Use `./doctor graft` for live hashes. Neither the file count nor the number
of resolved citations contributes to an S or I grade.

## Corpus classification

Version 2 keeps the initial registry and adds scoped assessments for
[combat](../assessments/domains/assessments-combat.json), [formats](../assessments/domains/assessments-formats.json),
[the findings log](../assessments/domains/assessments-log.json), [routes](../assessments/domains/assessments-routes.json)
and [scripts](../assessments/domains/assessments-scripts.json). The locator identifies the actual
claim. S0 means only that a source form is available. One Linux owner gets
at most one score; higher branch grades are reported separately.

The dashboard indexes every tracked or newly authored non-ignored research source,
except the license, Git policy, dashboard outputs, their two histories and
the generated [relations archive](../README.md#portable-relations-database).
Markdown headings, paragraphs, lists, table rows and fenced examples are
located by starting line. TSV data rows use physical lines, including suffix
IDs and the historically empty findings. JSON uses record/key pointers.
Repeated compiler headers are not data. Later opcode readings are not
compiler names. Mirrored JSON and TSV entries remain separate references,
not new gameplay behaviours. Input hashes cover headers and whitespace too.

Topics and evidence signals are overlapping search aids. In particular a
finding can describe a failed attempt and a verified sub-operation. Search
hits, proposed work, historical corrections and mentions of tests do not
establish a grade. Keep the original and the correction. Legacy dates are
not measurements. The private relation index distinguishes exact address
candidates from interior references and unmatched values. Different builds,
different entry boundaries and plain data can share a number. Only the
explicit assessment registry assigns credit above S1b.

Each log ID also gets one **inferred** category from its result slug and
opening clause. Missing bodies stay missing; corrections and refutations
take priority over mentions of a passing probe. Topic tags may overlap.
`progress_reference` links textual row/finding mentions to existing log
IDs, not claims of agreement. A cross-reference can be a refutation.
The 141 static opcode slots, 113 with records, 120 compiler names and
later readings have different denominators. In particular opcode 42 has
4,950 records but no dedicated handler.

### Exact-start triage

The [citation review](../assessments/citation-review.tsv) covers eligible start-address
candidates not already graded in a study. The source column is a log ID,
a Markdown block's starting line or a JSON pointer. S0 here explicitly
withholds credit: examples include range endpoints, constructor clones,
unreachable code, grouped helper lists and superseded leads. S1 and S2
are **inferred branch** assessments, capped at S1b for owner and byte
coverage. Doctor checks each source still mentions that exact candidate.
Do not infer function identity from an interior mention. The index covers
recognizable address forms, not every possible shorthand in historical prose.

### Constant success leaf

The Linux leaf `0x082c3bc0` returns integer 1 regardless of arguments,
receiver contents or previous return-register value. It reads no object or
argument, changes no caller argument bytes, restores the frame and leaves
argument cleanup to the caller. A port can return success without accessing
a location or unregistering anything. Check distinct argument patterns
and incoming return values, unchanged caller storage and balanced return.
[Finding 1499](../log/autoresearch-results.tsv) records four independent
call cases and a rejected zero-return mutation. It corrects 1498; 1500
records the bounded verifier. This does not cover the caller, a recursive
destruction chain, or another build's early return.

## Keep the evidence layers separate

- **Recovery:** the [retained corpus](decompilation-corpus.md) accounts for source forms and external interfaces over eight builds. Identity joins can establish identity or suggest purpose, not algorithm correctness.
- **Semantics:** a registry `records` entry describes one original `linux1002` function start. `address` is a virtual address from the read-only index's `functions` table, with `build = 'linux1002'` and `variant = 'original'`. Normalize it to a lowercase `0x`-prefixed string. Do not enter an internal instruction, data constant, supplement, or address in another build as a second original function.
- **Implementation and retail parity:** `behaviours` links matching scopes in the engine's catalogue, not equivalent functions in its source. Implementation evidence shows that a path exists and has been exercised; parity requires an applicable comparison against retail. A behaviour link does not confer either status. An unlinked original function can still be understood.

The index contains 16,004 original Linux records; a function outside this selection is unassessed here. The staged Linux build identity in the index is SHA-256 `55ede8a88103672d48ecc28c440f59c92ec4365a77b0399ca95a67bd8681c995`. This is not a claim that the staged and installed images are byte-identical. Use the existing source/byte binding where a live finding applies, and keep Windows builds separate. The August callable census used a different, 13,716-callable denominator; do not combine it with this registry or present either as overall game completion.

## Semantic levels and review

Levels are cumulative within the recorded scope. Use the lowest supported level when a material part of the claimed scope is missing.

| Level | What the record establishes |
|---|---|
| S1a · Structural identity | A symbol, RTTI class and slot, or stronger purpose evidence. |
| S1b · Purpose | A documented role or a purpose inferred from an assertion, descriptive symbol or explicit cross-build correspondence. |
| S2 · Interface | Relevant inputs, outputs, dependencies, and fields or state, beyond a role label. |
| S3 · Algorithm | The calculation or state transition, including effects, ordering, and material guards or exceptions. |
| S4 · Independent verification | S3 plus a separate check that could have disagreed: original runtime entry/exit values, a separate conformance measurement, or an applicable independent oracle. Name the cases actually exercised. |
| S5 · Reimplementation spec | S4 plus a contract complete enough to implement the stated scope without translating the original code: inputs, outputs, effects and ordering, numeric rules or failure boundaries, exclusions, and acceptance cases. This does not certify that the port implements it. |

Version 4 adds scoped script assessments for the pirate idle path,
Lareniar’s teleport and the key demon reward. They name branches, not
complete functions, and retain inferred status.

Version 3 counts S1a and S1b cumulatively, once per eligible Linux address.
A generic slot such as `cCreature__vf27` gets S1a only. Assertion names such
as `cCreature__pickupItem` support inferred S1b. Unqualified labels like
`handler` do not. Matching Armalion class/method spelling corroborates a
name, never a body. The `cross_build` entries cite specific Linux and Gold
ENG/RUS starts in the [route study](seraphim-native-route.md); identical
slot numbers or class names alone do not transfer a purpose. Automated
evidence does not count as reviewed. Earlier snapshots retain unsplit S1.

`scope: function` grades the complete function at the stated level. `scope: branch` grades only the path named in `title` and documented in `spec`; report these levels separately and cap any whole-function role credit from them at S1b. Keep one row per address per study. `progress_claim` retains every study.
For the owner rollup, select the highest whole-function grade after the
branch cap. Break ties by reviewed status, whole-function scope, then
within-scope level and registry order. Merge behaviour links without
duplicating an address, its bytes or its role credit. If a checked arm does not cover its siblings, do not silently relabel it as a whole function. The `system` is the primary owner of the recorded claim, not an inventory of every subsystem that calls it.

`reviewed` means the cited sources were checked against this particular claim, including known corrections. `inferred` means the record is a lead rather than a checked semantic conclusion. Neither label grants formal native source/CFG admission. Use a project-relative `research/` path for `spec` and, at S4 or S5, a path for the independently obtained evidence; otherwise `evidence` is null. A second write-up of the same static recovery, an available pseudocode body, or a port test against its own expected output is not independent verification. An actual failed route can verify a sub-operation without certifying arrival or a later action.

## Limits of the initial assessments

| Scope | Evidence and limit |
|---|---|
| Point release · `0x080c6348` | The [source contracts](seraphim-native-route.md#destination-direct-held-steering-and-release--source-distinction) distinguish the common point arm from the strict older-release arm. The [actual 63 trace](investigations/native-point-release-handoff-2026-10-18.md#actual63) sees a second mode-0 command after physical release with the original press serial retained. The overall opening failed; this is neither a universal release-coordinate rule nor a Stop result. |
| Point projection · `0x080dfc28` | The [selected view operands](investigations/native-held-nearpoint-brake-2026-10-18.md#current-v10-actual-constructor-and-current-point-projection) use actual origin, zoom, viewport and basis; the stored-f32 projection truncates before cell selection. The authored i386 arithmetic controls do not establish the live FPU mode or terrain/dispatcher equivalence. |
| World-to-cell · `0x080d6154` | The later signed-world conversion multiplies each signed coordinate by the native f32 constant at `0x086d7164` (approximately `0.0186339`), then truncates toward zero to select the cell. Finding 1401 binds that operation to `FILD/FLD/FMUL/FISTP` and observed native coordinates `(173688,134781) → (3236,2511)` and `(174700,132959) → (3255,2477)`. This is not the earlier screen projection or proof over the whole signed range; actor support ordinal is a separate field. |
| Held nearpoint · `0x08249872`, `0x08240032` | The [actual 64 trace](investigations/native-encounter-neutral-release-2026-10-18.md#actual64-bounded-opening-succeeds-encounter-does-not) binds mode-1 observations to the named command path. The [later caller study](investigations/native-held-nearpoint-brake-2026-10-18.md#why-zero-plus-up-is-insufficient) distinguishes writing a goal from initializing the auxiliary endpoint: zero delta can return before the endpoint is set, and the caller compares endpoint coordinates, not EAX. This is not a universal braking delay, a proof of stationary retargeting, or clearance of the caller's SP warning. |
| Base walkability · `0x080ee194` | The [24 live entry/return pairs](engine-revision-2026-09-29.md#61-shipping-gold-world-admission-predicate) cover flags zero and layer zero. They distinguish class-based admission from height; they do not exercise trigger override, bit 8, actor privileges, or the companion gate. |
| Ordinary combat · `0x0815d44c`, `0x081fac30` | Findings 1035–1038 record hit-fraction breakpoints, roll controls, physical damage observations and HP samples. The 64 compared channels came from 16 ordinary swings: only channel 0 carried damage; resistance and difficulty branches were not varied. The [formula spec](combat-formulas.md) retains the structural branches without assigning them live credit. Attack arithmetic is not proof of ranged flight, collision, death allocation, or a guaranteed drop. |
| Stable branch · `0x0824f354` | In the selected Dwarf script, [FunkCode offset 57769](../formats/script-bytecode.md#underworld-quest-32) supplies horse handle 19598 and trader 19597 plus level 40, not the 1000 sentinel. The integrated fixture checks the reciprocal relation 1384 and the level through reload; the [index supplements](decompilation-corpus.md#private-index--2026-12-21) separately identify the operand, relation reader/writer, and level writer. Their addresses are not new functions; the helper rows retain role-level inference where the local documentation does not specify their complete contracts. Percy rebinding at offset 74549 is a different opcode-3 use. The trader link does not prove a purchase, rider ownership, mounting, dismounting or mounted combat, and the fixture is not a live retail trace of the original helper calls. |
| Quest and dialogue · `0x0825e2f2`, `0x08283856` | Finding 1396 captures the Seraphim acknowledgement and the tag-9 definition/actor join; finding 1483 records ordered actual callbacks and before/after state. The [source contracts](seraphim-native-route.md#lifecycle-source-contracts) do not make those observations proof for alternate replies, disabled quests, all failure arms, or Quest 32/37 outcomes in retail. |
| Cold Load · `0x08254a02` | Finding 1548 reports 184 paired transfers with saved/current definition counts 2043/1022. The [Normal Load analysis](../formats/pax-saves.md#selected-lgp-normal-load-transformations--2026-10-16) bounds credit to actor-bound definitions on the unequal-count name-remap branch. The raw all-definition comparison remains false. |
| Liquid drawing · `0x080e3eb2` | Finding 1129 includes a separate reflection-pass trace; finding 1442 checks an engine bridge composition against the source ordering. The [render spec](../formats/world-sectors.md) describes the cadence and depth-plus-reflection composition. This claims the scoped draw law, not frame-exact or all-material parity. |

Finding numbers refer to the first column of the [research log](../log/autoresearch-results.tsv). Its historical observations do not imply a launch or a fresh result for this registry.

### S5 example: low-level XP threshold (`0x08216294`)

For an explicit level `n` from 1 through 9, return an integer threshold in XP units. Compute `n⁴ + 40n³ + 150n² + 200n − 90` and round down to a multiple of 100. No actor, award, or save state is changed by this calculation. Perform the quantization on the total, not on each term; return multiples of 100, not hundreds of XP.

Accept against the original entry/exit breakpoint fixture in finding 1286: `1 → 300`, `2 → 1200`, `3 → 3000`, `4 → 5900`, `5 → 10200`, `6 → 16400`, `7 → 24700`, `9 → 49500`. Level 8 is in the arithmetic domain but was not measured in that fixture. Do not apply this simple contract to a zero argument (which reads the stored level), raw overflow boundaries or the level-up caller comparison. The [wider native numeric notes](combat-formulas.md#nonhero-level-permanent-ranks-and-xp) describe the narrowed argument, low-word behavior and unexecuted ranges separately.

## Topics are not functions

Version-1 `topics` entries have a stable `id`, a `kind`, a primary `system`, a `title`, a research `spec`, and a `review` status. They track a separate type of finding, with no S-level and no whole-engine denominator.

| Kind | Unit of credit | Registry example |
|---|---|---|
| `field` | Meaning of a field in a specific structure and build | Cached, maximum and live HP at different creature offsets |
| `constant` | Literal plus its consumer and units | Separate controller-age and held-poll thresholds, not a measured gesture time |
| `format` | Framing or encoding of a named input | Counted HorseData records; AMS save sections |
| `opcode` | An operation in a named interpreter and operand form | Dwarf `FunkCode` NPCstate on the stable pair, not every opcode 3 |
| `state` | Observable state or transition and its limits | Reciprocal stable relation distinct from riding; quest flags distinct from journal status |
| `correspondence` | A scoped match across identified addresses or builds | Linux and Gold held-steering integer arithmetic, not whole-function equivalence |

Use the [standing evidence discipline](../method/discipline.md) when adding entries. Trace claims to their exact scope, preserve refutations, and lower or remove credit when later evidence makes a claim inapplicable.

## Workspace discovery and citation resolution

On 2026-12-20 Graft could locate **1,538 of 1,538 files** in the three
integration roots: engine 1,237 (586 structurally indexed), research 82
(78 parsed documents) and tools 219 (197 structurally indexed). Five
approved operational documents sit outside that denominator. A metadata
entry makes a file discoverable without indexing its payload. The research
file count is not the dashboard's block, row or assessment count.

The [private native index](decompilation-corpus.md#private-index--2026-12-21)
and the workspace citation overlay answer different questions. Of 3,086
citations, 877 land at function starts, 1,591 inside functions and 618 have
no function owner. The overlay flags seven unresolved `.text` citations
at six locations. Do not equate an absent owner with an unresolved code
citation or count repeated citations as distinct functions. A graph link
does not verify a claim, change a grade or establish release readiness.

From the integration workspace, use `./workspace report --json` for the
current inventory and `./workspace resolution citation --status unresolved`
for the review queue. Check each hit against the cited build and source
before changing an assessment.
