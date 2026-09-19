---
name: fantuan-illustration-journey
description: "为用户提供的文章链接、文件或正文制作小饭团插图：读取文章、确定正文配图位置、生成图片并交付插入指南。适用于给文章配图、制作小饭团插画等请求。"
---

# 小饭团的奇妙之旅

为文章选定需要插图的位置，再按下方模板逐张生图。文章可由用户以链接、文件或正文提供；按其实际来源读取完整正文，不绑定特定平台。小饭团的形象与线条以[用户提供的三视图](assets/mascot-three-views.png)为准。

## 工作流程

1. **找到文章**：从用户提供的链接、文件或正文定位文章；如果给的是链接，读取链接指向的实际正文。
2. **查看文章**：通读正文，理解段落顺序和主要内容。
3. **确定配图位置**：选出有助于表达正文内容的位置，为每张图记下准确的插入锚点（标题或原文句子）和一句具体画面描述。配图数量按文章需要决定。
4. **开始生图**：每张图只把画面描述替换到下方模板的 `「内容」` 处，同时把 `assets/mascot-three-views.png` 的绝对路径放入图像生成工具的 `referenced_image_paths`。不要改动模板其他文字，也不要在模板前后添加角色设定或画风补丁。生成后确认工具返回了可用图片文件；候选图先留在临时位置，不直接放入交付目录。
5. **独立视觉检查**：每张候选图及每次修图或重生成图都交给一个只负责检查的 sub agent。在 Codex 中用 `spawn_agent` 指定 `model: gpt-5.6-luna`、`reasoning_effort: medium` 和 `fork_turns: none`，在任务中明确提供实际图片绝对路径、三视图绝对路径、该图的场景描述及下方返回协议。检查员须实际打开图片与三视图，并放大手、脚、身体边缘和道具接触处；不能凭文件名、生成提示词、先前通过记录或缩略图判断；不得修图。主 agent 负责后续修图、重生、计数和交付。
6. **单张处理**：检查员按下方协议返回结论。首张候选失败后，每个槽位最多再尝试 3 轮局部重修或重新生成；每一轮只产生一张新候选并再次检查。局部问题且能保留其他画面时，编辑当前失败图并附三视图；问题较大或局部修复不可靠时，用原模板与三视图重新生成，不把失败图作为参考。检查结论为“无法确定”时，先针对疑点要求复核；仍无法确定则按未通过处理。只有通过图才能进入交付目录。
7. **整批处理**：一批中所有槽位完成各自的检查和最多 3 轮重试后，只要有一张通过，就保留通过图并停止整批重生；失败槽位不交付，说明缺失位置和原因。如果整批没有一张通过，按原模板和三视图独立重生所有计划槽位；初始批次之外最多再生成 3 批，每批的单张图仍可各重试最多 3 轮。任一新批次出现通过图就停止整批重生。额外 3 批后仍全部未通过，则停止并明确报错，不交付坏图。

## 检查员返回协议

先按画面左右侧逐一追踪两只手和两只脚，而不是只报总数：每个可见肢体都要指出身体上的起点、连续轮廓、末端、与道具的接触或遮挡边界。再沿身体外缘、海苔边缘和道具边缘寻找所有有自由端、弯折或圆端的肢体状线条，逐条归属为手、脚、道具或明确的装饰笔触。若一侧已有完整手臂，附近又出现无法明确归属的手臂状分叉、突起或悬空线，即使可见圆手数量仍是两只，也不能通过。手脚还须符合三视图的短圆比例、连接位置与动作：不能把离身体过远、接在海苔上、穿过道具、或与动作不相接的形状硬解释成肢体。

遮挡只适用于真正不可见的部分，须指出遮挡物、进入遮挡的边界以及合理的延续方向；不能用假设的遮挡解释已经画出的多余线条。检查员每次返回 `通过`、`失败` 或 `无法确定`，并分别列出左右手、左右脚的起点和末端、每条可疑肢体状线条的归属、遮挡证据、与道具的接触及具体问题位置。任何无法排除额外肢体或错误连接的可见痕迹都不得标为 `通过`；看不清时先放大复核，仍不清楚则报 `无法确定`。失败时建议局部重修或重新生成。检查员只检查，不修改图片或替主 agent 接受候选。

将通过检查的图片放入本次文章的 `images/` 目录，写一份 `guide.md`，只为通过图片逐张列出图片路径、准确的正文插入锚点、画面描述和 alt text。保留原计划的槽位编号，不因某张失败而重新编号。向用户交付通过的图片和指南，并说明未通过的槽位；不自行修改或发布原文章。

## 参考图与生图提示词

每次使用本 Skill 自带的三视图作为唯一角色参考图；它展示的是同一个角色的不同视角。向内置 Image Gen 传 `prompt` 和 `referenced_image_paths: [三视图的绝对路径]`，不传 `num_last_images_to_include`。以下文本原样使用，仅替换 `「内容」`：

```text
Wide 16:9 banner canvas. The entire canvas is solid opaque white; black appears only in the drawn ink marks, never as a background or large filled area except the mascot's nori patch.

Use the attached Front/Side/Back sheet as the authoritative visual reference for this one onigiri mascot. Preserve the mascot's shape, proportions, face, nori patch, short rounded arms and feet, soft blush, and characteristic black hand-drawn ink lines. This is one character shown from three angles; create exactly one mascot in a natural pose for the new scene. Do not reproduce the three-view layout or the words Front, Side, Back.

Scene:
{「内容」}

This is a small inline illustration for an article, not a large hero image. Keep the mascot and all scene objects together as a small vignette near the lower center. The mascot is about one quarter to one third of the canvas height; even scattered objects stay close to it. Leave broad uninterrupted white space above and on both sides. Use a short horizontal baseline and only the objects needed to show the action.

Draw surrounding objects and the baseline with finer, lighter black ink lines than the mascot's outer contour. Keep the reference's slightly dry hand-drawn stroke character in these lighter lines: natural pressure variation, subtly rough edges, and occasional imperfect joins, while each stroke remains mostly continuous. Avoid thick prop contours, smooth vector-like outlines, and crayon-like holes or grain.

Keep the mascot's soft blush. The only colored pixels allowed are the mascot's pink cheeks unless the scene description explicitly names a colored focal element. If it does, color only that one small element with a clear, bright accent (for example, vivid red for an explicitly requested red flower). Never invent a colored accent. All surrounding elements remain uncolored black ink on white. No gradients, 3D rendering, realistic texture, heavy shadows, text, logos, or watermark.
```
