---
name: fantuan-illustration-journey
description: "Create article and material illustration packages in the 小饭团的奇妙之旅 style. Use when the user asks in Chinese or English to 给文章配图, 给这篇文章做插图/配图, 按文章结构生成一组图, 为正文插图, create article illustrations, make images for an article, or turn pasted text/Markdown/PRDs/campaign materials into inline illustrations. Trigger before generic imagegen: read the source, choose placement anchors, plan each brief, load assets/fantuan-character-model-sheet.png as the mascot anatomy/IP sheet plus assets/fantuan-character-reference.png as the front-view identity reference, write prompt-level constraints for one flat 2D mascot, two short line arms, two tiny line feet, and soft-3D cutout paper/object nodes on exact #F4F4F2, then produce images/ plus guide.md."
---

# 小饭团的奇妙之旅

## Overview

Use this skill to turn an article, document, PRD, content draft, campaign material, or pasted text into a complete illustration package: planned insertion points, generated images, and a Markdown guide explaining where to place each image.

Always read `references/fantuan-style.md` before writing image prompts or final placement guidance. Use `assets/fantuan-character-model-sheet.png` as the primary mascot anatomy/IP reference and `assets/fantuan-character-reference.png` as the front-view identity reference whenever the tool supports reference images. Scene style is prompt text only, not an image reference.

Use `image_gen` only as the downstream generation tool. Do not replace this skill's article reading, placement planning, prompt planning, file naming, or guide-writing workflow with a generic image generation flow.

Default visual direction: this skill creates quiet supporting illustrations for articles, not cover art, posters, decorative hero images, or full-scene key visuals. The article is the main content; illustrations must feel like small inline visual essays that support reading without competing for attention. Use the exact fixed background color `#F4F4F2`. The scene should follow a clean whiteboard annotated-node/storyboard language: one or more small visual nodes, tiny paper scraps or tape tabs, sparse colored dots, red underlines, and short handwritten annotations. Choose the structure from the article moment: a single concept can be one annotated node with no connector line; a contrast can use two separated nodes; a process, journey, or timeline can use 3-5 nodes arranged left-to-right with thin hand-drawn black connector lines or arrows. Content nodes and props must be light soft-3D/cutout objects with subtle paper thickness, layered edges, occlusion, and very soft shadows; only the mascot and annotation marks are flat 2D. Do not use matte-gray platforms, plinths, floating islands, rocky terrain chunks, soil bases, cliffs, or scenic bases. Small plants, sprouts, leaves, and grass marks are allowed when they are article-relevant symbols drawn on paper cards, notes, or small nodes; they must not become a landscape base. 小饭团 must stay as the same flat 2D mascot in every image, interacting with the relevant node or path.

小饭团 character consistency is mandatory. Treat `assets/fantuan-character-model-sheet.png` as the locked mascot model sheet and `assets/fantuan-character-reference.png` as the front-view identity lock, not loose inspiration images and not characters to redesign per scene.

Reference-image workflow:

- Before the first `image_gen` call, load, view, or attach both `assets/fantuan-character-model-sheet.png` and `assets/fantuan-character-reference.png` so the image generation step can see the mascot references. Use the model sheet as the primary anatomy/IP input and the front-view PNG as the face/nori/color identity input; the text rules below are secondary guardrails.
- In every image prompt, explicitly say the model sheet is for identity/anatomy only, not composition, and that the final article illustration should contain exactly one 小饭团 unless the user explicitly asks for multiple mascots.
- In every image prompt, explicitly say that only pose/action may change.
- In every image prompt, state the scene style as text: exact `#F4F4F2` background, whiteboard annotated-node composition, small object clusters, optional hand-drawn connector lines, paper/tape details, colored dots, red underlines, and sparse handwritten notes.
- Do not ask image generation to invent 小饭团 from text alone when the reference image can be supplied or made visible.
- Do not copy the square reference-canvas or model-sheet composition into the article illustration. Use only the mascot identity/anatomy from the references; the final illustration must still be a 16:9 article scene.
- Keep 小饭团 as one character. Do not reproduce the model-sheet's multiple views or multiple reference copies unless the user explicitly asks for multiple mascots.
- Do not make 小饭团 match the scene style by turning it into a 3D cutout, realistic object, new sticker style, or new body design. The scene can change; the mascot identity cannot.
- If `assets/fantuan-character-model-sheet.png` is missing or visibly unsuitable, create a new model sheet from the front-view reference first and save it as `assets/fantuan-character-model-sheet.png` before generating article illustrations.
- If `assets/fantuan-character-reference.png` is missing or visibly unsuitable, use Image Gen to create a new fixed square front-view mascot reference first and save it as `assets/fantuan-character-reference.png` before generating article illustrations.
- If image generation cannot use or see the 小饭团 reference images, do not generate final images by default. Produce the illustration plan and explain that stable mascot output requires the reference images; proceed with text-only fallback only if the user explicitly accepts the drift risk.

