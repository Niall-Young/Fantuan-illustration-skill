# 小饭团角色一致性验收协议

## 范围与默认结论

每个候选图片都必须在最终原始像素上接受一次独立、逐臂的客观 IP 结构检查。只检查本文件列出的角色身份和肢体结构，不评价构图美感、隐喻创意或个人偏好。

默认结论是 `FAIL`。只有证据表所有必填字段都确定、两条手臂和脚部及身份锚点均通过、`failure_codes` 为空时，才允许写 `final_verdict: PASS`。任何“可能”“像是”“大概”“看不清”或根据生成提示词推断出来的结构都属于证据不足，不能通过。

## 检查者隔离

优先把每次尝试交给一个全新的独立检查者。该检查者只接收以下材料：

1. 当前尝试的最终图片；
2. `assets/fantuan-character-model-sheet.png`；
3. `assets/fantuan-character-reference.png`；
4. 本验收协议。

不要向检查者提供生成提示词、动作规划、生成者结论、前一次证据表、先前 `PASS` 文案或预期答案。每次尝试都换一个新检查者，不能沿用上一轮结论。

如果当前环境确实无法启动独立检查者，同一执行者可以兜底，但必须使用 `reviewer_mode: self_fallback`，重新打开最终图片并完整填写同一份证据表。不得降级为一句自由文本的 `PASS/FAIL`。

## 像素检查方法

1. 打开当前候选图片文件的最终原始像素；不要把提示词、动作图、缩略图或上一轮描述当作视觉证据。
2. `screen_left_arm` 和 `screen_right_arm` 是两条必需手臂的屏幕侧逻辑槽位，不是对当前线条 x 坐标的保证。先按参考图视角和身体附着区追踪；动作可能让手臂交叉或都伸向同一侧。
3. 如果角色较小、手臂区域无法在整图中明确判断，先查看原图局部放大。局部放大只帮助观察，最终结论仍对应同一份原图。
4. 对每条手臂分别沿身体轮廓寻找附着位置，再跟踪到线条终点；记录轮廓是否开放、是否有面积、颜色是否与身体填充一致，以及是否与道具融合。
5. 最后独立检查脚部数量/结构和身份锚点。不得因为场景“应该”有某个动作而补全图片中没有的像素事实。

## 手臂通过标准

- `visible` 手臂必须能从身体侧面明确追踪为一条独立、深色、短而圆润、开放的单线条，并有明确附着位置和终点。
- 接触道具时，手臂仍须在接触前保持独立深色单线；道具边界和身体轮廓不能融合成闭合或填充手掌。
- 任何可见的白色、米色或身体填充色闭合凸起、尖手、肉鳍、填充手掌或身体延伸都直接失败，即使附近另有一条正确黑线。
- 每条屏幕侧手臂都必须有独立结论和失败代码；不能用“整体看起来像参考图”替代逐臂证据。
- 如果两个被当作手臂的可见结构都伸到身体同一侧，仍要分别写入两个逻辑槽位并按各自像素判定。若两者都是身体颜色闭合凸起，两臂都命中 `ARM_BODY_COLORED_PROTRUSION` 和 `ARM_CLOSED_FILLED_SHAPE`；不得把其中一条改写成“远侧手被遮挡”来通过。若无法建立一对一映射，再追加 `ARM_EXTRA_OR_DUPLICATED`。

## 遮挡例外

远侧线条手可以被身体或明确的前景道具自然遮挡，但 `occluded` 不是“没有看到手”的同义词。要通过，必须同时指出：

- 遮挡物是什么；
- 可见的遮挡边界在哪里；
- 可见线段进入该边界的准确位置；或在清晰侧视图中，远侧附着区如何完整位于可见身体轮廓之后；
- 为什么缺失部分由该遮挡关系解释，而不是像素模糊、裁切、漏画或结构错误。

完全被身体隐藏的远侧手，在画面明确为侧视、身体轮廓完整且远侧附着区确实位于身体后方时，可以使用 `geometry: not_visible_due_to_proven_occlusion` 和 `color: not_visible_due_to_proven_occlusion`。如果无法指出遮挡物、边界和进入/隐藏位置，命中 `ARM_OCCLUSION_UNPROVEN`。如果原始像素或局部放大后仍无法分辨结构，命中 `ARM_EVIDENCE_UNCLEAR`。

遮挡不能挽救可见错误。只要遮挡边缘外仍出现身体颜色闭合凸起、填充手掌或身体延伸，就必须失败。

## 强制内部证据表

每次检查都在当前执行上下文中填写下面的完整结构。它是内部判断接口，不要额外保存为质量报告文件。

