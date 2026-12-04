# Open questions

**Status:** Standing
**Purpose:** Every open item from every document in this repository, in one
list, so the state of the project is one read rather than nineteen.

Each entry is the `## Open` section of the document it names — that document
is the authority, this is the index. If you close one, close it there and
strike it here.

### Native Seraphim route — 2026-10-06

[The bounded native route](engine/seraphim-native-route.md) now establishes
actual tag9 actor/dialogue binding, ordinary `exit01` quest1→quest9 lifecycle,
six registered `tot1` foes and real kill/XP. Live HP is the third channel,
not the positive eased/cache channel. A guarded fresh baseline has worn
instances and carried potions/torch; absence of balance equip lines does
**not** establish an empty native loadout. A continuous native reference now
fights the actual foes, obtains generated armour, auto-equips it through ordinaryA,
saves alive, fresh-loads and continues with item/progress preserved. The staged
starter-torch/death-recovery control is not substituted for that successful run.

Still open: actual engine-to-native state/chronology/full-frame/audio qualification,
random-outcome and refusal controls, and physical support/trigger coverage.
A complete observation set is not route acceptance: the natural no-item run fails
C4. Older snapshot/metric/loadout conclusions below do not override these corrections.


### Revision corrections — 2026-09-29

The [current revision audit](engine/engine-revision-2026-09-29.md) takes
precedence over contradictory historical closure/status wording below.

- Gold navigation is reopened: LGP80EE194, ENG636C10 and RUS637040 use
  cell-class/flag admission and a coordinate-keyed trigger-state override,
  not the transferred Armalion height-byte/static-mask contract. The base
  branch has new live positive/negative witnesses; complete actor traversal,
  support selection and trigger-index mutation remain open. See
  [footprints](formats/footprints.md).
- The alleged max-HP spawn loader is a sector loader. That attribution is
  withdrawn. The actual derivation was found in CalcResults' callee81F4FFA,
  corroborated by ENG5658F0/RUS565BA0 and observed live; full modifiers,
  field naming and numerical parity still require focused verification.
  See [combat formulas](engine/combat-formulas.md).
- Finding1171's purported XP-gauge denominator belongs to level-up learning
  points; thresholds, points and gauge fraction are separate contracts.
- Retail has eight classes, including the original Vampiress.
  ~~The current seven-entry class-model map is incomplete.~~ **Updated
  2026-10-04:** class 6 now resolves the native day body `VLADY_D.GRN`,
  verified through the production textured body path. Type 7's `VLADY_N.GRN`
  is a second form, not a selectable ninth class. All eight body mappings
  exist; form mechanics, completed tutorials and storey occlusion remain open.
  Current production callers and absent systems are enumerated in the audit;
  old “gate-only” labels are not a current implementation census.
- The image benchmark currently refuses repeatability; the old absolute
  start-scene percentage is not a measure of game completion.

This is a targeted correction, not a claim that the entire historical index
has been revalidated or that all retail semantics are implementation-ready.


Nineteen documents carry an `## Open` section. Three of them — `balance-bin`,
`tech-stack`, `build-survey` — say "nothing open" and are deliberately absent
below. The rest are indexed. An audit on 2026-08-16 found five items that were
open in their own document and missing here; they are the five marked
**(indexed 2026-08-16)**. An index that under-reports is worse than no index,
so check this list against `grep -l '^## Open' **/*.md` when you add a
document. Count the HEADINGS, not the files: as of 2026-08-17 `ui-taskbar`
carries two, so nineteen documents hold twenty `## Open` sections.

One section is an exception to that rule and says so: **Decisions waiting on a
human** (added 2026-08-25) holds the two places the project is deliberately
stopped on a judgement call rather than on missing evidence. It is not indexed
from any document.

Three items were opened on 2026-08-17 by measuring the start scene against
retail rather than by reading the binary — the overlay tile selection, the
authored draw order for building parts, and how a filled art slot is
composited. Each is marked **(opened 2026-08-17, row N)** and each carries the
hypotheses already REFUTED for it, because that is the expensive half.

## Formats

