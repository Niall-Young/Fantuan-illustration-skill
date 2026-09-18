# 小饭团角色验收与有限重试

## 检查范围

角色检查只判断新版小饭团的身份与结构，不评价一般美感。默认 `FAIL`，只有逐侧证据确定、所有局部结论通过且无失败代码才能 `PASS`。另外单独记录风格检查；正式交付要求两项均通过。

## 检查者与输入边界

优先每次使用全新独立检查者，只给当前候选、`../assets/fantuan-character.png` 和本协议。不要给生成提示词、动作计划、预期结论或上一轮证据。无法独立检查时使用 `reviewer_mode: self_fallback` 并完整重新检查，不降低证据要求。

仅当用户明确要求重新定稿角色时，使用 `review_context: character_creation`：不给旧角色图，不拿候选自身作一致性依据，按本协议下文的身份锚点检查。定稿图须为无道具、无文字、正面全身单角色的白底方图，两手两脚可辨认。通过后保存为唯一角色资产；普通场景使用 `review_context: scene`，必须与已定稿资产对照。

## 原始像素检查

1. 打开当前原图。角色或任一手臂过小时查看局部放大；不能从提示词或缩略图补全结构。
2. 按身体附着区识别两条逻辑手臂，分别放入 `screen_left_arm`、`screen_right_arm`。交叉姿态可能让两个末端位于屏幕同一侧，不能按末端位置重复计数。
3. 分别追踪附着位置、末端、边界、颜色、接触或遮挡。新版允许短小白色圆手，不能因白色填充或闭合轮廓直接判错。
4. 检查脚部与身份锚点。动作线、道具线与肢体必须能区分。

## 新版结构与身份锚点

- 一个矮胖圆润三角白色身体，黑色手绘轮廓；小眼睛与极简嘴，下方正中黑色海苔，少量粉色腮红可选。表情可有眉线、弧线眼睛、张嘴和泪水；没有衣帽、写实米粒或人形躯干。
- 两只短小圆钝白色手臂，黑色轮廓，直接连接身体侧面或从侧面向前搭放。白色内填与开放根部都正常；判定关键是能辨认的短臂、圆末端、身体连接和无手指。不要强制轮廓整圈闭合。
- 两只小而扁圆的白色黑轮廓脚，紧靠身体下缘。允许坐姿或迈步，禁止长腿、鞋底、脚趾或额外脚。
- 允许远侧/低位肢体自然遮挡。两臂两脚是结构总数，不是可见数量配额。
- 拒绝尖手、长臂、人手手指、额外肢体、分离圆球手、道具融合或明显身份漂移；正确小手旁出现额外附着结构仍失败。

## 合理遮挡

以下任一像素关系成立即可，不要求把隐藏的手画出来：

- `visible_entry`：部分手臂轮廓进入明确前景边界；记录入口和被覆盖区域，使用 `partially_visible`。
- `full_prop_cover`：前景物件实际覆盖远侧附着区和短臂活动区域。记录重叠边界、覆盖区域、视角与接触关系；整条手臂被遮时不需要入口线。
- `full_body_cover`：清楚侧视或 3/4 视角把远侧附着区和短臂区域置于身体后方。

“没看到”、道具相邻或模糊不算遮挡证据。脚部可用同样的重叠几何证明遮挡；趴坐时身体底缘覆盖脚部也需记录具体边界。遮挡不能挽救边界外可见的错误肢体。

## 强制内部证据结构

每次在执行上下文中填写，不另存报告文件。下列占位内容必须替换为当前像素证据：

```yaml
image: /absolute/path/current-candidate.png
attempt: 1
reviewer_mode: independent
review_context: scene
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
feet:
  evidence: 两只短圆脚的附着、数量、形状或具体遮挡证据
  failure_codes: []
  verdict: PASS
identity_anchors:
  evidence: 身体比例、脸、海苔及平面手绘身份；场景需对照定稿图
  failure_codes: []
  verdict: PASS
failure_codes: []
final_verdict: PASS
```

允许值与组合：

