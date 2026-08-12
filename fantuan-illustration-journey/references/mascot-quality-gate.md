# 小饭团角色一致性验收协议

## 范围与默认结论

每个候选图片都必须在最终原始像素上接受一次独立、逐臂的客观 IP 结构检查。只检查本文件列出的角色身份和肢体结构，不评价构图美感、隐喻创意或个人偏好。

默认结论是 `FAIL`。只有证据表所有必填字段都确定、两条手臂和脚部及身份锚点均通过、`failure_codes` 为空时，才允许写 `final_verdict: PASS`。两条手臂是角色结构预算，不是两条都必须可见的展示配额。任何“可能”“像是”“大概”“看不清”或根据生成提示词推断出来的结构都属于证据不足，不能通过；但允许根据当前图片可见的前后遮挡边界、覆盖区域、视角和接触关系作像素落地的几何判断。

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
4. 对可见手臂分别沿身体轮廓寻找附着位置，再跟踪到线条终点；记录轮廓是否开放、是否有面积、颜色是否与身体填充一致，以及是否与道具融合。
5. 对不可见的远侧手臂检查当前像素是否满足下文三种遮挡模式之一。允许从可见重叠关系推断被覆盖区域，不允许从提示词或计划动作补全像素事实。
6. 最后独立检查脚部数量/结构和身份锚点。不得因为“两条手臂”预算而强行要求两条都显示。

## 手臂通过标准

- `visible` 手臂必须能从身体侧面明确追踪为一条独立、深色、短而圆润、开放的单线条，并有明确附着位置和终点。
- 接触道具时，手臂仍须在接触前保持独立深色单线；道具边界和身体轮廓不能融合成闭合或填充手掌。
- 任何可见的白色、米色或身体填充色闭合凸起、尖手、肉鳍、填充手掌或身体延伸都直接失败，即使附近另有一条正确黑线。
- 每条屏幕侧手臂都必须有独立结论和失败代码；不能用“整体看起来像参考图”替代逐臂证据。
- 一条手臂可因下文证明充分的身体或前景道具遮挡而完全不可见；这仍满足两条手臂的角色结构预算，不得为满足可见数量而补画新手臂。
- 如果两个被当作手臂的可见结构都伸到身体同一侧，仍要分别写入两个逻辑槽位并按各自像素判定。若两者都是身体颜色闭合凸起，两臂都命中 `ARM_BODY_COLORED_PROTRUSION` 和 `ARM_CLOSED_FILLED_SHAPE`；不得把其中一条改写成“远侧手被遮挡”来通过。若无法建立一对一映射，再追加 `ARM_EXTRA_OR_DUPLICATED`。

## 遮挡例外

远侧线条手可以被身体或明确的前景道具自然遮挡，但 `occluded` 不是“没有看到手”的同义词。以下三种模式可以独立证明合理遮挡：

1. `visible_entry`：部分可见的手臂线条进入明确的前景遮挡边界；记录准确进入位置和被覆盖的后续区域。该手臂使用 `state: partially_visible`，`endpoint` 记录可见线段到达遮挡边界的位置，不要求看见被遮挡的真实末端。
2. `full_prop_cover`：前景道具的可见重叠边界完整覆盖远侧手臂的投影附着区和一条短手臂的合理活动区域。允许整条手臂没有任何可见线段，也不要求伪造 `occlusion_entry`；必须记录道具边界、覆盖区域，以及当前视角、身体与道具接触关系为何使完整遮挡成立。
3. `full_body_cover`：画面是清晰侧视或足以建立前后关系的 3/4 视角，远侧附着区和短手臂活动区域完整位于可见身体轮廓之后。

三种模式都只允许使用当前图片与两张角色参考图的可见几何关系。`full_prop_cover` 不是“道具在附近”：道具必须在视觉上位于角色前方，并实际重叠、覆盖预计的远侧附着区和短臂路径。`full_prop_cover` 和 `full_body_cover` 条件确定时，可以使用 `geometry: not_visible_due_to_proven_occlusion` 和 `color: not_visible_due_to_proven_occlusion` 并直接通过该手臂；`visible_entry` 使用可见开放深色单线的几何和颜色值。不要因为没有入口线条而让完整覆盖失败。

如果既没有可见线条进入遮挡物，也没有前景道具完整覆盖合理区域，身体轮廓也不能证明远侧遮挡，则使用 `state: not_visible_unproven`。道具邻近但未覆盖却被声称为遮挡时命中 `ARM_OCCLUSION_UNPROVEN`；没有任何遮挡关系且手臂客观不可见时命中 `ARM_MISSING_OR_UNEXPLAINED`。如果原始像素或局部放大后仍无法分辨边界、覆盖区域或前后关系，命中 `ARM_EVIDENCE_UNCLEAR`。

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
  occlusion_mode: none
  occluder: none
  occlusion_boundary: none
  covered_region: none
  occlusion_entry: none
  geometric_reason: visible arm; occlusion not applicable
  evidence: one continuous dark open stroke is visible from body attachment to endpoint
  failure_codes: []
  verdict: PASS
