
<div align="center">

 <h1>Dataset Tools: An AI Metadata Viewer</h1>
     
[![Dependency review](https://github.com/Ktiseos-Nyx/Dataset-Tools/actions/workflows/dependency-review.yml/badge.svg)](https://github.com/Ktiseos-Nyx/Dataset-Tools/actions/workflows/dependency-review.yml) [![CodeQL](https://github.com/Ktiseos-Nyx/Dataset-Tools/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/Ktiseos-Nyx/Dataset-Tools/actions/workflows/github-code-scanning/codeql) ![Build Status](https://img.shields.io/badge/build-passing-brightgreen) 

<hr>

[English Readme](https://github.com/Ktiseos-Nyx/Dataset-Tools/blob/main/README.md) [Wiki](https://github.com/Ktiseos-Nyx/Dataset-Tools/wiki) [Discussions](https://github.com/Ktiseos-Nyx/Dataset-Tools/discussions) [Notices](https://github.com/Ktiseos-Nyx/Dataset-Tools/blob/main/NOTICE.md) [License](https://github.com/Ktiseos-Nyx/Dataset-Tools/blob/main/LICENSE) 

</div>
Welcome to the Dataset-Tools wiki! This is where we're hoping to explain more advanced features and roadmaps!
Things are still a little in development so let's get going!

<hr>


## Example Images

| Screenshot 1: Light Green Theme | Screenshot 2: Options Display (Light Green) | Screenshot 3: Theme (Dark Teal) Choosing |
| :-----------------------------: | :------------------------------: | :--------------------------: |
| <img src=".github/Github Screenshots/Screenshot 2025-05-26 at 19.44.11.png" alt="Light Green Theme" width="250"> | <img src=".github/Github Screenshots/Screenshot 2025-05-26 at 19.43.39.png" alt="Options Display (Light Green)" width="250"> | <img src=".github/Github Screenshots/Screenshot 2025-05-26 at 19.43.31.png" alt="Theme (Dark Teal) Choosing" width="250"> |
| Screenshot 4: Screen Sizes | Screenshot 5: Civitai Metadata | |
| <img src=".github/Github Screenshots/Screenshot 2025-05-26 at 19.43.21.png" alt="Screen Sizes" width="250"> | <img src=".github/Github Screenshots/Screenshot 2025-05-26 at 19.43.10.png" alt="Civitai Metadata" width="250"> |

<hr>

## About

Dataset-Tools: A Simple Viewer for EXIF and AI Metadata!

This is a desktop application designed to help users browse and manage their image and text datasets, particularly those used with AI art generation tools like Stable Diffusion. Developed using PyQt6, it provides a simple and intuitive graphical interface for browsing images, viewing metadata, and examining associated text prompts. As of recently this has also extended its use case to reading metadata from LoRa safetensor file formats, as well as reading metadata from sites such as [Civitai](https://civitai.com/). This project is inspired by and utilizes components from tools within the AI art community (☮️[receyuki/stable-diffusion-prompt-reader](https://github.com/receyuki/stable-diffusion-prompt-reader)🤍) and aims to empower users in improving their dataset curation workflow. If you're interested in getting involved, feel free to fork and contribute!

<hr>

## Key Features

*   **Graphical User Interface (GUI):** Built with PyQt6 for a modern and cross-platform experience.
*   **Drag and Drop:** Easily drag and drop files and folders into the application.
*   **Resizeable Interface:** Easily stretch the interface like goo!
*   **Image Previews:** Quickly view images in a dedicated preview area.
*   **Extensive Metadata Extraction:**
    *   Extract and display relevant metadata from PNG image files, especially those generated from Stable Diffusion.
    *   Support for `safetensors` files (currently LoRA, not Embeddings).
    *   Support for various AI platform metadata including:
        *   ComfyUI
        *   Civitai (ComfyUI & A1111 formats)
        *   Ruined Focus
        *   Other UI/UXs
    *   GGUF file metadata support.
    *   Support beyond SDXL base models, including Flux, Aura, SD3 and more to come!
*   **Text Viewing:** Display the content of text files.
*   **Clear Layout:** A simple and intuitive layout, with list view on the left, and preview on the right.


