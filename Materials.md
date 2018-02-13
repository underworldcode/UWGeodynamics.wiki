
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

Lets now have a look at our newly defined material:

```python
>>> material1
```

 | **Material 1**             |                | 
 | ---------------------------| ---------------| 
 | Density                    | Constant (0.0) | 
 | Radiogenic Heat Production | 0.0            | 
 | Diffusivity                | None           |   
 | Capacity                   | None           | 
 | Min Viscosity Limit        | None           | 
 | Max Viscosity Limit        | None           | 
 | **Rheology**               |                | 


You can see that there is not much defined yet. The material density is 0.0 and the radiogenic heat production is also 0.0. etc.

```python
>>> Model.materials
```

## Material shape

```python
>>> shape = GEO.shapes.Layer(top=30.*u.kilometer, bottom=0.*u.kilometer)
>>> material2 = Model.add_material(name="Material 2", shape=shape)
>>> Fig = Model.plot.material(projected=False, figsize=(400, 400), fn_size=3.0)
```
[[/img/material1.png]]

#### Disk

```python
>>> disk = GEO.shapes.Disk(center=(32. * u.kilometer, 32. * u.kilometer), radius=10.*u.kilometer)
>>> material3 = Model.add_material(name="Material 3", shape=disk)
>>> Fig = Model.plot.material(figsize=(400, 400))
```
[[/img/material2.png]]


#### Polygon

```python
>>> polygon = GEO.shapes.Polygon(vertices=[(10.* u.kilometer, 10.*u.kilometer),
                                           (20.* u.kilometer, 35.*u.kilometer),
                                           (35.* u.kilometer, 5.*u.kilometer)])
>>> material4 = Model.add_material(name="Material 4", shape=polygon)
>>> Fig = Model.plot.material()
```

[[/img/material3.png]]

##### Annulus

```python
>>> annulus = GEO.shapes.Annulus(center=(35.*u.kilometer, 50.*u.kilometer),
                                 r1=5.*u.kilometer, 
                                 r2=10.*u.kilometer)

>>> material5 = Model.add_material(name="Material 5", shape=annulus)
>>> Fig = Model.plot.material()
```

[[/img/material4.png]]


### Material attributes, property

```python
>>> Model.density = 200. * u.kg / u.m**3
>>> material2.density = 3000 * u.kilogram / u.meter**3
>>> Fig = Model.plot.density(projected=False, figsize=(400, 400))

[[/img/material5.png]]

