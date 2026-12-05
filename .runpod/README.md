![10Eros v1.5 for ComfyUI](https://raw.githubusercontent.com/acdevmedia/comfyui-eros/develop/docs/banner.png)

**Make videos with sound from text, a photo, two keyframes or your own soundtrack.** This listing runs [10Eros v1.5](https://huggingface.co/TenStrip/LTX2.3-10Eros), a fine-tune of LTX 2.3, with its fast [DMD hybrid-v2](https://huggingface.co/TenStrip/LTX2.3_DMD_Lora) adapter in ComfyUI. Everything installs itself.

> **New to Runpod?** A *Pod* is a GPU computer you rent by the hour. This Hub listing sets it up for you. You pay while it runs, so **Terminate** it when you're done.

## Before you start (one time, 5 minutes)

1. Sign up at [huggingface.co](https://huggingface.co/join) and create a **Read** token at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).
2. In Runpod open **Settings → Secrets**, add a secret named exactly **`HUGGINGFACE_TOKEN`** and paste the token. The template uses it automatically.

## Start in 4 steps

1. Click **Deploy**, pick the **Pod** option, choose an **A100 80 GB** (or another 80 GB GPU) and keep the **200 GB** disk.
2. Open the Pod's **Logs**. The first start downloads and checks about **62 GB** of models.
3. Wait until the logs say ComfyUI is ready.
4. Click **Connect → HTTP 8000 (ComfyUI)**.

## Make your first video

Open **Workflows** (left sidebar). Files start with `v1.5_bf16_`:

| Workflow | You give it |
|---|---|
| **01 Image to Video: Distilled** ⭐ | a photo and a prompt (fast, start here) |
| **02 Text to Video: Distilled** ⭐ | a prompt (fast, start here) |
| 03 / 04 Image / Text to Video: Base | same, with full sampling (slower) |
| 05 First and Last Frame | a start image, an end image and a prompt |
| 06 Image and Audio to Video | a photo, a soundtrack and a prompt |
| 07 New Camera Angle | a clip to re-shoot from a new position |
| 08 Recurring Characters | a reference sheet, to keep people consistent |
| 09 Relight / 10 Day to Night | an outdoor clip to relight |

Upload your inputs, describe the shot, adjust **Shot settings** if you like, and click **Run**. Defaults are 960 × 544, 24 fps and 10 seconds; **Duration** has no upper limit. The seed changes every run; fix it to repeat a take.

**Workflows 08–10** use LoRAs that Lightricks gates. Open [Ingredients](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Ingredients), [Relight](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Relight) and [Day to Night](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Day-To-Night) and accept the terms with the same Hugging Face account as your token.

## Save your videos

- Each result has a download button.
- **The disk is temporary.** Download what you want to keep before you stop or terminate the Pod.

## Tips

- **Smaller and lighter:** set `EROS_MODEL_VARIANT` to `fp8` (about 46 GB of downloads, an experimental community conversion).
- **"Gated repository" in the logs?** Accept that model's terms with the Hugging Face account that owns your token.
- **Connect shows 403?** Open `https://<your-pod-id>-8000.proxy.runpod.net` in a new tab.
- **Out of memory?** Shorten the clip or lower the size in Shot settings.

## Serverless (advanced)

You can also deploy this listing as a **Serverless** load-balancer endpoint instead of a Pod. Set minimum and maximum workers to **1** so uploads and the queue stay on one worker, and send your Runpod API key in the `Authorization` header. For use in a browser, a Pod is much simpler.

📖 **Full guide** (every workflow, model details, settings): [github.com/acdevmedia/comfyui-eros](https://github.com/acdevmedia/comfyui-eros)
