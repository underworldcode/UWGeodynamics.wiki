
# UWGeodynamics "Model"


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
