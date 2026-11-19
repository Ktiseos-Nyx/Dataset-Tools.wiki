Having trouble? You're in the right place. This guide covers the most common questions and issues. Please check here for a solution before opening a new issue.

---

> **Note on folder browsing:** The desktop app uses a native folder picker. The web build now uses **browser-native folder access** (File System Access API — Chrome/Edge recommended) for images and safetensors, with object-URL thumbnails and upload-flow metadata parsing. Still in progress: subfolder navigation inside picked folders and remembering the folder between visits — track it in **[issue #220](https://github.com/Ktiseos-Nyx/Dataset-Tools/issues/220)**. Other browsers fall back to drag-and-drop / file picker.

## When metadata fails to parse
1. Check browser console for parser logs.
2. Note the workflow structure (ComfyUI? A1111? Custom nodes?).
3. **File an issue with:**
   * Console error snippet
   * Workflow type + custom nodes used
   * Minimal repro image (if shareable)
