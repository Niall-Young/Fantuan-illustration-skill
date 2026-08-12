---
name: fantuan-illustration-journey
description: "Create article and material illustration packages in the 小饭团的奇妙之旅 style. Use when the user asks in Chinese or English to 给文章配图, 给这篇文章做插图/配图, 按文章结构生成一组图, 为正文插图, create article illustrations, make images for an article, or turn pasted text/Markdown/PRDs/campaign materials into inline illustrations. Trigger before generic imagegen: read the source, choose placement anchors, plan each brief, load assets/fantuan-character-model-sheet.png as the mascot anatomy/IP sheet plus assets/fantuan-character-reference.png as the front-view identity reference, keep one flat 2D mascot recognizable while giving it expressive whole-body interaction with the scene, require fresh pixel-only per-arm evidence before acceptance, repair then regenerate failed candidates within three attempts, and use soft-3D cutout paper/object nodes on exact #F4F4F2, then produce accepted images/ plus guide.md."
---

# 小饭团的奇妙之旅

## Overview

Use this skill to turn an article, document, PRD, content draft, campaign material, or pasted text into a complete illustration package: planned insertion points, generated images, and a Markdown guide explaining where to place each image.

Always read `references/fantuan-style.md` before writing image prompts or final placement guidance. Read `references/interaction-patterns.md` when planning what 小饭团 does and how it participates in the composition. Read `references/mascot-quality-gate.md` before generating; its isolated-review input boundary, mandatory per-arm evidence structure, default-fail rule, and three-attempt state machine are non-optional. Use `assets/fantuan-character-model-sheet.png` as the primary mascot anatomy/IP reference and `assets/fantuan-character-reference.png` as the front-view identity reference whenever the tool supports reference images. Scene style is prompt text only, not an image reference.

Use `image_gen` only as the downstream generation tool. Do not replace this skill's article reading, placement planning, prompt planning, file naming, or guide-writing workflow with a generic image generation flow.

Default visual direction: this skill creates quiet supporting illustrations for articles, not cover art, posters, decorative hero images, or full-scene key visuals. The article is the main content; illustrations must feel like small inline visual essays that support reading without competing for attention. Use the exact fixed background color `#F4F4F2`. The scene should follow a clean whiteboard annotated-node/storyboard language: one or more small visual nodes, tiny paper scraps or tape tabs, sparse colored dots, red underlines, and short handwritten annotations. Choose the structure from the article moment: a single concept can be one annotated node with no connector line; a contrast can use two separated nodes; a process, journey, or timeline can use 3-5 nodes arranged left-to-right with thin hand-drawn black connector lines or arrows. Content nodes and props must be light soft-3D/cutout objects with subtle paper thickness, layered edges, occlusion, and very soft shadows; only the mascot and annotation marks are flat 2D. Do not use matte-gray platforms, plinths, floating islands, rocky terrain chunks, soil bases, cliffs, or scenic bases. Small plants, sprouts, leaves, and grass marks are allowed when they are article-relevant symbols drawn on paper cards, notes, or small nodes; they must not become a landscape base. 小饭团 must stay as the same flat 2D mascot in every image, interacting with the relevant node or path.

小饭团 character consistency is mandatory. Treat `assets/fantuan-character-model-sheet.png` as the locked mascot model sheet and `assets/fantuan-character-reference.png` as the front-view identity lock, not loose inspiration images and not characters to redesign per scene.

Reference-image workflow:

- Before the first `image_gen` call, load, view, or attach both `assets/fantuan-character-model-sheet.png` and `assets/fantuan-character-reference.png` so the image generation step can see the mascot references. Use the model sheet as the primary anatomy/IP input and the front-view PNG as the face/nori/color identity input; the text rules below are secondary guardrails.
- In every image prompt, explicitly say the model sheet is for identity/anatomy only, not composition, and that the final article illustration should contain exactly one 小饭团 unless the user explicitly asks for multiple mascots.
- In every image prompt, explicitly separate the identity lock from choreography: silhouette language, face, nori patch, line style, and limb count stay recognizable; pose, facing direction, body angle, balance, depth placement, occlusion, and physical interaction may change freely to serve the story.
- In every image prompt, state the scene style as text: exact `#F4F4F2` background, whiteboard annotated-node composition, small object clusters, optional hand-drawn connector lines, paper/tape details, colored dots, red underlines, and sparse handwritten notes.
- Do not ask image generation to invent 小饭团 from text alone when the reference image can be supplied or made visible.
- Do not copy the square reference-canvas or model-sheet composition into the article illustration. Use only the mascot identity/anatomy from the references; the final illustration must still be a 16:9 article scene.
- Keep 小饭团 as one character. Do not reproduce the model-sheet's multiple views or multiple reference copies unless the user explicitly asks for multiple mascots.
- Do not make 小饭团 match the scene style by turning it into a 3D cutout, realistic object, new sticker style, or new body design. The scene can change; the mascot identity cannot.
- If `assets/fantuan-character-model-sheet.png` is missing or visibly unsuitable, create a new model sheet from the front-view reference first and save it as `assets/fantuan-character-model-sheet.png` before generating article illustrations.
- If `assets/fantuan-character-reference.png` is missing or visibly unsuitable, use Image Gen to create a new fixed square front-view mascot reference first and save it as `assets/fantuan-character-reference.png` before generating article illustrations.
- If image generation cannot use or see the 小饭团 reference images, do not generate final images by default. Produce the illustration plan and explain that stable mascot output requires the reference images; proceed with text-only fallback only if the user explicitly accepts the drift risk.

