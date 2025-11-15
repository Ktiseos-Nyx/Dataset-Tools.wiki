## Troubleshooting & FAQ

Having trouble? You're in the right place. This guide covers the most common questions and issues. Please check here for a solution before opening a new issue.

---

### First Steps

For many common issues, one of these simple steps will resolve it:

1.  **Restart the Application:** Close Dataset-Tools completely and open it again.
2.  **Update to the Latest Version:** If you are running from source, make sure you have the latest `main` branch. If you installed via `pip`, make sure you have the latest version.

---

### Installation Problems

**Q: On Linux, my installation is failing with errors about PyQt6 or `qmake`.**
A: This is a common issue on some Linux systems where a required development library is missing. We have a detailed, step-by-step guide for this exact problem.
*   **Solution:** Please follow the **[Troubleshooting PyQt6 Build Issues on Linux](link-to-your-pyqt6-troubleshooting-page)** guide.

**Q: I installed the tool, but the `dataset-tools` command isn't found.**
A: This almost always means the command is not in your system's `PATH`.
*   **Solution (for Developers):** Make sure your Python **virtual environment is activated**. Activating the environment automatically adds the correct directory to your `PATH`. If it's active and still not found, try reinstalling the package within the active environment.

**Q: I'm having trouble with `git clone`.**
A: Make sure Git is installed correctly on your system. The correct repository URL is `https://github.com/Ktiseos-Nyx/Dataset-Tools.git`.

---

### Common Problems & Usage

**Q: I opened a folder, but no files are listed.**
A: Check the following:
1.  **Correct File Types:** Make sure the folder contains supported files. See our **[Supported File Formats](link-to-your-supported-formats-page)** page for a full list.
2.  **Permissions:** Ensure the application has permission to read the contents of the folder.
3.  **Subfolders:** The tool scans the selected folder but does **not** currently search for files in subfolders.

**Q: The metadata panel is empty or incomplete for my image.**
A: This usually happens for one of two reasons:
1.  **Unsupported Format:** The metadata was saved by a tool that uses a format we don't parse yet. Our support is strongest for images from the A1111 WebUI, ComfyUI, and other popular Stable Diffusion tools.
2.  **No Metadata:** The image file may not contain any embedded metadata.

**Q: The application window is too big/small or elements look blurry.**
A: This can be related to display scaling.
*   **Solution:** Try switching themes in the **Settings** menu. If that doesn't work, try adjusting the display scaling settings in your operating system (e.g., setting it to 100%).

**Q: The app is slow when opening a folder with thousands of files.**
A: Performance is something we are always working to improve. Opening a directory with a very large number of files can take time, especially on slower hard drives.
*   **Workaround:** For now, we recommend working with smaller, more focused datasets or subfolders when possible.

**Q: How do I reset the application's settings?**
A: You can reset the settings by deleting the configuration folder. **Make sure the application is closed first.**
*   **Windows:** `C:\Users\<YourUsername>\AppData\Local\Ktiseos-Nyx`
*   **macOS:** `~/Library/Application Support/Ktiseos-Nyx`
*   **Linux:** `~/.config/Ktiseos-Nyx`

---

### Feature Questions

**Q: Can I edit image metadata in this tool?**
A: **Yes, but with important limitations.**
*   You can currently only edit metadata for **PNG files**.
*   Editing is focused on the text chunks used by popular generators (A1111, ComfyUI).
*   We do **not** yet support editing general-purpose XMP or EXIF data.

**Q: How does the drag-and-drop feature work?**
A: If you drag a single image file from your file explorer onto the main window, the application will open the **folder** containing that image.

**Q: Does the tool automatically associate text files with images?**
A: No. The tool can view the contents of `.txt` and `.json` files, but you must select the file itself. It does not automatically link `image.txt` to `image.png`.

---

### Still Need Help?

If your question wasn't answered here, please:
1.  Check the **[GitHub Issues](https://github.com/Ktiseos-Nyx/Dataset-Tools/issues)** to see if your problem has already been reported.
2.  Join our **[Discord Server](https://discord.gg/5t2kYxt7An)** to ask the community for help.
3.  If it's a new bug, please **[create a new issue](https://github.com/Ktiseos-Nyx/Dataset-Tools/issues/new/choose)** with as much detail as possible.