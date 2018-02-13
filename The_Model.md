
# UWGeodynamics "Model"

The central element or "object" of the UWGeodynamics module is the *Model* object.

It has several uses:
- It defines the extent and the outside geometry of your problem.
- It works as a container for the field variables.

It basically defines the universe on which you are going to apply physical rules (Gravity field, boundary condition, composition, temperature etc.)
It is the equivalent of the box in which you would put the sand and silicon if you were to build an analog experiment in a lab. 
One important difference is that the "box" his not empty, it is populated with particles that have already some properties.
The properties are changed by defining new materials.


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
