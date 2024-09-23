This project uses Rye to manage Python dependencies and virtual environments,
and this page tries to motivate we need such a tool, how to install it and how it works.

# Why do we need Rye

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

Among the many tools that allow managing virtual environments, stands Rye.

We decided to go for Rye for those reasons:

- workspace can be split into members (see `[tool.rye.workspace]` sections in [`pyproject.toml`](https://github.com/LELEC210X/LELEC210X/blob/main/pyproject.toml)), each member being a Python package, so that you can clearly identify the different
  parts of your project;
- Rye will automatically detect conflicting packages for you, and warn you about before you make a mistake;
- Rye automatically installs and updates the packages, with `rye sync`, removing those you don't need, in a specific virtual
  environment;
- you can install local packages, like we do with `auth`, `classification` and more. This way, you can import
  local packages as you would normally do, e.g.: `import auth`;
- and you don't have to worry about activating or deactivating your venv: Rye lets you run commands within
  the venv if you prepend `rye run` to your usual terminal command.

# Installing Rye

Please follow
[the corresponding section in the installation guide.](https://github.com/LELEC210X/LELEC210X/blob/main/INSTALL.md#host-or-ubuntu---install-rye).

# How it works

As said above, Rye automatically installs[^2] the Python dependencies to some virtual environment.
When you want to run any Python command (or related program, like `jupyter notebook`), you should
**always** prepend `rye run` to your terminal command.

If you are using a code editor that contains a *Run* button, or supports Jupyter Notebooks (like Visual Studio Code),
you will then need to change your editor settings to use the correct Python interpreter, i.e., the one installed
by Rye. You can read more about that [here](https://docs.astral.sh/uv/pip/environments/).