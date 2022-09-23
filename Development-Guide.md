# Dependencies

For development work on `pygradethis` you will need to install the following:

- [python using pyenv](https://github.com/pyenv/pyenv#installation) for the Python side + manage python versions
- [R](https://www.r-project.org) for the R side

For Python, although there are higher level frameworks for development of Python packages, we make use of a simpler setup recommended by [PyPA (Python Package Authority)](https://www.pypa.io/en/latest/) using `setup.py`/`setup.cfg`/`pyproject.toml` configuration files. If you use a framework like `poetry`, things may not work properly so we recommend using our setup and workflow.

We also make use of a `Makefile` for both the Python and R side that provides higher level commands to automate the low-level manual commands in Python/R.

# IDE

We prefer using [VSCode](https://code.visualstudio.com/download) for development since there is good Python support, and now pretty good [R support](https://github.com/REditorSupport/vscode-R#readme) so we can stay in one place. 

You will need to install the following extensions:

- [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) for Python support which includes [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance) for static type checking.
- [R extension](https://marketplace.visualstudio.com/items?itemName=Ikuyadeu.r) for R support 

# Environment Setup

## Python Version

First, we need a tool called [`pyenv`](https://github.com/pyenv/pyenv):

```
brew install pyenv
```

Then make sure to [add](https://github.com/pyenv/pyenv#set-up-your-shell-environment-for-pyenv) the following environment variables for your particular shell.

```bash
env PYTHON_CONFIGURE_OPTS="--enable-shared" pyenv install 3.10.3
```

Do not use your system python by default

```bash
pyenv versions # to see what pythons you have installed
```

Change your defualt python version

```bash
pyenv global 3.10.3
```

## Virtual Environment
 
First, install a pyenv plugin called ```pyenv-virtualenv```, [found here](https://github.com/pyenv/pyenv-virtualenv)

Then, setup a virtual environment so for having an isolated Python environment for developing the package, we'll call it `pygradethis` and place it in the home folder to keep things simple. Execute this on the terminal:

```bash
pyenv virtualenv 3.10.3 pygradethis
```

With the virtual environment setup, we can now activate it with:

```bash
pyenv shell pygradethis
```

You should see something like this on the console:

```
(pygradethis) nischal@Nischals-MacBook-Pro-2 %
```

- You can also auto load the pyenv-virutualenv enviroment when you `cd` into the repo, e.g.,

```bash
cd ~/git/rstudio/pygradethis
pyenv local pygradethis # will create a .python-verison file
```

# Development of Python `pygradethis`

## Installation

Once inside our `pygradethis` virtual environment, we can now make use of `pip` to install our core dependencies with:

```bash
make install
```

You also need to install extra development and content-related dependencies with:

```
make install-dev
make install-extras
```

found in `/python/setup.cfg`:

```
[options.extras_require]
dev =
    pytest
    pytest-cov
    sphinx
    sphinx-autodoc-typehints
    myst-parser
    sphinx-book-theme
extras =
    pandas
```

Now, the `pygradethis` library is installed in the `pygradethis_env` virtual environment as well as the dev dependencies.

If everything has been installed properly, you can run tests inside the `/python` directory with:

```bash
make test
```

## Usage

You can run the `python python/demo/pyscript.py` which contains the following code:

```python
from pygradethis.python_grade_learnr import python_grade_learnr

check_code = (
"""
python_grade_result(
    python_pass_if(6, 'You wrote the add!'),
    python_fail_if(None, 'Oops!'),
    user_result = 6
)
"""
)

print(
    python_grade_learnr(label = "dan-python-test", solution_code = "3 + 3", user_code = "3 + 3", check_code = check_code)
)
# {'message': "That's a first-class answer! You wrote the add!", 'correct': True, 'type': 'success', 'location': 'append'}
```

## Default Reticulate

In your `~/.Renviron`

put in this line:

```
RETICULATE_PYTHON=~/.pyenv/versions/pygradethis/bin/python
```

## Debugging in VSCode

To debug issues with `pygradethis`, write a simple Python script like the one above, and add breakpoints to it using the VSCode [Python debugger](https://code.visualstudio.com/docs/python/debugging).

**A very important step** is to choose the right Python to use for the debugger. You can do so by clicking on the Python on the very bottom right of the IDE:

<img width="231" alt="Screen Shot 2022-04-29 at 12 34 03 PM" src="https://user-images.githubusercontent.com/9612286/165986296-3c5d9c88-e297-44ac-8e94-9b21db4e3d74.png">

Then, you can add the path to the `~/.venv/pygradethis_env` or if it's already in the list select it:

<img width="599" alt="Screen Shot 2022-04-29 at 12 34 36 PM" src="https://user-images.githubusercontent.com/9612286/165986398-4a3e524d-93cd-42af-8b1e-645106fa3670.png">

After that you should be set to add breakpoints in the codebase, and the `pyscript.py` script to trace and step through.

# Development of the R `pygradethis`

We also have an R package called `pygradethis` which wraps the Python library and exposes the entry function `exercise_checker` used to grade in [learnr](https://rstudio.github.io/learnr/).

## Installation

When we want to test whether the R `pygradethis` can be loaded and used, it's important we build the package within the `pygradethis_env` because this is where our Python library lives.

To do so, we have created a `Makefile` with a command to install the R Package:

```bash
make install
```

If everything has been installed properly, you can run tests inside the top `/R` directory with:

```bash
make test
```

## Usage

When we want to test that the R wrapper package works, open up an R session within our `pygradethis_env` environment. Then, you need to first tell R to use our environment via [`{reticulate}`](https://rstudio.github.io/reticulate/index.html):

```R
reticulate::use_virtualenv("~/.venvs/pygradethis_env")
```

Now, we can test our wrapper package with this sample code (`R/demo/rscript.R`):

```R
library(pygradethis)
pygradethis::exercise_checker(
    label = "python-test",
    solution_code = "3",
    user_code = "3",
    check_code = 'python_grade_result(
    python_pass_if(3, "You wrote the add!"),
    python_fail_if(None, ""),
    user_result = 3
  )'
)
#> $message
#> [1] "Excellent! You wrote the add!"
#> 
#> $correct
#> [1] TRUE
#> 
#> $type
#> [1] "success"
#> 
#> $location
#> [1] "append"
#> 
#> attr(,"class")
#> [1] "gradethis_graded"
```


