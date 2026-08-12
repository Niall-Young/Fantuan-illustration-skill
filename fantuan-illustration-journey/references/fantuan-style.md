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
- Lock identity, not choreography: preserve the mascot's body language, face, nori patch, flat line style, and limb count while allowing strong changes in pose, facing, body angle, balance, depth placement, contact, overlap, and occlusion.
- Do not let the model invent new hands, fingers, extra arms, filled feet, extra feet, legs, clothing, accessories, or body shapes to express an action.
- Treat the references as prompt-level identity/anatomy locks, not pose templates: every generation prompt must request exactly one mascot body, exactly two short side-arm strokes, and exactly two tiny foot strokes in total, while allowing far-side limbs to be naturally hidden by perspective or foreground props.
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
- Body: one recognizable compact rounded triangular rice-ball body, soft white or warm off-white, width about 85-95% of height in a neutral pose. Allow front, 3/4, side, back 3/4, tilted, airborne, seated-on-an-edge, and partly occluded poses when the story needs them. Preserve the mascot's silhouette language; do not redesign it into a humanoid torso or permanently stretch/squash it.
- Detail level: at most 2-3 subtle flat rice-grain marks. Keep line weight and detail density consistent across images. Do not add realistic rice texture, extra contour lines, complex shading, or different surface detail from image to image.
- Face: two simple dark dot eyes in the same style and spacing, tiny blush marks if useful, and a very small mouth only when needed for expression. Do not add eyebrows, large mouths, detailed expressions, changed eye shapes, or extra facial features.
- Seaweed: one fixed dark green or charcoal nori patch on the lower front of the body, centered, rounded-rectangle-like, about one-third of body height. It is part of the mascot body, not clothing, a bag, a shadow, or a movable prop. Keep its position and scale consistent.
- Hands/arms: two total short rounded dark charcoal line strokes attached to the body sides, like 小黑线手. A far-side arm may be hidden by the body or a foreground prop. Keep visible arms simple, noodle-like, and fingerless; allow them to rotate, lift, reach modestly, brace, pull, push, or wrap partway around a small prop. Imply grip with overlap/contact. Do not draw duplicated arms, extra arms, elbows, sleeves, gloves, human hands, fingers, circular hands, mittens, or detailed hand poses.
- Feet: exactly two total tiny dark charcoal curved line strokes, like 小黑线脚. Let their angle and spacing respond to stepping, hopping, balancing, climbing a low node, sliding, or sitting-on-an-edge poses; one may be hidden by perspective or occlusion. Do not draw filled oval blobs, shoes, toes, stick legs, long thin human-like legs, a third foot, or extra feet.
- Do not add hair, hats, clothes, gloves, sleeves, realistic limbs, elbows, long arms, extra arms, human hands, body-attached props, 3D body shading, or changing body shapes.

Exact anatomy budget:

- Every prompt must state the budget in positive terms: `exactly one 小饭团; view = [front / 3/4 / side / back 3/4]; arms = two short side strokes in total, with far-side occlusion allowed; feet = exactly two tiny dark curved line strokes in total, with perspective/prop occlusion allowed`.
- Count the limbs conceptually, not by forcing every limb to be visible. Keep motion marks, connectors, underlines, and stray black lines detached from the body; allow a deliberate prop contact point when it clearly reads as interaction rather than an extra limb.
- Keep black connector lines, arrows, red underlines, motion marks, tape edges, and prop outlines away from the body outline. They can be near the node, but they must not attach to 小饭团.
- Let props be beside, behind, in front of, above, below, partly around, or in contact with 小饭团. A light object may be held, pulled, pushed, hugged, or carried when contact can be shown through simple overlap without fingers, palms, or extra line strokes.
- Keep these constraints prompt-level so the first generation call carries the view-aware anatomy budget.

Choreography rules:

- Choose the view, body angle, balance, depth layer, contact, and occlusion from the action instead of defaulting to an upright front pose.
- Express action through the whole composition: where 小饭团 is relative to the node, what it touches, what overlaps it, how its weight shifts, where its arms and feet point, and what visibly changes because of the action.
- Preserve the simple anatomy while allowing reaching, pushing, pulling, bracing, holding a light paper prop, peeking, stepping over, climbing a low card stack, balancing, hopping, sliding, sitting on a paper edge, hugging a node, unrolling tape, threading through a path, and partial foreground occlusion.
- Across a set, rotate through different action families. Do not repeatedly use standing, observing, pointing, or the same mild lean.

Give the character a concrete action in every image. Favor visible contact and spatial entanglement with the scene, such as:

- peeking from behind a tall note card so the card partly occludes the body
- pushing a paper node so nearby dots or scraps visibly scatter
- pulling a loose strip of tape with two simple arm-to-tape contact points
- climbing over a low stack of cards with shifted weight and staggered tiny feet
- balancing on a connector path as if it were a line in space
- sitting on the edge of a paper card while unrolling a small note below
- hugging or bracing a rounded node that is about to tip
- threading between two contrast nodes, partly in front of one and behind the other
- holding a light label or magnifier through simple overlap, with no drawn fingers
- hopping onto a marked turning point with detached motion marks and a clear landing target