screen_right_arm:
  state: occluded
  attachment: projected far-side mid-body attachment is fully covered by the foreground card
  endpoint: not visible because the short arm remains behind the card
  geometry: not_visible_due_to_proven_occlusion
  color: not_visible_due_to_proven_occlusion
  occlusion_mode: full_prop_cover
  occluder: foreground card
  occlusion_boundary: card edge visibly overlaps the far-side body contour and sits in front of the mascot
  covered_region: projected far-side mid-body attachment and the complete short-arm path to the card
  occlusion_entry: none; the entire arm path is behind the foreground card
  geometric_reason: the 3/4 view, visible overlap, and the other arm contacting the same card make full far-side cover coherent
  evidence: the foreground card covers both the projected attachment and short-arm travel region with no malformed limb visible outside it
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
- `state`: `visible | partially_visible | occluded | not_visible_unproven`
- `geometry`: `open_dark_single_stroke | closed_or_filled | not_visible_due_to_proven_occlusion | not_visible_unproven | unclear`
- `color`: `dark_stroke | body_fill | other_fill | not_visible_due_to_proven_occlusion | not_visible_unproven | unclear`
- `occlusion_mode`: `none | visible_entry | full_prop_cover | full_body_cover`
- `verdict` 和 `final_verdict`: `PASS | FAIL`

字段组合必须满足以下兼容关系，否则该手臂强制 `FAIL`：

- `visible` → `open_dark_single_stroke` + `dark_stroke` + `occlusion_mode: none`，所有遮挡字段为 `none`。
- `partially_visible` → `open_dark_single_stroke` + `dark_stroke` + `occlusion_mode: visible_entry`，`endpoint` 和 `occlusion_entry` 都指向可见线段进入边界的位置。
- `occluded` → `not_visible_due_to_proven_occlusion` + 同名颜色值 + `full_prop_cover` 或 `full_body_cover`；`full_body_cover` 的 `occlusion_entry` 写明 `none; entire far-side path is behind the body`。
- `not_visible_unproven` → 几何和颜色均为 `not_visible_unproven` + `occlusion_mode: none` + 非空失败代码；不得标为 `PASS`。

以下字段都不可为空、`unknown`、`maybe` 或只写“看起来正常”：每条手臂的 `attachment`、`endpoint`、`geometry`、`color`、`occlusion_mode`、`occluder`、`occlusion_boundary`、`covered_region`、`occlusion_entry`、`geometric_reason`、`evidence`、`failure_codes`、`verdict`，以及 `feet`、`identity_anchors`、顶层 `failure_codes` 和 `final_verdict`。不适用的可见手臂遮挡字段必须明确填 `none`；不可用空值代替。`full_prop_cover` 的 `occlusion_entry` 必须明确说明整条路径被覆盖，因此没有可见入口，不能伪造线条入口。

顶层 `failure_codes` 必须是所有局部失败代码的去重并集。任何局部 `verdict: FAIL`、任何非空失败代码、任何必填字段不确定，都会强制 `final_verdict: FAIL`。证据表不得引用生成提示词、计划动作或上一轮结论。

## 标准失败代码

- `ARM_BODY_COLORED_PROTRUSION`：可见白色、米色或身体填充色凸起、尖手、肉鳍或身体延伸。
- `ARM_CLOSED_FILLED_SHAPE`：手臂/手掌是闭合轮廓或有面积的填充形状，而不是开放单线。
- `ARM_EXTRA_OR_DUPLICATED`：第三条手臂、重复线条或额外身体附着肢体。
- `ARM_PROP_BODY_FUSION`：手臂、道具边缘和身体轮廓融合，无法分成独立结构。
- `ARM_OCCLUSION_UNPROVEN`：声称遮挡，但不能证明 `visible_entry`、`full_prop_cover` 或 `full_body_cover` 中任一模式；仅仅没有看到手臂或道具在附近不能通过。
- `ARM_MISSING_OR_UNEXPLAINED`：手臂客观不可见，且当前像素没有任何可成立的身体或前景道具遮挡关系。
- `ARM_EVIDENCE_UNCLEAR`：原始像素及必要局部放大仍不能确定几何、颜色、附着或终点。
- `FOOT_STRUCTURE_INVALID`：脚不是最多两条符合视角逻辑的微小深色曲线，或出现填充脚、鞋、长腿、重复脚。
- `MASCOT_IDENTITY_DRIFT`：圆润三角身体、点眼、下方海苔块、平面 2D 身份或整体比例明显漂移。

