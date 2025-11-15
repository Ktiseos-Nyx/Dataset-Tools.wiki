
## Troubleshooting: PyQt6 Build Issues on Linux

**Audience:** This guide is for developers using Linux, especially older or non-standard distributions, who encounter errors while installing dependencies from the source code.

Consult this guide if `pip` or `uv` fails during the installation step with errors mentioning `PyQt6` could not be built, or that `qmake` or other Qt6 development tools are missing.

---

### Background

When you install dependencies using `pip install -r requirements.txt`, `pip` tries to download a pre-built version (a "wheel") of PyQt6. If one isn't available for your specific Linux version and architecture, `pip` will attempt to build it from source. This process requires the Qt6 development libraries and tools to be installed on your system. If they are missing, the installation will fail.

---

### Step 1: Install System-Level Qt6 Development Packages

Before retrying the installation, you need to provide the necessary tools for your system.

For **Debian/Ubuntu-based systems**, open your terminal and run the following:

1.  **Refresh your package list:**
    ```bash
    sudo apt update
    ```2.  **Install the Qt6 development tools:**
    ```bash
    sudo apt install qt6-base-dev qt6-tools-dev
    ```
    *Note: If these specific packages aren't found, you can try `sudo apt install qt6-default` as an alternative, though the command above is preferred.*

For other distributions (e.g., Fedora, Arch), use your native package manager (`dnf`, `pacman`, etc.) to search for and install the equivalent Qt6 development packages.

### Step 2: Retry the Python Dependency Installation

Once the system packages are installed, return to your project directory with your virtual environment activated, and try the installation again:

*   **Using `uv`:**
    ```bash
    uv pip install -r requirements.txt
    ```
*   **Using `pip`:**
    ```bash
    pip install -r requirements.txt
    ```

This should now succeed, as `pip` can find the system tools it needs to build PyQt6.

### Step 3: Advanced Troubleshooting for `qmake`

If the installation still fails with errors mentioning that `qmake` or `qt6-qmake` cannot be found, it means the tool was installed in a location that isn't in your system's `PATH`.

1.  **Find where `qmake` was installed:**
    ```bash
    which qt6-qmake
    ```
    This will likely return a path, for example: `/usr/lib/qt6/bin/qt6-qmake`. If it returns nothing, the packages from Step 1 did not install correctly.

2.  **Temporarily add its location to your `PATH`:**
    Take the directory from the previous command and add it to the `PATH` for your current terminal session. For example, if the path was `/usr/lib/qt6/bin/qt6-qmake`, the directory is `/usr/lib/qt6/bin`.

    ```bash
    export PATH="/usr/lib/qt6/bin:$PATH"
    ```
    *(Remember to replace the path with the actual one from your system.)*

3.  **Retry the installation (again) in the same terminal.** With the `PATH` updated, `pip` should now be able to find `qmake` and complete the build.

---

If you continue to have issues after following these steps, please [open an issue on our GitHub repository](https://github.com/Ktiseos-Nyx/Dataset-Tools/issues), and provide details about your Linux distribution and the error messages you received.