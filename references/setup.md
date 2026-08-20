# Local setup and path resolution

Read this reference only when installing the workflow or diagnosing a missing dependency.

## Required environment

The skill resolves local paths from these environment variables:

- `COMFYUI_ROOT`: directory containing ComfyUI's `main.py`, `models/`, `custom_nodes/`, `input/`, and `output/` directories.
- `COMFYUI_LAUNCHER`: optional command or script used to start the local server.
- `MINIMAX_H3_OUTPUT_ROOT`: optional run-artifact directory; defaults to `./outputs` relative to the current project.

Do not store tokens, private media paths, usernames, or machine-specific absolute paths in tracked files.

## Expected model files

The default configuration expects these filenames to be discoverable by ComfyUI:

- `models/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors`
- `models/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`
- `models/vae/minimax_h3_video_vae_fp16.safetensors`
- `models/vae/minimax_h3_audio_vae_fp32.safetensors`
- `models/loras/minimax_h3_turbo_v4_step600_ema.safetensors`

ComfyUI `extra_model_paths.yaml` is also supported. Verify the resolved files without copying or moving them unless the user asks for migration.

## Required custom node

Install `ComfyUI-MiniMax-H3-Turbo` under `custom_nodes/`, install its declared dependencies, and restart ComfyUI. The workflow requires:

- `MiniMaxH3TurboLoRA`
- `MiniMaxH3TurboSampler`

## Safe startup

Use the user's existing launcher when available. Do not replace GPU flags or install packages unless the current task authorizes configuration changes. Wait for the local server health endpoint before submitting a workflow.

## Workflow import

Import the JSON from `assets/workflows/` into ComfyUI. For image-to-video, choose the real source image in the `LoadImage` node before queueing. The tracked filename is intentionally a non-existent privacy-safe placeholder.
