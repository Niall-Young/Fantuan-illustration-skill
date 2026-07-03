# Repository Instructions

## Image Generation Workflow

- Do not add any post-generation inspection, grading, acceptance gate, rejection gate, retry loop, or regenerate-on-defect workflow for the Fantuan illustration skill unless the user explicitly asks for image review or iteration in that turn.
- Treat visual quality, character anatomy, view logic, limb count, and style consistency as prompt-level constraints before calling image generation, not as a separate review phase after generation.
- Do not implement or document logic like "check the generated image, then regenerate if a hand is missing." This repo has intentionally removed that workflow.
- For 小饭团 anatomy, follow the model sheet's view logic in the prompt: front or slight 3/4 view can show two short side-arm strokes; pure side view can show only the near-side short arm, with the far-side arm naturally hidden by the body.
- Keep final handoff concise: provide generated image paths and `guide.md`. Do not narrate image-by-image suitability unless the user explicitly requests critique.
