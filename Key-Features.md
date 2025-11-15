## Key Features

Dataset-Tools is a powerful, lightweight, and cross-platform desktop application designed for artists, researchers, and enthusiasts who work with AI-generated image datasets. Its primary goal is to provide a fast and intuitive way to view, analyze, and manage image metadata.

---

### Core User Experience

*   **Modern & Cross-Platform GUI:** Built with PyQt6 for a responsive and consistent experience on Windows, macOS, and Linux.
*   **Intuitive Layout:** A clean, multi-tabbed interface with a file browser, a central content viewer, and a detailed metadata panel, designed for an efficient workflow.
*   **High-Performance Image Loading:** Optimized for speed, allowing you to browse through large directories of images smoothly.
*   **Customizable Themes:** Includes a variety of built-in themes to suit your visual preference, with more customization options planned.

---

### Advanced Metadata Engine

This is the heart of Dataset-Tools. The metadata engine is designed to parse a vast array of formats with precision and speed.

*   **Comprehensive Metadata Parsing:** Supports all major metadata standards used in AI art generation, including:
    *   **A1111 / Stable Diffusion WebUI:** Standard prompt formats in PNG files.
    *   **ComfyUI:** Advanced workflow data embedded in PNGs, with a dedicated parser that can handle even extremely large and complex workflows.
    *   **InvokeAI:** Metadata from the InvokeAI generator.
    *   **NovelAI:** Standard NovelAI image metadata.
    *   **Civitai:** EXIF metadata from images generated on the Civitai platform.
    *   **Stable Diffusion 3 (SD3):** Support for the latest metadata formats.
*   **Broad File Type Support:** Extracts metadata not just from **PNGs**, but also from **WebP**, **JPEG**, **TIFF**, and **Safetensors** files (including LoRA and other model types).
*   **Detailed Metadata Display:** Presents data in a clean, organized, and human-readable format, separating positive/negative prompts, parameters, model info, and workflow data into distinct, easy-to-navigate sections.

---

### Unique Features & Integrations

*   **Civitai API Integration:**
    *   Automatically detects model hashes (e.g., for checkpoints, LoRAs, VAEs) within your image metadata.
    *   Fetches and displays detailed information directly from Civitai, including the model's name, creator, trigger words, and a link to the model page.
    *   Securely stores your Civitai API key using Fernet encryption.
*   **Advanced ComfyUI Workflow Analysis:**
    *   Goes beyond simple display by intelligently analyzing the structure of embedded ComfyUI workflows.
    *   Identifies and extracts key information, including models used, positive/negative text inputs, and seeds, even from highly complex, non-linear graphs.
    *   Utilizes JSONPath for precise and robust data extraction from the workflow's JSON structure.

---

### For Developers & Power Users

*   **Command-Line Interface (CLI):** Provides a powerful CLI for batch processing, allowing you to extract and analyze metadata from entire datasets programmatically.
*   **Robust Logging:** Uses the `rich` library to provide clear, color-coded terminal output for easy debugging and monitoring.
*   **Open Source & Extensible:** The project is open source, with a future-proofed design planned to support a full plugin architecture.