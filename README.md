# 小饭团的奇妙之旅 / Fantuan Illustration Journey

[中文](#中文) | [English](#english)

<a id="中文"></a>
## 中文

用纯提示词把文章、Markdown、PRD 或粘贴文本变成小饭团正文插图，交付 `images/` 与 `guide.md`。

### 角色与画风

- 固定角色来自[文字规范](fantuan-illustration-journey/references/character-spec.md)：白色圆润三角身体、小黑椭圆眼与 w 形嘴、淡桃粉腮红、前下方海苔、两只短圆白手和两只小圆脚。姿势、视角、情绪与合理遮挡可以变化。
- 16:9 不透明白底，黑色手绘线，大量留白，一条水平基线；少量粉彩，无文字、标志或水印。
- 黑色蜡笔／油性彩铅质感：细颗粒、笔画内细碎露白、自然粗糙边缘；角色轮廓较饱满，道具与基线更细。画面干净来自白底、留白和稀疏细节，不把笔触磨成光滑墨线。
- 每张只表达一个意图，由小饭团亲自完成动作或承担情绪，不做流程图、节点链或比较卡片。

### 纯提示词输入

默认每次内置 Image Gen 调用只有 `prompt`，不提供 `referenced_image_paths` 或 `num_last_images_to_include`。重试也从文字重新生成，不把失败图传回去。只有用户明确要求编辑指定图片时才切换为图像编辑，并如实记录输入模式。

历史八张 IP 图和画风图原样保留在 `assets/`，manifest 标记为归档，默认不打开、不传入，也不是运行依赖。历史示例不证明当前纯提示词方案的稳定性。

[固定风格与角色提示词](fantuan-illustration-journey/references/fantuan-style.md#固定风格与角色提示词)从用户提供的画画场景反推，固定蜡笔质感和小饭团身份；画布、构图与具体场景单独添加，输出仍为 16:9。此版本仅完成文字推导，尚未生图测试；不继承之前的风格通过结论。重试仅针对确证问题。

用户提供的风格对照仅由隔离验收者查看，不进入生成者上下文。基准三次失败则停止文章配图并交付失败证据；少量样本不证明稳定性。

### 使用与验证边界

调用 `$fantuan-illustration-journey` 并提供正文。入口 [SKILL.md](fantuan-illustration-journey/SKILL.md) 路由到[场景方法](fantuan-illustration-journey/references/interaction-patterns.md)、[角色规范](fantuan-illustration-journey/references/character-spec.md)、[视觉模板](fantuan-illustration-journey/references/fantuan-style.md)和[验收协议](fantuan-illustration-journey/references/mascot-quality-gate.md)。

候选保留在临时目录。打开当前像素及必要放大，独立检查身份与逐侧手脚，另行检查场景接触、结果和笔触。自然遮挡不要求补画；每槽最多三次，只有全部通过才进入正式图片目录。规则通过不等于用户审美认可，也不保证跨场景一致性。

用户要求不带历史重新测试时，用无会话历史的独立执行者，只提供当前文字 skill 与正文；不提供旧图、旧提示词或旧结论。只有用户明确要求才能开始新一轮，不能以此绕过三次上限。

`guide.md` 记录图片、插入锚点、用途、动作或情绪、可见结果、配色、alt text、完整最终提示词、尝试次数与实际生成模式。测试另保存调用参数名和像素证据。未获授权不插入或发布原文。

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

[本轮原提示词测试记录](output/clean-doodle-2026-09-19/test-record.md)保留真实调用、三次候选与独立审核；基准未通过时不继续生成文章图。

[English](#english) · [返回顶部](#小饭团的奇妙之旅--fantuan-illustration-journey)

<a id="english"></a>
## English

Create Fantuan article illustrations from text-only prompts using articles, Markdown, PRDs or pasted text, and deliver `images/` plus `guide.md`.

### Character and visual language

- The [text specification](fantuan-illustration-journey/references/character-spec.md) defines a white rounded triangular body, tiny black oval eyes and a small w-shaped mouth, peach cheeks, a lower-front nori patch, two short rounded white hands and two small round feet. Pose, view, emotion and natural occlusion may vary.
- Use 16:9 opaque white banners, black hand-drawn lines, generous whitespace, a horizontal baseline and tiny pastel accents, without text, logos or watermarks.
- Use black wax-crayon or soft wax-based colored-pencil texture: fine grain, tiny white flecks within marks and naturally rough edges, with fuller mascot contours and finer prop lines. White space and sparse detail keep the composition clean without smoothing away the stroke texture.
- One idea per scene, with Fantuan performing the action or carrying the emotion; no flowcharts, node chains or comparison cards.

### Text-only inputs

Each built-in Image Gen call contains only `prompt`, omitting both `referenced_image_paths` and `num_last_images_to_include`. Retries also regenerate from text without feeding failed candidates back in. Switch to image editing only when the user explicitly requests an edit to a supplied image, and record the actual input mode.

The eight historical IP images and style image remain unchanged in `assets/`, marked as archives in their manifests. Do not open or pass them by default; they are not runtime dependencies. Historical examples do not validate the current text-only approach.

The [fixed style and identity prompt](fantuan-illustration-journey/references/fantuan-style.md#固定风格与角色提示词) is inferred from the user's drawing-scene reference. It fixes the crayon texture and mascot identity; canvas, composition and scene are added separately, retaining 16:9 output. This text revision has not been generation-tested and does not inherit earlier style passes. Retries address proven failures only.

User-supplied style references are visible only to isolated reviewers, never to generators. Stop article generation if the baseline fails three attempts and deliver failure evidence. A few samples do not prove stability.

### Usage and validation limits

Invoke `$fantuan-illustration-journey` with article text. The [entrypoint](fantuan-illustration-journey/SKILL.md) routes to [scene planning](fantuan-illustration-journey/references/interaction-patterns.md), [character specification](fantuan-illustration-journey/references/character-spec.md), [visual template](fantuan-illustration-journey/references/fantuan-style.md) and [review protocol](fantuan-illustration-journey/references/mascot-quality-gate.md).

Keep candidates temporary. Inspect current pixels and necessary enlargements, independently review identity and each limb, then separately check contact, visible results and strokes. Natural occlusion does not require revealing hidden limbs. Allow at most three attempts per slot and deliver only candidates passing every check. A rule pass does not imply user approval or guarantee cross-scene consistency.

When the user requests a fresh test without history, use an independent executor with no conversation history, supplied only with the current text skill and article. Exclude prior images, prompts and conclusions. Only an explicit user request authorizes a new round; do not use rounds to evade retry limits.

The guide records images, placement, purpose, action or emotion, visible results, accents, alt text, complete final prompts, attempt counts and actual generation mode. Tests also retain invocation argument names and pixel evidence. Do not insert into or publish the article without authorization.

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

The [original-prompt test record](output/clean-doodle-2026-09-19/test-record.md) retains actual calls, three candidates and independent reviews. Article generation stops when the baseline does not pass.

[中文](#中文) · [Back to top](#小饭团的奇妙之旅--fantuan-illustration-journey)
