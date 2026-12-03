# 滨水展亭色块控制图 img2img + Canny ControlNet 工作流

这是一个原创、可公开使用的 ComfyUI 工作流示例，用简单色块控制图生成结构稳定的景观/建筑效果图。示例场景为自建滨水展亭测试场景，不含客户项目、他人毕设或第三方版权图像。

## 文件怎么用

- `water_pavilion_colorblock_img2img_controlnet.ui.json`：推荐。拖进 ComfyUI，或使用 File → Open 打开。
- `water_pavilion_final_example_with_workflow.png`：也可以直接拖进 ComfyUI；图中已嵌入 workflow/prompt 元数据。
- `water_pavilion_colorblock_img2img_controlnet.api.json`：API 格式，适合脚本或二次开发，不建议普通用户优先使用。
- `water_pavilion_colorblock_control.png`：示例输入图。把图放入 ComfyUI 的 `input` 文件夹，或在 Load Image 节点重新上传。
- `water_pavilion_final_preview.webp`：轻量预览图。

## 需要的模型

工作流不捆绑模型。请按各自许可下载，并放到 ComfyUI 对应目录：

1. `RealVisXL_V4.0.safetensors`  
   模型页：https://huggingface.co/SG161222/RealVisXL_V4.0
2. `sdxl_canny_xinsir.safetensors`  
   上游模型页：https://huggingface.co/xinsir/controlnet-canny-sdxl-1.0  
   文件名可能因下载源不同而不同；如果下拉框里不是这个名字，在 ControlNet Loader 里手动选择对应 Canny 模型。
3. `sdxl_vae_fp16_fix.safetensors`  
   模型页：https://huggingface.co/madebyollin/sdxl-vae-fp16-fix

## 核心参数

| 参数 | 值 | 为什么 |
|---|---:|---|
| 输入尺寸 | 1152 × 768 | 保持示例横向人视画幅 |
| Canny | low 0.08 / high 0.32 | 提取清晰结构线 |
| ControlNet strength | 0.88 | 强约束但保留一点真实化空间 |
| denoise | 0.72 | 能替换材质和环境，又不至于完全重画 |
| steps / cfg | 30 / 6 | 与 RealVisXL 常用写实设置接近 |
| sampler / scheduler | dpmpp_2m / karras | 稳定、常用 |
| seed | 20261205 | 固定复现实例 |

## 这个方法解决什么

纯白模能锁空间，但缺少水和植物等材质语义；简单色块控制图通常更稳。这个工作流适合已经有 SU、Rhino、Blender 或手工色块控制图的人，用它把空间关系传给 AI，同时尽量避免 AI 随意改屋顶、柱阵、平台、水面和汀步。

它不适合直接“读懂”平面图，也不保证一次生成完美照片级结果。正确迭代顺序是先结构，再环境，再植物和人物；每轮只修一个重点。

## 许可与边界

- 工作流 JSON、示例输入图和示例输出图：CC BY 4.0，可自由使用和改编，需保留作者署名“三橫王”和来源链接。
- RealVisXL、xinsir ControlNet、SDXL VAE 等模型不随包分发，需遵守各自上游许可。
- 示例场景为自建测试场景；不要把客户项目、他人毕设、竞赛图纸或未授权素材塞进这个公开示例后再冒充原创。
