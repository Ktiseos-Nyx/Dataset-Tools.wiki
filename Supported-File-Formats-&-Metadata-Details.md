Dataset-Tools is designed to view files and parse metadata from specific formats common in the AI art workflow. It's important to understand the capabilities and limitations for each file type. Be aware this WIKI was originally written when we were using pyqt6 - not all data matches and we're trying to update.

---

### Image Formats

The tool can display previews and read metadata from several image formats. **Metadata editing is currently only supported for PNG files.**

| Extension          | Preview | Metadata Reading                                                                                                                                                                  | Metadata Editing                                                                                                                                   |
| :----------------- | :-----: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`.png`**         |   Yes   | **Excellent.** Reads A1111 WebUI "parameters" chunk, complex ComfyUI workflows, InvokeAI metadata, and Civitai-specific data.                                                       | **Yes.** Editing is focused on the text chunks used by popular diffusion software (A1111, ComfyUI, etc.). See the note below.                     |
| **`.jpg`, `.jpeg`** |   Yes   | **Good.** Reads standard EXIF data.                                                                                                                                                 | **No.** JPG/JPEG metadata is read-only.                                                                                                            |
| **`.webp`**        |   Yes   | **Good.** Reads EXIF and XMP chunks.                                                                                                                                                | **No.** WebP metadata is read-only.                                                                                                                |

**Important Note on PNG Metadata Editing:**
*   The editing feature is specifically for the primary text chunks (e.g., `parameters`) embedded by generators like the A1111 Stable Diffusion WebUI and ComfyUI.
*   The tool does **not** currently support editing raw EXIF or general-purpose XMP metadata within PNG files. This means metadata from generators like Midjourney, which may use XMP, is viewable but cannot be modified at this time.

---

### AI Model & Data Formats

These are data-only formats. The tool can read their internal metadata but cannot preview or edit them.

| Extension          | Preview | Metadata Reading                                                                                                                                                                                                                                                     |
| :----------------- | :-----: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`.safetensors`** |   No    | **Excellent (for LoRA-type models).** Support is focused specifically on **LoRA, LyCORIS, and similar fine-tuning models.** It reads the `__metadata__` block to extract training parameters, base model info, trigger words, etc. Support for other `safetensors` types (like full checkpoints) is not guaranteed. |
| **`.gguf`**        |   No    | **Experimental.** Support for GGUF is in early development. The goal is to read key-value metadata from the file header, but this feature is not yet fully stable.                                                                                                     |

---

### Text & Metadata Formats

Dataset-Tools can be used to view the contents of standalone text files. **It does not automatically link or associate these files with images.** You must select the text file itself to view its contents.

| Extension     | Content Display                                                      |
| :------------ | :------------------------------------------------------------------- |
| **`.txt`**    | Yes. The raw text content is displayed when the file is selected.     |
| **`.json`**   | Yes. The raw JSON content is displayed when the file is selected.      |

---

> The world of AI metadata is constantly changing. If you have a file with metadata that isn't parsing correctly, please let us know by [opening an issue on GitHub](https://github.com/Ktiseos-Nyx/Dataset-Tools/issues).
