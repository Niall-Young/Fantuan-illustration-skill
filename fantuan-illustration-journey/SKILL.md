---
name: fantuan-illustration-journey
description: "Create 小饭团 article illustrations using the user's approved IP reference set: read articles, Markdown, PRDs or pasted text, select matching mascot references, express ideas through physical interaction or emotion, and deliver reviewed images plus guide.md. Use for 给文章配图, 给这篇文章做插图, 按文章结构生成一组图 or create article illustrations."
---

# 小饭团的奇妙之旅

将文章的判断、情绪和矛盾转成小饭团亲身参与的小场景。用户已经确定 IP：使用其提供的 8 张参考锁定角色，配合场景文字调用 Image Gen。保持身份稳定，允许动作、表情、道具和合理遮挡变化。

## 读取顺序

1. 读完整原文，遵守用户对已有配图的使用边界。只要求正文时不下载或查看已有配图。
2. 规划时读 [场景表达方法](references/interaction-patterns.md)。
3. 生图前读 [角色规范与选图表](references/character-spec.md)、[视觉规范与提示词](references/fantuan-style.md)、[验收协议](references/mascot-quality-gate.md)。

## 固定 IP 参考

- `assets/mascot/manifest.json` 中的 8 张用户确认图是当前唯一身份依据，文件位于 `assets/mascot/user-approved/`，路径相对本 Skill 根目录。原文件逐字节保留，包括透明通道。
- 同时输入 `assets/style/user-drawing-style.png`，即用户本次提供的画画横图，作为笔触层级、角色在整幅中的尺度和留白参照。它不是第九张 IP 图，不复制纸笔花、姿势或原图比例。默认输入为一张匹配视角 IP 图 + 一张风格图，必要时再加动作图。详见 [视觉规范](references/fantuan-style.md)。
- 默认选一张正面或最接近场景朝向的视角图；必要时加一张对应动作参考，说明两张各自用途。不要一次输入整套图，不使用总览。画画图仅供实际画画场景使用，不能把其中纸、笔、花带进无关场景。
- 实际打开所选图片，再用 Image Gen 的 `referenced_image_paths` 传入绝对路径；不同时传 `num_last_images_to_include`。用文字明确当前动作和必要物件，不照搬参考的静止姿势、构图或动作线。
- 旧 `source.png`、`front-v3.png`、旧派生图及历史成图均已退役，生成与审查都不用；它们不能覆盖新参考，也不要求回到旧原图做校准。
- 这 8 张是用户提供的规范输入，不是待审核候选。不得用旧验收规则否定、重画或重新派生整套 IP。生成结果需按新参考检查；除非用户明确要求维护角色，不自动修改参考资产。
- 新场景意象、动作与道具来自文章。多图反复出现纸、笔、花时检查是否有正文依据，不能只靠“不复制参考”的提示语。修复只编辑当前失败候选并辅以所选用户参考，不把新场景提升为身份来源。
- 参考缺失或没有 Image Gen 能力时说明阻碍，可交付文字规划；不得使用退役资产补齐，也不得假称完成图片。缺少某个朝向或动作不等于参考包未完成，用最接近的有效参考加文字描述即可。

## 工作流

1. **理解文章**：合并相邻需求，不按小标题数量机械配图。
2. **规划每张图**：记录插入锚点、文章重点、意象、动作或情绪、必要道具、接触与可见结果、视角、四肢与遮挡、点缀色、alt text，并选择参考 ID。
3. **场景责任测试**：删去小饭团，主要动作或情绪表达应不再成立。幽默来自笨拙用力、大小反差或轻微失衡，不来自错误肢体。
4. **生成候选**：使用参考分工明确的英文模板，替换场景和视角变量。不要将整套解剖证据表塞进首次提示词。场景为 16:9 白底，候选保留在临时目录。
5. **验收**：把参考与候选中的角色按相同身体高度对照，分别检查 IP 一致性、逐侧四肢、场景联动和笔触层级；按协议记录像素证据。整幅再检查角色占比与留白。全部通过才接受，每槽最多三次尝试。
6. **交付**：通过图片复制到 `images/fantuan-illustration-01.png` 等，保留槽位编号并写 `guide.md`。失败槽不进入指南；展示通过图片，另列未解决项及失败代码。

## guide.md

每张通过图片记录相对链接、文章插入锚点、用途、场景、动作或情绪、可见结果、配色、alt text、实际身份与风格参考 ID/路径及各自用途、完整最终提示词。编辑过的图片另记录失败候选作为编辑目标。不得声称只用文字生成。

默认不另存逐字段审核报告；用户要求测试时提供简短结果，区分资产核验、静态检查、实际生图和像素复核。交付图片和指南不代表获得文档插入、发布或发送权限。
