# 小饭团角色验收与有限重试

## 检查范围

角色检查判断固定小饭团的身份一致性与新版四肢结构，不评价一般美感。默认 `FAIL`，只有逐侧证据确定、所有局部结论通过且无失败代码才能 `PASS`。另行检查场景联动和风格，五项全部通过才能交付。角色参考资产不要求场景互动，须明确填 `not_applicable: character_reference`；多角色总览的每个样本分别对应通过的单图。

## 检查者与输入边界

优先每次使用全新独立检查者，只给当前候选、固定角色参考和本协议中的文字身份特征。不要给生成提示词、动作计划、预期结论或上一轮证据。无法独立检查时使用 `reviewer_mode: self_fallback` 并完整重新检查，不降低证据要求。

场景使用 `review_context: fixed_reference_scene`，角色资产使用 `fixed_reference_asset`。依据 [角色规范](character-spec.md) 和固定参考对照身份，不能把普通历史成图当身份来源。角色一致性可比较参考；候选的四肢结构必须由候选自己的像素证明，不能从参考图补全。基础正面首次维护时以用户原图为身份来源。

## 原始像素检查

1. 打开当前原图。角色或任一手臂过小时查看局部放大；不能从提示词或缩略图补全结构。
2. 按身体附着区识别两条逻辑手臂，分别放入 `screen_left_arm`、`screen_right_arm`。交叉姿态可能让两个末端位于屏幕同一侧，不能按末端位置重复计数。
3. 分别追踪附着位置、末端、边界、颜色、接触或遮挡。新版允许短小白色圆手，不能因白色填充或闭合轮廓直接判错。
4. 分别检查左右脚的附着、末端、形状、颜色及遮挡，再检查身份锚点。按身体附着侧追踪逻辑肢体，交叉姿势不按末端坐标重复计数。动作线、道具线与肢体必须能区分。

5. **手与身体分界**：可见手必须有局部可辨识的短臂形状和圆末端。不能把整段身体侧边/下缘加一条内弧当成手，不能把紧邻脚的身体折线当成附着证据。记录 `body_arm_boundary` 与 `hand_foot_separation`；无法分开时为 `ARM_BODY_BOUNDARY_UNCLEAR`。这不要求开放根部闭合，也不要求显露已证明被遮挡的手。
6. **附着对象**：轮廓只从海苔两侧伸出、像海苔把手的 U 形线，不证明连接身体。若没有身体附着或朝前搭放的明确重叠证据，记 `ARM_ATTACHMENT_INVALID`；不得凭角色设定补全。

## 新版结构与身份锚点

本节与固定参考共同定义身份。用户原图决定相对比例、五官尺度与笔触；通过的派生视角仅补充投影；视角、姿势和表情可以变化，不要求不同投影逐像素重合。首次场景提示词采用简短参考说明，不拼入整张证据表。

- 身体：一个依照用户原图比例、略不对称的圆润三角饭团，顶部柔和、底部宽，白色平涂、黑色手绘轮廓。可倾斜或趴坐，不能变成长条或人形躯干；不加衣服、帽子、头发或写实米粒。
- 海苔：正面下方中央一片黑色圆角海苔，大小依照固定基础图，可保留白色手绘排线。从正面绕过底部，在背面延伸较短的一段；侧面保持连接关系。不能变成包、衣服、道具或数片拼接；自然遮挡时允许不可见。
- 五官：小黑点或短弧线眼睛、极简嘴型，淡粉腮红可选。允许眉线、闭眼、泪水、张嘴或微笑，保持简笔尺度与位置关系，不做写实面部。脸与海苔按当前视角检查；不可见时，在身份证据中记录背面朝向或具体重叠边界，不要求转正或补画。
- 手臂：总计两只短小圆钝的白色黑轮廓手臂，直接连接身体侧面或从侧面向前搭放。允许弯曲和局部遮挡；白色内填与开放根部都正常，不强制轮廓整圈闭合。判定关键是短臂、圆末端、身体连接和无手指；不画手肘或手套配件。
- 脚：总计两只小而扁圆的白色黑轮廓脚，紧靠身体下缘。允许站立、坐姿或迈步时改变角度，禁止长腿、鞋底、鞋带、脚趾或额外脚。
- 允许远侧/低位肢体自然遮挡。两臂两脚是结构总数，不是可见数量配额；短圆白手脚不得按旧版黑色单线规则判错。
- 拒绝尖手、长臂、人手手指、额外肢体、分离圆球手、道具融合或明显身份漂移；正确小手旁出现额外附着结构仍失败。

