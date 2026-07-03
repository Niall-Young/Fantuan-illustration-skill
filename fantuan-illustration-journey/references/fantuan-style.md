# 小饭团视觉风格参考

## Core Style

- 小饭团 is a flat 2D illustrated rice-ball character placed inside the image as an expressive story actor.
- The environment is a clean whiteboard annotated-node/storyboard: one or more small soft-3D cutout objects and story nodes on the exact fixed `#F4F4F2` canvas. Use thin hand-drawn black lines or arrows only when the article moment needs sequence, movement, comparison, causality, or a journey.
- The style split is intentional: content nodes, paper scraps, tape tabs, pins, dots, props, lighting, and shadows must be cutout-like or soft 3D; 小饭团 is a 2D line-and-fill illustration that sits inside the whiteboard scene like a sticker or drawn character.
- Do not let the whole image become pure 2D line art. The physical content layer must show depth through paper thickness, layered edges, slight perspective, gentle occlusion, and soft contact shadows.
- The canvas must use the fixed shallow light gray background `#F4F4F2`. Do not vary the background gray between images in the same package.
- Use the number of visual nodes the article moment actually needs. A single concept can be one focal node with no connector line; a contrast can use two separated nodes; a process, journey, timeline, or argument map can use 3-5 nodes with large whitespace between groups.
- Do not use floating islands, rocky islands, soil bases, cliffs, terrain chunks, stones, miniature landscapes, scenic bases, matte-gray platforms, or plinths.
- Small plants, sprouts, leaves, and grass marks are allowed when they are article-relevant symbols on paper cards, notes, or compact story nodes. They should read as drawings/props on the whiteboard, not as ground, a grass island, or a natural landscape base.
- Supporting marks use sparse hand-drawn connector lines when needed, arrows, circles, colored dots, red underlines, tiny tape tabs, paper scraps, motion strokes, and handwritten notes.
- The overall image should feel like a quiet inline visual essay or annotated whiteboard scene, not a poster, cover image, hero image, decorative spotlight, product render, or complex story spread.
- Default aspect ratio is 16:9.

## Locked Reference Assets

Use `../assets/fantuan-character-model-sheet.png` as the primary mascot anatomy/IP model sheet whenever generating images.
Use `../assets/fantuan-character-reference.png` as the front-view mascot identity reference for face, nori patch, line weight, color, and simple expression.
Do not use a scene image reference. Scene style must be expressed as prompt text.

- Treat the model sheet as an anatomy/IP lock for 小饭团's body, view consistency, 小黑线手, 小黑线脚, and "no extra limbs" rule.
- Treat the front-view PNG as an identity lock for 小饭团's face, nori patch, line weight, colors, and flat 2D rendering.
- Use the reference images to preserve the mascot, not to copy their square portrait or model-sheet compositions. Final images remain 16:9 article illustrations with exactly one 小饭团 unless the user explicitly asks for multiple mascots.
- Change only action and pose: small body tilt, short arm angle, nearby props, and sparse motion marks are allowed.
- Do not let the model invent new hands, fingers, extra arms, filled feet, extra feet, legs, clothing, accessories, or body shapes to express an action.
- Treat the references as prompt-level anatomy locks, not just style samples: every generation prompt must request exactly one mascot body, exactly two short side-arm strokes, and exactly two tiny foot strokes.
- If the model sheet is missing or visibly unsuitable, generate a new fixed mascot model sheet from the front-view reference first and save it back to `../assets/fantuan-character-model-sheet.png`.
- If the front-view PNG is missing or visibly unsuitable, generate a new fixed square mascot reference with Image Gen first and save it back to `../assets/fantuan-character-reference.png`.
- If a tool cannot accept local image references, first make both PNGs visible to the model if possible. If no image reference can be used, do not generate final images by default; disclose that stable mascot output requires the reference images and proceed with text-only fallback only if the user explicitly accepts drift risk.
- Keep scene style as text-only instructions: exact `#F4F4F2` background, small nodes, optional thin black journey lines, annotation scraps, colored dots, red underlines, and handwritten note rhythm.

## Composition and Density