Generation-prompt identity and action constraints:

- Before every `image_gen` call, include an explicit mascot view and anatomy budget in the prompt: exactly one 小饭团; view = front / 3/4 / side / back 3/4 as the action requires; two short line arms and two tiny curved line feet, allowing the far-side limb to be naturally hidden by the body or a foreground prop.
- For each planned image, write a small action map before generating: `action verb = ...`, `body relationship = beside / behind / in front of / between / on top of / partly inside the node`, `view = ...`, `left arm = ...`, `right arm = ...`, `feet = ...`, `contact/occlusion = ...`. Keep visible arms as simple rounded black strokes without detailed hands.
- Prefer actions with a clear verb and a visible consequence in the scene. Allow reaching, pushing, pulling, bracing, holding a light paper prop, peeking, stepping over, climbing a low card stack, balancing, hopping, sliding, sitting on a paper edge, hugging a node, unrolling tape, threading through a path, and being partly occluded by a foreground object. Imply grip through contact and overlap; never add fingers or human hands.
- Vary the action family across an image set. Do not solve most scenes with `standing beside`, `observing`, `pointing`, or the same mild lean.
- Keep connector lines, motion marks, arrows, red underlines, and black doodles visibly detached from 小饭团's body sides and feet so they cannot read as extra arms or legs.
- Props may overlap the body or meet an arm at a clear contact point when the action needs it. Keep the prop silhouette legible and do not fuse it into the body or turn it into an extra limb.
- For a complex action, simplify the contact mechanics while preserving the action itself. Do not transfer all movement to nearby props and leave 小饭团 as a spectator.

Locked mascot rules:

- Keep the same compact rounded triangular body language in every image: soft off-white fill, smooth black outline, flat sticker-like rendering, and recognizable proportions. Front, 3/4, side, back 3/4, tilted, airborne, seated-on-an-edge, and partly occluded poses are allowed. Do not redesign the silhouette into a humanoid torso or permanently stretch/squash it.
- Keep the same simple face: two small dark dot eyes, optional tiny mouth only, tiny blush optional, no eyebrows, no expressive detailed face, no changed eye style.
- Keep the same lower-front nori patch: dark green/charcoal rounded rectangle centered on the lower third of the body, about one-third of body height, not a bag, clothing, shadow, or movable prop.
- Keep hands/arms as short rounded dark charcoal line strokes attached to the body sides, like 小黑线手: two total arms, with a far-side arm allowed to be hidden by the body or a foreground prop. The two-arm anatomy budget does not require both arms to be visible. Arms may rotate, lift, reach, wrap partway around a small prop, or extend modestly for a readable action, but remain fingerless single strokes. No third arm, duplicated arm, elbows, human hands, fingers, gloves, sleeves, mittens, circles, or detailed hands.
- Keep feet as exactly two total tiny dark charcoal curved line strokes, like 小黑线脚. Their angle and spacing may change for stepping, hopping, balancing, climbing, sliding, or sitting-on-an-edge poses; one foot may be hidden by perspective or occlusion. Do not turn them into filled blobs, shoes, toes, stick legs, long human-like legs, or extra feet.
- Keep detail level consistent across the image set: at most 2-3 subtle flat rice-grain marks, no realistic rice texture, no uneven sketch complexity, no extra accessories, clothes, hair, hats, or props attached to the body.
- Express action through the mascot's whole relationship with the scene: body angle, facing, balance, contact, overlap, occlusion, arm direction, foot placement, and nearby consequences. Protect the identity; do not neutralize the choreography.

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
   - 小饭团 action: one strong action verb and the visible effect it has on the scene
   - 小饭团 interaction map: body relationship, view, arm/foot use, contact point, foreground/background overlap, and any natural limb occlusion
   - 小饭团 anatomy budget: exactly one mascot; two short line arms and two tiny line feet in total, allowing natural view/prop occlusion; no invented human anatomy
   - 小饭团 reference use: state in the prompt that `assets/fantuan-character-model-sheet.png` is the anatomy/IP reference and `assets/fantuan-character-reference.png` is the front-view identity reference; explain how only the action/pose changes
   - scene prompt use: encode the whiteboard annotated-node/storyboard rules as generation constraints in text; do not use any scene image as a generation reference
   - scene structure: choose `single-node focus`, `two-node contrast`, or `multi-node journey` based on the article moment
   - style split: what content nodes/props are soft-3D cutout paper objects, what annotation marks stay flat 2D, and how 小饭团 remains flat 2D
   - visual weight: the one main idea, 1-5 small nodes as needed, at least 55% calm negative space, muted color, and soft shadow level
   - key visual elements: object node(s), optional left-to-right story path, optional connector line, paper scraps/tape tabs, colored dots, red underlines, sparse doodle accents
   - optional handwritten text: short, sparse note-like text only when it improves comprehension
   - alt text
   - pre-generation responsibility test: confirm that removing 小饭团 from the written scene would break the core action or metaphor; if the scene still works, transfer the decisive action from arrows/props to 小饭团 before generating
