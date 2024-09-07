# How to Configure a Development Environment on Windows
Introduction

This guide provides step-by-step instructions on how to set up a development environment on macOS.

## What You Will Learn

You will learn how to install various commands like `git`, `julia`, `make`, and `code` using [Homebrew](https://brew.sh/).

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
% curl -fsSL https://install.julialang.org | sh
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
