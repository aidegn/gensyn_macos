## 🍎 Installation Guide for Gensyn rl-swarm on MacOS with Apple Silicon

**Project:** [https://github.com/gensyn-ai/rl-swarm](https://github.com/gensyn-ai/rl-swarm)  
**Requirements:** Python >=3.10,<=3.13 (Python 3.12.11 recommended)

---

## ADVANTAGES OF MAC WITH APPLE SILICON FOR MACHINE LEARNING

Macs based on Apple Silicon processors (M1, M2, M3 and M4) feature a unique architecture with **Unified Memory** that combines CPU and GPU memory into a single address space. This allows:

- ✅ Run machine learning models locally with high performance
- ✅ Use all available RAM for model training
- ✅ Avoid copying data between CPU and GPU, significantly speeding up work
- ✅ Efficiently work with large models even without a dedicated graphics card
- ✅ Get excellent performance for both training and inference

Thanks to Unified Memory, Macs with Apple Silicon can compete with systems based on NVIDIA GPUs for machine learning work, especially for medium-sized models that fit into available RAM.

Unlike Windows, Mac has its own full-featured terminal (based on Unix/Linux), which allows efficient work as on professional Linux systems. This means:

- Native support for all standard Unix commands and tools
- Ability to use powerful command-line tools (tmux, vim, git, etc.)
- Full compatibility with Linux environments and scripts
- Convenient work with package managers (Homebrew, pip, etc.)
- Professional development environment without the need for emulation or virtualization

This makes Mac an ideal platform for developing and running machine learning projects, especially those originally designed for Linux environments.

---

## 1. CHECK CURRENT PYTHON VERSION

```bash
python3 --version
```

If the version is not 3.12.11, proceed to the next step.

---

## 2. INSTALL PYTHON 3.12.11 VIA HOMEBREW

First, check if Homebrew is installed:

```bash
brew --version
```

If Homebrew is not installed, install it:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After installing Homebrew, add it to PATH (if needed):

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Verify the installation:

```bash
brew --version
```

Now install Python 3.12.11:

```bash
brew install python@3.12
```

Verify the installation:

```bash
python3.12 --version
```

If the `python3.12` command is not found, use the full path:

```bash
/opt/homebrew/bin/python3.12 --version
```

---

## 3. SWITCH TO THE CORRECT PYTHON VERSION

If the system `python3` points to a different version, use `python3.12` directly:

```bash
python3.12 --version
```

Or add to PATH (optional, for convenience):

```bash
echo 'export PATH="/opt/homebrew/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Verify:

```bash
python3.12 --version
```

---

## 4. CREATE WORKING DIRECTORY AND CLONE PROJECT

```bash
cd ~
git clone https://github.com/gensyn-ai/rl-swarm.git rl-swarm
cd rl-swarm
```

---

## 5. CREATE VIRTUAL ENVIRONMENT WITH PYTHON 3.12.11

Create a virtual environment using Python 3.12.11:

```bash
python3.12 -m venv venv
```

If `python3.12` is not found, use the full path:

```bash
/opt/homebrew/bin/python3.12 -m venv venv
```

Check the Python version in the virtual environment:

```bash
source venv/bin/activate
python --version
```

Should show: `Python 3.12.11`

---

## 6. ACTIVATE VIRTUAL ENVIRONMENT

```bash
source venv/bin/activate
```

After activation, `(venv)` will appear at the beginning of the terminal line.

---

## 7. UPGRADE PIP

```bash
pip install --upgrade pip
```

---

## 8. INSTALL PROJECT DEPENDENCIES

Make sure the virtual environment is activated (should see `(venv)` at the beginning of the line).

Install dependencies for the main project:

```bash
pip install -r code_gen_exp/requirements.txt
```

Installation may take several minutes. If errors occur, check your internet connection and try again.

Install dependencies for the web server (if needed):

```bash
pip install -r web/requirements.txt
```

After installation, verify that dependencies are installed without errors:

```bash
pip check
```

---

## 9. VERIFY INSTALLATION

Check that everything is installed correctly:

```bash
python --version
```

To check installed packages, use one of the commands:

```bash
pip list
```

---

## 10. RUN THE PROJECT

Make sure the `run_rl_swarm.sh` script has execute permissions:

```bash
chmod +x run_rl_swarm.sh
```

Check that all necessary directories are created (the script will create them automatically, but you can check):

```bash
ls -la configs/
ls -la logs/
```

If directories are missing, the script will create them on startup.

Make sure the virtual environment is activated:

```bash
source venv/bin/activate
```

To run, use the `run_rl_swarm.sh` script:

```bash
./run_rl_swarm.sh
```

After running the command, an authorization window will automatically open in your browser, where you need to enter your email, and then enter the 6-digit code that will be sent to that email.

**Recommended authentication method** - entering your email address, usually this causes the least problems.

Or follow the instructions in the project's README.md.

> ⚠️ **Important:** Sometimes you may need to restart the `./run_rl_swarm.sh` script several times until the node connects to the network and starts working.

> ⚠️ **Important:** If you run the script directly in the terminal and press `Ctrl+C`, the process will terminate. To be able to continue working on your Mac and simultaneously keep the node running (training process), you need to use tmux. Go to step 11 to set up tmux, and then run the project inside a tmux session.

---

## 11. INSTALL AND CONFIGURE TMUX

**tmux** (terminal multiplexer) is a terminal window manager that allows you to run long-running processes (such as machine learning model training) in the background. This is especially important for the rl-swarm project because:

- The training process can run for hours or days without interruption
- You can safely close the terminal or disconnect from SSH - the process will continue
- Convenient to switch between multiple tasks in one session
- You can monitor logs and training status in real time
- Processes are not interrupted when the connection is lost

Check if tmux is installed:

```bash
tmux -V
```

If tmux is not installed, install it via Homebrew:

```bash
brew install tmux
```

Verify the installation:

```bash
tmux -V
```

### Helper commands for working with tmux:

```bash
# Create a new session named gensyn
tmux new-session -d -s gensyn

# Switch to gensyn session
tmux attach-session -t gensyn

# List all sessions
tmux list-sessions
```

---

## 12. OPTIMIZE run_rl_swarm.sh SCRIPT FOR MAC

For trouble-free operation on Mac with Apple Silicon, it is recommended to make the following changes to the `run_rl_swarm.sh` file. These changes optimize work with PyTorch and Metal Performance Shaders, and also remove interactive prompts for automatic startup.

Navigate to the project directory:

```bash
cd ~/rl-swarm
```

Create a backup of the file before making changes:

```bash
cp run_rl_swarm.sh run_rl_swarm.sh.backup
```

> ⚠️ **IMPORTANT:** Execute commands in the specified order, as each subsequent command depends on the previous one. All commands use content search, not line numbers, making them safe for sequential execution.

### 1. Add environment variable to optimize PyTorch with Metal:

```bash
sed -i '' '/^export HUGGINGFACE_ACCESS_TOKEN="None"$/a\
export PYTORCH_MPS_HIGH_WATERMARK_RATIO=0.0
' run_rl_swarm.sh
```

### 2. Comment out the line that deletes modal credentials in the cleanup function:

```bash
sed -i '' 's|^    rm -r $ROOT_DIR/modal-login/temp-data/\*\.json|    #     rm -r $ROOT_DIR/modal-login/temp-data/*.json|' run_rl_swarm.sh
```

### 3. Remove ALL interactive Hugging Face prompts:

Use awk to precisely remove the entire block between ">> Done!" and ">> Good luck in the swarm!" (this is the most reliable method):

```bash
awk 'BEGIN {skip=0} /^echo_green ">> Done!"$/ {print; skip=1; next} /^echo_green ">> Good luck in the swarm!"$/ {skip=0; print; next} skip==0 {print}' run_rl_swarm.sh > run_rl_swarm.sh.tmp && mv run_rl_swarm.sh.tmp run_rl_swarm.sh
```

### 4. Add automatic values instead of interactive prompts:

```bash
sed -i '' '/^echo_green ">> Done!"$/a\
\
# Use default model from config (no interactive prompts)\
HUGGINGFACE_ACCESS_TOKEN="None"\
echo_green ">> Using default model from config"\
echo_green ">> Hugging Face Hub integration disabled"\
\
' run_rl_swarm.sh
```

Verify that the changes were applied correctly:

```bash
grep "PYTORCH_MPS_HIGH_WATERMARK_RATIO" run_rl_swarm.sh
grep "Hugging Face Hub integration disabled" run_rl_swarm.sh
```

If something went wrong, restore from backup:

```bash
cp run_rl_swarm.sh.backup run_rl_swarm.sh
```

These changes are recommended for trouble-free operation on Mac with Apple Silicon because:

- `PYTORCH_MPS_HIGH_WATERMARK_RATIO=0.0` optimizes GPU memory usage
- Disabling interactive prompts allows running the script in the background via tmux
- Preserving modal credentials prevents the need for re-authentication

---

## IMPORTANT NOTES

- Virtual environment must be activated before installing dependencies
- To deactivate the virtual environment, use: `deactivate`
- When updating the project, you may need to recreate the virtual environment:

```bash
rm -rf venv
python3.12 -m venv venv
source venv/bin/activate
```

---

## USEFUL COMMANDS

### Check Python version

```bash
python3 --version
python3.12 --version
```

### Check installed Python versions via Homebrew

```bash
brew list | grep python
```

### Find Python 3.12 in the system

```bash
which python3.12
ls -la /opt/homebrew/bin/python3.12
```

### Check Python version in virtual environment

```bash
source venv/bin/activate
python --version
which python
```

### Deactivate virtual environment

```bash
deactivate
```

---

## TROUBLESHOOTING

If you encounter a `FileNotFoundError` or other errors when running:

### 1. Check logs in the logs/ directory:

```bash
tail -50 logs/runtime.log
tail -50 logs/yarn.log
```

### 2. Make sure all dependencies are installed correctly:

```bash
pip check
pip install -r code_gen_exp/requirements.txt --upgrade
```

### 3. Check that configs and logs directories exist:

```bash
ls -la configs/
ls -la logs/
```

### 4. If the problem persists, try recreating the virtual environment:

```bash
deactivate
rm -rf venv
python3.12 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r code_gen_exp/requirements.txt
```

### 5. Check that the configuration file exists:

```bash
ls -la configs/code-gen-swarm.yaml
```

If the file is missing, the script should create it automatically on first run.

---

## 📞 Contacts and Support

If you have any questions or encounter issues during installation, you can contact the guide author:

<div align="center">

### 🔗 Contact the Author

[![X (Twitter)](https://img.shields.io/badge/X_(Twitter)-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/ai_dgn)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/users/ai_dgn)

**X (Twitter):** [@ai_dgn](https://x.com/ai_dgn)  
**Discord:** `ai_dgn`

</div>

---

## 📝 License

This guide was created for the [rl-swarm](https://github.com/gensyn-ai/rl-swarm) project by Gensyn.

---

**Happy installing! 🚀**

