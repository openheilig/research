# engine — how the retail engine behaves

**Purpose:** How the retail engine behaves: recovered formulas, what the port is built on,
and the oracles tried against it.

Not file formats but behaviour: what the shipped binary is built from, and
what its rules actually compute.

| Document | What |
|---|---|
| [tech-stack.md](tech-stack.md) | What the Linux port is made of, measured from the binary rather than from documentation — 615 dynamic imports, what LGP swapped in for the Windows middleware, and the class information that survived stripping. |
| [combat-formulas.md](combat-formulas.md) | Prerelease and Linux retail hit rules, ratings, damage, life, XP and regeneration. Resistance and elemental samples remain open. |
| [decompilation-coverage.md](decompilation-coverage.md) | How much of the retail binary has a recovered identity (17.6% of callables), which recovery routes are exhausted and which are open, and what a name must survive to count. |
| [granny-runtime-oracle.md](granny-runtime-oracle.md) | The attempt to check our `.GRN` decode against RAD's own converter, and the null dereference that ended it. A negative result with a control. |
| [decompilation-corpus.md](decompilation-corpus.md) | Eight builds, 74,592 original owners, 1,044 null bodies and 38 warnings. Later supplements and effective source are separate from the original audit. |
| [Underworld Quest 32](../formats/script-bytecode.md#underworld-quest-32) | What the Dwarf tree declares, which native owners interpret it and where the mounted fixture stops. |

`combat-formulas.md` is also where the project's most interesting negative
result lives: a clamp that exists in the code and is absent from retail
behaviour.

## Related

This describes the **retail** engine. The reimplementation that consumes these
findings is the [engine](https://github.com/openheilig/engine) repo — same word, different thing.
