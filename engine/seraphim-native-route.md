# Seraphim native opening route — 0.0.1 oracle

**Status:** Historical native route observations, not an admitted R0 reference. Equipment, current-scene and fresh-save continuity, corrected R0, full-frame/audio and performance qualification remain open. The [whole-game plan](../../engine/docs/full-reimplementation-plan.md) uses the opening as regression evidence; W7's mounted Underworld work does not close these gates.
**Purpose:** Freeze the native causality and identity used by the bounded 0.0.1 Seraphim route without substituting the port's quest-74 demonstration.

## Evidence boundary

[Findings 1712–1714](../log/autoresearch-results.tsv) (2026-12-04) revisit
selected native movement attempts. Seeing intermediate steps did not prove
that the active move reached the requested destination and held idle in time.
Those attempts do not extend the historical equipment or restart evidence.
The [engine's playable route](https://github.com/openheilig/engine/blob/main/docs/development-status.md)
is separate evidence, not a replacement for the corrected native run.

Source-supported means the live LGP 1.0.02 reader/handler plus independent shipping Gold ENG/RUS code agree. Observed means the actual owned LGP retail process was driven and its presented frame and guarded memory read were retained privately. A file name, callback label, model render or passing engine repeat does not prove an executed quest consequence.

The measured live executable SHA256 is `8784ae11f876d1c7aeb2f9afeb4d721c8c6ac0c1788ac71b5d817095812528a4`. Raw scripts, captures, logs, memory JSON and saves remain in `donotpublish/tmp/m001-oracle/native/`; no dialogue prose or replacement data is distributed here. The original game install is input, not a fixture to package.

Canonical base content identity, measured with the existing engine
`formats/mod_manifest.gd` streamed full-byte contract, is schema1/
`whole-file-data-v1`, packages`[]`,
SHA256`623e3d9a44eaf823f4af0f6d1ab3989921d60acb9ee4b984d9c4bde45845de3e`.
It matches the earlier engine runtime profile; no second content-hash convention
or packaged retail fixture is introduced. Each private run also records launcher,
preload and settings identities. Native settings have SOUND1; configuration
alone is not audible/event parity proof.

## C0: actual opening identity

The selected base-campaign Seraphim template is `hero01.ptx`; StartPosition is cell3236,2511, layer1, sector50,39. The observed hero reference is1, type1, level1, XP pool0, HP119/119; held references `[0,18]`. Those values describe the sampled fresh session, not hardcoded future statistics or guaranteed random outcomes.

A guarded fresh baseline joins worn actor references17/type4007/family17 at
slot0 and18/type7901/family5 at slot13. Carried slots0/20/40 contain three
type5171 instances19/20/21, and slot60 contains instance22/type5633. Worn
items carry relationship44=hero1 with ownership tag0x400; carried items have
inventory_owner480=hero1. This contradicts the earlier conclusion that absence
of balance-text equip lines proves an entirely empty native starting loadout.
It does not rename type4007 from appearance or establish universal item rolls.

Quest1's `QIS_OnEnter1` is procedure11551, `funkcode.bin` offset1702864/length311. It creates handle `res:17095`, type679, script name `novizin1`; raw tag9 is `auftrag10`, followed by Goto and the compass. The observed novice is First Novice Leandra, reference694. Reference694 is a session observation; preserve the logical handle/type/role across independent runs rather than assuming a universal allocation address.

The actual opening includes native tutorial modals. Choosing the initial acknowledgement, rather than Skip Tutorial, is part of this route. A subsequent generic welcome/tip modal is distinct from the NPC's quest dialogue; dismissing it does not complete the quest.

## Tag9 is a native dialogue binding, not an inferred task name

The raw CreateNPC handler uses the tag9 string to look up an 80-byte dialogue definition by full name and case-insensitive equality. It writes the actor reference to definition+76, the definition index to unaligned actor+581 and the actor's dialogue flag0x80000. It is not sufficient to prefix an arbitrary task with `Dialog:` and declare success.

| Independent shipping build | CreateNPC handler | Relevant agreement |
|---|---|---|
| LGP live1.0.02 | `0x08283856` | Tag9 exact lookup `0x0825D466`; actor/back-reference binding and flag |
| Gold2.28 ENG | `0x00482510` | Same lookup and actor/back-reference binding |
| Gold2.28 RUS | `0x004828F0` | Same lookup and actor/back-reference binding |

The selected Seraphim definition is authored name `auftrag10`, definition ID-1, procedure11547. The procedure is exactly `Dialog:auftrag10`, offset1702362/length231, quest association1. Definition ID, runtime table index, procedure index and actor reference are separate spaces.

Actual C0/C2 samples show actor694/type679 ↔ runtime definition955/nameauftrag10 ↔ procedure11547, with the actor field and definition back-reference agreeing. The runtime contains additional same-name definitions without that actor reference; a substring search or unqualified last-match lookup is invalid evidence. `auftrag1001`, `auftrag1002` and `auftrag1003` are unrelated names.

## C2: native acknowledgement and journal transition

The actual retail dialogue called `Dialog:auftrag10`, then its acknowledgement called `exit01`, procedure11544 at1702124/70. The native log then names `QIS_Trigger9`, `QIS_OnEnter9` and `QIS_OnExit1` in that order.

The compiled callback performs NPCstate on the same handle to `auftrag09`, appends the tutorial journal entry, starts quest9 and ends quest1. Its EndQuest record is four bytes with **no arguments**. Native dispatch chooses the current procedure's quest association1; it does not end the newly started quest9 or require a fabricated explicit operand.

| Channel | Before NPC acknowledgement | After actual acknowledgement |
|---|---|---|
| Actor694 binding | definition955/auftrag10 | definition954/auftrag09 |
| Quest1 metadata flags |5 |3 |
| Quest1 journal status |2 |100(success) |
| Quest9 metadata flags |1 |5 |
| Quest9 journal | absent | status2, compass raw3201,2473 |
| Symbolic variable `09` |1 |3 |
| `auftrag09` definition state |8, unbound |13, bound to694 |

These are observed transitions. Metadata flags, symbolic bitmasks, definition state and journal status must not be collapsed into a single guessed “quest complete” boolean. Native finalization bit2 alone does not distinguish success from failure; journal100/101 does.

### Lifecycle source contracts

StartQuest raw20 resolves the quest and checks its enabled state, executes Trigger, sets runtime bit4, appends a 372-byte journal record and invokes OnEnter. The LGP lifecycle `0x0825E2F2` agrees with ENG`0x0046C160` and RUS`0x0046C540`. Finish chooses OnExit/OnLose, clears running bit4, sets finalized bit2 and writes journal100(success)/101(failure); LGP`0x0825FFE2`, ENG`0x0046CBE0`, RUS`0x0046CFC0` agree.

Quest9's OnEnter is procedure11539 at1701180/345. Its actual operand shapes include a two-integer compass, NPC movement/teleport, mode/media/effect operations and dialogue-state changes. An engine that refuses those operations has a real implementation gap; skipping them or coercing a zero-argument EndQuest into another quest is not faithful execution.

### Native branches are not interchangeable

`exit010` is a different branch, including calls to `tot1`/`extQuest09` and quest11 state changes. Skip Tutorial/native alternate choices are not proof that the ordinary six-robber objective was fought. This oracle route uses observed `exit01` and preserves the actual selected branch.

`extquest09` starts quest11 and ends the current quest9. Quest11's authored destination is the next command-post objective and uses handle`res:17085`; that branch is only qualified after its native trigger and dialogue transition are observed. Do not infer it merely from a decoded raw20 record.

## C1/C3: movement and authored encounter

The official [Sacred Gold manual](https://cdn.akamai.steamstatic.com/steam/apps/12320/manuals/manual.pdf), Controls pp14–16, distinguishes ground movement, held-left directional movement, enemy attack, NPC interaction, stair use and inventory right-click equip/use. Native held-left travel was observed crossing the chapel's layer1 onto outdoor layer0. The same-frame position, layer and animation are recorded, not guessed from camera motion or an unstable heap offset.

### Destination, direct held steering and release — source distinction

LGP input `0x080C6348`, Gold ENG `0x006172C0` and RUS `0x00617640`
construct event4 selector2/mode0 on the ordinary ground-press fallback.
The shared controller-active branch compares age strictly above0.5 seconds
and submits mode1; at/below that threshold it submits mode0 only when actor
action word252 is0 or2. Other states submit nothing on that short-age arm.
An existing special-input branch can subtract0.5 from the float press timestamp.
LGP's independent `0x080B9816` poll has its own double timestamp, physical-left
predicate and strict0.4-second comparison. Raw IEEE754 constants and the
milliseconds/1000 clock scale are source-proved; these are not measured gesture
latencies, and float timestamp quantization is not a timing guarantee.

The shared path reads the current pointer helpers rather than requiring motion
events. **Correction2026-10-12:** the former unconditional “short release retains
destination; long/direct release stops” wording omitted guards and modifiers.
Age-qualified release with the control modifier clear emits selector0 with zero
coordinates; modifier-held release emits selector2/mode0 destination instead.
Both flow to the shared controller-active branch. Short/equal/unordered age
skips release-specific construction, not necessarily all subsequent submission.
The independent poll's false-held arm clears its active bit/timestamp and emits
no stop event. Final event ordering/gesture latency remains outside this proof.

LGP `0x08240032` and RUS `0x004F4B80` set a direct flag from command mode1
only after eligibility guards; that flag bypasses ordinary path construction.
Ordinary-path failure can also set the flag, so it does not uniquely prove mode1.
Eligible local/linked actors independently test held-left. False writes movement
substate338=2 and returns before steering. The selector0/zero-coordinate event
reaches actual LGP `cCreature` slot7 `0x0816C244`: while actor state336=1 it writes
substate338=100. Both feed later wind-down; neither is immediate IDLE or a generic
stop-helper call at that release edge. LGP's actual caller passes one stack actor
argument and the routine returns normally; warned ST0/fastcall prototypes are
not source ABI contracts.

**Deferred stop completion, source-qualified2026-10-12:** movement substates2/100
reach the wind-down case that writes state336=2. The actual dispatcher
LGP`0x08180B22`, RUS`0x005379D0`, ENG`0x005375C0` selects one state body,
not an immediate redispatch loop. State2 calls LGP`0x08197B36`,
RUS`0x00546A90`, ENG`0x00546690`; all three write state336=0/substate338=1
before animation queries. Normal return joins the dispatcher's post-switch
continuation. The later state0 call enters LGP`0x08195B34`,
RUS`0x00544C90`, ENG`0x00544890`; scheduling of that invocation is not a
measured release-stop delay.

Logical idle is distinct from a finished idle pose. State2 skips animation
requests when any of the three stored control IDs100/577/532 matches mapped
selector0. Otherwise parameter3 and parameter1-minus-current-time govern
direct/virtual requests using the exact promoted-float32 threshold
0.15000000596046448. Raw x87 C3/C0 predicates include unordered operands;
they are not rewritten as universally ordered equality/less-than. Idle's
post-stop substate1 skips its zero-substate initializer and enters a guarded
default path; state0 is not absorbing and its permitted branches can schedule
movement/actions. Final base-animation maintenance is conditional and does
not establish successful control installation or rendered pose completion.
Twenty-four actual-byte transition/gate controls pass with a refused reset
mutation. Whole idle/movement warnings, unrelated AI and native animation
runtime/pose equality remain unqualified.

**Control installation/query qualification2026-10-12:** actual game-owned
Linux/ENG/RUS callers distinguish native result0 from game success1. Immediate
creation can remove an old control before failing; pending creation can restore
an old pending control and write deadline557/selector577 before failing. Failure
does not roll those mutations back. Immediate success alone writes current
ID100/presence bit20:0x8000; ordinary pending success configures a separate
tuple565/569/573 and does not replace active tuple72/76/80 unless its promotion
branch runs. Creature virtual success can also bypass the requested installation
under its guarded special states. A boolean/flag return is not pose completion.

Native1 export observation creates a real control from body661/idle3039,
verifies timeline endpoints, rate1.25 and doubled lifetime at cycle count2,
and observes numeric error/output preservation. Invalid sequence/animation
creation returns6/10 without replacing a sentinel triple; invalid control/
parameter queries return6/7 without replacing the scalar sentinel. The named
upper-arm bone10 transform differs from bind after installation, but advancing
time alone leaves the next sampled transform unchanged. Parameter getters do
not certify dynamic fade; actual sequence evaluation and finished-pose/frame
equality remain open. Thirty-four exact game-byte installation controls pass.

**Bounded evaluation correction2026-10-12:** the first clock-only probe omitted
the sampled game's zero-time presentation refresh. Linux `8103778` and independent
Gold `40A7D0/40A690` invoke that wrapper before rendering. Native clock query is
not proof that the latest bone output reflects it: a zero-time exported advance
changes output at the same clock, whereas render lock/state enumeration alone
does not. All72 bones are covered; default/full-weight repeats are stable.
Single incoming envelope output converges to full at sampled0.25 seconds, but
can change on repeated same-clock evaluation during the fade. This closes the
bounded clock/output observation, not actual active/pending two-control chronology,
finished actor idle, GPU/full-frame equality or the retained72 broader blockers.

**Paired API handoff qualification2026-10-12:** distinct walk3050/idle3039
controls exercise the source outgoing/incoming envelope order and removal/
parameter4 promotion calls. At the exact observed transition deadline all72
outputs equal an independent incoming reference; normal promotion preserves
that match. Early promotion does not immediately produce full incoming output.
Creation failure10 preserves the triple and outgoing-reference output; removed
control query6 preserves the scalar sentinel. Paired midpoint repetition has
small measured float differences, not bitwise stability; isolated or early-
retired incoming fade can have substantial feedback. Thirty actual-byte guard
controls pass with a refused mutation; unordered branches remain build-specific.
This is an exported-API/source witness, not a canonical retail actor run. Actual
clip/rate/promotion-tick binding, finished idle and GPU/full-frame/audio remain open.

**Real actor transition witness2026-10-12:** native14 preserves native13's24
inputs and22 requested frame/state captures. Frame-by-frame getter observation
binds actor1/type1, actual clips, parameters and deadline/handle transfer without
setter or forced evaluation. The acknowledged dialogue return changes quest1/9
flags5→3/1→5 and transitions talk177/`SERA_TALK_A.GRN`3049 to idle2/
`SERA_IDLE_BH.GRN`3039. Both fade controls report rate1.25 and duration
0.15000000596046448. Pending frame3602 is below deadline56.70300009846687;
frame3603 is above it and carries the exact pending tuple as active.

Post-release frames5087→5088 transfer a fresh idle2 control while the enum/file
stays unchanged. Logical state0 precedes both transfers. Starts match the prior
presented-frame clock and start+duration matches the actor deadline; this is a
frame bracket, not an instrumented internal call timestamp or full pose equality.
Of276 observed window frames,171 have complete API/clip identity and unchanged
clock/actor bytes; the first105 motion0/no-active-control samples remain
unqualified. Gate exit0 in0.13s with negative tuple/clock controls refused.
Initial C1 locomotion, observer future-state noninterference, engine/GPU/audio
equality and all72 broader source blockers remain open.

**Inactive startup discriminator2026-10-12:** raw-only native15 preserves the
same24 inputs/22 captures and makes no added SDK/game call. It reproduces7/2,
motion0 and zero controls from39701ms through captured50500ms; getters are not
necessary for this pattern. State7 is dispatched separately from ordinary idle;
its1/2 substates make no animation request and normally completed no-event2
advances6. Six actual-byte Linux/Gold completion cases pass with refused mutations.
The thinking accumulator freezes below its interval while update stamps advance.
~~Actual handler entry/return, later state writer or dispatch eligibility remains
unobserved.~~ Subsequent native17 hardware evidence binds the event0x10c writer
and268 paired hero state7 calls/returns, including normal2→6 after the missing-
call interval. Debugger timing is not ordinary trajectory equality. Exact Linux/
Gold nonzero clock-byte0 scheduler gates pass12 copied-byte mutation controls;
passive native18/19 take active startup paths and show frozen accumulator7/1
despite advancing time/stamps. Their gate observation does not establish native17's
stuck7/2 gate/timer state. No forced-idle fix; first C1 and all72 source blockers
remain open. Evidence:`plans/workflow/startup-dispatch-qualification/`.

**Retail timer cause2026-10-12:** passive native21 reproduces1,410 inactive7/2
frames. The registered, non-retired, priority-eligible timer is blocked by a future
deadline after the clock gate clears. Float32 pause-baseline loss adds31.968999863s
instead of the observed8.058s, creating23.910999894s excess. Both timer timestamps
shift by the exact returned float; count149 stays fixed until deadline catch-up,
then150/state7/6 at63703ms. Natural calendar launch phase, unchanged24 inputs/
22 captures; no system-time, animation or game-state override. Native20 is the
active control; both retain2,867 valid samples with3/2 undrained-input refusals.
Source/capture/causal evidence:`plans/workflow/timer-admission-qualification/`.
This closes that observed retail-clock cause, not every old unsampled interval,
an engine fix, full C1 or any of the72 broader blockers.

**Explicit corrected oracle2026-10-12:** private native22 corrects only pause
precision in process memory, preserving epoch/layout/cache/reset and guarding
one clock instance. Same24 inputs/22 captures at the formerly failing natural
clock phase: exit0 in97.302s,2,868 valid timer samples/one undrained refusal,
zero inactive7/2, eligible deadline lead below0.045s. Idle2 and walk41 occur
through normal retail state transitions; actual48050ms walk image inspected.
The verifier passes0.29s and refuses the old32s delta. Original files/defaults
and SDK/animation/engine code are untouched. This is corrected-oracle context,
not unmodified-retail parity or full C1/release; all72 source blockers remain.
Evidence:`plans/workflow/clock-correction-qualification/verification.json`.

**Continued corrected-context gates2026-10-13:** native23 retains24 canonical
actions/37 observation pairs and verifies physical novice approach/WALK/TALK,
actual full-name/type679/backref identity, selected arg0 exit01/quest1→9 causality
and held support1→0. Path/rate/axis fields persist while stationary; world position,
logical idle and independent later samples prove the stopped tail, not zero caches.
Idle precedes canonical release, so no release-caused braking latency is claimed.
The separate moving-release26 continues to its retained target before stable
arrival. Maintained tools now expose explicit corrected-clock opt-in and matched
typed context; default mode remains unmodified even with an inherited opt-in.

Corrected frozen full27 reaches one real tot1/35XP and saves alive at104HP.
Fresh28 loads that progress and continues physical travel without repeated reward,
but no genuine new generated/acquired/equipped item exists in this observation:
C4 and full approved C0–C5 are refused, like the historical unsuccessful07—not
relabelled by starting gear, another NPC's new weapon, or splicing old successful08.
Starting armour reconstructs17→1553, while persisted definition/slot comparisons
remain. Route-source scope still retains all72 rows; additional static destroy
dependency byte/FDE identity is bound but its execution/full warning is not waived.
Evidence:`plans/workflow/c1-qualification`, `maintainer-clock-cutover`,
`c1-moving-release`, `route-source-scope`, `corrected-full-route`.

**Unchanged-engine observation2026-10-13:** ordinary21-input/four-shot frame
lane passes bounded opening in177.91s; four hero position/support joins equal
maintained corrected24, not full-frame or chronological parity. Engine dialogue
is IDLE2 where actual native24 is TALK177. Separate real-time21-input trace
confirms primary FIFO handoff/talking but no secondary7 or177 control request;
no gameplay fix is applied. Its final68000 checkpoint refuses an unsettled
scene; passive producer fields identify sector4249 and dirty revision39 versus
ready displayed35. The diagnostic image is not accepted or a grey reproduction.
Initial fullscreen reveal fade231/255 is observed below the panel-local tooltip,
with boot layer hidden. Native C0/engine start origins, fonts, portrait/HUD and
all72 source/C4 boundaries remain distinct. Evidence:
`plans/workflow/engine-c1-diagnostic/`; retained observer command in workflowREADME.






Steering helpers LGP`0x08249872`, ENG`0x004FB7E0`, RUS`0x004FBBF0` agree on
the selected pointer/camera arithmetic: centre-relative deltas`dx,dy` produce
world deltas`dx+dy`, `dy-trunc(dx/2)`, including negative odd`dx`. View-pan
offsets are inputs, not support ordinal/physical height. LGP uses actor/command
stack arguments; Gold uses ECX actor plus one callee-cleaned command pointer.
Return values are not unconditional movement success; callers inspect endpoints.
The full ENG execution branch remains unqualified; input and steering do not
certify every state. Fifty exact-byte branch/arithmetic/setter/task controls pass,
including a mode mutation and false-immediate-IDLE refusal. This bounded assembly
contract does not clear LGP's whole-function SP warning or prove gameplay pixels,
collision behavior, input scheduling or audio.

The stair wrappers LGP`0x080C6172`, ENG`0x00617030` and RUS`0x006173B0`
modify a movement/action **command**, not actor position. After actual surface
selection they query exact key `(layer<<26)|(cell_y<<13)|cell_x`; a hit
decodes its authored destination/layer and native cell centre, while a miss
retains the selected coordinate. Footprint rectangles, nearest-floor searches
and synchronous actor teleportation are not this contract. No exact stair-map
hit is established by the sparse C1 captures merely showing layer1→0.

The retained native stationary hold150,640 spans77609–91004ms without
intermediate motion events. Before/after frame states show supported chapel
cell3237,2516 then outdoor3234,2559. They do not measure native speed, bank
identity, exact release-stop delay or animation phase. Movement mode and raw
motion selectors must not be silently renamed WALK/RUN from those samples.

The first bank objective is **six authored CreateNPC records carrying exact callback `tot1`**, not quest74/monster107. In the selected StartCode these records begin at offsets551098,551138,551178,551218,551258,551298, using body313/308 and main-hand definition1712. Their creation tag5 is inserted into the script's callback vector as actor reference plus function name.

The observed callback table at script+856 has 68-byte rows; selected entries refer to actors695,697,699,701,703,705. Their current positions are dynamic. In sampled sessions they have level1/2 and HP50/58 (one sample42); these are actual state, not a universal foe constant. Native movement/aggro can change positions before the player reaches the bank.

The native bank approach produced a real hostile encounter: hero live HP
changed119→63 while the actual frame showed the registered robber attacking.
Another ordinary held-attack/potion run reached XP35, `09gruppe=1`, one removed
death callback and live HP92/119 before pausing. Other preserved fights reached
XP70/group2 and XP105/group3, but later died. These are native outcomes, not a
fixed per-robber award or a passed complete objective.

## C4 source contracts and observational boundary

### Live HP is not its eased display/cache

LGP's embedded combat block begins at actor+936. Actor+0x4c8/+0x4cc/+0x4d0
are cached/max/live HP. `sub_81F118A` advances cached toward live; the full
`sub_81FAC30` damage pipeline subtracts/clamps live HP. Native alive predicate
`sub_819AA32` rejects state252=9, state336=6 or zero live HP. Gold ENG/RUS
damage/alive implementations independently agree, at their own offsets.
Positive cached HP is not survival: preserved `[11,119,0]` and `[12,119,0]`
samples are dead, not alive at11/12. An early interpretation of the former
save as “alive11/119” is withdrawn.

### Callback, reward and generation are separate

Native death finalization removes the matching68-byte callback row before
calling its named procedure with that actor. `tot1` increments symbolic
`09gruppe`; it is not the XP calculation. Victim/beneficiary level, native
creature-row coefficients, difficulty/modifiers and eligibility produce the
reward event; its consumer adds to hero+0x3b4 and performs native level-up work.
Currency is a different pool at hero+0x3ee, not either inventory selection field.

Generic generation `sub_81B0BC0` applies an outer random budget test, conditional
category/quality/creature gates and a filtered definition picker that can return
no eligible item. A real kill/callback/XP change therefore need not yield useful
equipment. No forced drop, fixed item or guaranteed first-kill-per-type bonus is
admitted. The two generation caches compare **source actor reference+12**, not
type+16; ENG/RUS independently agree. Older first-type interpretations are
withdrawn. `cEngine::dropItem` places an existing instance and is not the entire
generic-generation path.

### Same-instance ownership and equipment

Definition, instance reference/address, inventory slot and worn slot are
different spaces. Native pickup may consume currency/quest items, carry the
same ref or auto-equip directly into an empty compatible slot. Class remapping
can change its definition ID during acquisition; do not require type IDs to
remain unchanged or assume newly allocated refs append monotonically.

Ordinary carried insertion preserves the ref and sets item+480 to the hero's
reference. Actual equipment is actor+420's19-reference array: hands are
slots12/13; slot18 is a linked creature/mount, not ordinary armour. Equip stores
the ref, sets item+44=hero_ref with tag0x400 and removes its world position.
Without tag0x400, nonzero+44 may be a world/static support relation.

Inventory entry+3216 is **five slots × two banks ×20-byte combat-action
descriptors**, not armour. Kind3/payload1071 was observed in the fresh baseline.
Entry+3416/+3418 are selected weapon-set/action-slot u16s; +4456 remains raw
merchant-context selection. All are separate from worn refs, XP and currency.

The observer's complete bounded item census retains source-proved cItemBase
instances, including pre-existing, destroyed and off-world entries; it does
not filter discovery to nearby/new refs. It records definition/family, raw
flags/position, tagged relationship/owner, carried/worn joins, inline130-byte
instance stats and bounded modifier rows without mutating native getters.
Overflow, unsupported/short reads or ref/root instability invalidate qualification.
Ground-candidate flags are not proof of world registration, pickup acceptance
or generation by a particular victim. Retained `tot1` identities survive
callback removal; original-set completeness is unknown until an actual baseline
establishes it.

The fresh baseline captured418 items across1553 manager slots, with six live
registered robbers and only two pre-existing ground candidates elsewhere.
That baseline can exclude pre-existing loot from a later temporal join.
Retained fight04's pickup-entry log names ref984/type7809, but the old sampler
did not capture its ground or ownership result. That entry alone is not C4.

### Observed generated-weapon lifecycle

`bank-census-03` completed14 guarded frame/state pairs. The full pre-fight
census excludes instance1526/type1729 from pre-existing item state. At120250,
121250 and122100 it is a qualified family5 world candidate at cell3253,2490,
with no actor ownership tag or inventory owner; the selected native death
and `tot1`/XP35/group1 transition occur in the same bounded encounter.
Ordinary `A` subsequently puts that same ref/address/type in carried slot100
with item+480=hero1, observed at126800. Generation cause relies on the native
source/death trace and complete temporal census, not a fabricated item or
a claim that proximity alone identifies a generator.

The ordinary save freezes liveHP65/119. The later150000 capture has live12
after combat resumed; it does **not** describe the state written while the
save menu paused simulation. A first follow-up equipped1526 only after
death; that run is a diagnostic, not a live C4/C5 pass.

In `loot-equip-05`, native Space/scancode65 consumes the remaining carried
potion and ordinary right-click equips the acquired weapon while the hero is
alive. A100ms-separated maximum-corner→origin→target cursor pin delivers the
real UI action; no memory write or forced equip is used. At21050, ref1526/
type1729 leaves carried slots, enters worn slot13, and has relationship44=1/
ownership tag0x400 with no inventory owner. The presented inventory shows
weapon33–37, attack27 and defence28. Subsequent native Save retains that
equipped ref while liveHP108/119, XP35/group1 and quest9 remain unchanged.

These recordings establish the same-item lifecycle and live equip/save
component. The intervening save/load is explicit; they are not edited into
a falsely continuous C0–C5 reel.


## C5 component witness, not the completed approved route

An ordinary right-click on starting carried instance22 swapped held sword18
for torch22; the frame showed its flame and the inventory reference joins
changed accordingly. Ordinary Save wrote the private `game01.pak`.
Fresh-process load of that owned save matched the compared HP119/cache/max/live,
XP50, position, carried/held references, quest metadata/journal, dialogue bindings
and five remaining death callbacks. Subsequent ordinary held walking changed
layer1→0 while XP50 and `09gruppe=1` remained unchanged.

This is real inventory/persistence/continuation proof for those compared fields,
not the generated-item C4–C5 chain. The source profile originated in a saved
dead-hero run; native loading recovered HP and returned her to the chapel.
The torch was starting inventory. Neither may silently replace the approved
continuous live fight→generated acquisition/equip→save→restart journey.

### Live acquired-weapon restart and continuation

`loot-restart-06` loads the `loot-equip-05` save in a fresh native process.
At19100 the hero is alive at108/119, XP35, cell3253,2490/support state0,
with the same acquired ref1526/type1729 equipped in slot13. Its inline
instance stat block and modifier rows match byte-for-byte; native process
addresses are not treated as durable identity. Quest/journal, dialogue
binding and five remaining death callbacks preserve the selected progress.

After ordinary Continue and held walking, cell3248,2521/support state0 is
observed at30800, liveHP100/119 with XP35 and `09gruppe=1` unchanged.
The intervening108→97 HP decline occurs after loading as the native foes
resume attacking; it is not an unexplained restore mismatch or ignored death.
The same equipped item/generated state survives that actual continuation.

The staged lifecycle is observed end-to-end but is not spliced into a reel.
The October6 continuous observations below retain their original historical
scope; they do not discharge the later source-admission or separate R0 gates.

## Historical frozen C0–C5 observations — 2026-10-06

The successful continuous reference is `continuous-native-08`, followed by
fresh processes `continuous-restart-09` and its duplicate-reload control.
The authored ordinary-input timeline is emitted by the tools repository's
existing `drive/menu.sh m001-new`; `m001-load` emits fresh load/Continue/walk.
`--shots` and `--duration` declare the required observation set. Neither route
forces loot, seeds randomness, writes actor state or guarantees checkpoint acceptance.
Historical `new` still skips the tutorial and is not this route.

| Role | Native witness in the continuous reference |
|---|---|
| C0 opening | `hero01.ptx`, cell3236,2511, support state1/static support758530, HP119/119, XP0; native tutorial acknowledgements, novice694/type679 bound to `auftrag10`/procedure11547. |
| C1 approach/exit | Ordinary NPC approach reaches3237,2516/state1; subsequent held exit reaches3234,2559/state0/support0, then the bank's50,38 sector. Screen requests and resulting cells remain separate spaces. |
| C2 acknowledgement | Actual `exit01`, not Skip Tutorial: quest1 flags3/journal100, quest9 flags5/journal2; novice rebinds `auftrag09`/procedure11536. |
| C3 encounter | Native registered foes701/703 die; `tot1` removals, XP75 and `09gruppe=2`. Original six are sampled before the fight; victim/state/stat identity is retained after callback removal. |
| C4 generated pickup/equip | New family6 armour1535/type6673 is grounded at3250,2480, absent from the pre-fight item census. OrdinaryA performs native direct auto-equip to worn slot1, tagged relationship=hero1, inventory owner0 and world position cleared. Resulting inventory/appearance shows defence31/resistance30; liveHP119 before ordinary Save. |
| C5 restart/continue | Fresh load restores cell3250,2480, HP119, XP75/group2, equipped1535/6673, generated stat/modifier bytes and four remaining callbacks. Ordinary Continue/walk reaches3248,2510, liveHP111, with the same item and no repeated reward. |

Those numeric refs/types/rewards describe this observed run, not fixed values to
inject or assumptions about every fresh game. In `continuous-native-07`, a real
kill reached XP50/group1 but produced no qualifying acquired/equipped item;
that capture-complete run fails C4. Natural variation must remain visible.
The successful route auto-equips armour, not the manually equipped weapon in
the staged control above. No missing loot or different owner may be substituted
to make a replay pass.

The continuous run supplies14 presented full1024×768 frame/state pairs; fresh
continuation supplies four more. Exact inputs, actual dispatch/drain/frame times,
item bytes, profiles and saves remain private. This is a historical native
observation set, not current R0 admission, a public reel or engine equality.

## Observation-safe ownership

The observer reads fixed roots only after the launcher pins the exact executable; it does not call native accessors, several of which allocate or repair object references. Object-manager vector bounds, reference/type/embedded-ref identity and table roots are checked and revalidated around a sample. Actor+581 ↔ definition+76 is required for the selected dialogue witness.

State is sampled immediately before the screenshot on the same SwapBuffers presentation hook and includes requested time, actual time and frame. Input delivery has its own log; a matching requested millisecond does not alone prove a selected command was consumed.

`HOME` alone is **not** LGP profile isolation. Native userdata construction queries `getpwuid(geteuid())` first and only uses HOME on failure. The owned oracle redirects only that process's passwd directory under explicit `SACRED_ORACLE_HOME`, leaving game mechanics unchanged. Captures, logs and each run's profile are private. Inherited alternate-binary/runner selectors are removed; every requested native shot must have a valid/stable sidecar. Observer-required mode refuses a missing callback rather than quietly delivering image-only “evidence”.

Never use `SACRED_WATCH`'s first-anonymous-region offset as authoritative player position: it does not establish owning hero/reference/type and previously tracked a destination. Do not call getData/Instance() from a passive observer or reuse memory addresses across process restarts.

## Engine integration and remaining divergence — 2026-10-09

The engine imports the selected template's realized item instances, then
performs source-derived default wear for a genuinely empty native slot.
The default selector and130-byte descriptor initialization were checked in
LGP/Gold ENG/RUS. Actual initial Seraphim inputs give movement percentage132
(including the starting sword's realized bonus), run rate296 and game speed1.25;
these are derived inputs for this route, not universal actor constants.

Native movement retains integer world position, Q16 distance and Q10 direction.
Actor-owned support admission does not grant the hero's current grid to an NPC.
The novice's named creation point3239,2525 is distinct from Goto3237,2514;
reached class9 doorway membership selects the actual child support and its
ordinal. The actual installed quest1/doorway/save-continuation regression
passes without teleporting the actor to its destination.

Motion selection uses the authored model table, equipment mode and availability.
Context advancement evaluates controls at the preceding clock and composes
before later command mutations; sampled clip identity/phase/generation therefore
remain separate from logical active/queued clocks. The rendered engine consumes
those retained samples, including independent secondary sampling and weights.
Save/replay preserves float64 bits because decimal JSON shifted a value across
an authored loop boundary. A swap-only passive control read still does not
associate the actual body draw with that sequence/control; the frozen native
draw association remains unqualified.

The current ordinary lane has five complete full-frame/state pairs, native
headwear attached without inferred body-material hiding, the novice at its
actual destination/support, physical chapel exit and release quiescence.
The independent dense pan/reversal and per-tile/batched compositor controls
pass. These show source/component/ordinary-surface repair, not native equality.

**Historical2026-10-09 failure, superseded below:** unchanged frozen C0-relative inputs produced four engine captures but failed the
native prelude: no tutorial/dialogue acknowledgement,09 remains1 instead of3,
and novice `auftrag10`/955 does not become `auftrag09`/954. The earlier fresh
rendered CLI load retained119HP/position and stopped held steering with the
real button up, but grew13 actors to19. Correction: the six births belong to
`Sector50039Enter`, not Init; the old engine log conflated both phases.
Composite7 now owns current sector and canonical visited history. An actual
fresh load/walk retains13 actors, all12 NPC views, next ID14 and119HP.
Same-sector restore is not a boundary crossing; genuine leave/re-entry still
executes the installed Enter consequences. Invalid lifecycle and unsupported
hooks refuse before state mutation. Neither this engine-owned CLI witness nor
the easier ordinary lane qualifies native C1/C2, player-facing save/load or
the approved full reward/equipment C5 chain.

Evidence remains private in `donotpublish/tmp/m001-opening-travel/`. No raw
retail writing, item bytes, captures, decompiler output or native save is shipped.

## Bounded engine acknowledgement and restart correction — 2026-10-10

The frozen21-step C0-relative input manifest and its four shot times are
unchanged. Actual Forward+/Vulkan now executes the installed tutorial/help
acknowledgements and ordinary novice conversation. The actual actor7 remains
the same owner,09 becomes3, quest1 ends/quest9 runs and `auftrag10` becomes
`auftrag09`; the hero continues into the exterior and releases steering.
Four actual images/state pairs were inspected, including the corrected novice
portrait. This closes the previously observed acknowledgement/state mismatch,
not the complete native C1/C2 pixel/animation/audio chronology.

Composite9 saves the consumed source resource/callback identities and source
pause/talk/FIFO/request lifetime. A fresh CLI process loads the real paused help,
exposes the existing caption and resumes without replaying opening/reward code;
a second process loads the acknowledged route's actual saved continuation.
Both walk and physically stop with13 actors, next ID14,12 NPC views and119HP.
Seven cold-process frame/state pairs were inspected. Stop is proved by inactive
native steering/no target, phase0/IDLE and unchanged world position, not the
cached last-command-type bit. Corrupt binding containers and substituted/missing
Goto origin refuse before mutation.

Independent current gates:102 component checks,27 protocol tests,38 exact reader
facts, layer44/0 and a real forbidden-world declaration failing45/1. Clean600-update
record/replay agrees at1804 rows/871903 bytes. Twenty-two intentional negative-input
diagnostics are retained; an exit0 run with unexpected script errors is refused.
The reference remains bounded. Native path-search initial replan/tie chronology,
draw/control association, font/glow/HUD/full-frame/audio equality, player-facing
save/load, canonical fight/loot/equipment and full C2–C5 remain unqualified.

## Unchanged opening/travel source corrections — 2026-10-11

Native authored creation truncates the centred cell product, while a live
float32 cell adapter must recover its already-owned integer position without
losing a unit. Native avoidance history retains departed cells: after A→B→C,
the two remembered cells are B and A, not C and B. Independent LGP/Gold source
and failing-before/passing-after consumers establish both differences.
The unchanged engine run now matches opening173688,134781 and
held-exit173581,137357; no speed or input adjustment was used.

KiTalk retains raw target/layer/radius, dispatches primary before its actor's
secondary movement, distinguishes movement failure from supersession, and
waits for the actual secondary dialogue owner. A clear near-cell ray precedes
obstacle routing in LGP8248B36/Gold4FABE0; it is not evidence that Godot A* tie
ordering reproduces the native obstacle solver. Actual clear/blocked-corner,
bridge and exact elapsed-replay consumers pass. Composite13/fragment4/replay3
refuse superseded state meanings;32 independent protocol checks pass.

The original21 inputs and four capture times remain unchanged. Current15
matches the opening/exit and all novice checkpoint positions. Its conversation
delta(-1,-2) against frozen native08 matches repeated native13 exactly; it is
not fitted away and does not replace the frozen reference. All four strict
full-frame comparisons remain failed.

The passive22-frame native prefix uses exactly menu3+frozen21. It records
novice level1/percentage130 and a prepared rate276 while physical mode is1,
distinct from the initial rate97/mode1. Thus actor885 is an independent cache,
not a continuously recomputed function of actor504. The real source-task
consumer and unchanged graphical route now place the novice on time.
An exact continuation consumer also exposed one-ULP decimal JSON drift at1/60;
Sim clocks now use the existing float64 bit codec. Current composite15/
fragment6/replay4 refuse older representations;34 protocol checks pass.
Canonical encounter, natural generated acquisition/equipment and normal
player-facing save/restart/load remain unqualified. Evidence stays private.

## Recovery mesh glow consumer — 2026-10-12

The source helper redraws the actor's existing composed Granny sequence;
render-field mask41 selects positions, UVs and indices, not a new sequence ID
or a billboard. Attached/worn pieces join the same actor sequence pair.
LGP8106E7A, Gold ENG40CA20 and RUS40CB60 independently agree on the mesh UV
stream and diagonal offset float32(uint32(native milliseconds) × float32(0.00005)).
Texture filtering is linear; native default wrapping remains in force.
Source state is ONE/ONE, no lighting/alpha test/depth write, depth comparison
LEQUAL and source-compatible back-face culling. No tint, rim expansion, fade
envelope or particle substitute belongs to this pass.

Linux81610EE proves action4 draws after the ordinary model and action5 draws
iff trunc(action104 × 5) has its low bit set. Existing event265/8160B68 owns
the duration and blinking tail; render work must not restart that lifetime.
Gold countdown agrees, but exported ENG44A9D0/RUS44AD80 dispatch bodies are
missing despite their corpus headers, so complete Windows dispatch agreement
is not asserted from those exports.

The engine now consumes these requests in its actual model capture through
an actor-local material overlay, retaining the exact mesh/Skin/affine palette.
Real passive recovery fails before (no consumer) and passes afterward with
correctly paired post-draw action4/action5-off/action5-on/action0 frames.
Normal mid-glow Load preserves the complete paused source packet before
Continue; retirement removes the overlay without changing source owners.
The former Forward+ linear-addition gap is reproduced by an overlapping-channel
control: blue0.251 plus128/255 yielded0.553 rather than the encoded0.753.
Paired crop-camera GPU conversions now bracket transparent draws; native body/
glow shaders use mesh-instance encoded output. Premultiplied alpha0 glow adds
RGB without replacing body coverage. Overlap/saturation/partial-alpha/cutout
controls and actual cold recovery pass without changing the source packet.
This qualifies the current single-sample Forward+/Vulkan color path, not
arbitrary MSAA, native raster/equal-depth/UNORM-per-write rounding or full-frame/
audio equality. Further feature work is paused for workflow and oracle audits.

## Declared corrected C4 continuation — 2026-10-13

Private`native-genuine-c4-29` continues native27's actual saved encounter once.
All39 ordinary inputs and14 guarded frame/state pairs completed in48.34s.
Robber695's bound identity reaches0HP and leaves the remaining callback set;
XP rises35→85 and09gruppe1→2. New ground weapon1141/type1733/family5 is absent
from the complete precombat item census and appears unowned at the dead
foe's cell3250,2496. Its ref/address is followed within this process, not
assumed monotonic or equated across restarts.

The hero has2 liveHP at26055ms and is first observed dead at28061ms, before
the30400ms collect input. That item stays ground-owned through43259ms;
no carried/equipped join exists. This verifies a natural ground-drop
component only. It does not qualify live pickup/equip/save, a fresh C4
continuation or the frozen continuous C0–C5. The source native27 save is
hash-unchanged, four invalid ground-item controls are refused, and no
success retry, forced RNG/item/HP or old-run splice replaces this failure.
Proof:`plans/workflow/genuine-c4-witness/verification.json`.

## Survival-only protocol and live restart — 2026-10-13

Native`native-survival-c4-30` preserves30 opening/travel inputs but changes
the later defensive/combat protocol. All18 captures are qualified and alive;
the paused saved state has119HP and the final state106HP. There is no kill,
XP gain or new item: all six callbacks remain. A target borrowed from the
earlier screen is empty grass on this run; subsequent motion41/ground requests
do not establish combat. Same inputs do not prove identical physical endpoints;
the cause of that variation remains unqualified.

Fresh`native-survival-restart-31` loads this actual live save with exact
profile identity. Initial119HP, position, quests, journal, equipment definitions
and six callbacks match; Continue travels and ends alive at95HP without
repeated reward. Six corrupted restore controls are refused. This is a normal
live save/restart component, not C3/C4 or the frozen continuous route.
No further blind-coordinate encounter is attempted. Proof:
`plans/workflow/survival-safe-c4/verification.json`.

## Equipment category correction and bounded effects applicability — 2026-10-16

Native worn-slot predicates include arm family22 and exclude family7; the
old5/6/7/8-only controller candidate test was incomplete. LGP815D5EC slot5
calls8138200; independent Gold ENG/RUS427D60 confirms the family22/type guard.
The complete coarse candidate union is5,6,8,13,17,18,19,20,21,22,23,24,25,33.
It selects a possible ordinary equipment action, not acceptance: exact
generation/current lifetime/owner/UI result and restart still must join.
Actual retained member1539/type3983 is arm equipment; the prior opposite
explanation is refuted. No new artificial item or getter is introduced.

New unconditional entry coverage for original81610EE binds its real stack
arguments/caller, actor and manager/ref slot before the effects switch.
Its only pre-switch selector writes load argument3 or override it with22/23.
The actual owned build53 intervals contain124367 gameplay and1878 fresh
calls, all action0; none can select4/5/7/8 mesh-overlay cases. This proves
nonrequirement only there, not global/campaign/GPU equivalence. An entered
4/5/7/8 must still prove its actual request/lifetime/attached render.

The complete new pair produced a consumable and zero, not genuine equipment.
No reroll, extra combat, old Save/item splice or broad C4/R0 promotion follows.
Private result/source bindings live under `build53-results/` and execution
`continuation53/`; these authored descriptions include no source dump/data.

## Open

- Complete the current source gates and a separate corrected R0 before qualifying the engine journey and aligned full-frame/animation/audio chronology. Historical native recordings and strict engine repeats do not establish current source admission or engine-to-retail equality.
- Preserve actual random generated state and refuse replay runs lacking a qualifying same-instance pickup/equip, live save, valid binding/profile or reward-preserving continuation. The no-item natural control must not become PASS.
- Physical height/support surface selection and scripted trigger details beyond captured cell/support identity remain separate movement/render qualification; a support ordinal is not height.
- Compare the port's ordinary dialogue, pickup, equip, save and travel against the same native state and timing. An engine playthrough alone does not establish that match.

---
Provenance: selected retail bytecode via existing `tools/formats/startcode.py` and Vectoren layout; source joins in LGP/Gold ENG/RUS; private source/runtime controls named above, especially `continuous-native-07/08` and `continuous-restart-09/10`. Exact evidence remains in `donotpublish/tmp/m001-oracle/native/`. No raw retail writing, captures, item bytes or decompiler output is included.
