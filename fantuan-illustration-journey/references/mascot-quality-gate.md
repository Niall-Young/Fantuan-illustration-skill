# 小饭团角色验收与有限重试

## 检查范围

本协议依据 [文字角色规范](character-spec.md) 审核纯提示词候选，不读取或输入参考图片。角色检查判断可辨认的身份与四肢结构，不评价一般美感。默认 FAIL；逐侧证据确定、所有局部通过且无失败代码才 PASS。互动和笔触另行检查，全部通过才交付；用户反馈可推翻漏检结论。

## 检查者与输入边界

每次优先使用无历史上下文的独立检查者，只给当前候选、文字角色规范与本协议。不要给实际生成提示词、动作计划、旧图、预期结论或上一轮证据；独立身份检查完成后，互动检查可接收文章意图。无法独立检查时使用 reviewer_mode: self_fallback，不降低证据要求。

使用 review_context: prompt_only_scene，reference_assets: []。候选本身可以打开和放大，但不得作为下一次生图输入。四肢结构必须由当前像素证明；不能从提示词补全看不见的手脚。

## 原始像素检查

1. 打开当前候选原始像素。角色或任一手臂过小时查看局部放大；不能从提示词或缩略图补全结构。
2. 按身体附着区识别两条逻辑手臂，分别放入 `screen_left_arm`、`screen_right_arm`。交叉姿态可能让两个末端位于屏幕同一侧，不能按末端位置重复计数。
3. 分别追踪附着位置、末端、边界、颜色、接触或遮挡。新版允许短小白色圆手，不能因白色填充或闭合轮廓直接判错。
4. 分别检查左右脚的附着、末端、形状、颜色及遮挡，再检查身份锚点。按身体附着侧追踪逻辑肢体，交叉姿势不按末端坐标重复计数。动作线、道具线与肢体必须能区分。

5. **开放式手部**：文字规范中的 C/U 形内弧是有效的短手表达。结合局部圆弧、白色区域、所在身体侧与动作判断；根部不接身体外轮廓或线条开放不构成失败。记录 `body_arm_boundary` 与 `hand_foot_separation`，不把躯干下缘、脚、动作符号重复数成手。
6. **附着与重叠**：允许身体前方搭手、贴脸与海苔边缘重叠。接近海苔本身不是错误；只有明确从道具长出、成为物件把手、漂浮且无身体关系，或放大后仍无法映射到身体时才判附着失败。

## 新版结构与身份锚点

依据 [文字角色规范](character-spec.md) 判断当前视角下的身份特征。固定 IP，不固定中性姿势。首次提示词不拼入整张证据表。

- 身体：圆润三角白色饭团，保持略宽于高、圆顶宽底、自然不对称与黑色颗粒手绘轮廓；可倾斜、趴坐。
- 海苔：正面下部中央单片黑色，允许斜向白笔痕；侧视遵循前侧投影。背面没有海苔，不强制补画包底、黑腰带或背片。
- 五官：小黑圆眼、简笔嘴、淡桃粉颗粒腮红；情绪可变，尺度与位置保持角色一致。
- 手臂：两只短圆白色黑边手，允许身体内侧的开放 C/U 弧、挥手弯臂、贴脸手与简化的圆钝凸起。无需双根部接外轮廓、无需闭合成圆球；不能因这些固有画法判错。拒绝写实多指人手、长细手指、尖端、长肘臂和额外肢体。
- 脚：两只白色黑边小圆脚，贴近下缘，坐姿可前伸；无长腿、鞋或脚趾。
- 自然干笔颗粒、局部重笔、腮红纹理正常，不因不够光滑判风格失败。不能反过来强化成脏乱底纹或 3D 材质。
- 两臂两脚是总数，不是必须全部露出的配额；视角、动作、前景覆盖均可形成自然遮挡。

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
review_context: prompt_only_scene
reference_assets: []
screen_left_arm:
  state: visible
  attachment: 身体附着位置或前表面开放弧所在区域及其关系
  endpoint: 圆末端位置或可见轮廓进入遮挡物的位置
  geometry: short_rounded_outline
  body_arm_boundary: 局部轮廓或开放弧如何表示身体上的短手
  hand_foot_separation: 手与脚的位置和边界区别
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
  body_arm_boundary: 被前景物件覆盖的局部区域
  hand_foot_separation: 手部遮挡区域与可见脚的位置区别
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
  evidence: 对照文字规范检查身体比例、顶部弧度、脸的位置间距、海苔比例走向和手脚尺度；不可见特征记录当前视角或具体遮挡
  failure_codes: []
  verdict: PASS
