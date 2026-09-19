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

角色身份依据 [固定角色规范](character-spec.md) 和 [文字身份定义](mascot-quality-gate.md#新版结构与身份锚点)。验收规则用于检查生成结果，不用于扩写首次生图提示词。输入图片的边界见 [入口](../SKILL.md#固定-ip-参考)。

## 身份与画风分别给图

默认输入顺序：一张匹配视角的 IP 图、`assets/style/user-drawing-style.png`；仅需要时追加动作 IP 图。实际打开所有输入，在提示词中按相同顺序说明职责。风格图为用户此次质量反馈附件，原样保存，哈希见 `assets/style/manifest.json`。它只规定笔触、视觉重量与留白，不覆盖 8 张 IP 的身份，也不允许复制纸笔花或原图比例。历史生成图继续不参与参考。

- **轮廓层级**：身体有一条主导黑轮廓，略有粗细起伏和少量干笔缺口；物件、内线和基线更细、更轻。不要所有对象套同样的粗黑描边。
- **纹理位置**：干笔主要在轮廓边缘和海苔黑块内，身体、物件内部和背景保持清爽。不要把“手绘”解释为满画面颗粒、复描、排线或锯齿。
- **画面尺度**：角色属于留白中的小场景。起稿可用身体宽约画幅 15–22%、角色总高约画幅 30–40% 作为横幅构图起点，再按动作可读性调整；这是设计建议，不是身份判废阈值。不要把方形角色资产的占画幅比例照搬进横幅。
- **造型尺度**：把相近视角的角色按相同身体高度对照顶弧、宽高、眼距、眼嘴大小、海苔宽度与脚大小；整幅再比较角色占比。不要因为角色缩小就误判笔触变细，不以改变表情为由任意放大五官。

## 生图提示词模板

此次质量修订用以下参考驱动模板替代泛化的 cute / kawaii / sketch 模板。每张只改引用说明、视角和场景；同组其余画风措辞保持一致。不继续叠加 rough、bold、grainy、scribbly 等词来“加强手绘”，不拼入验收表。若用户另行要求逐字使用其提示词，遵从该要求。

```text
Create one new 16:9 editorial banner on an opaque white background.

Reference roles:
Image 1 defines the exact Fantuan mascot identity, viewed from {view}.
Image 2 defines stroke treatment and scene scale only. Match its light visual weight,
line hierarchy and whitespace; do not copy its drawing activity, papers, pencils,
flower, layout or aspect ratio. Any additional reference has this role: {pose role or none}.

Preserve Image 1's rounded triangular silhouette, relative facial scale and spacing,
view-appropriate nori placement, and short rounded white hands and feet.
Change pose and expression as needed. Keep two arms and two feet in total,
allowing natural occlusion and the reference's open curved hand contours.
Do not redesign the character or enlarge its eyes, mouth or feet for extra cuteness.
In back views, do not invent a face or a rear nori patch.

Follow Image 2's stroke treatment: a single clear dominant mascot contour with modest
pressure variation and occasional tiny dry-ink gaps. Prop outlines, interior lines
and the horizontal baseline are noticeably finer than the mascot contour.
Keep black strokes dark and white interiors clean. Keep sparse broken white marks
inside the nori and light texture in the peach blush. Avoid repeated scratchy outlines,
fuzzy charcoal edges, uniform heavy marker borders, vector-smooth curves and all-over grain.

Scene: {one concrete action or emotion, necessary props, contact and visible result}.

Exactly one mascot in a small scene near the lower center, with generous whitespace.
Start with its body about 15–22% of canvas width and full height about 30–40% of
canvas height; adjust for a readable action. Use a simple horizontal baseline and
sparse flat prop details. Mostly black and white with tiny pastel accents.
No text, logos, watermarks, gradients, paper texture, 3D, material rendering or heavy shadows.
```

场景示例：`坐在地上画画，周围都是画稿铺在地上`。示例不是所有文章的固定场景。实际失败后的局部修复只针对失败特征，不回写或扩充这份首次生成模板。16:9 是成品目标，须检查实际尺寸；工具未直接输出该比例时，仅允许保全所有画面元素的白边扩展或纯空白裁切，不拉伸角色。

## 用户参考与成品边界

用户参考是 8 张透明 PNG，原样保留；它们不受文章场景白底、16:9 或水平基线限制。透明区域在深色查看器中可能显示黑色，不把它当作黑色背景加入新图。参考中的角色白色部分仍须保持白色。

画画图中的纸笔与花只为相应动作服务；挥手和思考图的提示线按新场景需要选择。参考决定 IP，不限定场景内容。旧原图校准、重绘角色、补齐 14 张参考或创建总览均不是常规步骤。
