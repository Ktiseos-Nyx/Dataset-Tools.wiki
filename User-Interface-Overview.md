## User Interface Overview

Welcome to Dataset-Tools! The interface is designed for flexibility, allowing you to browse your files and inspect metadata in a way that suits your workflow. Here is a tour of the main components.

---

### The Main Window

The application is organized into a file browsing pane on the left, a detailed viewer on the right, and a set of primary controls at the bottom.

### The Left Pane: Your File Browser

This is a highly customizable area for navigating your files. You can change how your files are displayed by going to **Settings -> Appearance -> File View Mode**.

There are three distinct modes:

1.  **List View (Default):**
    *   A clean, simple, and fast list of filenames.
    *   Ideal for quickly navigating large numbers of files where you don't need a visual preview.

2.  **Thumbnail Grid View:**
    *   A visual grid of image thumbnails.
    *   Perfect for browsing datasets based on what the images look like.
    *   You can customize the size of the thumbnails in the Settings menu.

3.  **Tree View:**
    *   A hierarchical folder and file list, similar to a traditional file explorer.
    *   Allows you to navigate into subdirectories directly from the main window.

Across all modes, you have **"Open Folder," "Refresh,"** and **"Sort Files"** controls to manage the view.

---

### The Right Pane: The Inspector

This is where you see the details of the file you've selected in the browser.

*   **Image Preview:** A large area that displays the currently selected image. If you select a non-image file, a placeholder icon is shown.
*   **Structured Metadata Boxes:** Instead of one block of text, the metadata is intelligently sorted into distinct, collapsible sections:
    *   **Positive Prompt**
    *   **Negative Prompt**
    *   **Generation Details & Metadata** (Shows the detected tool, e.g., A1111 WebUI, Midjourney)
    *   **Parameters** (Shows technical details like CFG scale, aspect ratio, seed, etc.)

---

### The Bottom Action Bar

This is where the main interaction buttons are located.

*   **Copy All:** Copies all the raw metadata from the selected file to your clipboard.
*   **Edit:** Opens a new window allowing you to directly edit the raw metadata text for the selected PNG file. You can make changes and then click "Save."
*   **Settings:** Opens the comprehensive Application Settings window.
*   **Exit:** Closes the application.

---

### The Application Settings Window

This powerful window gives you deep control over the application's look and feel.

*   **Themes Tab:** Browse and apply different theme "packs," including "Material Design," "Unreal Style," and dozens of custom "Ktiseos Nyx's Themes."
*   **Appearance Tab:**
    *   Set a default **Window Size**.
    *   Choose your preferred **File View Mode** (List, Thumbnail, or Tree).
    *   Fine-tune the **Thumbnail Grid Settings**, including preset sizes and a manual slider.
*   **Other Tabs:** Further customize API Keys, System settings, and more.

---

### The Status Bar

At the very bottom-right of the window, you'll find a helpful status bar that tells you the current folder, the total number of files loaded, and the current time.

#### Notice:

I'll be editing this more when i have more brains.