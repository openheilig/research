# Instruments — what to reach for, and what each one cost to learn

**Status:** Standing
**Purpose:** Which instrument to reach for, and the trap each one sets.

Techniques that repaid the time spent building them. The rule that decides
when their output counts is in [discipline.md](discipline.md); this document
is only about the tools themselves.

## Capture the game's own API calls

`apitrace` records every GL call the retail process makes, and it composes
with the harness that drives the game, so a question about *how retail draws
something* can be answered by reading what retail asked the driver to do
rather than by matching pixels. The floor overlay's two-texture blend in
[../formats/world-sectors.md](../formats/world-sectors.md) was settled this
way in one capture.

Two practical limits, both met the hard way:

- **A trace is enormous** — roughly 12 GB for a 100-second run to a landmark.
  Dump it, grep the dump into a small index, and delete the trace. A 562k-line
  index of GL state calls is a few MB and answers most later questions without
  re-running anything.
- **The output path must contain no spaces.** The launcher leaves its runner
  variable unquoted, so a path with a space fails in a way that does not name
  itself.

## Use a real disassembler

Work done with raw `objdump` cost time twice over: once on instruction
desync in the middle of a handler, and once on confusing two adjacent state
calls. A headless IDA run does not desync. Use it for anything longer than a
single basic block, and keep `objdump` for the quick look.

Ghidra is not part of this project's toolchain — the `.rep` projects left in
the workspace are dead.

## Finding the code that reads a field

To locate the consumer of a per-corner field, scan `.text` for **four byte
loads at four consecutive displacements inside one 64-byte window**. The
shape is distinctive enough that it found `+0x18`'s only reader immediately.

This does not work for flag bytes. Their consumer usually copies the byte to
a stack slot first, so a scan for `[reg+disp]` misses the site entirely — look
for the copy, not the test.

## Draw the field

When a census will not separate a field's meaning, render it: one colour per
value, over the world, and look at where it is set. Two `WldxEntry` fields
were settled this way after statistics stalled on both. A distribution hides
spatial structure; a picture of the same data does not.

## Change one shader in a Vulkan replay

Use RenderDoc to isolate a shader change when two live runs cannot hold scene
state fixed. Capture the unchanged renderer and verify the backend in the
capture; discard any capture that silently fell back to another API. Record
the frame and displayed generation at both capture boundaries. A stable
generation tag identifies the displayed content, not the CPU frames that
built it.

1. Identify the draw events by shader and render target. Verify the relevant
   operations in the disassembly rather than relying on draw names.
2. Replay the baseline capture and replace only the target shader with a
   compiled variant that preserves its pipeline interface. Confirm that the
   intended instruction change is active at the selected events. This keeps
   the recorded commands, geometry, textures, and frame state fixed.
3. Compare raw compositor and presented output, including alpha. Remove the
   replacement and verify that replay returns to the original output.
4. Warm up both arms, alternate their order, and repeat the same GPU counter
   queries. Report per-capture medians and keep the sample count and event
   IDs. Summed draw durations are not CPU rebuild or end-to-end frame time.

A matching output on replay qualifies only the captured frames and backend.
If timing differences aren't repeatable, don't claim a speedup. See the
[terrain discard experiment](../engine/experiments/terrain-discard-experiment.md) for a
case that preserved pixels without establishing a performance benefit.

## Related

- [naming-oracle.md](naming-oracle.md) — turning function naming from a
  heuristic into a mechanism.
- [discipline.md](discipline.md) — read before quoting any number these
  instruments produce.

---
Provenance: each entry is a technique this project ran and paid for; the
findings log rows for the roof-cutaway capture, the `+0x18` reader hunt, and
the `+0x1e`/`+0x1f` overlays carry the specific measurements.
