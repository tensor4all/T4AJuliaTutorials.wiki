## Description

In this page we will show how to open `*.jl` files (e.g., `index.jl`) stored in repository as a Jupyter Notebook in VS Code. This instruction might be useful when one wants to update/modify/fix our files showing them in the form of Jupyter Notebook.

Our notebook is saved in `jl` format rather than `ipynb` format because it's hard to read the output of a `git diff` in `ipynb` format. We don't want to push the output of the execution, since the size of the output is large compared to text data, which will be huge in our repository.

## How to use Jupyter Notebook in VS Code

Refer the documentation: [Working with Jupyter Notebooks in Visual Studio Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)