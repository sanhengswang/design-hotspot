# ComfyUI img2img + Canny 控制工作流包

同一套工作流骨架，两种用法。骨架只有一件事：latent 与 Canny 双路约束，先锁住构图和结构，再让提示词决定光、材质和氛围。

## 用法一：参考照片氛围重绘（本包主打）

文件：`atmosphere_photo_img2img_controlnet.ui.json`（拖进 ComfyUI）或 `.api.json`（脚本用）。

- 输入：你自己的照片、实景参考图或已有效果图（版权自负，别拿别人的图冒充原创）。
- 默认预设：宽画幅照片 1216×592，denoise 0.68，ControlNet strength 0.82，steps 40，cfg 6.5，seed 74201。
- 效果：构图、建筑主体、柱位、铺装和主要树位尽量锁住，提示词只换光线天气。黄昏、暴雨、蓝调傍晚、秋日、冬日，一段提示词一种光。
- 黄昏默认用 denoise 0.68；暴雨和蓝调傍晚这种大光比变化可到 0.72。超过 0.65 后必须检查植物、人物、铺装、陈设和小构件有没有被 AI 改掉。
- 如果你的输入不是宽画幅，不要直接硬裁成 1216×592；保持宽度约 1216，按原图比例调整 ImageScale 高度。
- 8GB 显卡可以跑，但单张会比较慢；显存不足时优先降低分辨率，不要用更高 denoise 硬凑。
- 如果需要更高展示分辨率，可在生成后用 Real-ESRGAN x4plus 或其他照片超分工具统一超分；不要用局部修图改变设计内容。

## 用法二：色块/白模控制图真实化

文件：`water_pavilion_colorblock_img2img_controlnet.ui.json` / `.api.json`，示例输入 `water_pavilion_colorblock_control.png`。

- 输入：白模截图、体块图或简单色块控制图（蓝色=水，绿色=树，浅色=铺装）。
- 参数关键：denoise 0.8 左右，ControlNet strength 0.82，1152×768。
- 输入越抽象，denoise 越要高；输入越是成品照片，denoise 越要低。这是整个包最重要的一句话。

## 需要的模型（不随包分发，按上游许可自行下载）

- RealVisXL_V4.0.safetensors — https://huggingface.co/SG161222/RealVisXL_V4.0
- sdxl_canny_xinsir.safetensors — https://huggingface.co/xinsir/controlnet-canny-sdxl-1.0
- sdxl_vae_fp16_fix.safetensors — https://huggingface.co/madebyollin/sdxl-vae-fp16-fix

## 复现实例参数

| 模式 | 输入尺寸 | Canny | ControlNet | denoise | steps/cfg | seed |
| --- | --- | --- | --- | --- | --- | --- |
| 照片重绘：黄昏 | 1216×592 | 0.08/0.32 | 0.82 | 0.68 | 40/6.5 | 74201 |
| 照片重绘：暴雨 | 1216×592 | 0.08/0.32 | 0.82 | 0.72 | 40/6.5 | 74202 |
| 照片重绘：蓝调 | 1216×592 | 0.08/0.32 | 0.82 | 0.72 | 40/6.5 | 74203 |
| 色块真实化 | 1152×768 | 0.08/0.32 | 0.82 | 0.82 | 34/6.5 | 42001 |

sampler dpmpp_2m，scheduler karras。网页展示图在 1216×592 单次生成结果基础上统一做了 Real-ESRGAN x4plus 超分并缩回 2432×1184；没有局部修图、叠图或手动改设计。

## 许可与边界

- 工作流 JSON、色块示例输入图按 CC BY 4.0 分享，需保留署名"三橫王"与来源链接。
- 网页演示用的摄影输入图来自 gooood 专业项目摄影（已在页面标注项目、设计方与摄影署名），仅作方法演示，不随本包分发；请勿下载后冒充原创或商用。
- 你用自己的图生成的输出，使用权归你。
