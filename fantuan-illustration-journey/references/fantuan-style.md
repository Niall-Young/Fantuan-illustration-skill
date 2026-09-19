# 小饭团视觉语言与纯提示词模板

## 风格目标

干净、克制的极简手绘涂鸦。简单黑色线条、圆润形状、稀疏细节和温暖手作感；不要求重笔、干笔、轮廓加重、特定笔压或线宽数值。

- 16:9 不透明白底，允许最多 1 像素取整误差；无渐变、3D、真实材质、厚重阴影、文字、标志或水印。
- 黑白为主，仅极少粉彩；角色靠中央或偏下，简单水平基线，大量留白，像随手画在笔记本里的小场景。
- 不固定角色占比数值，不要求角色轮廓比道具粗；检查整体视觉重量是否轻巧，轮廓是否厚重、破碎或密集复描。
- 手绘感来自简洁自然的形状与线条，不以干笔缺口或笔压变化作为通过条件。较均匀的简洁线条不自动失败。
- 每张表达一个意图，由小饭团完成动作或承担情绪；不做流程图、节点链或比较卡片。

## 单张生图模板

以下是用户原提示词，画布已改为 16:9。首轮逐字使用，只替换花括号内的场景文字；保留其余文字、段落与花括号。不附加角色段、笔触段、解剖补丁、文章分析或验收表。文字角色规范只用于验收。

```text
Wide 16:9 banner canvas, pure white background.

A cute minimalist hand-drawn doodle illustration of a small onigiri mascot.
The character is drawn with simple black ink outlines, clean sketchy strokes, rounded shapes, and a warm handmade feeling.

The onigiri has a simple kawaii face, tiny eyes, small mouth, soft blush cheeks, and a black nori patch.
The character should feel slightly clumsy, innocent, and lovable.

Add simple surrounding objects related to the scene:
{坐在地上画画，周围都是画稿铺在地上}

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

## 调用与重试

每次内置 Image Gen 调用参数必须只有 `prompt`，同时省略 `referenced_image_paths` 与 `num_last_images_to_include`，不传空数组。生成者不查看历史图片或风格参考。

每槽最多三次。只有确证失败后才针对该问题修改文字重新生成；保存每次完整提示词与真实调用记录，不堆叠补丁，不将失败图传回工具。基准三次失败时停止依赖该基准的文章配图并交付失败证据。

用户明确提供风格对照图时，只允许隔离的视觉验收者查看；它不得执行生成或把图传给生成者。对照只用于审核线条克制程度、轮廓重量、角色占比与留白，不把参考图比例当成输出比例。生成者只接收确证问题的文字反馈。内部通过不等于用户审美认可，少量样本不证明稳定性。
