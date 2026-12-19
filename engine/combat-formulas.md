# Combat formulas

**Status:** To-hit, both ratings and the damage resolution recovered and
confirmed live on retail; resistances and elemental channels still unexercised
**Purpose:** The combat arithmetic: to-hit end to end, the derived-stat kernel
that feeds damage and resistance, and the resolution step that consumes them.

The first to-hit formula is from two **2001 prerelease** binaries,
`armalion.exe` and `armalion_us.exe`. Their call site drops one of four
inputs. Linux retail uses a different ratio, observed in combat (row 1035).
Its derived-stat and damage samples do not establish nonzero resistance
or elemental behaviour, or validate the Quest 32 horse's level adjustment.

## To-hit

```
hit% = clamp( 200·AT/(AT+PA) · ALVL/(ALVL+DLVL), 5, 95 )
```

where `AT` = *Angriffswert*, attack rating; `PA` = *Verteidigungswert*,
defence rating; `ALVL` / `DLVL` = attacker and defender level. The names come
from the balance key table — see
[../formats/balance-bin.md](../formats/balance-bin.md).

As the programmer wrote it: `2·AT/(AT+PA)` scaled to percent, times the level
ratio, clamped to `[5, 95]`.

> ⚠️ **This is the function's body, and Armalion never calls it that way**
> (rows 1032–1033, 2026-08-20). The decompilation above is correct —
> `sub_428790`, reached through thunk `sub_40286F` — but the **call site drops
> `AT`**. At `0x4221ef` the caller pushes
> `(event+0x18, this+0x134, event+0x18, var_20)` = `(ALVL, DLVL, ALVL, PA)`.
> The third argument repeats `ALVL`; `AT` lives at `event+0x1C` and is passed
> to the trace `printf` but **never to the formula**. What the prerelease
> actually computes is therefore
>
> ```
> hit% = clamp( 200·ALVL/(ALVL+DLVL) · ALVL/(ALVL+PA), 5, 95 )
> ```
>
> Measured against a controlled sweep of the hero's level in the running game
> — levels 2, 3, 5, 8, 12, 20, both attack directions, 214 samples in 12
> distinct pairings — the call-site model is **exact on 12 of 12**. The formula
> as written above matches only the 4 that sit on a clamp boundary.
>
> **This is prerelease behaviour, not Sacred's.** The "confirmed in two
> binaries" above means `armalion.exe` and `armalion_us.exe`, both 2001. See
> *Retail's own shape* below — it is a different formula.

## Retail's own shape — one ratio, no level term

Located structurally in the Linux LGP `sacred` (row 1034), because retail
strips the combat trace strings and contains no `cmp …, 95` anywhere.

The anchors are the two rating getters — `sub_81FA5AA` reads attack at
`creature+0xE6`, `sub_81FA622` reads defence at `+0xEA` — and exactly four
functions call **both**:

| function | size | what it is |
|---|---|---|
| `sub_80DC90C` | 0x1bbf | character-sheet **text** builder (`std::allocator<wchar_t>` throughout) |
| `sub_816C244` | 0x14287 | the **attack construction**: reads AT/PA, applies buff/curse multipliers `flt_8B89CF0` / `flt_8B89CE8` / `flt_8B89CF4` gated on `+0x1F6` bit 8 and `+0xB1` bit 4, then assembles the four damage channels (`+0xD6/+0xDA/+0xDE/+0xE2` × `+0x66/+0x6A/+0x6E/+0x72`) |
| `sub_83A37CA` | 0x106 | computes a **pair of hit percentages** |
| `sub_854AF5E` | 0x32a9 | UI caller of the above |

`sub_83A37CA` computes both directions and clamps each at 100:

```c
*a3 = 100 * curve(AT_self,      other[+30]);   if (*a3 > 100) *a3 = 100;
*a4 = 100 * curve(other[+28],   PA_self);      if (*a4 > 100) *a4 = 100;
```

and the curve `sub_815D44C` is **parameterised**:

```
k   = -ln(1 - a5) / ln(a4 + 1)
out = 1 - 1 / ((a2/a3 + 1)^k)          (returned in *a6; the return value is a2*out)
```

`sub_83A37CA` passes `a4 = 1.0, a5 = 0.5`, which makes `k = 1` exactly, and
then

```
hit% = 100 · AT/(AT + PA)
```

**One ratio, clamped at 100, and no level term at all** — structurally unlike
the prerelease's `clamp(200·…·…, 5, 95)`, and consistent with retail having no
`cmp …, 95`.

### Confirmed live, in combat (row 1035)

Loaded from a save standing next to a hostile and watched under
`tools/live/tohit_bp.sh`. 55 breakpoint hits, **every one of them on the
curve**, and `a4 = 1.0, a5 = 0.5` on every single call — so `k = 1` always and
the curve is always the plain ratio.

The roll sits immediately after the combat call site at `0x81fc6fc`:

```asm
call  815d44c                  ; the curve; its fraction lands in [ebp-0x1f0]
fstp  st(0)                    ; discard the return value (a2 * out)
mov   ebx, 0
call  rand@plt
...                            ; edx = rand % (1000 - 0 + 1) + 0   -> 0..1000
fild  [esp]
fmul  ds:0x86e6ba8             ; = 0.001 exactly, so roll is 0.000..1.000
fcomp [ebp-0x1f0]              ; roll against the chance
fnstsw ax
test  ah, 45h
jne   81fc99d
```

So retail resolves a swing as

```
chance = AT / (AT + PA)
roll   = (rand() % 1001) * 0.001          uniform 0.000 .. 1.000
```

A live sample from that site, 26 identical swings: `a2 = 19.5, a3 = 26.4`
→ **42.5%**.

**Which branch continues — corrected from the original x87 bytes.** `fcomp`
sets C0 on less-than and C3 on equality. `test ah,45h` includes both, so
the native comparison passes for finite **`roll <= chance`**. The second
site's branch target is `0x81fc99d`. The historical breakpoints (row 1037)
cover below and above the threshold, not equality:

| roll | branch | reached `0x81fc99d` |
|---|---|---|
| 0.142, 0.345, 0.322, 0.366, 0.320, 0.396, 0.261, 0.074, 0.024, 0.072, 0.055 | taken | **yes**, 11 of 11 |
| 0.939, 0.785, 0.516, 0.531, 0.554, 0.446, 0.676 | not taken | **no**, 7 of 7 |

with `chance = 0.424837` throughout, which is `19.5/(19.5+26.4)` to six
places. The multiplication uses the stored binary32 constant `0x3a83126f`,
not an exact decimal 0.001. The first and second comparisons are at
`0x81fc61b` and `0x81fc733`. Other guards can still affect the outcome; for
example the second comparison's failing path checks attacker type 189 and
defender type 188. Catalogue `strike_resolution` keeps the original draw,
curve output, branch prediction and damage return separate.

One thing on that fall-through is worth recording so it is not re-investigated:
between it and `0x81fc99d` sits a block at `0x81fc945`–`0x81fc99d` that scales
all four damages by `(x + 10·c) · 0.01` for the difficulty constant `c`. It
looks like it belongs to the miss path and does not — it was reached **zero**
times in this session, so it has another predecessor. Do not read the roll as
gating a damage bonus.

**Why the getters never fire.** `sub_81FA5AA` and `sub_81FA622` were not hit
once during combat. The combat path **inlines** the same `base × skill-product`
multiply — `fld [ebp-0x248]; fmul [ebp-0x48]` right before the push — instead
of calling them. The getters serve the character sheet; the fight computes its
own.

**And the resolution step has an address now.** The other live curve sites are
`0x81fd0d7`, `0x81fd127`, `0x81fd177`, `0x81fd1c7` — four blocks spaced 0x50
apart inside `sub_81FAC30`, which is the **four damage channels** running
through the same ratio curve. That step is now decoded and confirmed live; see
*Damage resolution* below.

