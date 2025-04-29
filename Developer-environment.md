
## Installation

- Install [Python](https://realpython.com/installing-python/)
- Install [VSCode](https://code.visualstudio.com/download), with the following extensions

### From Git using Conda

To install `wollok_kernel` from git into a Conda environment:

```bash
git clone https://github.com/jupyter/wollok_kernel
cd wollok_kernel
conda create -n ker jupyter
conda activate ker
cd ..
pip install .
```

After that, you can select a kernel from Jupyter Notebook file, "Wollok" and ".conda" kernel.

Restart the kernel and enjoy it!

## Testing

Simply run

```bash
python -m unittest -v
```

___

## Running tests

Simply run

```bash
python -m unittest -v
```