## 合理遮挡

以下任一像素关系成立即可，不要求把隐藏的手画出来：

- `visible_entry`：部分手臂轮廓进入明确前景边界；记录入口和被覆盖区域，使用 `partially_visible`。
- `full_prop_cover`：前景物件实际覆盖远侧附着区和短臂活动区域。记录重叠边界、覆盖区域、视角与接触关系；整条手臂被遮时不需要入口线。
- `full_body_cover`：清楚侧视或 3/4 视角把远侧附着区和短臂区域置于身体后方。

“没看到”、道具相邻或模糊不算遮挡证据。脚部可用同样的重叠几何证明遮挡；趴坐时身体底缘覆盖脚部也需记录具体边界。遮挡不能挽救边界外可见的错误肢体。

## 强制内部证据结构

每次在执行上下文中填写；明确要求实际测试时可保存完整证据报告。下列占位内容必须替换为当前像素证据：

```yaml
image: /absolute/path/current-candidate.png
attempt: 1
reviewer_mode: independent
review_context: fixed_reference_scene
reference_assets: [固定参考的实际路径]
screen_left_arm:
  state: visible
  attachment: 身体附着位置
  endpoint: 圆末端位置或可见轮廓进入遮挡物的位置
  geometry: short_rounded_outline
  color: white_fill_black_outline
  occlusion_mode: none
  occluder: none
  occlusion_boundary: none
  covered_region: none
  occlusion_entry: none
  geometric_reason: 当前视角与接触关系
  evidence: 可追踪的轮廓、末端与填充证据
  failure_codes: []
  verdict: PASS
screen_right_arm:
  state: occluded
  attachment: 被遮挡的预计附着区
  endpoint: 被遮挡的短臂合理末端区域
  geometry: not_visible_due_to_proven_occlusion
  color: not_visible_due_to_proven_occlusion
  occlusion_mode: full_prop_cover
  occluder: 前景物件
  occlusion_boundary: 当前可见重叠边界
  covered_region: 附着区及完整短臂区域
  occlusion_entry: none; entire arm region is covered
  geometric_reason: 为什么视角与覆盖关系足以隐藏短臂
  evidence: 像素证据，不引用动作计划
  failure_codes: []
  verdict: PASS
screen_left_foot:
  state: visible
  attachment: 身体下缘的附着区
  endpoint: 当前脚的圆末端
  geometry: small_flat_rounded_outline
  color: white_fill_black_outline
  occlusion_mode: none
  occluder: none
  occlusion_boundary: none
  covered_region: none
  occlusion_entry: none
  geometric_reason: 脚的接地或承托关系
  evidence: 当前像素证明的边界
  failure_codes: []
  verdict: PASS
screen_right_foot:
  state: visible
  attachment: 身体下缘的附着区
  endpoint: 当前脚的圆末端
  geometry: small_flat_rounded_outline
  color: white_fill_black_outline
  occlusion_mode: none
  occluder: none
  occlusion_boundary: none
  covered_region: none
  occlusion_entry: none
  geometric_reason: 脚的接地或承托关系
  evidence: 当前像素证明的边界
  failure_codes: []
  verdict: PASS
identity_anchors:
  evidence: 对照固定参考检查身体比例、顶部弧度、脸的位置间距、海苔比例走向和手脚尺度；不可见特征记录当前视角或具体遮挡
  failure_codes: []
  verdict: PASS
failure_codes: []
final_verdict: PASS
```

允许值与组合：

- `attempt`: `1 | 2 | 3`；`reviewer_mode`: `independent | self_fallback`；`review_context`: `fixed_reference_scene | fixed_reference_asset`。
- `state`: `visible | partially_visible | occluded | not_visible_unproven`。
- `geometry`: `short_rounded_outline | small_flat_rounded_outline | invalid_shape | not_visible_due_to_proven_occlusion | not_visible_unproven | unclear`；可见脚使用 `small_flat_rounded_outline`。
- `color`: `white_fill_black_outline | other | not_visible_due_to_proven_occlusion | not_visible_unproven | unclear`。
- `occlusion_mode`: `none | visible_entry | full_prop_cover | full_body_cover`。
- 可见手必须为 `short_rounded_outline` + `white_fill_black_outline`，`visible` 对应 `none`，`partially_visible` 对应 `visible_entry`。
- 全遮挡必须使用两个 `not_visible_due_to_proven_occlusion` 与 `full_prop_cover` 或 `full_body_cover`，不需要入口线但要解释完整覆盖。
- `not_visible_unproven` 的几何/颜色同名，遮挡模式 `none`，必定 `FAIL`。
- 所有字段必填，不适用的遮挡字段填 `none`。不允许 unknown、maybe、模糊推测或空证据。顶层失败代码是局部去重并集；任一局部失败或不确定时 `final_verdict: FAIL`。

