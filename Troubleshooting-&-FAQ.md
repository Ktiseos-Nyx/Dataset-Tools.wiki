Having trouble? You're in the right place. This guide covers the most common questions and issues. Please check here for a solution before opening a new issue.

---

> **Note on folder browsing:** "Open folder" (native directory picking) is a **desktop-app (Electron)** feature — browsers don't expose absolute filesystem paths to web pages. Drop-to-detect-folder is a **best-effort server-side search** (`/api/find-file`) that scans the server's filesystem and may find files beyond the common folders or exceed its timeout. The web build is otherwise single-file drag-and-drop. Browser-native folder browsing (via the File System Access API) is in progress — track it in **[issue #220](https://github.com/Ktiseos-Nyx/Dataset-Tools/issues/220)**. This is in progress and we ARE working on this. 

## When metadata fails to parse
1. Check browser console for parser logs.
2. Note the workflow structure (ComfyUI? A1111? Custom nodes?).
3. **File an issue with:**
   * Console error snippet
   * Workflow type + custom nodes used
   * Minimal repro image (if shareable)
