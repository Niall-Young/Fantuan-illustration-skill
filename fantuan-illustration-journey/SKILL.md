---
name: fantuan-illustration-journey
description: "为用户提供的文章链接、文件或正文制作小饭团插图：读取文章、确定正文配图位置、生成图片并交付插入指南。适用于给文章配图、制作小饭团插画等请求。"
---

# 小饭团的奇妙之旅

为文章选定需要插图的位置，再按下方模板逐张生图。文章可由用户以链接、文件或正文提供；按其实际来源读取完整正文，不绑定特定平台。

## 工作流程

1. **找到文章**：从用户提供的链接、文件或正文定位文章；如果给的是链接，读取链接指向的实际正文。
2. **查看文章**：通读正文，理解段落顺序和主要内容。
3. **确定配图位置**：选出有助于表达正文内容的位置，为每张图记下准确的插入锚点（标题或原文句子）和一句具体画面描述。配图数量按文章需要决定。
4. **开始生图**：每张图只把画面描述替换到下方模板的 `「内容」` 处，调用图像生成工具。不要改动模板其他文字，也不要在模板前后添加角色设定、画风说明或修正语句。生成后确认工具返回了可用图片文件。

将生成的图片放入本次文章的 `images/` 目录，写一份 `guide.md`，逐张列出图片路径、准确的正文插入锚点、画面描述和 alt text。向用户交付图片和指南；不自行修改或发布原文章。

## 唯一生图提示词

以下文本原样使用，仅替换 `「内容」`：

```text
Wide 16:9 banner canvas, pure white background.

A cute minimalist hand-drawn doodle illustration of a small onigiri mascot.
The character is drawn with simple, solid black ink outlines, rounded shapes, and a warm handmade feeling. Draw the onigiri's rounded triangular outer contour in one continuous, confident freehand stroke of medium weight. Let its ink line vary gently in pressure while staying solid throughout; any slight imperfection belongs only at the stroke's start and end. Keep the surrounding objects in finer, lighter ink lines.

The onigiri has a simple kawaii face, tiny eyes, small mouth, soft blush cheeks, and a black nori patch.
The character should feel slightly clumsy, innocent, and lovable.

Add simple surrounding objects related to the scene:
{「内容」}

Composition:

- Keep the character near the center or lower area of the canvas.
- Maintain a lot of empty white space.
- Use a simple horizontal baseline.
- Elements should feel loosely arranged like a casual notebook doodle.

Style:

- Minimal black line art
- Hand-drawn sketch style
- Simple doodle illustration
- Clean white background
- Sparse details
- No gradients
- No 3D rendering
- No realistic texture
- No heavy shadows
- No text
- No logo
- No watermark

Color:
Mostly black and white line drawing, with only tiny pastel accents when needed (such as blush, tears, or flower).
```
