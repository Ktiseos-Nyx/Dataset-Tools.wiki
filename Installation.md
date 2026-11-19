
## Installation

Getting Dataset-Tools up and running is simple. Even more simple than the original python!

### Recommended Method: Desktop binaries

This method installs the application and all its dependencies automatically. **Note you need to use the INSTALLER ONE if you want consistency**

Download the Latest Binary from the releases: https://github.com/Ktiseos-Nyx/Dataset-Tools/releases

Desktop App (Windows)
A standalone .exe lives on the Releases page — no Node.js, no browser, no npm. It bundles Next.js and runs the same metadata engine as the web build, but against any folder on your machine.

**Linux users:** an AppImage (x64) is also on the Releases page — portable, no install step: download, `chmod +x`, run. Modern distros may need `libfuse2` installed (or run it with `--appimage-extract`). **macOS:** there is no Electron build planned — the command-line install below is the supported method.

Versioning is in sync with the codebase as of the 0.96.x releases.


"Windows protected your PC"?
On first launch Windows will probably throw up a SmartScreen warning. That's not malware — it's because the exe isn't signed with a commercial code-signing certificate, which costs a few hundred dollars a year. Same thing every unsigned open-source desktop app deals with.

To run it:

Click More info
Click Run anyway
Two ways to check it yourself before running:

Every release ships a VirusTotal scan link so you can see the file checked against 70+ antivirus engines. The whole app is open source — the source and the build configuration are all here, so you can inspect exactly how the exe is produced.

---


#### **Other methods:**

A portable binary without installation requirements is in the releases for windows and Linux (AppImage). For use via command line, run the following command:

Installation
Requires Node.js 20.9+.

```bash
git clone https://github.com/Ktiseos-Nyx/Dataset-Tools.git
cd Dataset-Tools
npm install
npm run build 
```
*(Package names may differ on other distributions.)*

### 4. Running from Source

After installing the dependencies via the run build command do this! 

```bash
npm start
Open http://localhost:3000.
```

Note CLI is available for all platforms (Windows, macOS, Linux, headless containers — anything Node.js runs on). Binaries: Windows (installer + portable) and Linux (AppImage).

---