```yaml
image: /absolute/path/to/current-candidate.png
attempt: 1
reviewer_mode: independent
screen_left_arm:
  state: visible
  attachment: screen-left body contour at mid-height
  endpoint: rounded endpoint touching the card edge
  geometry: open_dark_single_stroke
  color: dark_stroke
  occluder: none
  occlusion_boundary: none
  occlusion_entry: none
  evidence: one continuous dark open stroke is visible from body attachment to endpoint
  failure_codes: []
  verdict: PASS
screen_right_arm:
  state: occluded
  attachment: far-side mid-body attachment lies behind the visible side-view silhouette
  endpoint: not visible because the full arm remains behind the body
  geometry: not_visible_due_to_proven_occlusion
  color: not_visible_due_to_proven_occlusion
  occluder: mascot body
  occlusion_boundary: complete visible far-side body silhouette
  occlusion_entry: projected far-side attachment region behind the mid-body contour
  evidence: clear side view and complete body contour prove the far-side arm is naturally hidden
  failure_codes: []
  verdict: PASS
feet:
  evidence: two tiny independent dark curved line feet are visible, with no filled blobs or extras
  failure_codes: []
  verdict: PASS
identity_anchors:
  evidence: rounded triangular body, dot eyes, lower-front nori patch, and flat 2D identity match the references
  failure_codes: []
  verdict: PASS
failure_codes: []
final_verdict: PASS
```

允许值：

- `attempt`: `1 | 2 | 3`
- `reviewer_mode`: `independent | self_fallback`
- `state`: `visible | occluded`
- `geometry`: `open_dark_single_stroke | closed_or_filled | not_visible_due_to_proven_occlusion | unclear`
- `color`: `dark_stroke | body_fill | other_fill | not_visible_due_to_proven_occlusion | unclear`
- `verdict` 和 `final_verdict`: `PASS | FAIL`

以下字段都不可为空、`unknown`、`maybe` 或只写“看起来正常”：每条手臂的 `attachment`、`endpoint`、`geometry`、`color`、`occluder`、`occlusion_boundary`、`occlusion_entry`、`evidence`、`failure_codes`、`verdict`，以及 `feet`、`identity_anchors`、顶层 `failure_codes` 和 `final_verdict`。不适用的可见手臂遮挡字段必须明确填 `none`；不可用空值代替。

顶层 `failure_codes` 必须是所有局部失败代码的去重并集。任何局部 `verdict: FAIL`、任何非空失败代码、任何必填字段不确定，都会强制 `final_verdict: FAIL`。证据表不得引用生成提示词、计划动作或上一轮结论。

## 标准失败代码

- `ARM_BODY_COLORED_PROTRUSION`：可见白色、米色或身体填充色凸起、尖手、肉鳍或身体延伸。
- `ARM_CLOSED_FILLED_SHAPE`：手臂/手掌是闭合轮廓或有面积的填充形状，而不是开放单线。
- `ARM_EXTRA_OR_DUPLICATED`：第三条手臂、重复线条或额外身体附着肢体。
- `ARM_PROP_BODY_FUSION`：手臂、道具边缘和身体轮廓融合，无法分成独立结构。
- `ARM_OCCLUSION_UNPROVEN`：声称遮挡，但不能指出遮挡物、边界和进入/隐藏位置。
- `ARM_EVIDENCE_UNCLEAR`：原始像素及必要局部放大仍不能确定几何、颜色、附着或终点。
- `FOOT_STRUCTURE_INVALID`：脚不是最多两条符合视角逻辑的微小深色曲线，或出现填充脚、鞋、长腿、重复脚。
- `MASCOT_IDENTITY_DRIFT`：圆润三角身体、点眼、下方海苔块、平面 2D 身份或整体比例明显漂移。

一个身体颜色的闭合手部凸起通常同时命中 `ARM_BODY_COLORED_PROTRUSION` 和 `ARM_CLOSED_FILLED_SHAPE`。不要因为它旁边存在黑线而移除失败代码。

## 三次尝试状态机

同一图片槽位最多 3 次总尝试。所有候选图使用临时文件；只有验收通过后，才把当前候选复制或移动到正式 `images/fantuan-illustration-NN.png`。内部证据只保留在执行上下文，不写入项目文件。

1. **Attempt 1 — 原始生成**：使用原始提示词生成到临时路径，由新独立检查者验收。
2. **Attempt 2 — 局部修复**：Attempt 1 失败后，优先编辑失败原图，只修复失败代码对应的角色肢体；保持构图、角色动作、文字、道具、比例和其他像素不变。用另一个新检查者重新从像素验收。若编辑能力不可用，Attempt 2 直接从原始提示词整张重生成并加入具体失败代码约束；最大尝试数仍为 3。
3. **Attempt 3 — 整张重生成**：Attempt 2 再失败后，从 Attempt 1 的原始提示词整张重生成，并加入当前具体失败代码对应的纠错约束。不得从上一轮 `PASS/FAIL` 文案推断结果；交给第三个新检查者重新验收。
4. **停止**：Attempt 3 仍失败时，将该图片槽位标记为未解决。不要把任何失败候选写入正式 `images/`，不要在 `guide.md` 中列为完成图片，也不要作为成功图片交付。

局部修复纠错句必须针对失败像素，例如：

```text
Edit only the mascot limb anatomy in this rejected image. Replace both visible body-colored closed protrusions with separate short rounded dark-charcoal open single-line arms attached at the body sides. Preserve the composition, mascot action and pose, text, props, contact points, background, aspect ratio, and every non-mascot element exactly.
```

整图重生成时从原始提示词开始，再追加当前失败代码的具体约束；不要把整份负面规则无差别堆叠进去。
