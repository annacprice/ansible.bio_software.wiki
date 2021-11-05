Conda is package manager that can be used to easily install software. Conda can create separate environments for software, to keep software packages isolated from each other, this can avoid problems with conflicting software dependencies.

The default conda environment called `base`. You should not use `base` for installing new software packages and instead you should create a new environment.

E.g. To create a new environment:
```
conda create --name myEnvName 
```
To activate the new environment
```
conda activate myEnvName
```
and deactivate
```
conda deactivate
```
To install a new software package (e.g. trim-galore) in your current environment:
```
conda install trim-galore
```
To see a list of all your environments:
```
conda info --envs
```
