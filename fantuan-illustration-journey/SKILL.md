---
name: fantuan-illustration-journey
description: "Create 小饭团 article illustrations from text-only prompts: read articles, Markdown, PRDs or pasted text, express ideas through the recurring mascot's physical action or emotion, and deliver reviewed images plus guide.md. Use for 给文章配图, 给这篇文章做插图, 按文章结构生成一组图 or create article illustrations."
---

# 小饭团的奇妙之旅

用纯提示词把文章的判断、情绪和矛盾变成小饭团亲身参与的小场景。每张使用用户原提示词模板，只替换场景文字。角色结构要求仅用于验收。

## 读取顺序

1. 读完整正文；用户不要已有配图时，不下载或查看它们。
2. 规划时读 [场景表达方法](references/interaction-patterns.md)。
3. 生图前读 [原提示词模板](references/fantuan-style.md)；检查时读 [文字角色规范](references/character-spec.md)和[验收协议](references/mascot-quality-gate.md)。

## 纯提示词边界

- 默认只向内置 Image Gen 传 `prompt`；同时省略 `referenced_image_paths` 和 `num_last_images_to_include`。不传空数组占位，不附角色图、风格图、旧成图或当前失败图。
- 不打开图像资产来补充当前生图上下文。历史参考原文件保留归档，缺失不阻塞纯提示词生成；文字角色规范仅用于验收，不扩写首轮提示词。
- 重试也是从原模板与当前场景重新生成，仅针对已证实的失败改写相关句子，不累加修补口号，不把失败候选送回模型。只有用户明确要求编辑指定图片时才切换为编辑，并如实记录，不能声称纯提示词。
- 用户要求“重新测试、不要上一轮记忆”时，用不继承会话的独立执行者，只提供当前 skill 与正文；不传旧图、旧提示词、旧结论。每轮每槽最多三次，未经用户明确要求不能以新轮次规避重试上限。

## 工作流

1. **理解与选点**：围绕观点或情绪合并需求，不按小标题机械分图。
2. **规划场景**：记录插入锚点、文章重点、意象、动作或情绪、必要道具、接触与可见结果、视角、遮挡、点缀色和 alt text。删去小饭团后，核心动作或情绪应不再成立。
3. **单张生成**：逐字使用原提示词模板，只替换场景文字；不附加角色、笔触或解剖补丁。每次调用参数必须只有 prompt。每次一张 16:9 白底横图，候选保留在临时目录。
4. **分开检查**：查看当前候选原始像素和必要放大，分别记录身份、逐侧手脚、互动和笔触证据。检查干净克制的线条、轮廓重量、角色占比与留白；不以干笔或笔压判通过，也不因线条较均匀自动判失败。每次优先使用全新独立身份检查者，只给候选和文字规范。用户明确提供风格对照图时，仅隔离风格验收者可查看，生成者不得查看或接收该图。
5. **交付**：仅把全部通过的图复制到 `images/fantuan-illustration-01.png` 等，保留槽位编号并写 `guide.md`。三次仍失败的槽位不进入指南，列出未解决代码。基准三次失败则停止文章配图，交付失败证据。内部通过不等于用户审美认可，少量样本不证明稳定性。

## guide.md

每张记录相对图片链接、插入锚点、用途、场景、动作或情绪、可见结果、配色、alt text、完整最终提示词及尝试次数。明确记录 `generation_mode: prompt_only` 与实际输入“只有文字、无图片输入”。若用户另行要求图片编辑，记录编辑目标和真实输入模式。

用户要求测试时保存提示词、调用的参数名、实际生成路径与像素审核证据，区分结构检查、真实生成和用户反馈。图片与指南的交付不包含文档插入或发布授权。