| Question | Where it lives |
|---|---|
| ~~Two FX hybrid animation decoder gaps.~~ **Struck 2026-08-27 (row 1168):** sampled records are count-zero `12+68*N`; ordinary records use `52+16*nt+20*nq+40*nu` with mat3 keys and no trailer. Full corpus: 128/128 sampled, zero false positives, 28 hybrid entries. Sampled replaces sparse ordinary per duplicate bone id. | [formats/granny-grn.md](formats/granny-grn.md) |
| ~~Does retail draw triangles no material group claims?~~ **Struck 2026-08-27 (row 1167): no.** ELVE_SORCESS emits exactly its seven declared glDrawElements batches, no six extra 14-triangle calls; SERAPHIM/GLADIATOR controls emit every declared batch; sole indexed model draw callsite 0x8053935 makes the trace exhaustive. Port must skip all unclaimed geometry, including single-texture entries. | [formats/granny-grn.md](formats/granny-grn.md) |
| **(opened 2026-08-26, row 1116)** **The material-group join moved the start-scene world band 11.00 → 11.06 (MAE 5.05 → 5.19).** Inside the gate's 0.10 tolerance, but above the port's own 0.01pp run-to-run score noise (row 1109), so it is a real if small movement rather than noise. It is NOT the dropped ungrouped triangles — drawing them back for single-texture entries left the number unchanged at 11.06. The cause is the split itself: start-scene objects now take their per-batch textures instead of a single one. Whether that is nearer retail per-pixel is unmeasured; the join it rests on is stated by the file and unanimous on 1563 of 1565 entries, so the reading is not in doubt — only its pixel consequence. | [formats/granny-grn.md](formats/granny-grn.md) |
| ~~**(opened 2026-08-20 row 1053)** The Seraphim ships as two rig revisions.~~ **Struck 2026-08-21 (rows 1054–1056).** One skeleton with re-proportioned arms (forearm −11.7%, hand −13.3%, Finger01 +35%, all at 0.00° of angle); her body mesh is on the revision carrying her idle, her armour and her walk on the other, and the clip corpus splits the same way. Uniform scale refuted (dividing out the best fit makes it worse, 0.255 → 0.036) and a different bind pose refuted (direction agrees ~0.89 for every pair, matched or not). `MIN_SCORE` was never wrong — it separates two real regimes, both the same character. The quantity was: `BIND_POSITION_TRACKS` is false, so a clip carries rotations bound by bone NAME and the rest positions Rigs scores on are discarded before playback. Fixed by learning the prefix from the clip geometry proved; both gates pass. | [formats/granny-grn.md](formats/granny-grn.md), [engine/game-wiring.md](engine/game-wiring.md) |
| ~~One mesh's vertex count disagrees with an outside reading, 279 against 280.~~ Struck 2026-08-15: retail's own index array for that batch resolves to 279, so the outside reading is the wrong one. | [formats/granny-grn.md](formats/granny-grn.md) |
| Bink `.bik` and Miles `.mss` are third-party formats we do not decode. (`mixed.pak` was listed here in error — the engine had read it; struck 2026-08-15 and confirmed in a second build.) | [formats/pak-containers.md](formats/pak-containers.md) |
| ~~Whether the `0xC8` record type ids share the `items.pak` id space.~~ Struck 2026-08-16: they are `items.pak` record indices — 85% against a 34% control, while the rival `global.res` reading scores 65% against a 63% control, i.e. chance. | [formats/pax-saves.md](formats/pax-saves.md) |
| ~~Only opcode handlers 40, 44 and 111 remained behaviorally unresolved.~~ **Struck 2026-08-27 (row 1169):** 40 inserts fixed 88-byte vector records; 44 selects NPCUWR creature-name templates; 111 upserts keyed string/numeric 100-byte slot records. Twenty-one compiler keyword names remain absent, but no executable behavior is unbounded. | [formats/script-bytecode.md](formats/script-bytecode.md) |
| ~~`world/static.pak` WldxEntry `+0x08` target unidentified.~~ **Struck 2026-08-27 (row 1157):** it is the intrusive `NonStatic.PAK` object-ref chain head; refs resolve through `cObjectManager`, next-ref is object `+0x30`, and retail removed both the objects and all heads. | [formats/world-sectors.md](formats/world-sectors.md) |
| **Shared ordinary static/model composition implemented (1262–1263); native actor projection and initial daylight lighting implemented (1266).** Actors, objects and blob shadows share native cell/pass ordering. **Still open:** cross-model native shared-depth equivalence, live retail multi-actor/special-pass coverage, liquid/special-vector composition, solar RGB/pulse/transparency and remaining raster differences. | [formats/world-sectors.md](formats/world-sectors.md), [engine/game-wiring.md](engine/game-wiring.md) |
| **Shelf-candle ordering corrected (1222); global static ordering implemented (1237); ordinary models inserted (1263).** The old all-statics-then-models architecture is removed for registered production actors and objects. This does not establish whole-world parity. | [formats/world-sectors.md](formats/world-sectors.md) |
| **Actor shadows — geometry/lattice anchor and encoded FIFO composition implemented (1232/1234/1263), raster parity open.** Root/foot SHADOWDOT packets now draw directly in the encoded canvas before their actor; the spatial shadow is excluded from its cropped target. **Still open:** matched posed-bone/subpixel agreement, native cross-model depth behavior and projected/stencil branches. | [engine/game-wiring.md](engine/game-wiring.md) |
| **(opened 2026-08-25, row 1100; ANSWERED 2026-08-25, row 1101 — ~~apparently NOTHING~~; corrected2026-10-06)** **~~What does retail equip a new Seraphim with?~~** `cEngine::initGame`'s `equipe` step fills two arrays — `dword_8B89740[class*20+slot]` worn and `dword_8B899C0[class*8+i]` carried — from `equip=<CLASS>,<slot>,<itemid>` and `inventory=<CLASS>,<itemid>` lines in the balance text. **No such line exists in the install, in `balance.bin`, in any build we hold, or in the 88k VK corpus**, and a zero entry is skipped — ~~so on a stock install she is equipped with nothing and the capture shows her BASE RIG.~~ **Correction2026-10-06:** a guarded fresh native actor/item baseline joins worn17/type4007/slot0 and18/type7901/slot13, plus carried three type5171 potions and torch22/type5633; empty balance equip arrays do not establish an empty entire loadout. See [native route](engine/seraphim-native-route.md). **MEASURED 2026-08-25, row 1102 — the port-side consequence is settled and it is NOT equipment.** A `--nodress` flag was added to `main.gd` and the bare rig measured against the same retail frame: dressed 10.95% world band / 31.10% hero box, bare 10.92% / 29.94%, hidden 10.88% / 28.81%. Undressing recovers **0.03pp of her 0.78pp** (~4%) and hiding her entirely still scores best, while the dressed and bare port renders differ from EACH OTHER by 2,324 px — the outfit is plainly drawn and simply does not move the score. **What remains open is the base rig itself: mesh, texture, pose or scale**, which is where the 0.34pp surface gap actually lives. This independently reproduces row 1018. The parser is reached through a pointer and its call site was not traced. Original text: **What does retail equip a new Seraphim with?** The port dresses her from `sets.bin` set 6, which `main.gd:47` documents as a placeholder — *"a full starting kit is not what a new retail character has… a real inventory replaces it"* — and the capture shows retail in light blue armour and white boots against the port's heavy dark plate. Worth **0.344pp of the world band** in surface disagreement alone, plus a silhouette mismatch on top. Row 1018's "unmoved by dressing" does not close it: bare rig and set 6 are equally wrong. **Drawing her at all is currently a net −0.07pp** — hiding the mesh scores better. | [engine/game-wiring.md](engine/game-wiring.md) |
| ~~**(opened 2026-08-25, row 1105)** **What places the NPC standing beside the Seraphim at the start?**~~ **STRUCK same day, row 1106.** She is created and positioned by **`QIS_OnEnter1`, the OnEnter hook of quest 1, `Tutorial`**: `CreateNPC res:17095, 679, novizin1, auftrag10, 1, ECS_HEALING` followed by `NPC_Goto res:17095 -> cell (3237,2514)`, then `QuestKompassObj res:17095`, which is the `?!`. Creature 679 is `NOVIZIN02.GRN`. **No coordinate scan could ever have found her: `CreateNPC` carries no position** -- its tags name a handle, a creature id, a script name, a task and a combat art, and the cell arrives one record later against the handle. The cell predicts a screen offset of exactly (-96,+96) px against a measured (-95.1,+98.0). The same pass corrected row 1105's world-to-pixel scale from 2.0 to 1.0 (`main.gd:734` sets zoom step 1; `iso_camera.gd`'s declared default is 0), which changed no conclusion but had doubled the inferred cell. What is now open is INTEGRATION: the port's `Sacred.Vectoren` resolves the hook and `world/quest_log.gd` can run it, but nothing fires quest 1's OnEnter on a new game. | [formats/script-bytecode.md](formats/script-bytecode.md), [engine/game-wiring.md](engine/game-wiring.md) |
| ~~**(opened 2026-08-25, row 1107)** **One global character scale, and a second model now disagrees with it.**~~ **STRUCK 2026-08-25, row 1108 -- THE CLAIM WAS MEASUREMENT ERROR.** The "10-19% too tall" came from a retail mask that had swallowed the `?!` marker above the NPC and her drop shadow below. Segmenting her on brightness inside her own column gives **retail 122 px against the port's 125 -- 2.4%**, inside the 6% the original calibration disagrees with itself by. `RETAIL_HUMANOID_PX / REF_HEIGHT` = 133/73 PASSES its first independent second-model test, and drawing that NPC at the hero's own cell lands her feet on exactly the hero's foot row, so there is no per-model rig-origin offset either. What remains is **animation phase**: the same rig at the same scale draws 125 px tall at one cell and 152 px at another, because `main.gd` seeks each NPC by a hash of its cell. See the new item below. | [engine/game-wiring.md](engine/game-wiring.md) |
| ~~**(opened 2026-08-25, row 1108)** **Which clip a scripted NPC should play, and at what phase.**~~ **HALF CLOSED 2026-08-25, row 1110.** The CLIP half was a plain defect: all three NPC builders called `Rigs.clip_for()` (best geometric score) where the hero path has always called `rest_clip()`, so the start NPC was playing `PRSS_WALK_BH` -- walking on the spot. `clip_for` gives the Seraphim herself a two-weapon special attack, which is why the hero already avoided it. Fixed for `--creatures` and `--npcs` too. **The PHASE half stays open**: `main.gd` still seeks each NPC to `fmod(|cell.x*7 + cell.y*13|, anim_length)`, an arbitrary but reproducible phase with no relation to retail's, and retail's own figures animate (row 1104), so neither side can be settled from one frame. | [engine/game-wiring.md](engine/game-wiring.md) |
| ~~**(opened 2026-08-25, row 1110)** **The port draws rigs semi-transparent.**~~ **STRUCK SAME DAY, row 1111 -- THERE IS NO SUCH DEFECT.** I read it off a 4x crop that compared retail's nun, who is turned AWAY from the camera, against the port's, who faces it: what looked like legs and arms showing through a robe was the garment's own front, gold filigree and all. Rendering the port's rig at yaw 180 shows a solid, opaque figure with a face. Two measurements agree: every one of the ten character skins sampled is opaque on EVERY texel (a=255, zero partial), and switching the material to `TRANSPARENCY_ALPHA_DEPTH_PRE_PASS` -- retail's own model, since `install/sacred` links `glAlphaFunc` and `glDepthMask` -- changes the frame by **zero pixels**. The material was left as it was; only the comment was fixed, because it claimed `DEPTH_DRAW_OPAQUE_ONLY` "still writes the depth buffer", which is the opposite of what that mode does. | [engine/game-wiring.md](engine/game-wiring.md) |
| ~~**(opened 2026-08-25, row 1105)** **The port runs no `cInterpretSQW`, so it draws no scripted cast anywhere.**~~ **STRUCK 2026-08-26 (W4ScriptScheduler):** retail's scheduler is `cInterpretSQW`; on sector/region change it builds a procedure name (Sector<secX>%3.3d<secY><Phase> / Region<id><Phase>), resolves via linear scan of the FunkCode/vectoren.bin symbol table at 0x8b8b36c, runs through `WorkFunktion` 0x825d7a2; enterSector/initSector first call enterRegion/initRegion; initRegion gates Region%dInit behind a per-region init-once bit. Fully closed — findings 1134/1135/1136. | [formats/script-bytecode.md](formats/script-bytecode.md) |
| **Actor shape and volume corrected (findings 1247, 1265–1266).** Absolute local position/quaternion binding is joined by full rest/animated scale-shear transport, fixing the wolf's distortion. Native body projection, model scale, facing and directional Gouraud lighting replace the calibrated scale/front-on flat-ramp path. Hero/novice topology and normals match retained native poses; wolf matrices have a guarded native oracle and twelve inspected idle/walk/run poses. **Still open:** gameplay motion selection/rate/phase, general nonuniform-native-scale normal parity, solar light behavior, native cross-model depth and final corpus-wide pixel parity. | [engine/game-wiring.md](engine/game-wiring.md), [formats/granny-grn.md](formats/granny-grn.md) |
| ~~**(opened 2026-08-25, row 1076)** **Three global script files retail names and our install does not have.**~~ **STRUCK 2026-08-26 (rows 1146/1147): DEAD AS INPUTS; they are write-only exports.** Windows demo `sub_445470` references each full filename exactly once: `sgf.bin` at 0x44851D, `sgq.bin` at 0x44860D and `sgqp.bin` at 0x4486F6, always as `fopen(..., "wb+")` followed by `fwrite`/`fflush`, never as a read. The adjacent `* scripts/functionen` / `quest` / `questpool` strings go only to DEBUG.LOG logger `sub_5D95D0`. The real runtime inputs are the per-class `StartCode.bin`, `FunkCode.bin`, `QuestCode.bin`, `QuestPoolCode.bin` and `Vectoren.bin`, opened `rb` and parsed by `sub_44C320`; the port already consumes that family. The original `0x6a4a00` attribution was also wrong for this demo image (it lies inside `sub_6A47D0`, unrelated state initialization), not a stage table. | [formats/script-bytecode.md](formats/script-bytecode.md) |
| **(opened 2026-08-25, row 1086)** **`floor.pak`'s bit split is data-dependent and our gate pins it.** The 16/16-vs-17/15 boundary tracks `tiles.pak` crossing 2^16, confirmed on three corpora (Armalion 13,402 → 16/16; Sacred Plus 47,099 → 16/16; retail 90,132 → 17/15), and all three files are `OBJ` v1 with the same 16-byte record, so the version byte does not carry it. `engine/checks/floor_check.gd` hardcodes `LOW17` and `TILE_COUNT := 90132` — correct for the install this project targets, wrong for any pre-Underworld data. Open only as a decision: leave it pinned, or derive the split from `tiles.pak`'s count. Not changed unilaterally. | [formats/world-sectors.md](formats/world-sectors.md) |
| ~~**(opened 2026-08-25, row 1089)** **Does retail resolve a loose `DLC/` file ahead of the pak entry?**~~ **STRUCK same day, row 1091 — NO.** `srr.dll` is a runtime code patcher (34 signatures, `VirtualProtect`, `winsig.c`, targets `2.29`) that rewrites Sacred's file-open sites to consult a directory table. Retail has no such precedence and the port needs none. Original text: The Raven Rock 1.3b patch ships 990 loose files in `DLC/` — 68 of 68 `.grn` and 606 of 915 `.tga` already exist in retail's `models.pak` / `texture.pak`, so two thirds of it is replacement art. An override layer is the obvious reading, but **no load-order code has been traced**, and `srr.dll` (704,563 bytes, unread) may be doing the redirection rather than the engine. If the engine does it, the port needs the same precedence. | [formats/pak-containers.md](formats/pak-containers.md) |
| **(opened 2026-08-25, row 1081)** **Four VK files still unexamined, and one is a policy question.** ~~`SacredFilesRes.zip`~~ **STRUCK 2026-08-25, rows 1083/1084** — opened: 1289 was the byte size, not a count; it holds 50 names, all of which resolve, and it exposed the `globalres.py` hash bug; ~~`sacredtools 3.3` carries a CHM~~ **STRUCK 2026-08-25, row 1082** — opened: it names 56 keys, 55 already known, and its value is the per-key SEMANTICS now in [generated/settings-cfg-keys.tsv](formats/generated/settings-cfg-keys.tsv); ~~`granny.dll1`~~ **STRUCK 2026-08-25, row 1085** — identity confirmed 101/101 against both builds; it is the NATIVE 1.x runtime and removes the unaudited `grn2gr2` step from the ground-truth chain. Unrun; stays in `donotpublish/`; and a 16 MB `Funktionskonzept zu SACRED 2` by Franz Stradal, 2005, is a first-party Ascaron internal design document — a PUBLISHING-POLICY question before it is a research one. | [formats/install-inventory.md](formats/install-inventory.md) |
| **(opened 2026-08-17, row 1021; ~~STRUCK~~ 2026-08-20, row 1050)** **~~How a filled combat-art slot is composited.~~ It is not composited.** The combat-art record at 0x8793D00 names the art's own icon texture at +0x0C -- GUI_MOVE_HARDHIT.TGA, GUI_MOVE_ATTACKE.TGA -- so there was never a compositing rule to find, and row 1043 already showed the slot picks one of three whole per-art images (EMPTY / LOAD / FULL) and SLICES it at the regeneration waterline rather than layering anything. The shape-correlation sweep below topped out at 0.40 across 440 candidates because it was asking the wrong question, not because the answer was hidden. Kept for the negative results. **Original text:** How a filled combat-art slot is composited.** The art is not in `GUI_MAIN_01`…`06` (best error 56, where genuine finds score under 1.0) — each art has its own texture, 440 `GUI_MOVE_*`/`GUI_MOVES_*`/`GUI_SPELL_*`/`GUI_SPELLS_*` entries, each a 256×256 with the picture in the top-left ~64×64. But a slot is at least three layers: the icon is a dark greyscale disc while retail shows those swords blue over a green orb inside a gold ring. Shape correlation across all 440 tops out at 0.40 with no separation, so search is exhausted from both directions; what is missing is the compositing rule (the backing colour's source and the framing ring). | [formats/ui-taskbar.md](formats/ui-taskbar.md) |
| ~~`wpmod.bin`'s record length rule, and its field names.~~ Struck 2026-08-16: length = 54 + 6×int[53]; and the tag→column map is transcribed from the compiler that writes the file — `mod:`=int[6], `var:`=int[7], ten channel triples at int[8..37], `EWT_` type at int[38], `MinLev:`=int[39], `MinRare:`=int[40]. Its `blk[1]` id namespaces are closed too (0 = `Spell:`, 599+skill, 801–820 = `Bonus:`), as is the block's shape: it is a tagged union whose magnitude slot depends on the source section. What the magnitudes are *denominated* in stays unknown — no tag names a unit. | [formats/install-inventory.md](formats/install-inventory.md) |
| ~~`treppe.bin`'s key encoding and `world2.bin`'s index space.~~ Struck 2026-08-16: treppe packs `(level<<26)｜(y<<13)｜x` (2494/2494 = 100.0000% vs a 61.3% control — the earlier refutation had the wrong divisor), and world2 is a u16 sector-presence grid set-identical to keyx. `static10_18.bin`'s key space is still refuted as a packed position (45.5% against a 60.5% baseline). | [formats/install-inventory.md](formats/install-inventory.md) |
| ~~Why `world.bin` lists only 3854 of the 6050 sectors.~~ Struck 2026-08-16: it is a legacy-savegame remap listing the pre-expansion sectors, read only when `floor.pak` exceeds 139,999,999 bytes. `static10_18.bin` is the same idea for triggers (save v10→v18); neither is needed by a port starting from current saves. | [formats/install-inventory.md](formats/install-inventory.md) |
| Whether `treppe.bin` is queried at all — no lookup site was found by member-offset search, and `sacredserver` has no `treppe` string. | [formats/install-inventory.md](formats/install-inventory.md) |
| `vectoren.bin` section 2's two enums at `+0x104` and `+0x108`, and whether the dynamic-quest region system shipped functional — its content is placeholder (`ToDo:-1.<slot>`) in every base tree. | [formats/install-inventory.md](formats/install-inventory.md) |
| What references a `wea.bin` equipment pool (0…255) or a `sndprofiles.pak` profile index (0…8191). Neither `items.pak` nor `creature.pak` carries a column that agrees. | [formats/install-inventory.md](formats/install-inventory.md) |
| ~~What selects the current music/atmosphere profile as the player moves.~~ **Struck 2026-08-16 (row 960).** It is in neither of those because it is a per-sector field in `world/sectors.keyx`: 6050 records of 768 bytes (and `256 + 6050*768` is the file length exactly), each carrying a climate byte and a 256-byte `cSectorEnvironment` with a region id, a `SOUND_FX_*` music id and a secondary atmosphere id. `sub_80DB27C` reads them on sector CHANGE. `sndprofiles.pak` is ruled out — it is the per-creature combat sound variation sets. | [formats/install-inventory.md](formats/install-inventory.md) |
| **(indexed 2026-08-16, narrowed 2026-08-20 row 1026)** The `.acs` argument encoding. Half of it is now settled: when a string is a call's **first** argument it is hoisted to the end and the extra word is the **total argument count** (30 calls fit). When the string is **already last** there is still an extra word, but it is neither the count nor a constant — `creature_setDialog (0, "…")` emits `0 0`, `creature_onDeath (0, "onDeathSkeleton01")` emits `0 1` — and every string-last call in this container has all-zero scalars, so the corpus cannot decide it. The container's other unknowns (the branch, the header, the string padding) closed in the same pass; the VM's own `asm rsp`/`mov`/`movi` and opcode 33's three zero operands did not. | [formats/armalion-acs.md](formats/armalion-acs.md) |
| **(indexed 2026-08-16)** HP is in no table read so far, and neither are the attack and defence ratings — `creature.pak` carries base *attributes* and retail derives the combat numbers from them. | [formats/creature-pak.md](formats/creature-pak.md) |
| **Closed (rows 1171-1181).** Same as before, plus: **Wire A landed on 2026-08-28 (row 1181):** the door-bit branch now lives on the polarity-corrected gate. Engine `world/walkable.gd::_terrain_open` reads WldxEntry +0x1e bit 2 (door signal, world-sectors.md) before the byte-26 fallback and, when set, walks the +0x04 static chain for the blocker (flag & 0x200), reads its 16-bit object mask at +0x2b and type id at +0x27, looks up the type table via the new `Sacred.TriggerType` reader at triggers.pak +0xa, and reports walkable iff (object_mask & type_mask) != 0 (row 1155 polarity). `Sacred.Statics` gained `flags(idx)`, `mask(idx)`, and `blob(idx)`. Three new GUT checks (`walk_door_bit_doesnt_allow_check.gd`, `walk_door_bit_does_allow_check.gd`, `walk_no_door_uses_byte26_check.gd`) pin the negative, positive, and byte-26-fallback paths against synthetic single-sector worlds at user://. **Wire B landed on 2026-08-28 (row 1180):** `formats/models.gd::clip()` now dispatches per-record rather than per-entry. SAMPLED iff the count dwords at +24/+28/+32 are all zero AND span == 12+68*N exactly; ORDINARY otherwise. Merge walks records in file order and replaces ordinary with sampled for the same bone id, collapsing FX_E_IDLE_BH.GRN (2583) and FX_G_IDLE_BH.GRN (2585) from 24 records each to 12 sampled, matching the 12-bone count so `clip_track_bone()`'s positional bind now succeeds. **Wire C landed on 2026-08-28 (row 1179):** model_view.gd no longer draws the single-texture `<clay>` fallback for triangles no group claims. Leftover triangles are still counted (`ungrouped_triangles`) but no surface is emitted for them. `checks/wire_c_ungrouped_check.gd` pins the property over 265 single-texture entries with multiple groups. The 12 live-capture breakpoints (ring draw, crit apply, AI driver, all 8 cPath vtable entries, regen ticker, respawn timer) were set in 4 GDB-mediated runs of install/sacred 1.0.02 and none fired (row 1178). The 32-bit preloads (xshim, autopilot) are dropped by GDB 64-bit ld.so and sacred crashes at 0x0; plain-shell runs of the same binary complete normally. Closing the live ring-fill / crit downstream / AI-vs-cPath / respawn A/Bs requires a working GDB session or a separate physical host. Static evidence is in hand; only the live pixel-level ring/crit readbacks remain open. | [formats/ui-taskbar.md](formats/ui-taskbar.md) |
| **(indexed 2026-08-16)** The Armalion script API id space is not joined to retail's opcodes: ~85 API names, 62 recorded with handler addresses, against a 141-entry dispatcher whose ids do not line up. | [builds/armalion-source-tree.md](builds/armalion-source-tree.md) |
| ~~**The whole symbolic `Res:` namespace resolves in no shipped file**~~ **Struck 2026-08-16 — the claim was false and the cause was our own arithmetic.** The name hash was transcribed correctly but reimplemented in 64-bit GDScript, while retail runs it in int32 where `113*v` wraps from the fifth character on. The two agree for exactly four characters, which is every numeric key in the shipped files and no symbolic one. With the wrap in place NPC names resolve 1521 of 1521 (was 1377), 319 of 1242 static `QuestBook` keys come back as English quest-log prose, and the rest are runtime-composed rather than absent. See row 954. | [formats/global-res.md](formats/global-res.md) |

