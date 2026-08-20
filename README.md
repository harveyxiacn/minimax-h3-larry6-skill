# MiniMax-H3 Larry 6-Step Skill

A portable Codex skill plus ComfyUI templates for running MiniMax-H3 with Larry's Turbo LoRA at a practical 6-step quality preset.

The repository contains no model weights, personal media, machine-specific paths, credentials, or generated videos.

## What it provides

- Text-to-video and image-to-video ComfyUI templates
- Larry v4 step600 EMA at 6 steps for final candidates
- A 4-step preview policy and a 20-step base-model fallback policy
- Prompt presets and quality checks for animated comics and live-action AI drama
- Local-only and non-destructive privacy defaults

## Requirements

- [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
- [MiniMax-H3 base models and official setup](https://docs.comfy.org/tutorials/video/minimax/minimax-h3)
- [ComfyUI-MiniMax-H3-Turbo](https://github.com/larryvrh/ComfyUI-MiniMax-H3-Turbo)
- [MiniMax-H3 Turbo LoRA](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora)

Model weights are not redistributed by this repository. Review and comply with each upstream model's license before downloading or using it.

## Install the Skill

Clone the repository, then copy or symlink the repository directory into a Codex user skill location:

```bash
mkdir -p ~/.agents/skills
ln -s /absolute/path/to/minimax-h3-larry6-skill ~/.agents/skills/minimax-h3-larry6
```

On Windows PowerShell, a directory junction is convenient:

```powershell
New-Item -ItemType Junction `
  -Path "$env:USERPROFILE\.agents\skills\minimax-h3-larry6" `
  -Target "D:\path\to\minimax-h3-larry6-skill"
```

Restart Codex if the skill does not appear immediately.

## Configure

Set the paths for your environment rather than editing tracked files:

```powershell
$env:COMFYUI_ROOT = 'D:\ComfyUI\ComfyUI'
$env:COMFYUI_LAUNCHER = 'D:\ComfyUI\run_nvidia_gpu.bat'
$env:MINIMAX_H3_OUTPUT_ROOT = 'D:\AI-Outputs\MiniMax-H3'
```

Optionally copy `references/workflow-config.example.json` to `references/workflow-config.local.json` and customize it. The local file is ignored by Git.

## Invoke

```text
H3-Larry6step text-to-video: a detective turns toward camera on a rainy neon street...
```

```text
H3-Larry6step image-to-video: D:\shots\scene-001.png; the actor slowly raises their eyes as the camera pushes in...
```

```text
$minimax-h3-larry6 animated comic: use the supplied panel as the first frame...
```

## Recommended defaults

| Setting | Preview | Final |
|---|---:|---:|
| Steps | 4 | 6 |
| Scheduler | `simple` | `simple` |
| LoRA | `v4 step600 EMA` | `v4 step600 EMA` |
| LoRA strength | 1.0 | 1.0 |
| Resolution target | 0.4 MP | 0.7 MP |

Use 20-step base MiniMax-H3 only as a selective fallback for failed key shots.

## 中文快速说明

这是一个不绑定具体项目的通用本地视频生成 Skill。支持文生视频、图生视频、漫剧、真人 AI 剧、Vlog、广告和补镜。默认使用 Larry v4 step600 EMA：预览 4 步、成片候选 6 步，关键镜头失败时才回退原版 20 步。

固定调用词可以使用 `H3-Larry6step`，也可以显式调用 `$minimax-h3-larry6`。

## Privacy

The skill defaults to local generation. `.gitignore` excludes local configuration, media, outputs, model weights, environment files, and common secret-bearing artifacts. Always review `git diff --cached` before publishing changes.

## License and attribution

Licensed under Apache-2.0. The included workflow templates are modified from the Apache-2.0 `ComfyUI-MiniMax-H3-Turbo` example workflow; see `NOTICE`.