- Choose the scene structure from the source:
  - `single-node focus`: one compact object cluster, paper card, small prop, or 小饭团 action with nearby annotations; no connector line needed.
  - `two-node contrast`: two separated nodes with optional arrow or connector if the relationship needs it.
  - `multi-node journey`: 3-5 nodes arranged left-to-right with a thin hand-drawn connector line only for process, timeline, causality, or step-by-step ideas.
- Keep nodes small and separated: one object cluster, paper card, small prop, or 小饭团 action per node.
- Keep the background clean and low contrast. Do not fill it with scenery, architecture, UI panels, labels, crowds, or decorative clutter.
- Use very soft, low-opacity shadows under cutout-like props so they feel placed on paper without becoming heavy product renders.
- Make main content nodes physically present: paper cards have visible thickness and layered edges; note stacks overlap with gentle occlusion; tape tabs and colored pins/dots cast tiny soft shadows.
- Keep color saturation gentle and contrast low. The illustration should support reading instead of becoming the page's visual center.
- Keep object scale modest: avoid oversized props, dramatic camera angles, strong foreground objects, scenic base details, and heavy 3D rendering.
- Prefer small, clear metaphors and annotated sequences over rich world-building.

## Character Direction

小饭团 should be cute, curious, and active, but the character design must stay locked across images. Treat `../assets/fantuan-character-model-sheet.png` as the fixed anatomy/IP sheet and `../assets/fantuan-character-reference.png` as the fixed front-view identity sheet: action can change, anatomy cannot.

Character lock:

- Rendering: flat 2D illustration only, with clean line art and simple color fills. Do not give 小饭团 3D volume, realistic material, sculpted rice grains, 3D lighting, or 3D cast shadows.
- Body: one fixed compact rounded triangular rice-ball body, soft white or warm off-white, width about 85-95% of height, upright front or slight 3/4 front view. Keep the same smooth silhouette across the image set; do not use side-profile, crawling, kneeling, stretched, squashed, or leaning-body redesigns.
- Detail level: at most 2-3 subtle flat rice-grain marks. Keep line weight and detail density consistent across images. Do not add realistic rice texture, extra contour lines, complex shading, or different surface detail from image to image.
- Face: two simple dark dot eyes in the same style and spacing, tiny blush marks if useful, and a very small mouth only when needed for expression. Do not add eyebrows, large mouths, detailed expressions, changed eye shapes, or extra facial features.
- Seaweed: one fixed dark green or charcoal nori patch on the lower front of the body, centered, rounded-rectangle-like, about one-third of body height. It is part of the mascot body, not clothing, a bag, a shadow, or a movable prop. Keep its position and scale consistent.
- Hands/arms: short rounded dark charcoal line strokes attached to the body sides, like 小黑线手. Use the model-sheet view logic: front or slight 3/4 view shows two simple side arms; pure side view shows one near-side arm, with the far-side arm naturally hidden by the body. Keep visible arms simple, noodle-like, fingerless, and short, about 20-30% of body width. Do not draw a structurally missing near-side arm, duplicated arm stroke, long reaching arms, elbows, sleeves, gloves, human hands, index fingers, separated fingers, circular hands, mittens, or detailed hand poses.
- Feet: exactly two total tiny dark charcoal curved line strokes tucked directly under the body, like 小黑线脚. Each foot is a short rounded-cap line only. Do not draw filled oval blobs, shoes, toes, stick legs, long thin legs, crawling legs, kneeling legs, separated line legs, a third foot, or feet extending far from the body.
- Do not add hair, hats, clothes, gloves, sleeves, realistic limbs, elbows, long arms, extra arms, human hands, body-attached props, 3D body shading, or changing body shapes.

Exact anatomy budget:

- Every prompt must state the budget in positive terms: `exactly one 小饭团; view = [front / slight 3/4 / pure side]; arms = [two short side strokes for front or slight 3/4 view / one near-side short side stroke for pure side view]; feet = exactly two tiny dark curved line strokes under the body`.
- Arms are counted by visible strokes and by selected view. A pure side-view one-arm silhouette is allowed when it matches the model sheet. Keep motion marks, connectors, underlines, strings, tool handles, and props detached from the body side so they do not read like extra arms.
- Keep black connector lines, arrows, red underlines, motion marks, tape edges, and prop outlines away from the body outline. They can be near the node, but they must not attach to 小饭团.
- Keep props next to 小饭团 or in nearby nodes. Do not put objects in the mascot's hand if that would require fingers, a grip, a palm, or extra line strokes.
- Keep these constraints prompt-level so the first generation call carries the view-aware anatomy budget.

Pose rules:

- Keep 小饭团 upright in a front or slight 3/4 front view by default.
- Express action through two short black line arms, two tiny black line feet, nearby props, a small body tilt, or detached motion marks.
- Do not change anatomy to fit an action. Avoid gripping, pointing with fingers, carrying large objects, crawling, kneeling, sitting with extended legs, running with long legs, side-profile posing, large gesture poses, or repeated action-frame copies of 小饭团.

Give the character a concrete action in every image, using the fixed arm style and keeping props separate from the body, such as:

- standing beside a single annotated node
- following a hand-drawn connector path with a tiny body tilt and two tiny line feet
- observing a tiny magnifying glass placed beside one key detail
- nudging a small object with one short side arm while the other short arm stays visible
- aiming one short black line arm toward a turning point without fingers
- leaning toward two or three already-separated objects as a story node
- standing beside a tape-marked note card, with the tape detached from the body
- standing near a red underline or colored dot that marks a node
- observing, comparing, or celebrating with detached small props and two short arms

Do not leave 小饭团 standing passively unless the scene itself is intentionally quiet.

## Text Rules

- Use little or no visible text by default.
- Prefer visual metaphor, objects, gesture, composition, colored dots, underline marks, and optional connector lines over labels.
- If text is useful, make it look handwritten: short note-like Chinese or English words, pencil/marker style, slightly imperfect, integrated as small annotations above or beside story nodes.
- Keep handwritten text short. A typical image can use 2-5 labels, each usually 2-8 Chinese characters or 1-4 English words.
- Avoid paragraphs, dense captions, long UI labels, printed typography, and text-heavy diagrams.

## Scene Planning Constraints

Plan each image with these constraints before calling image generation:

1. Anchor the image to one clear article moment.
2. Decide whether the image is a small story moment or a single explanatory image.
3. Give 小饭团 one concrete action.
4. Keep 小饭团's body, face, nori patch, view-appropriate short black line hands/arms, two tiny black line feet, and low detail level identical across images in the prompt.
5. Choose `single-node focus`, `two-node contrast`, or `multi-node journey` to match the article moment.
6. Use thin hand-drawn connector lines or arrows only for journey, contrast, sequence, movement, comparison, or causality. For a single node, use tape tabs, colored dots, red underlines, or note scraps instead.
7. Define which content nodes/props are soft-3D cutout paper objects and which annotations stay flat 2D; keep 小饭团 clearly 2D.
8. Keep at least 55% empty `#F4F4F2` background.
9. Remove visual elements that make the image too heavy for article reading.
10. Use only sparse handwritten short labels when they help comprehension without becoming dense text.

Use a multi-node story when the article has process, change, discovery, conflict, or emotion. Use a single-node explanatory image when the article needs one clear concept, object, quote, comparison anchor, or summary.

## Prompt Pattern

Use this structure when writing image prompts:

```text
Create a quiet, low-visual-weight 16:9 inline illustration for [article placement/purpose]. The article text must remain the visual priority.
Input image/reference: use assets/fantuan-character-model-sheet.png as the primary anatomy/IP model-sheet reference for 小饭团, and use assets/fantuan-character-reference.png as the front-view identity reference. Preserve the reference mascot's silhouette, face, nori patch, line weight, short rounded black line hands/arms, two tiny black curved line feet, colors, and flat 2D rendering. Use only the mascot identity/anatomy from the references; do not copy the square portrait composition or the model-sheet multi-view layout. The final image must contain exactly one 小饭团 unless explicitly requested otherwise. Change only 小饭团's action/pose for this scene.
Anatomy budget: exactly one 小饭团. View = [front / slight 3/4 / pure side]. Arms = [two short rounded black side strokes for front or slight 3/4 view / one near-side short rounded black side stroke for pure side view, with the far-side arm naturally hidden by the body]. Feet = exactly two tiny dark curved line strokes under the body. No other black strokes, connector lines, motion marks, strings, tools, or props may attach to the body outline or read as extra limbs.
Scene style: text-only whiteboard annotated-node style, with small separated soft-3D cutout object nodes, optional thin hand-drawn black connector line, tape scraps, colored dots, red underlines, and sparse handwritten annotations.
Background: exact fixed color #F4F4F2, clean and calm, with no full-frame scenery and no background variation between images.
Scene structure: [single-node focus / two-node contrast / multi-node journey], chosen to match the article moment.
Scene: [one specific focal node / two specific contrast nodes / 3-5 specific journey nodes]. Use connector lines only if the selected structure needs sequence, movement, comparison, causality, or a journey. Use small soft-3D cutout objects, paper cards, note stacks, tape tabs, colored pins/dots, and red underlines with very soft low-opacity shadows.
Style split: content nodes, paper scraps, note stacks, tape, pins, colored dots, props, lighting, and shadows are cutout-like or soft 3D with visible paper thickness, layered edges, slight perspective, gentle occlusion, soft contact shadows, and low-opacity cast shadows; 小饭团 is a flat 2D line-and-fill illustration, like a sticker character placed into the whiteboard scene.
Character: 小饭团 uses the loaded model sheet and front-view reference as the locked fixed 2D mascot design and must match across every image in the set: compact rounded triangular off-white rice-ball silhouette, upright front / slight 3/4 / pure side view chosen intentionally from the model sheet, width about 85-95% of height, simple flat fill, at most 2-3 subtle flat rice-grain marks, two small dark dot eyes when visible for the chosen view, optional tiny mouth only, one fixed dark green-charcoal rounded nori patch centered on the lower front about one-third of body height when visible for the chosen view, view-appropriate short rounded dark charcoal line hands/arms with no fingers and no elbows, and exactly two tiny dark charcoal curved line feet tucked directly under the body. 小饭团 is [specific action and emotion], expressed through the written view-aware arm budget, tiny black line feet, a tiny nearby prop, small body tilt, or detached motion marks without changing anatomy.
Doodles: sparse flat 2D hand-drawn connector lines only when needed, plus arrows, circles, motion marks, red underlines, handwritten notes, and article-relevant small plant/sprout/grass symbols inside paper nodes. Keep all doodles detached from 小饭团's body so they do not read as extra arms or legs. Colored dots/pins can be soft-3D physical dots unless they are explicitly drawn as annotation marks.
Text: [none / 2-5 very short handwritten note labels].
Mood: [specific tone matching the article].
Composition: at least 55% calm negative space, small separated node(s), low contrast and low saturation, very soft shadows, low visual weight suitable for an article body.
Avoid: dense text, printed typography, busy full-frame environment, complex city, crowded desk, many objects, many characters, fully flat 2D line-art scene, flat infographic, sketch-only object nodes, outline-only paper cards, floating island, rocky island, soil base, cliff, stones, terrain chunks, miniature landscape, grass island, plant-covered scenic base, matte-gray platform, plinth, oversized props, dramatic perspective, strong shadows, saturated colors, poster-like contrast, cover image, hero image, decorative spotlight, plain mascot portrait, generic stock image, 3D 小饭团, realistic rice sculpture, crawling pose, kneeling pose, sitting with extended legs, running with long legs, changing 小饭团 body shape, stretched body, squashed body, structurally missing near-side arm, long arms, extra arms, third arms, duplicated arm strokes, body-attached motion lines, connector lines touching the body, props fused to the body, hand-held objects requiring fingers, elbows, fingers, pointing hands, circular hands, mittens, gloves, sleeves, filled oval feet, shoes, toes, stick legs, long thin legs, separated line legs, extra feet, clothing, accessories, hair, hats, or realistic limbs.
```