## 角色失败代码

- `ARM_SHAPE_INVALID`：尖手、长臂、手指、人形关节、分离手球或不符合文字结构特征的手臂。
- `ARM_EXTRA_OR_DUPLICATED`：额外或重复肢体，或无法建立两条手臂的一对一映射。
- `ARM_PROP_BODY_FUSION`：道具与肢体/身体融合，无法辨识边界。
- `ARM_OCCLUSION_UNPROVEN`：声称遮挡却只有邻近、缺乏实际覆盖。
- `ARM_MISSING_OR_UNEXPLAINED`：肢体不可见，且无成立的遮挡关系。
- `ARM_EVIDENCE_UNCLEAR`：放大后仍不能判断附着、末端或几何。
- `ARM_BODY_BOUNDARY_UNCLEAR`：所谓手只由身体大轮廓和内弧构成，不能与躯干或脚局部分辨。
- `ARM_ATTACHMENT_INVALID`：可见手根部接在海苔、道具或其他错误结构上，没有身体附着证据。
- `FOOT_STRUCTURE_INVALID`：脚数量或结构错误，或无证据的缺失。
- `MASCOT_IDENTITY_DRIFT`：角色数量、身体、脸、海苔、比例、手脚尺度或笔触偏离固定参考与文字规范；视角和表情带来的合理变化不算漂移。

## 参考资产完整性

角色参考还须与它声明的视角、姿势或表情相符；三视图不可用同一张正面图冒充。若姿势未发生、方向错误或必要包底结构缺失，记录 `REFERENCE_VARIANT_MISMATCH` 并按同样的三次上限修复。总览只排列已通过的单图，不让生成器重新绘制整个板，避免引入新的身份漂移。

## 独立的风格检查

生成执行者依据 [视觉规范](fantuan-style.md) 及用户要求，在角色证据表之外记录 `style_check: {evidence: ..., failure_codes: [...], verdict: PASS|FAIL}`，不修改角色判定。风格要求由视觉规范维护，本节负责检查证据及失败代码映射，不打审美分：

- `STYLE_BACKGROUND_INVALID`：背景有可见底色、渐变、纸纹或透明背景。检查 alpha；不可感知的栅格近白误差不等于灰底，不承诺逐像素精确白值。
- `STYLE_RENDERING_INVALID`：角色或道具使用材质、3D 体积、厚重投影或明暗塑形，而非统一平面黑线。原图式少量贴地水平短线按视觉规范判断，不把用户原图中的笔触自动判成渲染阴影。
- `STYLE_COMPOSITION_INVALID`：场景不是 16:9（容许尺寸取整的最多 1 像素误差），缺少水平基线，留白明显不足，或出现流程链路、节点、对比卡片或故事板。单张角色参考不受场景比例和基线约束；总览按角色规范排版。
- `STYLE_COLOR_OR_TEXT_EXCESS`：大面积彩色、过量装饰或任何文字、标志或水印。

角色检查者检查原图忠实度、角色结构与一致性，不向其泄露生成提示词或期待结论。生成执行者另行检查场景联动和视觉规范；五项任一失败都不交付。

## 场景联动检查

单独记录 `interaction_check: {article_intent: ..., action_or_emotion: ..., contact_evidence: ..., visible_result: ..., failure_codes: [...], verdict: PASS|FAIL}`。联动检查者可接收文章意图，但必须从候选像素说明动作或情绪。角色资产填 `not_applicable: character_reference`。

- `INTERACTION_MASCOT_DECORATIVE`：删去角色，核心表达仍由其他图解完整承担。
- `INTERACTION_CONTACT_INVALID`：握持、扶压、支撑等必需接触未发生，或接触无法辨认。
- `INTERACTION_RESULT_UNCLEAR`：动作结果或情绪线索不可见，不能支撑文章意象。
- `INTERACTION_PHYSICS_INVALID`：受力、平衡、前后关系矛盾，不能由轻微滑稽夸张解释。

不得用异常肢体实现联动；也不因正常遮挡牺牲可读动作。情绪场景不要求物体发生变化，但姿态、表情和情境必须一致。

## 最多三次尝试

