# ComfyUI img2img + Canny 控制工作流包

同一套工作流骨架，两种用法。骨架只有一件事：latent 与 Canny 双路约束，先锁住构图和结构，再让提示词决定光、材质和氛围。

## 用法一：参考照片氛围重绘（本包主打）

文件：`atmosphere_photo_img2img_controlnet.ui.json`（拖进 ComfyUI）或 `.api.json`（脚本用）。

- 输入：你自己的照片、实景参考图或已有效果图（版权自负，别拿别人的图冒充原创）。
- 参数关键：1536×1112 直接生成，denoise 0.54 起步，ControlNet strength 0.9，steps 40，cfg 5.5。
- 效果：构图、建筑、树位尽量锁住，提示词只换光线氛围。黄昏、雨后清晨、蓝调傍晚、秋日、冬日，一段提示词一种光。
- 蓝调傍晚这类大光比变化可以把 denoise 提到 0.64；超过 0.6 后要检查建筑本体、陈设和细部有没有被改掉。
- 8GB 显卡可以跑，但 1536×1112 单张会比较慢；显存不足时优先降到 1280×928，不要把 denoise 拉高硬凑。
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
| 照片重绘：黄昏 | 1536×1112 | 0.08/0.32 | 0.90 | 0.54 | 40/5.5 | 64001 |
| 照片重绘：雨后 | 1536×1112 | 0.08/0.32 | 0.90 | 0.50 | 40/5.5 | 64002 |
| 照片重绘：蓝调 | 1536×1112 | 0.08/0.32 | 0.90 | 0.64 | 40/5.5 | 64003 |
| 色块真实化 | 1152×768 | 0.08/0.32 | 0.82 | 0.82 | 34/6.5 | 42001 |

sampler dpmpp_2m，scheduler karras。网页展示图在单次生成结果基础上统一做了 Real-ESRGAN x4plus 超分并缩回 2560×1856；没有局部修图、叠图或手动改设计。

## 许可与边界

- 工作流 JSON、色块示例输入图按 CC BY 4.0 分享，需保留署名"三橫王"与来源链接。
- 网页演示用的摄影输入图来自 gooood 专业项目摄影（已在页面标注项目与事务所），仅作方法演示，不随本包分发；请勿下载后冒充原创或商用。
- 你用自己的图生成的输出，使用权归你。
