
# UWGeodynamics Local Installation Procedure


## Requirements

- A Working version of Underworld2 >=2.6.0

(You can check what version is available by running)

```bash
module avail underworld
```

### Installing Underworld in NCI Raijin


```


## Pip install (recommended)


The UWGeodynamics module can be installed directly from the Python Package Index:

```
    pip install UWGeodynamics
```

or

```
    pip install UWGeodynamics --user
```

## Install from sources

The module source files are available through [github](https://github.com/rbeucher/UWGeodynamics.git)

```
    git clone https://github.com/rbeucher/UWGeodynamics.git
```

It can then be installed globally on your system using

```
    pip install -e UWGeodynamics
```

We recommend using a local install of the package

```
    pip install -e UWGeodynamics --user
```

## Install on raijin


The module can be installed on raijin using the same procedure


```
    module load python
    pip install UWGeodynamics --user
```

## Importing the module


We recommand using:

```
   import UWGeodynamics as GEO
```
