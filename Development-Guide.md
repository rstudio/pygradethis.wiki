# Dependencies

For development work on `pygradethis` you will need to install the following libraries:

- [poetry](https://python-poetry.org/docs/#installation) for ease of developing the package
- [pyenv](https://github.com/pyenv/pyenv#installation) to better manage the python versions your system is using (optional)

We use `poetry` to install dependencies for `pygradethis`, build and install the package, and publish the package on [pypi](https://pypi.org) `poetry` is also used to easily spawn/enter a virtual environment to work in for the package. 

# Setup

First, setup a virtual environment so for having an isolated Python environment for developing the package, we'll call it pygradethis and place it in the home folder to keep things simple:

```bash
python3 -m venv ~/.virtualenvs/pygradethis
```

> More on virtual environments and the `venv` command [here](https://docs.python.org/3/library/venv.html)

With the virtual environment setup, we have one more setup before we can use `poetry shell` that is important. The `poetry` framework can be configured in many ways, one of which involves setting a default virtual env path with:

```bash
poetry config virtualenvs.path "~/.virtualenvs/pygradethis"
```

This allows us to run `poetry shell` command to enter a virtual environment on `~/.virtualenvs/pygradethis`.

