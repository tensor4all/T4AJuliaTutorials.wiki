# How to preview pre-built jupyter notebooks locally in VS Code

In this page shows how to preview our pre-built jupyter notebooks locally in VS Code. We assume you already installed [Julia](https://julialang.org/) via [juliaup](https://github.com/JuliaLang/juliaup), [Visual Studio Code(VS Code)](https://code.visualstudio.com/) and [The Julia extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=julialang.language-julia).

## Download pre-built jupyter noteobooks

Open web browser and navigate to [ipynb/preview](https://github.com/tensor4all/T4AJuliaTutorials/releases/tag/ipynbs%2Fpreview) to get pre-bilt jupyter notebooks.

On macOS or Linux:

```sh
$ wget https://github.com/tensor4all/T4AJuliaTutorials/releases/download/ipynbs%2Fpreview/ipynbs.zip
$ unzip ipynbs.zip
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
$ ls
Manifest.toml                 plots.ipynb
Project.toml                  qft.ipynb
compress.ipynb                quantics1d.ipynb
index.ipynb                   quantics1d_advanced.ipynb
interfacingwithitensors.ipynb quantics2d.ipynb
ipynbs.zip
```

On Windows:

```powershell
PS> wget https://github.com/tensor4all/T4AJuliaTutorials/releases/download/ipynbs%2Fpreview/ipynbs.zip -O ipynbs.zip
PS> Expand-Archive -Path ipynbs.zip -DestinationPath .
```

## Launch VS Code

On macOS or Linux

```sh
$ code .
```

On Windows

```powershell
PS> code .
```

