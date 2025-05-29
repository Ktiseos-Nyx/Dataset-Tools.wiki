Dataset-Tools is designed to work with a variety of file formats commonly used in AI image generation and dataset management. This page details the types of files supported and the kind of metadata that Dataset-Tools can parse and display.

---

## Image File Formats

Dataset-Tools can load and display previews for the following image formats. Metadata extraction capabilities vary by format and how the metadata was embedded.

*   **PNG (.png):**
    *   **Preview:** Yes
    *   **Metadata Sources:**
        *   **Standard EXIF:** Basic camera and image information if present.
        *   **A1111 WebUI (Stable Diffusion):** Reads the "parameters" text chunk embedded by AUTOMATIC1111's Stable Diffusion WebUI, containing the full generation parameters.
        *   **ComfyUI (Stable Diffusion):** Reads the workflow (often as JSON) embedded in the PNG file, allowing for inspection of nodes, connections, and parameters used in the ComfyUI graph.
        *   **InvokeAI (Stable Diffusion):** Reads metadata stored in `invokeai_metadata` or `sd-metadata` chunks.
        *   **Civitai:** Can parse metadata added by Civitai or related browser extensions, often including model names, trigger words, and links.
        *   **NovelAI / StableSwarmUI / Others:** Support for other tools' PNG metadata is continually being evaluated and added. If specific metadata isn't showing, it might be in a non-standard format.

*   **JPEG / JPG (.jpg, .jpeg):**
    *   **Preview:** Yes
    *   **Metadata Sources:**
        *   **Standard EXIF:** Common for photographs; AI tools may also store some parameters here, though often less comprehensively than in PNGs.
        *   Some AI tools might embed generation parameters in specific EXIF fields or custom XMP tags.

*   **WebP (.webp):**
    *   **Preview:** Yes
    *   **Metadata Sources:**
        *   **EXIF:** Can contain EXIF data similar to JPEGs.
        *   AI generation tools are increasingly supporting WebP and may embed parameters in its EXIF/XMP chunks.

---

## Model & Embeddings File Formats

*   **Safetensors (.safetensors):**
    *   **Preview:** Not applicable (no visual preview). Displays an icon or placeholder.
    *   **Metadata Sources:**
        *   Primarily focused on **LoRA (Low-Rank Adaptation) models**, LyCORIS, etc.
        *   Reads metadata embedded within the `safetensors` file structure itself. This commonly includes:
            *   `__metadata__` block: General metadata, often including `ss_*` parameters (from Kohya_ss scripts), training settings, base model information, tags, etc.
            *   Information about network rank, alpha, network type.
        *   Dataset-Tools aims to display this in a readable format.
    *   **Note:** Full support for all types of `safetensors` files (e.g., full model checkpoints, VAEs, embeddings in this format) might vary. Current focus is strong on LoRA-style metadata.

*   **GGUF (.gguf):**
    *   **Preview:** Not applicable.
    *   **Metadata Sources:**
        *   Reads metadata key-value pairs stored within the GGUF file header. This format is common for LLMs (Large Language Models) quantized for llama.cpp and similar runtimes.
        *   Dataset-Tools will display available metadata such as model architecture, quantization version, context length, embedding length, etc.

---

## Text File Formats (Theoretical)

Dataset-Tools recognizes and displays the content of the following text-based files, often used for captions, prompts, or extended metadata.

*   **Plain Text Files (.txt):**
    *   **Display:** Shows the full text content in the metadata/text view area.
    *   **Association:** If a `.txt` file has the *exact same base name* as an image file in the same folder (e.g., `image01.png` and `image01.txt`), its content is often considered the caption or detailed prompt for that image. Selecting either the image or the text file may show the text file's content.

*   **Caption Files (.caption):**
    *   **Display:** Similar to `.txt` files, shows the full text content.
    *   **Association:** Typically used for dataset captioning, associated with an image file of the same base name.

*   **JSON Files (.json):**
    *   **Display:** Shows the formatted JSON content.
    *   **Association:** Can be used to store complex metadata. If associated with an image by filename, its content may be displayed. Some workflows (e.g., ComfyUI via API) might save separate JSON files.

*   **Markdown Files (.md):**
    *   **Display:** Shows the raw Markdown content.
    *   **Association:** Can be used for notes or extended descriptions.

---

## How File Association Works (for Text Files)

For text files (`.txt`, `.caption`, etc.) to be automatically associated with an image file and their content displayed when the image is selected, they generally need to:
1.  Be in the **same folder** as the image file.
2.  Have the **exact same base filename** as the image, differing only by the extension.
    *   Example: `my_cool_image.png` (image) and `my_cool_image.txt` (text metadata).

---

**Note on Evolving Support:** The world of AI tools and metadata standards is constantly evolving. We aim to keep Dataset-Tools updated, but if you find a common format or specific metadata type that isn't parsed correctly, please consider opening an issue or discussion on our [GitHub repository](https://github.com/Ktiseos-Nyx/Dataset-Tools).