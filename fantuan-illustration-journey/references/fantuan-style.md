# 小饭团视觉规范

## 统一的平面手绘语言

- 默认 16:9，纯白 `#FFFFFF` 不透明背景。不要灰底、纸纹、背景渐变或环境铺色。
- 白色是生成目标；验收允许不可感知的栅格近白误差，不宣称生成工具保证每个背景像素精确等于 255。画幅允许输出尺寸取整产生的最多 1 像素边长误差。
- 黑白为主。黑线清楚、圆润、略有自然起伏，不追求机械矢量精度，也不画杂乱重复草线。
- 角色和所有道具都用平面线稿：书、电脑、工具、植物、容器和抽象符号一视同仁。简单透视线、轮廓重叠可交代结构，不用材质渲染、立体剪纸、体积光、投影或软 3D。
- 小范围排线或手涂黑用于海苔和必要暗部，避免大面积黑色背景或复杂明暗塑形。
- 仅在需要时使用极少量柔和粉彩，如淡粉腮红、浅蓝眼泪或一朵小花；不要给全部道具铺色。不固定每幅都出现同一种道具或颜色。
- 保留大量空白，角色靠近画面中央或偏下，主体完整且尺寸足以读清动作。用留白和有限内容降低视觉重量，不通过降低黑线对比度使画面发灰。
- 默认一个紧凑场景，通常 1–2 类主要道具。用一条简单水平基线承托场景，线条可以短而略断续，不做台座、浮岛或风景底座。
- 动作线、情绪符号和小涂鸦应克制，且与身体轮廓分离。无文字、字母、数字、标志或水印；笔记本和电脑上也不画可读字符。

## 场景与角色的规范来源

动作、情绪、对比与流程的选择见 [场景表达方法](interaction-patterns.md)。明确要求流程图时仍采用本页的画布、线稿和配色，不增加角色副本来标记步骤。

角色结构以 [文字身份定义](mascot-quality-gate.md#新版结构与身份锚点) 为准。下方模板只是它的生图摘要，不另设比例或姿态限制；根据视角允许脸、海苔及肢体自然不可见。输入图片的边界见 [入口](../SKILL.md#生成输入边界)。

## 生图提示词模板

替换所有花括号内容后再提交。情绪要落到一个可见姿态，例如“relieved, sitting with the body relaxed and eyes gently closed”；辅助物只选与这一刻有关的 1–2 类。不要把文章结构、验收表或失败代码整段塞进首次提示词。

```text
Wide 16:9 banner canvas, pure white opaque background.

A cute minimalist hand-drawn doodle illustration of exactly one small onigiri mascot.
Simple black ink outlines, clean slightly sketchy strokes, rounded shapes, and a warm handmade feeling.
A compact rounded triangular white rice body, tiny eyes, a small mouth, soft blush cheeks, and a black nori patch on the lower front.
Two short rounded white arms and two tiny rounded white feet with black outlines; no fingers or long limbs. Natural body or prop occlusion is allowed.

Emotion or action: {one concrete emotion or action, expressed through a visible body posture}.
The character feels slightly clumsy, innocent, and lovable.
Surrounding objects: {one or two simple scene-related props, plus the visible result or emotional cue}.

Keep the small character near the center or lower area of the canvas, with a lot of empty white space.
Use a simple horizontal baseline. Arrange elements loosely like a casual notebook doodle.
Draw every object in the same sparse, flat black line-art style as the character.
Mostly black and white, with only tiny pastel accents where needed.
No gradients, 3D rendering, realistic texture, heavy shadows, text, logos, or watermarks.
```

默认只填场景与姿态变量；背面或遮挡视角需将模板中脸和海苔的描述改为与实际可见性相符，不为了展示特征改变姿势。复杂接触才补一句必要的接触关系；修复时只追加针对实际失败的纠错，不让解剖指令淹没情绪和画风。16:9 是成品目标（例如 1600 × 900），须检查实际尺寸；工具未直接输出该比例时，仅允许保全所有画面元素的白边扩展或纯空白裁切，不拉伸角色。
