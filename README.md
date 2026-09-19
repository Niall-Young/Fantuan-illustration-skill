# 小饭团的奇妙之旅 / Fantuan Illustration Journey

[中文](#中文) | [English](#english)

<a id="中文"></a>
## 中文

把文章、Markdown、PRD、活动物料或粘贴文本转成小饭团正文插图：阅读原文、规划插入位置、设计场景、生成并验收图片，输出 `images/` 和 `guide.md`。

### 固定 IP 与视觉语言

- 用户于 2026-09-19 提供的 **8 张 IP 参考**已原样纳入 [参考资产目录](fantuan-illustration-journey/assets/mascot/user-approved/)，保留透明通道；[manifest](fantuan-illustration-journey/assets/mascot/manifest.json) 记录路径、用途、尺寸与 SHA-256。
- 包含正面、背面、左前斜视、朝左侧视、右前斜视、挥手、画画、思考。默认选一张匹配视角，必要时加一张动作参考；[选图表](fantuan-illustration-journey/references/character-spec.md#选图表) 说明用途。画画图只在画画场景使用。
- 这套图是角色造型和手绘特征依据，场景线宽由固定风格图决定：保留开放弯手、短圆白色手脚、颗粒黑线和淡桃粉腮红；背面无海苔。动作、表情、道具和合理遮挡可随场景变化。
- 另将此次用户提供的 [画画横图](fantuan-illustration-journey/assets/style/user-drawing-style.png) 用作整幅笔触与留白参照。默认同时输入一张身份图和这张风格图：角色轮廓稍重，道具与基线更细，干笔局限于少量局部。风格图不覆盖身份，不复制其纸笔花、场景或比例。
- 新生成文章插图为 **16:9、不透明白底、平面黑色手绘、少量粉彩、大量留白、水平基线**，无文字、标志或水印。角色与道具风格一致，不做 3D、渐变或厚重阴影。
- 用意象、情绪和角色互动表达文章，不生成流程图、节点链、步骤箭头或对比卡片；不把参考的纸笔、花或动作符号搬进无关场景。

旧 `source.png`、`front-v3.png`、派生参考和总览保留为历史文件，均不用于生成或审查。当前无需补齐旧 14 张计划，也不重新校准或重画用户 IP。本次重新核验了 8 张仓库参考的哈希、尺寸与透明通道，并进行了文章配图测试；发现角色轮廓过粗与风格漏检后，修订了线宽约束和证据要求。单张修复效果不代表跨场景稳定性。

### 提示词与历史示例

[当前提示词模板](fantuan-illustration-journey/references/fantuan-style.md#生图提示词模板) · [历史图片及完整提示词](guide.md)

首次生图使用明确区分身份图与风格图的英文模板，比例为 16:9，替换视角、参考用途和场景描述；不追加整套四肢验收规则。验收时按相同身体高度比较身份造型，再对照固定风格图逐处记录肩部、侧腹、手脚的线宽和复描证据。身体持续过粗时，不能仅因道具更细或角色身份通过就接受。用户反馈证实漏检时撤销错误通过，剩余修复仍计入每槽三次上限。当前修订包含一次减细线条编辑验证；新首次生成模板的跨场景稳定性尚未验证。

历史示例位于安装包之外，不证明当前固定角色版本的生成效果，也不作为新角色的身份来源。当前角色规范见 [固定角色规范](fantuan-illustration-journey/references/character-spec.md)，可用单图与路径由安装包内的 `assets/mascot/manifest.json` 声明。

### 使用

在具备 Image Gen 能力的 Codex 中调用 `$fantuan-illustration-journey`，提供完整原文，例如“给这篇文章配图”或“create article illustrations”。没有生图能力时，只做文字规划并说明阻碍，不假称完成图片。

入口 [SKILL.md](fantuan-illustration-journey/SKILL.md) 负责读取顺序、文章规划、输入边界和交付。[场景方法](fantuan-illustration-journey/references/interaction-patterns.md) 负责表达与角色责任；[视觉规范](fantuan-illustration-journey/references/fantuan-style.md) 负责画面和提示词模板；[验收协议](fantuan-illustration-journey/references/mascot-quality-gate.md) 统一定义角色身份、像素证据、风格判定与重试。显示元数据位于 [openai.yaml](fantuan-illustration-journey/agents/openai.yaml)。

候选先留在临时位置，查看原始像素及必要放大，对照所选用户 IP 图检查身份和笔触，分别记录两手两脚、场景联动和风格证据。当前参考里的开放 C/U 弯手、贴脸手、圆钝凸起、背面无海苔与透明通道是有效设定；不套用旧基准规则反向修改参考。自然遮挡不要求补画，额外肢体、长臂、写实多指手和道具融合仍需修复。每槽最多三次生成，全部通过即停止，只交付通过图片。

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

### Fixed IP and visual language

- The **eight IP references supplied by the user on 2026-09-19** are copied unchanged into the [reference asset directory](fantuan-illustration-journey/assets/mascot/user-approved/), including alpha channels. The [manifest](fantuan-illustration-journey/assets/mascot/manifest.json) records paths, uses, dimensions and SHA-256 hashes.
- They cover front, back, left three-quarter, left-facing profile, right three-quarter, waving, drawing and thinking. Select one matching view by default, optionally adding one pose reference; see the [selection table](fantuan-illustration-journey/references/character-spec.md#选图表). Use the drawing reference only for drawing scenes.
- These images define identity and hand-drawn features; the fixed style image defines scene stroke weight: preserve open curved hands, short rounded white limbs, textured black lines and peach-pink cheeks. The back has no nori. Actions, expressions, props and natural occlusion may change with the scene.
- The user's newly supplied [drawing banner](fantuan-illustration-journey/assets/style/user-drawing-style.png) separately defines scene-level strokes and whitespace. By default, pass one identity image and this style image: a slightly heavier mascot contour, finer prop and baseline strokes, and localized dry-ink variation. It does not override identity or supply props, scene content or aspect ratio.
- Generated article illustrations use **16:9, opaque white backgrounds, flat black hand-drawn lines, tiny pastel accents, generous whitespace and a horizontal baseline**, without text, logos or watermarks. Mascot and props share the style, without 3D, gradients or heavy shadows.
- Express article ideas through emotion and physical interaction, not flowcharts, node chains, step arrows or comparison cards. Do not transfer reference pencils, flowers or gesture marks into unrelated scenes.

Old `source.png`, `front-v3.png`, derivatives and overviews remain historical files, excluded from generation and review. There is no requirement to complete the old 14-image plan or recalibrate/redraw the approved IP. This update rechecked hashes, dimensions and alpha channels of all eight repository references and exercised article illustration generation. Excessive contour weight and a missed style failure led to revised stroke guidance and evidence requirements. A successful individual correction does not establish consistency across scenes.

### Prompts and historical examples

[Current prompt template](fantuan-illustration-journey/references/fantuan-style.md#生图提示词模板) · [Historical images and complete prompts](guide.md)

Initial generation uses an English template with distinct identity and style reference roles at 16:9, replacing the view, reference roles and scene. Do not append the full limb-review protocol. Compare identity at equal body height, then compare shoulders, flanks and limbs against the fixed style image and record stroke-width and retracing evidence. Finer props or an identity pass cannot excuse persistently heavy body outlines. When user feedback confirms a missed failure, revoke the incorrect pass; repairs still count toward the original three-attempt limit. This revision includes one stroke-thinning edit check; consistency of the revised initial-generation template across scenes remains unverified.

Historical examples remain outside the installable package; they do not validate the current fixed character or define its identity. See the [character specification](fantuan-illustration-journey/references/character-spec.md); `assets/mascot/manifest.json` lists available individual references and their paths inside the package.

### Usage

Invoke `$fantuan-illustration-journey` in Codex with Image Gen available and provide the full source, for example “给这篇文章配图” or “create article illustrations”. Without generation capability, deliver text planning and explain the blocker; never claim images were generated.

The [entrypoint](fantuan-illustration-journey/SKILL.md) owns reading order, article planning, input boundaries, and delivery. [Scene planning](fantuan-illustration-journey/references/interaction-patterns.md) owns expression and mascot responsibility; [visual rules](fantuan-illustration-journey/references/fantuan-style.md) own art direction and the prompt template; the [review protocol](fantuan-illustration-journey/references/mascot-quality-gate.md) is the authority for mascot identity, pixel evidence, style verdicts, and retries. UI metadata lives in [openai.yaml](fantuan-illustration-journey/agents/openai.yaml).

Keep candidates temporary. Inspect original pixels and necessary enlargements, compare identity and strokes with selected user IP references, and document both arms, both feet, interaction and style. Open C/U-shaped hands, cheek-touching hands, rounded protrusions, a plain back and transparent reference backgrounds are valid design choices; do not use old baseline rules to redraw the references. Natural occlusion does not require revealing hidden limbs. Extra limbs, long arms, realistic multi-finger hands and prop fusion still require repair. Each slot allows three attempts at most; stop once all checks pass and deliver accepted images only.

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
