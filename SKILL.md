---
name: minimax-h3-larry6
description: Run a local MiniMax-H3 Larry 6-step ComfyUI workflow for text-to-video or image-to-video, including animated comics, live-action AI drama, Vlogs, ads, short films, transitions, and supplemental shots.
---

# MiniMax-H3 Larry 6-Step Video

Use this skill for local MiniMax-H3 generation with the Larry Turbo LoRA. Read `references/workflow-config.local.json` when it exists; otherwise read `references/workflow-config.example.json`. Resolve environment-backed paths at run time and never write private paths into the tracked example.

Read `references/setup.md` only when installing dependencies, locating models, or diagnosing a missing path or node.

## Invocation

- `H3-Larry6step text-to-video: <prompt>` selects text-to-video.
- `H3-Larry6step image-to-video: <image>; <prompt>` selects image-to-video.
- `$minimax-h3-larry6 <task>` explicitly invokes this skill.
- Additional instructions override only the corresponding defaults for that run.
- If neither a usable prompt/input nor a current-session task exists, ask only for the missing prompt or source image. Do not launch a demo automatically.

## Run the workflow

1. Load the local configuration if present, falling back to the example defaults. Verify ComfyUI, the custom node, required model filenames, selected workflow template, and output directory.
2. Select `assets/workflows/MiniMax-H3_I2V_Larry6step.json` for a supplied source image; otherwise select `assets/workflows/MiniMax-H3_T2V_Larry6step.json` for a complete visual prompt.
3. Copy the canonical workflow into a timestamped run directory before applying prompt, source, resolution, duration, seed, or output-name changes.
4. Use Larry `minimax_h3_turbo_v4_step600_ema.safetensors`, strength `1.0`, `MiniMaxH3TurboSampler`, and the `simple` scheduler.
5. Generate previews at 4 steps and final candidates at 6 steps. Use the configured preview resolution first for a new environment.
6. Reuse the same seed when comparing settings. Record the prompt, seed, resolved parameters, generation time, and output path.
7. Use the original 20-step MiniMax-H3 workflow only for an important shot that visibly fails at 6 steps. Record the fallback and reason.
8. Verify that each output decodes, has the intended streams, duration, and frame count, and contains no long unintended black or frozen section.

## Quality checks

- Image-to-video: preserve identity, age, clothing, composition, and key object geometry unless transformation is requested.
- Animated comic: preserve character design, costume, palette, line quality, and scene continuity; reject line shimmer and corrupted text.
- Live-action drama: preserve actor identity, eyelines, wardrobe, lighting direction, and spatial continuity; reject face drift, extra limbs, temporal flicker, and rubbery motion.
- General text-to-video: reject severe object morphing, broken continuity, unintended text, logos, and watermarks.

## Boundaries

- Keep all generation local by default. Do not upload source media or use paid/cloud generation services without explicit authorization for the current task.
- Preserve source media, canonical templates, downloaded models, and earlier outputs.
- Never commit local configuration, model weights, input media, outputs, credentials, tokens, or absolute personal paths.
- Report the actual artifact type and path; do not call a workflow file or preview a completed final video.