Generation-prompt anatomy constraints:

- Before every `image_gen` call, include an explicit mascot anatomy budget in the prompt: exactly one 小饭团, one upright rounded triangular body, one left short line arm, one right short line arm, and exactly two tiny curved line feet.
- For each planned image, write a small arm map before generating: `left arm = ...`, `right arm = ...`, `feet = ...`. Keep each arm a single short rounded black stroke attached to its own body side.
- Prefer anatomy-safe actions: observing, leaning slightly, standing beside a node, aiming one short line arm toward a nearby note, nudging a prop with one short side arm, or walking with two tiny line feet. Avoid actions that require gripping, fingers, long reach, climbing, crawling, kneeling, running, carrying large objects, pulling ropes, or multiple action frames.
- Keep connector lines, motion marks, arrows, red underlines, and black doodles visibly detached from 小饭团's body sides and feet so they cannot read as extra arms or legs.
- Keep props outside the body silhouette. Do not attach tools, signs, bags, tape, strings, or note cards to 小饭团's body in a way that can become a third arm or accessory.
- If an article moment seems to need a complex gesture, move the action into nearby props, annotations, node layout, or a connector path instead of changing 小饭团's anatomy.

Locked mascot rules:

- Keep the same compact rounded triangular body in every image: upright front or slight 3/4 front view, soft off-white fill, smooth black outline, flat sticker-like rendering, no side-profile body, no crawling/kneeling body, no stretched body.
- Keep the same simple face: two small dark dot eyes, optional tiny mouth only, tiny blush optional, no eyebrows, no expressive detailed face, no changed eye style.
- Keep the same lower-front nori patch: dark green/charcoal rounded rectangle centered on the lower third of the body, about one-third of body height, not a bag, clothing, shadow, or movable prop.
- Keep hands/arms as exactly two total short rounded dark charcoal line strokes attached to the body sides, like 小黑线手: one left arm and one right arm only. Arm length should stay short, about 20-30% of body width. No third arm, hidden/back arm, duplicated arm, extra black curve attached to the body, long reaching arms, elbows, human hands, index fingers, separated fingers, gloves, sleeves, mittens, circles, or detailed hands.
- Keep feet as exactly two total tiny dark charcoal curved line strokes tucked directly under the body, like 小黑线脚. Each foot is a short rounded-cap line, not a filled oval blob, shoe, toe shape, stick leg, long thin leg, crawling leg, kneeling leg, extra third foot, or foot extending far from the body.
- Keep detail level consistent across the image set: at most 2-3 subtle flat rice-grain marks, no realistic rice texture, no uneven sketch complexity, no extra accessories, clothes, hair, hats, or props attached to the body.
- Express action with nearby props, small body tilt, and short line arms; do not change mascot anatomy to fit the action.

## Workflow

1. Read the full source material before planning images.
2. Identify the best places for illustrations:
   - Prefer major section openings, important concept transitions, examples, summaries, or emotional beats.
   - Do not create an image for every paragraph.
   - Merge nearby ideas into one illustration when they serve the same reader need.
3. Create an image plan before generating anything. For each planned image, specify:
   - placement anchor: heading, paragraph summary, quote, or nearby text
   - image purpose: what the reader should understand or feel
   - scene/story: whether this is a small story moment or a single explanatory image
   - 小饭团 action: what 小饭团 is doing in the scene
   - 小饭团 anatomy budget: exactly one mascot; left arm action; right arm action; exactly two tiny feet; no extra body-attached marks
   - 小饭团 reference use: confirm `assets/fantuan-character-model-sheet.png` is used as the anatomy/IP reference and `assets/fantuan-character-reference.png` is used as the front-view identity reference; explain how only the action/pose changes
   - scene prompt use: choose and describe the whiteboard annotated-node/storyboard scene rules in text; do not use any scene image as a generation reference
   - scene structure: choose `single-node focus`, `two-node contrast`, or `multi-node journey` based on the article moment
   - style split: what content nodes/props are soft-3D cutout paper objects, what annotation marks stay flat 2D, and how 小饭团 remains flat 2D
   - visual weight: the one main idea, 1-5 small nodes as needed, at least 55% calm negative space, muted color, and soft shadow level
   - key visual elements: object node(s), optional left-to-right story path, optional connector line, paper scraps/tape tabs, colored dots, red underlines, sparse doodle accents
   - optional handwritten text: short, sparse note-like text only when it improves comprehension
   - alt text
