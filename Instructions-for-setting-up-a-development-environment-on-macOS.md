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

