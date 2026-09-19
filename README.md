# 小饭团的奇妙之旅 / Fantuan Illustration Journey

[中文](#中文) | [English](#english)

<a id="中文"></a>
## 中文

把文章、Markdown、PRD、活动物料或粘贴文本转成小饭团正文插图：阅读原文、规划插入位置、设计场景、生成并验收图片，输出 `images/` 和 `guide.md`。

### 新版视觉语言

- 默认 **16:9、白底、黑色手绘线条、极少量粉彩点缀**，大量留白、简单水平基线、无文字/标志/水印。
- 小饭团与所有道具统一使用平面线稿；没有立体物件、纸片渲染、渐变和厚重投影。允许原图式少量贴地水平短线。
- 主打意象、情绪和角色与物件的联动，可以略带笨拙幽默；不生成流程图、节点链路、箭头步骤或对比卡片。
- 新版角色采用圆润三角白色身体、黑色海苔、短圆白色小手脚和简笔表情。以固定参考锁定造型，动作、朝向、情绪与合理遮挡可以变化。海苔从正面包底，在背面延伸较短的一段。
- 审查始终对照用户原图；常规生图只输入一张有效的无道具单角色参考，完整原始场景不再传给生成器。动作与道具由文章决定，总览与历史成图不作为身份参考。

参考包目标为 14 张独立 PNG，覆盖 6 个视角、4 个姿势和 6 个表情；站立与平静可复用正面。实际通过资产以 `assets/mascot/manifest.json` 为准，未解决项不能用旧版填补。三张 16:9 总览只排列已通过单图。原图随包安装，永久高于派生图。维护基准时可用原图；常规生成只用 manifest 明确允许的干净单图。

2026-09-19：用户否定旧正面手部后，撤销旧基准及整套依赖参考的可用状态，保留历史文件；当前仅 [手部修正版](fantuan-illustration-journey/assets/mascot/front-v3.png) 通过重新审核，其余 13 张单图与三张总览仍停用，未重测文章场景；以 manifest 为准。新增手与身体分界、手脚分离和附着对象检查，并限制道具的纹理与排线。详见 [校准记录](fantuan-illustration-journey/references/calibration-record.md)。

### 提示词与历史示例

[当前提示词模板](fantuan-illustration-journey/references/fantuan-style.md#生图提示词模板) · [历史图片及完整提示词](guide.md)

首次生图使用用户指定的固定英文模板，比例为 16:9，替换场景描述并加简短角色参考说明；不追加整套四肢验收规则。

历史示例位于安装包之外，不证明当前固定角色版本的生成效果，也不作为新角色的身份来源。当前角色规范见 [固定角色规范](fantuan-illustration-journey/references/character-spec.md)，可用单图与路径由安装包内的 `assets/mascot/manifest.json` 声明。

### 使用

在具备 Image Gen 能力的 Codex 中调用 `$fantuan-illustration-journey`，提供完整原文，例如“给这篇文章配图”或“create article illustrations”。没有生图能力时，只做文字规划并说明阻碍，不假称完成图片。

入口 [SKILL.md](fantuan-illustration-journey/SKILL.md) 负责读取顺序、文章规划、输入边界和交付。[场景方法](fantuan-illustration-journey/references/interaction-patterns.md) 负责表达与角色责任；[视觉规范](fantuan-illustration-journey/references/fantuan-style.md) 负责画面和提示词模板；[验收协议](fantuan-illustration-journey/references/mascot-quality-gate.md) 统一定义角色身份、像素证据、风格判定与重试。显示元数据位于 [openai.yaml](fantuan-illustration-journey/agents/openai.yaml)。

候选先留在临时位置。每张查看原始像素，对照用户原图单独检查忠实度，再检查身份，分别记录两手两脚的证据，并检查场景联动和风格；自然遮挡允许通过，不为展示肢体而补画。新版白色圆手脚不因闭合填充判错，但额外肢体、尖手、手指及道具融合仍不通过。每个槽位最多三次生成：原始生成、针对失败局部修复、整图重生。通过后立即停止，只交付通过图片，未解决槽位不进入指南。

`guide.md` 包含每张通过图片的相对路径、插入锚点、用途、场景、动作或情绪、可见结果、配色、alt text 和实际最终提示词；记录实际角色参考，若有局部编辑则记录失败候选作为编辑输入。内部逐字段证据默认不另存；明确要求测试时提供简短结果。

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
- The mascot and every prop share flat line art, without rendered 3D objects, paper-cut depth, gradients, or heavy shadows. Sparse horizontal grounding strokes from the original style are allowed.
- Express ideas through physical interaction or emotion, with gentle clumsy humor. Do not generate flowcharts, node chains, step arrows or comparison cards.
- The source-calibrated mascot has a rounded triangular white body, black nori, short round white limbs, and simple expressive features. Fixed references anchor its identity while pose, facing, emotion and natural occlusion may vary. The nori wraps under the body and extends a shorter distance up the back.
- Review always compares with the user original. Routine generation receives only one eligible prop-free character reference, without the full original scene. Article meaning determines actions and props. Overview boards and historical scenes never define identity.

The reference package targets 14 individual PNGs covering 6 views, 4 poses and 6 expressions; standing and calm may reuse the front. `assets/mascot/manifest.json` is authoritative for accepted assets and unresolved slots; rejected legacy images cannot fill gaps. Three 16:9 overviews arrange only approved singles. The bundled user original permanently outranks derivatives and may be supplied for baseline maintenance. Routine generation uses only clean singles explicitly enabled in the manifest.

2026-09-19: user feedback invalidated the old front-arm review. The old baseline and dependent references are no longer eligible; historical files remain preserved. Only the [corrected front](fantuan-illustration-journey/assets/mascot/front-v3.png) has passed re-review; the other 13 singles and three overviews remain disabled. Article scenes have not been retested. Consult the manifest for current assets. Review now checks body/arm boundaries, hand/foot separation and actual attachment, with stricter limits on prop texture and hatching. See the [calibration record](fantuan-illustration-journey/references/calibration-record.md).

### Prompts and historical examples

[Current prompt template](fantuan-illustration-journey/references/fantuan-style.md#生图提示词模板) · [Historical images and complete prompts](guide.md)

Initial generation uses the user's fixed English template at 16:9, replacing the scene description and adding a short identity-reference instruction. Do not append the full limb-review protocol.

Historical examples remain outside the installable package; they do not validate the current fixed character or define its identity. See the [character specification](fantuan-illustration-journey/references/character-spec.md); `assets/mascot/manifest.json` lists available individual references and their paths inside the package.

### Usage

Invoke `$fantuan-illustration-journey` in Codex with Image Gen available and provide the full source, for example “给这篇文章配图” or “create article illustrations”. Without generation capability, deliver text planning and explain the blocker; never claim images were generated.

The [entrypoint](fantuan-illustration-journey/SKILL.md) owns reading order, article planning, input boundaries, and delivery. [Scene planning](fantuan-illustration-journey/references/interaction-patterns.md) owns expression and mascot responsibility; [visual rules](fantuan-illustration-journey/references/fantuan-style.md) own art direction and the prompt template; the [review protocol](fantuan-illustration-journey/references/mascot-quality-gate.md) is the authority for mascot identity, pixel evidence, style verdicts, and retries. UI metadata lives in [openai.yaml](fantuan-illustration-journey/agents/openai.yaml).

Keep candidates temporary. Inspect original pixels, check source fidelity separately from identity, independently document both arms and both feet, and check scene interaction and style separately. Proven natural occlusion passes without revealing hidden limbs. Rounded white filled hands and feet are valid; extra limbs, pointed hands, fingers, and prop fusion remain failures. Each slot allows at most three generations: original, targeted repair, then full regeneration. Stop on acceptance and deliver accepted images only; unresolved slots stay out of the guide.

For every accepted image, `guide.md` records its relative path, placement anchor, purpose, scene, action or emotion, visible result, accents, alt text, and actual final prompt. Record the actual identity references and, if locally edited, the failed candidate used as the edit input. Detailed internal evidence is not normally saved; an explicit test request receives a concise test result.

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
