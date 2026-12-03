# ComfyUI img2img + Canny 控制工作流包

同一套工作流骨架，两种用法。骨架只做一件事：latent + Canny 双路约束，先锁住构图和结构，再让提示词决定光、材质和氛围。

## 用法一：参考照片氛围重绘（本包主打）

文件：`atmosphere_photo_img2img_controlnet.ui.json`（拖进 ComfyUI）或 `.api.json`（脚本用）。

- 输入：你自己的照片、实景参考图或已有效果图。版权自负，别拿别人的图冒充原创。
- 本版关键修正：Canny 只能锁线条，不懂材料语义。建筑外立面到底是镂空柱廊、玻璃幕墙还是实墙，必须在正负提示词里写清楚。
- 如果立面是开放柱廊，就写 `open-air colonnade, tall structural fins, dark open gaps, not glass`，并把 `glass curtain wall, reflective glazing, sealed windows` 放进负面词。
- 参数关键：宽图示例 1640×800 直接生成；denoise 0.60–0.68 起步；ControlNet strength 0.95–1.0；steps 36；cfg 6.5。
- 不要为了天气更猛就先把 denoise 拉满。先确认屋顶接缝、柱列、镂空部分、铺装边界没有被改，再单变量调整。
- 显存不够时优先降分辨率，不要用高 denoise 硬凑。需要更高展示分辨率时，可生成后用 Real-ESRGAN x4plus 或其他照片超分工具统一超分；不要局部修图改变设计内容。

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
| 照片重绘：黄昏 | 1640×800 | 0.08/0.32 | 0.98 | 0.64 | 36/6.5 | 74201 |
| 照片重绘：暴雨 | 1640×800 | 0.08/0.32 | 1.0 | 0.68 | 36/6.5 | 74202 |
| 照片重绘：蓝调 | 1640×800 | 0.08/0.32 | 1.0 | 0.66 | 36/6.5 | 74203 |
| 色块真实化 | 1152×768 | 0.08/0.32 | 0.82 | 0.82 | 34/6.5 | 42001 |

sampler dpmpp_2m，scheduler karras。网页展示图在单次生成结果基础上统一做 Real-ESRGAN x4plus 超分并缩回网页尺寸；没有局部修图、叠图或手动改设计。

## 许可与边界

- 工作流 JSON、色块示例输入图按 CC BY 4.0 分享，需保留署名“三横王”与来源链接。
- 网页演示用的摄影输入图来自 gooood 专业项目摄影（已在页面标注项目与摄影者），仅作方法演示，不随本包分发；请勿下载后冒充原创或商用。
- 你用自己的图生成的输出，使用权归你。
