# Terrain exact-zero discard experiment

**Decision: keep the current blended shader.** The controlled fixture matched byte for byte, but the live captures did not establish equivalent output or a repeatable speedup. This is post-milestone research, not a 0.0.1 requirement.

## Setup

Engine checkout `2a0de82` (local exporter-removal commit; the [public baseline floor shader](https://github.com/openheilig/engine/blob/ff4feced2752d0f63c2a06b38ad2a5828d044ee6/shaders/floor_canvas.gdshader) was unchanged), Godot 4.7.2 Forward+/Vulkan on an AMD Radeon 890M (RADV), through XWayland. The captured FloorCanvas and presented targets were both 3456×2160. The variant changed only the isolated floor fragment shader: after choosing effective coverage (mask replaces art alpha when present), discard fragments whose sampled coverage equals zero. Linear filtering and `blend_mix` stayed enabled. RenderDoc replay confirmed the discard instruction in the variant SPIR-V and not in the baseline.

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

## Fidelity

A side-by-side synthetic fixture fed both shaders identical input in one process. It produced byte-identical RGBA at 128×96, 256×192 and 384×288, with both masked and unmasked draws and with transparent, fractional and opaque coverage. The inputs included linearly filtered edges, repeated UVs, and drawing over a partially transparent background.

The live FloorCanvas and presented captures were not byte-identical. The live scene state was not locked across arms, so those differences cannot be attributed to discard, and the synthetic fixture does not establish live fidelity. A follow-up should hold the draw inputs and frame state fixed, then require exact compositor and presented output before testing for a repeatable timing improvement.