```c
int __stdcall to_hit(uint16 AT, uint16 PA, uint16 ALVL, uint16 DLVL)
{
  int16 v5 = (int64)(((double)AT + (double)AT) / (double)(PA + AT)
                     * 100.0 * ((double)ALVL * 1.0 / (double)(DLVL + ALVL)));
  if (v5 < 5)  v5 = 5;
  if (v5 > 95) return 95;
  return v5;
}
```

## Damage resolution — the same curve, four times (row 1036)

`sub_81FAC30` resolves a landed swing into damage. It runs the **same curve**
as to-hit, `0x815D44C`, once per channel, and the curve's full contract is:

```c
float curve(void *self, float a2, float a3, float a4, float a5, float *a6)
{
    a5 = clamp(a5, 0.0f, 0.99f);          // a5 >= 1.0 becomes 0.99
    a4 = max(a4, -1.0f);
    float k = -logf(1.0f - a5) / logf(a4 + 1.0f);
    float r = fabsf(a3) > 0.001f ? a2 / a3 : 10000.0f;
    float f = 1.0f - 1.0f / powf(r + 1.0f, k);
    if (a6) *a6 = f;                      // the fraction, as an out-param
    return a2 * f;                        // the fraction applied to a2
}
```

**One function, two consumers, and that is why to-hit discarded the return.**
To-hit passes `&[ebp-0x1f0]` as `a6` and rolls against the **fraction** `f`;
damage passes `a6 = NULL` and keeps the **return** `a2 * f`. The `fstp st(0)`
at `0x81fc701` is not a thrown-away result — the result it wanted came back
through the pointer.

All five call sites pass `a4 = 1.0` (three push the literal `0x3f800000`; the
first synthesises it from the `fld1` left on the FPU stack, which reads like a
leak and is not one). So `ln(a4+1) = ln 2` throughout, and

```
k = -log2(1 - a5)
```

Per channel `i` of four:

```
dmg[i] = a2[i] * (1 - 1 / (a2[i]/a3[i] + 1)^k) * (100 - resist[i]) / 100
```

`a2[i]` is raw damage, `a3[i]` is the target's armour in that channel. The
`0.01` is the literal at `0x86e6b9c`; `100` is `0x86e6b98`.

### The level term — it lives here, not in to-hit

`a5 = 0.5 * [ebp-0x2c8]`, and `[ebp-0x2c8]` defaults to `1.0` (stored as an
immediate at `0x81fcef2`). It is raised only at `0x81fcf0f`, when the attacker
`cCreature` passes a type gate (`[atk+0x0c] > 0x10`) **and** outranks the
target:

```
Δ         = max(0, attackerLevel - targetLevel)     // u16, one-sided
[ebp-2c8] = 1 + 0.01 * Δ
a5        = 0.5 * (1 + 0.01 * Δ)
k         = 1 - log2(1 - Δ/100)
```

Δ = 0 gives `k = 1`, which collapses the curve to `a2²/(a2+a3)`. Δ = 50 gives
`k = 2`. The `a5 >= 1.0 → 0.99` clamp inside the curve means the bonus
**saturates at Δ = 98** (`k = 6.64`) instead of going undefined — so the
obvious `ln(0)` bug is guarded, deliberately.

So **level asymmetry is a damage effect, not an accuracy effect.** To-hit has
no level term (see above) and this is where the level difference actually went.

### Difficulty and resistance

`ds:0x8906cd0` holds the difficulty, `0..4`, and does two things.

It is scaled into `esi` and used to index the target's **resistance table**:
the resist byte for channel `i` is read at `[info + esi + 0x42 + 5*i]`, so the
table is **4 channels × 5 difficulties of `uint8` percent**, occupying
`+0x42 .. +0x55` of the creature-info record. The record stride is **0x56**,
measured live off the record array, so the table is exactly the record's last
20 bytes — the arithmetic closes.

Separately, when `[atk+0x4eb] & 8`, channel 0's armour is scaled by
`max(0, 1 - 0.4*c)` with `c` selected by difficulty — `1.0, 1.34, 1.67, 2.0,
2.34` at `0x86e6b50/b70/b74/b54/b78`, giving multipliers `0.6, 0.464, 0.332,
0.2, 0.064`. Armour matters less as difficulty rises.

Two smaller adjustments precede the channels: a modifier search for id `0x38`
in the attacker's list at `[atk+0x4ba]` scales channel 0's armour by
`100/[mod+0x14]`, and a target of type `0x47` bypasses the whole step, its
four raw damages copied straight out at `0x81fcf67`.

### `a1` is not the creature — it is the creature's combat block

`a1` and the attacker use different level offsets (`a1+0x56` against
`atk+0x3fe`), which looks like two structs until the live pointers land:
`0xafd9a68 - 0xafd96c0 = 0x3a8`, the same `add edx,0x3a8` the code performs,
and `0x3a8 + 0x56 = 0x3fe`. **`a1 = &creature[0x3A8]`**, and the two level
reads are one field. The attacker is recovered by
`__dynamic_cast(..., "7cObject", "9cCreature")` at `0x81fae61` and is NULL for
a non-creature source.

### Confirmed live

Breakpoints at `0x81FD08D` (all inputs) and `0x81FD1F5` (all four results),
against the staged combat save — `tools/live/bp-damage.gdb`.

**64 of 64 channels exact**, over 16 swings and four distinct attacker/target
pairings in both directions. The level term fired on its own: a level-2
attacker against a level-1 target printed `lvlterm = 1.010000` and `k =
1.0145`, and the same pair reversed printed `1.0` — the one-sided gate,
live. Forcing `[ebp-0x2c8]` to `1.5` (`k = 2`) predicted 20.9921 and 23.0310
against observed 20.992071 and 23.030998.

> ⚠️ **Not exercised: resistances, elemental channels, difficulty.** Every
> sample was a level-1 hero with a plain weapon at difficulty 0, so only
> channel 0 ever carried damage, every resist byte read 0, and the
> `|a3| <= 0.001 → r = 10000` guard never ran. The channel formula is
> confirmed; the resist-table layout is **structural** — from the indexing and
> the 0x56 stride — and still wants a resistant target to close.

## Hit points — where they live (row 1038)

Not a table lookup: found by dumping the defender's struct at the damage
breakpoint across a whole fight and asking which field falls. Twelve blows on
one creature give one answer.

```
+0x4C8  119 111 101 93 80 69 62 50 40 27 17  6     current
+0x4CC  119 119 119 119 ...                        MAXIMUM, constant
+0x4D0  119 111 101 93 80 69 62 50 40 27 17  7     also current-like
```

All three start equal to the maximum. `+0x4CC` never moves in that sample.
`+0x4C8` and `+0x4D0` track each other for eleven blows and then diverge,
6 against7. ~~Which is authoritative is not settled.~~ **Closed
2026-10-06:** +0x4c8 is eased/cache; +0x4cc maximum; +0x4d0 live HP.
LGP `sub_81F118A` moves cache toward live, while `sub_81FAC30` subtracts/clamps
damage in live HP. `sub_819AA32` rejects zero live HP and native dying/dead
states. Gold ENG/RUS independently apply the same contract at their own
offsets. The table's original “current” label is historical, not authoritative.

They are one array, not three fields: every accessor indexes
`[creature + idx*4 + 0x4C8]`.

**The shared accessor is `0x819AE44`**, `add(this, delta, idx)`:

```c
if (idx > 2) return;                       // THREE pools
if (delta < 0 && -delta >= pool[idx]) pool[idx] = 0;   // floor
else pool[idx] += delta;
if (pool[idx] > this->[0x4CC]) pool[idx] = this->[0x4CC];   // ceiling
```

The ceiling is `+0x4CC` **unindexed**, so all three pools clamp to the same
maximum. The old add-accessor probe fired zero times during the sampled fight;
it correctly excluded that accessor, not the full damage pipeline.
~~The direct damage write is not located.~~ **Located 2026-10-06:**
LGP `sub_81FAC30` first clamps cache to pre-hit live HP when needed, subtracts
from +296 of the embedded block or zeros it, and caps against block+292.
ENG`0x0056B130` and RUS`0x0056B3E0` independently do the same at block+304/
maximum+300/cache+296. Linked-creature exceptions can preserve1; the formula
is part of this mutating pipeline, not a pure return-only damage kernel.

