# 小饭团视觉语言与纯提示词模板

## 风格目标

像用有笔压的黑色画笔在白纸上画出的简洁小场景：线条明确、有自然起落，局部饱满、局部露白，略不均匀但不凌乱。身体、手脚和道具共享这种笔性；手绘感不应只存在于海苔黑块里。

- 16:9 横图，不透明白底；无纸纹、背景噪点、渐变、体积明暗或厚重投影。允许不可感知的近白栅格误差，比例允许最多 1 像素取整误差。
- 黑白为主，淡桃粉腮红和极少量必要粉彩。海苔用手涂黑与少量斜向白笔痕，白色内部保持清爽。
- 角色轮廓比道具细节和水平基线更有分量，手脚保留收笔和笔压变化。不要规定像素或比例线宽，不要统一削细、矢量描图或靠降低不透明度变灰。
- 局部重笔、轻微抖动和干笔断口有效；持续复描成宽黑带、密集毛刺或整圈重描不合格。反过来，统一等宽的光滑细线同样不合格。
- 单个紧凑场景位于中央或偏下，角色通常约占画幅高度三分之一；用大面积留白降低视觉重量，而非一味减细笔画。主体完整、动作可读，以简单水平基线承托。
- 无文字、字母、数字、标志或水印；不做流程图、节点链、比较卡片或拼贴分镜。每张只表达一个文章意图，由小饭团亲自完成动作或承担情绪。

## 单张生图模板

角色段与风格段在同一组里保持一致，只替换文章意图、场景、视角、情绪与必要配色。首次提示词不带历史失败、修图指令、图片描述或验收表。

```text
Create one standalone 16:9 horizontal editorial illustration.

Visual language:
Opaque white background with generous empty space. Black hand-drawn ink lines
with natural pressure changes, slightly uneven edges, fuller turns and occasional
dry-brush breaks. Keep this expressive pen quality on the character, hands, feet
and objects. The main character outline has more weight than prop details and the
simple horizontal ground line. Clean white interiors; a little peach blush and
only tiny pastel accents. No paper texture, all-over grain, gradients, 3D shading,
heavy shadows, uniformly smooth vector outlines or built-up black contour bands.

Recurring character — Fantuan:
Exactly one small white rice-ball character with a plump rounded triangular body,
a softly domed top and broad curved base, slightly wider than tall. Two small black
dot eyes and a tiny w-shaped mouth around the middle of the front face, with faint
peach cheeks. A single black rounded-rectangular nori patch sits on the lower front,
about one third to two fifths of body width, with a few diagonal dry-brush white marks.
Two short rounded white hands outlined in black, optionally drawn as open C/U curves
on the body's front surface; two small flattened round white feet close to the base.
No long jointed arms, fingers, long legs or shoes. Allow natural limb occlusion.
In side views the nori follows the front surface; the back is plain white.
Keep the recognizable body and small facial features while changing pose and emotion.

Article idea:
{one core idea or emotion from the article}

Scene:
{view and pose; what Fantuan does or feels; one or two necessary prop types;
where contact occurs and what visible result or emotional cue makes the idea clear}

Composition and accents:
One compact scene near the lower center, character roughly one third of canvas
height, complete and readable with ample whitespace and a simple horizontal baseline.
{tiny optional pastel accent, or none beyond peach blush}
No text, letters, labels, logos, watermarks, diagrams, arrows or comparison panels.
```

## 调用与重试

默认调用只包含 `prompt`，不提供任何图像参数，不打开历史图片校准当前上下文。一次一张；纯提示词失败时重新生成，保留角色与风格文字段，只改对应失败的场景或约束句。避免用重复的 rough、thin、bold 等形容词堆叠代替清楚描述。

用户明确要求编辑指定图片时才使用编辑输入；该结果标记为图像编辑，不属于纯提示词测试。只有固定角色名而没有角色文字段，不算完整提示词。
