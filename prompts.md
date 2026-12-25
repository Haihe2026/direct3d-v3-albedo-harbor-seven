# A reference that survives relighting · 换光仍能辨认的涂装

Direct3D-V3 uses an image for this task. Use these briefs to draw or prepare an RGB reference. The text itself is for art direction. The offline example needs no additional model.

### Dockyard daylight

One compact harbor tug, front port three-quarter view, orthographic camera slightly above the deck. Show the entire keel and mast against a transparent background. Vermilion hull with a narrow warm white stripe, dark rubber tires, cream wheelhouse with three blue panes along the side, teal roof, four ivory bands on the rescue ring. Raise a single ivory numeral 7 on the red stack. Broad overcast illumination. Keep occlusion shallow and windows free of scenery. Exclude water, sky, smoke, flares, lettering elsewhere and cast shadows.

### Night watch · alternate paint plan

Keep the outline, proportions and every fitting identical. Deep ultramarine hull, saffron gunwale, bone-white cabin, copper stack with a navy seven. Reserve high contrast for the ring and the numeral. Paint no specular streaks into the hull. Compare under a warm key and a cool key. The stripe should stay the same width where it rounds the bow.

### 独立实验

固定略高的左前方机位，整船含龙骨、桅顶入画。朱红船壳绕一圈米色细线，轮胎深灰，乳白驾驶舱、蓝窗、青顶，救生圈分布四段白带。红烟囱上保留凸起的米白数字 7。透明背景、漫射光，不画海面、烟雾、光晕和投影。另试深蓝船壳、金黄舷缘和铜烟囱，保持轮廓不动。检查船首细线是否等宽，换光后窗圈上有无固定亮斑。

### Optional upstream test

Follow the [model card](https://huggingface.co/wushuang98/Direct3D-V3-1.1#optional-albedo-texture) and [official installation guide](https://github.com/DreamTechAI/Direct3D-V3). A separate, compatible GPU environment, weights and albedo dependencies are required. Check the individual licenses, including nvdiffrast. No upstream execution is included or claimed here.

- Export a Clay cutout and an Albedo cutout at one angle. Use the clay image as the geometry reference and the aligned color image as the texture reference. With the upstream CLI the relevant options are `--image clay.png --texture --texture-image color.png` after renaming the files.
- Inspect the generated GLB under neutral light. Rotate to the far side to check the tire edges, stripe and ring. A single view leaves the hidden side uncertain. Compare base colors before judging reflections.

在另行配置的上游环境中使用同机位的素模与基础色透明图，分别供几何与颜色参考。单视角看不到背面，重点复查遮挡处的颜色、细线和救生圈。以上是试验建议，本仓库未验证上游推理效果。
