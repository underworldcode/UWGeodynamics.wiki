
# Working with units


SIunits (or any other system units) can be used in UWGeodynamics.

We provide a unit registry that can be used as follow:


```python
import UWGeodynamics as GEO
```




```python
u = GEO.UnitRegistry
```

or simply


```python
u = GEO.u
```

You can have a quick overview of all the units available by hitting  <kbd>tab</kbd> after the "." of the
u object.

![example](./gif1.gif)

Quantities can then be defined as follow


```python
length = 100. * u.kilometer
width = 50. * u.kilometer
gravity = 9.81 * u.meter / u.second**2
```
