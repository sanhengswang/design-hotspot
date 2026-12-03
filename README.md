# DESIGN HOTSPOT · 环境设计 AI 效果图方法工具

一组面向景观、环艺与建筑表现图的免费中文工具。重点不是“让 AI 重新设计”，而是用控制图和提示词约束，把已有方案更稳定地真实化。

**在线入口：** https://sanhengswang.github.io/design-hotspot/

![AI效果图排错器](assets/ai-render-fixer-og.png)

## 免费工具

| 工具 | 入口 | 适合什么时候用 |
| --- | --- | --- |
| AI效果图排错器 | https://sanhengswang.github.io/design-hotspot/ai-render-fixer/ | 已经有 SU / Rhino / Blender / 照片控制图，但 AI 出图漂移、塑料感、乱加场景 |
| ComfyUI色块控制图工作流 | https://sanhengswang.github.io/design-hotspot/comfyui-water-workflow/ | 想直接下载并运行已实测的 SDXL img2img + Canny ControlNet 工作流 |
| SU白模控制图指南 | https://sanhengswang.github.io/design-hotspot/control-image-guide/ | 想理解“控制图 + 分轮修改”的完整流程 |
| 图纸排版六项自检 | https://sanhengswang.github.io/design-hotspot/drawing-layout-checklist/ | 输出图纸前快速检查主题、视觉锚点、阅读路径和图面秩序 |

这些工具都在浏览器本地运行：**免登录、不上传图纸、不依赖服务器**。

## 可下载的 ComfyUI 工作流

`comfyui-water-workflow/` 提供一套原创滨水展亭色块控制图工作流：UI JSON、API JSON、示例输入图和嵌入工作流的 PNG。它使用 SDXL img2img + Canny ControlNet，已在本地 ComfyUI 实测导入并执行成功。适合想把“控制图约束”直接跑起来的人。

## AI效果图排错器能做什么

它有两条路径：

1. **从零生成一版控制图提示词**
   选择图面类型、控制图状态、材质方向、光线氛围和重点目标，生成一段可复制的初版提示词。

2. **按翻车症状生成修复约束**
   例如 AI 改屋顶、台阶消失、水面乱加、材质塑料感、人物抢戏、场景变旅游区等。工具会把症状转成一小段可以追加到原提示词后的约束，而不是整段重写。

## 一个最小使用流程

1. 从 SU / Rhino / Blender 导出一张视角确定的控制图。
2. 先用工具生成“初版提示词”，明确告诉 AI：这是图像编辑，不是重新设计。
3. 第一轮只让材质、光影、植物和氛围真实化。
4. 如果出现问题，不要整段重写提示词；选择对应症状，只追加一轮修复约束。
5. 每轮只改一个重点，避免多轮之后空间关系漂移。

## 示例：控制图初版提示词骨架

```text
请基于输入控制图进行图像编辑，而不是重新设计。严格保留原图的视角、构图、空间比例、建筑轮廓、台阶、平台、构筑物位置与主要边界，不改变设计本身。

在原有空间结构基础上真实化材质、光影、植物和环境氛围。材质以浅色石材、木质平台和自然水景为主，表现清晨柔和侧光，氛围安静、清爽、适合景观方案表达。

重点保证：水面边界自然但位置不移动；台阶与平台关系清楚；植物丰富但不遮挡主要通行路径；人物只作为尺度参照，数量少且不占视觉中心。

避免：改变建筑轮廓、增加未出现的桥梁或大型建筑、把场地变成旅游景区宣传照、过度饱和、塑料质感、人物过多、植物遮挡主体空间。

如果无法确认某个构件，请保持控制图原样，不要自行补完。
```

这只是一个通用骨架。实际使用时仍应根据具体场景删减，不要把它当万能咒语。

## 为什么强调“控制图”

很多 AI 效果图失败并不是因为提示词不够华丽，而是因为模型不知道哪些东西不能改。控制图负责锁定空间，提示词负责告诉模型可以编辑什么、不能编辑什么。

这个仓库里的方法更偏向：

- 先保结构，再修材质
- 先修一个大问题，再修小细节
- 用短约束逐轮修正，而不是每次重写一长段
- 把“不要改设计”写成明确约束，而不是默认 AI 会理解

## 作者与相关作品

- 根入口：https://sanhengswang.github.io/
- 岩头村环境设计作品站：https://sanhengswang.github.io/wanggongzi/
- 设计热点工具站：https://sanhengswang.github.io/design-hotspot/

## English summary

DESIGN HOTSPOT is a small collection of free Chinese-language browser tools for landscape, environmental and architectural rendering workflows. The main tool, AI Render Fixer, helps users generate controlled first prompts for image-to-image rendering and then produce concise repair constraints when the output drifts from the original design. The tools are free, no-login, and browser-local.

Main tool: https://sanhengswang.github.io/design-hotspot/ai-render-fixer/

## 版权与边界

页面中的方法说明和工具文案为原创整理，不使用客户项目图纸。设计热点内容链接到原始媒体页面，版权归原作者所有。工具不提供代做服务，也不承诺任何 AI 平台必然生成相同结果。
