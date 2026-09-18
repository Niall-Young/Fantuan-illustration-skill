---
name: fantuan-illustration-journey
description: "Create 小饭团 inline illustration packages from articles, Markdown, PRDs, campaign materials, or pasted text. Use for 给文章配图, 给这篇文章做插图, 按文章结构生成一组图, 为正文插图, or create article illustrations. Plan placements, generate text-only white-background hand-drawn scenes, and deliver accepted images plus guide.md."
---

# 小饭团的奇妙之旅

把原文转成支持阅读的简约插画：先理解内容、选择插入位置，再设计小场景、生图、验收和交付。使用 Image Gen 作为下游工具，不跳过文章理解与配图规划。

## 读取顺序与规则职责

1. 规划时读 [场景表达方法](references/interaction-patterns.md)：选择动作、情绪、对比表达，执行角色责任测试，判断是否适用流程图例外。
2. 写提示词前读 [视觉规范](references/fantuan-style.md)：画布、笔触、配色、构图与生图模板。
3. 写提示词前读 [角色验收与重试协议](references/mascot-quality-gate.md)：其中的文字身份定义是角色结构的权威来源；生成后按同一协议完成像素验收、独立风格检查与有限重试。

## 生成输入边界

- 全新生成只用文字，不加载、附加或自动创建角色参考图、模型表、场景参考图，也不复用历史成图作参考。调用 Image Gen 时省略 `referenced_image_paths` 和 `num_last_images_to_include`。
- 仅局部修复时可输入当前失败候选作为编辑目标；它不是后续场景的角色参考图。
- 以文字身份特征保持系列相近，不承诺无参考图生成能逐张复刻同一个角色比例。
- 没有 Image Gen 能力时，仅交付文字规划并说明阻碍，不声称完成图片。

## 工作流

1. **读完整原文**，识别章节转折、关键判断、例子和情绪。合并相邻需求，不为每段机械配图。
2. **规划插图**，每张记录：
   - 插入锚点：标题、原文短引或段落定位；
   - 文章重点与图片用途；
   - 场景隐喻、角色动作或情绪、1–2 类必要道具；
   - 可见结果；情绪图则记录可见的情绪线索；
   - 视角、身体关系、两侧手臂和脚部使用、接触与遮挡；
   - 点缀色及用途、alt text（图内无文字）。
3. **检查场景**：按场景方法执行责任测试，确认核心含义、动作或情绪与必要接触关系成立。
4. **生成候选**：用视觉规范模板写完整提示词，遵守上述输入边界。候选留在工具生成目录或临时目录，不直接写入正式 `images/`。
5. **验收与重试**：每个候选执行完整验收协议。角色和风格均通过即停止；失败时仅按协议重试，每个槽位最多三次生成。
6. **交付**：仅将通过图片复制为 `images/fantuan-illustration-01.png`、`02.png` 等，再写 `guide.md`。保留规划槽位编号，未解决槽位不写入指南，最终仅补充其失败代码。

## guide.md

只记录已存在的通过图片，每张包含：相对图片链接、插入锚点、用途、场景、动作或情绪与可见结果、点缀色、alt text，以及实际最终提示词（含重试修改，如有）。写明角色和场景均由文字描述，无角色或场景参考图输入；若经过局部编辑，如实注明以当前失败候选作为编辑目标。

不另存内部验收报告，不把生成尝试混进交付目录。简短列出图片和 `guide.md` 路径；需要预览时直接展示通过的图片。
