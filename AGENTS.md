# Repository Instructions

## Image Generation Workflow

- After each generated image, run the narrow mascot-identity inspection defined in `references/mascot-quality-gate.md`. This gate checks objective IP structure only; do not expand it into general aesthetic grading.
- Reject and regenerate only the failed image when a visible arm becomes a white/body-colored protrusion, pointed hand, filled limb, human hand, or other non-line anatomy; or when another mandatory mascot identity check fails.
- Allow at most two additional generation attempts for one failed image. If it still fails, report the unresolved image instead of delivering it as successful or retrying indefinitely.
- Keep visual quality, character anatomy, view logic, limb count, and style consistency as prompt-level constraints before generation as well as this bounded post-generation identity gate.
- For 小饭团 anatomy, lock identity and total limb count rather than a neutral pose: use two short side-arm strokes and two tiny foot strokes in total, allowing far-side limbs to be naturally hidden by the body or foreground props. Let view, body angle, balance, contact, overlap, and occlusion follow the action.
- Do not solve interaction risk by making 小饭团 a passive spectator. Preserve the intended action with simple contact mechanics, and vary action families across a set instead of repeatedly using standing, observing, pointing, or a mild lean.
- Before generation, translate each cognitive anchor into one physical verb, one low-complexity prop, and one visible result. If removing 小饭团 from the written scene leaves the core action intact, transfer the decisive action to 小饭团 before writing the prompt.
- Keep final handoff concise: provide accepted image paths and `guide.md`. Mention an image only when it remains unresolved after the retry limit; do not narrate routine pass results image by image.