failure_codes: []
final_verdict: PASS
```

允许值与组合：

- `attempt`: `1 | 2 | 3`；`reviewer_mode`: `independent | self_fallback`；`review_context`: `prompt_only_scene`。
- `state`: `visible | partially_visible | occluded | not_visible_unproven`。
- `geometry`: `short_rounded_outline | small_flat_rounded_outline | invalid_shape | not_visible_due_to_proven_occlusion | not_visible_unproven | unclear`；可见脚使用 `small_flat_rounded_outline`。
- `color`: `white_fill_black_outline | other | not_visible_due_to_proven_occlusion | not_visible_unproven | unclear`。
- `occlusion_mode`: `none | visible_entry | full_prop_cover | full_body_cover`。
- `short_rounded_outline` 包含文字规范中的开放 C/U 手部和圆钝贴脸手，不要求闭合轮廓或外侧根部。可见手必须为 `short_rounded_outline` + `white_fill_black_outline`，`visible` 对应 `none`，`partially_visible` 对应 `visible_entry`。
- 全遮挡必须使用两个 `not_visible_due_to_proven_occlusion` 与 `full_prop_cover` 或 `full_body_cover`，不需要入口线但要解释完整覆盖。
- `not_visible_unproven` 的几何/颜色同名，遮挡模式 `none`，必定 `FAIL`。
- 所有字段必填，不适用的遮挡字段填 `none`。不允许 unknown、maybe、模糊推测或空证据。顶层失败代码是局部去重并集；任一局部失败或不确定时 `final_verdict: FAIL`。

## 角色失败代码

- `ARM_SHAPE_INVALID`：尖手、长臂、写实或分叉长手指、人形关节、无身体关系的漂浮手球；不包括文字规范允许的圆钝凸起或开放 C/U 弧。
- `ARM_EXTRA_OR_DUPLICATED`：额外或重复肢体，或无法建立两条手臂的一对一映射。
- `ARM_PROP_BODY_FUSION`：道具与肢体/身体融合，无法辨识边界。
- `ARM_OCCLUSION_UNPROVEN`：声称遮挡却只有邻近、缺乏实际覆盖。
- `ARM_MISSING_OR_UNEXPLAINED`：肢体不可见，且无成立的遮挡关系。
- `ARM_EVIDENCE_UNCLEAR`：放大后仍不能判断附着、末端或几何。
- `ARM_BODY_BOUNDARY_UNCLEAR`：放大后仍无法从躯干、脚或符号区分逻辑手部；不能仅因使用文字规范中的开放内弧判错。
- `ARM_ATTACHMENT_INVALID`：手明确成为物件把手、从错误对象长出或漂浮且无身体关系；正常前表面开放手及合理的海苔重叠不适用。
- `FOOT_STRUCTURE_INVALID`：脚数量或结构错误，或无证据的缺失。
- `MASCOT_IDENTITY_DRIFT`：角色数量、身体、脸、海苔、比例、手脚尺度或笔触偏离文字规范；视角和表情带来的合理变化不算漂移。

## 独立的风格检查

生成执行者依据 [视觉规范](fantuan-style.md) 单独检查；角色 PASS 不构成画风证据。只看当前像素是否呈现文字规定的自然笔压、干笔与线条层级，不读取风格图片。

查看肩部、侧腹、一只可见手或脚和一处道具线（无道具则不适用）。记录具体位置的粗细起落、收笔、干笔缺口和层级；同时排除持续复描成黑带与等宽平滑勾边。不要估报线宽数值或用阈值替代观察；海苔有纹理不证明其他线条也有手绘感。局部重笔、正常交叠和略不均匀边缘不是自动失败。

在角色证据之外记录以下字段；不能只填“黑线手绘、层级正常”或引用角色审核 PASS：

```yaml
style_check:
  style_basis: references/fantuan-style.md; text only
  stroke_samples:
    - region: shoulder
      evidence: 位置、当前笔压变化与干笔特征、是否重描成带或等宽平滑化
    - region: flank
      evidence: 同上
    - region: visible_hand_or_foot
      evidence: 同上
    - region: prop_or_not_applicable
      evidence: 道具是否同样保留自然笔性，无道具则说明
  line_hierarchy: 身体、手脚、道具与基线的相对重量
  dry_ink_distribution: 局部缺口还是长段重复描线
  scene_scale_and_whitespace: 整幅角色占比与留白
  evidence: 背景、比例、留白、配色、文字与渲染检查
  failure_codes: []
  verdict: PASS或FAIL
