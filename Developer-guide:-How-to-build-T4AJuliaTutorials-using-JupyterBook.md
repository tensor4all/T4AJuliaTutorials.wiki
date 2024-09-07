# Preparation

### Install Julia

Install `julia` command using [juliaup](https://github.com/JuliaLang/juliaup).

On Windows Julia and Juliaup can be installed directly from the Windows store. One can also install exactly the same version by executing


<!-- #region -->
```powershell
PS> winget install julia -s msstore
```

<!-- #endregion -->

on a command line.

Juliaup can be installed on Linux or Mac by executing


<!-- #region -->
```sh
$ curl -fsSL https://install.julialang.org | sh
```

<!-- #endregion -->

in a shell.

You can check that `julia` is installed correctly by simply running `julia` in your terminal:

```julia-repl
               _
   _       _ _(_)_     |  Documentation: https://docs.julialang.org
  (_)     | (_) (_)    |
   _ _   _| |_  __ _   |  Type "?" for help, "]?" for Pkg help.
  | | | | | | |/ _` |  |
  | | |_| | | | (_| |  |  Version 1.10.1 (2024-02-13)
 _/ |\__'_|_|_|\__'_|  |  Official https://julialang.org/ release
|__/                   |

julia>
```

The REPL greets you with a banner and a `julia>` prompt. Let's display "Hello World":

```julia-repl
julia> println("Hello World")
```

To see the environment in which Julia is running, you can use `versioninfo()`.

```julia-repl
julia> versioninfo()
```

To exit the interactive session, type `exit()` followed by the return or enter key:

```julia-repl
julia> exit()
```

See the official documentation at [The Julia REPL](https://docs.julialang.org/en/v1/stdlib/REPL/) to learn more.

### Install required packages

One can install required packages by running the following command on your shell:


<!-- #region -->
```sh
git clone git@github.com:tensor4all/T4AJuliaTutorials.git
cd T4AJuliaTutorials
julia --project scripts/setup.jl
```

<!-- #endregion -->

Here, the `--project` option activates our project, which is characterized by `Project.toml`, and `scripts/setup.jl` installs dependencies needed to run our notebooks.

<!-- #region -->
Keep in mind that [Quantics.jl](https://github.com/tensor4all/Quantics.jl) is not registered in [Julia's General registry](https://github.com/JuliaRegistries/General/tree/master). To run `qft.jl`, we need to add [T4ARegistry](https://github.com/tensor4all/T4ARegistry).

```sh
julia --project -e 'using Pkg; Pkg.Registry.add(RegistrySpec(url="https://github.com/tensor4all/T4ARegistry.git"))'
```

<!-- #endregion -->

### Print out the status of the project

Having trouble? Try the following command in your Julia's REPL. On GitHub Actions instance we'll get:


```julia
using Dates;
now(UTC);
VERSION # display Julia version
using Pkg;
Pkg.status();
```

```
Status `~/work/T4AJuliaTutorials/T4AJuliaTutorials/Project.toml`
  [992eb4ea] CondaPkg v0.2.23
  [7073ff75] IJulia v1.25.0
  [9136182c] ITensors v0.6.17
  [b964fa9f] LaTeXStrings v1.3.1
  [16fef848] LiveServer v1.3.1
  [91a5bcdd] Plots v1.40.8
  [6099a3de] PythonCall v0.9.23
  [87f76fb3] Quantics v0.3.8
  [634c7f73] QuanticsGrids v0.3.2
  [b11687fd] QuanticsTCI v0.7.0
  [9f0aa9f4] TCIITensorConversion v0.1.4
  [b261b2ec] TensorCrossInterpolation v0.9.12
  [de0858da] Printf
```