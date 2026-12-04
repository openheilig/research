# DLSS neural-render depth experiment

**Result (2026-09-26):** The experimental depth transport worked, but nonzero depth made the rendered output unusable. Keep the stock zero-depth path. This was not a performance or fidelity qualification.

## What was tested

The port rendered hardware depth to an offscreen viewport, packed it into RGB8 at high shader precision, and read it back one frame later. A sequence marker distinguished a completed frame from a partial write. A modified helper decoded the frame to floats and uploaded it to the GPU. A GPU readback verified that the uploaded values made it into the image; that check did not establish that the model interpreted them correctly.

The variants included raw, inverted and remapped depth; a depth-aspect image rather than a color image; matching depth-inversion settings at creation and evaluation; and normalized motion vectors. The motion-vector scale parameters read back as zero, so a separate test normalized the vector field itself.

## What the controls showed

The stock all-zero depth image produced usable output. The tested nonzero depth variants produced a nearly uniform gray image with a white cone. Output from a constant 0.9 depth field and a varying depth field was approximately 99.9% identical. Neither the image format, the inversion settings, nor motion-vector normalization changed that result.

The missing part of the model's input contract was not isolated. Jitter, masks, and companion inputs were hypotheses, not findings. The experiment rules out this particular post-processing depth feed as a shipping path; it does not rule out a supported integration with the full input contract. A follow-up should first show that changing depth while holding all other inputs fixed changes the output as expected.
