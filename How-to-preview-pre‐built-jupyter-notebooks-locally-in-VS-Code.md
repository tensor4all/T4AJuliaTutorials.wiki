# How to preview pre-built jupyter notebooks locally in VS Code

In this page shows how to preview our pre-built jupyter notebooks locally in VS Code. We assume you already installed [Julia](https://julialang.org/) via [juliaup](https://github.com/JuliaLang/juliaup), [Visual Studio Code(VS Code)](https://code.visualstudio.com/) and [The Julia extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=julialang.language-julia).

## Install Julia

On macOS and Linux

```sh
$ curl -fsSL https://install.julialang.org | sh -s -- --yes
```

On Windows

```powershell
PS> winget install julia -s msstore
```

## Download pre-built jupyter noteobooks

Open web browser and navigate to [ipynb/preview](https://github.com/tensor4all/T4AJuliaTutorials/releases/tag/ipynbs%2Fpreview) to get pre-bilt jupyter notebooks.

On macOS and Linux:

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

## Ensure extensions for VS Code are installed

```
code --install-extension ms-toolsai.jupyter 
code --install-extension julialang.language-julia
```

## Launch VS Code

```sh
code .
```

The following screenshot pops up on your screen.

<img width="1274" alt="image" src="https://github.com/user-attachments/assets/016e4eb3-436c-4a1e-a807-9d95cd150c0a">

Let's click `quantics1d.ipynb` to open it. VS Code exntension renders Jupyter Notebook without Python.

<img width="1260" alt="image" src="https://github.com/user-attachments/assets/8d06562f-3354-41ae-9310-7e46e617d0cb">

If `Detecting Kernels`(top right on the screenshot above) persists, we should select Jupyter kernel manually.

- Click `Detecting Kernels`
- Select `Julia`

<img width="1060" alt="image" src="https://github.com/user-attachments/assets/fe284ace-058c-4e18-b975-fdbea243806a">

- Select `Julia release channel Julia VS Code extension`

<img width="1028" alt="image" src="https://github.com/user-attachments/assets/ea263981-2195-4225-a997-68467fe72b26">

We will find `Detecting Kernels` is replaced with `Julia release channel`(see the screenshot below):

<img width="1261" alt="image" src="https://github.com/user-attachments/assets/be2ae674-aeef-4b0e-8835-b21c586f66c7">

As in Jupyter Notebook, which is available in a web browser, Shift + Enter can be used to execute the selected cell.
