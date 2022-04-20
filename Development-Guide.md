# Dependencies

For development work on `pygradethis` you will need to install the following libraries:

- [poetry](https://python-poetry.org/docs/#installation) for ease of developing the package
- [pyenv](https://github.com/pyenv/pyenv#installation) to better manage the python versions your system is using (optional)

We use `poetry` to install dependencies for `pygradethis`, build and install the package, and publish the package on [pypi](https://pypi.org). Currently, `poetry` is not used to spawn/enter a virtual environment since we didn't find it reliable in managing environments. 

# Environment Setup

First, setup a virtual environment so for having an isolated Python environment for developing the package, we'll call it `pygradethis_env` and place it in the home folder to keep things simple. Execute this on the terminal:

```bash
python3 -m venv ~/.virtualenvs/pygradethis_env
```

> More on virtual environments and the `venv` command [here](https://docs.python.org/3/library/venv.html)

With the virtual environment setup, we can now activate it with:

```bash
source ~/.virtualenvs/pygradethis_env/bin/activate
```

You should see something like this on the console:

```
(pygradethis_env) nischal@Nischals-MacBook-Pro-2 python %
```

## Local installation

Once inside our `pygradethis_env` virtual environment, we can now make use of `poetry` to install our dependencies and the package with:

```bash
poetry install
```

Now, the `pygradethis` library is installed in the `pygradethis_env` virtual environment.

> Note: `poetry install` is equivalent to `pip -e install .` where any changes you save to the files within `pygradethis` will automatically install the new version locally.

## Using the Python `pygradethis`

Now you can run the `python/demo/pyscript.py` which contains the following code:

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

# Development of the R `pygradethis`

We also have an R package called `pygradethis` which wraps the Python library and exposes the entry function `exercise_checker` used to grade in [learnr](https://rstudio.github.io/learnr/).

## Building the package

When we want to test whether the R `pygradethis` can be loaded and used, it's important we build the package within the `pygradethis_env` because this is where our Python library lives.

To do so, we have created a `Makefile` with a command to install the R Package:

```bash
make install
```

## Using R `pygradethis`

When we want to test that the R wrapper package works, open up an R session within our `pygradethis_env` environment. Then, you need to first tell R to use our environment via [`{reticulate}`](https://rstudio.github.io/reticulate/index.html):

```R
reticulate::use_virtualenv("~/.virtualenvs/pygradethis")
```

Now, we can test our wrapper package with this sample code (`R/demo/rscript.R`):

```R
library(pygradethis)
exercise_checker(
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