~~**Max HP is loaded, not derived.** The bulk copy at
`0x80EF361`–`0x80EF3B5` was attributed to a creature record.~~
**Withdrawn 2026-09-29:** its owner `sub_80EF028` loads
`WORLD/SECTORS.KEY`; its sibling `sub_80EF4EE` loads `SECTORS.KEYX`.
The caller names both files, and the body constructs sector objects and logs
`SECTORS.PAK`. Offsets `+0x4C8/+0x4CC` in that object are not evidence about
creature HP. Finding 1140's spawn-loader closure inherits the same false
attribution. The independently observed creature pools/accessors above remain
valid; max-HP generation and restoration must be established from creature
callers, not numerical offset coincidence. See
[the revision audit](engine-revision-2026-09-29.md).

**Replacement lead recovered 2026-09-29:** `CalcResults` (`0x820E04C`)
conditionally calls `0x81F4FFA`, which derives max HP and writes combat-block
`+292` = creature `+0x4CC`. The corresponding base arithmetic is also present
in Gold ENG `0x5658F0` and RUS `0x565BA0` (their block-relative output is
`+300`; do not transfer structure offsets mechanically). The base combines
two base fields, level-scaled integer terms, a live-attribute ratio and a power;
the function then applies skill, special/type, difficulty and related-object
modifiers and clamps current pools. This refutes “CalcResults never writes HP”
as well: that claim missed a callee and its different pointer base. Preserve
field-offset names until attribute order is joined; full numerical/modifier
parity is not established by locating the function.

**Creature tail structure (2026-09-29, live 48 samples, `hp-diff.log`):** the
non-hero path at `0x81F54C8`–`0x81F54F9` computes
`stored_max = stored_max × curve(L) × ProzHP[mapped]` — a RE-SCALE of an
already-stored max, not a recomposition. Observed curve ratios: 0.766667
(L=1), 0.783333 (L=2); pre-tail stored max varies per type (63, 66, 69, 101,
116), so the type-varying base originates in earlier passes. The difficulty
index remap produced `mapped=5` on the default run, making ProzHP[5]=1.0
inert there. **ProzHP recovered from balance.bin offset 1836:**
`[1.10, 1.25, 1.40, 1.50, 1.28, 1.00]` — confirming the parse target
`0x8B89B48 = flt_8B89420 + 0x728` is exactly the table multiplied at
`0x81F54D6`. ~~Open for C1: the pre-tail base's origin per type, the curve's
interpolation source, and reconciliation with the base formula that matched
the hero (119) but not creatures. Implement the hero branch and ProzHP table
with witnesses; do NOT implement the creature branch until observed.~~

**Selected ordinary wildlife closure, 2026-10-10:** LGP `81F4118`/
`81F4FFA` and Gold ENG/RUS `5658F0`/`565BA0` independently establish
the base/live-attribute recomposition, source skill-rank gates and
the nonstandard owned level curve. The creature tail is still a multiplication,
but its earlier input is recomposed, not an unexplained carried maximum.
The curve omits lower-breakpoint subtraction and retains its fourth-interval
fallback; LGP float32 spill/multiplication/truncation order is preserved.
Actual selected Fill51 finishes with the `a3=1,a4=0` initializer, skipping
the transient factory difficulty adjustment but applying owned LevelKap
plus the containing sector's environment213 cap before narrowing to u16.
No invented post-cap minimum1 is applied.

The selected516/592/593 ordinary source definitions have real Armour/Agility
skills and a resistance-only bonus, not an empty skill profile or fixed40HP.
Observed engine births are level1 with maximum/current22 on this owned input;
the hero remains119. Exit retention consumes actual live/max life fields,
and fresh continuation retains their source identity/state. This closes the
implemented bounded wildlife branch, not every boss/champion/linked/equipment
modifier, constructor random stream or live native numerical campaign path.

**Ordinary deer admission correction, 2026-10-10:** actual later travel into
sector54,40 refused type530 before inspecting its model because the port's
context/stat/source-state consumers enumerated only516/592/593.
LGP `81F4118`/`81F4FFA` and independently Gold ENG/RUS `564D60`/`565010`,
`5796A0`/`579950`, `5658F0`/`565BA0` establish shared non-hero base/skill/
ordinary-life branches, not a rabbit-only equation. The actual530/531/532
definitions are class6, have no HP-skill10, carry only the supported
resistance bonus, and have all seven model equipment-helper slots absent.
Source-type admission now derives every weighted type and possible native
variant; ordinary relation, equipment/pool, override and modifier guards
remain. No new HP formula or universal u16/x87 numerical parity is claimed.

Species behavior is still distinct: the owned deer CIF speeds are positive,
so existing CIF-first movement applies without borrowing rabbit fallback.
The native constructor's `500|0x01000000` species/CIF condition is separate
from the creator's nonhostile `500|0x40`/`500|0x10` and `512|0x20` conditions.
The port no longer copies rabbit constructor flags onto deer or creator0x40
onto every rabbit variant. Actual sector entry and JSON continuation checks
cover source skill ownership, initialized life, authored rates, species flags
and unique retained sector identity. These are guarded ordinary birth
consumers, not boss/champion/mount/network/equipment or complete campaign proof.

**The fraction exists, at `0x8188FB3`** — and it is a level-up routine, not a
gauge:

```asm
fild  [edi+0x4d0]        ; current
fild  [edi+0x4cc]        ; max
fdivr                    ; -> current/max, kept on the stack
lea   eax,[edi+0x3a8]    ; the combat block
call  820e04c            ; CalcResults - recompute, max HP moves
fild  [edi+0x4cc]        ; the NEW max
fmul                     ; new_max * old_fraction, truncated back to int
```

That is "a stat change preserves your percentage of health", and it
**independently re-confirms `a1 = &creature[0x3A8]`** from an unrelated call
site.

~~**`ProzHP` is dead.** The array at `0x8B89B48` has no readers.~~
**Withdrawn 2026-09-29:** the max-HP callee `0x81F4FFA` reads it through
an indexed base, which a literal-address census missed. At `0x81F54CE`
`eax=0x8B89420`; `0x81F54D6` multiplies by
`[eax + edx*4 + 0x728]`, and `0x8B89420+0x728=0x8B89B48`.
The preceding code remaps the difficulty index before this non-hero/type
scaling branch. This establishes a real read, not complete numerical
qualification of every difficulty. Do not retain the “parsed-and-unused”
classification or omit this branch when transcribing max-HP derivation.

## XP thresholds — solved by live observation (2026-09-29)

`sub_8216294(arg0, level)` returns the XP threshold for a level, quantized to
a multiple of 100. Decompile lost the `pow` returns; the formula below was
recovered by pairing entry/exit breakpoints in a live LGP process
(`tmp/engine-revision-20260929/xp-live.log`, 64 samples; intermediate stores
`xp-t1.log`, `xp-n.log`):

```
N(L)          = L⁴ + 40L³ + 150L² + 200L − 90
threshold(L)  = 100 · floor(N(L) / 100)
```

Constants, all read from the binary and consistent with the live outputs:
`0x8793AC4`=200, `0x8793AC0`=−200, powers 3.0/4.0/1.0 at `0x86E7984/88/80`,
coefficients 40 (`0x8793ACC`), 1 (`0x8793AD0`), and the quantizer
`0x51EB851F >> 37` = division by 100, then ×100. The final `fistp` rounds
to nearest (control word `0x0C`); the floor comes from the magic-multiply
division, not the store.

Verified live: L=1→300, 2→1200, 3→3000, 4→5900, 5→10200, 6→16400, 7→24700,
9→49500 — every observed value equals the formula. The `level` argument is
the explicit `arg4` when nonzero, else the u16 at `arg0+0x56`. Level-1 hero
starts at 0 XP, so the working reading is **threshold(L) = XP needed to
advance from level L**; `sub_82164BC`'s exact comparison direction is the
caller-side residual.

