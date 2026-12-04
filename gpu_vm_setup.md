# Run the notebooks on a GPU VM

You rent a GPU VM, run Jupyter on it, and open the notebooks from your laptop in a browser or VS Code through an SSH tunnel. The code runs on the VM's GPU.

- `[local]`: your laptop (on Windows: a WSL terminal)
- `[VM]`: the shell on the VM after `ssh`
- `<user>@<ip>`: the VM's username and public IP, shown in your cloud provider's console

## 1. Rent the VM

- **GPU**: NVIDIA H100 80 GB is what the notebooks were written for. A100 80 GB also works. If a notebook has a "How to run" cell, check it for the GPU it needs, its run time and its downloads.
- **Image**: Ubuntu 24.04 with NVIDIA drivers preinstalled. It comes with Python 3.12.
- **Disk**: 200 GB or more. One notebook alone can download up to ~70 GB of model weights.
- **Access**: a public IP and your SSH public key. If you don't have a key yet, create one on your laptop with `ssh-keygen -t ed25519`, then paste the contents of `~/.ssh/id_ed25519.pub` into the console. Only share the `.pub` file, never the private key.

GPU VMs are billed per hour while they run.

## 2. Set up the VM (once)

```bash
# [local]
ssh <user>@<ip>
```

```bash
# [VM]
nvidia-smi                                    # GPU visible
python3 --version                             # must be >= 3.12
sudo apt update && sudo apt install -y git tmux python3-venv

git clone https://github.com/XomniaAI/llm_inference_sessions.git ~/llm
cd ~/llm
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python -m ipykernel install --user --name=llm-sessions --display-name "LLM Sessions"
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"   # expect True + GPU name
```

If you have no sudo, or Python is older than 3.12, use uv instead of venv and pip:

```bash
# [VM]
curl -LsSf https://astral.sh/uv/install.sh | sh && source ~/.local/bin/env
cd ~/llm && uv venv --python 3.12 .venv && source .venv/bin/activate
uv pip install -r requirements.txt
python -m ipykernel install --user --name=llm-sessions --display-name "LLM Sessions"
```

Optional: log in to Hugging Face. This gives faster downloads and is required for gated models such as Llama 3.1. For a gated model, accept its license on huggingface.co first.

```bash
# [VM], venv active
hf auth login
```

Some notebooks need their own environment, for example `speculative_decoding_eagle.ipynb`, which uses vLLM. The "How to run" cell of those notebooks has the commands.

## 3. Start Jupyter (every session)

```bash
# [VM]
tmux new -A -s jupyter                        # keeps Jupyter running if ssh drops
source ~/llm/.venv/bin/activate               # tmux opens a new shell, so activate here
cd ~/llm
jupyter notebook --no-browser --port 8888 --ServerApp.port_retries=0
```

Copy the token from the `http://localhost:8888/tree?token=...` line. Press `Ctrl-b`, then `d`, to detach: Jupyter keeps running. To get back to it, run `tmux attach -t jupyter`. If you lose the URL, run `jupyter server list` with the venv active.

## 4. Open the tunnel (new local terminal, keep it open)

```bash
# [local], not in the VM shell
ssh -N -L 8888:localhost:8888 <user>@<ip>
```

If it prints nothing and doesn't return to the prompt, the tunnel is up. To check it from another local terminal (expect `302` or `200`):

```bash
# [local]
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8888
```

## 5. Open a notebook

- **Browser**: open `http://localhost:8888/tree?token=<token>`, open a notebook, and pick the kernel "LLM Sessions".
- **VS Code**: clone the repo on your laptop as well and open the notebook. In the kernel picker (top right), choose **Select Another Kernel... > Existing Jupyter Server...**, paste `http://localhost:8888/?token=<token>`, then choose **LLM Sessions**. Outputs are saved in your local file.

Check that you're on the VM's GPU: `import torch; torch.cuda.get_device_name(0)`.

Output produced while your connection is down is lost. For long runs, execute the notebook on the VM in a tmux session with the venv active, then copy the result back:

```bash
# [VM]
cd ~/llm && jupyter nbconvert --to notebook --execute --allow-errors \
  --ExecutePreprocessor.timeout=-1 --output inference_speedups_gpu.ipynb notebooks/inference_speedups.ipynb
# [local]
scp <user>@<ip>:~/llm/notebooks/inference_speedups_gpu.ipynb .
```

## 6. Stop the VM

Stop or delete the VM in the console when you're done. Stopping ends GPU billing. The disk is usually billed until you delete it.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Permission denied (publickey)` | Wrong username, or the public key on the VM doesn't match your private key |
| `ECONNREFUSED 127.0.0.1` in VS Code, or `curl` prints `000` | The tunnel isn't running, or it was started on the VM. Run step 4 in a local terminal |
| Tunnel prints `bind ... Address already in use` | Port 8888 is taken on your laptop. Use `-L 8889:localhost:8888` and port 8889 in the URL |
| Tunnel prints `channel ... open failed` | Jupyter on the VM has stopped. Repeat step 3 |
| Jupyter says `port 8888 is already in use` | A leftover server: `jupyter server list`, then `jupyter server stop 8888` |
| `jupyter: command not found` | The venv isn't active: `source ~/llm/.venv/bin/activate` |
| "LLM Sessions" isn't listed, or `cuda.is_available()` is `False` | Run the `ipykernel install` line with the venv active, then pick "LLM Sessions" |
