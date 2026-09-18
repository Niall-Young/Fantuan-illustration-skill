---
name: fantuan-illustration-journey
description: "Create 小饭团 article illustrations with a fixed mascot reference: read articles, Markdown, PRDs or pasted text, express ideas through playful physical interaction or emotion, and deliver reviewed images plus guide.md. Use for 给文章配图, 给这篇文章做插图, 按文章结构生成一组图 or create article illustrations."
---

# 小饭团的奇妙之旅

把文章的判断、情绪和矛盾转成小饭团亲身参与的小场景。固定的是角色身份；姿势、表情、道具和合理遮挡可以变化。使用 Image Gen 生成白底黑线插画，不把文章结构画成流程图。

## 读取顺序

1. 读完整原文；遵守用户对现有配图的使用边界。只要求正文时，不下载或查看现有配图。
2. 规划时读 [场景表达方法](references/interaction-patterns.md)。
3. 写提示词前读 [角色规范与参考选择](references/character-spec.md)、[视觉规范](references/fantuan-style.md) 与 [验收协议](references/mascot-quality-gate.md)。

## 固定参考输入

- 基础造型和其他通过的参考资产由 `assets/mascot/manifest.json` 列出，路径相对本 Skill 根目录解析。不得依赖开发机绝对路径。
- 每次加载基础造型，加至多一张最相关的视角、姿势或表情单图；不用总览板作为生成输入，防止复制多个角色或分格布局。
- 查看参考后，通过 Image Gen 的 `referenced_image_paths` 传入绝对路径。首次场景生成不传历史场景图，不使用对话中无关图片，不同时传 `num_last_images_to_include`。
- 原始来源只用于维护角色基准；不得自动把新场景、失败候选或派生角色提升为基础造型。
- 修复输入当前失败候选，必要时另附固定角色参考，明确区分编辑目标与身份参考。每次整图重生仍从固定参考出发。
- 参考缺失或没有 Image Gen 能力时说明阻碍，只交付文字规划，不默默退回纯文字生图，也不声称完成图片。

## 工作流

1. **理解文章**：合并相邻需求，不按小标题数量机械配图。
2. **规划每张图**：记录插入锚点、文章重点、意象、动作或情绪、必要道具、接触与可见结果、视角、四肢与遮挡、点缀色、alt text。
3. **场景责任测试**：删去小饭团，主要动作或情绪表达应不再成立。幽默来自笨拙用力、大小反差或轻微失衡，不来自错误四肢。
4. **生成候选**：使用固定英文风格模板，仅替换场景变量并加规定的参考说明。首次提示词不追加整套解剖验收表。场景为 16:9；候选保留在工具输出或临时目录。
5. **四项验收**：角色一致性、逐侧四肢、场景联动、画面风格分别记录。全部通过才接受，每槽最多三次尝试。
6. **交付**：通过图片复制到 `images/fantuan-illustration-01.png` 等，保留槽位编号，写 `guide.md`。失败槽位不进入指南；对话展示通过的图片，另列未解决槽位与最终失败代码。

## guide.md

每张通过图片记录：相对链接、文章插入锚点、用途、场景、动作或情绪、可见结果、点缀色、alt text、实际参考资产及完整最终提示词。编辑过的图片另记录失败候选作为编辑目标。不得声称只用文字生成。

默认不保存逐字段内部验收报告；用户要求测试时可另交付简短测试结果，区分静态校验、实际生图和像素复核。仅返回图片和指南不代表获得文档插入、发布或发送权限。
