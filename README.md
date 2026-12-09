# 👁️ WeVisOne-VL (Alpha Matting, Object Detection & OCR) in Google Colab

This repository provides a ready-to-use Google Colab notebook for running **WeVisOne-VL** (2B and 4B models) powered by ComfyUI. Using T4-friendly `int8_convrot` quantized checkpoints, you can cut out objects into transparent PNGs (**Alpha Matting**), detect custom objects with bounding boxes (**Object Detection**), and extract clean reading-order text from images (**OCR**)—all completely free on a Google Colab T4 GPU.

**🎥 Watch the Tutorial:** [How to Use](https://www.youtube.com/watch?v=soon)

**🚀 Run in Colab:** [Open Google Colab Notebook](https://colab.research.google.com/drive/1QZd_-N460HH2PJFYvbTCeBJ_a59C6ucB?usp=sharing)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salman02-12/WeVisOne-VL-in-Google-Colab/blob/main/WeVisOne_VL_CoinNoin.ipynb)
[![Get Pro](https://img.shields.io/badge/Get%20Pro-PayPal-blue?logo=paypal)](https://www.paypal.com/ncp/payment/6TJMAX4H4MZMA)

---
<img src="./thumbnail.png" width="100%" />

## ✨ Features Supported in this Notebook

This notebook packages all three official WeVisOne-VL ComfyUI workflows into 5 automated cells:

1. **⚙️ Setup Environment**: Automatically installs the latest ComfyUI, `aria2`, `uv`, and `xformers` optimized for Google Colab T4 GPUs.
2. **📥 High-Speed Model Downloader**: Uses Aria2c to rapidly fetch your choice of WeVisOne-VL checkpoint from `Comfy-Org/WeVisOne-VL`:
   * **T4 Recommended (`int8_convrot`):** `wevisone_vl_4b_int8_convrot.safetensors` (default) or `wevisone_vl_2b_int8_convrot.safetensors`
   * **Full Precision (`bf16`):** `wevisone_vl_4b_bf16.safetensors` or `wevisone_vl_2b_bf16.safetensors`
3. **✂️ Alpha Matting (Cell 3)**:
   * Type any target in `QUERY` (e.g., `face`, `person`, `dog`, `red car`) to segment and cut it out automatically.
   * Exports both a **transparent cutout PNG** (`matte_cutout`) and a **grayscale alpha mask** (`matte_alpha`), alongside a clean HTML summary table showing target counts, positions, and coordinates.
4. **🎯 Object Detection (Cell 4)**:
   * Enter multiple custom object labels separated by commas in `QUERY` (e.g., `eye, nose, lip, ear` or `sofa, pillow, lamp, vase`)—automatically formatted line-by-line for WeVisOne-VL.
   * Displays a structured detection summary table (object name, count, position badges, and box sizes) plus the annotated image with drawn bounding boxes.
5. **📝 OCR Text Extraction (Cell 5)**:
   * Leave `QUERY` empty (`""`) to automatically detect and read all text in an uploaded image.
   * Outputs clean, copy-ready extracted text sorted in natural reading order (top-to-bottom, left-to-right), a line-by-line location breakdown table, and the image with text bounding boxes drawn.
6. **♻️ Smart Image Reuse & Optional Auto-Download**:
   * Supports `.png`, `.jpg`, `.jpeg`, `.webp`, `.bmp`, and `.tiff` uploads.
   * Uncheck `UPLOAD_NEW_IMAGE` in Cells 3, 4, or 5 to instantly re-run your previously uploaded image with a new query, and toggle `AUTO_DOWNLOAD` whenever you want outputs saved straight to your device.

## 🛠️ How to Use

1. Click the **Open in Colab** badge above.
2. Go to **Runtime > Change runtime type** in the top menu and ensure **T4 GPU** is selected.
3. Run **Cell 1 (Setup Environment)** to install ComfyUI and all required dependencies.
4. Go to **Cell 2 (Download Model)**, keep `wevisone_vl_4b_int8_convrot.safetensors` selected (or pick the lighter `2b` version), and click **Play**.
5. **For Alpha Matting / Transparent Cutouts (Cell 3):**
   * Type what you want to cut out in `QUERY` (e.g., `face`, `person`, `red car`).
   * Keep `UPLOAD_NEW_IMAGE` checked, optionally check `AUTO_DOWNLOAD`, click **Play**, and upload your image to get both the transparent PNG cutout and the alpha mask.
6. **For Object Detection (Cell 4):**
   * Type comma-separated object names in `QUERY` (e.g., `eye, nose, lip, ear`).
   * Click **Play** and upload your image to view the detection table and bounding-box image.
7. **For OCR / Reading Text from Images (Cell 5):**
   * Leave `QUERY` blank (`""`) to read all text automatically.
   * Click **Play** and upload your image to get clean reading-order text and the boxed preview.
   * *(Tip)* To test a new query on the same image in any cell, simply uncheck `UPLOAD_NEW_IMAGE` and click **Play** again.

## 🤝 Credits

* **Notebook Creator:** [@CoinNoin](https://www.youtube.com/@CoinNoin)
* **Base Models:** [Comfy-Org / WeVisOne-VL](https://huggingface.co/Comfy-Org/WeVisOne-VL)
* **Core Engine:** [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
