# Repository Instructions

## Image Generation Workflow

- Do not add any post-generation inspection, grading, acceptance gate, rejection gate, retry loop, or regenerate-on-defect workflow for the Fantuan illustration skill unless the user explicitly asks for image review or iteration in that turn.
- Treat visual quality, character anatomy, view logic, limb count, and style consistency as prompt-level constraints before calling image generation, not as a separate review phase after generation.
- Do not implement or document logic like "check the generated image, then regenerate if a hand is missing." This repo has intentionally removed that workflow.
- For 小饭团 anatomy, lock identity and total limb count rather than a neutral pose: use two short side-arm strokes and two tiny foot strokes in total, allowing far-side limbs to be naturally hidden by the body or foreground props. Let view, body angle, balance, contact, overlap, and occlusion follow the action.
- Do not solve interaction risk by making 小饭团 a passive spectator. Preserve the intended action with simple contact mechanics, and vary action families across a set instead of repeatedly using standing, observing, pointing, or a mild lean.
- Before generation, translate each cognitive anchor into one physical verb, one low-complexity prop, and one visible result. If removing 小饭团 from the written scene leaves the core action intact, transfer the decisive action to 小饭团 before writing the prompt.
- Keep final handoff concise: provide generated image paths and `guide.md`. Do not narrate image-by-image suitability unless the user explicitly requests critique.