4. Generate each image with `image_gen`:
   - load or attach `assets/fantuan-character-model-sheet.png` and `assets/fantuan-character-reference.png` as the identity/anatomy references for 小饭团
   - preserve the mascot's silhouette, face, nori patch, short black line hands/arms, two tiny black line feet, and flat 2D line-and-fill rendering from the reference
   - change the scene-specific choreography through body angle, facing direction, balance, depth placement, contact, overlap/occlusion, arm direction, foot placement, nearby props, and sparse detached motion marks
   - build the scene as a whiteboard annotated-node/storyboard composition, not a platform, diorama, or floating island; content cards, stacks, notes, tape, pins, dots, and props must have light cutout/soft-3D depth cues; use flat 2D connector lines only when the idea needs sequence, movement, comparison, or causality
   - default aspect ratio: `16:9`
   - candidate location: a temporary file outside the formal `images/` path
   - accepted filename pattern: `fantuan-illustration-01.png`, `fantuan-illustration-02.png`, incrementing from `01`
   - accepted output directory: `images/`
5. After every candidate, execute `references/mascot-quality-gate.md` exactly:
   - open the final image at original pixels and use a local enlargement when either arm is too small or unclear
   - prefer a fresh independent reviewer that receives only the candidate, both mascot references, and the quality gate; otherwise use the evidence-complete `self_fallback`
   - require the full internal YAML evidence structure with separate screen-left and screen-right arm findings; free-text `PASS/FAIL` is invalid
   - start from `FAIL`; accept only when every required field is determinate, all local verdicts pass, and `failure_codes` is empty
   - accept three pixel-grounded occlusion modes: a visible line entering an occluder; a foreground prop fully covering the projected far-side attachment and short-arm travel region; or a clear side view placing that region behind the body
   - for full prop cover, require the visible foreground overlap boundary, covered region, and coherent view/contact geometry, but do not require a visible arm line to enter the prop
6. Follow the fixed retry state machine for each image slot:
   - Attempt 1: original generation to a temporary path
   - stop immediately on `PASS`, including a pass based on proven full prop cover; never enter Attempt 2 merely to reveal both arms, and discard any later candidate as `ATTEMPT_AFTER_PASS_INVALID`
   - Attempt 2 after a real failure: edit only mascot limbs in the rejected image while preserving composition, action, text, props, and other pixels; if image editing is unavailable, regenerate from the original prompt with code-specific corrections
   - Attempt 3 after another failure: regenerate the whole image from the original prompt plus the current failure-code corrections
   - use a new reviewer for every attempt; never exceed 3 total attempts
7. Move or copy only a passed candidate into `images/`. After a third failure, leave the slot unresolved, omit it from `guide.md`, and do not deliver any rejected attempt as successful.
8. Write `guide.md` only after the accepted images are in their formal paths.

## Generation Constraints

Treat visual quality requirements as prompt constraints before calling `image_gen`, not as work after generation. Every image prompt must include:

