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

入口 [SKILL.md](fantuan-illustration-journey/SKILL.md) 负责读取顺序、文章规划、输入边界和交付。[场景方法](fantuan-illustration-journey/references/interaction-patterns.md) 负责表达与角色责任；[视觉规范](fantuan-illustration-journey/references/fantuan-style.md) 负责画面和提示词模板；[验收协议](fantuan-illustration-journey/references/mascot-quality-gate.md) 统一定义角色身份、像素证据、风格判定与重试。显示元数据位于 [openai.yaml](fantuan-illustration-journey/agents/openai.yaml)。

候选先留在临时位置。每张查看原始像素，依据文字身份特征，以独立逐侧证据验收角色，另行检查风格；自然遮挡允许通过，不为展示肢体而补画。新版白色圆手脚不因闭合填充判错，但额外肢体、尖手、手指及道具融合仍不通过。每个槽位最多三次生成：原始生成、针对失败局部修复、整图重生。通过后立即停止，只交付通过图片，未解决槽位不进入指南。

`guide.md` 包含每张通过图片的相对路径、插入锚点、用途、场景、动作或情绪、可见结果、配色、alt text 和实际最终提示词；注明纯文字生成，若有局部编辑则记录失败候选作为编辑输入。内部验收证据不另存报告。

### 安装与验证

使用 SkillManager 管理全局入口，需已安装 `skillmgr`、初始化 MySkills 并批准 Codex。此仓库只维护一个可独立安装的 Skill，不包含运行服务或应用构建。以下命令在本仓库根目录执行，先验证并提交修改，再安装；未提交修改不会进入安装包。

首次登记来源（只执行一次），锁定本地仓库的当前提交：

```bash
skillmgr source add "$(pwd -P)" --name fantuan-illustration --revision "$(git rev-parse HEAD)"
skillmgr skill add fantuan-illustration fantuan-illustration-journey --agents codex
skillmgr plan
```

确认计划仅创建本 Skill 的 Codex 入口或将其安全切换到新来源、没有其他变更或冲突后，执行：

```bash
skillmgr sync --apply
skillmgr explain fantuan-illustration-journey
```

安装包位于 `~/MySkills/sources/fantuan-illustration/fantuan-illustration-journey`，Codex 入口指向该目录；白名单仅为 `codex`。已有的 `~/MySkills/owned/fantuan-illustration-journey` 原件及旧参考图可保留为停用副本，不再作为全局来源。不要向 Codex 入口直接复制文件或手动改链接。

后续更新：在本仓库完成验证和提交后，显式更新锁定版本，再核对来源与入口：

```bash
skillmgr update fantuan-illustration --revision "$(git rev-parse HEAD)"
skillmgr explain fantuan-illustration-journey
skillmgr plan
```

更新会直接改变已链接的来源内容；本地工作区修改不会自动同步，也不需要推送远端。保留本地仓库用于后续更新。

验证 Skill 结构：

```bash
python3 "$HOME/.codex/skills/.system/skill-creator/scripts/quick_validate.py" fantuan-illustration-journey
```

安装后也验证全局包：

```bash
python3 "$HOME/.codex/skills/.system/skill-creator/scripts/quick_validate.py" "$HOME/.codex/skills/fantuan-illustration-journey"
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

The [entrypoint](fantuan-illustration-journey/SKILL.md) owns reading order, article planning, input boundaries, and delivery. [Scene planning](fantuan-illustration-journey/references/interaction-patterns.md) owns expression and mascot responsibility; [visual rules](fantuan-illustration-journey/references/fantuan-style.md) own art direction and the prompt template; the [review protocol](fantuan-illustration-journey/references/mascot-quality-gate.md) is the authority for mascot identity, pixel evidence, style verdicts, and retries. UI metadata lives in [openai.yaml](fantuan-illustration-journey/agents/openai.yaml).

Keep candidates temporary. Inspect original pixels, review against the textual identity specification, independently document each arm, and check style separately. Proven natural occlusion passes without revealing hidden limbs. Rounded white filled hands and feet are valid; extra limbs, pointed hands, fingers, and prop fusion remain failures. Each slot allows at most three generations: original, targeted repair, then full regeneration. Stop on acceptance and deliver accepted images only; unresolved slots stay out of the guide.

For every accepted image, `guide.md` records its relative path, placement anchor, purpose, scene, action or emotion, visible result, accents, alt text, and actual final prompt. State that generation used text only and, if locally edited, record the failed candidate used as the edit input. Internal review evidence is not saved as a separate report.

### Installation and validation

Manage the global entry with SkillManager. Prerequisites: `skillmgr` installed, MySkills initialized, and Codex approved. This repository maintains one independently installable Skill, with no application build or running service. Run these commands from the repository root after validating and committing changes; uncommitted edits are not installed.

Register the source once, pinned to the current local commit:

```bash
skillmgr source add "$(pwd -P)" --name fantuan-illustration --revision "$(git rev-parse HEAD)"
skillmgr skill add fantuan-illustration fantuan-illustration-journey --agents codex
skillmgr plan
```

Confirm the plan only creates this Skill's Codex entry or safely retargets it to the new source, with no other changes or conflicts, then run:

```bash
skillmgr sync --apply
skillmgr explain fantuan-illustration-journey
```

The installed package lives at `~/MySkills/sources/fantuan-illustration/fantuan-illustration-journey`, and the Codex entry points there; the allowlist is only `codex`. An existing `~/MySkills/owned/fantuan-illustration-journey` original and its retired reference images may remain as an inactive copy, no longer used as the global source. Do not copy files into the Codex entry or manually change its link.

For later updates, validate and commit in this repository, explicitly update the pinned revision, then verify the source and entry:

```bash
skillmgr update fantuan-illustration --revision "$(git rev-parse HEAD)"
skillmgr explain fantuan-illustration-journey
skillmgr plan
```

Updating directly changes the linked source contents. Working-tree edits do not sync automatically, and no remote push is needed. Keep the local repository available for future updates.

Validate Skill structure:

```bash
python3 "$HOME/.codex/skills/.system/skill-creator/scripts/quick_validate.py" fantuan-illustration-journey
```

Also validate the global package after installation:

```bash
python3 "$HOME/.codex/skills/.system/skill-creator/scripts/quick_validate.py" "$HOME/.codex/skills/fantuan-illustration-journey"
```

This checks structure only. Generated images still require pixel and style review.

[中文](#中文) · [Back to top](#小饭团的奇妙之旅--fantuan-illustration-journey)
