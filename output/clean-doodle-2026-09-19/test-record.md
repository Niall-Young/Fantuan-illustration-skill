# 原提示词干净涂鸦测试

日期：2026-09-19。模式：内置 Image Gen，`generation_mode: prompt_only`。

## 当前证据边界

上一轮的风格通过结论已被用户反馈推翻，本轮明确撤销并不继承该结论。未读取旧报告、旧提示词或旧生成图作为本轮依据。用户认可的原第一张保留，不重生、不打开作为参考。历史归档文件不改写；它们不构成本轮证据。

文章：https://my.feishu.cn/wiki/RS0JwKS75iwwIFkVxQ2cQUNnn6b 。通过 lark-cli 读取正文（revision 6），未下载或查看文章图片；本目录 article-text.xml 已去掉图片节点。

原提示词只将画布设为 16:9。基准第一次逐字使用用户给出的画画场景；默认模板与它一致。每次调用参数只有 prompt，重试不输入候选图。生成者是无历史隔离子代理，独立验收者在身份验收完成后单独查看用户图二，只向生成者反馈确证问题的文字，不传参考图。每槽最多三次，基准三次失败立即停止文章生成。

结构、场景互动、风格分别判定。检查原像素及必要局部放大；风格看干净克制、轮廓重量和破碎情况、角色占比与留白，不能靠干笔或笔压通过。图二的 5:2 不覆盖输出 16:9 要求。

内部通过不是用户审美认可，少量样本不是稳定性证明。本任务不推送、不发布文章、不更新全局安装副本。

## 运行结果

完整提示词、实际参数、原始候选、返回元数据与独立审核保存在 attempts/。

- Baseline 1：FAIL。独立检查发现黑色实心鞋状脚（`FOOT_STRUCTURE_INVALID`、`MASCOT_IDENTITY_DRIFT`），肩侧轮廓厚重破碎（`STYLE_OVERWORKED_STROKES`）；两只短白手及画画接触通过。原图 1672×941，在 16:9 的一像素取整容差内。
- Baseline 2：已准备针对性修正，仅加入白色黑边小圆脚一句，并将 Minimal black line art 一行明确为干净连续、不破碎复描的轮廓。没有修改场景、扩写整段角色规范或叠加旧补丁。结果：结构 PASS、互动 PASS、风格 FAIL，唯一失败码 `STYLE_OVERWORKED_STROKES`。肩部断开的粗黑段与侧腹、手脚重黑圈仍可见。
- Baseline 3：最后一次重生。保留已奏效的白脚一句；删除第二次无效的 Style 行修正，改写原角色笔触句，针对性要求轻巧连续轮廓、避免重黑带/圈。不改场景，不叠加上一条无效补丁。结果：结构 FAIL、互动 PASS、风格 PASS，总判 FAIL；唯一失败码 `FOOT_STRUCTURE_INVALID`，右下脚部可见区域为黑色实填。风格为本次隔离审核的内部判断，并非用户审美认可。


## 逐次原始候选（失败证据，不是正式交付图）

### 基准尝试 1

![基准尝试 1 原始候选](attempts/baseline-1.png)

[完整提示词](attempts/baseline-1.prompt.txt) · [真实调用参数](attempts/baseline-1.call.json) · [返回记录](attempts/baseline-1.result.json) · [独立审核](attempts/baseline-1.review.json)

### 基准尝试 2

![基准尝试 2 原始候选](attempts/baseline-2.png)

[完整提示词](attempts/baseline-2.prompt.txt) · [真实调用参数](attempts/baseline-2.call.json) · [返回记录](attempts/baseline-2.result.json) · [独立审核](attempts/baseline-2.review.json)

### 基准尝试 3

![基准尝试 3 原始候选](attempts/baseline-3.png)

[完整提示词](attempts/baseline-3.prompt.txt) · [真实调用参数](attempts/baseline-3.call.json) · [返回记录](attempts/baseline-3.result.json) · [独立审核](attempts/baseline-3.review.json)

## 最终状态与验证

基准三次均未全部通过，停止生成文章第二、三张。第二、三张只保留未执行的文字规划（scene-plan.json），未调用生成工具。正式 images/ 没有新增候选。[guide.md](guide.md) 仅保留用户认可的原第一张链接。本轮没有合格基准或文章新图，最终未解决代码为 `FOOT_STRUCTURE_INVALID`。

- 默认模板与首轮真实 prompt 逐字一致（仅文件尾换行不属于 prompt）。
- 三次真实调用都只含 prompt；保存文字、调用记录、结果 SHA-256 均一致；均为 RGB 1672×941，符合 16:9 的 1 像素取整容差。
- 三份独立审核包含逐侧手臂、脚、身份、互动与风格证据；审核者检查原像素及局部放大。
- Skill quick_validate 通过，README/AGENTS 相对链接检查通过，git diff --check 通过。
- README: updated：中英文同步原提示词、隔离验收和停止条件。AGENTS.md: updated：根目录与 Skill 子目录同步相同边界；适用层级无冲突。
- 仓库起始状态干净，创建 codex/restore-original-doodle-template 分支。按用户要求保留并提交本轮候选与真实记录，它们是必要测试交付物；未新增忽略规则。局部查看放大图只在临时目录，未进入仓库。
- 没有推送、发布、替换原第一张或修改全局安装副本。少量样本不证明稳定性。

## 用户反馈更正

后续用户指出本轮生成缺少参考图的蜡笔粗糙感，第三次审核中的风格 PASS 已被该反馈推翻，不再作为风格恢复证据。原始逐次审核 JSON 保留作历史记录，不改写当时判断。新固定提示词改为蜡笔／油性彩铅颗粒、细碎露白和自然粗糙边缘；本次仅推导并提交文字，尚未生图测试，未开启新轮次。