一个身体颜色的闭合手部凸起通常同时命中 `ARM_BODY_COLORED_PROTRUSION` 和 `ARM_CLOSED_FILLED_SHAPE`。不要因为它旁边存在黑线而移除失败代码。

## 三次尝试状态机

同一图片槽位最多 3 次总尝试。所有候选图使用临时文件；只有验收通过后，才把当前候选复制或移动到正式 `images/fantuan-illustration-NN.png`。内部证据只保留在执行上下文，不写入项目文件。只要当前候选以任一合法遮挡模式通过，就立即停止重试；不得为了让两条手臂都可见而进入下一次尝试。若 `final_verdict: PASS` 后仍产生后续候选，工作流将其标记为 `ATTEMPT_AFTER_PASS_INVALID` 并直接丢弃，不再运行角色验收。

进入下一次尝试前先做一次遮挡误判复核：只有当当前候选的唯一失败是远侧手臂的 `ARM_OCCLUSION_UNPROVEN` 或 `ARM_MISSING_OR_UNEXPLAINED`，并且同一原图像素实际满足 `full_prop_cover` 或 `full_body_cover` 时，才由新检查者对未修改候选重新填写证据表。该复核保持原 `attempt` 编号，不生成新图、不计为下一次尝试，也不能消除任何独立的可见手臂、脚部或身份失败。

1. **Attempt 1 — 原始生成**：使用原始提示词生成到临时路径，由新独立检查者验收。
2. **Attempt 2 — 局部修复**：完成上述同编号遮挡误判复核后，Attempt 1 仍确有失败代码时，才优先编辑失败原图，只修复失败代码对应的角色肢体；保持构图、角色动作、文字、道具、比例和其他像素不变。不得添加、显露或移动已被证明合理遮挡的远侧手臂。用另一个新检查者重新从像素验收。若编辑能力不可用，Attempt 2 直接从原始提示词整张重生成并加入具体失败代码约束；最大尝试数仍为 3。
3. **Attempt 3 — 整张重生成**：Attempt 2 再失败后，从 Attempt 1 的原始提示词整张重生成，并加入当前具体失败代码对应的纠错约束。不得从上一轮 `PASS/FAIL` 文案推断结果；交给第三个新检查者重新验收。
4. **停止**：Attempt 3 仍失败时，将该图片槽位标记为未解决。不要把任何失败候选写入正式 `images/`，不要在 `guide.md` 中列为完成图片，也不要作为成功图片交付。

局部修复纠错句必须针对失败像素，例如：

```text
Edit only the mascot limb anatomy in this rejected image. Replace both visible body-colored closed protrusions with separate short rounded dark-charcoal open single-line arms attached at the body sides. Preserve the composition, mascot action and pose, text, props, contact points, background, aspect ratio, and every non-mascot element exactly.
```

整图重生成时从原始提示词开始，再追加当前失败代码的具体约束；不要把整份负面规则无差别堆叠进去。

## 回归判例

- **前景卡片完整遮挡远侧手 — PASS**：3/4 持卡姿态中，一条短黑线手可见并接触卡片；卡片明确位于角色前方，其边界覆盖远侧身体附着区和完整短臂路径。使用 `occlusion_mode: full_prop_cover`，即使没有任何远侧手入口线条也通过，不触发 Attempt 2。
- **双臂可见 — PASS**：两条手臂分别使用 `state: visible`，都能追踪为独立开放深色单线，且无错误附着结构、额外肢体或失败代码。
- **可见线进入遮挡物 — PASS**：使用 `state: partially_visible` 与 `occlusion_mode: visible_entry`，线条进入位置同时写入 `endpoint` 和 `occlusion_entry`。
- **道具仅靠近身体 — FAIL**：没有远侧手可见，道具与预计附着区或短臂路径没有实际重叠。使用 `state: not_visible_unproven`，命中 `ARM_OCCLUSION_UNPROVEN`。
- **真正漏画 — FAIL**：正面或 3/4 视角中没有第二条手臂，也没有前景覆盖或身体遮挡关系。使用 `state: not_visible_unproven`，命中 `ARM_MISSING_OR_UNEXPLAINED`。
- **纯侧视身体遮挡 — PASS**：身体完整轮廓把远侧附着区和短臂路径置于其后。使用 `occlusion_mode: full_body_cover`。
- **通过后错误补臂 — 工作流拒绝**：原图已经满足 `full_prop_cover` 并 `final_verdict: PASS` 时，状态机必须停止。任何随后生成的“补臂”图片都属于 `ATTEMPT_AFTER_PASS_INVALID`，不进入新的角色验收，也不得替代已通过原图。