Open: the award-side multiplier (`sub_8213ED6`, boundary levels 99/124/149/205)
and difficulty/party factors — same live-observation method applies. The
ENG/RUS builds were not re-observed; constants are presumed shared with the
same caveat as all cross-build transfers.

### Award-side level multiplier — `sub_8213ED6(level)` (2026-09-29, static with exact constants)

Read from the LGP assembly after the decompile's pow artifact (it "returns"
the base; the asm stores the pow result into `var_1C` and returns that):

```
level  ≤ 99          → 1.0
100 .. 124           → 0.985^(level − 99)     flt_86E78A0
125 .. 149           → 0.980^(level − 99)     flt_86E789C
150 .. ∞             → 0.975^(level − 109)    flt_86E7898
level > 205, hero-context conditions met → additionally × sub_83A3FBC(...)
```

Branch bounds from the compares (`0x63`, `0x7C`, `0x95`, `0xCD`); constants
read from `.rodata` and float-decoded exactly. The >205 extra factor applies
when the owner's `+12` field ≤ 16 or a type-table predicate holds with owner
`+492` in range; `sub_83A3FBC`'s argument comes from `sub_83A4E62` — its
meaning (difficulty? party size?) is UNRESOLVED and must not be guessed.

Evidence level: the ≤99 arm is what a new-game session can reach (the
tutorial awards no XP, so the function is not even called — a 48-sample
exit breakpoint saw zero hits, `xp-award.log`); the three powered branches
are static-only, arithmetic from binary constants, never observed live.
Callers: `sub_821369A` (single-player addExperience path) and `0x82C72BA`.
A live witness at level ≥100 is the residual before this ladder is
"behaviourally verified" in the plan's four-state ledger.

### Ordinary XP bonus difficulty width (2026-11-06)

`821369A` loads its signed-byte bonus difficulty factors as float32, including
`1.340000033378601` and `1.6699999570846558`. The XP consumer now narrows the
shared difficulty helper's result at this boundary; the separate loot caller
and the helper itself are unchanged.

Complete original producer/query/multiplier execution on declared valid CIF
fields gives XP `80262` for Silver/base55029 and `42574` for Gold/base21863
(step0, hero/victim level1, signed1258=-128). Both results agree under the
three explicit software precision controls. The actual reader/API regression
failed both before the one-line correction and passes afterward.

Evidence: `tmp/workflow-reference-20261016/w1-reward-difficulty-f32-boundary/`.
The finite oracle covers189 complete original cases; actual API comparison
covers63 named53-bit boundaries plus23184 retained signed/effect cases,
with0 mismatches. These are authored arithmetic inputs, not current actor,
physical-mode, class or source/R0 admission. Full headless110PASS/6FAIL retains
the six existing failures, not a whole-game pass.

The separate context tier uses a vector header at beneficiary+1260/+1264;
it tests byte19 of the vector's data only when count>19, not actor byte19.
`8213CAC` multiplies by float32 `0.10000000149011612`. The consumer now
preserves that operand instead of host-scalar0.1. Original count0/19/20
and byte4/5/255 controls cover45 executions; actual API matches all15 named53
cases plus23184 retained bonus cases. Two additional permanent XP boundaries
(Silver/base7233→11073; Gold/base26193→54104) fail before and pass after.
Difficulty4/base5977 remains precision-sensitive (24-bit20872 versus53/64-bit
20873), not a physical-mode inference. Evidence:
`tmp/workflow-reference-20261016/w1-reward-context-tier-width/`.

The party term's scalar is likewise float32 (`86E787C`,
`0.07000000029802322`), not host-scalar0.07. Real application
`839DAAA`/`839DB4A`/`839DC34` execution reads a declared existing singleton,
selects raw keys1..16, masks the selected group to31 bits and counts matching
groups across16 entries. No getter result is supplied; first-use null state
stops at the unqualified8051A64 allocator.

Gold/base35307 with a real table-produced count16 yields132486 under all
three software precision controls; the old consumer gives132485.
The regression fails before and passes after preserving the source operand.
Evidence: `tmp/workflow-reference-20261016/w1-reward-party-f32-boundary/`:
750 complete original cases and23434 actual API comparisons with0 mismatches.
This does not qualify current party/lifetime, allocation or physical FPU mode.


## Where AT and PA come from — skills, not attributes

**No base attribute becomes either rating.** Both accumulate from **skill
levels**.

`sub_81F596E`, the creature stat builder, dispatches on skill *type* through
the jump table at `0x81F5A94`. For each skill a creature carries it feeds that
skill's **level** — the `u16` at `+2` of the skill entry, the type being at
`+0` — into one shared curve, twice, once per `balance.bin` triplet belonging
to the skill's family.

`sub_81F55B0`, verbatim:

```c
float f(float off, float S, float s, float w)
{
  if (S < 1.0) return 0.0;
  float v = (1.0 - 1.0/((S - 1.0)/s + 1.0)) * (w - off);
  return off + v + v;
}
```

A saturating function of the skill level: `f(1) = off`, `f(1+s) = off+(w−off)`,
and a ceiling of `off + 2(w−off)` it approaches without reaching. **An
untrained skill contributes zero, not `off`** — a floor, not a clamp.

Case 8 is *Agility* (family `W`) and computes **AW** from
`WoffAW/W__sAW/W__wAW` and **VW** from `WoffVW/W__sVW/W__wVW` off the same
level. Case 3 is *Long-handled Weapons* (family `STK`) and computes AW and then
**SP** — so the second output's meaning is per-family, not fixed.

### Which skills

| | families | skills |
|---|---|---|
| **AW** (attack) | STK, SK, AK, KK, FK, BK, FEK, W, HR, *WT* | Long-handled Weapons, Sword Lore, Axe Lore, Blade Combat, Unarmed Combat, Dual Wielding, Ranged Combat, Agility, Constitution (`WT` maps to no skill) |
| **VW** (defence) | **W, HP** | **Agility and Constitution — and nothing else** |

Retail's `W` triplets: AW `7 / 50 / 125`, VW `13 / 50 / 225`.
`HP` VW: `4 / 50 / 130`. `VWFakBoss` = 2.0 and `VWFakChamp` = 1.5 multiply the
defence rating; what marks a creature boss or champion is not recovered.

### Where the level comes from — a per-sector band

The curve consumes a skill *level*, and `creature.pak` carries skill **types**
only. The level comes from the **spawn**, not the creature table.

Opcode 100 `SpawnValues` carries `(50, lo, hi)`. The first is 50 in all 11,498
records; the other two are an ordered band — `lo ≤ hi` in **11,498 of 11,498**,
against **0.00%** for the same test on the first pair.

It is **geographic**, which is what makes it a level band rather than a weight.
Each `Sector<cx><cyyy>Init`/`Enter` procedure owns a funkcode span, and the
`SpawnValues` inside it belong to that sector:

| sector | | band |
|---|---|---|
| 50,39 | Seraphim start | **(1, 4)** |
| 51,39 · 53,42 · 54,43 · 59,5 | magician, elves, dwarf, gladiator starts | **(1, 4)** |
| 5,26 | Daemoness start | (45, 80) |
| 97,60 | Underworld start | (30, 50) |

**Seven of nine class starts land on the game's lowest band.** The Daemoness is
the counter-example that keeps it honest — the claim is not "every start is
low" but "each start sits where its class begins" — and only 22% of banded
sectors are `(1,4)`, so five hits is not chance.

5666 sectors carry a band; **60 declare more than one** and nothing says what
chooses between them.

> **Still open:** how a level is *drawn* from the band, and whether that number
> is also the level at which the creature's skills are known. Both are needed
> before the ratings above can be computed.

## Roll semantics

From the call site in `cCreature::receive_event`:

```c
v40 = to_hit(AT, PA, ALVL, DLVL);
result = rand(0, 100);
if (result >= v40) { /* miss */ } else { /* damage */ }
```

So the roll is `rand(0,100)` and the test is strict: `roll < hit%` hits.

## Why it is trustworthy

Two independent binaries agree.

