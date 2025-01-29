#### Installation on Linux (Ubuntu/Debian) Systems

<hr>

This section provides instructions on how to install the necessary tools for PyQt6 on Linux systems that are older..



**If You're on an Older Version of Ubuntu**

If you are using an older version of Ubuntu or Debian than those listed above, you might encounter errors when trying to install PyQt6. If you see errors related to PyQt6, please follow the steps below to install the required Qt6 development libraries.

<hr>

**Installation Steps**

To install the necessary Qt6 development tools, use one of the following methods:

**Method 1 (Recommended):**

1.  **Update your package list:**

    ```bash
    sudo apt update
    ```

2.  **Install Qt6 development tools:**

    ```bash
    sudo apt install qt6-base-dev qt6-tools-dev
    ```

**Method 2 (If Method 1 Fails):**

1.  **Update your package list:**

    ```bash
    sudo apt update
    ```

2.  **Install the default Qt6 packages:**

    ```bash
    sudo apt install qt6-default
    ```
    
<hr>

**Verify Installation**

After installing the Qt6 libraries, you need to check if the `qmake` or `qt6-qmake` command is available on your system. Here's how:

1.  **Check for `qmake` or `qt6-qmake`:**

    Open your terminal and run the following commands one at a time:

    ```bash
    which qmake
    ```
    or

    ```bash
    which qt6-qmake
    ```

2.  **If `qmake` or `qt6-qmake` is NOT found:** This means that you have not installed `qmake` yet and should run the `sudo apt install` commands above.

3.  **If `qmake` or `qt6-qmake` is found:** This means that the tool is installed, but is not currently in your path. You can add it to your path by using the following command:

    ```bash
    export PATH="/usr/lib/qt6/bin:$PATH"
    ```

    **Important:** You might need to change `/usr/lib/qt6/bin` to the actual location of `qmake` or `qt6-qmake` on your system (returned from the `which` command).

**Note**: Please copy and paste each command individually and execute them one by one.

Then, you can install the package using pip within a virtual environment:

```bash
      python3 -m venv <env_name>
      source <env_name>/bin/activate
      pip install .
```
