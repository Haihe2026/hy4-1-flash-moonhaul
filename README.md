# Moonhaul · The tug that towed the moon

![A red tug tows a crescent through the harbor. The line falls away, the moon rises and the windows light up.](preview.gif)

[Watch the eight-second film](demo.mp4) · [中文说明](README.zh-CN.md) · [Try the animation prompts](prompts.md)

## Catch the instant the rope goes slack

Download this repository with **Code → Download ZIP**, extract it, and open [index.html](index.html) in a modern browser. It runs offline with no libraries, account, build step or model weights. The film is silent. If your device prefers reduced motion, press **Play**.

1. Choose **Tow** to see the two attachment points. The moon moves with the tug.
2. Choose **Cast off** at 3.00 s. Advance with the slider’s right arrow. The rope drops toward the water as its free end returns to the stern.
3. Choose **Moonrise** at 7.25 s. Look for the lights along the shore and the broken gold trail below the moon.

**Save SVG** gives you an editable still. **Save PNG** exports the same composition at 1920 × 1080. The included MP4 has 192 frames at 24 fps. The GIF is a shorter download at 10 fps.

### Make your own crossing

Search for `function draw(i)` in the file. Try halving the 228-unit lift and scrubbing backwards. Each pose is calculated from the frame number. The tow hook is rotated into world coordinates before drawing the curve, so the rope follows the hull as it rocks. The hull also feeds a flipped, clipped reflection, with strips of open water between the bands.

### Make a before-and-after image

Open [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=moonhaul&utm_campaign=before-after-studio&utm_content=before-after-studio). Pick [before.png](before.png) and [after.png](after.png). Choose **Side by side**, open **Adjust individual images** and check **Show whole image** to keep both frames visible. Export the comparison as PNG. You can substitute any two of your own stills. Animation and vector editing stay in the local file.

### Model context and credits

Tencent highlights SVG drawing and 2D animation in the [Hy4.1 flash model card](https://huggingface.co/tencent/Hy4.1-flash). The [INT4 weights](https://huggingface.co/tencent/Hy4.1-flash-INT4) belong to the same release. See [Tencent's repository](https://github.com/Tencent-Hunyuan/Hy4.1-flash) for runtime requirements.

Teruns drew this scene in code and rendered the previews locally. No model was called. The prompts are exercises for a separate model session, with no claim of tested model output. Access and charges depend on your provider. The [MIT license](LICENSE) covers the original files here. Tencent's weights have their [own license](https://huggingface.co/tencent/Hy4.1-flash/blob/main/LICENSE).