Nothing is open on `.pak` framing, `tiles.pak`, `global.res`, `mixed.pak`, or
the `balance.bin` layout and key names. The world cell record is fully
accounted for; nothing remains open in its 32 bytes.

Audio is no longer open: `sound.pak`, `sndprofiles.pak` and `mp3/` were
decoded end to end on 2026-08-16, including the `SOUND_FX_` symbol table in
the executable that names every blob.

## Engine behaviour

| Question | Where it lives |
|---|---|
| ~~The combat RESOLUTION step is undecoded.~~ **Struck 2026-08-20 (rows 1036/1037).** It is `sub_81FAC30`: four damage channels through the same curve to-hit uses, `dmg = raw·(1 − 1/(raw/armour + 1)^k)·(100 − resist)/100`, with the **level difference as the exponent** rather than an accuracy term, one-sided and saturating at 98 levels. Confirmed live at 64 of 64 channels; `roll < chance` is the hit, 18 of 18. Wired into `world/combat.gd`. ~~**The HP subtraction instruction and max-HP spawn loader are unidentified.**~~ **STRUCK 2026-08-26 — finding 1140.** Caller `0x8173CCC` subtracts `sub_81FAC30`'s result from current HP in-register and calls setter `0x819AE2A`; its exact pool store is `mov [eax+ecx*4+0x4C8],edx` at `0x819AE3B`, while clamped setter `0x819AE44` bounds against max HP at `+0x4CC`. Spawn/load functions `0x80EF028` and `0x80EF4EE` fill the contiguous creature block through current/max HP at `0x80EF3A9/0x80EF3B5` and `0x80EF8C8/0x80EF8D4` after record reads through `0x85FE454/0x85FE26C`. **Still open:** what the weapon-slot flag selects and where criticals enter; no sample had a nonzero resistance byte or elemental channel, so the resist term and the `|a3| <= 0.001` guard remain structural only. | [engine/combat-formulas.md](engine/combat-formulas.md) |
| ~~No recovered name has been confirmed by behaviour.~~ **PARTLY STRUCK 2026-08-29:** the script-spawn path is now behaviourally confirmed (retail's `Spawncreature ohne Waffenpool` log vs `Funk.rolls_for` predictions across an 18-sector walk; every spawn in a rolled sector, zero in six zero-roll sectors; per-id confirmation of the undrawn thief rolls stays open). Function-*name* confirmation still covers none. | [engine/decompilation-coverage.md](engine/decompilation-coverage.md) |
| 11,303 of 13,716 callables in the retail binary have no identity, and the vtable route that produced the other 2,413 is saturated. Widening the assert-string pattern past `c[A-Z]` adds ~9 names, so that route is close to saturated too. | [engine/decompilation-coverage.md](engine/decompilation-coverage.md) |
| The fully-decompiled corpus ([engine/decompilation-corpus.md](engine/decompilation-corpus.md)) names each Windows build only out to its RTTI vtable slots — retail release binaries carry no debug strings, so neither the assert-string nor the `eh_frame` route transfers, and no Armalion-catalogue join has been applied to them. | [engine/decompilation-corpus.md](engine/decompilation-corpus.md) |
| ~~Which creature-struct offset is which named attribute.~~ **Struck 2026-08-16 (row 959).** `sub_81FA5AA` and `sub_81FA622` read `AT = f32[+0x5A] * f32[+0xE6]` and `PA = f32[+0x5E] * f32[+0xEA]`; `CalcResults` builds the bases as `0.5*(STR+DEX)` and `0.2*STR + 0.8*DEX` over the first and third of the six u16 at `+0x10`, plus a flat gear term, from a per-class coefficient table that is identical for every class in retail. `ProzAW` scales a non-hero's ratings by difficulty. The `+0x3C/+0x3E/+0x40` triple is NOT AT/PA — it is three speed percentages. | [engine/combat-formulas.md](engine/combat-formulas.md) |
| The Granny converter cannot be driven past a null dereference on any real Sacred `.GRN`. Reopening means a different converter build, not a different way of calling this one. | [engine/granny-runtime-oracle.md](engine/granny-runtime-oracle.md) |
| ~~**(opened 2026-09-01, row 1220)** `HORS_DYING_A.GRN` refuses to decode.~~ **Closed 2026-09-07 (finding 1235):** the count-zero discriminator was reading interleaved pose components as split-layout counts. The explicit record +8 storage flag restores 26 clips, including HORS with 48 records and 1.1-second duration. Exact-size validation remains; FX duplicate-bone merging and the ordinary variable-count wolf still pass. Consolidated gates: **51 pass, 0 fail**. | [formats/granny-grn.md](formats/granny-grn.md) |
| ~~**(opened 2026-08-17, row 990)** **What decides OUTDOOR walkability.** The region grids are the shipped navmesh (row 308) but cover only 26.55% of the start area. Everything else falls through to `byte26 != 1 && byte26 != 4`, taken from Armalion's `sub_4B0220` — and byte 26 is a **terrain height corner** in retail data (`+0x18`/`+0x19`/`+0x1a`/`+0x1b` statistically identical, `r=+0.86` between neighbours), while the retail binary contains **no** `cmp byte ptr [reg+0x1A], 1` or `, 4` at all. So 96.06% of the port's walkable ground rests on a comparison against terrain height. No cell field tested (`+0x1f` low/high nibble, `+0x1e`, `+0x1a`, static chain, floor chain) predicts the navmesh's own answer better than its 91.01% base rate. (2026-08-26, row 1141: byte26 confirmed a height/light byte; real outdoor rule is footprint/collision-based — see W2.) Two untried leads: Armalion's second branch (`*(DWORD*)cell & 4` → a static-object chain lookup, never ported), and whatever retail's own movement code reads instead.~~ **STRUCK 2026-08-26 (rows 1141/1148-1151):** outdoor walkability is a 16-bit collision-class BITMASK (object_mask & type_mask != 0), not geometry; the door-bit (`cell[0] & 4`) walks the static chain for a blocker (flag `+0x08` bit `0x200`), reads its 16-bit mask at `+0x2b` and type id at `+0x27`, and the type table per-entry mask at `+0xa`; see footprints.md; polarity corrected by assembly + retail controls in row 1155. | [formats/world-sectors.md](formats/world-sectors.md) |
| ~~**Retail's player walk speed.**~~ **Struck 2026-08-17 (row 1013).** Measured twice from retail itself via the autopilot shim: click-walk along one iso axis, framebuffer captures every 500 ms, phase-correlate — the camera tracks the player, so its total scroll is the walk. Both runs: 5.77 cells net over ~4.1 s = **1.4–1.6 cells/s**; zoom pinned by sprite height from the same frames. `Movement.CELLS_PER_TICK` set to 1.5 (was 4.0 — the port ran ~2.7× too fast). Residual ±0.15 cells/s from the 500 ms bracketing; a tighter number wants an in-process position re-scan in the same run. | [engine/game-wiring.md](engine/game-wiring.md) |
| ~~**Water is not rendered at all.**~~ **Struck 2026-08-17 (rows 1008/1011).** The port draws the animated liquid pass: 14-record material table read off the Linux binary's unrolled initialiser and rendered as extra sector surfaces above the overlays; controlled A/B, `b>r` on 0% of sea pixels before, 100% after. Row 1008's first table reading was one slot off — it missed the second of two adjacent `B_WATER` blocks — and its claim that row 669's names were shifted is retracted: **row 669's names were correct**. The frame counts pin the true order (the pak's only 20-frame sets land on records 6/7 only under it) and `liquid_check` now asserts exactly that. | [formats/world-sectors.md](formats/world-sectors.md) |
| ~~**Which file holds the per-sector liquid material id.**~~ **Struck 2026-08-17 (row 1010).** It is in the keyx record itself: the 768-byte-record loader (`sub_80EF4EE`) memcpy's record bytes `0x1E9..0x2E8` (a 0x100-byte environment block) into a per-sector slice hung off the runtime sector at `+0x17C`, so the two ids are keyx record bytes **736** and **737**. Validated over all 1360 liquid sectors — every value in 0..13, sea = `B_WATER`, 22 sectors carry two different liquids at once. Wired as `World.liquid_id`; lava maps and mixed sectors now draw their own materials. | [formats/world-sectors.md](formats/world-sectors.md) |
| ~~**Liquid animation cadence**~~ **Struck 2026-08-17 (row 1011)** — measured, not a field: the draw picks `frame = ((ms >> 1) & 0x3FF) · count / 1024`, a fixed 2048 ms loop for every set (≈24.4 fps at 50 frames, ≈9.8 at 20); wired. Also recovered and wired: record `+0xD0` is a signed alpha multiplier over the cell's corner DEPTH bytes — retail's shoreline fade. **Reflection closed 2026-08-26 (row 1129):** reflective ids 0,1,2,3,10,11 draw a vertically mirrored quad using the same animated frame, per-corner light tint and fixed factor-8 depth fade; implementation and A/B are verified. | [formats/world-sectors.md](formats/world-sectors.md) |
| ~~**DUNKELELVE (models.pak entry 402) builds no rig.**~~ **Struck 2026-08-17 (row 1009).** The pairing was never a matching problem — the file states it: each `FormMesh` (0xCA5E0C03) carries a payload int32, the 1-based index over ALL Mesh nodes of the mesh its bone section belongs to. Validated corpus-wide (unique, in range, satisfies every size on all 971 declaring entries; agrees with the strict rule on all 807 it decides) and landed as `Models._pair_by_reference`, primary over both fallbacks. All seven class bodies build; decode count 920 → 955; the Dark Elf renders as a coherent figure. | [formats/granny-grn.md](formats/granny-grn.md) |

## Decisions waiting on a human — opened 2026-08-25

These are not research questions and no amount of measuring closes them. They
are the two places the project is deliberately stopped, and unlike everything
above they do **not** come from any document's `## Open` section.

| Decision | Why it is not mine to make |
|---|---|
| **An absolute target for the start-scene delta.** `analysis/tools/parity/start_scene_gate.sh` is a RATCHET (row 1098): it fails on a regression over 0.10pp of the world band and lowers its own bar when a run improves by more than the same tolerance. A ratchet needs no threshold — but it also never says "done". The world band is at **11.00%**; nothing in the data says whether 5%, 2% or 0.5% is the milestone. | The milestone is a definition of finished, and that is a product decision. |
| **Whether `--nodress` becomes the default.** ~~Row1101 establishes that a stock retail Seraphim starts with NOTHING.~~ **Corrected2026-10-06:** a guarded fresh native baseline has worn instances17/type4007 and18/type7901, plus carried potions/torch; absent balance equip lines do not establish an empty whole loadout. Row1102's historical set6/bare difference remains **0.03pp**, not evidence that either matches the current native equipment. No default is changed here: the bounded route must render its observed native loadout rather than trade fidelity against a regression score. | The old coverage-versus-fidelity decision relied on a withdrawn loadout inference; source/runtime qualification, not that inference, controls0.0.1. |

## Deliberately not open

These are settled decisions, not gaps, and re-raising them costs time:

- **Building construction and the interior/exterior swap** are not documented
  in this repository. Their settled half is entangled with render-architecture
  choices about the port, which are decisions rather than facts about a
  format.
- **What the individual balance tunables do to play** is not a format
  question. It needs the engine to consume them first.

## Named in retail, written up nowhere — opened 2026-08-25

| **(indexed 2026-08-27)** **Live crit-branch evidence is partial.** The static decode (row 1160) is correct: roll at 0x81fe042, threshold at 0x81fe088, applied fsubr 0.5 at defender_info+0x204, or 0x40000 to defender_info+0x200. A 10-hit live GDB run against the staged Valor's-Fortress opponents always saw roll=0 and the non-crit branch; both crit breakpoints fired zero times. The applied 0.5 subtracts from the defender cObject3D block, not the attacker, so the static prose "attacker crit multiplier 0.5" is wrong; the remaining open question is whether the defender-side subtract has any downstream effect on the four channel outputs. | [engine/combat-formulas.md](engine/combat-formulas.md) |

Four strings that are in `install/sacred_orig` right now, that no document in
this repository mentions, and that bear directly on open items. They surfaced as
leads from a community mod and were then confirmed first-hand in our own binary.

| String in the retail binary | Why it matters |
|---|---|
| ~~`cWorld::remapTrigger_load`~~ | **STRUCK 2026-08-25, and it should never have been listed.** `formats/install-inventory.md:144` already documented it — *"`static10_18.bin`, generated remap, magic `map` v0, 2 574 × 16 B; consumed by `cWorld::remapTrigger_load`"*. A grep that missed a prose doc put it here. **Chased anyway and it is a dead end for us:** it reads `bin\static10_18.bin` (verified: 41 440 B, magic `map\0`, count 2574, `(41440−256)/16 = 2574` exactly), and its one caller is the savegame **"Triggers"** block, gated on `stream_version ≤ 0x11` — a trigger-ID renumbering table for saves written by pre-release builds. **Not the missing half of `triggers.pak`.** |
| ~~`capture\world_spawn.txt` / `_num.txt`~~ | **STRUCK 2026-08-25 — dead code.** The writer is `0x082d790c` in `sacred_orig` and it does dump exactly what we wanted: per region 0…49, one line of `Lv / creature name / Sector:X-Y`, plus a 500-slot per-region census. But it has **zero call sites** — no `call`, no `jmp`, no function-pointer table entry anywhere in `.text`. There is no Settings.cfg key, console command or keypress that reaches it. Retained by the linker, unreachable at runtime. Unchecked: whether the Windows build reaches it. |
| ~~`DungeonRespawn`~~ | **STRUCK 2026-08-26 (W9Respawn):** a `balance.bin` config key (string `0x86db161`), parsed by loader `0x0812ba04` into global `0x8b89dec` (default 1000.0); respawn is a per-region timer `0x0827a158` (only caller `0x8270968`) selecting dungeon/outdoor interval by region type, reachable single-player. Findings 1130/1131. |
| `TRIGGER_INSERT_SPAWNRENEW`, `TRIGGER_INSERT_ATTRACTOR` | Named trigger kinds; the multiplayer packet vocabulary exposes the single-player taxonomy. |

None of these is a finding yet — they are four confirmed strings and no traced
behaviour. The first two are the ones to spend on.

## Not questions — integration debt
- **Scripted-cast NPC state (finding 1268):** cast NPCs are simulation
  actors and their rigs follow them. Two evidence gaps stay open rather than
  guessed: the retail `?!` compass art (QuestKompassOBJ routes through
  cEventUI2; it is in neither texture.pak nor mixed.pak by name — SIM_QUEST
  decodes as a spider icon) and the novice's pre-Goto origin cell (CreateNPC
  carries no position, so her walk distance is unmeasured). ~~The second
  assigned combat art's slot side needs a discriminator.~~ **Closed 2026-09-22
  (finding 1270):** element names (`UI_SPELL_*` vs otherwise) route the slot,
  and the named table also identifies element 132 `UI_QUEST_COMPASS` as the
  `?!` marker art.


Decoded, written up, and simply not wired into the engine yet. Named here so
they are not mistaken for research:

- ~~Shared ordinary dynamic/static scene composition was unwired.~~
  **Implemented (findings 1262–1263):** cropped model targets and encoded
  shadows join the native cell/pass sequence. Lowest-set-bit trigger admission,
  hide/restore, ordering ties, tree re-entry and sector lifetime are exercised.
  Native shared-depth equivalence and liquid/special-route composition remain open.
- **Numbered asset archives (finding 1259):** item target/rebasing and texture
  provenance are confirmed against a complete live type-3999 record; model
  and texture loaders have distinct slot bounds and name precedence. Primary-only
  readers do not consume these overlays. Subsequent merged motion patching
  remains a research gap, not an invented texture-style bias.
- **Duplicate texture-name selection corrected (finding 1258):** retail's
  reverse hash insertion is last-wins, unlike model names. The primary-archive
  reader is fixed and its Dwarf regression passes. This does not implement
  numbered archives or establish GPU-upload parity for every affected skin.

- ~~`triggers.pak` has no production reader.~~ **Wired 2026-09-07 (row 1231):**
  `formats/triggers.gd` supplies authored raw states to shared Interior and
  renderer admission. Script-created slots and save/interaction routing remain
  unwired; loading the authored table is not their implementation.
- `formats/equipment.gd` and `formats/wpmod.gd` each have a passing gate and
  **no production caller** — `equipment_check.gd` and `wpmod_check.gd` are the
  only things that construct them. Decoded and unwired, which is this
  section's definition. (`formats/sectors.gd` was the third of these until
  2026-08-16, when `main.gd` began firing the environment lookup on a change
  of the player's sector; link 6c in `engine/game-wiring.md` claimed "yes"
  for the whole of the interval it was gate-only.)
- `DefPos.bin` is **no longer integration debt**: it is a regenerable cache of
  `startcode.bin` + `funkcode.bin` that retail rebuilds whenever its `1234`
  magic is absent, which is true of 19 of the 20 shipped copies. A port has no
  obligation to read it.

---
Provenance: the `## Open` section of each document named above; the findings
log for the integration items.
