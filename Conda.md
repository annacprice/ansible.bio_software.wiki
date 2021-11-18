Conda is package manager that can be used to easily install software. Conda can create separate environments for software, to keep software packages isolated from each other, this can avoid problems with conflicting software dependencies.


## Managing environments ##
The default conda environment called `base`. You should not use `base` for installing new software packages and instead you should create a new environment to keep software packages isolated from each other.

E.g. To create a new environment:
```
conda create --name myEnvName 
```
To activate the new environment
```
conda activate myEnvName
```
to deactivate your current conda environment
```
conda deactivate
```
To see a list of all your environments:
```
conda info --envs
```
## Managing Packages ##
To search the conda repositories to see if a package is available
```
conda search packageName
```
To install a new software package in your current environment
```
conda install packageName
```
To check the conda packages installed in your current environment
```
conda list
```

## Managing Python ##
If you want to use a different version of python within your conda environment, you can specify this on the command line when creating the environment, e.g.
```
conda create --name myEnvName python=3.5
```

