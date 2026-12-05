# 10Eros v1.5 for ComfyUI on Runpod

![10Eros v1.5 for ComfyUI on Runpod](docs/banner.png)

**[Deploy on Runpod](https://console.runpod.io/deploy?template=qwyiuof0yk)** · New to Runpod? Start with the [short guide](docs/runpod-readme.md).

[![Runpod](https://api.runpod.io/badge/acdevmedia/comfyui-eros)](https://console.runpod.io/hub/listing/acdevmedia/comfyui-eros)

Generate video with audio from text, images, first/last frames, or an image and soundtrack. This bundle uses [TenStrip’s latest 10Eros v1.5](https://huggingface.co/TenStrip/LTX2.3-10Eros) and its recommended [DMD hybrid-v2 adapter](https://huggingface.co/TenStrip/LTX2.3_DMD_Lora).

Repository: [acdevmedia/comfyui-eros](https://github.com/acdevmedia/comfyui-eros). Container: **`ghcr.io/acdevmedia/eros-comfyui:1.5`**. Every successful build also publishes an immutable `sha-<commit>` tag.

## Start a pod

1. Build and publish the image through this repository’s GitHub Actions workflow. Source changes alone do not publish an image.
2. Add a Hugging Face read token to Runpod Secrets as `HUGGINGFACE_TOKEN`. Accept any model terms using that account.
3. Review the template with `python3 scripts/create-runpod-template.py --dry-run`, then run it without `--dry-run` to create or update the Eros template. It reads `RUNPOD_API_KEY` from the environment or local `.env`.
4. Deploy the Eros template on an NVIDIA A100 80 GB or another GPU with sufficient VRAM and a CUDA 12.8-compatible host driver. Keep the 200 GB container disk.
5. Wait for model verification and **ComfyUI is READY on port 8188**, then open **Connect → HTTP 8188**.

The template uses temporary container storage. Download your videos and edited workflows before stopping, replacing, or deleting the pod. Outputs live in `/workspace/runpod-slim/ComfyUI/output`.

## Workflows

The Workflows sidebar receives ten files prefixed `v1.5_bf16_` (or `v1.5_fp8_`) so older installed workflows are preserved:

- **01 Image to Video — Distilled:** an image and prompt, using the hybrid adapter on both passes.
- **02 Text to Video — Distilled:** a prompt, using the hybrid adapter on both passes.
- **03 Image to Video — Base:** full base sampling followed by hybrid refinement.
- **04 Text to Video — Base:** full base sampling followed by hybrid refinement.
- **05 First and Last Frame to Video:** two images and a prompt, with hybrid sampling.
- **06 Image and Audio to Video:** an image, soundtrack and prompt, with hybrid sampling.
- **07 New Camera Angle:** a clip re-shot from a new position.
- **08 Recurring Characters:** a reference sheet that keeps people and places the same across shots.
- **09 Relight:** an exterior clip with the sun moved.
- **10 Day to Night:** a daylight clip turned into night.

Workflows 07 to 10 are explained under [Coverage and continuity](#coverage-and-continuity).

Each workflow has a short guide, numbered prompt/settings/result panels, consistent spacing and muted panel colors. Its initial view fits the actual browser window. Upload your inputs, describe the shot, adjust **Shot settings**, then click **Run**. Defaults remain 960 × 544 and 24 fps, with **Duration (seconds)** at 10 s (241 frames). Duration has no upper limit and is converted to LTX's `8n + 1` frame grid with `1 + floor(seconds × fps / 8) × 8`, the same rule as the LTX bundle; clip-based workflows use the uploaded clip's frame rate. Longer clips require more memory and time. Seeds are randomized before every queue (seed mode: randomize, fixed, increment, decrement) across the full 1 to 2^53−1 range; a seed of 0 in an API prompt is replaced by a random one on the server.

The accelerated workflows use hybrid-v2 at strength 1.0, CFG 1, Euler-family sampling, the author’s first-pass sigmas `1, .955, .893, .812, .715, .603, .482, .241, .121, 0`, and refinement sigmas `.92, .725, .421875, 0`. First-pass sigmas are exposed in Shot settings. The Base workflows retain their full scheduler and expose sampling steps instead. The former condition-safe adapter and LCM refinement are removed.

The first four workflows retain the repaired graph structure from the earlier Sulphur bundle; workflows 05/06 retain the official LTX 2.3 conditioning structure. Applying the new hybrid settings to these six adapted workflows still requires GPU validation. The author’s original DMD I2V example and adapter recommendations are saved under `versions/1.5/upstream/` for reference.

## Models

The default `EROS_MODEL_VARIANT=bf16` uses the creator’s **`10Eros_v1.5_bf16.safetensors`**, approximately 46.14 GB. Set `EROS_MODEL_VARIANT=fp8` for **`10Eros_v1.5_fp8mixed_experimental_learned.safetensors`**, approximately 30.24 GB, from [LokkenJP’s conversion linked by the model author](https://huggingface.co/LokkenJP/10EROS_1.5_fp8_exp_learned). The FP8 conversion is an independent experimental quantization of v1.5, not a TenStrip-produced checkpoint.

Both variants also download:

- `LTX2.3_DMD_hybrid_v2.safetensors`, approximately 5.10 GB.
- `gemma_3_12B_it_fp4_mixed.safetensors`, approximately 9.45 GB.
- `ltx-2.3-spatial-upscaler-x2-1.1.safetensors`, approximately 1.00 GB.

Total downloads are approximately **61.7 GB for BF16**, or **45.8 GB for FP8**, before the small [optional LoRAs](#optional-loras). Each file has a pinned source revision, exact byte size and SHA256 in `versions/1.5/profile.json`. Interrupted downloads resume; verified files are reused. No weights are baked into the image. There is no native-distilled model variant in this bundle.

Changing precision does not overwrite saved workflows. The installer names fresh workflows by version and precision; open the newly installed files after changing `EROS_MODEL_VARIANT`. Old checkpoint files stay on disk until you remove them.

## Portrait and landscape images

By default the picture you start from is used whole. **Width** and **Height** set the frame's area, and so the render time and memory; the image sets its shape. A typed size that already matches the image is used as it is. A head-to-toe portrait on the default 960 × 544 renders at 576 × 896 with the whole figure in frame, not a slice of it, and a square image at 736 × 736. Nothing is outpainted: the video takes the image's shape rather than generating new sides. Turn on **Exact Frame** to use your typed Width and Height exactly instead, for a landscape video from a portrait image for example. The image is then centre-cropped to that frame, so a tall figure loses its top and bottom. In First and Last Frame the first frame sets the shape; a last frame with different proportions is centre-cropped to match.

## Optional LoRAs

First and Last Frame has a **Transition LoRA strength** control, 0 by default, using the [LTX-2.3 Transition LoRA](https://huggingface.co/joyfox/LTX-2.3-Transition-LORA) (Apache 2.0). Set it to 1 and add its trigger phrase from the model card to help one shot flow into the next. It was trained for guidance around 4, so check results on the distilled settings.

These are pinned and downloaded at first boot, never baked into the image. At strength 0 ComfyUI skips a LoRA entirely, so it costs nothing while it is off.

## Coverage and continuity

Workflows 07 to 10 each use an IC-LoRA, a LoRA that only works through its own reference input, so each one is a separate workflow rather than a strength control. Each has a how-to note beside it. All four are new and have not been run on a GPU yet, and the LoRAs were trained on plain LTX 2.3, not on 10Eros, so check a short clip first.

| Workflow | You provide | What it does | LoRA and licence |
|---|---|---|---|
| **07 New Camera Angle** | a clip | Re-shoots the same take from a new position, keeps its sound | [CrossView Prompt v0.9](https://huggingface.co/Cseti/LTX2.3-22B_IC-LoRA-CrossView-Prompt), Apache 2.0, downloaded at first boot |
| **08 Recurring Characters** | a reference sheet | Keeps people, wardrobe, props and location the same across shots | [Ingredients](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Ingredients), gated |
| **09 Relight** | an exterior clip and a light ball | Moves the sun without changing the shot, keeps its sound | [Relight](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Relight), gated |
| **10 Day to Night** | a daylight clip | Turns a day shot into night, keeps its sound | [Day to Night](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Day-To-Night), gated |

Every clip workflow renders one guided pass at the size in **Shot settings**, with no upscale. Relight must stay single-pass: the second stage drops the reference. **Width** and **Height** set the frame's area and your clip sets its shape. The original sound goes into the result, so the new shot lines up on the same audio track, and New Camera Angle and Day to Night also hold it during sampling.

**New Camera Angle** takes a fixed vocabulary of 63 moves and works best in small steps, so chain several for a big move. It reaches about 60° either side of the front. **Relight** was made for sunlit exteriors and works best on footage with no strong light direction already, such as an overcast day. It adds the Sphere Light Render node (MIT), pinned in the image. The ball is drawn by your browser when you click Run, so this workflow needs the ComfyUI page rather than an API call.

**The three gated LoRAs are optional.** They use the LTX-2 Community License, which needs a separate commercial licence for companies with revenue of $10 million a year or more. Open each link above and accept the terms with the Hugging Face account behind `HF_TOKEN`. The pod then fetches them at boot, about 1.96 GB in all. Without a token or an accepted licence it logs which ones it skipped and starts normally; only those workflows are affected. To fetch them on a running pod, run `python3 /opt/eros/scripts/download-models.py` in its terminal.

Each LoRA is pinned to a revision, size and SHA256 in `versions/1.5/profile.json`. Hugging Face hides a gated file's hash until its licence is accepted, so to add another gated LoRA, set its `sha256` to `null`, accept the licence and run `python3 scripts/pin-gated-models.py`. It reads `HF_TOKEN` from the shell or the ignored `.env`, never prints it, and also confirms the hashes already pinned.

Regenerate these four from their source with `python3 scripts/prepare-iclora-apis.py`, then `python3 scripts/package-workflows.py`.

## Browse and download outputs

**Connect → HTTP 3923 / Copyparty** opens a gallery of everything in `/workspace/runpod-slim/ComfyUI/output`, newest first. Sign in with the values of Runpod Secrets `COPYPARTY_USERNAME` and `COPYPARTY_SECRET`. Select files to download them, or a whole folder as a ZIP. It is read-only: nothing can be uploaded, changed or deleted, and if either secret is missing it stays off without affecting ComfyUI. The log is `/workspace/logs/copyparty.log`.

`zip`, `unzip` and `aws` are on the path in the terminal for moving outputs off the Pod yourself.

## Runtime and settings

The bundle upgrades ComfyUI to **v0.43.0**, with its release-pinned frontend **1.57.4**, Transformers **5.21.0**, Diffusers **0.42.0**, Hugging Face Hub **2.3.0**, and SageAttention **1.0.6**. KJNodes, ComfyUI-LTXVideo and Sphere Light Render are pinned at their current upstream heads. The official Runpod base **1.4.1** remains the latest upstream release.

PyTorch/torchvision/torchaudio are upgraded together to **2.11.0 / 0.26.0 / 2.11.0**, using **CUDA 12.8** wheels. Newer standalone PyTorch releases exist, but do not have a matching released torchaudio family; this bundle keeps the matched family. Python 3.12 remains the interpreter supplied by the official base. The CUDA wheel runtime requires a compatible NVIDIA host driver; changing Python packages does not upgrade the host driver.

`versions/1.5/runtime-constraints.txt` pins the coordinated dependencies. The image records its complete installed package list in `/opt/eros-python-lock.txt`. Packages are installed at build time, with no updates at boot.

Template environment settings:

- `EROS_MODEL_VARIANT`: `bf16` by default; `fp8` is optional.
- `EROS_VERSION`: `1.5`.
- `HF_TOKEN`: `{{ RUNPOD_SECRET_HUGGINGFACE_TOKEN }}`.
- `COPYPARTY_USERNAME`: `{{ RUNPOD_SECRET_COPYPARTY_USERNAME }}`; login for the file browser on port 3923.
- `COPYPARTY_PASSWORD`: `{{ RUNPOD_SECRET_COPYPARTY_SECRET }}`; its password. The browser stays off without both.
- `HF_HOME`: `/workspace/.cache/huggingface`.
- `COMFYUI_ATTENTION`: `sage` by default, or `pytorch` for a fresh launch configuration.
- `OMP_NUM_THREADS`: automatically set from the container CPU quota unless explicitly supplied.

After first boot, ComfyUI launch arguments are maintained in `/workspace/runpod-slim/comfyui_args.txt`; changing the attention environment variable does not overwrite that file. Existing user settings are preserved.

Startup logs: `/workspace/logs/eros-startup.log`. Downloads require ten GB of free output reserve beyond the missing model bytes. A rejected download usually means an invalid token, missing read permission, or model terms that need acceptance.

## Validation and builds

Local source checks cover graph links, pinned assets, checkpoint/adapter selection, budgets, version consistency, shell syntax and deterministic workflow packaging. Actions builds install dependencies, run `pip check`, start a CPU-only ComfyUI server and verify every workflow’s nodes and required inputs before publishing. No local Docker builds are used.

The CUDA 12.8 image has passed Actions build checks and A100 GPU generation tests for all six BF16 workflows, a 241-frame shot, and one FP8 shot. Generated MP4s were checked for 960 × 544 video and AAC audio. These are functional checks using a neutral sailboat fixture, not a general quality or audio-synchronization benchmark. See [validation status](docs/VALIDATION.md).

[Source](https://github.com/acdevmedia/comfyui-eros) · [Builds](https://github.com/acdevmedia/comfyui-eros/actions) · [Model license](versions/1.5/LICENSE-model.txt)

## Runpod environment reference

See the [complete template environment reference](docs/runpod-environment.md) for every variable, its default, secret mapping, and Hub-specific differences. Defaults are synchronized from account template `qwyiuof0yk`.

## CPU thread sizing

CPU thread pools are sized automatically to the container CPU quota and available CPUs before PyTorch starts, avoiding host-sized pools that can throttle image scaling and export. Set `OMP_NUM_THREADS` and optionally `MKL_NUM_THREADS` to override; startup logs show the selected values. Actual speedup depends on the workload and has not been benchmarked for this revision.

### Workflow defaults

Seed controls default to randomize, including upstream controls and independent
first-pass/refinement seeds in nested panels. Random seeds use 15 digits where the
node range allows it. Use the native after-generate control, or the added seed mode
selector, to choose Fixed and enter a repeatable seed manually. These choices persist
when the workflow is saved. Model internals are folded into collapsed subgraphs and notes are
removed from packaged canvases. Inputs, editable controls and output previews remain
available. After editing or regenerating workflows, run
`python3 scripts/workflow_defaults.py` to reapply the canvas layout. These changes ship
with the next container image; existing pods need the updated image.

The workflow seed extension is registered as `acdev_workflow_defaults` through
ComfyUI's custom-node `WEB_DIRECTORY` loader. Open the updated workflows under
**Packaged 2026-11-11** in the workflow sidebar; older saved copies remain available.
