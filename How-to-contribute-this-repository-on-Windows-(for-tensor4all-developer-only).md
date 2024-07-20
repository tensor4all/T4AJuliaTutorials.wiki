# Open Windows PowerShell to run commands

Open Windows PowerShell and navigate your working directory. In the following, we assume the working directory is `work/tensor4all` relative to the user's home directory. In Unix operating systems this corresponds to `$HOME/work/tensor4all`.

```powershell
PS C:\path\to\somewhere> cd ~
PS C:\Users\teras> pwd

Path
----
C:\Users\teras


PS C:\Users\teras> mkdir .\work\tensor4all\


    Directory: C:\Users\teras\work


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         7/20/2024  11:38 AM                tensor4all


PS C:\Users\teras> cd .\work\tensor4all\
PS C:\Users\teras\work\tensor4all> pwd

Path
----
C:\Users\teras\work\tensor4all


```

## Clone this repository

In this section we assume we have installed `git` command on your Windows machine.
To clone our repository, run the following command with SSH protocol:

```powershell
PS> git clone git@github.com:tensor4all/T4AJuliaTutorials.git
Cloning into 'T4AJuliaTutorials'...
The authenticity of host 'github.com (...)' can't be established.
ED25519 key fingerprint is ......
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```