4. Generate each image with `image_gen`:
   - load or attach `assets/fantuan-character-model-sheet.png` and `assets/fantuan-character-reference.png` as the identity/anatomy references for 小饭团
   - preserve the mascot's silhouette, face, nori patch, short black line hands/arms, two tiny black line feet, and flat 2D line-and-fill rendering from the reference
   - change only the scene-specific action/pose through the written two-arm anatomy budget, small arm angle changes, a tiny body tilt, nearby props, and sparse detached motion marks
   - build the scene as a whiteboard annotated-node/storyboard composition, not a platform, diorama, or floating island; content cards, stacks, notes, tape, pins, dots, and props must have light cutout/soft-3D depth cues; use flat 2D connector lines only when the idea needs sequence, movement, comparison, or causality
   - default aspect ratio: `16:9`
   - filename pattern: `fantuan-illustration-01.png`, `fantuan-illustration-02.png`, incrementing from `01`
   - output directory: `images/`
5. Write `guide.md` after the images are ready.

## Image Prompt Requirements

Every image prompt must include:

- 16:9 article-illustration composition with the exact fixed background color `#F4F4F2`.
- Use `assets/fantuan-character-model-sheet.png` as the primary input image / visible reference for 小饭团's anatomy, view consistency, arm/foot limits, and IP model-sheet identity.
- Use `assets/fantuan-character-reference.png` as the front-view input image / visible reference for 小饭团's face, nori patch, line weight, fill colors, and flat 2D rendering.
- State that both reference images control identity/anatomy only and must not be copied as the final composition. The generated article illustration should show exactly one 小饭团, not the model sheet's multiple views.
- Describe scene composition in prompt text only: exact `#F4F4F2` canvas, small object nodes, optional thin hand-drawn black connector lines, tape/paper scraps, colored dots, red underlines, and sparse handwritten notes.
- A whiteboard annotated-node/storyboard scene with 1-5 small nodes based on the article moment. Each node should be a compact object cluster or tiny story moment, not a platform or island.
- One clear article idea, represented as either a single focal annotated node, a two-node contrast, or a short visual journey. Use soft-3D cutout objects, small props, paper cards, and physical note/card stacks rather than a central diorama or flat infographic.
- Low visual weight: at least 55% calm negative space, muted colors, low contrast, small subject scale, very soft shadows, no dramatic lighting, and no strong foreground object.
- 小饭团 as the fixed flat 2D illustrated character from the reference PNG and described in `references/fantuan-style.md`; do not render 小饭团 as a 3D object.
- 小饭团 must use the same locked mascot design across all images: same upright rounded triangular body, same dot eyes, same lower-front nori patch, same short rounded black line hands/arms, same two tiny black line feet, same simple detail level, and no anatomical redesign for different actions.
- A visible anatomy budget: exactly one 小饭团; exactly two total arms, one left and one right; exactly two total feet; no extra body-attached black strokes, copied limb fragments, hand shapes, fingers, or fused props.
- Arms must stay as two short rounded black side strokes, 20-30% of body width. Do not use gestures that require long reach, gripping, hand shapes, fingers, elbows, or a third limb.
- Feet must stay as two tiny dark curved line strokes tucked directly under the body. Never use filled oval blobs, shoes, toes, stick legs, long thin legs, crawling legs, kneeling legs, or a third foot.
- A clear style split: content nodes, paper scraps, tape, props, pins, colored dots, card stacks, lighting, and shadows must be cutout-like/soft 3D; 小饭团 must be flat 2D line-and-fill illustration with minimal or no 3D shading.
- Physical depth cues for content objects: visible paper thickness, layered card edges, slight perspective, gentle occlusion, soft contact shadows, and low-opacity cast shadows on the `#F4F4F2` surface.
- Flat 2D elements are limited to 小饭团, handwriting, arrows, connector lines, circles, red underlines, motion marks, and simple drawings inside paper cards.
- Hand-drawn black connector lines and arrows are optional. Use them only to express sequence, movement, comparison, causality, or a journey; otherwise use circles, colored dots, red underlines, tape tabs, and light annotation marks around a single node.
- Small plants, sprouts, leaves, and grass marks are allowed as article-relevant symbols inside paper cards, note scraps, or compact nodes. Do not turn them into a ground plane, grass island, natural base, scenic environment, or landscape background.
- Sparse handwritten note text only when useful; use short note-like labels, not paragraphs.
- A clear action for 小饭团 that changes pose/action only, not anatomy.
- The reason the visual supports its article placement.

