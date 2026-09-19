# 小饭团的奇妙之旅 / Fantuan Illustration Journey

[中文](#中文) | [English](#english)

<a id="中文"></a>
## 中文

这个仓库维护可独立安装的 [小饭团文章配图 Skill](fantuan-illustration-journey/SKILL.md)。用户提供文章链接、文件或正文后，Skill 读取正文、确定配图位置、生成图片，并交付图片与 `guide.md` 插入指南。它不会自行修改或发布原文章。

### 当前生图方式

`SKILL.md` 包含唯一生图提示词。每张图只将画面描述替换到 `「内容」`，其余模板文字保持原样；场景内容单独换行并置于花括号中。Codex 版模板要求饭团的圆角三角外轮廓由连贯的黑墨手绘线构成，保持 16:9 白底、大量留白和少量粉彩点缀。运行流程不使用旧角色参考图，也没有旧的身份、肢体或风格验收协议。

每份插入指南逐张记录图片路径、准确的正文插入锚点、画面描述和 alt text。文章来源由用户决定，不限定平台。

### 使用方法

在已安装此 Skill 的环境中，调用 `$fantuan-illustration-journey` 并提供文章链接、文件或正文。生成结果是图片文件及标明正文插入位置的 `guide.md`。

### 仓库内容与验证

- `fantuan-illustration-journey/`：当前可安装的 Skill。
- `archive/legacy-skill-assets/`：以前使用的角色和画风参考资产，仅供历史查看。
- `output/`、根目录的 `images/` 和 `guide.md`：历史示例与测试产物，不是当前生图输入。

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

`SKILL.md` contains the sole image prompt. For each image, replace only `「内容」` with the scene description and keep all other template text unchanged; the scene occupies its own line inside braces. The Codex template calls for a continuous black ink contour around the mascot's rounded triangular body, with a 16:9 white banner, generous whitespace, and tiny pastel accents. The active workflow does not use the old character reference images or the former identity, limb, and style review protocol.

Each insertion guide lists the image path, exact article insertion anchor, scene description, and alt text. The user chooses the article source; the Skill is not tied to a platform.

### Usage

In an environment where this Skill is installed, invoke `$fantuan-illustration-journey` with an article link, file, or pasted text. The result is a set of image files and a `guide.md` that identifies where each image belongs in the article.

### Repository contents and validation

- `fantuan-illustration-journey/`: the current installable Skill.
- `archive/legacy-skill-assets/`: earlier character and style reference assets, kept for historical inspection only.
- `output/`, root `images/`, and root `guide.md`: historical examples and test artifacts, not inputs to the current prompt.

Validate the Skill structure from the repository root:

```bash
python3 "$HOME/.codex/skills/.system/skill-creator/scripts/quick_validate.py" fantuan-illustration-journey
```

Repository changes do not automatically update an installed global Skill. This refactor applies only to this repository.

[中文](#中文)
