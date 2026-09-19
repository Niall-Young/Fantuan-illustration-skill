# 小饭团的奇妙之旅 / Fantuan Illustration Journey

[中文](#中文) | [English](#english)

<a id="中文"></a>
## 中文

这个仓库维护可独立安装的 [小饭团文章配图 Skill](fantuan-illustration-journey/SKILL.md)。用户提供文章链接、文件或正文后，Skill 读取正文、确定配图位置、生成图片，并交付图片与 `guide.md` 插入指南。它不会自行修改或发布原文章。

### 当前生图方式

每张图都将[用户提供的三视图](fantuan-illustration-journey/assets/mascot-three-views.png)作为图像参考输入，以它确定小饭团形象和笔触。`SKILL.md` 包含配套的简短提示词；只将画面描述替换到 `「内容」`，其余文字保持原样。画面为 16:9 白底横幅，主体缩小并集中在下方；周围元素采用比饭团外轮廓更细、更轻的干涩黑墨线条。除饭团腮红外，道具默认黑白；仅在场景明确需要时，为一个小的强调元素使用鲜亮颜色。

每张候选图和修复图都由 GPT-5.6 Luna（medium）sub agent 对照实际图片与三视图检查。检查员先判断画面是站立、坐地、迈步、有意腾空，还是下半身被前景平面遮住，再检查可见脚型、身体承重、四肢连接和动作接触。可见的站立脚需要较扁且落地；坐地允许朝前的圆脚掌，但可见的身体下缘须稳定接地；迈步或腾空须有相应的支撑或运动线索。桌面等前景平面真实截断下半身轮廓时，双脚可以完全不可见，不据此判缺脚或悬空；单独一条地面线不算遮挡。明显的结构、姿态或动作矛盾不通过；正常尺寸下不影响辨认的手绘小瑕疵可通过并记录。主 agent 负责修图或重生：首张图之外，每个槽位最多再尝试 3 轮。只要一批中有通过图，就交付通过部分并说明缺图；只有整批全部失败，才最多再独立重生 3 批，每批仍允许单张最多 3 轮修复。额外 3 批仍无一张通过时停止并报错。旧的身份、肢体或风格验收协议不作为当前流程依据。

每份插入指南只记录通过检查的图片路径、准确的正文插入锚点、画面描述和 alt text，保留原计划的编号。文章来源由用户决定，不限定平台。

### 使用方法

在已安装此 Skill 的环境中，调用 `$fantuan-illustration-journey` 并提供文章链接、文件或正文。生成结果是图片文件及标明正文插入位置的 `guide.md`。

### 仓库内容与验证

- `fantuan-illustration-journey/`：当前可安装的 Skill。
- `fantuan-illustration-journey/assets/mascot-three-views.png`：当前生图必需的角色参考图。
- `archive/legacy-skill-assets/`：以前使用的角色和画风参考资产，仅供历史查看。
- `output/`：本地生成结果，已被 Git 忽略；既有输出仍保留在本机，历史版本可从 Git 历史查看。根目录的 `images/` 和 `guide.md` 是历史示例与测试产物，不是当前生图输入。

在仓库根目录验证 Skill 结构：

```bash
python3 "$HOME/.codex/skills/.system/skill-creator/scripts/quick_validate.py" fantuan-illustration-journey
```

仓库修改不会自动更新已经安装的全局 Skill；本次重构只作用于此仓库。

[English](#english)

<a id="english"></a>
## English

This repository maintains the independently installable [Fantuan article illustration Skill](fantuan-illustration-journey/SKILL.md). Given an article link, file, or pasted text, the Skill reads the article, chooses insertion points, generates images, and delivers them with a `guide.md` insertion guide. It does not edit or publish the source article.

### Current image generation

Each image uses the [user-provided three-view sheet](fantuan-illustration-journey/assets/mascot-three-views.png) as an image reference for the mascot's identity and ink style. `SKILL.md` contains the accompanying short prompt; replace only `「内容」` with the scene description and keep all other text unchanged. The output is a 16:9 white banner with a smaller scene near the bottom. Surrounding elements use finer, lighter dry black ink lines than the mascot's outer contour. Props stay black and white apart from one bright, small accent when the scene explicitly calls for it; the mascot keeps its soft blush.

A GPT-5.6 Luna subagent at medium reasoning reviews every candidate and repaired image against the actual image and three-view sheet. It first identifies whether the image depicts standing, sitting on the ground, stepping, intentional airborne motion, or a lower body hidden by a foreground plane, then checks visible foot shape, weight support, limb attachment, and action contact. Visible standing feet should be flatter and planted; sitting may show round forward-facing soles when the visible body base is grounded; stepping or airborne poses need matching support or motion cues. A tabletop or similar foreground plane may hide both feet completely when its edge actually cuts off the lower body contour; missing feet or floating cannot be inferred from that occlusion. A ground line alone is not an occluder. Clear structural, pose, or action contradictions fail; small drawing imperfections that do not affect recognition at normal display size may pass with a note. The main agent handles edits or regeneration: each slot gets up to three attempts after its first candidate. If any image in a batch passes, deliver the passing images and report the missing slots. Only an entirely failed batch triggers up to three new independent batches; each new batch again allows up to three repairs per image. If all three extra batches still have no passing image, stop and report an error. The former identity, limb, and style review protocol is not used as the current workflow.

Each insertion guide lists only passing images, with their original slot numbers, image paths, exact article insertion anchors, scene descriptions, and alt text. The user chooses the article source; the Skill is not tied to a platform.

### Usage

In an environment where this Skill is installed, invoke `$fantuan-illustration-journey` with an article link, file, or pasted text. The result is a set of image files and a `guide.md` that identifies where each image belongs in the article.

### Repository contents and validation

- `fantuan-illustration-journey/`: the current installable Skill.
- `fantuan-illustration-journey/assets/mascot-three-views.png`: the required mascot reference for current generation.
- `archive/legacy-skill-assets/`: earlier character and style reference assets, kept for historical inspection only.
- `output/`: local generated results ignored by Git; existing files remain on disk, and past versions remain available in Git history. Root `images/` and `guide.md` are historical examples and test artifacts, not inputs to the current prompt.

Validate the Skill structure from the repository root:

```bash
python3 "$HOME/.codex/skills/.system/skill-creator/scripts/quick_validate.py" fantuan-illustration-journey
```

Repository changes do not automatically update an installed global Skill. This refactor applies only to this repository.

[中文](#中文)