- In `armalion.exe` it is **inlined** into `cCreature::receive_event`
  (`sub_41FA30`), reached from the DAMAGE trace string in one xref, then one
  mandatory thunk hop to `0x4251D0`.
- In `armalion_us.exe` it is **its own function** (`sub_428790`), reached in
  two hops from the same trace string. Algebraically identical.

The event-ID enum falls out of the same dispatch switch: 1, 3, 4, **7 =
DAMAGE**, 8 = heal, 10 = move/teleport, with `0x101` a special case and
`> 0x101` re-based by `−259` into a second switch.

## The clamp is absent from retail — and that is the interesting part

> Hunting the same `cmp …, 95` shape in retail Gold 2.28 found four candidate
> sites in 4.7 MB, and **all four were eliminated**: two are the script
> lexer's identifier test (95 decimal is `0x5F`, `'_'`), one is an adjacent
> parser with zero string refs, and the largest — `sub_5EB010`, 0x738b bytes,
> **393 string refs, all balance-table keys** — is the balance key parser.
>
> **The hardcoded clamp does not exist in retail.** The elimination was worth
> more than a hit would have been: it showed retail moved the tunables out of
> code and into a named data table. `sub_5EB010` → `balancing_parseKeys`,
> `sub_65CDE0` → `script_lexer_isIdentChar`.

⚠️ A method warning attaches to that search. The instruction-query tool
**silently caps at 200,000 instructions**, reporting `truncated: true` with a
`next_start`. A `count: 0` from a truncated scan is indistinguishable from a
real negative. Scans must be chunked until *every* chunk reports
`truncated: false` — otherwise the negative is worthless. See
[../method/discipline.md](../method/discipline.md).

## Where the tunables actually land

That elimination said retail reads its tunables from a named table. This is
where they land. `FUN_0812d25c` in `sacred_orig` is the Linux
`balancing_parseKeys`, and each key is parsed by one flat, repeating shape:

```
PUSH  "BalanceDmg"            ; the key
CALL  FUN_0812804c            ; locate it in the loaded text
CALL  strrchr(tok, '=')       ; step past the '='
CALL  __strtod_internal
FSTP  float ptr [0x08b8d2a0]  ; <- the destination global
```

so a key's name and its runtime address fall out together. 348 of them are
tabulated in
[../formats/generated/balance-globals.tsv](../formats/generated/balance-globals.tsv),
with the functions that read each one.

**Every key sits at `global = 0x08b8d29c + its balance.bin file offset`, 343 of
343 with no exception.** Those two numbers were recovered from *different
binaries by different means* -- the offsets from `Sacred.exe` by
`tools/binary/balance_keymap.py`, the globals from the Linux parser's
disassembly -- and neither knew about the other. `balance.bin` is loaded
verbatim as one struct at `0x08b8d29c`, and reading a balance field at runtime
is a single absolute load.

That is what makes the rest of this section reachable: name a tunable, get its
address, and the functions that read it are the formulas that use it.

## The derived-stat kernel

Every attribute-to-combat-number conversion in `FUN_0820ef48` goes through one
expression. Written as it decompiles, with `0.0064102565` being `1/156`:

```
K(S) = (156 - BalStatOff)*S/156 + BalStatOff + 9
```

A straight line in the attribute `S`, pinned so that `K(0) = BalStatOff + 9`
and `K(156) = 165` whatever `BalStatOff` is. Retail ships `BalStatOff = 20`,
making it `K(S) = 0.8718*S + 29`.

Damage accumulates per channel, each channel dividing by its own tunable:

```
damage_channel += ( K(attr) * weapon_term * 0.1 + flat_term ) / BalChar<C>D
```

Retail ships `BalCharPD = 220`, `BalCharMD = 220`, `BalCharFD = 440`,
`BalCharGD = 440`. The doubled divisors go with doubled numerators -- the `FD`
and `GD` channels sum *two* weapon terms and count their flat terms twice -- so
those two are a mean of both contributions rather than a halving.

Resistances accumulate the same way, without the kernel:

```
res_ph += (a + b) / BalanceResPh      ; 22.0 in retail
res_fe += c       / BalanceResFe      ; 17.0
res_ma += d       / BalanceResMa      ; 17.0
res_gi += (a + e) / BalanceResGi      ; 25.0
```

The `Ph/Fe/Ma/Gi` suffixes are the German *physisch / Feuer / Magie / Gift*, so
the four channels are physical, fire, magic and poison. That is read off the
key names, not assigned — and the engine says the same thing independently:
`global.res` resources 1078-1081, the four rows the character sheet prints
under *Damage*, are `Physical, Fire, Magic, Poison` in that order.

`FUN_0820ef48` accumulates into eight damage floats at `+0xa6 ... +0xc2` of its
first argument and four resistance floats at `+0x66 ... +0x72`, and is called
from six sites clustered around `FUN_081f5014`, in the same neighbourhood as
`FUN_081f686a`, which reads 117 balance keys and is the creature stat builder.

## The level curve, and the two numbers that tune it

`FUN_081f64ac` is four lines long and is the single curve behind every
level-scaled stat in the game. `FUN_081f686a` -- reached both from the
derived-stat pass and from `cUI_StatisticsChar::vf06`, so it is what the
character sheet displays -- calls it 41 times, once per stat family, and does
nothing else of substance.

As decompiled, then reduced:

```c
longdouble stat_curve(float off, float L, float s, float w)
{
  if (L < 1.0) return 0;
  longdouble r = (w - off) * (1 - 1/((1/s)*(L - 1) + 1));
  return r + r + off;
}
```

```
stat(L) = off + 2*(w - off)*(L - 1) / ( (L - 1) + s )
```

The two forms agree to 1.6e-12 relative over 20000 random inputs, which is
float noise. It is a saturating hyperbola, and the three tunables are its
geometry:

| | |
|---|---|
| `stat(1)` | `off` -- the value at level 1 |
| `stat(1 + s)` | `w` exactly -- `s` is the level span to the midpoint |
| `stat(inf)` | `2w - off` -- the asymptote, never reached |

**Every one of the 41 complete `off`/`_s`/`_w` families in retail ships
`_s = 50.0`, with no exception**, while `_w` ranges from 10 to 375. So `_s` is
not really a per-stat tunable at all: the whole game shares one curve shape,
pinned at level 51, and a stat is tuned by moving only its two endpoints. That
also settles the German: `_s` is *Stufe*, the level, and `_w` is *Wert*, the
value there.

Worked example, with retail's numbers:

| family | `off` | `_s` | `_w` | L=1 | L=51 | L=50 | asymptote |
|---|---|---|---|---|---|---|---|
| `HP…VW` | 4 | 50 | 130 | 4.00 | 130.00 | 128.73 | 256 |
| `AK…AW` | 9 | 50 | 150 | 9.00 | 150.00 | 148.58 | 291 |
| `BK…AW` | 12 | 50 | 200 | 12.00 | 200.00 | 198.10 | 388 |
| `R…Ph` | 12 | 50 | 250 | 12.00 | 250.00 | 247.60 | 488 |

### What the `SP` families are

The suffix families divide by what they modify. `AW` is *Angriffswert* and is
read straight. `SP` is applied by `FUN_081f64e8` as a **percentage against a
duration**:

```c
pct = stat_curve(bal_XoffSP, level, bal_X_s_SP, bal_X_w_SP);
record[+0x10] = (1.0 / (pct*0.01 + 1.0)) * base[+0x10];   /* floor 1.0 */
```

and formatted for display as `"%s %s %+d%%"`. Dividing a duration by
`1 + pct/100` shortens it, so the `SP` families are a **speed** modifier, with
a hard floor of `1.0` and a running minimum tracked at `+0x12`. That reading is
off the code, not off the name.

### The family prefixes

`AK`, `BK`, `FEK`, `FK`, `KK`, `STK`, `SK`, `W`, `P`, `R`, `HR`, `HP`, `WK`,
`MK`, `Med`, `KO` and the magic families are German abbreviations that the
engine never spells out. They are resolved by an identity the binary states
about itself, so **none of it is a guess from the German**:

