For advanced users we suggest some Quality of life tools here (Keep in mind this will be consistently updated with our biased and unbiased opinions!) :

This section describes how to install and configure Fish shell, a powerful terminal shell that offers enhanced quality-of-life features like syntax highlighting, autocompletion, and more. **This is not a required extension**, but it can significantly improve your terminal experience.
    
<hr>

## Fish Shell

**What is Fish Shell?**

[Fish shell](https://github.com/fish-shell/fish-shell) is a modern, user-friendly command-line shell that provides a more comfortable and efficient terminal environment. It includes helpful features like:

*   Syntax highlighting to make commands easier to read
*   Smart autocompletion for faster typing
*   Tab completion for directories and commands
*   A more intuitive interface
    
<hr>


### **Installation**

Here are the installation instructions for various operating systems:
    
<hr>


#### macOS Installation

Fish can be installed on macOS using several methods:

*   **Homebrew:** (Recommended)
    ```bash
    brew install fish
    ```
*   **MacPorts:**
    ```bash
    sudo port install fish
    ```
*   **Directly from the Fish Shell Website:**
    *   [Download the installer from fishshell.com](https://fishshell.com/)
    *   [Download a standalone app from fishshell.com](https://fishshell.com/)

    **Note:** The minimum supported macOS version is 10.10 "Yosemite."
    
<hr>


#### Linux Installation
    
<hr>


#### Debian/Ubuntu Installation

Packages for Ubuntu are available from the [fish PPA](https://launchpad.net/~fish-shell/+archive/ubuntu/release-3), and can be installed using the following commands:

*   ```bash
    sudo apt-add-repository ppa:fish-shell/release-3
    sudo apt update
    sudo apt install fish
    ```

    
<hr>


#### Fedora/openSUSE/Red Hat/CentOS Installation
Packages for Debian, Fedora, openSUSE, and Red Hat Enterprise Linux/CentOS are available from the [openSUSE Build Service](https://software.opensuse.org/download.html?project=shells%3Afish&package=fish).
    
<hr>


#### Other Linux distributions Installation
Instructions for other distributions may be found at [fishshell.com](https://fishshell.com/).
    
<hr>


#### Windows Installation
    
<hr>



On Windows 10/11, Fish can be installed:

*   **Under WSL (Windows Subsystem for Linux):**  Follow the instructions for the appropriate Linux distribution listed above.

*  **From source:** Follow the instructions on the [fish shell homepage](https://fishshell.com/)

**Note:** Fish (4.0 and onwards) cannot be installed in Cygwin, due to a lack of Rust support.

<hr>