# How to open `.jl` files as a Jupyter Notebook in VS Code

## Description

In this page we will show how to open `*.jl` files (e.g., `index.jl`) stored in T4AJuliaTutorials repository as a Jupyter Notebook in VS Code. This instruction might be useful when one wants to update/modify/fix our files showing them in the form of Jupyter Notebook and get clear and meaningful diffs when doing version control.

## Why not store `.ìpynb` files?

Since `.ipynb` files are in JSON format, they can be difficult for humans to read and compare difference between modified files and the original one. They happen to contain large image files, very long outputs and binary data which causes increasing the size of files. Generally speaking, pushing large files to Git repository is a bad practice. Git repository should contain source files, not results. If you commit large (exceeds 100MB) files to repository, GitHub may refuse your changes. 

See GitHub Docs [About size limits on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github#repository-size-limits) to learn more. GitHub Docs says:

> We recommend repositories remain small, ideally less than 1 GB, and less than 5 GB is strongly recommended. Smaller repositories are faster to clone and easier to work with and maintain. 

Certainly, it is possible to establish a workflow or protocol to clear the output cells of a Jupyter Notebook before commiting/pushing their changes. In reality, however, researchers, scientists, and programming novices may not always be concerned with the protocol. Therefore, making protocols contains manual operation won't succeed in reality.

Instead of tracking `.ipynb`, we track source code as `.jl` files while this can be converted to `.ipynb` files via [jupytext](https://jupytext.readthedocs.io/en/latest/)

### About Jupytext

[jupytext]([https://jupytext.readthedocs.io/en/latest/) allows to save notebooks in the plain text, getting meaningful diffs when doing version control.

## Install extensions in VS Code

VS Code 

## Install the Jupyter extension



```
>Python: Install the Jupyter extension
``` 

![image](https://github.com/user-attachments/assets/a68b1acb-bd64-469b-83f5-8ef2e5aa25a6)


## How to use Jupyter Notebook in VS Code

Refer the documentation: [Working with Jupyter Notebooks in Visual Studio Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)
