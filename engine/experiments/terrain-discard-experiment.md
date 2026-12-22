# Terrain exact-zero discard experiment

**Decision: keep the current blended shader.** Exact-zero discard preserved
the output of four matched Vulkan replays but did not show a repeatable
timing improvement. This is post-milestone research, not a 0.0.1 requirement.

## Setup

Engine checkout `9a06cc4` (local exporter-removal commit; the [public baseline floor shader](https://github.com/openheilig/engine/blob/8cfa2fc4b9cc93a5f3313038ed441d8dc4aa504d/shaders/floor_canvas.gdshader) was unchanged), a pre-4.8 Godot build using Forward+/Vulkan on an AMD Radeon 890M (RADV), through XWayland. The captured FloorCanvas and presented targets were both 3456×2160. The variant changed only the isolated floor fragment shader: after choosing effective coverage (mask replaces art alpha when present), discard fragments whose sampled coverage equals zero. Linear filtering and `blend_mix` stayed enabled. RenderDoc replay confirmed the discard instruction in the variant SPIR-V and not in the baseline.

The capture probe tagged each frame with its displayed compositor generation, checked that the ID stayed the same across capture, and distinguished publication frames from frames retaining an existing generation. Publication is when a finished generation becomes visible, not all the frames that built it. Summed RenderDoc per-draw GPU durations cover only the identified terrain shader draws. They exclude CPU generation work and are not directly comparable to live whole-viewport timing.

## Captured terrain draw durations

| Capture tick | Generation state | Baseline | Discard | Terrain indices, baseline / discard |
|---|---|---:|---:|---:|
| 60 | Settled | 1.052 ms | 1.005 ms | 10,032 / 10,032 |
| 135 | Retained | 0.828 ms | 0.830 ms | 10,242 / 10,242 |
| 136 | Published | 0.824 ms | 0.798 ms | 9,870 / 9,870 |
| 137 | Published | 0.876 ms | 0.843 ms | 10,326 / 10,164 |
| 138 | Retained | 0.762 ms | 0.765 ms | 10,326 / 10,164 |

Ticks 137 and 138 shared a generation within each arm. The two arms were separate runs paired by tick and publication state, not identical GPU workloads. Matching index counts on three rows do not establish identical draw inputs. Three samples were faster and two were slightly slower; no performance gain is established.

## Wayland viewport baseline

Before the RenderDoc captures, two live runs on the same checkout and GPU
measured whole-viewport GPU time with Godot's render timestamps. X11 failed to
start, so Godot fell back to Wayland; the FloorCanvas target was 2880×1800,
not the requested window size. Walking samples start at the first cell change.

| Scenario | Samples per run | FloorCanvas GPU p50 / p95 | Root viewport GPU p50 / p95 | Wall frame p50 / p95 |
|---|---:|---:|---:|---:|
| Settled chapel | 120 | 1.03–1.07 / 1.24 ms | 1.74–1.75 / 1.80–1.81 ms | 9.03–10.31 / 10.81–12.67 ms |
| Chapel walk | 376–377 | 0.99–1.03 / 1.30–1.32 ms | 1.62–1.63 / 1.75 ms | 15.65–15.96 / 20.65–21.11 ms |

Ranges span the two runs. These figures cover the whole FloorCanvas viewport,
not only terrain draws, and use a different presentation path from the
XWayland captures. They are not comparable with the per-draw table above. The
GPU query can also report a frame after the CPU-side generation tag, so it
can't attribute GPU time to an individual compositor rebuild.

## Fidelity

A side-by-side synthetic fixture fed both shaders identical input in one process. It produced byte-identical RGBA at 128×96, 256×192 and 384×288, with both masked and unmasked draws and with transparent, fractional and opaque coverage. The inputs included linearly filtered edges, repeated UVs, and drawing over a partially transparent background.

The initial live FloorCanvas and presented captures were not byte-identical.
Those runs did not lock scene state across arms, so the differences cannot
be attributed to discard. The matched replay below controls that variable.

## Follow-up: identical draw inputs and frame state

RenderDoc replayed the same four baseline Vulkan captures on the Radeon 890M
with only the terrain fragment shader replaced. Within each capture, both
arms used the same recorded commands, geometry, textures, and compositor
generation. The replay verified that the replacement contained discard and
the original did not. Each arm had six recorded timing samples per capture,
with alternating arm order and a warmup counter read before each sample.

| Capture tick | Generation state | Baseline median | Discard median |
|---|---|---:|---:|
| 60 | Settled | 1.049 ms | 1.057 ms |
| 136 | Published | 0.817 ms | 0.819 ms |
| 137 | Published | 0.800 ms | 0.808 ms |
| 138 | Retained | 0.770 ms | 0.769 ms |

FloorCanvas RGBA and presented-image hashes matched between arms for all four
captures and matched again after removing the replacement. This establishes
equivalence for these recorded frames on this backend, not for untested
scenes or devices. The summed terrain-draw GPU durations did not show a
repeatable improvement. They do not measure CPU rebuilds or end-to-end frame
time. Keep discard out of the production renderer on this evidence.

## What this rules out for [Research #2](https://github.com/openheilig/research/issues/2)

The shader experiment tested transparent fragments, **not** early depth
ordering. Reordering overlapping translucent sprites can change the visible
result. A candidate needs identical draw inputs, a full-frame comparison
and a repeatable timing gain before replacing the current painter order.

The Godot 4.8 Linux package also sampled 360 live frames after 120 warmup
frames at 1024×768 (Forward+, Vulkan, RTX 5070 Ti Laptop, Xvfb, Dummy audio,
fresh application caches, no fixed FPS). Wall time was 26.91 ms median,
33.78 ms p95, 39.93 ms p99 and 44.12 ms maximum. Floor synchronization
took 5.09 ms p95. The measured rig mesh decode and surface submission
counters were both zero throughout the window. That gives no evidence for
parallel mesh loading as a fix for this slowdown. It says nothing about
pose evaluation, SIMD throughput or the cost of loading a new sector.

The live click selected ground rather than the novice. This is a walking
sample, not a timed quest run, a GPU profile or a comparison with another
engine. It misses the frame budget and does not justify changing resolution,
lighting or asset readers to meet it.
