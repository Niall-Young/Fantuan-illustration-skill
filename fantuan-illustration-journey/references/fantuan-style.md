# 小饭团视觉规范

## 统一的平面手绘语言

- 默认 16:9，纯白 `#FFFFFF` 不透明背景。不要灰底、纸纹、背景渐变或环境铺色。
- 白色是生成目标；验收允许不可感知的栅格近白误差，不宣称生成工具保证每个背景像素精确等于 255。画幅允许输出尺寸取整产生的最多 1 像素边长误差。
- 黑白为主。以当前用户确认 IP 的黑色颗粒手绘线为准，保留局部干笔、重笔、断线及淡桃粉颗粒腮红；不磨成光滑向量线，也不额外放大成密集杂乱毛边。
- 角色和所有道具都用平面线稿：书、电脑、工具、植物、容器和抽象符号一视同仁。简单透视线、轮廓重叠可交代结构，不用材质渲染、立体剪纸、体积光、厚重投影或软 3D。少量贴地水平短线可承托场景，与模板的 No heavy shadows 一致；不把它扩成灰色投影或明暗塑形。
- 小范围手涂黑与稀疏白笔痕用于海苔。木车、工具、容器等道具不用木纹、密集排线或灰面塑形；必要结构用少量黑线表达，笔触密度不能明显重于角色。
- 仅在需要时使用极少量柔和粉彩，如淡粉腮红、浅蓝眼泪或一朵小花；不要给全部道具铺色。不固定每幅都出现同一种道具或颜色。
- 保留大量空白，角色靠近画面中央或偏下，主体完整且尺寸足以读清动作。用留白和有限内容降低视觉重量，不通过降低黑线对比度使画面发灰。
- 默认一个紧凑场景，通常 1–2 类主要道具。用一条简单水平基线承托场景，线条可以短而略断续，不做台座、浮岛或风景底座。
- 动作线、情绪符号和小涂鸦应克制，且与身体轮廓分离。无文字、字母、数字、标志或水印；笔记本和电脑上也不画可读字符。

## 场景与角色的规范来源

动作、情绪、对比与流程的选择见 [场景表达方法](interaction-patterns.md)。本 Skill 以意象场景为主，不生成流程图、节点链路或左右对比卡片。

角色身份依据 [固定角色规范](character-spec.md) 和 [文字身份定义](mascot-quality-gate.md#新版结构与身份锚点)。验收规则用于检查生成结果，不用于扩写首次生图提示词。输入图片的边界见 [入口](../SKILL.md#固定参考输入)。

## 生图提示词模板

使用下方用户指定的固定模板，画幅为 16:9。首次生成只替换 `{场景描述}`，使用简短自然的场景文字；其余英文保持原样。模板前加下面的参考说明，不追加逐侧解剖验收表。场景变量可自然写明必要动作、接触和可见结果，不把文章规划与验收证据整段拼入提示词。

固定参考说明：

```text
Use the attached user-approved mascot reference(s) to preserve this exact IP: its rounded white triangular body, small black eyes and simple mouth, peach-pink cheeks, textured black hand-drawn strokes, nori placement for the chosen view, and short rounded white limbs. Preserve the reference's open curved hand shapes; pose and expression may change naturally for the scene. Draw exactly one mascot. Use the written scene for action, props and composition; reference props and gesture marks are not mandatory. Render the new scene on an opaque white background even when the reference PNG is transparent. Keep props in the same sparse flat hand-drawn style.
```

```text
Wide 16:9 banner canvas, pure white background.

A cute minimalist hand-drawn doodle illustration of a small onigiri mascot.
The character is drawn with simple black ink outlines, clean sketchy strokes, rounded shapes, and a warm handmade feeling.

The onigiri has a simple kawaii face, tiny eyes, small mouth, soft blush cheeks, and a black nori patch.
The character should feel slightly clumsy, innocent, and lovable.

Add simple surrounding objects related to the scene:
{场景描述}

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

场景示例：`坐在地上画画，周围都是画稿铺在地上`。示例不是所有文章的固定场景。实际失败后的局部修复只针对失败特征，不回写或扩充这份首次生成模板。16:9 是成品目标，须检查实际尺寸；工具未直接输出该比例时，仅允许保全所有画面元素的白边扩展或纯空白裁切，不拉伸角色。

## 用户参考与成品边界

用户参考是 8 张透明 PNG，原样保留；它们不受文章场景白底、16:9 或水平基线限制。透明区域在深色查看器中可能显示黑色，不把它当作黑色背景加入新图。参考中的角色白色部分仍须保持白色。

画画图中的纸笔与花只为相应动作服务；挥手和思考图的提示线按新场景需要选择。参考决定 IP，不限定场景内容。旧原图校准、重绘角色、补齐 14 张参考或创建总览均不是常规步骤。