```

身份和风格均以文字规范为依据，不向独立检查者暗示期望结论。

- `STYLE_STROKE_HIERARCHY_DRIFT`：身体、手脚、道具和基线的视觉重量关系违背文字规范中的层级，例如所有物件统一粗描边，或角色被削成与细基线同等重量。仅有“更细”不能通过。
- `STYLE_OVERWORKED_STROKES`：长段反复描线累积成宽黑带、密集毛边或沉重描边圈，使自然笔压节奏被连续黑带取代。局部重笔、干笔露白和真实接触处短暂叠线不属于此代码。
- `STYLE_STROKE_CHARACTER_LOST`：身体、手脚或道具成为均匀细线、平滑勾边，缺少自然笔压变化与收笔，手绘感仅剩海苔或腮红纹理。线条纤细、角色正确也不能通过。

- `STYLE_BACKGROUND_INVALID`：新生成文章场景背景有可见底色、渐变、纸纹或透明背景。检查 alpha；不可感知的栅格近白误差不等于灰底，不承诺逐像素精确白值。
- `STYLE_RENDERING_INVALID`：角色或道具使用材质、3D 体积、厚重投影或明暗塑形，而非统一平面黑线。少量贴地水平短线可用，局部线条颗粒、海苔笔痕与腮红颗粒不等于材质渲染。
- `STYLE_COMPOSITION_INVALID`：场景不是 16:9（容许尺寸取整的最多 1 像素误差），缺少水平基线，留白明显不足，或出现流程链路、节点、对比卡片或故事板。
- `STYLE_COLOR_OR_TEXT_EXCESS`：大面积彩色、过量装饰或任何文字、标志或水印。

角色检查者检查文字身份特征、角色结构与一致性，不向其泄露生成提示词或期待结论。生成执行者另行检查场景联动和视觉规范；任一项失败都不交付。

## 场景联动检查

单独记录 `interaction_check: {article_intent: ..., action_or_emotion: ..., contact_evidence: ..., visible_result: ..., failure_codes: [...], verdict: PASS|FAIL}`。联动检查者可接收文章意图，但必须从候选像素说明动作或情绪。

- `INTERACTION_MASCOT_DECORATIVE`：删去角色，核心表达仍由其他图解完整承担。
- `INTERACTION_CONTACT_INVALID`：握持、扶压、支撑等必需接触未发生，或接触无法辨认。
- `INTERACTION_RESULT_UNCLEAR`：动作结果或情绪线索不可见，不能支撑文章意象。
- `INTERACTION_PHYSICS_INVALID`：受力、平衡、前后关系矛盾，不能由轻微滑稽夸张解释。

不得用异常肢体实现联动；也不因正常遮挡牺牲可读动作。情绪场景不要求物体发生变化，但姿态、表情和情境必须一致。

## 最多三次尝试

每个插图槽位最多三次生成，候选始终留在临时目录或工具生成目录。文字身份、角色一致性、四肢、场景联动及风格均通过后立即接受，不得为了显露合理遮挡的肢体再生成；之后的候选为 `ATTEMPT_AFTER_PASS_INVALID`，直接丢弃。

1. Attempt 1：只用完整文字模板生成，执行全部检查。
2. Attempt 2：真实失败后，保留角色/风格段与有效场景要求，只针对失败改写相应句子，从文字重新生成，不传失败图。
3. Attempt 3：仍失败时做最后一次纯文字重生，删除无效补丁，保留明确失败对应的修正。使用全新检查者。
4. 第三次仍失败：标记未解决，不进入正式 images/ 或 guide.md。禁止自行另起轮次绕过上限；只有用户明确要求新一轮测试才记录新轮次。

用户反馈或新像素证据证明先前漏检时，先撤销对应检查的错误 PASS，记录真实失败代码，并将该图移出正式图片与指南；这不是通过后的无故重试。剩余尝试继续计入原槽位的三次上限，不重置次数，不以旧 PASS 压过当前证据。

只有唯一失败是远侧遮挡不明，且原图的重叠几何确实满足完整覆盖时，可由新检查者对同一图复核，不生成新候选、不增加 attempt。不能用复核消除可见错误。

## 回归判例

- 两只短圆白手通过身体外侧连接或文字规范中的前表面开放弧清晰表达 → PASS；闭合白色小手本身不是错误。
- 背面朝向明确，脸或海苔不可见，其他身份与结构证据通过 → 角色 PASS，不转正或补画。
- 短圆白手旁出现第三个附着肢体 → `ARM_EXTRA_OR_DUPLICATED`。
- 一只手被前景物件完整覆盖，覆盖区域和视角清晰 → PASS，无需入口线或补臂。
- 道具只在旁边、远侧手无踪迹 → `ARM_OCCLUSION_UNPROVEN` 或 `ARM_MISSING_OR_UNEXPLAINED`。
- 圆手与道具边缘融合，无法辨认接触边界 → `ARM_PROP_BODY_FUSION`。
- 角色合格但物件有立体渲染 → 角色 PASS，风格 `STYLE_RENDERING_INVALID`，不交付。
- 角色和四肢合格、道具线较细，但左肩到侧腹是反复描过的粗黑带，手脚也被描成厚重黑圈 → `STYLE_OVERWORKED_STROKES` 与 `STYLE_STROKE_HIERARCHY_DRIFT`，不交付。修复失控复描并恢复自然笔性，不统一削细，不改动作或揭露隐藏肢体。
- 轮廓已变细，但身体和手脚像等宽描图，只有海苔保留颗粒 → `STYLE_STROKE_CHARACTER_LOST`，不能称为画风恢复。

- 角色在道具旁挥手，主要动作完全由流程箭头承担 → `INTERACTION_MASCOT_DECORATIVE` 且 `STYLE_COMPOSITION_INVALID`。
- 短圆白手结构正确，却悬空没有压到要折的纸 → `INTERACTION_CONTACT_INVALID`。
- 角色表情、姿势相同，但各图身体忽高忽矮、海苔位置跳变 → `MASCOT_IDENTITY_DRIFT`。
- 趴伏时脚被躯干明确覆盖，或侧视远手被身体覆盖 → 可 PASS，记录边界和视角，不补画。

## 文字身份一致性

identity_anchors 必须说明：圆顶宽底的白色三角体、小五官的位置与尺度、海苔位置、两只短圆手和两只贴底小圆脚。遮挡特征记录具体边界，姿势变化不能改变身份；无法证明时 FAIL。不同视角不要求相同像素比例，不伪造与未打开图像的对照结论。

纯提示词审查不填写 reference_fidelity_check，不声称像素级复刻固定图片。身体、面部、海苔或肢体偏离文字规范时使用 MASCOT_IDENTITY_DRIFT；线条机械化使用 STYLE_STROKE_CHARACTER_LOST，失控复描使用 STYLE_OVERWORKED_STROKES。
