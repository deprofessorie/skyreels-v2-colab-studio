# SkyReels-V2 Long Video Colab Studio

Run **Alibaba / SkyworkAI SkyReels-V2 Diffusion-Forcing** (extended & infinite-length Text-to-Video) on **Google Colab** using either **ComfyUI** or **Direct Python**.

[![Open ComfyUI in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/deprofessorie/skyreels-v2-colab-studio/blob/main/comfyui_skyreels_colab.ipynb)
[![Open Direct Python in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/deprofessorie/skyreels-v2-colab-studio/blob/main/skyreels_v2_colab.ipynb)

---

## Notebooks

| Notebook | Best For | GPU Tier |
| :--- | :--- | :--- |
| **[comfyui_skyreels_colab.ipynb](comfyui_skyreels_colab.ipynb)** | Visual node workflows (`ComfyUI-WanVideoWrapper` + `VideoHelperSuite`) via Cloudflare Tunnel / `bore.pub` | `A100` / `L4` (`USE_14B = True`, fp8) or `T4` (`USE_14B = False`, 1.3B) |
| **[skyreels_v2_colab.ipynb](skyreels_v2_colab.ipynb)** | Direct Python CLI (`generate_video_df.py`) with inline MP4 playback | `A100` (`14B-540P`) or `L4`/`T4` (`1.3B-540P`) |

## Quick Start
1. Click one of the **Open in Colab** badges above.
2. Go to **Runtime -> Change runtime type** and select **A100 GPU** (or **L4** / **T4**).
3. Run the cells in order (**Step 1 -> Step 4** for ComfyUI, or **Step 1 -> Step 3** for Direct Python).

## Attribution
- [SkyworkAI/SkyReels-V2](https://github.com/SkyworkAI/SkyReels-V2)
- [kijai/ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) & [Kijai/WanVideo_comfy](https://huggingface.co/Kijai/WanVideo_comfy)
