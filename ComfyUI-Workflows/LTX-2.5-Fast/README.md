# LTX-2.5 Fast — ComfyUI Text-to-Video

A starter guide for using the official LTX-2.5 distilled single-stage Text-to-Video workflow in ComfyUI.

> **Hardware note:** This is a low-VRAM-oriented setup guide, not a claim that every RTX 3060 12GB system will run it. LTX-2.5 is a 22B-parameter model. Lightricks' general ComfyUI prerequisite page lists 32GB+ VRAM, while its model compatibility guide documents a lower-VRAM INT8 ConvRot stack. Actual results depend on system RAM, ComfyUI/PyTorch versions, model quantization, offloading, resolution, and frame count. Test locally before describing this workflow as RTX 3060-tested.

## 1. Workflow file

Use the official Lightricks single-stage distilled workflow:

- **File:** `LTX-2.5_T2V_I2V_Single_Stage_Distilled.json`
- **Official source:** https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.5/LTX-2.5_T2V_I2V_Single_Stage_Distilled.json
- **Raw download:** https://github.com/Lightricks/ComfyUI-LTXVideo/raw/refs/heads/master/example_workflows/2.5/LTX-2.5_T2V_I2V_Single_Stage_Distilled.json

Download the JSON from the official source and place a copy beside this README. Keep the upstream attribution and repository licence notice with the workflow. Do not claim this upstream graph was authored by AI Design Toolkit.

## 2. Why single-stage?

The official single-stage distilled graph skips the 2× spatial upscaler and second refinement stage. It is the lighter starting point compared with the two-stage workflow. It supports text-to-video and optional image-to-video inputs, and the official graph can generate video and audio together.

## 3. Lower-VRAM model configuration

For the lower-VRAM LTX-2.5 ComfyUI configuration, Lightricks documents these files in place of the corresponding BF16 transformer, text encoder, and video VAE:

| File | ComfyUI folder |
|---|---|
| `ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors` | `ComfyUI/models/diffusion_models/` |
| `gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors` | `ComfyUI/models/text_encoders/` |
| `ltx-2.5-video-vae-conv-bf16.safetensors` | `ComfyUI/models/vae/` |
| `ltx-2.5-audio-vae-bf16.safetensors` | `ComfyUI/models/vae/` (for audio generation) |

The optional prompt-enhancer model is not required if Prompt Enhance is disabled in the workflow. Follow the workflow's Missing Models panel for the exact model list it requests.

**Important:** The `*-comfy-int8-convrot` files are ComfyUI-only. Do not use them with the native `ltx-pipelines` or PyTorch API.

## 4. ComfyUI setup

1. Update ComfyUI to a build that includes LTX-2.5 support.
2. Open **Templates** and search for `LTX-2.5`, or load the official JSON using **Workflow → Open**.
3. Open Workflow Overview and inspect **Missing Models**.
4. Use the lower-VRAM INT8 ConvRot model stack listed above where the workflow supports it.
5. Download models only from the official LTX-2.5 model repository or the official ComfyUI model links shown by the workflow.
6. Restart ComfyUI after installing or updating custom nodes/models if required.
7. Run the smallest test configuration first. Increase resolution or duration one setting at a time.

## 5. Frame-count rule

LTX-2.5 workflows require a frame count of `1 + a multiple of 8` (for example, 73 or 121). The workflow may convert duration using FPS, so the final duration can differ slightly from the typed value.

Examples at 24 FPS:
- 73 frames ≈ 3.04 seconds
- 121 frames ≈ 5.04 seconds

## 6. Starter prompt

See [`starter-prompt.txt`](starter-prompt.txt). Replace the bracketed subject and action details before generating.

## 7. RTX 3060 12GB validation checklist

This guide is **not yet validated on an RTX 3060 12GB**. Before marking it tested, record:

- GPU: RTX 3060 12GB
- System RAM: [enter actual RAM]
- ComfyUI version: [enter version]
- PyTorch/CUDA build: [enter versions]
- Model quantization and exact filenames: [record]
- Resolution and frame count: [record]
- Peak VRAM and system RAM: [record]
- Result: [success / out-of-memory / other error]
- Output sample: [link, if you have permission to publish]

If it runs out of memory, reduce duration and resolution, close other GPU-heavy applications, restart ComfyUI, and check system RAM/page-file availability. Do not increase several settings at once.

## 8. Attribution and licensing

The workflow JSON linked above is maintained by **Lightricks** in the `ComfyUI-LTXVideo` repository. Keep its upstream attribution and applicable licence with any redistributed copy. The LTX-2.5 model weights have a separate model licence; they are not included in this repository and must be obtained and used under their own terms.

This README and the starter prompt are original AI Design Toolkit documentation. They do not change the licence of third-party workflow files, model weights, or custom nodes.
