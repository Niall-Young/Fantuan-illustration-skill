# 小饭团的奇妙之旅 / Fantuan Illustration Journey

这是一个 Codex skill，用于把文章、Markdown、PRD、活动物料或粘贴文本转换成一组“小饭团”正文配图。它不是通用生图提示词包，而是一个完整流程：读原文、选择插图位置、规划每张图、使用固定小饭团参考图生成图片，并输出 `guide.md` 放置说明。

[中文](#中文) | [English](#english)

---

<a id="中文"></a>
## 中文

### 项目结构

```text
fantuan-illustration-journey/
  SKILL.md
  agents/openai.yaml
  assets/
    fantuan-character-model-sheet.png
    fantuan-character-reference.png
  references/
    interaction-patterns.md
    mascot-quality-gate.md
    fantuan-style.md
```

- `SKILL.md`：Codex 实际读取的技能入口。frontmatter `description` 是最重要的触发表面。
- `agents/openai.yaml`：Codex UI 里的展示名、短描述和默认提示。
- `assets/fantuan-character-model-sheet.png`：固定小饭团 IP/三视图/肢体结构参考图，生图前优先加载或附加。
- `assets/fantuan-character-reference.png`：固定小饭团正面身份参考图，用于锁定脸、海苔、线条和颜色。
- `references/interaction-patterns.md`：把文章认知锚点转成物理动作、空间关系和可见结果的互动构图方法。
- `references/mascot-quality-gate.md`：用独立检查者和逐臂像素证据验收客观 IP 结构，并驱动“局部修复 → 整图重生”的有限重试。
- `references/fantuan-style.md`：完整视觉风格、角色锁定和提示词模板。

### 适用触发词

这个 skill 应该在用户要求“给文章配图”时优先于通用 image generation 使用。典型触发包括：

- `给文章配图`
- `给这篇文章做插图/配图`
- `按文章结构生成一组图`
- `为正文插图`
- `create article illustrations`
- `make images for an article`
- 把粘贴文本、Markdown、PRD 或活动物料转成正文插图

如果这些表达没有触发 skill，优先检查 `SKILL.md` frontmatter 的 `description`，因为正文内容只有在 skill 已经触发后才会被加载。

### 必要能力

完整使用这个 skill 需要 Image Gen 能力。

- Codex 环境需要可用的 Image Gen skill/tool，例如 `$imagegen` 或 `image_gen`。
- 没有 Image Gen 时，只能完成文章分析、插图规划和 `guide.md`，不能实际生成图片。
- 不要在没有生图能力时假装图片已经生成。
- 如果生图工具无法读取本地参考图，应先说明稳定角色需要 `assets/fantuan-character-model-sheet.png` 和 `assets/fantuan-character-reference.png`；只有在用户接受角色漂移风险时，才继续文本-only 方案。

### 默认输出

```text
images/
  fantuan-illustration-01.png
  fantuan-illustration-02.png
guide.md
```

`guide.md` 需要逐张说明图片路径、建议插入位置、图片用途、场景/故事、小饭团动作、参考图使用说明、场景提示词说明、可选文字、alt text 和提示词摘要。

### 视觉规则

默认比例为 `16:9`，背景固定为浅灰色 `#F4F4F2`。

画面语言是白底注释式故事板，而不是封面图、海报、复杂场景或浮岛插画。根据文章片段选择：

- `single-node focus`：一个概念或一个焦点节点。
- `two-node contrast`：两个对比节点。
- `multi-node journey`：3-5 个流程、时间线或因果节点。

可使用小物件、纸条、胶带、彩色圆点、红色下划线、少量手写批注，以及必要时的手绘连接线。连接线不是每张图都必须有；只有流程、时间线、对比或因果关系需要时才使用。

小饭团必须保持固定身份：

- 使用 `assets/fantuan-character-model-sheet.png` 作为 IP/三视图/肢体结构参考图。
- 使用 `assets/fantuan-character-reference.png` 作为正面身份参考图。
- 三视图图只用于理解角色结构，不是正文插图构图；最终每张正文插图默认只出现 1 个小饭团，不要复制三视图里的多个饭团。
- 小饭团保持平面 2D 插画角色；内容节点、纸片、胶带、图钉/圆点、道具必须是轻 3D cutout / soft 3D，能看到纸张厚度、层叠边缘、遮挡关系和柔和投影。
- 只有手写字、箭头、连接线、红线、动效线、纸片里的简笔符号等注释层可以是纯 2D；不要把整张图做成纯 2D 线稿或平面信息图。
- 锁定的是角色身份，不是固定站姿：身体轮廓语言、五官、海苔、平面线条风格和肢体数量保持一致；朝向、身体角度、重心、景深位置、接触、重叠和遮挡可以随动作变化。
- 保持同一个圆润三角饭团身体、点状眼睛、下方海苔块、短小黑线手和两个 tiny black line feet。
- 每张图都要先写清楚小饭团的动作动词、身体与节点的空间关系、视角、手脚使用、接触点和遮挡关系。总计保持 2 条短线手和 2 条短线脚；这是角色结构预算，不是可见数量要求。侧面或前景遮挡时，远侧肢体可以自然不可见，不得为了展示两只手而补画。连接线和动效线不能贴到身体上读成额外肢体，但命名明确的道具可以在清晰接触点与手臂重叠。
- 允许伸手、推、拉、支撑、拿轻纸片、探头、跨越、爬低矮卡片堆、平衡、跳跃、滑动、坐在纸片边缘、抱住节点、展开胶带和穿行于节点之间。通过重叠表示抓握，不生成手指或人手。
- 不要在提示词里生成长人形手臂、第三只胳膊、重复胳膊线、手指、手套、鞋、椭圆脚、第三只脚、长人形腿、3D 饭团、服装或配饰。不要把复杂动作全部转移给道具，导致小饭团反复站在旁边观察。
- 生图前按“认知锚点 → 物理动词 → 低复杂度道具 → 可见结果”规划互动。如果从文字场景里删掉小饭团后核心隐喻仍完整成立，就把决定性动作从箭头、机器或道具转交给小饭团。
- 小植物、小草、嫩芽、叶子可以作为文章隐喻出现在纸片、便签或节点内部；只禁止草地底座、浮岛、自然地形和风景化背景。

整体要像文章正文里的轻量插图：低视觉重量、低饱和、低对比、柔和阴影，并保留至少 55% 安静留白。

### 使用流程

1. 先读完整原文，不要直接生图。
2. 找出适合放图的位置：章节开头、关键概念转换、案例、总结或情绪节点。
3. 先写插图计划，再调用 Image Gen。把视觉质量要求前置为提示词约束；每张图至少规划插入锚点、图片用途、场景结构、小饭团的强动作动词、空间关系、接触/遮挡、动作结果、参考图使用方式、可选手写文字和 alt text。
4. 生图时加载或附加 `assets/fantuan-character-model-sheet.png` 和 `assets/fantuan-character-reference.png`，并在提示词里明确它们只用于小饭团身份/结构参考，不复制三视图构图。
5. 使用文字提示描述场景规则，不加载额外场景参考图。
6. 每次候选图先写入临时路径，不直接进入正式 `images/`。
7. 打开候选图的最终原始像素；角色或手臂太小时先看局部放大。优先让全新独立检查者只接收当前图片、两张角色参考图和 `references/mascot-quality-gate.md`，不接收提示词、动作规划、生成者结论或上一轮 `PASS`。
8. 检查者必须填写内部逐臂证据表：屏幕左/右手臂分别记录状态、附着点、终点、开放单线/闭合填充几何、颜色和遮挡证据。默认 `FAIL`；字段不确定、存在失败代码或只有自由文本结论都不能通过。
9. 自然遮挡可由三种像素关系证明：手臂线条进入遮挡物；前景道具完整覆盖远侧附着区和短臂路径；侧视/3/4 视角中身体完整隐藏远侧区域。前景道具完整覆盖时不要求看到入口线条，但必须记录重叠边界、覆盖区域和视角/接触关系。仅仅“没看到手”、道具在附近或画面模糊仍不能通过。
10. 合理遮挡通过后立即停止，不进入修复；通过后产生的任何补臂候选都按 `ATTEMPT_AFTER_PASS_INVALID` 丢弃。只有确有失败代码时才按固定顺序重试：第 1 次原始生成；第 2 次优先只编辑原图的角色肢体并保持构图、动作、文字和道具不变；再失败时第 3 次从原始提示词整图重生成，并加入当前失败代码的具体纠错。编辑不可用时，第 2 次可直接整图重生，总上限仍为 3 次。
11. 每次尝试都由新检查者从像素重新判断。只有通过的候选才复制或移动为 `images/fantuan-illustration-NN.png`；第 3 次仍失败的槽位不写入 `guide.md`，也不作为成功图片交付。
12. 内部证据不另存质量报告。所有通过的图片完成后再写 `guide.md`，最后直接输出通过图片的路径和说明文件。

### 安装和同步

Codex 自动发现的技能目录通常是：

```text
~/.codex/skills/fantuan-illustration-journey
```

如果只改了本仓库副本，当前线程或新线程不一定会使用到这些改动。同步到已安装 skill：

```bash
mkdir -p "$HOME/.codex/skills/fantuan-illustration-journey"
rsync -a fantuan-illustration-journey/ "$HOME/.codex/skills/fantuan-illustration-journey/"
```

同步后可检查关键文件是否一致：

```bash
cmp -s fantuan-illustration-journey/SKILL.md "$HOME/.codex/skills/fantuan-illustration-journey/SKILL.md"
cmp -s fantuan-illustration-journey/agents/openai.yaml "$HOME/.codex/skills/fantuan-illustration-journey/agents/openai.yaml"
```

如果已安装目录是 symlink，可以直接改源目录；如果是普通目录，需要同步。

### 验证

更新 `SKILL.md` 或 `agents/openai.yaml` 后，运行基础校验：

```bash
python3 "$HOME/.codex/skills/.system/skill-creator/scripts/quick_validate.py" fantuan-illustration-journey
```

如果出现 `Invalid YAML in frontmatter: mapping values are not allowed here`，通常是 `description` 里有中英文标点、冒号或复杂短语但没有整体加引号。把 `description` 写成 quoted YAML string 后再验证。

### 维护原则

- 触发词和使用场景要放在 `SKILL.md` frontmatter `description` 里，不要只写在正文。
- UI 可见的短描述和默认提示要同步更新 `agents/openai.yaml`。
- 长风格规则优先放在 `references/fantuan-style.md`，避免 `SKILL.md` 过长。
- 固定角色规则要围绕 model sheet、正面参考图和角色锁定，不要退回纯文字描述角色。
- 如果更新参考图，确保它仍然固定了小饭团的身体比例、短小黑线手和两个 tiny black line feet。

[English](#english) · [返回顶部](#小饭团的奇妙之旅--fantuan-illustration-journey)

---

<a id="english"></a>
## English

Fantuan Illustration Journey is a Codex skill for turning articles, Markdown, PRDs, campaign copy, or pasted text into quiet inline illustration packages. It reads the source, chooses placement anchors, plans each image, uses fixed mascot references, generates images, and writes placement guidance in `guide.md`.

### Project Structure

```text
fantuan-illustration-journey/
  SKILL.md
  agents/openai.yaml
  assets/
    fantuan-character-model-sheet.png
    fantuan-character-reference.png
  references/
    interaction-patterns.md
    mascot-quality-gate.md
    fantuan-style.md
```

- `SKILL.md` is the skill entry point. Its frontmatter `description` is the primary trigger surface.
- `agents/openai.yaml` contains the Codex UI name, short description, and default prompt.
- `assets/fantuan-character-model-sheet.png` is the primary mascot IP, view, and anatomy reference.
- `assets/fantuan-character-reference.png` locks the front-view face, nori patch, line style, and colors.
- `references/interaction-patterns.md` turns cognitive anchors into physical actions, spatial relationships, and visible consequences.
- `references/mascot-quality-gate.md` accepts objective mascot structure through an isolated reviewer and per-arm pixel evidence, then drives bounded edit-before-regenerate retries.
- `references/fantuan-style.md` contains the detailed visual rules and prompt pattern.

### Trigger Phrases

Use this skill before generic image generation when the user asks for article illustrations. Typical triggers include:

- `create article illustrations`
- `make images for an article`
- `给文章配图`
- `给这篇文章做插图/配图`
- `按文章结构生成一组图`
- turning pasted text, Markdown, a PRD, or campaign material into inline illustrations

If these requests do not trigger the skill, inspect the frontmatter `description` in `SKILL.md`; the body is loaded only after the skill triggers.

### Requirements

End-to-end use requires Image Gen, such as `$imagegen` or `image_gen` in Codex.

- Without Image Gen, produce only source analysis, an illustration plan, and `guide.md`; never claim images were generated.
- If the generation tool cannot read local references, explain that stable mascot output requires both reference PNGs. Continue with text-only generation only when the user accepts the identity-drift risk.

### Default Output

```text
images/
  fantuan-illustration-01.png
  fantuan-illustration-02.png
guide.md
```

For each image, `guide.md` records the file path, insertion location, purpose, scene, mascot action, reference usage, scene-prompt guidance, optional visible text, alt text, and prompt summary.

### Visual Rules

Use a `16:9` canvas with the exact background color `#F4F4F2`. Build a quiet annotated-whiteboard scene rather than a cover, poster, complex environment, or floating island. Choose the structure that matches the source moment:

- `single-node focus` for one concept or focal node
- `two-node contrast` for two contrasting ideas
- `multi-node journey` for a 3-5 step process, timeline, or causal sequence

Use small props, paper notes, tape, colored dots, red underlines, sparse handwriting, and connector lines only when the relationship needs them. Render content nodes and props as light cutout or soft-3D objects with paper thickness, layered edges, occlusion, and soft shadows. Keep 小饭团 and the annotation layer flat 2D. Do not turn plants or grass metaphors into scenic bases or landscapes. Preserve at least 55% calm negative space with low saturation and low contrast.

Lock mascot identity, not choreography:

- Use `assets/fantuan-character-model-sheet.png` for anatomy and IP identity, and `assets/fantuan-character-reference.png` for the front-view face, nori patch, line weight, and color identity.
- Keep exactly one recognizable rounded triangular mascot with the same dot-eye face, lower-front nori patch, flat line style, two short line arms, and two tiny line feet. This is a structural anatomy budget, not a requirement to show both arms; never add an arm only to make two arms visible.
- Let view, body angle, balance, depth placement, contact, overlap, and occlusion follow the action. Far-side limbs may be naturally hidden.
- Plan a strong action verb, spatial relationship, contact point, occlusion, and visible consequence. The mascot may reach, push, pull, brace, hold a light paper prop, peek, step over, climb a low card stack, balance, hop, slide, sit on a paper edge, hug a node, unroll tape, or thread between nodes.
- Show grip through simple overlap; never add fingers, human hands, extra limbs, long human-like legs, shoes, clothing, accessories, or a 3D mascot.
- Do not transfer all movement to props and repeatedly leave the mascot standing beside the content as a spectator.
- Before generation, plan each interaction as `cognitive anchor → physical verb → low-complexity prop → visible result`. If removing 小饭团 from the written scene leaves the core metaphor intact, transfer the decisive action from arrows, machines, or props to 小饭团.

### Workflow

1. Read the full source before generating anything.
2. Select placement anchors at section openings, concept transitions, examples, summaries, or emotional beats.
3. Plan each illustration, including its purpose, structure, strong mascot action, spatial relationship, contact/occlusion, visible result, reference usage, optional text, and alt text.
4. Load or attach both mascot reference PNGs and state that they control identity/anatomy only, not composition.
5. Describe the scene style in prompt text; do not load an additional scene reference.
6. Write every candidate to a temporary path rather than directly into formal `images/`.
7. Open the candidate's final original pixels and inspect a local enlargement when the mascot or either arm is too small. Prefer a fresh independent reviewer that receives only the current image, both mascot references, and `references/mascot-quality-gate.md`—never the prompt, action plan, generator conclusion, or an earlier `PASS`.
8. Require the internal per-arm evidence structure. For the screen-left and screen-right arms, record state, attachment, endpoint, open-stroke versus closed/filled geometry, color, and occlusion evidence. The default is `FAIL`; uncertain fields, any failure code, or a free-text-only conclusion cannot pass.
9. Accept three pixel-grounded occlusion modes: an arm line visibly enters an occluder; a foreground prop fully covers the projected far-side attachment and short-arm travel region; or a side/3/4 view places that region fully behind the body. Full prop cover does not require a visible entry line, but it must record the overlap boundary, covered region, and coherent view/contact geometry. Mere absence, adjacency, or blur is not proof.
10. Stop immediately when natural occlusion passes; discard any later arm-reveal candidate as `ATTEMPT_AFTER_PASS_INVALID`. Only real failures follow the retry order: Attempt 1 is the original generation; Attempt 2 edits only mascot limbs while preserving composition, action, text, and props; Attempt 3 regenerates the whole image from the original prompt with current code-specific corrections. If editing is unavailable, Attempt 2 may regenerate the image; the maximum remains three total attempts.
11. Use a new reviewer for every attempt. Move or copy only a passed candidate to `images/fantuan-illustration-NN.png`. After a third failure, omit the unresolved slot from `guide.md` and never deliver a rejected candidate as successful.
12. Keep evidence internal rather than creating a quality-report file. Write `guide.md` after accepted images are ready, then list only accepted image paths and the guide.

### Installation and Sync

Codex normally discovers the installed skill at:

```text
~/.codex/skills/fantuan-illustration-journey
```

Sync the repository copy to the installed copy:

```bash
mkdir -p "$HOME/.codex/skills/fantuan-illustration-journey"
rsync -a fantuan-illustration-journey/ "$HOME/.codex/skills/fantuan-illustration-journey/"
```

Then compare the key files:

```bash
cmp -s fantuan-illustration-journey/SKILL.md "$HOME/.codex/skills/fantuan-illustration-journey/SKILL.md"
cmp -s fantuan-illustration-journey/agents/openai.yaml "$HOME/.codex/skills/fantuan-illustration-journey/agents/openai.yaml"
```

If the installed directory is a symlink, edit the source directly. If it is a normal directory, sync it after repository changes.

### Verification

```bash
python3 "$HOME/.codex/skills/.system/skill-creator/scripts/quick_validate.py" fantuan-illustration-journey
```

An `Invalid YAML in frontmatter: mapping values are not allowed here` error usually means a complex `description` value needs to be quoted.

### Maintenance Principles

- Put trigger phrases in the `SKILL.md` frontmatter `description`, not only in its body.
- Keep `agents/openai.yaml` aligned with the skill's visible behavior.
- Keep detailed visual rules in `references/fantuan-style.md` so `SKILL.md` stays focused.
- Base identity rules on the model sheet and front-view reference rather than text-only character reconstruction.
- When reference assets change, preserve the rounded body proportions, short black line arms, and two tiny black line feet.

[中文](#中文) · [Back to top](#小饭团的奇妙之旅--fantuan-illustration-journey)
