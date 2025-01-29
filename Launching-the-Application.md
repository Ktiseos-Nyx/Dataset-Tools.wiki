#### 1. Open your terminal shell console of choice.🐣 (ie: ``powershell``, ``cmd``, ``zsh``, ``bash``, etc.)
    
<hr>

#### Advanced: VENV Instructions

It's customary for safety and sanity to use a Virtual environment! Trust me on this one, multiple python installations is always a mess and a half! 

* If you're wanting to use a VENV via main python, you can set one up this way:

```bash
python3 -m venv <env_name>
source <env_name>/bin/activate
pip install .
```
* If you're wanting to use a VENV via main UV, you can set one up this way :

Python 3.12 Example

```bash
uv venv .venv
Using Python 3.12.3
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
```

* If you're wanting to activate it and you have FISH?
```bash
source .venv/bin/activate.fish
```
#### 2. ``git clone`` or download the Dataset-Tools repository from GitHub.

```sh
git clone https://github.com/Ktiseos-Nyx/Dataset-Tools.git
```

    
<hr>



#### 3. Move into Dataset-Tools folder and `pip install`the required dependencies:

```sh
cd Dataset-Tools
pip install .
```

> [!NOTE]
> `uv` users
> ```sh
> cd Dataset-Tools
> uv pip install .
> ```
    
<hr>

#### 4. Run the application with `dataset-tools` command:

```sh
dataset-tools
```
    
<hr>


#### You're in!
    
<hr>

    