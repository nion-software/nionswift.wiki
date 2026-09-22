Use this guide to set up a Nion Swift development environment: clone the open-source repositories, create an isolated Python 3.14 environment, install packages in editable mode, and run/debug from PyCharm or VS Code.

## Checklist

- [ ] Install prerequisites (Git, Python environment tool, IDE)
- [ ] Clone the Nion Swift ecosystem repositories
- [ ] Create and activate an isolated Python 3.14 environment
- [ ] Install packages in editable mode
- [ ] Verify command-line launch
- [ ] Configure PyCharm or VS Code run/debug
- [ ] (Optional) run type checks and tests

## Nion Swift Library Structure

The Nion Swift project includes these core libraries:

- [`nionswift`](https://github.com/nion-software/nionswift/) - the main application
- [`nionutils`](https://github.com/nion-software/nionutils/) - shared utilities
- [`niondata`](https://github.com/nion-software/niondata/) - data algorithms
- [`nionui`](https://github.com/nion-software/nionui/) - Pythonic UI API
- [`nionswift-io`](https://github.com/nion-software/nionswift-io/) - import/export handlers
- [`nionswift-instrumentation-kit`](https://github.com/nion-software/nionswift-instrumentation-kit/) - acquisition UI and algorithms
- [`nionswift-tool`](https://github.com/nion-software/nionswift-tool) - recommended native launcher package

## Namespaces and Packages

The `nionswift` ecosystem uses these namespaces:

- `nion.utils` from [`nionutils`](https://github.com/nion-software/nionutils/)
- `nion.ui` from [`nionui`](https://github.com/nion-software/nionui/)
- `nion.data` from [`niondata`](https://github.com/nion-software/niondata/)
- `nion.swift.model` from [`nionswift`](https://github.com/nion-software/nionswift/) for non-UI model code
- `nion.swift` from [`nionswift`](https://github.com/nion-software/nionswift/) for UI/application code

## How Nion Swift Launches

Nion Swift is a Python application that runs inside a launcher. Different launchers are useful for
different development tasks.

- [`nionswift-tool`](https://github.com/nion-software/nionswift-tool) is the recommended launcher
  for normal use. It is a native launcher with high-performance display support.
- [`nionui-tool`](https://github.com/nion-software/nionui-tool) is the underlying launcher on
  which `nionswift-tool` is based. Use it when developing the launcher itself.
- `PySide6` provides a pure Python/Qt launch path. It is generally slower than `nionswift-tool`,
  but it is useful for Python debugging and for UI development work.

In practice, there are two main development launch modes:

- Use `nionswift-tool` for normal editing and interactive testing.
- Use the Qt (`PySide6`) launch mode when you need Python-level debugger support.

The command lines for these launch modes are listed in the launch section below.

## Prerequisites

Install the following before you begin:

- Git
- Python 3.14-capable environment tooling: one of `venv`, `uv`, or `conda` (Miniforge recommended)
- One IDE: PyCharm or VS Code

Platform notes:

- Windows: install [Visual C++ Redistributables](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
- Linux: if using `nionswift-tool`/`nionui-tool`, ensure required Qt runtime packages are installed for your distribution

## 1) Clone the Ecosystem Repositories

Choose a working directory and clone the repositories.

### Core repositories

```bash
git clone https://github.com/nion-software/nionutils.git
git clone https://github.com/nion-software/niondata.git
git clone https://github.com/nion-software/nionui.git
git clone https://github.com/nion-software/nionswift.git
git clone https://github.com/nion-software/nionswift-io.git
git clone https://github.com/nion-software/nionswift-instrumentation-kit.git
git clone https://github.com/nion-software/nionswift-video-capture.git
git clone https://github.com/nion-software/eels-analysis.git nionswift-eels-analysis
git clone https://github.com/nion-software/experimental.git nionswift-experimental
```

### Optional repository

```bash
git clone https://github.com/nion-software/nionswift-usim.git
```

## 2) Create an Isolated Python 3.14 Environment

Choose one environment option.

### Option A: `venv` + `python -m pip`

#### macOS / Linux

```bash
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

#### Windows (PowerShell)

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

### Option B: `uv`

Install `uv` using your platform package manager (for example Homebrew or winget), then:

#### macOS / Linux

```bash
uv venv --python 3.14 .venv
source .venv/bin/activate
```

#### Windows (PowerShell)

```powershell
uv venv --python 3.14 .venv
.\.venv\Scripts\Activate.ps1
```

### Option C: `conda` (use `pip` for package installs)

```bash
conda create -n nionswift-dev python=3.14
conda activate nionswift-dev
python -m pip install --upgrade pip
```

## 3) Install Packages in Editable Mode

Run these commands from the parent directory that contains the cloned repositories.

### Install external dependencies

Install the external dependencies listed in the repository `pyproject.toml` and
`test-requirements.txt` files before installing the local packages in editable mode.

#### `venv` / `conda`

```bash
python -m pip install numpy scipy tzlocal h5py imageio pillow pytz tifffile types-pytz types-tzlocal
```

#### `uv`

```bash
uv pip install numpy scipy tzlocal h5py imageio pillow pytz tifffile types-pytz types-tzlocal
```

### Install local packages in editable mode

#### `venv` / `conda`

```bash
python -m pip install --no-deps --editable nionutils --config-settings editable_mode=compat
python -m pip install --no-deps --editable niondata --config-settings editable_mode=compat
python -m pip install --no-deps --editable nionui --config-settings editable_mode=compat
python -m pip install --no-deps --editable nionswift --config-settings editable_mode=compat
python -m pip install --no-deps --editable nionswift-io --config-settings editable_mode=compat
python -m pip install --no-deps --editable nionswift-instrumentation-kit --config-settings editable_mode=compat
python -m pip install --no-deps --editable nionswift-video-capture --config-settings editable_mode=compat
python -m pip install --no-deps --editable nionswift-eels-analysis --config-settings editable_mode=compat
python -m pip install --no-deps --editable nionswift-experimental --config-settings editable_mode=compat
```

#### `uv`

```bash
uv pip install --no-deps --editable nionutils
uv pip install --no-deps --editable niondata
uv pip install --no-deps --editable nionui
uv pip install --no-deps --editable nionswift
uv pip install --no-deps --editable nionswift-io
uv pip install --no-deps --editable nionswift-instrumentation-kit
uv pip install --no-deps --editable nionswift-video-capture
uv pip install --no-deps --editable nionswift-eels-analysis
uv pip install --no-deps --editable nionswift-experimental
```

### Optional: microscope simulator

#### `venv` / `conda`

```bash
python -m pip install --no-deps --editable nionswift-usim --config-settings editable_mode=compat
```

#### `uv`

```bash
uv pip install --no-deps --editable nionswift-usim
```

### Install launcher package from PyPI

Use `nionswift-tool` as the recommended runtime launcher package.

#### `venv` / `conda`

```bash
python -m pip install nionswift-tool
```

#### `uv`

```bash
uv pip install nionswift-tool
```

## 4) Launch Nion Swift

### Recommended launcher (`nionswift-tool`)

```bash
nionswift
python -m nionswift --ui tool --no-fallback
```

### Alternate launcher (`nionui-tool`)

```bash
nionui nionui_app.nionswift
python -m nionui --ui tool --no-fallback nionswift
```

### Python Qt fallback (useful for debugging)

```bash
python -m nionswift --ui qt --no-fallback
python -m nionui --ui qt --no-fallback nionswift
```

## 5) Configure IDE Run/Debug

### PyCharm

1. Open the parent folder containing all cloned repositories.
2. Set the interpreter to your active environment (`.venv` or `nionswift-dev`).
3. Add a Python run configuration:
   - Module name: `nionswift`
   - Parameters: `--ui tool --no-fallback`
4. Run once from the terminal to confirm environment activation and launch behavior.

### PyCharm Debug Mode

For Python-level debugging of UI flow, run in Qt mode:

- Module name: `nionswift`
- Parameters: `--ui qt --no-fallback`

Install PySide6 first if needed:

```bash
python -m pip install pyside6
```

If you use `uv`:

```bash
uv pip install pyside6
```

### VS Code

1. Open the parent folder containing all cloned repositories.
2. Select your environment interpreter from Command Palette (`Python: Select Interpreter`).
3. Reuse or adapt the launch configs in the `nionswift/.vscode` folder.
4. Use module launch equivalent to:

```bash
python -m nionswift --ui tool --no-fallback
```

## 6) Update Workflow

Update all repositories, then reinstall editable packages only when needed.

### Update all repos (macOS / Linux)

```bash
for repo in nionutils niondata nionui nionswift nionswift-io nionswift-instrumentation-kit nionswift-video-capture nionswift-eels-analysis nionswift-experimental; do
  (cd "$repo" && git pull --ff-only origin master)
done
```

### Update all repos (Windows PowerShell)

```powershell
$repos = @(
  "nionutils",
  "niondata",
  "nionui",
  "nionswift",
  "nionswift-io",
  "nionswift-instrumentation-kit",
  "nionswift-video-capture",
  "nionswift-eels-analysis",
  "nionswift-experimental"
)

foreach ($repo in $repos) {
  Push-Location $repo
  git pull --ff-only origin master
  Pop-Location
}
```

### Refresh environment packages

#### `venv` / `conda`

```bash
python -m pip install --upgrade pip
python -m pip install --upgrade nionswift-tool
```

#### `uv`

```bash
uv pip install --upgrade nionswift-tool
```

## 7) Type Checking

Run strict `mypy` checks from each target repository root.

### Install `mypy`

#### `venv` / `conda`

```bash
python -m pip install mypy
```

#### `uv`

```bash
uv pip install mypy
```

### Run

```bash
mypy
```

For package-specific CI commands, inspect each repository's `.github/workflows/python-package.yml`.

## 8) Tests

Test each package from its own repository directory with `pytest`.

Install `pytest` in your active environment if needed:

```bash
python -m pip install pytest
```

If you use `uv`:

```bash
uv pip install pytest
```

Run tests for one package:

```bash
cd nionswift
pytest
```

Run tests for multiple packages (macOS / Linux):

```bash
for repo in nionutils niondata nionui nionswift nionswift-io nionswift-instrumentation-kit nionswift-video-capture nionswift-eels-analysis nionswift-experimental; do
  (cd "$repo" && pytest)
done
```

In PyCharm or VS Code, configure test runs as `pytest` and set the package directory as the working directory.

## 9) Uninstall / Cleanup

### `venv` / `uv`

#### macOS / Linux

```bash
rm -rf .venv
```

#### Windows (PowerShell)

```powershell
Remove-Item -Recurse -Force .venv
```

### `conda`

```bash
conda remove -n nionswift-dev --all
```
