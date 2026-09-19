# 小饭团视觉语言与纯提示词模板

## 风格目标

依据用户提供的画画场景反推：黑色蜡笔／油性彩铅质感的极简手绘涂鸦。这是可见效果的描述，不是对实际绘画工具的鉴定。当前固定文字版本尚未进行生图测试。

- 黑色笔画有细颗粒、细碎露白和自然粗糙边缘；轮廓整体连贯，允许局部擦断，不画成刻意分节的虚线。
- 角色外轮廓较饱满，道具与水平基线更细、更随意。海苔是保留细小斜向缝隙的手涂黑块。不要用数值线宽约束这种相对层次。
- 粗糙感存在于笔画内部和边缘；白底、留白与稀疏细节保持画面干净，不将整个背景铺上纸纹或噪点。
- 小黑椭圆眼、很小的 w 形嘴、淡桃粉圆腮红；白色圆角三角身体、前下方黑海苔、两只短圆白手和两只贴底白色圆脚。
- 场景、动作、道具与画布参数独立于固定身份。新图沿用 16:9 不透明白底（允许最多 1 像素取整误差）、中央偏下构图、大量留白和简单水平基线。

## 固定风格与角色提示词

以下固定段采用本次讨论的文字草案。之后测试时保留该段，另外添加画布、场景和构图要求；不要追加光滑墨线、light and unbroken、强制连续无缺口等相互冲突的约束。不得将“干净”解释为消除蜡笔颗粒。当前只完成提示词推导与提交，未验证生成效果。

```text
A minimalist hand-drawn doodle illustration with the tactile quality
of black wax crayon or a soft wax-based colored pencil.

The black marks have fine grain, tiny irregular white flecks within
the strokes, and naturally rough edges. Lines vary gently in weight.
Contours remain readable and connected overall, with occasional
natural skips where the drawing material catches the surface.

The mascot's outer silhouette is fuller than the delicate, loosely
drawn prop details and horizontal ground line. Solid black areas
look hand-scribbled, retaining small gaps between overlapping marks.
Keep the white background clean and spacious.

Fantuan is a small white onigiri mascot with a plump, softly rounded
triangular body, a blunt rounded peak, gently widening sides,
and a broad curved base.

Its face has two tiny black oval eyes, a very small w-shaped mouth
between and slightly below the eyes, and two pale peach-pink
circular blush cheeks.

A single roughly rectangular black nori patch sits at the lower
center of the front body. It is filled with scribbled black marks
and a few fine diagonal white gaps.

The mascot has two short rounded white hands outlined in black.
A hand may be expressed as a simple open curved line when holding
an object. Two small rounded white feet with black outlines sit
close to the bottom of the body. No fingers, long jointed limbs,
shoes, or additional limbs.

The character feels innocent, earnest, slightly clumsy, and lovable.
Keep these identity features consistent while allowing its pose,
expression, and interaction with objects to change.

Mostly black and white, with tiny muted pastel accents.
Sparse details, generous whitespace, and a warm handmade feeling.
No gradients, 3D rendering, heavy shadows, text, logos, or watermarks.
```

## 场景层

画布单独写 `Wide 16:9 banner canvas, pure white background.`。场景层只描述当前动作或情绪、必要道具、接触及结果，并指定中央或偏下、大量留白、简单水平基线。画画场景不是角色身份的一部分；不把流程图、节点链或比较卡片作为场景表达。

## 调用与重试

每次内置 Image Gen 调用参数必须只有 `prompt`，同时省略 `referenced_image_paths` 与 `num_last_images_to_include`，不传空数组。生成者不查看历史图片或风格参考。

每槽最多三次。只有确证失败后才针对该问题修改文字重新生成；保存每次完整提示词与真实调用记录，不堆叠补丁，不将失败图传回工具。基准三次失败时停止依赖该基准的文章配图并交付失败证据。

用户明确提供风格对照图时，只允许隔离的视觉验收者查看；它不得执行生成或把图传给生成者。对照用于审核蜡笔颗粒、细碎露白、自然粗糙边缘、角色与道具的线条层次、角色占比与留白，不把参考图比例当成输出比例。生成者只接收确证问题的文字反馈。内部通过不等于用户审美认可，少量样本不证明稳定性。
