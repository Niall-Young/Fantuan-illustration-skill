# 小饭团视觉规范

## 统一的平面手绘语言

- 默认 16:9，纯白 `#FFFFFF` 不透明背景。不要灰底、纸纹、背景渐变或环境铺色。
- 白色是生成目标；验收允许不可感知的栅格近白误差，不宣称生成工具保证每个背景像素精确等于 255。画幅允许输出尺寸取整产生的最多 1 像素边长误差。
- 黑白为主。黑线清楚、圆润、略有自然起伏，不追求机械矢量精度，也不画杂乱重复草线。
- 角色和所有道具都用平面线稿：书、电脑、工具、植物、容器和抽象符号一视同仁。简单透视线、轮廓重叠可交代结构，不用材质渲染、立体剪纸、体积光、投影或软 3D。
- 小范围排线或手涂黑用于海苔和必要暗部，避免大面积黑色背景或复杂明暗塑形。
- 每幅默认 1–2 种点缀色，淡粉腮红不计入；只用于情绪或关键物件的小区域。不固定每幅都出现同一种道具或颜色。
- 留白至少 55%，场景适度偏下，主体完整且尺寸足以读清动作。用留白和有限内容降低视觉重量，不通过降低黑线对比度使画面发灰。
- 默认一个紧凑场景，通常 1–2 类主要道具。地面可以是一条短而略断续的黑线，不做台座、浮岛或风景底座。
- 动作线、情绪符号和小涂鸦应克制，且与身体轮廓分离。默认无文字；确有理解需要时允许 1–2 个短手写标注，不画标题、段落或密集标签。

## 构图选择

先选择一个文章重点，再决定角色如何经历它，而不是先选节点数量或链路模板。

- 情绪：身体姿态、表情和少量环境线索讲清情绪，例如疲惫地伏在打开的书前。
- 动作：一个关键动作及可见结果，例如折起纸张，刚完成的折痕使另一半立起。
- 对比：在同一场景中通过大小、疏密、轻重或状态差异表达，不默认左右卡片。
- 流程类原文：提取最重要的一步、瓶颈或转折，画成动作场景；不要自动翻译为开始、处理、结束等框图。
- 仅在用户明确要求流程图时使用必要的节点与箭头，继续采用白底、黑线、局部彩色；不增加角色副本来标记步骤。

## 新版小饭团身份

唯一角色资产：`../assets/fantuan-character.png`。生图时必须看见这张图；只从中读取身份，不复制其正面定稿构图。

- 身体：一个矮胖圆润的三角饭团，顶部柔和，底部宽，白色平涂，黑色手绘轮廓。正常姿态的比例与定稿图一致；可随动作倾斜、趴坐，不能变成长条或人形躯干。
- 海苔：下方正中一个黑色圆角块，约占身体高度下三分之一，可保留少量白色手绘排线。它属于身体；不能变成包、衣服或道具。背面或遮挡时可不显示。
- 五官：小黑点或短弧线眼睛、极简嘴型、可选淡粉腮红。允许少量眉线、闭眼、泪水、张嘴或微笑，保持五官尺度和位置关系，不做写实面部。
- 手臂：总计两只短小、圆钝、白色填充且有黑轮廓的小手，直接从身体侧面伸出或搭到前方，末端无手指。可弯曲或因遮挡只露一部分，不画长臂、尖手、手肘、分离的圆球手或手套配件。
- 脚：总计两只小而扁圆的白色脚，黑色轮廓，靠近身体下缘，可随站立、坐下和迈步改变角度；没有长腿、脚趾、鞋底或鞋带。
- 两臂两脚是结构预算。远侧或低位肢体可被身体/道具自然遮挡，不为了凑可见数量补画。
- 不加衣服、帽子、头发或写实米粒纹理。短小白色圆手脚是新版的正常结构，不得套用旧版黑色单线手脚的判法。

## 参考资产边界

不保存或输入场景参考图；不把用户给出的风格示例、历史成图或 README 示范图作为生图输入。只有固定角色图参与图像条件，场景的留白、道具、配色和笔触靠本规范的文字表达。

角色图缺失时不悄悄重做。用户明确要求重新定稿时，先用上述身份规范生成独立角色图，按验收协议的定稿模式检查，通过后才替换资产并开始场景生成。定稿图是无道具、无文字、正面全身单角色的白底方图；文章场景仍为 16:9。

## 生图提示词模板

```text
Use case: illustration-story.
Create a 16:9 inline article illustration, 1536 × 864 pixels, on an opaque pure-white #FFFFFF background.
Input: the attached fantuan-character.png is the ONLY image input. Use it solely to preserve the new mascot's identity and proportions, not its pose or portrait composition. Exactly one 小饭团.
Style: the entire illustration, including every prop, is flat hand-drawn black line art. Rounded slightly irregular ink lines, white interiors, minimal black hatching, no shadows, gradients, paper textures, material rendering, or 3D objects. At least 55% clean white negative space.
Article meaning: [one specific idea].
Scene: [one compact everyday scene or visual metaphor; no workflow nodes or connector arrows unless explicitly requested].
Mascot: [action OR emotional posture], view [front / 3/4 / side / back], body relation [specific]. Keep the rounded triangular white body, small simple expressive face, black lower-front nori when visible, two short round white black-outlined arms and two tiny round white black-outlined feet in total. No fingers, pointed hands, long limbs, shoes, or extra limbs.
Contact and visibility: [each arm's use, feet, contact boundary and any natural occlusion]. Do not reveal a naturally hidden limb just to show two.
Props and visible result / emotional cues: [1–2 kinds of props; concrete result or cues]. All props use the same flat line drawing as the mascot.
Color accents: [one or two small purposeful accents, plus optional pale pink cheeks].
Text: [none by default, or exact short annotation]. No watermark.
```

不要把整篇文章的结构塞进提示词。一次只表现一个可读的重点；每幅图完整写出上述约束，不依赖上一幅图的风格记忆。