- A creature holds 8 skill slots at `+0x24`, one byte each; that byte is the
  **skill type**, returned by `FUN_0821b576(creature, slot)`.
- `cUI_StatisticsChar::vf06` turns that same byte into the skill's name with a
  literal `add $0x24b7, %eax` at `0x0854e99b` — **resource id = skill type +
  9399** — and passes the byte *unchanged* to `FUN_081f686a`.
- So `FUN_081f686a`'s jump table at `0x086ed568` is indexed **by skill type**.
  Case *i* reads exactly the balance globals belonging to skill `9399 + i`.

The table is a **permutation**, not the identity — index 1 jumps to the
*tenth* case body by address. Reading the cases in address order therefore
produces a complete, self-consistent and entirely wrong answer, which is what
happened on the first attempt.

The check is not an assertion but a coincidence that cannot survive being
wrong: **thirteen** case bodies push their own skill's resource id as a
literal, and every one equals `9399 +` that case's table index. 13 of 13,
zero mismatches. Shifting the base by one, or the table pointer by one entry,
breaks 12–13 of them.

| abbrev | German | skill | id |
|---|---|---|---|
| `HM` | Himmelsmagie | Heavenly Magic | 9400 |
| `WK` | Waffenkunde | Weapon Lore | 9401 |
| `STK` | Stangenwaffenkunde | Long-handled Weapons | 9402 |
| `SK` | Schwertkunde | Sword Lore | 9403 |
| `AK` | Axtkunde | Axe Lore | 9404 |
| `BK` | **Beidhändiger Kampf** | Dual Wielding | 9405 |
| `FEK` | Fernkampf | Ranged Combat | 9406 |
| `W` | **Wendigkeit** | Agility | 9407 |
| `P` | Parieren | Parrying | 9408 |
| `HR`, `HP` | — | Constitution | 9409 |
| `R` | **Rüstung** | Armor | 9410 |
| `Med` | Meditation | Meditation | 9411 |
| `KK` | Klingenkampf | Blade Combat | 9412 |
| `MK` | Magiekunde | Magic Lore | 9413 |
| `FM`/`WM`/`EM`/`LM`/`MM` | Feuer/Wasser/Erd/Luft/Mond | the five magic schools | 9414-9418 |
| `Reiten` | Reiten | Riding | 9421 |
| `FK` | **Faustkampf** | Unarmed Combat | 9423 |
| `KO` | **Konzentration** | Concentration | 9424, and shared with 9419, 9426 |
| `BA` | Ballistik | Ballistics | 9425 |
| `BL` | Blutdurst | Bloodlust | 9427 |

**Only the last two columns are read from the binary.** The German column is
inference — the expansion that makes the abbreviation fit the skill the engine
assigned it. It is a reading aid and nothing downstream should depend on it;
the *identity* being claimed here is prefix → skill, not prefix → German word.

Four of these are exactly the trap. `FK` reads as *Fernkampf* and is
*Faustkampf*; `BK` reads as *Bogenkampf* and is *Beidhändiger Kampf*; `W`
reads as *Waffe* and is *Wendigkeit*; `R` reads as *Resistenz* and is
*Rüstung*. Guessing from the German would have got **4 of 13 wrong** while
looking entirely reasonable — and three of the four wrong answers would have
put a weapon family on the wrong weapon.

`KO` is the only shared prefix: its triple serves
Concentration, Vampirism and Trap Lore, so an earlier reading of "KO =
Vampirism" from a single call site was wrong twice over — wrong that it was
one skill, and wrong about which.

Skill type **30** (`9429` Two-handed Weapons) jumps to the default: it has no
case and no balance family, and is the only skill in the list that does not.
`9420` Trading, `9422` Disarming and `9432` Forge Lore have cases but touch no
balance global.

Regenerated and re-checked by
[`tools/binary/skillmap.py`](https://github.com/openheilig/tools/blob/main/binary/skillmap.py) into
[generated/skill-families.tsv](../formats/generated/skill-families.tsv).

## The creature's level is a CLAMP on the hero's, not a draw

`sub_81806DC`, the only consumer of the per-sector band (row 953), called once
from the creature spawn path `sub_8180B22`:

```c
level = hero_level;                       /* party: the highest */
if (marker[211] && marker[213]) {
    lo = DiffLo[difficulty] + marker[211];
    hi = DiffHi[difficulty] + marker[213];
    if      (level <  lo) level = lo;
    else if (level <= hi) level = level + rand() % 2;
    else                  level = hi;
}
```

So the band **clamps the player's level** — it is not a range to sample, and
the only randomness in the whole rule is `+0` or `+1`. Sacred's world is
level-scaled by construction. A uniform draw across `[lo, hi]` produces levels
inside the same interval and so passes any range check while getting the
difficulty curve wrong everywhere, which is why `spawnlevel_check.gd` asserts
each branch separately.

`DiffLo`/`DiffHi` are at `0x8B89BA8` and `0x8B89DAC` in the executable, not in
any shipped file; their values are unrecovered, so `level_for` takes them as
arguments rather than assuming a difficulty.

## Where AT and PA actually live

`cCreatureHero::CalcResults` (`sub_820E04C`) initialises **attack at `+0xE6`
and defence at `+0xEA` to `1.0f`** and calls `sub_81F596E(creature, 0, 0, 0)`.

`sub_81F596E` is a **skill-effect applier, not a level-taking stat builder**:
it loops the creature's eight skill slots (ids at `+0x24`, base `+0x2C`, bonus
`+0x34`), switches on the skill type, and multiplies each through the curve at
`sub_81F55B0`. It is passed **no level at all**.

A rating is therefore `base x product-of-skill-curves`, and it is the **base**
that is unrecovered.

**Correction: `+0x3C/+0x3E/+0x40` are not AT/PA.** `CalcResults` sets them to
140/120/<table>, or 100/120/100, or 140/130/120 by creature class, clamps them
to a floor of 80 or 100 and a ceiling of 220, and subtracts 15 from all three
under a curse flag. A triple of percentages near 100–140 is the three speed
ratings, not two combat ratings.

For the MVP this is sharper than half an answer: a new Seraphim knows Magic
Lore and Weapon Lore, families `MK` and `WK`, and **neither carries an `AW` or
a `VW` triplet**. At level 1 no skill she has feeds either rating, so both are
entirely base.

## Open


- ~~**The resolution step is still undecoded.**~~ **Closed** — it is
  `sub_81FAC30`, four channels through the to-hit curve; see *Damage
  resolution*. Two parts of it remain unexercised and are called out in the
  warning there: **no sample had a nonzero resistance byte or a nonzero
  elemental channel**, so the resist term and the `|a3| <= 0.001` guard are
  structural only. Wanted: a target with resistances, and an elemental damage
  source. What still is not read is which flag selects between the `+0x4a` and
  `+0x4e` weapon terms, and where criticals enter — neither appears in
  `sub_81FAC30`, which is consistent with the Armalion source tree showing
  combat as a **state machine split across two files**, `state_Attacking` in
  `creature_fighting.cpp` and `state_Fighting` in `creature_collision.cpp`.
  See [../builds/armalion-source-tree.md](../builds/armalion-source-tree.md).
- **The struct offsets are offsets, not names.** Which attribute lives at
  `+0x56`, and which weapon slot at `+0x4a` against `+0x4e`, is not
  established. `FUN_081f686a` turned out to be the level curve rather than the
  field map, so this is still open; the character-sheet strings that
  `cUI_StatisticsChar::vf06` prints beside each value are the next lead.
- ~~**The two- and three-letter family prefixes are unexpanded.**~~ **Closed.**
  See *The family prefixes* below.
- **The kernel is single-source.** Unlike to-hit it has been read only in
  retail Linux `sacred_orig`. The Armalion builds that confirmed to-hit are the
  obvious second arm and have not been checked.
- 28 of the 348 balance keys are parsed and then read by nothing.

---
Provenance: to-hit recovered by decompilation in this project's private
analysis workspace and confirmed in a second binary. The key-to-global map and
the derived-stat kernel from `sacred_orig` via `tools/binary/ghidra/`,
cross-checked against `balance_keymap.py`'s independently recovered file
offsets. See
[../method/naming-oracle.md](../method/naming-oracle.md) for the technique.



