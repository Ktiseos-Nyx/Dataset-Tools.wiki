# Dataset-Tools: A Simple Viewer for EXIF and AI Metadata

Welcome to the Dataset-Tools wiki! this is where we're hoping to explain more advanced features and roadmaps! 
Things are still a little in development so let's get going!


[![GitHub](https://img.shields.io/badge/GitHub-View%20on%20GitHub-181717?logo=github&style=for-the-badge)](https://github.com/Ktiseos-Nyx) ![Build Status](https://img.shields.io/badge/build-passing-brightgreen) [![PyTest](https://github.com/Ktiseos-Nyx/Dataset-Tools/actions/workflows/pytest.yml/badge.svg)](https://github.com/Ktiseos-Nyx/Dataset-Tools/actions/workflows/pytest.yml) ![CC0 1.0 License](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg) [![Discord](https://img.shields.io/discord/1024442483750490222?logo=discord&style=for-the-badge&color=5865F2)](https://discord.gg/5t2kYxt7An) [![Twitch](https://img.shields.io/badge/Twitch-Follow%20on%20Twitch-9146FF?logo=twitch&style=for-the-badge)](https://twitch.tv/duskfallcrew) 

## About 


Dataset-Tools is a desktop application designed to help users browse and manage their image and text datasets, particularly those used with AI art generation tools like Stable Diffusion. Developed using PyQt6, it provides a simple and intuitive graphical interface for browsing images, viewing metadata, and examining associated text prompts. As of recently this has also extended it's use case to reading metadata from LoRa safetensor file formats, as well as reading metadata from sites such as [Civitai](https://civitai.com/). This project is inspired by tools within the AI art community (☮️[receyuki](https://github.com/receyuki/stable-diffusion-prompt-reader)🤍) and aims to empower users in improving their dataset curation workflow. If you're interested in getting involved, feel free to fork and contribute!

<hr>

https://github.com/user-attachments/assets/f8b4187b-2603-4bae-aa4a-dc3f621b5696

<hr>

## How this Differs from Other Tools:

Unlike other metadata readers, this tool is designed to be fully up-to-date with Python 3.12 and above, while maintaining compatibility with Python 3.10. It extends beyond basic image metadata, offering robust support for `safetensors` files commonly used in models and checkpoints across diverse AI platforms like Stable Diffusion, Aura, and Flux. Furthermore, it incorporates specific readers for ComfyUI and Automatic1111 EXIF data, as well as non-AI related metadata, and we are working to improve user customizability with more color themes. Our aim is to provide a simple, user-friendly tool that is easily verifiable for accuracy and ease of use.
