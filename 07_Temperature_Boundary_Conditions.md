
# Temperature Boundary Conditions


```python
import UWGeodynamics as GEO
```




```python
u = GEO.u
```


```python
Model = GEO.Model(elementRes=(64, 64),
                  minCoord=(0. * u.kilometer, 0. * u.kilometer),
                  maxCoord=(64. * u.kilometer, 64. * u.kilometer))
```


```python
Model.set_temperatureBCs(top=500. * u.degK, bottom=1600. * u.degK)
```


```python
Fig = Model.plot.temperature()
```




```python
Model.set_temperatureBCs(right=500. * u.degK, left=1600. * u.degK)
```


```python
Fig = Model.plot.temperature()
```


