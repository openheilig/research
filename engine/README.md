# engine — how the retail engine behaves

**Purpose:** How the retail engine behaves: recovered formulas, what the port is built on,
and the oracles tried against it.

Not file formats but behaviour: what the shipped binary is built from, and
what its rules actually compute.

| Document | What |
|---|---|
| [tech-stack.md](tech-stack.md) | What the Linux port is made of, measured from the binary rather than from documentation — 615 dynamic imports, what LGP swapped in for the Windows middleware, and the class information that survived stripping. |
| [combat-formulas.md](combat-formulas.md) | One formula recovered end to end and confirmed in two binaries. Offered as the worked example of what the method yields, not as a combat model — the rest of the system is not decoded. |
| [terrain-discard-experiment.md](terrain-discard-experiment.md) | Vulkan capture timings and pixel checks for exact-zero terrain discard. The blended shader stays unchanged. |
| [decompilation-coverage.md](decompilation-coverage.md) | How much of the retail binary has a recovered identity (17.6% of callables), which recovery routes are exhausted and which are open, and what a name must survive to count. |
| [granny-runtime-oracle.md](granny-runtime-oracle.md) | The attempt to check our `.GRN` decode against RAD's own converter, and the null dereference that ended it. A negative result with a control. |
| [decompilation-corpus.md](decompilation-corpus.md) | The machine-readable corpus: every retail build (LGP Linux, Gold 2.28 eng+rus, USA demo, three Armalion builds, sacredserver) fully decompiled under `analysis/decomp/` — 74,592 functions, identity joins, vftable layouts, and the cross-binary class matrix. |

`combat-formulas.md` now covers damage, life, progression and art recovery as
well as the to-hit calculation. The clamp in that calculation is a useful
negative control: its presence in a function did not prove retail used it.

## Related

This describes the **retail** engine. The reimplementation that consumes these
findings is the [engine](https://github.com/openheilig/engine) repo — same word, different thing.