每个插图槽位最多三次生成，候选始终留在临时目录或工具生成目录。原图忠实度、角色一致性、四肢、场景联动及风格均通过后立即接受，不得为了显露合理遮挡的肢体再生成；之后的候选为 `ATTEMPT_AFTER_PASS_INVALID`，直接丢弃。

1. Attempt 1：原始生成，执行全部检查。
2. Attempt 2：只有实际失败才编辑当前失败候选。只修实际失败的特征，保留已合格的构图、动作和道具，不重画已合格结构；若失败为图内文字则移除该文字。不得显露已证明合理遮挡的肢体。若编辑不可用，则从固定参考和原始提示词整图重生并追加具体纠错。
3. Attempt 3：再失败时，从固定参考和原始提示词整图重生，加当前失败代码对应的纠错；新检查者重新检查。
4. 第三次仍失败：槽位未解决，不进入正式 `images/` 或 `guide.md`。

只有唯一失败是远侧遮挡不明，且原图的重叠几何确实满足完整覆盖时，可由新检查者对同一图复核，不生成新候选、不增加 attempt。不能用复核消除可见错误。

## 回归判例

- 两只短圆白手清晰连接身体、黑轮廓、无指尖 → PASS；闭合白色小手本身不是错误。
- 背面朝向明确，脸或海苔不可见，其他身份与结构证据通过 → 角色 PASS，不转正或补画。
- 短圆白手旁出现第三个附着肢体 → `ARM_EXTRA_OR_DUPLICATED`。
- 一只手被前景物件完整覆盖，覆盖区域和视角清晰 → PASS，无需入口线或补臂。
- 道具只在旁边、远侧手无踪迹 → `ARM_OCCLUSION_UNPROVEN` 或 `ARM_MISSING_OR_UNEXPLAINED`。
- 圆手与道具边缘融合，无法辨认接触边界 → `ARM_PROP_BODY_FUSION`。
- 角色合格但物件有立体渲染 → 角色 PASS，风格 `STYLE_RENDERING_INVALID`，不交付。

- 角色在道具旁挥手，主要动作完全由流程箭头承担 → `INTERACTION_MASCOT_DECORATIVE` 且 `STYLE_COMPOSITION_INVALID`。
- 短圆白手结构正确，却悬空没有压到要折的纸 → `INTERACTION_CONTACT_INVALID`。
- 角色表情、姿势相同，但各图身体忽高忽矮、海苔位置跳变 → `MASCOT_IDENTITY_DRIFT`。
- 趴伏时脚被躯干明确覆盖，或侧视远手被身体覆盖 → 可 PASS，记录边界和视角，不补画。

## 独立的原图忠实度前置门槛

每张候选（含基础、派生和场景）都实际打开用户 `source.png`，另行记录 `source_fidelity_check`。检查者只接收当前候选、原图、文字身份定义；不能只给新 front 自证。原图忠实度独立于结构和一般美感，五项检查中任一失败都不交付。

```yaml
source_fidelity_check:
  source: assets/mascot/source.png
  contour_strokes: 当前候选与原图的单次墨线、局部断笔、轻微变宽对照证据
  face_and_blush: 小眼小嘴与淡腮红相对身体尺度和无排线证据
  silhouette: 原图自然不对称和当前视角比例证据
  limb_integration: 短圆白手的尺度及与身体或物件关系证据
  scene_scale: 角色与环境共同组成场景的证据；单图填 not_applicable_character_reference
  failure_codes: []
  verdict: PASS
```

失败代码：`SOURCE_STROKE_DRIFT`（多重描线、密集毛边或蜡笔化）；`SOURCE_FACE_DRIFT`（五官/腮红放大、强腮红排线）；`SOURCE_SILHOUETTE_DRIFT`（对称贴纸化或比例明显偏离）；`SOURCE_LIMB_EMPHASIS`（手被放大或作为醒目配件）；`SOURCE_SCENE_SCALE_DRIFT`（角色成为大肖像、必要环境过少）。从像素给出结论，不根据提示词或生成器声明判断。

维护参考包必须先通过原图最小编辑校准槽，再通过无道具基础槽，才允许派生。各槽从 1 计数且最多 3 次；本轮记录新的基准哈希与测试槽 ID，不把旧失败槽暗中续到第 4 次。基础不通过时所有依赖槽标记 `BLOCKED_SOURCE_CALIBRATION`，不得使用旧版被否定参考补齐。未通过或被用户否定的资产从可用 manifest 移除，原件保留在历史提交或本轮归档。
