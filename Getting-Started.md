
### Navigate this page
1. [[The Jupyter notebook]]
1. [[UWGeodynamics import]]      
1. [[Working with Units]]

## The *Jupyter* notebook

The [Jupyter|https://jupyter.org] notebook provides a powerfull environment for
the development and analysis of Underworld model.

## *UWGeodynamics* import

*UWGeodynamics* can be imported as follow:

```python
import UWGeodynamics as GEO
```

## Working with units

*UWGeodynamics* uses *[[Pint|https://pint.readthedocs.io/en/latest]]*, a Python package to define, 
operate and manipulate **physical quantities** (A numerical value with unit of measurement). 
Pint is a very powerful package that handles conversion and operation between units.

We recommend using SI units but other systems are also available.

*[[Pint|https://pint.readthedocs.io/en/latest]]* **Unit Registry** can be used as follow:

```python
import UWGeodynamics as GEO
u = GEO.UnitRegistry
```
or simply

```python
u = GEO.u
```

You can have a quick overview of all the units available by hitting  <kbd>tab</kbd> after the "." of the
u object.

[[img/tabtab.gif]]

Quantities can then be defined as follow:

```python
length = 100. * u.kilometer
width = 50. * u.kilometer
gravity = 9.81 * u.meter / u.second**2
```

*[[Pint|https://pint.readthedocs.io/en/latest]]* offers the possibility to append a prefix to the units. 
1 million year can thus be defined as follow:

```python
1.0 * u.megayear
```
