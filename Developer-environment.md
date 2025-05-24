
## Installation

- Install [Python](https://realpython.com/installing-python/)
- Install [VSCode](https://code.visualstudio.com/download), and import [the following profile](https://github.com/uqbar-project/wollok-jupyter-kernel/blob/main/dev/Python.code-profile)

### From Git using Conda

To install `wollok_kernel` from git into a Conda environment:

```bash
git clone https://github.com/uqbar-project/wollok-jupyter-kernel
cd wollok_kernel
conda create -n ker jupyter
conda activate ker
cd ..
pip install .
```

After that, you can select a kernel from Jupyter Notebook file, "Wollok" and ".conda" kernel.

Restart the kernel and enjoy it!


## Running tests

Simply run

```bash
python -m unittest -v
```

