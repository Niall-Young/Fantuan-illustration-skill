# Repository Instructions

## Image Generation Workflow

- After every candidate image, run the objective mascot-identity protocol in `fantuan-illustration-journey/references/mascot-quality-gate.md`. This gate does not score general aesthetics.
- Inspect the final image at original pixels and open a local enlargement when the mascot or either arm is too small to resolve. Never infer anatomy from the generation prompt, action plan, generator claim, or an earlier `PASS` statement.
- Prefer a fresh independent reviewer for every attempt. Give it only the current image, both mascot references, and the quality-gate protocol. If no independent reviewer is available, use `reviewer_mode: self_fallback` and complete the same mandatory evidence structure.
- Default to `FAIL`. A candidate passes only when the evidence table has determinate per-screen-side arm attachment, endpoint, geometry, color, occlusion evidence, local verdicts, feet and identity evidence, no failure codes, and `final_verdict: PASS`.
- Natural far-side occlusion may be proven by a visible line entering an occluder, a foreground prop fully covering the projected far-side attachment and short-arm travel region, or a clear side view placing that region behind the body. Full prop cover does not require a visible line entry, but the pixels must identify the foreground overlap boundary, covered region, and coherent view/contact geometry. Mere absence, adjacency, or uncertainty is not occlusion evidence.
- Reject every visible white/body-colored closed protrusion, filled palm, pointed hand, extra limb, prop-body fusion, invalid foot, or mascot identity drift. A nearby correct black stroke does not cancel a visible malformed arm.
- Preserve choreography freedom: lock identity and total limb count, not a neutral pose. Keep 小饭团 responsible for the physical verb and visible result instead of making it a passive spectator.
- Use temporary files for attempts. A candidate with proven natural occlusion passes immediately; never reveal or add a hidden arm merely to make both arms visible. Only after a real failure does Attempt 2 edit mascot limbs while preserving composition, action, text, and props; after another failure, Attempt 3 regenerates from the original prompt with code-specific corrections. If editing is unavailable, Attempt 2 may be a full regeneration. Never exceed three total attempts.
- Move or copy only a passed candidate into the formal `images/` path. A third failed attempt stays unresolved, is omitted from `guide.md`, and must not be delivered as a successful image.
- Keep final handoff concise: provide accepted image paths and `guide.md`; mention only unresolved slots and their final objective failure codes.
