---
name: fantuan-illustration-journey
description: "为用户提供的文章链接、文件或正文制作小饭团插图：读取文章、确定正文配图位置、生成图片并交付插入指南。适用于给文章配图、制作小饭团插画等请求。"
---

# 小饭团的奇妙之旅

为文章选定需要插图的位置，再按下方模板逐张生图。文章可由用户以链接、文件或正文提供；按其实际来源读取完整正文，不绑定特定平台。小饭团的形象与线条以[用户提供的三视图](assets/mascot-three-views.png)为准。

## 工作流程

1. **找到文章**：从用户提供的链接、文件或正文定位文章；如果给的是链接，读取链接指向的实际正文。
2. **查看文章**：通读正文，理解段落顺序和主要内容。
3. **确定配图位置**：选出有助于表达正文内容的位置，为每张图记下准确的插入锚点（标题或原文句子）和一句具体画面描述。配图数量按文章需要决定。
4. **开始生图**：每张图只把画面描述替换到下方模板的 `「内容」` 处，同时把 `assets/mascot-three-views.png` 的绝对路径放入图像生成工具的 `referenced_image_paths`。不要改动模板其他文字，也不要在模板前后添加角色设定或画风补丁。生成后确认工具返回了可用图片文件；候选图先留在临时位置，不直接放入交付目录。
5. **独立视觉检查**：每张候选图及每次修图或重生成图都交给一个只负责检查的 sub agent。在 Codex 中用 `spawn_agent` 指定 `model: gpt-5.6-luna`、`reasoning_effort: medium` 和 `fork_turns: none`，在任务中明确提供实际图片绝对路径、三视图绝对路径、该图的场景描述及下方返回协议。检查员须实际打开图片与三视图，先按文章插图的正常显示尺寸判断姿态和动作，再放大手、脚、身体边缘及道具接触处；不能凭文件名、生成提示词、先前通过记录或缩略图判断；不得修图。主 agent 负责后续修图、重生、计数和交付。
6. **单张处理**：检查员按下方协议返回结论。首张候选失败后，每个槽位最多再尝试 3 轮局部重修或重新生成；每一轮只产生一张新候选并再次检查。局部问题且能保留其他画面时，编辑当前失败图并附三视图；问题较大或局部修复不可靠时，用原模板与三视图重新生成，不把失败图作为参考。检查结论为“无法确定”时，先针对疑点要求复核；仍无法确定则按未通过处理。只有通过图才能进入交付目录。
7. **整批处理**：一批中所有槽位完成各自的检查和最多 3 轮重试后，只要有一张通过，就保留通过图并停止整批重生；失败槽位不交付，说明缺失位置和原因。如果整批没有一张通过，按原模板和三视图独立重生所有计划槽位；初始批次之外最多再生成 3 批，每批的单张图仍可各重试最多 3 轮。任一新批次出现通过图就停止整批重生。额外 3 批后仍全部未通过，则停止并明确报错，不交付坏图。

## 检查员返回协议

**先看姿态与承重。**从场景描述确定预期姿态，再独立说出图片实际读成站立、坐地、迈步、有意腾空，还是下半身被前景平面遮住；不能用提示词代替画面证据。站立且脚可见时，脚应是身体下方较扁的落地椭圆，能读出承重；坐地且下缘可见时，身体应稳定接地，朝向观众的脚掌可以是圆形，但须与坐姿连成一体，不能让身体像悬在两个圆球上。迈步时须能辨认支撑脚与移动方向；腾空须有与场景相符的起跳、运动或落点线索，不能把意外悬空解释成跳跃。三视图允许圆脚，不意味着任何姿态下的两个圆都合理。地面线与脚底接近也不足以单独证明身体受到支撑。

桌面、台面或其他前景平面可以把下半身和双脚完全遮住：平面边界须在身体前方真实截断下部轮廓，手、书本等可见部分的前后层次也要一致。此时把脚型与承重记为“被遮挡，无法直接观察”，不按缺脚、脚型不符或悬空判失败，也不强行推断坐姿或站姿；只检查可见部位和动作是否自洽。单独一条地面线、物件放在身前，或身体轮廓在平面前完整露出，都不足以证明下半身被遮住。局部遮脚同样依据可见边界和场景几何判断，不要求每只脚都露出。

