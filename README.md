# Harbor Seven

![At sunset a clay tug turns broadside. Color travels from bow to stern, then the searchlight comes on.](preview.gif)

[8-second silent film](demo.mp4) · [Clay](before.png) · [Paint](after.png) · [中文](README.zh-CN.md)

Watch the reflection under the first tire. It turns red before the wheelhouse gets its blue glass. The raised **7** is there from the first frame, even when the whole boat is clay.

### Make a color reference

1. Download the repository ZIP, unzip it and open **index.html** in a modern browser. Everything runs offline. Press Play if reduced motion is on. The MP4 gives smooth 24 fps playback on slower devices.
2. Drag to turn the tug. Choose **Clay → Cutout**, then **Paint → Cutout** without moving the camera. These transparent PNGs include the keel.
3. Choose **Albedo → Frame PNG** for the same angle with just the painted colors. Look at the brass hoops before and after switching off the lighting. Their bright edges disappear. The painted stripes stay.
4. **Boat GLB** saves the original mesh in its rest pose with linear vertex colors. Inspect COLOR_0 in a compatible viewer. The boat has separate, intersecting parts suitable for rendering. The harbor, reflections, smoke and animation belong to the browser scene.

### Try it with two photos

Save [before.png](before.png) and [after.png](after.png). Open [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=harbor_seven&utm_campaign=before-after-studio&utm_content=before-after-studio), replace both photos, choose **Side by side** and fit both pictures. Use your own primer and painted photos taken from the same position for a restoration card. The studio handles the comparison. The offline page handles the 3D rendering.

[More motion studies and two-frame exercises](https://github.com/Haihe2026/awesome-ai-motion-examples)

### Why albedo?

[Direct3D-V3 1.1](https://huggingface.co/wushuang98/Direct3D-V3-1.1) added an optional [albedo checkpoint](https://huggingface.co/wushuang98/Direct3D-V3-1.1/tree/main/texture_transformers_1024) on December 24, 2026 UTC. It can bake an RGB base-color texture into a GLB using an image reference. See [reference briefs and a separate upstream experiment](prompts.md).

This is an independent, hand-coded rendering study. No model ran to make these images. The exported GLB stores colors at vertices and has no baked UV image. The model, inference dependencies and their licenses remain upstream. The original contents here are [MIT licensed](LICENSE).
