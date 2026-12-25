<!-- SECOURSES:START -->
<div align="center">

# TensorRT for Automatic1111 With LoRA and SDXL Turbo Support

**An improved version of NVIDIA's TensorRT extension by yomisana. It speeds up SD 1.5, 2.1, SDXL, SDXL Turbo and LCM in Automatic1111 and works with exported LoRA files.**

<a href="https://www.patreon.com/posts/86438018"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="Automatic1111 RunPod &amp; Linux Installer: SDXL, ControlNet &amp; TensorRT"></a>
<a href="https://furkangozukara.com/apps/automatic1111-runpod-linux-installer-sdxl-controlnet-tensorrt/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=kvxX6NrPtEk"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This copy is made for SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[Automatic1111 RunPod & Linux Installer: SDXL, ControlNet & TensorRT](https://www.patreon.com/posts/86438018)**
>
> Not a member, or have a question about the SECourses files? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [yomisana-archive/Stable-Diffusion-WebUI-TensorRT-Enhanced](https://github.com/yomisana-archive/Stable-Diffusion-WebUI-TensorRT-Enhanced)

Yomisana took NVIDIA's TensorRT extension, fixed bugs and added features. You convert a LoRA in the Export LoRA tab and then use it in the prompt as usual. For SDXL the author recommends a GPU with 12 GB of VRAM or more.

The SECourses Automatic1111 scripts for RunPod and Linux install a TensorRT extension by the same author, because it works with LoRAs. The post also has the settings pictures for the sd_unet menu and the engine export.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=kvxX6NrPtEk"><img src="https://img.youtube.com/vi/kvxX6NrPtEk/maxresdefault.jpg" width="100%" alt="Almost Double Your Stable Diffusion Speed With TensorRT: The Full 2023 Automatic1111 Guide"></a><br><a href="https://www.youtube.com/watch?v=kvxX6NrPtEk"><b>Almost Double Your Stable Diffusion Speed With TensorRT: The Full 2023 Automatic1111 Guide</b></a><br><a href="https://furkangozukara.com/videos/almost-double-your-stable-diffusion-speed-with-tensorrt-the-full-2023/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=eKnMVXVjVoU"><img src="https://img.youtube.com/vi/eKnMVXVjVoU/maxresdefault.jpg" width="100%" alt="Same SDXL Images, 66% Faster: I Tested TensorRT on Two Identical RunPod GPUs (2023)"></a><br><a href="https://www.youtube.com/watch?v=eKnMVXVjVoU"><b>Same SDXL Images, 66% Faster: I Tested TensorRT on Two Identical RunPod GPUs (2023)</b></a><br><a href="https://furkangozukara.com/videos/same-sdxl-images-66-faster-i-tested-tensorrt-on-two-identical-runpod/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [Automatic1111 RunPod & Linux Installer: SDXL, ControlNet & TensorRT](https://furkangozukara.com/apps/automatic1111-runpod-linux-installer-sdxl-controlnet-tensorrt/): Automatic1111 SD Web UI 1-click installer scripts for RunPod or any Linux system, with SDXL, all ControlNet models and TensorRT RTX acceleration.
- [Stable Diffusion Tutorials, Automatic1111 Web UI & Google Colab Guides, DreamBooth, Textual Inversion / Embedding, LoRA, AI Upscaling, Video to Anime](https://furkangozukara.com/playlists/stable-diffusion-tutorials-automatic1111-web-ui-google-colab-guides/): Stable Diffusion Tutorials - Automatic1111 and Google Colab Guides - DreamBooth Training - Textual Inversion - Text Embedding - LoRA Training - AI Upscaling -.
- [RunPod vs Massed Compute vs SimplePod for AI Compared](https://furkangozukara.com/guides/runpod-vs-massed-compute-vs-simplepod/): RunPod vs Massed Compute vs SimplePod for AI compared on hourly GPU prices, storage, disk speed and reliability, and how 1-click AI installers run on each.

## 🧩 Related SECourses apps and posts

- **[Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers](https://www.patreon.com/posts/86307255)**: Automatic1111 SD Web UI 1-click installer V13 for Windows, RunPod and Massed Compute with ADetailer, ControlNet, Deforum and xFormers, tested on an RTX 5090. ([guide](https://furkangozukara.com/apps/automatic1111-sd-web-ui-1-click-installer-sdxl-controlnet-xformers/))
- **[SDXL Speed Comparison: TensorRT vs xFormers and Torch + CUDA Versions](https://www.patreon.com/posts/94432425)**: Stable Diffusion XL image generation speed in Automatic1111 on an RTX 3090 TI, comparing Torch, CUDA and xFormers versions with and without TensorRT. ([guide](https://furkangozukara.com/apps/sdxl-speed-comparison-tensorrt-vs-xformers-and-torch-cuda-versions/))
- **[Stable Diffusion Speed Test: NVIDIA Driver 552 vs 555 With TensorRT ONNX](https://www.patreon.com/posts/105166204)**: Stable Diffusion inference performance tested on the latest NVIDIA driver 555 vs 552 on an RTX 3090 TI in Automatic1111, with and without TensorRT ONNX. ([guide](https://furkangozukara.com/apps/stable-diffusion-speed-test-nvidia-driver-552-vs-555-with-tensorrt/))

## ❓ Questions and answers

**Can I use LoRAs with TensorRT in Automatic1111?**

Yes, with this version. Export the LoRA in the TensorRT tab first, which takes about 20 seconds, then call it in the prompt.

**Where are the SECourses install scripts?**

They are on the [Automatic1111 RunPod and Linux post on Patreon](https://www.patreon.com/posts/86438018).

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# Foreword
> This repository is a fork of the NVIDIA [Stable-Diffusion-WebUI-TensorRT](https://github.com/NVIDIA/Stable-Diffusion-WebUI-TensorRT) repository.  
> And this repository will Enhanced some features and fix some bugs. If you have any questions, please feel free to open an issue. issue please make sure to provide detailed information about the issue you are facing.  
> If you feel this repository is helpful to you, May give me a star or buy me a [coffee](https://ko-fi.com/yomisana) I will gladful :D

# TensorRT Extension for Stable Diffusion

This extension enables the best performance on NVIDIA RTX GPUs for Stable Diffusion with TensorRT.
You need to install the extension and generate optimized engines before using the extension. Please follow the instructions below to set everything up.
Supports Stable Diffusion 1.5,2.1, SDXL, SDXL Turbo, and LCM. For SDXL and SDXL Turbo, we recommend using a GPU with 12 GB or more VRAM for best performance due to its size and computational intensity. 

## Installation

Example instructions for Automatic1111:

1. Start the webui.bat
2. Select the Extensions tab and click on Install from URL
3. Copy the link to this repository and paste it into URL for extension's git repository
4. Click Install


## How to use

1. Click on the “Generate Default Engines” button. This step takes 2-10 minutes depending on your GPU. You can generate engines for other combinations.
2. Go to Settings → User Interface → Quick Settings List, add sd_unet. Apply these settings, then reload the UI.
3. Back in the main UI, select “Automatic” from the sd_unet dropdown menu at the top of the page if not already selected.
4. You can now start generating images accelerated by TRT. If you need to create more Engines, go to the TensorRT tab.

Happy prompting!

### LoRA

To use LoRA / LyCORIS checkpoints they first need to be converted to a TensorRT format. This can be done in the TensorRT extension in the Export LoRA tab.
1. Select a LoRA checkpoint from the dropdown.
2. Export. (This will not generate an engine but only convert the weights in ~20s)
3. You can use the exported LoRAs as usual using the prompt embedding.


## More Information

TensorRT uses optimized engines for specific resolutions and batch sizes. You can generate as many optimized engines as desired. Types:
- The "Export Default Engines” selection adds support for resolutions between `512 x 512` and 768x768 for Stable Diffusion 1.5 and 2.1 with batch sizes 1 to 4. For SDXL, this selection generates an engine supporting a resolution of `1024 x 1024` with a batch size of `1`.
- Static engines support a single specific output resolution and batch size.
- Dynamic engines support a range of resolutions and batch sizes, at a small cost in performance. Wider ranges will use more VRAM.
- The first time generating an engine for a checkpoint will take longer. Additional engines generated for the same checkpoint will be much faster. 

Each preset can be adjusted with the “Advanced Settings” option. More detailed instructions can be found [here](https://nvidia.custhelp.com/app/answers/detail/a_id/5487/~/tensorrt-extension-for-stable-diffusion-web-ui).

### Common Issues/Limitations

**HIRES FIX**: If using the hires.fix option in Automatic1111 you must build engines that match both the starting and ending resolutions. For instance, if the initial size is `512 x 512` and hires.fix upscales to `1024 x 1024`, you must generate a single dynamic engine that covers the whole range. 

**Resolution**: When generating images, the resolution needs to be a multiple of 64. This applies to hires.fix as well, requiring the low and high-res to be divisible by 64.

**Failing CMD arguments**:

- `medvram` and `lowvram` Have caused issues when compiling the engine.
- `api` Has caused the `model.json` to not be updated. Resulting in SD Unets not appearing after compilation.
- Failing installation or TensorRT tab not appearing in UI: This is most likely due to a failed install. To resolve this manually use this [guide](https://github.com/NVIDIA/Stable-Diffusion-WebUI-TensorRT/issues/27#issuecomment-1767570566).

## Requirements
Driver:

 Linux: >= 450.80.02
- Windows: >= 452.39

We always recommend keeping the driver up-to-date for system wide performance improvements.
(This repository is only tested on Windows 10)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Yomisana/Stable-Diffusion-WebUI-TensorRT-Enhanced&type=Date)](https://star-history.com/#Yomisana/Stable-Diffusion-WebUI-TensorRT-Enhanced&Date)
