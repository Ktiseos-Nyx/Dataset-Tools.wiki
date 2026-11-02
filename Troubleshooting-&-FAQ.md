Having trouble? You're in the right place. This guide covers the most common questions and issues. Please check here for a solution before opening a new issue.

---

## If NextJS Explodes 

Example: If we ship a version that's unstable, and it fails to build: Come to the issues section, yell at us and tell us to fix it. There is no way around that it'd be our fault.

## Other Issues

- Metadata failure: If an image reads one time but say another one doesn't, check and see where your image came from. If you download an image from discord the PNGs strip on exit. 
- Glitchy interface: RAM or CPU issues, we've done our best to make sure this runs even on the smallest of potatoes... but if it's breaking it may be an issue. Check your RAM use in your browser, or if you're On Chrome or a Chromium alternative - hover over and see how much ram the tab is taking, it should only be 100-200 mb maximum, but in the instance of a ram leak it could take up to 1-3gb. This is an EXTREMELY RARE occasion and I've yet to reproduce it causing an issue again since the start of our NextJS journey.
- Fails to load - This depends on your OS, if you used the installer, check if Windows Defender ate it. If you use the portable, check your taskbar.
- Blinded by White: If you're on windows and you HOPE it goes to dark mode because it's your favorite: You're either stuck on day/light mode because OS settings OR you're forced into your OS settings because of Activation. You can easily use the settings button and change to dark mode.  Thank me later.
- Windows Smart Screen - I cannot get away with this even with 99999999 USD -- it's not published on the MS store, so they don't want it, so you'll need to just live with it sorry. 
- I HATE ELECTRON - *blinks* Sorry, not going back to pyqt6 - it's not that the python edition SUCKED, it's that the code behind it was spaghetti, and very difficult to understand even for me.  NextJS at least makes a modicum of sense, maybe not enough I could poke fully back into the code -b ut enough I can explain what's wrong when something goes wrong.  Python has a lot of ML based securities that i don't know how to get around, and Pillow has a large amount of vulnerabilities - and using Sharp via python is like 'WHY'. 


---

> **Note on folder browsing:** "Open folder" (native directory picking) is a **desktop-app (Electron)** feature — browsers don't expose absolute filesystem paths to web pages. Drop-to-detect-folder is a **best-effort server-side search** (`/api/find-file`) that scans the server's filesystem and may find files beyond the common folders or exceed its timeout. The web build is otherwise single-file drag-and-drop. Browser-native folder browsing (via the File System Access API) is in progress — track it in **[issue #220](https://github.com/Ktiseos-Nyx/Dataset-Tools/issues/220)**. This is in progress and we ARE working on this. 

## When metadata fails to parse
1. Check browser console for parser logs.
2. Note the workflow structure (ComfyUI? A1111? Custom nodes?).
3. **File an issue with:**
   * Console error snippet
   * Workflow type + custom nodes used
   * Minimal repro image (if shareable)