Avoid prompt wording that asks for dense typography, long labels, UI screenshots, generic stock-photo scenes, busy full-frame landscapes, complex cities, crowded desks, many characters, fully flat 2D line-art scene, flat infographic, sketch-only object nodes, outline-only paper cards, floating islands, rocky islands, soil bases, cliffs, terrain chunks, grass islands, plant-covered scenic bases, natural landscape bases, matte-gray platforms, plinths, oversized object clusters, dramatic perspective, strong shadows, saturated color, poster-like contrast, a cover/hero image, a 3D 小饭团, side-profile 小饭团, redesigned 小饭团 body, long arms, extra arms, third arms, hidden/back arms, duplicated arm strokes, body-attached motion lines, props fused to the body, hand-held objects requiring fingers, human hands, fingers, circular hands, mittens, filled oval feet, shoes, toes, long legs, stick legs, extra feet, crawling pose, kneeling pose, clothing, accessories, or a plain mascot on an empty background.

## Output Contract

Create this structure in the user's requested output location:

```text
images/
  fantuan-illustration-01.png
  fantuan-illustration-02.png
guide.md
```

`guide.md` must include one section per image with:

- image file path
- suggested insertion location, preferably anchored by heading, paragraph summary, or quote
- image purpose
- scene/story description
- 小饭团 action
- 小饭团参考图使用说明
- 场景提示词说明
- optional handwritten short text, or `无`
- alt text
- generation prompt summary

## Guide Template

```markdown
# 小饭团配图放置说明

## fantuan-illustration-01.png

- 图片路径：images/fantuan-illustration-01.png
- 建议位置：放在「...」标题下，... 段之前
- 图片用途：...
- 场景/故事：...
- 小饭团动作：...
- 小饭团肢体生成约束：1 个小饭团、2 条短线手、2 条短线脚，无额外肢体或贴身道具
- 小饭团参考：使用 assets/fantuan-character-model-sheet.png 作为结构/IP 参考，使用 assets/fantuan-character-reference.png 作为正面身份参考；最终画面只出现 1 个小饭团，仅改变动作/姿态
- 场景提示：使用文字规则描述 #F4F4F2 白底注释式构图，内容节点/纸片/道具为轻 3D cutout，小饭团和注释线条为 2D，不加载额外场景图片
- 可选文字：...
- Alt text：...
- 提示词摘要：...
```

## Completion Requirements

Before final response, confirm:

- All planned images have matching files in `images/`.
- `guide.md` references the exact generated filenames.
- No image relies on large visible text to explain itself.
- Each image prompt uses the exact fixed background color `#F4F4F2`.
- Each image reads as a quiet inline article illustration, not a cover, poster, hero image, or attention-grabbing decorative image.
- Each image uses text-only whiteboard annotated-node/storyboard scene rules: exact `#F4F4F2` background, one or more small nodes, optional hand-drawn connector lines, sparse handwritten annotations, tape/paper details, colored dots, and red underlines.
- Each prompt avoids matte-gray platforms/plinths, rocky floating islands, grass islands, terrain chunks, or natural landscape bases while allowing article-relevant plant/sprout/grass symbols inside paper nodes.
- Each image leaves at least 55% calm negative space and avoids dense full-frame scenery.
- Each image uses muted colors, low contrast, and very soft shadows so the article remains the visual priority.
- Each image prompt keeps content nodes/props/paper/tape/pins/card stacks as cutout-like soft 3D with visible paper thickness, layering, occlusion, and soft shadows while keeping 小饭团 as a flat 2D illustrated character.
- Each image prompt limits flat 2D treatment to 小饭团 and annotation marks; it must not make the whole image a flat line-art infographic.
- Each image was generated with `assets/fantuan-character-model-sheet.png` and `assets/fantuan-character-reference.png` loaded, attached, or otherwise visible as the identity/anatomy references whenever the available image tool supports image references.
- No scene image reference was loaded or attached; scene style came from the prompt text.
- Each image prompt constrains 小饭团's mascot anatomy: exactly one mascot, same body shape, same simple face, same lower-front nori patch, exactly two short black line hands/arms, exactly two tiny black line feet, and same low detail level.
- Each image prompt prevents extra arms, third arms, hidden/back arms, extra black body-attached strokes, hand/finger shapes, extra feet, copied mascot bodies, fused body props, clothing/accessory drift, or 3D body drift.
- Each image has a specific placement reason.
- Each image states what 小饭团 is doing.
- 小饭团 keeps the fixed character design, especially the same short rounded line-arm style.
- The final answer lists the image files and the guide path.