- 16:9 article-illustration composition with the exact fixed background color `#F4F4F2`.
- Use `assets/fantuan-character-model-sheet.png` as the primary input image / visible reference for 小饭团's anatomy, view consistency, arm/foot limits, and IP model-sheet identity.
- Use `assets/fantuan-character-reference.png` as the front-view input image / visible reference for 小饭团's face, nori patch, line weight, fill colors, and flat 2D rendering.
- State that both reference images control identity/anatomy only and must not be copied as the final composition. The generated article illustration should show exactly one 小饭团, not the model sheet's multiple views.
- Describe scene composition in prompt text only: exact `#F4F4F2` canvas, small object nodes, optional thin hand-drawn black connector lines, tape/paper scraps, colored dots, red underlines, and sparse handwritten notes.
- A whiteboard annotated-node/storyboard scene with 1-5 small nodes based on the article moment. Each node should be a compact object cluster or tiny story moment, not a platform or island.
- One clear article idea, represented as either a single focal annotated node, a two-node contrast, or a short visual journey. Use soft-3D cutout objects, small props, paper cards, and physical note/card stacks rather than a central diorama or flat infographic.
- Low visual weight: at least 55% calm negative space, muted colors, low contrast, small subject scale, very soft shadows, no dramatic lighting, and no strong foreground object.
- 小饭团 as the fixed flat 2D illustrated character from the reference PNG and described in `references/fantuan-style.md`; do not render 小饭团 as a 3D object.
- 小饭团 must use the same locked mascot identity across all images: same rounded triangular body language, dot-eye face, lower-front nori patch, short rounded black line arms, tiny black line feet, and simple detail level. Let view, pose, balance, contact, and occlusion change for different actions without anatomical redesign.
- A view-aware anatomy budget: exactly one 小饭团; two short side-arm strokes and two tiny foot strokes in total, with far-side limbs allowed to be hidden by perspective or a foreground prop. This is a structural budget, not a visibility quota: do not expose or add an arm solely to show two visible arms. No extra body-attached black strokes, copied limb fragments, human hand shapes, fingers, or fused props.
- Arms must remain simple rounded black single strokes. They may lift, reach modestly, brace, pull, push, or wrap partway around a light prop; imply contact through overlap instead of drawing hands or fingers.
- Feet must remain two tiny dark curved line strokes. Their placement may change to support stepping, hopping, balancing, climbing a low node, sliding, or sitting on an edge; never turn them into filled oval blobs, shoes, toes, stick legs, long thin legs, or a third foot.
- A clear style split: content nodes, paper scraps, tape, props, pins, colored dots, card stacks, lighting, and shadows must be cutout-like/soft 3D; 小饭团 must be flat 2D line-and-fill illustration with minimal or no 3D shading.
- Physical depth cues for content objects: visible paper thickness, layered card edges, slight perspective, gentle occlusion, soft contact shadows, and low-opacity cast shadows on the `#F4F4F2` surface.
- Flat 2D elements are limited to 小饭团, handwriting, arrows, connector lines, circles, red underlines, motion marks, and simple drawings inside paper cards.
- Hand-drawn black connector lines and arrows are optional. Use them only to express sequence, movement, comparison, causality, or a journey; otherwise use circles, colored dots, red underlines, tape tabs, and light annotation marks around a single node.
- Small plants, sprouts, leaves, and grass marks are allowed as article-relevant symbols inside paper cards, note scraps, or compact nodes. Do not turn them into a ground plane, grass island, natural base, scenic environment, or landscape background.
- Sparse handwritten note text only when useful; use short note-like labels, not paragraphs.
- A clear action for 小饭团 with visible contact, spatial relationship, or consequence in the scene; preserve identity and limb language, not a fixed neutral stance.
- The reason the visual supports its article placement.

Keep the negative block compact so it does not overpower the action. Avoid four categories: identity drift (3D/humanoid/redesigned 小饭团, extra limbs, human hands/fingers, clothing), ambiguous anatomy (stray body-attached marks or unclear prop fusion), heavy editorial composition (dense text, busy scenery, platforms/islands, dramatic poster lighting), and passive staging (小饭团 repeatedly standing beside content while arrows or props perform the decisive action).

## Output Contract

Create this structure in the user's requested output location using accepted images only:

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
- 小饭团动作设计：动作动词、身体与节点的空间关系、接触点、遮挡关系及画面中的动作结果
- 小饭团肢体生成约束：1 个小饭团、2 条短线手和 2 条短线脚，允许因视角/道具产生自然遮挡，无额外或人形肢体
- 小饭团参考：使用 assets/fantuan-character-model-sheet.png 作为结构/IP 参考，使用 assets/fantuan-character-reference.png 作为正面身份参考；最终画面只出现 1 个小饭团，仅改变动作/姿态
- 场景提示：使用文字规则描述 #F4F4F2 白底注释式构图，内容节点/纸片/道具为轻 3D cutout，小饭团和注释线条为 2D，不加载额外场景图片
- 可选文字：...
- Alt text：...
- 提示词摘要：...
```

## Handoff Rules

After generation and evidence-based mascot acceptance, write `guide.md` and keep the final answer brief: list accepted image files and the guide path. Do not expose the internal evidence table or narrate routine pass results. If an image remains unresolved after the retry limit, identify that slot and its final objective failure codes instead of presenting it as completed.
