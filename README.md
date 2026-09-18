# 小饭团的奇妙之旅 / Fantuan Illustration Journey

[中文](#中文) | [English](#english)

<a id="中文"></a>
## 中文

把文章、Markdown、PRD、活动物料或粘贴文本转成小饭团正文插图：阅读原文、规划插入位置、设计场景、生成并验收图片，输出 `images/` 和 `guide.md`。

### 新版视觉语言

- 默认 **16:9、白底、黑色手绘线条、极少量粉彩点缀**，大量留白、简单水平基线、无文字/标志/水印。
- 小饭团与所有道具统一使用平面线稿；没有立体物件、纸片渲染、渐变和投影。
- 默认用一个简洁场景表达一个重点。流程类文章提取关键动作，对比内容用同一场景的状态差异表达；只有用户明确要求流程图时才画节点与连接线。
- 新版角色采用圆润三角白色身体、黑色海苔、短圆白色小手脚和简笔表情。用文字定义基本特征，动作、朝向、情绪与合理遮挡可以变化；不要求逐张复刻精确比例。
- 全新生图仅使用文字，不加载或创建角色/场景参考图；仅局部修复可输入当前失败候选。下方历史示例不参与后续生图。

### 提示词与历史示例

[当前提示词模板](fantuan-illustration-journey/references/fantuan-style.md#生图提示词模板) · [历史图片及完整提示词](guide.md)

历史示例覆盖情绪、流程关键动作和抽象对比，位于 Skill 安装包之外；它们使用过角色参考图，不是当前纯文字模板的生图验证结果。

### 使用

在具备 Image Gen 能力的 Codex 中调用 `$fantuan-illustration-journey`，提供完整原文，例如“给这篇文章配图”或“create article illustrations”。没有生图能力时，只做文字规划并说明阻碍，不假称完成图片。

入口 [SKILL.md](fantuan-illustration-journey/SKILL.md) 按需读取 [视觉规范](fantuan-illustration-journey/references/fantuan-style.md)、[场景方法](fantuan-illustration-journey/references/interaction-patterns.md) 与 [验收协议](fantuan-illustration-journey/references/mascot-quality-gate.md)。显示元数据位于 `agents/openai.yaml`。

候选先留在临时位置。每张查看原始像素，依据文字身份特征，以独立逐侧证据验收角色，另行检查风格；自然遮挡允许通过，不为展示肢体而补画。新版白色圆手脚不因闭合填充判错，但额外肢体、尖手、手指及道具融合仍不通过。每个槽位最多三次生成：原始生成、针对失败局部修复、整图重生。通过后立即停止，只交付通过图片，未解决槽位不进入指南。

`guide.md` 包含每张通过图片的相对路径、插入锚点、用途、场景、动作或情绪、可见结果、配色、alt text 和实际最终提示词。内部验收证据不另存报告。

### 安装与验证

本仓库修改不会自动覆盖全局安装副本。需要安装时，将 Skill 目录复制到 Codex 的 skills 目录：

```bash
mkdir -p "$HOME/.codex/skills/fantuan-illustration-journey"
rsync -a fantuan-illustration-journey/ "$HOME/.codex/skills/fantuan-illustration-journey/"
```

覆盖升级旧版时，先确认目标目录与符号链接，再移除安装副本中已停用的角色资产；不要删除目标里的其他自定义文件。此仓库只维护一个可独立安装的 Skill，不包含运行服务或应用构建。

验证 Skill 结构：

```bash
python3 "$HOME/.codex/skills/.system/skill-creator/scripts/quick_validate.py" fantuan-illustration-journey
```

该检查只验证结构；真实生图仍需执行像素验收和风格检查。

[English](#english) · [返回顶部](#小饭团的奇妙之旅--fantuan-illustration-journey)

<a id="english"></a>
## English

Turn articles, Markdown, PRDs, campaign materials, or pasted text into inline Fantuan illustrations: read the source, select placement anchors, design scenes, generate and review images, then deliver `images/` and `guide.md`.

### New visual language

- Default: **16:9, white background, black hand-drawn lines, tiny pastel accents**, generous whitespace, a simple horizontal baseline, and no text, logos, or watermarks.
- The mascot and every prop share flat line art, without rendered 3D objects, paper-cut depth, gradients, or shadows.
- One compact scene expresses one idea. Process articles become a decisive action; comparisons use differences within the same scene. Nodes and connectors appear only when the user explicitly requests a flowchart.
- The redesigned mascot has a rounded triangular white body, black nori, short round white limbs, and simple expressive features. Text defines the basic features while pose, facing, emotion, and natural occlusion may vary; exact proportions need not match across images.
- New images use text only, with no mascot or scene reference images created or loaded. Only the current failed candidate may be an input for a local repair. Historical examples are not generation inputs.

### Prompts and historical examples

[Current prompt template](fantuan-illustration-journey/references/fantuan-style.md#生图提示词模板) · [Historical images and complete prompts](guide.md)

Examples cover emotion, a decisive process action, and abstract comparison. They used a mascot reference and remain outside the installable Skill package; they do not validate the current text-only prompt.

### Usage

Invoke `$fantuan-illustration-journey` in Codex with Image Gen available and provide the full source, for example “给这篇文章配图” or “create article illustrations”. Without generation capability, deliver text planning and explain the blocker; never claim images were generated.

The [entrypoint](fantuan-illustration-journey/SKILL.md) routes to [visual rules](fantuan-illustration-journey/references/fantuan-style.md), [scene planning](fantuan-illustration-journey/references/interaction-patterns.md), and the [review protocol](fantuan-illustration-journey/references/mascot-quality-gate.md). UI metadata lives in `agents/openai.yaml`.

Keep candidates temporary. Inspect original pixels, review against the textual identity specification, independently document each arm, and check style separately. Proven natural occlusion passes without revealing hidden limbs. Rounded white filled hands and feet are valid; extra limbs, pointed hands, fingers, and prop fusion remain failures. Each slot allows at most three generations: original, targeted repair, then full regeneration. Stop on acceptance and deliver accepted images only; unresolved slots stay out of the guide.

For every accepted image, `guide.md` records its relative path, placement anchor, purpose, scene, action or emotion, visible result, accents, alt text, and actual final prompt. Internal review evidence is not saved as a separate report.

### Installation and validation

Repository edits do not automatically overwrite a globally installed copy. To install, copy the Skill directory into Codex's skills directory:

```bash
mkdir -p "$HOME/.codex/skills/fantuan-illustration-journey"
rsync -a fantuan-illustration-journey/ "$HOME/.codex/skills/fantuan-illustration-journey/"
```

For an upgrade, verify the destination and symlinks before removing retired mascot assets from the installed copy; preserve other custom files. This repository maintains one independently installable Skill, with no application build or running service.

Validate Skill structure:

```bash
python3 "$HOME/.codex/skills/.system/skill-creator/scripts/quick_validate.py" fantuan-illustration-journey
```

This checks structure only. Generated images still require pixel and style review.

[中文](#中文) · [Back to top](#小饭团的奇妙之旅--fantuan-illustration-journey)
