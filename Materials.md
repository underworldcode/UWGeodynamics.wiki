
# UWGeodynamics Materials

The *UWGeodynamics* module is designed around the idea of materials, which are essentially a way to define physical properties across the Model domain.

First lets define a *Model*:


```python
import UWGeodynamics as GEO

>>> u = GEO.u

>>> Model = GEO.Model(elementRes=(64,64),
                      minCoord=(0.*u.kilometer, 0.* u.kilometer),
                      maxCoord=(64.* u.kilometer, 64 * u.kilometer))
```

Material can then be added to the model as follow. It is a good idea to give the material.
The **Model.add_material** method will return a Material object. That object is a python object that will then be used to define the property of the material.

Lets create a material called "Material 1".

```python
>>> material1 = Model.add_material(name="Material 1")
```

## Material shape

A material (or a phase) is first defined by the space it takes in the box (its shape).

There is a range of shapes available:
    
- Layers,
- Polygons,
- Box,
- Disk,
- Annulus,
- MultiShape (Combination of any of the above)

### Layers

```python
>>> shape = GEO.shapes.Layer(top=30.*u.kilometer, bottom=0.*u.kilometer)
>>> material2 = Model.add_material(name="Material 2", shape=shape)
>>> Fig = Model.plot.material(figsize=(400, 400), fn_size=3.0)
```
[[/img/layers.png]]

#### Polygon

```python
>>> polygon = GEO.shapes.Polygon(vertices=[(10.* u.kilometer, 10.*u.kilometer),
                                           (20.* u.kilometer, 35.*u.kilometer),
                                           (35.* u.kilometer, 5.*u.kilometer)])
>>> material4 = Model.add_material(name="Material 4", shape=polygon)
>>> Fig = Model.plot.material(figsize=(400, 400), fn_size=3.0)
```
[[/img/polygon.png]]

#### Box

```python
>>> box = GEO.shapes.Box(top=10.* u.kilometer, bottom=5*u.kilometer,
                         minX=10.*u.kilometer, maxX=15*u.kilometer)
>>> material4 = Model.add_material(name="Material 3", shape=box)
>>> Fig = Model.plot.material(figsize=(400, 400), fn_size=3.0)
```

[[/img/box.png]]

#### Disk

```python
>>> disk = GEO.shapes.Disk(center=(32. * u.kilometer, 32. * u.kilometer), radius=10.*u.kilometer)
>>> material3 = Model.add_material(name="Material 3", shape=disk)
>>> Fig = Model.plot.material(figsize=(400, 400), fn_size=3.0)
```
[[/img/disk.png]]

##### Annulus

```python
>>> annulus = GEO.shapes.Annulus(center=(35.*u.kilometer, 50.*u.kilometer),
                                 r1=5.*u.kilometer, 
                                 r2=10.*u.kilometer)

>>> material5 = Model.add_material(name="Material 5", shape=annulus)
>>> Fig = Model.plot.material(figsize=(400, 400), fn_size=3.0)
```

[[/img/annulus.png]]

#### Multi Shape

Several shapes can be combined to form a material shape:

```python
>>> disk1 = GEO.shapes.Disk(center=(10. * u.kilometer, 10. * u.kilometer), radius=10.*u.kilometer)
>>> disk2 = GEO.shapes.Disk(center=(20. * u.kilometer, 20. * u.kilometer), radius=5.*u.kilometer)
>>> shape = GEO.shapes.MultiShape([disk1, disk2])
>>> material6 = Model.add_material(name="Material 6", shape=shape)
>>> Fig = Model.plot.material(figsize=(400, 400), fn_size=3.0)
```

[[/img/multishape.png]]



### Material attributes, property

```python
>>> Model.density = 200. * u.kg / u.m**3
>>> material2.density = 3000 * u.kilogram / u.meter**3
>>> Fig = Model.plot.density(figsize=(400, 400))
```
[[/img/density.png]]