**再看结构与动作。**按画面左右侧检查手脚数量、身体连接、比例、末端与遮挡；明显多肢、无合理遮挡的缺肢、接在错误位置、穿过道具或严重形变均失败。沿身体、海苔和道具边缘检查可能被读成额外肢体的线条，但不要把普通断墨或放大后才显眼的杂笔自动判为多肢。对照三视图检查身体轮廓、脸、海苔及四肢比例；再沿“身体姿态 → 手的伸向与实际接触 → 道具状态 → 脚的支撑或移动”判断所声称的动作是否真的成立。角色与道具融合、重复部件或其他妨碍角色及场景辨认的异常也要指出。

遮挡须有可见边界和合理的延续方向，不能用猜测解释已经画出的多余肢体。检查员每次返回 `通过`、`失败` 或 `无法确定`，依次写明**预期姿态、实际读出的姿态或遮挡状态、脚型与承重依据或不可见原因、动作接触**，再说明肢体数量/连接/遮挡、造型和其他异常；问题须给出画面位置及轻微或阻断的严重程度。正常显示尺寸下姿态或遮挡关系、角色和动作清楚时，轻微断墨、不对称或局部杂笔可 `通过` 并记录；明确的结构、姿态或动作矛盾须 `失败`。关键连接看不清时放大聚焦复核，仍影响正常尺寸下的理解才报 `无法确定`，按第 6 步处理。失败时建议局部重修或重新生成。检查员只检查，不修改图片或替主 agent 接受候选。

将通过检查的图片放入本次文章的 `images/` 目录，写一份 `guide.md`，只为通过图片逐张列出图片路径、准确的正文插入锚点、画面描述和 alt text。保留原计划的槽位编号，不因某张失败而重新编号。向用户交付通过的图片和指南，并说明未通过的槽位；不自行修改或发布原文章。

## 参考图与生图提示词

每次使用本 Skill 自带的三视图作为唯一角色参考图；它展示的是同一个角色的不同视角。向内置 Image Gen 传 `prompt` 和 `referenced_image_paths: [三视图的绝对路径]`，不传 `num_last_images_to_include`。以下文本原样使用，仅替换 `「内容」`：

```text
Wide 16:9 banner canvas. The entire canvas is solid opaque white; black appears only in the drawn ink marks, never as a background or large filled area except the mascot's nori patch.

Use the attached Front/Side/Back sheet as the authoritative visual reference for this one onigiri mascot. Preserve the mascot's shape, proportions, face, nori patch, short rounded arms and feet, soft blush, and characteristic black hand-drawn ink lines. This is one character shown from three angles; create exactly one mascot in a natural pose for the new scene. Do not reproduce the three-view layout or the words Front, Side, Back.

Scene:
{「内容」}

This is a small inline illustration for an article, not a large hero image. Keep the mascot and all scene objects together as a small vignette near the lower center. The mascot is about one quarter to one third of the canvas height; even scattered objects stay close to it. Leave broad uninterrupted white space above and on both sides. Use a short horizontal baseline and only the objects needed to show the action.

Draw surrounding objects and the baseline with finer, lighter black ink lines than the mascot's outer contour. Keep the reference's slightly dry hand-drawn stroke character in these lighter lines: natural pressure variation, subtly rough edges, and occasional imperfect joins, while each stroke remains mostly continuous. Avoid thick prop contours, smooth vector-like outlines, and crayon-like holes or grain.

Keep the mascot's soft blush. The only colored pixels allowed are the mascot's pink cheeks unless the scene description explicitly names a colored focal element. If it does, color only that one small element with a clear, bright accent (for example, vivid red for an explicitly requested red flower). Never invent a colored accent. All surrounding elements remain uncolored black ink on white. No gradients, 3D rendering, realistic texture, heavy shadows, text, logos, or watermark.
```