- `attempt`: `1 | 2 | 3`；`reviewer_mode`: `independent | self_fallback`；`review_context`: `scene | character_creation`。
- `state`: `visible | partially_visible | occluded | not_visible_unproven`。
- `geometry`: `short_rounded_outline | invalid_shape | not_visible_due_to_proven_occlusion | not_visible_unproven | unclear`。
- `color`: `white_fill_black_outline | other | not_visible_due_to_proven_occlusion | not_visible_unproven | unclear`。
- `occlusion_mode`: `none | visible_entry | full_prop_cover | full_body_cover`。
- 可见手必须为 `short_rounded_outline` + `white_fill_black_outline`，`visible` 对应 `none`，`partially_visible` 对应 `visible_entry`。
- 全遮挡必须使用两个 `not_visible_due_to_proven_occlusion` 与 `full_prop_cover` 或 `full_body_cover`，不需要入口线但要解释完整覆盖。
- `not_visible_unproven` 的几何/颜色同名，遮挡模式 `none`，必定 `FAIL`。
- 所有字段必填，不适用的遮挡字段填 `none`。不允许 unknown、maybe、模糊推测或空证据。顶层失败代码是局部去重并集；任一局部失败或不确定时 `final_verdict: FAIL`。

## 角色失败代码

- `ARM_SHAPE_INVALID`：尖手、长臂、手指、人形关节、分离手球或不符合定稿的手臂。
- `ARM_EXTRA_OR_DUPLICATED`：额外或重复肢体，或无法建立两条手臂的一对一映射。
- `ARM_PROP_BODY_FUSION`：道具与肢体/身体融合，无法辨识边界。
- `ARM_OCCLUSION_UNPROVEN`：声称遮挡却只有邻近、缺乏实际覆盖。
- `ARM_MISSING_OR_UNEXPLAINED`：肢体不可见，且无成立的遮挡关系。
- `ARM_EVIDENCE_UNCLEAR`：放大后仍不能判断附着、末端或几何。
- `FOOT_STRUCTURE_INVALID`：脚数量或结构错误，或无证据的缺失。
- `MASCOT_IDENTITY_DRIFT`：角色数量、身体、脸、海苔、比例或平面手绘身份不符合定稿。

## 独立的风格检查

在角色证据表之外记录 `style_check: {evidence: ..., failure_codes: [...], verdict: PASS|FAIL}`，不修改角色判定。只检查明确约束，不打审美分：

- `STYLE_BACKGROUND_INVALID`：背景有可见底色、渐变、纸纹或透明背景。检查 alpha；不可感知的栅格近白误差不等于灰底，不承诺逐像素精确白值。
- `STYLE_RENDERING_INVALID`：角色或道具使用材质、3D 体积、投影，而非统一平面黑线。
- `STYLE_COMPOSITION_INVALID`：场景不是 16:9（容许尺寸取整的最多 1 像素误差；角色定稿例外），留白明显不足，或出现未经明确要求的流程链路/卡片故事板。
- `STYLE_COLOR_OR_TEXT_EXCESS`：大面积彩色、过量装饰或未经要求的标题/密集文字。

角色检查者只做角色检查；生成执行者按用户要求另做风格检查，因此不向独立角色检查者泄露提示词。角色定稿额外检查方图、全身、无道具文字。

## 最多三次尝试

每个角色定稿或插图槽位最多三次生成，候选始终留在临时目录或工具生成目录。角色与风格均通过后立即接受，不得为了显露合理遮挡的肢体再生成；之后的候选为 `ATTEMPT_AFTER_PASS_INVALID`，直接丢弃。

1. Attempt 1：原始生成，执行全部检查。
2. Attempt 2：只有实际失败才编辑。肢体失败只修对应肢体，保留构图、动作、文字和道具；风格/身份失败只修对应区域或表现，不重画已合格结构。不得显露已证明合理遮挡的肢体。若编辑不可用，则从原始提示词整图重生并追加具体纠错。
3. Attempt 3：再失败时，从原始提示词整图重生，加当前失败代码对应的纠错；新检查者重新检查。
4. 第三次仍失败：槽位未解决，不进入正式 `images/` 或 `guide.md`；定稿失败则不替换角色资产，也不启动依赖它的场景生成。

只有唯一失败是远侧遮挡不明，且原图的重叠几何确实满足完整覆盖时，可由新检查者对同一图复核，不生成新候选、不增加 attempt。不能用复核消除可见错误。

## 回归判例

- 两只短圆白手清晰连接身体、黑轮廓、无指尖 → PASS；闭合白色小手本身不是错误。
- 短圆白手旁出现第三个附着肢体 → `ARM_EXTRA_OR_DUPLICATED`。
- 一只手被前景物件完整覆盖，覆盖区域和视角清晰 → PASS，无需入口线或补臂。
- 道具只在旁边、远侧手无踪迹 → `ARM_OCCLUSION_UNPROVEN` 或 `ARM_MISSING_OR_UNEXPLAINED`。
- 圆手与道具边缘融合，无法辨认接触边界 → `ARM_PROP_BODY_FUSION`。
- 角色合格但物件有立体渲染 → 角色 PASS，风格 `STYLE_RENDERING_INVALID`，不交付。
