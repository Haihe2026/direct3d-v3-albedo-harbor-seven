# 七号拖船

![黄昏港口的素模转向，船首的红色一路延伸至船尾，探照灯亮起](preview.gif)

[8 秒无声短片](demo.mp4) · [素模](before.png) · [彩绘](after.png) · [English](README.md)

盯住第一只轮胎下面的倒影。水面先染红，驾驶舱的蓝玻璃才出现。烟囱上凸起的数字 7 从第一帧就在，可以试试能多早找到它。

### 固定角度看颜色

1. 下载仓库 ZIP，解压后用现代浏览器打开 **index.html**。演示离线运行。系统开启减少动态效果时，按 Play 开始。较慢的设备可直接看每秒 24 帧的 MP4。
2. 拖动小船挑一个角度。依次按 **Clay、Cutout**，再按 **Paint、Cutout**，中间保持机位。两张透明底 PNG 都包含水下船底。
3. 按 **Albedo、Frame PNG**，保存不带场景光影的基础色图。观察舷窗的黄铜圈，反光消失，涂色边界仍在。
4. **Boat GLB** 导出原始姿态的彩绘船体。用支持 COLOR_0 的查看器读线性顶点色。模型包含彼此相交的独立零件，适合渲染。港口、烟气、动画与倒影在网页中绘制。

### 用自己的照片做对照

保存[首帧](before.png)与[末帧](after.png)，进入 [Teruns 双图工作室](https://teruns.com/before-after-studio?utm_source=github&utm_medium=harbor_seven&utm_campaign=before-after-studio&utm_content=before-after-studio)，依次换图，选 Side by side，调整为完整显示。也可以同一角度拍下自己的模型上底漆和完成涂装的样子，导出一张修复记录。工作室负责双图对照，三维操作在离线页面完成。

[继续试做更多双帧动效](https://github.com/Haihe2026/awesome-ai-motion-examples)

### 基础色与灯光

[Direct3D-V3 1.1](https://huggingface.co/wushuang98/Direct3D-V3-1.1) 于 2026 年 12 月 24 日 UTC 发布可选的[基础色模型](https://huggingface.co/wushuang98/Direct3D-V3-1.1/tree/main/texture_transformers_1024)，可按参考图烘焙 RGB 贴图并写入 GLB。另见[参考图提示词与独立实验](prompts.md)。

这艘船和成片均由原创代码绘制，未运行上游模型。演示的 GLB 用顶点色存储涂装，没有烘焙 UV 贴图。上游模型及依赖各自遵循原许可。本仓库原创文件按 [MIT](LICENSE) 授权。