## Stat rebuild and max life are separate calls

In the tested original post-clear `CalcResults` path, the stat rebuild
returned with the authored max-life sentinel (777) unchanged. Calling the
original life calculation separately then produced 121, matching the port's
composed result for the same level-two creature. The sentinel mismatch
compared different stages; it was not evidence of an HP bug.

The post-clear fixture used empty equipment, effect, and art vectors.
Separate full-entry cases stopped before the external clear call; this
comparison does not establish behavior for populated vectors or live actors.

## Life calculation: definition class and skill rank

The original life calculation tests the definition's class 1 predicate before
the ordinary nonhero curve and difficulty adjustment. It skips both operations
even with an authored nonhero reference; definition class is not current hero
identity. Selected instruction fixtures returned the same life across all five
difficulty selectors at each tested level.

For the tested class 3 path, life skill 10 uses the first matching slot and
saturates permanent plus temporary rank at 255. Rank zero skips the effect.
With the inspected balance values and positive rank `r`, the curve is
`4 + 2 × (1 − 1 / (1 + (r − 1) / 50)) × (130 − 4)`, not a curve capped
at 130. The contribution uses the original float32 percent conversion, adds
to the already truncated base life, and truncates again before the ordinary
nonhero difficulty adjustment. These are authored instruction results, not
claims about live class support.

The boss/champion life factor also depends on definition identity. The
original life routine triples the selected factor for types 137 and 701
before truncation. Type 137 is class 2, but the exception is keyed by type,
not by class; class 10 and type 53 take separate source branches. Ordinary
class 2 arithmetic alone is not sufficient to admit every class 2 profile.

## Nonhero level, permanent ranks, and XP

The original level initializer applies its world and class caps before storing
the 16-bit level, calculating XP, initializing permanent ranks, and rebuilding
stats. For nonhero references above 16, it clears all eight permanent rank
bytes first. Levels 0–2 enable zero slots; 3–6 enable one; 7–20 enable two;
21–35 enable three; and 36 and above enable eight. Nonzero art IDs in those
positions receive `floor(working_level / 3)` narrowed to a byte. Empty slots
do not shift the enabled range. Temporary ranks are separate. The working
level is unsigned 32-bit and is not always recoverable from the stored word.

The XP helper narrows its argument to unsigned 16-bit and uses the stored
level when that value is zero. Its initial linear term wraps at 32 bits and
is then zero-extended. With the inspected executable's coefficients, the
remaining terms are `150n² + 40n³ + n⁴ + 110 × 1ⁿ`. The observed call
arguments and accumulation instructions contradict the decompiler's apparent
discarded power results. The final conversion truncates toward zero to a
64-bit integer, takes the low 32 bits, and rounds that unsigned value down to
a multiple of 100. It does not clamp overflow to a valid progression range.
The entry and conversion fixtures exercised separate instruction ranges, not
the full power-call chain or physical x87 rounding.

### Six-attribute growth and numeric width

For each attribute the original code treats the base word as unsigned,
multiplies it by `(level - 1)` at 32-bit width, and interprets the wrapped
product as signed for division by ten. Division truncates toward zero.
It adds the base and allocation byte, then stores the low 16 bits.
For base 255 at level 130 the stored result before any allocation is 3544;
a signed 16-bit intermediate gives 62527 instead. Authored instruction
fixtures matched the 32-bit model for all six fields, including wraparound
cases. Those boundary cases do not admit such values to a runtime profile.

A separate stat-scalar fixture found that the original x87 divide keeps its
reciprocal in a register before multiplication. The tested result differs
by one binary32 unit between 24-bit and higher x87 precision; the port
matches the 24-bit case. The applicable control word for the live stat
constructor was not established, so this is not a basis for an unconditional
arithmetic change.

## Equipment references and visual callbacks

Creature equipment slots and an item's visual-effect references are separate
namespaces. In the tested equipment traversal, the original manager returned
null for an out-of-range ordinal or an empty slot, and traversal left the
creature and its references unchanged. This does not establish how a live
owner should repair a mismatched reference.

The base item callback at vtable offset 52 is a no-op. The constructor-bound
armor override uses its coordinate-shaped arguments for magic-streak visuals;
it is not a generic item-position setter. Weapon and arrow callbacks have
separate implementations and are not covered by that conclusion.

## Combat-art regeneration — the total is linear, and no attribute enters it (row 1045)

Row 1044 named `sub_820E04C` as the writer of the per-art regeneration total.
That was an over-read, and reading the function says so: all **354** of its
float stores land in a derived-stat block at offsets `0x5A`…`0xF2`, and not one
touches the art record's `+0x0A`. It recomputes the creature, and a *callee*
does the arts.

**The writer is `sub_82047D4`**, and it is small enough to transcribe whole.
For every entry in the art list:

```
record[+0x0E] = 1.0f
perm = record[+0x06]                    permanent level (runes)
tmp  = record[+0x07]                    temporary level (items)

total = curve(def, perm)
both  = curve(def, perm + tmp)
if both > total:
    total += (both − total) × 0.5       temporary levels count HALF
record[+0x0A] = total
```

and the curve is a **straight line** in the level, with the two coefficients
stored per art:

| | lookup | base | per level |
|---|---|---|---|
| combat art | `sub_8306C6A` → table `0x8793D00`, stride 120 | `+64`, f32 | `+68`, f32 |
| spell | `sub_830740E` | `+62`, u16 | `+64`, u16 |

So regeneration **rises linearly** as an art is levelled — the cost of a
stronger art is that it comes back more slowly — and a temporary level buys
only half the increase a permanent one does.

### No creature attribute is in it, and that relocates the question

`sub_8306D8A` and `sub_83077BE` take `(definition, level)` and nothing else.
The creature is not a parameter. **So Mental and Physical Regeneration do not
shorten the total** — they cannot, they are not in scope.

What they must scale is the **countdown**. `sub_81F0DA6` is the tick:

```
for each art whose kind matches:
    remaining += delta                  delta is the CALLER's
    clamp remaining to [0, total]
```

One caller is an item effect of kind 10, which supplies
`−magnitude × 4000 × k`. In ordinary 22-byte rows, this helper applies the
supplied delta to every matching effective kind, subject to its optional ID
filter. IDs 1019, 1085, 1086 and 1087 count as kind 1 for this helper.
Mask `0x08` at block `+320` scales kind 1's delta; mask `0x04` scales kind 2's.
The helper multiplies by the original float64 `0.8` and narrows to float32.
It scales the signed delta, not the per-row multiplier or total; this is
not evidence that a buff universally speeds recovery.

With a nonzero filter, a row passes when the IDs match or when both have the
same membership in the union of IDs 1047–1053 and 1030–1037. Two outside IDs
can therefore pass too. These results come from selected original
instructions exercised on authored rows, not a live cadence measurement.

### The art list lives in the combat block

Worth recording because it joins two threads: the object holding these lists is
`creature + 0x3A8` — the *same* block row 1036 identified as `sub_81FAC30`'s
`a1`. `creature + 936` and `creature + 0x3A8` are the same address written two
ways, once as a float index and once as a byte offset. So one structure carries
the damage pipeline's inputs, the art list at `+250` (stride 22), the spell
list at `+262` (stride 38), the eight modifier slots at `+36`, and the recovery
pair at `+0x138`/`+0x13C`.


### Recompute from the original inputs

Selected original-instruction fixtures recomputed coefficient-based art
and spell totals from definitions and ranks, reset the per-row multiplier
to one, and then applied skill reductions. Repeating that sequence produced
the same row bytes in the exercised cases; using an already-reduced saved
total as a fresh input would compound the reduction. Recompute is not a
universal clamp on remaining time: an unselected spell retained its old
remaining value even after it exceeded the rebuilt total.

