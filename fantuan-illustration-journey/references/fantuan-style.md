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

## 构图选择

先选择一个文章重点，再决定角色如何经历它，而不是先选节点数量或链路模板。

- 情绪：身体姿态、表情和少量环境线索讲清情绪，例如疲惫地伏在打开的书前。
- 动作：一个关键动作及可见结果，例如折起纸张，刚完成的折痕使另一半立起。
- 对比：在同一场景中通过大小、疏密、轻重或状态差异表达，不默认左右卡片。
- 流程类原文：提取最重要的一步、瓶颈或转折，画成动作场景；不要自动翻译为开始、处理、结束等框图。
- 仅在用户明确要求流程图时使用必要的节点与箭头，继续采用白底、黑线、局部彩色；不增加角色副本来标记步骤。

## 文字角色特征

完全通过文字描述生成小饭团，不提供身份参考图。保持以下基本特征，但不要求与历史图片的精确比例或笔触一致。

- 身体：一个矮胖圆润的三角饭团，顶部柔和，底部宽，白色平涂，黑色手绘轮廓。比例紧凑可爱；可随动作倾斜、趴坐，不能变成长条或人形躯干。
- 海苔：下方正中一个黑色圆角块，约占身体高度下三分之一，可保留少量白色手绘排线。它属于身体；不能变成包、衣服或道具。背面或遮挡时可不显示。
- 五官：小黑点或短弧线眼睛、极简嘴型、可选淡粉腮红。允许少量眉线、闭眼、泪水、张嘴或微笑，保持五官尺度和位置关系，不做写实面部。
- 手臂：总计两只短小、圆钝、白色填充且有黑轮廓的小手，直接从身体侧面伸出或搭到前方，末端无手指。可弯曲或因遮挡只露一部分，不画长臂、尖手、手肘、分离的圆球手或手套配件。
- 脚：总计两只小而扁圆的白色脚，黑色轮廓，靠近身体下缘，可随站立、坐下和迈步改变角度；没有长腿、脚趾、鞋底或鞋带。
- 两臂两脚是结构预算。远侧或低位肢体可被身体/道具自然遮挡，不为了凑可见数量补画。
- 不加衣服、帽子、头发或写实米粒纹理。短小白色圆手脚是新版的正常结构，不得套用旧版黑色单线手脚的判法。

## 无参考图边界

全新生成不输入任何图片，也不先生成角色定稿再用作参考。局部编辑只使用当前失败候选。历史成图不参与身份对照或下次生成；不因缺少角色资产阻塞生图。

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

默认只填场景与姿态变量。复杂接触才补一句必要的接触关系；修复时只追加针对实际失败的纠错，不让解剖指令淹没情绪和画风。16:9 是成品目标（例如 1600 × 900），须检查实际尺寸；工具未直接输出该比例时，仅允许保全所有画面元素的白边扩展或纯空白裁切，不拉伸角色。
