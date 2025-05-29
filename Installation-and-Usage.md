## Installation and Usage

This guide will walk you through cloning the repository, setting up a recommended virtual environment, installing dependencies, and running Dataset-Tools.

---

### Step 1: Open Your Terminal

Begin by opening your preferred terminal or command-line interface. This could be:
*   **Windows:** PowerShell, Command Prompt (cmd)
*   **macOS:** Terminal, zsh, bash
*   **Linux:** bash, zsh, or any other shell you use. 🐣

---

### Step 2: Clone the Repository

Use `git` to clone the Dataset-Tools repository to your local machine:

```bash
git clone https://github.com/Ktiseos-Nyx/Dataset-Tools.git
```

After cloning, navigate into the newly created directory:

```bash
cd Dataset-Tools
```
---

### Step 3: Set Up a Virtual Environment (Recommended)

Using a virtual environment is highly recommended. It isolates the project's dependencies, preventing conflicts with other Python projects or your global Python installation. This keeps your setup clean and manageable.

A. Using Python's built-in venv module:

1. Create the virtual environment (replace <env_name> with your preferred name, e.g., .venv):

```bash
python3 -m venv <env_name>
```

2. Activate the virtual environment:

* Linux/macOS (bash/zsh):

```bash
source <env_name>/bin/activate
```
* Linux/macOS (fish shell):

```bash
source <env_name>/bin/activate.fish
```

* Windows (PowerShell):

```bash
.\<env_name>\Scripts\Activate.ps1
```

* Windows (Command Prompt):

```bash
.\<env_name>\Scripts\Activate.ps1
```

_(Your terminal prompt should change to indicate the active environment.)_

B. Using uv (if you have it installed):

1. Create and activate the virtual environment (this example uses Python 3.12, uv will attempt to find a suitable Python):

```bash
uv venv .venv 
# Example output:
# Using Python 3.12.3
# Creating virtual environment at: .venv
```

2. Activate the environment:

* Linux/macOS (bash/zsh): 

```bash
source .venv/bin/activate
```

* Linux/macOS (fish shell):

```bash
source <env_name>/bin/activate.fish
```

* Windows (PowerShell):

```bash
.\<env_name>\Scripts\Activate.ps1
```

* Windows (Command Prompt):

```bash
.\<env_name>\Scripts\Activate.ps1
```

---

### Step 4: Install Dependencies

---

Once your virtual environment is active (if you chose to use one), install the required Python packages.

* Using pip (standard Python installer):

```bash
pip install .
```

_(This command installs the package in editable mode based on pyproject.toml or setup.py in the current directory.)_

* Using uv:

```bash
uv pip install .
```

---

### Step 4: Run the Application

---

With the dependencies installed, you can now launch Dataset-Tools:

```bash
dataset-tools
```

---

_**You're in!**_

The Dataset-Tools application should now open.

