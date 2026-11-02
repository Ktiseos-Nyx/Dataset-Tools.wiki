

Dataset-Tools is a powerful, lightweight, and cross-platform desktop application designed for artists, researchers, and enthusiasts who work with AI-generated image datasets as well as your standard camera images. Its primary goal is to provide a fast and intuitive way to view, analyze, and manage image metadata.

## Current Capabilities

| Feature | Status | Details |
| :--- | :---: | :--- |
| **Metadata Parsing** | ✅ | **95% success rate.** Graph-tracing engine for ComfyUI, field-based detection for A1111/Forge/NovelAI. |
| **Image Viewing** | ✅ | PNG, JPG, JPEG, WebP. Zoom (25-400%), rotation, fit-to-container. |
| **File Browsing** | ✅ | Recursive lazy-loading file tree. Browse any folder on your system. |
| **Drag & Drop** | ✅ | Drop an image to auto-detect its folder and extract metadata. |
| **Thumbnails** | ✅ | Sharp-powered WebP thumbnails with disk cache (`.thumbcache/`). |
| **Sorting** | ✅ | Sort by name, date modified, or file size in both file tree and thumbnail viewport. |
| **Accent Colors** | ✅ | 7 color themes (zinc, red, orange, green, blue, violet, pink) with dark mode support. |
| **WebP Viewing** | ✅ | Viewing works for static and animated WebP files. Metadata extraction is format-dependent. |
| **ComfyUI Workflows** | ✅ | 3-phase extraction + ComfyUI ≥1.26 provenance (cnr_id/aux_id). Node graph tracing, custom node resolution, service detection. |
| **GitHub Lookup** | ✅ | Fallback search for unknown ComfyUI custom nodes via GitHub code search. |
| **Safetensors Metadata** | ✅ | Full metadata extraction for LoRA and model files — rank, alpha, training params, dataset tags. |
| **Metadata Editing** | ✅ | Edit prompts and parameters in PNG files, write changes back to disk. |

### Supported Formats
- **A1111 / Forge** — PNG tEXt chunks, JPEG EXIF
- **ComfyUI** — JSON workflow with node graph resolution
- **NovelAI** — PNG metadata
- **Civitai** — UTF-16-LE JPEG UserComment
- **Standard EXIF/IPTC/XMP** — All image formats
- **Safetensors** — LoRA rank/alpha, training parameters, dataset tags, base model info
- **PNG as JPEG** - Magic Byte Detection.

---

## Tech Stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript 5
- **UI:** shadcn/ui + Radix UI + Base UI, Lucide icons, Tailwind CSS v4 (OKLch color space)
- **Thumbnails:** Sharp (libvips) with WebP disk caching
- **Metadata:** Pure JS parsing — PNG chunks, JPEG EXIF (exif-parser), ComfyUI graph traversal with node provenance
- **Node Resolution:** ComfyUI Node Finder port (extension-node-map registry + GitHub code search fallback)

---
