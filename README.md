# SkyReels-V2 Long Video Studio (Google Colab & Kaggle)

Run **Alibaba / SkyworkAI SkyReels-V2 Diffusion-Forcing** (extended & infinite-length Text-to-Video) on **Google Colab** or **Kaggle** using either **ComfyUI** or **Direct Python**.

[![Open Gradio Web UI in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/deprofessorie/skyreels-v2-colab-studio/blob/main/skyreels_gradio_colab.ipynb)
[![Open ComfyUI in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/deprofessorie/skyreels-v2-colab-studio/blob/main/comfyui_skyreels_colab.ipynb)
[![Open Direct Python in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/deprofessorie/skyreels-v2-colab-studio/blob/main/skyreels_v2_colab.ipynb)

---

## Notebooks (Auto-Detect Colab & Kaggle)

Both notebooks automatically detect `/content` (Colab) vs `/tmp` (Kaggle) and auto-select the right model size for your GPU VRAM:

| Notebook | Best For | A100 / L4 | Kaggle / Colab T4 (16 GB) |
| :--- | :--- | :--- | :--- |
| **[skyreels_gradio_colab.ipynb](skyreels_gradio_colab.ipynb)** | **Beginner-friendly Gradio Web UI** (Prompt + Duration slider + Download `.mp4`, no nodes!) | `SkyReels-V2-DF-14B-540P` (A100) | `SkyReels-V2-DF-1.3B-540P` |
| **[comfyui_skyreels_colab.ipynb](comfyui_skyreels_colab.ipynb)** | Visual node workflows (`ComfyUI-WanVideoWrapper` + `VideoHelperSuite`) via Cloudflare Tunnel / `bore.pub` | `14B-540P_fp8_e4m3fn` | `1.3B-540P_fp32` |
| **[skyreels_v2_colab.ipynb](skyreels_v2_colab.ipynb)** | Direct Python CLI (`generate_video_df.py`) with inline MP4 playback | `SkyReels-V2-DF-14B-540P` (A100) | `SkyReels-V2-DF-1.3B-540P` |

## Quick Start

### Option A: Google Colab
1. Click one of the **Open in Colab** badges above.
2. Go to **Runtime -> Change runtime type** and select **A100 GPU** (or **L4** / **T4**).
3. Run the cells in order (**Step 1 -> Step 4** for ComfyUI, or **Step 1 -> Step 3** for Direct Python).

### Option B: Kaggle
1. Import either `.ipynb` into [Kaggle](https://www.kaggle.com/code).
2. In **Notebook Options**, set **Accelerator -> `GPU T4 x2`** (or `GPU T4`) and **Internet -> `On`**.
3. Run the cells in order — models and ComfyUI are stored in `/tmp/` (where Kaggle provides larger temporary disk space) and auto-selected for 16 GB T4 VRAM.

## Attribution
- [SkyworkAI/SkyReels-V2](https://github.com/SkyworkAI/SkyReels-V2)
- [kijai/ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) & [Kijai/WanVideo_comfy](https://huggingface.co/Kijai/WanVideo_comfy)
