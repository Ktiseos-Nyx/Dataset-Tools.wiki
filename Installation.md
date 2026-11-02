
## Installation

Getting Dataset-Tools up and running is simple. Even more simple than the original python!

### Recommended Method: (Windows Only)

This method installs the application and all its dependencies automatically. **Note you need to use the INSTALLER ONE if you want consistency**

Download the Latest Binary from the releases: https://github.com/Ktiseos-Nyx/Dataset-Tools/releases

Desktop App (Windows)
A standalone .exe lives on the Releases page — no Node.js, no browser, no npm. It bundles Next.js and runs the same metadata engine as the web build, but against any folder on your machine.

A note on versioning: the installer still stamps 0.8.0 even though the codebase is well past that (the tags are at 0.91+) — the package number drifted out of sync during the Electron port and we're squaring it up on the next release. The number in the filename is behind reality, not a feature level.

"Windows protected your PC"?
On first launch Windows will probably throw up a SmartScreen warning. That's not malware — it's because the exe isn't signed with a commercial code-signing certificate, which costs a few hundred dollars a year. Same thing every unsigned open-source desktop app deals with.

To run it:

Click More info
Click Run anyway
Two ways to check it yourself before running:

Every release ships a VirusTotal scan link so you can see the file checked against 70+ antivirus engines. The whole app is open source — the source and the build configuration are all here, so you can inspect exactly how the exe is produced.

---


#### **Other methods:**

A portable binary without installation requirements is in the releases for windows only, *Nix systems are coming!

For use via command line, run the following command:

Installation
Requires Node.js 18+.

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

Note CLI is available for most if not all platforms, but currently binaries are only for Windows, and are working on more systems!

---
