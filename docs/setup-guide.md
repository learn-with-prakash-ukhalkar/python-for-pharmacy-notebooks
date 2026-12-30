<div align="center">

# Setup Guide

**Python for Pharmacy** · Install Python, VS Code and Google Colab, and run your first notebook

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/downloads/) [![VS Code](https://img.shields.io/badge/VS%20Code-Python%20%26%20Jupyter-007ACC?logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/docs/python/python-tutorial) [![Google Colab](https://img.shields.io/badge/Google%20Colab-free%20cloud%20notebooks-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/)

[![YouTube](https://img.shields.io/badge/YouTube-@prakashukhalkar-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@prakashukhalkar) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Prakash%20Ukhalkar-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prakash-ukhalkar) [![GitHub](https://img.shields.io/badge/GitHub-learn--with--prakash--ukhalkar-181717?logo=github&logoColor=white)](https://github.com/learn-with-prakash-ukhalkar)

</div>

---

You need **Python** and one place to run it. Pick the option that suits you; **Google Colab** and **VS Code** are the main tools in this course.

| Option | Best for | Needs install? |
|---|---|---|
| Google Colab | class sessions, any computer | No (browser + Google account) |
| VS Code + Python + Jupyter extension | your own laptop, offline work | Yes |
| Anaconda + Jupyter Notebook | one-installer alternative | Yes (about 1 GB) |

## 1. Install Python

1. Open <https://www.python.org/downloads/> and download the latest stable **Python 3**.
2. Run the installer and **tick "Add python.exe to PATH"** on the first screen (Windows).
3. Click **Install Now**, then **Close**.
4. Open Command Prompt (Terminal on macOS/Linux) and check:
   ```bash
   python --version      # macOS/Linux: python3 --version
   pip --version
   ```
   A version number means success.

## 2. Install VS Code and extensions

1. Download VS Code from <https://code.visualstudio.com/> and install it (keep *Add to PATH* and *Open with Code* ticked).
2. Open VS Code, press `Ctrl + Shift + X` and install the Microsoft extensions **Python** and **Jupyter**.
3. *File ▸ Open Folder*: open the folder where you saved the module (for example `Module1`).
4. Press `Ctrl + Shift + P` ▸ **Python: Select Interpreter** and choose your Python.
5. Open a `.ipynb` file, click **Select Kernel** (top right) ▸ *Python Environments* ▸ your Python, then run cells with `Shift + Enter`.

Handy shortcuts: `Ctrl + Shift + P` command palette · ``Ctrl + ` `` terminal · `Ctrl + S` save. Turn on *File ▸ Auto Save*.

## 3. Google Colab (no installation)

1. Go to <https://colab.research.google.com/> and sign in with a Google account.
2. *File ▸ New notebook*, or *File ▸ Open notebook ▸ GitHub* and paste this repository's URL to open a notebook.
3. Run a cell with `Shift + Enter`. *Runtime ▸ Run all* rebuilds everything after a session ends.

## 4. Optional: Anaconda and Jupyter

1. Download Anaconda from <https://www.anaconda.com/download> and accept the default options.
2. Open **Anaconda Navigator ▸ Launch Jupyter Notebook** (or run `jupyter notebook` in the Anaconda Prompt).
3. Notebooks open in the folder where Jupyter was launched, so keep one folder per module.

## 5. Libraries for later modules

```bash
python -m venv .venv
.venv\Scripts\activate            # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

In Colab, NumPy, Pandas, Matplotlib, SciPy and scikit-learn are pre-installed; other packages (for example RDKit) are installed in a notebook cell with `!pip install rdkit`.

## Troubleshooting

| Problem | Fix |
|---|---|
| `python` is not recognised | reinstall Python and tick *Add python.exe to PATH*; on macOS/Linux use `python3` |
| VS Code cannot find a kernel | `Ctrl + Shift + P` ▸ *Python: Select Interpreter*, then reopen the notebook |
| Colab session ended | *Runtime ▸ Run all* |
| A package is missing | `pip install <package>` (in Colab: `!pip install <package>`) |


---

<div align="center">

[← Back to the repository](../README.md)

### Prakash Ukhalkar
**Educator · Mentor · Machine Learning, AI & Innovation**

[![YouTube](https://img.shields.io/badge/YouTube-@prakashukhalkar-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@prakashukhalkar) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Prakash%20Ukhalkar-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prakash-ukhalkar) [![GitHub](https://img.shields.io/badge/GitHub-learn--with--prakash--ukhalkar-181717?logo=github&logoColor=white)](https://github.com/learn-with-prakash-ukhalkar)

© 2026 Prakash Ukhalkar · [MIT License](../LICENSE)

</div>