In the original starting-skill application, skills 20 and 25 select rows by
explicit art-ID lists (17 and 67 entries before their terminators), not by
art kind or a known flag. Every matching row is visited, including duplicate
rows. The skill rank is the sum of permanent and temporary bytes; unlike
life skill 10, this path does not saturate the sum at 255. The helper divides
total by `1 + curve × percent`, floors it at one, and lowers remaining only
when it exceeds the new total. It does not enter the attack-speed branch.
This is source and retained-template evidence, not a live equipment or
effect test.

## The per-frame delta — and this is where the two Regeneration attributes are (row 1046)

Row 1045 left the countdown's `delta` as the whole remaining question. It is in
`sub_81F118A`, and it is two instructions:

```
if art[+0x00] == 1 or art[+0x04] == 1019:      // kind 1 = SPELLS
    remaining −= dt × art[+0x0E] × block[+0xEE]
else:                                           // kind 2 = combat arts
    remaining −= dt × art[+0x0E] × block[+0xF2]
```

**Two creature-level rates, picked by the art's kind.** That is the shape a
mana pool never had and Sacred never needed.

`art[+0x0E]` is the per-art multiplier `sub_82047D4` resets to `1.0f` on every
recompute — the hook an effect can bend without touching the total.

Elapsed time starts from wall-clock milliseconds. The original compatibility
wrapper calls `gettimeofday`, forms `1000 × tv_sec + tv_usec / 1000`, and
subtracts a retained epoch. Its frequency source returns the integer 1000;
the timer constructors store that value as float32 while also keeping the
64-bit integer. The timer then publishes counter / frequency as float64
seconds. A separate fixed-step mode advances in 1/24-second steps. These are
source paths, not a measurement of which mode or cadence a live session uses.

The ordinary scheduler subtracts float64 timestamps before narrowing elapsed
time to float32 for the creature callback. The callback caps that argument at
the original float32 value near 0.3 seconds before the countdown call.
Selected instruction fixtures establish the conversion and cap, not the
effective update cadence in a live retail session.

The ordinary scheduler keeps last and due timestamps in float64. Its
asynchronous queue also tests whether a record is due and whether narrowed
elapsed time is positive; both queues check removal state, pointer validity,
and priority. Priority uses the low seven bits, not the high activation bit.
The pause-start timestamp is a separate float32 field. On resume, negative
pause durations clamp to zero. The scheduler reads and clears the previous
pause delta and shifts queued timestamps only above its roughly 0.01-second
threshold. The due-time, priority, and pause fixtures exercise selected
paths; the full locked queue-mutation loop and live cadence were not tested.

Registration initializes the object pointer, removal flag, current and due
timestamps, and counter without zeroing record padding. The interval is
unsigned and converted from milliseconds into seconds for the due timestamp.
The activation setter preserves the low seven priority bits and changes the
high activation bit before calling the object's callback.

On the exercised creature deactivation path, the callback resets equipment
and can request re-registration under either of two source guards. The
fixtures used no model, empty equipment, and no auxiliary attachment; they
do not establish behavior for populated slots or live visual callbacks.

Ordinary countdown is not the shared charge helper described above. It
enters arithmetic only for positive remaining time, so a negative value
can survive unchanged. It uses the mental rate for stored kind 1 or ID
1019, but does not apply the charge helper's additional ID overrides or its
flag-dependent `0.8` factor. Selected instruction fixtures produced the same
countdown with either charge flag set; the positive-entry result is stored
as float32 and clamped to the row's total and zero.

### The rates are built, then scaled by the attribute

`sub_820E04C` — the function row 1045 cleared of writing the total — turns out
to build these two instead, in three stages:

1. **Accumulate** bonuses. A switch over modifier kinds adds into both
   (`case 11`, "to all regeneration") or into one; item properties `case 813`
   and `case 814` add `value × 0.01` to `+0xEE` and `+0xF2` respectively.
2. **Recompute the art totals** — `sub_82047D4`, called at `0x821248c`.
3. **Scale each rate by its attribute**, immediately after:

```
block[+0xEE] ×= 1 + block[+0x18] × 0.01
block[+0xF2] ×= 1 + block[+0x16] × 0.01
```

`0.01` is `flt_86E7454`, read from the image. So an attribute point is **one
percent faster regeneration**, multiplicative on the accumulated rate — the
same divide-don't-subtract discipline as every other Sacred curve, and it can
never reach zero or flip sign.

### Which attribute is which — two checks agree

`+0x16` and `+0x18` are adjacent u16s. Retail's own attribute order
(`global.res` 1401…1406) is Strength, Endurance, Dexterity, **Physical
Regeneration**, **Mental Regeneration**, Charisma — so a contiguous block of
six starting at `+0x10` puts Physical at `+0x16` and Mental at `+0x18`.

The tick then says the same thing from the other side: **kind 1 is spells**
(`sub_81ADA76` adds an art with kind 1 when it resolves through the spell
table, kind 2 through the combat-art table), and kind 1 reads `+0xEE`, the rate
scaled by `+0x18`.

| rate | scaled by | drives | retail's label |
|---|---|---|---|
| `+0xEE` | `+0x18` = **Mental Regeneration** | kind 1 — spells | `Regeneration Spells` (1459) |
| `+0xF2` | `+0x16` = **Physical Regeneration** | kind 2 — combat arts | `Regeneration Special Move` (1460) |

Mental speeds spells, Physical speeds combat arts. Two independent readings
land on it, which is what makes it an identification rather than a guess.

### The whole chain, end to end

```
total     = base + level × step            per art, linear, attribute-free
            (+ half the temporary level's extra)
rate      = accumulated bonuses × (1 + attribute × 0.01)      per creature, per kind
remaining = clamp(remaining − dt × art_mult × rate, 0, total)
fraction  = 1 − remaining / total          what the slot draws as its waterline
```

A buff at `block+320` multiplies the delta by **0.8** for one kind before it
lands — 20 % faster for one school.


## The combat-art record, and what an art DOES (row 1050)

The table at `0x8793D00` gave up two coefficients for regeneration (row 1048);
its 120-byte record carries more, and two fields change what is legible:

| off | type | field |
|---|---|---|
| `+0x00` | i16 | art id |
| `+0x04` / `+0x08` | i32 | two id series, one per art — text resources, not read |
| `+0x0C` | char[24] | **the art's own icon texture**, `GUI_MOVE_HARDHIT.TGA` |
| `+0x30` | i32[3] | the EMPTY / LOAD / FULL element triple |
| `+0x3C` | i32 | school |
| `+0x40` / `+0x44` | f32 | regeneration base and per level |
| `+0x50` / `+0x54` | f32 | **a second base/step pair** |

**`+0x0C` closes an older question.** It names the per-art icon directly, which
is what `ui-taskbar.md`'s "a filled art slot is a composite, not a blit" section
was hunting through `texture.pak` for by shape correlation and never found. It
was never a search problem — the table says which texture each art uses.

### The second pair reads like a damage multiplier, and is not applied

| art | icon | regen | `+0x50` / `+0x54` |
|---|---|---|---|
| 1002 | `GUI_MOVE_ATTACKE` | 10 + 6/lvl | **0.80 + 0.05** |
| 1001 | `GUI_MOVE_HARDHIT` | 5 + 3/lvl | **1.80 + 0.20** |
| 1000 | `GUI_MOVE_RUNDUM` | 5 + 3/lvl | 0.80 + 0.10 |
| 1022 | `GUI_MOVE_CHANGELING_DAY` | 18 + 12/lvl | **24.00 + 6.00** |

For the attack moves that is exactly the shape a damage multiplier should have,
and the ordering is right: a hard hit lands at 1.8× where a quick swing lands
at 0.75×. **But the same field on a shapeshift art reads 24 seconds**, which is
a duration and not a multiplier at all.

So the field is **polymorphic and its reading is not recovered.** The port
exposes it — `CombatArts.effect()` — and *nothing applies it*. Deciding which
arts multiply damage would be inventing balance, and the wrong guess would be
invisible: every number involved is plausible.

> The next question in this area is where `sub_81FAC30` takes an art into the
> damage it computes. Row 1036 already noted that what the weapon-slot flag
> selects appears nowhere in it.
