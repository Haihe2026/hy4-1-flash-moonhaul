# 月牙拖船

![红拖船把一弯月牙拖过小港，缆绳松开，月牙升起，岸边亮灯。](preview.gif)

[八秒无声短片](demo.mp4) · [英文说明](README.md) · [双语提示词](prompts.md)

## 看缆绳松开的那一刻

在 GitHub 选 **Code → Download ZIP**，解压后用浏览器打开 [index.html](index.html)。离线可用，无需安装依赖、账号或模型。如果设备开启减少动态效果，请按 **Play** 播放。

1. **Tow** 回到开场。看月牙和船尾两个挂点如何一起前进。
2. **Cast off** 跳到第 3 秒。选中时间轴后按右方向键逐帧前进。松开的绳头先下垂，再收回船尾。
3. **Moonrise** 跳到 7.25 秒，观察远岸窗灯和月牙下方断续的金色倒影。

**Save SVG** 保存当前帧的可编辑矢量图，**Save PNG** 保存 1920 × 1080 图片。随附的 MP4 共 192 帧，每秒 24 帧。GIF 每秒 10 帧。

## 改一处动作

在源码中找到 `function draw(i)`，将升空距离 228 改为 114，再倒拖时间轴。每个姿态都由帧号直接计算。船尾挂点先跟着船体旋转，再用来画缆绳。船的倒影复用船体图层，经过翻转和条带裁切，露出水纹。

## 在线制作前后对比图

打开 [Teruns 双图对比](https://teruns.com/before-after-studio?utm_source=github&utm_medium=moonhaul&utm_campaign=before-after-studio&utm_content=before-after-studio)，先选 [before.png](before.png)，再选 [after.png](after.png)。选择 **Side by side**，在 **Adjust individual images** 中勾选 **Show whole image** 完整显示图片，导出 PNG。也可换成自己截取的两帧。动画播放和矢量图导出在本地完成。

## 来源与许可

腾讯在 [Hy4.1 flash 模型卡](https://huggingface.co/tencent/Hy4.1-flash)中提到 SVG 绘制和二维动画能力。[INT4 权重](https://huggingface.co/tencent/Hy4.1-flash-INT4)同属此次发布。[官方项目](https://github.com/Tencent-Hunyuan/Hy4.1-flash)提供运行条件。

场景由 Teruns 用代码原创，预览在本地渲染。未调用模型，提示词供另行试验，未验证模型输出。外部服务的使用条件与费用以提供方为准。本仓库原创文件采用 [MIT 许可](LICENSE)，腾讯模型权重适用[单独许可](https://huggingface.co/tencent/Hy4.1-flash/blob/main/LICENSE)。
