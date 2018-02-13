
# Temperature Boundary Conditions


```python
>>> import UWGeodynamics as GEO
```

```python
>>> u = GEO.u
```


```python
>>> Model = GEO.Model(elementRes=(64, 64),
                      minCoord=(0. * u.kilometer, 0. * u.kilometer),
                      maxCoord=(64. * u.kilometer, 64. * u.kilometer))
```

## Setting absolute temperatures

Setting the temperature at the top of a model to be $500 \text{kelvin}$ at the top and $1600 \text{kelvin}$ at the bottom is done as follow.

```python
>>> Model.set_temperatureBCs(top=500. * u.degK, bottom=1600. * u.degK)
>>> Fig = Model.plot.temperature()
```
[[/img/thermalBCs1.png]]

You can of course define temperatures on the sidewalls:

```python
>>> Model.set_temperatureBCs(right=500. * u.degK, left=1600. * u.degK)
>>> Fig = Model.plot.temperature()
```
[[/img/thermalBCs2.png]]

## Setting Heat flux

```python
>>> Model.capacity    = 1000. * u.joule / (u.kelvin * u.kilogram)
>>> Model.density = 3300 * u.kilogram / u.metre**3
>>> Model.set_temperatureBCs(top=500. * u.degK, bottom=-0.22 * u.milliwatt / u.metre**2, bottom_material=Model)
```
