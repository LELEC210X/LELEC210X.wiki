This project uses Poetry to manage Python dependencies and virtual environments,
and this page tries to motivate we need such a tool, how to install it and how it works.

# Why do we need Poetry

Usually, when you install a Python package, e.g., with `pip install`, it will install the package
to the system Python interpreter (the program that runs your code).

When installing some package `A`, Pip must resolve and install all its dependencies. If you have a lot
of packages, you might start to have **conflicting dependencies**, e.g.: package `A` requires another package
`C<2022` (meaning version before `2022`), but package `B` requires packages `C>=2023`. Pip cannot solve
this kind of problems and will raise an error, potentially breaking your installation.

To avoid this problem, it is **highly recommended** working with *virtual environments* (venvs).
Venvs are *copies* of the system Python interpreter, except they are fresh new environment with no
dependency. This way, you can install project-specific dependencies to your venv, without worrying about
breaking your main Python installation.

Among the many tools that allow managing virtual environments, stands Poetry.

We decided to go for Poetry for those reasons:

- dependencies can be split in groups (see `[tool.poetry.group.<group_name>.dependencies]` sections in [`pyproject.toml`](https://github.com/LELEC210X/LELEC210X/blob/main/pyproject.toml)), so that you can clearly identify the different
  parts of your project;
- Poetry will automatically detect conflicting packages for you, and warn you about before you make a mistake;
- Poetry automatically installs and updates the packages, removing those you don't need, in a specific virtual
  environment;
- you can install local packages, like we do with `auth`, `classification` and more. This way, you can import
  local packages as you would normally do, e.g.: `import auth`.
- and you don't have to worry about activating or deactivating your venv: Poetry lets you run commands withing
  the venv if you prepend `poetry run` to your usual terminal command.

# Installing Poetry

You can install Poetry either on your host (e.g., Windows) or on your guest machine (e.g., WSL),
it does not really matter. However, when possible, we recommend installing Poetry on your host[^1].

[^1]: one exception is that you need to have Python3.8 installed on your host! If that not the case,
  please install [Python3.8](https://www.python.org/downloads/),
  or install Poetry on your guest OS (which should have Python3.8 already installed).

See [Poetry install guidelines](https://python-poetry.org/docs/#installation).

> Note: when installing Poetry, it is very likely that you cannot run `poetry` from the command line.
  Actually, Poetry will warn you about this issue at the end of the installation procedure, saying
  that the folder where Poetry was installed is not located in `PATH`. The note from Poetry should
  explaining how to fix this issue. If you forgot to read that note, redo the installation procedure.

# How it works

As said above, Poetry automatically installs[^2] the Python dependencies to some hidden virtual environment.
When you want to run any Python command (or related program, like `jupyter notebook`), you should
**always** prepend `poetry run` to your terminal command.

If you are using a code editor that contains a *Run* button, or supports Jupyter Notebooks (like Visual Studio Code),
you will then need to change your editor settings to use the correct Python interpreter, i.e., the one installed
by Poetry.

To find the interpreter location, run:

```bash
poetry env info --path
```

where the output path should look like this (on Linux): `/home/marconi/.cache/pypoetry/virtualenvs/lelec210x-7V-mJu2H-py3.8`.

[^2]: by default, local packages are installed in *editable* mode, which means that you can modify the Python files, and the
  packages will update accordingly. If somehow that does not work, run `poetry install`.