Do not move all narrative action into props while leaving 小饭团 as a spectator. Passive standing is reserved for intentionally quiet emotional beats.

## Text Rules

- Use little or no visible text by default.
- Prefer visual metaphor, objects, gesture, composition, colored dots, underline marks, and optional connector lines over labels.
- If text is useful, make it look handwritten: short note-like Chinese or English words, pencil/marker style, slightly imperfect, integrated as small annotations above or beside story nodes.
- Keep handwritten text short. A typical image can use 2-5 labels, each usually 2-8 Chinese characters or 1-4 English words.
- Avoid paragraphs, dense captions, long UI labels, printed typography, and text-heavy diagrams.

## Scene Planning Constraints

Plan each image with these constraints before calling image generation:

Use `interaction-patterns.md` to turn the article's cognitive anchor into a physical verb, one low-complexity prop, and a visible result before choosing the final composition.

1. Anchor the image to one clear article moment.
2. Decide whether the image is a small story moment or a single explanatory image.
3. Give 小饭团 one strong action verb, one spatial relationship, one contact/occlusion decision, and one visible consequence.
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
Anatomy budget: exactly one 小饭团. View = [front / 3/4 / side / back 3/4, chosen from the action]. Arms = two short rounded black side strokes in total, with the far-side arm allowed to be naturally hidden by the body or a foreground prop. Feet = exactly two tiny dark curved line strokes in total, with perspective/prop occlusion allowed. No stray black strokes, connector lines, or motion marks may attach to the body outline or read as extra limbs. Deliberate contact with one named prop is allowed when the overlap clearly reads as interaction.
Scene style: text-only whiteboard annotated-node style, with small separated soft-3D cutout object nodes, optional thin hand-drawn black connector line, tape scraps, colored dots, red underlines, and sparse handwritten annotations.
Background: exact fixed color #F4F4F2, clean and calm, with no full-frame scenery and no background variation between images.
Scene structure: [single-node focus / two-node contrast / multi-node journey], chosen to match the article moment.
Scene: [one specific focal node / two specific contrast nodes / 3-5 specific journey nodes]. Use connector lines only if the selected structure needs sequence, movement, comparison, causality, or a journey. Use small soft-3D cutout objects, paper cards, note stacks, tape tabs, colored pins/dots, and red underlines with very soft low-opacity shadows.
Style split: content nodes, paper scraps, note stacks, tape, pins, colored dots, props, lighting, and shadows are cutout-like or soft 3D with visible paper thickness, layered edges, slight perspective, gentle occlusion, soft contact shadows, and low-opacity cast shadows; 小饭团 is a flat 2D line-and-fill illustration, like a sticker character placed into the whiteboard scene.
Character: 小饭团 uses the loaded model sheet and front-view reference as the locked 2D mascot identity and must remain recognizable across every image in the set: compact rounded triangular off-white rice-ball silhouette language, front / 3/4 / side / back 3/4 view chosen from the action, simple flat fill, at most 2-3 subtle flat rice-grain marks, two small dark dot eyes when visible, optional tiny mouth, one fixed dark green-charcoal rounded nori patch centered on the lower front when visible, two short rounded dark charcoal line arms in total, and two tiny dark charcoal curved line feet in total. Far-side limbs may be naturally hidden. 小饭团 is [strong action verb + emotion]; body relationship = [beside / behind / in front of / between / on top of / partly inside]; contact/occlusion = [specific]; visible consequence = [specific]. Preserve identity and limb language while changing body angle, balance, arm direction, foot placement, depth, overlap, and pose to make the action readable.
Doodles: sparse flat 2D hand-drawn connector lines only when needed, plus arrows, circles, motion marks, red underlines, handwritten notes, and article-relevant small plant/sprout/grass symbols inside paper nodes. Keep all doodles detached from 小饭团's body so they do not read as extra arms or legs. Colored dots/pins can be soft-3D physical dots unless they are explicitly drawn as annotation marks.
Text: [none / 2-5 very short handwritten note labels].
Mood: [specific tone matching the article].
Composition: at least 55% calm negative space, small separated node(s), low contrast and low saturation, very soft shadows, low visual weight suitable for an article body.
Avoid: identity drift (3D or humanoid 小饭团, redesigned silhouette, extra limbs, human hands/fingers, clothing or accessories); ambiguous anatomy (stray body-attached marks or unclear prop fusion); heavy editorial composition (dense text, busy scenery, flat infographic, platforms/islands, oversized props, dramatic poster lighting); passive staging (小饭团 repeatedly standing beside the content while arrows, machines, or props perform the decisive action).
```
