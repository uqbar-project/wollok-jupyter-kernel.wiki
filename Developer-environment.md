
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

## Deploy to PyPI

Create a virtual environment
```
python -m venv pypi-build-env
source pypi-build-env/bin/activate  # En Windows usa `pypi-build-env\Scripts\activate`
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






You said:
twine upload dist/* me pide un API token, de dónde lo saco?


ChatGPT said:
¡Claro! Para obtener el API token de PyPI, seguí estos pasos:

🔑 Obtener un API Token de PyPI
1️⃣ Ingresá a https://pypi.org/ y logueate con tu cuenta.

2️⃣ En la esquina superior derecha, hacé clic en tu usuario y elegí "Your account".

3️⃣ En la sección "API tokens", hacé clic en "Add API token".

4️⃣ Dale un nombre descriptivo (por ejemplo, "wollok-kernel-release") y elegí un scoped token para el proyecto (o global si lo preferís).

5️⃣ Hacé clic en "Add token".

6️⃣ PyPI te va a mostrar el token una sola vez. Copialo y guardalo en un lugar seguro.

🔑 Usar el token con twine
La forma más sencilla es pasarle el token con el flag -u __token__ -p <TOKEN>:

bash
Copy
Edit
twine upload -u __token__ -p <TU_TOKEN> dist/*
🔒 Reemplazá <TU_TOKEN> por el token real.

📢 Importante:
✅ NUNCA compartas tu token en público.
✅ Podés también configurarlo en ~/.pypirc para evitar escribirlo cada vez, si querés.

¿Querés que te muestre cómo configurarlo con ~/.pypirc para no tener que escribirlo cada vez?










