---
title: Getting Started
description: Open JupyterLab and find the workshop notebooks
logo: images/ibm-blue-background.png
---

# Getting Started

In this step you open JupyterLab and find the workshop notebooks.

You will clone the workshop repository on your own computer and start JupyterLab yourself. If your computer doesn't have Git and Python 3.12 or 3.13, use [Google Colab](https://colab.research.google.com) instead: each lab page has an **Open in Colab** button.

## The workshop repository

It is recommended that you have:

- Knowledge of [Git](https://git-scm.com/) and [Python](https://www.python.org/)
- Git
- Python 3.12 or 3.13

If not, use [Google Colab](https://colab.research.google.com) instead.

/// tip | Installing Python

If you don't have Python installed, or the installed version is not one of the versions supported by this workshop, you should consider installing and using the [`uv` tool](https://docs.astral.sh/uv/getting-started/installation/) to assist in installing the proper Python version.
`uv` works on macOS, Linux, and Windows.
Once `uv` is installed, you can install Python 3.13 with

```shell
uv python install --default 3.13
```

You can then update the shell configurations files to add the Python commands to the PATH.

```shell
uv python update-shell
```

///

1. Clone the workshop repository and `cd` into it:

    ```shell
    git clone https://github.com/ibm-granite-community/granite-agent-workshop.git
    cd granite-agent-workshop
    ```

## Open JupyterLab

From the `granite-agent-workshop` folder you cloned above:

/// tab | uv (recommended)

1. Create the virtual environment and install the workshop's locked dependencies, JupyterLab included:

    ```shell
    uv sync
    ```

    This creates a `.venv` folder from `pyproject.toml` and `uv.lock`, so you get the workshop's locked package versions.

1. Start JupyterLab and open the `notebooks` folder:

    ```shell
    uv run jupyter lab
    ```

///

/// tab | venv

1. Create a [virtual environment](https://docs.python.org/3/library/venv.html) and activate it:

    ```shell
    python3 -m venv --upgrade-deps --clear venv
    source venv/bin/activate
    ```

1. Install the workshop's dependencies, JupyterLab included, in the virtual environment:

    ```shell
    python3 -m pip install --require-virtualenv -e .
    ```

    For more information, see the [Jupyter installation instructions](https://jupyter.org/install).

1. Start JupyterLab (in the active virtual environment) and open the `notebooks` folder:

    ```shell
    jupyter lab
    ```

///

Next: [1. Access the Model](../part-01-access-the-model/README.md).
