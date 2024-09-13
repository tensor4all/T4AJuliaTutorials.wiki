# How to Configure a Development Environment on Windows
Introduction

This guide provides step-by-step instructions on how to set up a development environment on macOS.

## What You Will Learn

You will learn how to install various commands like `wget`, `git`, `julia`, `make`, and `code` using [Homebrew](https://brew.sh/).

O.K. let's get started.

## Open Terminal

Terminal provides a command-line interface to macOS. You can open Terminal by typing `Terminal.app` in [Spotlight](https://education.apple.com/learning-center/T024584A?backTo=%2Flearning-center) which is the built‑in search engine on your Mac. See [Terminal User Guide](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac) to learn more.

<img width="595" alt="image" src="https://github.com/user-attachments/assets/8b202208-b34a-405b-9da5-1ca3dbcdb2c9">

As an exercise let's type `echo Hello` in your terminal.

```zsh
% echo Hello
Hello
```

You'll get something like below:

<img width="368" alt="image" src="https://github.com/user-attachments/assets/8a03174a-ec20-4e54-ac8e-622ac843a1ff">

Here percentage sign `%` is the prompt for [Zsh](https://www.zsh.org/).

### Tips

There is a yet another terminal application named [iTerm2](https://iterm2.com/). This is a replacement for Terminal and the successor to iTerm.


## Install Julia

We follow [this instruction](https://julialang.org/downloads/) to download Julia. Run the following command in your terminal. Juliaup can be installed on Linux or Mac by executing

```zsh
% curl -fsSL https://install.julialang.org | sh -s -- --yes
```

This will install `juliaup` command and `julia`. You can use julia command right now!!!

```zsh
imac:t4a% julia --version
julia version 1.10.5
imac:t4a% julia
               _
   _       _ _(_)_     |  Documentation: https://docs.julialang.org
  (_)     | (_) (_)    |
   _ _   _| |_  __ _   |  Type "?" for help, "]?" for Pkg help.
  | | | | | | |/ _` |  |
  | | |_| | | | (_| |  |  Version 1.10.5 (2024-08-27)
 _/ |\__'_|_|_|\__'_|  |  Official https://julialang.org/ release
|__/                   |

julia>
```

<img width="496" alt="image" src="https://github.com/user-attachments/assets/e3c5825c-ab04-4686-a116-f23b8de338b8">

Let's type `versioninfo()` to print information about the version of Julia in use:

```julia
julia> versioninfo()
Julia Version 1.10.5
Commit 6f3fdf7b362 (2024-08-27 14:19 UTC)
Build Info:
  Official https://julialang.org/ release
Platform Info:
  OS: macOS (x86_64-apple-darwin22.4.0)
  CPU: 16 × Intel(R) Core(TM) i9-9900K CPU @ 3.60GHz
  WORD_SIZE: 64
  LIBM: libopenlibm
  LLVM: libLLVM-15.0.7 (ORCJIT, skylake)
Threads: 1 default, 0 interactive, 1 GC (on 16 virtual cores)
```

For a simple exercise, type `println("Hello World")`. The output will be "Hello worl!".

```zsh
julia> println("Hello World!")
Hello World!
```

To exit Julia REPL session, just type `exit()`.

```julia
julia> exit()
imac:t4a% # Back to Zsh 
```

See [The Julia REPL](https://docs.julialang.org/en/v1/stdlib/REPL/) in the official Julia documentation to learn more.

## Install Homebrew

Let's install [Homebrew](https://brew.sh/) which is a package manager for macOS (or Linux).

```zsh
% /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Homebrew installs [the stuff you need](https://formulae.brew.sh/formula/) that Apple (or your Linux system) didn’t. Let's install `wget` and `unzip` command.

```zsh
% brew install wget
% brew install unzip
```

As an exercise let's download pre-built notebooks:

```zsh
% mkdir -p ~/tmp/t4a
% cd ~/tmp/t4a
% wget https://github.com/tensor4all/T4AJuliaTutorials/releases/download/ipynbs%2Fpreview/ipynbs.zip
% unzip ipynbs.zip
Archive:  ipynbs.zip
  inflating: compress.ipynb
  inflating: qft.ipynb
  inflating: index.ipynb
  inflating: interfacingwithitensors.ipynb
  inflating: Manifest.toml
  inflating: Project.toml
  inflating: quantics1d_advanced.ipynb
  inflating: quantics1d.ipynb
  inflating: plots.ipynb
  inflating: quantics2d.ipynb
% ls
Manifest.toml                 plots.ipynb
Project.toml                  qft.ipynb
compress.ipynb                quantics1d.ipynb
index.ipynb                   quantics1d_advanced.ipynb
interfacingwithitensors.ipynb quantics2d.ipynb
ipynbs.zip
```

## Install Git

Git is a distributed version control system.

```zsh
% brew install git
```

## Clone T4AJuliaTutorials

Let's clone [our repository](https://github.com/tensor4all/T4AJuliaTutorials)

```zsh
% git clone https://github.com/tensor4all/T4AJuliaTutorials.git
```

If you are not familiar with Git, you can think of "clone" as "download". When you clone a Git repository, you’re essentially downloading a copy of the entire project, including all the code, history, and branches, onto your local machine. This allows you to work on the project locally, make changes, and then push those changes back to the repository.

Next, we navigate to the directory using the cd command, The cd command which stands for “change directory”, is used in the command line to switch between file directories. Here’s how you might use it:

```zsh
% cd T4AJuliaTutorials
```

The `ls` command displays a list of all files and directories in the current directory. The output should match the contents of the GitHub repository at [tensor4all/T4AJuliaTutorials](https://github.com/tensor4all/T4AJuliaTutorials). Below is a screenshot from my machine.

<img width="1176" alt="image" src="https://github.com/user-attachments/assets/b72df8c1-1ea1-4cd6-ae0e-29259489c659">

## Install `make` command

Open "Terminal" (it is located in Applications/Utilities). In the terminal window, run the command `xcode-select --install`

```zsh
% xcode-select --install 
% which make
/usr/bin/make
```

## Install Visual Studio Code

We follow [the instruction](https://code.visualstudio.com/docs/setup/mac).

> [Download Visual Studio Code](https://go.microsoft.com/fwlink/?LinkID=534106) for macOS.
> Open the browser's download list and locate the downloaded app or archive.
> If archive, extract the archive contents. Use double-click for some browsers or select the 'magnifying glass' icon with Safari.
Drag Visual Studio Code.app to the Applications folder, making it available in the macOS Launchpad.
> Open VS Code from the Applications folder, by double clicking the icon.
> Add VS Code to your Dock by right-clicking on the icon, located in the Dock, to bring up the context menu and choosing Options, Keep in Dock.

Next we install `code` command. We follow [this instruction](https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line).

> Launch VS Code.
> Open the Command Palette (Cmd + Shift + P) and type `'shell command'` to find the Shell Command: Install 'code' command in PATH command.

## Build T4AJuliaTutorials locally

Just run `make`. You will get the following output:

```
julia --project scripts/setup.jl
       Added `General` registry to ~/.julia/registries
    Building Conda ─→ `~/.julia/scratchspaces/44cfe95a-1eb2-52ea-b672-e2afdf69b78f/b19db3927f0db4151cb86d073689f2428e524576/build.log`
    Building IJulia → `~/.julia/scratchspaces/44cfe95a-1eb2-52ea-b672-e2afdf69b78f/1702f79fa30f56b68d5b2fd6fb3a9a14ff6f9130/build.log`
julia --project scripts/jupytext.jl compress.jl index.jl interfacingwithitensors.jl plots.jl qft.jl quantics1d.jl quantics1d_advanced.jl quantics2d.jl
    CondaPkg Found dependencies: /Users/terasaki/work/atelierarith/tensor4all/T4AJuliaTutorials/CondaPkg.toml
    CondaPkg Found dependencies: /Users/terasaki/.julia/packages/PythonCall/Nr75f/CondaPkg.toml
    CondaPkg Found dependencies: /Users/terasaki/.julia/packages/PythonCall/flx5V/CondaPkg.toml
    CondaPkg Resolving changes
             + jupyter-book
             + jupytext
             + openssl
             + python
    CondaPkg Creating environment
             │ /Users/terasaki/.julia/artifacts/c26faeb828dad2bd10fa4beb155cf9bbde1c25bb/bin/micromamba
             │ -r /Users/terasaki/.julia/scratchspaces/0b3b1443-0f03-428d-bdfb-f27f9c1191ea/root
             │ create
             │ -y
             │ -p /Users/terasaki/work/atelierarith/tensor4all/T4AJuliaTutorials/.CondaPkg/env
             │ --override-channels
             │ --no-channel-priority
             │ jupyter-book[version='*']
             │ jupytext[version='>=1.16']
             │ openssl[version='>=3, <3.1']
             │ python[version='>=3.11,<3.12']
             │ python[version='>=3.8,<4',channel='conda-forge',build='*cpython*']
             └ -c conda-forge
conda-forge/noarch                                            No change
conda-forge/osx-64                                            No change

Transaction

  Prefix: /Users/terasaki/work/atelierarith/tensor4all/T4AJuliaTutorials/.CondaPkg/env

  Updating specs:

   - jupyter-book=*
   - jupytext[version='>=1.16']
   - openssl[version='>=3, <3.1']
   - python[version='>=3.11,<3.12']
   - conda-forge::python[version='>=3.8,<4',build=*cpython*]


  Package                            Version  Build               Channel           Size
──────────────────────────────────────────────────────────────────────────────────────────
  Install:
──────────────────────────────────────────────────────────────────────────────────────────

  + xz                                 5.2.6  h775f41a_0          conda-forge     Cached
  + python_abi                          3.11  5_cp311             conda-forge     Cached
  + yaml                               0.2.5  h0d85af4_2          conda-forge     Cached
  + bzip2                              1.0.8  hfdf4475_7          conda-forge     Cached
  + libffi                             3.4.2  h0d85af4_5          conda-forge     Cached
  + libzlib                            1.3.1  h87427d6_1          conda-forge     Cached
  + ncurses                              6.5  hf036a51_1          conda-forge     Cached
  + ca-certificates                2024.8.30  h8857fd0_0          conda-forge     Cached
  + libcxx                            18.1.8  hd876a4e_7          conda-forge     Cached
  + libsodium                         1.0.18  hbcb3906_1          conda-forge     Cached
  + zstd                               1.5.6  h915ae27_0          conda-forge     Cached
  + tk                                8.6.13  h1abcd95_1          conda-forge     Cached
  + libsqlite                         3.46.1  h4b8f8c9_0          conda-forge     Cached
  + readline                             8.2  h9e318b2_1          conda-forge     Cached
  + openssl                           3.0.14  h87427d6_0          conda-forge     Cached
  + zeromq                             4.3.5  h93d8f39_0          conda-forge     Cached
  + tzdata                             2024a  h8827d51_1          conda-forge     Cached
  + python                            3.11.0  he7542f4_1_cpython  conda-forge     Cached
  + wheel                             0.44.0  pyhd8ed1ab_0        conda-forge     Cached
  + setuptools                        73.0.1  pyhd8ed1ab_0        conda-forge     Cached
  + pip                                 24.2  pyh8b19718_1        conda-forge     Cached
  + sphinxcontrib-jsmath               1.0.1  pyhd8ed1ab_0        conda-forge     Cached
  + parso                              0.8.4  pyhd8ed1ab_0        conda-forge     Cached
  + ptyprocess                         0.7.0  pyhd3deb0d_0        conda-forge     Cached
  + wcwidth                           0.2.13  pyhd8ed1ab_0        conda-forge     Cached
  + pure_eval                          0.2.3  pyhd8ed1ab_0        conda-forge     Cached
  + executing                          2.1.0  pyhd8ed1ab_0        conda-forge     Cached
  + pycparser                           2.22  pyhd8ed1ab_0        conda-forge     Cached
  + platformdirs                       4.2.2  pyhd8ed1ab_0        conda-forge     Cached
  + soupsieve                            2.5  pyhd8ed1ab_1        conda-forge     Cached
  + nest-asyncio                       1.6.0  pyhd8ed1ab_0        conda-forge     Cached
  + appnope                            0.1.4  pyhd8ed1ab_0        conda-forge     Cached
  + exceptiongroup                     1.2.2  pyhd8ed1ab_0        conda-forge     Cached
  + decorator                          5.1.1  pyhd8ed1ab_0        conda-forge     Cached
  + tabulate                           0.9.0  pyhd8ed1ab_1        conda-forge     Cached
  + uc-micro-py                        1.0.3  pyhd8ed1ab_0        conda-forge     Cached
  + pickleshare                        0.7.5  py_1003             conda-forge     Cached
  + traitlets                         5.14.3  pyhd8ed1ab_0        conda-forge     Cached
  + python-fastjsonschema             2.20.0  pyhd8ed1ab_0        conda-forge     Cached
  + typing_extensions                 4.12.2  pyha770c72_0        conda-forge     Cached
  + dataclasses                          0.8  pyhc8e2a94_3        conda-forge     Cached
  + hyperframe                         6.0.1  pyhd8ed1ab_0        conda-forge     Cached
  + six                               1.16.0  pyh6c4a22f_0        conda-forge     Cached
  + pytz                              2024.1  pyhd8ed1ab_0        conda-forge     Cached
  + zipp                              3.20.1  pyhd8ed1ab_0        conda-forge     Cached
  + attrs                             24.2.0  pyh71513ae_0        conda-forge     Cached
  + pkgutil-resolve-name              1.3.10  pyhd8ed1ab_1        conda-forge     Cached
  + click                              8.1.7  unix_pyh707e725_0   conda-forge     Cached
  + mdurl                              0.1.2  pyhd8ed1ab_0        conda-forge     Cached
  + charset-normalizer                 3.3.2  pyhd8ed1ab_0        conda-forge     Cached
  + hpack                              4.0.0  pyh9f0ad1d_0        conda-forge     Cached
  + pysocks                            1.7.1  pyha2e5f31_6        conda-forge     Cached
  + idna                                 3.8  pyhd8ed1ab_0        conda-forge     Cached
  + certifi                        2024.8.30  pyhd8ed1ab_0        conda-forge     Cached
  + pygments                          2.18.0  pyhd8ed1ab_0        conda-forge     Cached
  + packaging                           24.1  pyhd8ed1ab_0        conda-forge     Cached
  + alabaster                         0.7.16  pyhd8ed1ab_0        conda-forge     Cached
  + tomli                              2.0.1  pyhd8ed1ab_0        conda-forge     Cached
  + imagesize                          1.4.1  pyhd8ed1ab_0        conda-forge     Cached
  + snowballstemmer                    2.2.0  pyhd8ed1ab_0        conda-forge     Cached
  + colorama                           0.4.6  pyhd8ed1ab_0        conda-forge     Cached
  + jedi                              0.19.1  pyhd8ed1ab_0        conda-forge     Cached
  + pexpect                            4.9.0  pyhd8ed1ab_0        conda-forge     Cached
  + prompt-toolkit                    3.0.47  pyha770c72_0        conda-forge     Cached
  + beautifulsoup4                    4.12.3  pyha770c72_0        conda-forge     Cached
  + linkify-it-py                      2.0.3  pyhd8ed1ab_0        conda-forge     Cached
  + comm                               0.2.2  pyhd8ed1ab_0        conda-forge     Cached
  + matplotlib-inline                  0.1.7  pyhd8ed1ab_0        conda-forge     Cached
  + typing-extensions                 4.12.2  hd8ed1ab_0          conda-forge     Cached
  + python-dateutil                    2.9.0  pyhd8ed1ab_0        conda-forge     Cached
  + asttokens                          2.4.1  pyhd8ed1ab_0        conda-forge     Cached
  + latexcodec                         2.0.1  pyh9f0ad1d_0        conda-forge     Cached
  + babel                             2.14.0  pyhd8ed1ab_0        conda-forge     Cached
  + importlib_resources                6.4.4  pyhd8ed1ab_0        conda-forge     Cached
  + importlib-metadata                 8.4.0  pyha770c72_0        conda-forge     Cached
  + markdown-it-py                     3.0.0  pyhd8ed1ab_0        conda-forge     Cached
  + h2                                 4.1.0  pyhd8ed1ab_0        conda-forge     Cached
  + accessible-pygments                0.0.5  pyhd8ed1ab_0        conda-forge     Cached
  + stack_data                         0.6.2  pyhd8ed1ab_0        conda-forge     Cached
  + importlib_metadata                 8.4.0  hd8ed1ab_0          conda-forge     Cached
  + mdit-py-plugins                    0.4.1  pyhd8ed1ab_0        conda-forge     Cached
  + ipython                           8.27.0  pyh707e725_0        conda-forge     Cached
  + greenlet                           3.0.3  py311hdd0406b_0     conda-forge     Cached
  + debugpy                            1.8.5  py311hd89902b_1     conda-forge     Cached
  + tornado                            6.4.1  py311h3336109_1     conda-forge     Cached
  + pyzmq                             26.2.0  py311h95f92fe_0     conda-forge     Cached
  + psutil                             6.0.0  py311h72ae277_0     conda-forge     Cached
  + brotli-python                      1.1.0  py311hd89902b_2     conda-forge     Cached
  + markupsafe                         2.1.5  py311h3336109_1     conda-forge     Cached
  + rpds-py                           0.20.0  py311h95688db_1     conda-forge     Cached
  + pyyaml                             6.0.2  py311h3336109_1     conda-forge     Cached
  + docutils                          0.20.1  py311h6eed73b_3     conda-forge     Cached
  + cffi                              1.17.1  py311h137bacd_0     conda-forge     Cached
  + jupyter_core                       5.7.2  py311h6eed73b_0     conda-forge     Cached
  + sqlalchemy                        2.0.34  py311h3336109_0     conda-forge     Cached
  + zstandard                         0.23.0  py311hdf6fcd6_1     conda-forge     Cached
  + jinja2                             3.1.4  pyhd8ed1ab_0        conda-forge     Cached
  + referencing                       0.35.1  pyhd8ed1ab_0        conda-forge     Cached
  + pybtex                            0.24.0  pyhd8ed1ab_2        conda-forge     Cached
  + jupyter_client                     8.6.2  pyhd8ed1ab_0        conda-forge     Cached
  + urllib3                            2.2.2  pyhd8ed1ab_1        conda-forge     Cached
  + jsonschema-specifications      2023.12.1  pyhd8ed1ab_0        conda-forge     Cached
  + ipykernel                         6.29.5  pyh57ce528_0        conda-forge     Cached
  + requests                          2.32.3  pyhd8ed1ab_0        conda-forge     Cached
  + jsonschema                        4.23.0  pyhd8ed1ab_0        conda-forge     Cached
  + sphinx                             7.4.7  pyhd8ed1ab_0        conda-forge     Cached
  + sphinxcontrib-applehelp            2.0.0  pyhd8ed1ab_0        conda-forge     Cached
  + nbformat                          5.10.4  pyhd8ed1ab_0        conda-forge     Cached
  + sphinxcontrib-qthelp               2.0.0  pyhd8ed1ab_0        conda-forge     Cached
  + nbclient                          0.10.0  pyhd8ed1ab_0        conda-forge     Cached
  + jupytext                          1.16.4  pyh80e38bb_0        conda-forge     Cached
  + sphinxcontrib-devhelp              2.0.0  pyhd8ed1ab_0        conda-forge     Cached
  + jupyter-cache                      1.0.0  pyhd8ed1ab_0        conda-forge     Cached
  + sphinxcontrib-htmlhelp             2.1.0  pyhd8ed1ab_0        conda-forge     Cached
  + sphinxcontrib-serializinghtml     1.1.10  pyhd8ed1ab_0        conda-forge     Cached
  + pydata-sphinx-theme               0.15.4  pyhd8ed1ab_0        conda-forge     Cached
  + sphinx-design                      0.6.1  pyhd8ed1ab_1        conda-forge     Cached
  + sphinx-togglebutton                0.3.2  pyhd8ed1ab_0        conda-forge     Cached
  + sphinx-copybutton                  0.5.2  pyhd8ed1ab_0        conda-forge     Cached
  + myst-parser                        2.0.0  pyhd8ed1ab_0        conda-forge     Cached
  + sphinx-thebe                       0.3.1  pyhd8ed1ab_0        conda-forge     Cached
  + sphinx-jupyterbook-latex           1.0.0  pyhd8ed1ab_0        conda-forge     Cached
  + sphinx-external-toc                1.0.1  pyhd8ed1ab_0        conda-forge     Cached
  + sphinx-multitoc-numbering          0.1.3  pyhd8ed1ab_0        conda-forge     Cached
  + sphinx-comments                    0.0.3  pyh9f0ad1d_0        conda-forge     Cached
  + sphinx-book-theme                  1.1.3  pyhd8ed1ab_0        conda-forge     Cached
  + myst-nb                            1.1.1  pyhd8ed1ab_0        conda-forge     Cached
  + pybtex-docutils                    1.0.3  py311h6eed73b_1     conda-forge     Cached
  + sphinxcontrib-bibtex               2.6.2  pyhd8ed1ab_0        conda-forge     Cached
  + jupyter-book                       1.0.2  pyhd8ed1ab_0        conda-forge     Cached

  Summary:

  Install: 130 packages

  Total download: 0 B

──────────────────────────────────────────────────────────────────────────────────────────
...
...
...

Transaction finished

To activate this environment, use:

    micromamba activate /Users/terasaki/work/atelierarith/tensor4all/T4AJuliaTutorials/.CondaPkg/env

Or to execute a single command in this environment, use:

    micromamba run -p /Users/terasaki/work/atelierarith/tensor4all/T4AJuliaTutorials/.CondaPkg/env mycommand

[jupytext] Reading compress.jl in format jl
[jupytext] Setting kernel julia-1.10
[jupytext] Updating notebook metadata with '{"kernelspec": {"name": "julia-1.10", "language": "julia", "display_name": "Julia 1.10.5"}}'
...
...
...
looking for now-outdated files... none found
pickling environment... done
checking consistency... done
preparing documents... done
copying assets...
copying static files... done
copying extra files... done
copying assets: done
writing output... [100%] ipynbs/quantics2d
generating indices... genindex done
writing additional pages... search done
dumping search index in English (code: en)... done
dumping object inventory... done
[etoc] missing index.html written as redirect to 'ipynbs/index.html'
build succeeded.

The HTML pages are in _build/html.

===============================================================================

Finished generating HTML for book.
Your book's HTML pages are here:
    _build/html/
You can look at your book by opening this file in a browser:
    _build/html/index.html
Or paste this line directly into your browser bar:
    file:///Users/terasaki/work/atelierarith/tensor4all/T4AJuliaTutorials/_build/html/index.html

===============================================================================

imac:T4AJuliaTutorials%
```

