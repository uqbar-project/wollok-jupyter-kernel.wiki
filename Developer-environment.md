
## Installation

- Install [Python](https://realpython.com/installing-python/)
- Install [VSCode](https://code.visualstudio.com/download), and import [the following profile](https://github.com/uqbar-project/wollok-jupyter-kernel/blob/main/dev/Python.code-profile)

### From Git using Conda

To install `wollok_kernel` from git into a Conda environment:

```bash
git clone https://github.com/uqbar-project/wollok-jupyter-kernel
cd wollok_kernel
conda create -n wollok jupyter
conda activate wollok
conda env list    -- wollok should appear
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

## Deploy to PyPI

Create a virtual environment
```
python -m venv pypi-build-env
source pypi-build-env/bin/activate  # In Windows use `pypi-build-env\Scripts\activate`
```

Install tools & create the distribution package:

```bash
pip install --upgrade hatch hatchling twine build
rm -rf dist/ build/
python -m build
twine check dist/*
```

You need to have a PyPI account and put your token in a `~/.pypirc` file like this:

```bash
[pypi]
  username = __token__
  password = pypi-token
```

Then you can deploy it:

```bash
twine upload dist/*
```

Deactivate the virtual environment:

```bash
deactivate
```
