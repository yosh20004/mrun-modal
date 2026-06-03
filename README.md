# mrun

Minimal Modal runner for ordinary Python commands.

Each workspace owns its own `mrun.toml`. The tool reads that TOML, generates a
small runtime Modal adapter in `/tmp`, and calls `modal run` with the command
after `--`.

## Install

From a GitHub repository:

```bash
python -m pip install "mrun-modal @ git+https://github.com/<user>/<repo>.git"
```

In `requirements.txt`:

```text
mrun-modal @ git+https://github.com/<user>/<repo>.git
```

Requires Python 3.11 or newer and the `modal` Python package.

## Usage

```bash
mrun smoke
mrun -- python examples/blackwell/tutorial_tma/tma_v0.py --M 512 --N 128
mrun --gpu H100 -- python train.py
```

Minimal recipe:

```toml
default = "cuda"

[profile.cuda]
app = "mrun-cuda-dev"
image = "nvidia/cuda:13.1.0-devel-ubuntu22.04"
python = "3.12"
gpu = "H100"
volume = "mrun-cuda-cache"
apt = ["build-essential", "git"]
pip = ["numpy"]

[profile.cuda.env]
CUDA_CACHE_PATH = "/cache/cuda"
XDG_CACHE_HOME = "/cache/xdg"
```

`mrun smoke` and `--print-config` redact sensitive-looking environment values by
default. Pass `--show-secrets` only when you explicitly need the raw values.
Avoid committing a recipe that contains tokens, passwords, or private service
credentials.
