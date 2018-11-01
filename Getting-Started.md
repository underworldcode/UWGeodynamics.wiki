
### Navigate this page
1. [[The Jupyter notebook|#the-jupyter-notebook]]
1. [[Importing UWGeodynamics]]      
1. [[Working with Units]]
1. [[Scaling a Model]]
1. [[The Model object]]
1. [[The Material object]]
1. [[Materials attributes]]

## The Jupyter notebook

The [[Jupyter|https://jupyter.org]] notebook provides a powerfull environment for
the development and analysis of Underworld model.

## Importing UWGeodynamics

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

## Model Scaling


Model can be scaled using a series of scaling coefficients


```python
import UWGeodynamics as GEO
```

The default scaling coefficients are defined as follow:

| Dimension   | value       |
|-------------|-------------|
|[mass]       |	1.0 kilogram|
|[length]     |	1.0 meter   |
|[temperature]|	1.0 kelvin  |
|[time]       |	1.0 second  |
|[substance]  |	1.0 mole    |

The scaling value can be changed by accessing each scaling coefficient as follow

```python
u = GEO.u

GEO.scaling_coefficients["[length]"] = 3.0 * u.kilometer
GEO.scaling_coefficients["[mass]"] = 4.0 * u.kilogram
GEO.scaling_coefficients["[temperature]"] = 273.15 * u.degK
GEO.scaling_coefficients["[time]"] = 300 * u.years
```

The unit entered are checked internally and an error is raised if the units are incompatible.
The value is automatically converted to the base units (meter, second, degree, etc).

## Scaling a Model

To scale a model, the user must define a serie of characteristic physical values and assign them to the scaling object.

Arguments with units will be scaled by the UWGeodynamics functions.

```python
KL = 100 * u.kilometer  # Characteristic length
Kt = 1. * u.year        # Characteristic time
KM = 3000. * u.kilogram # Characteristic mass
KT = 1200. * u.degK     # Characteristic temperature

GEO.scaling_coefficients["[length]"] = KL
GEO.scaling_coefficients["[time]"] = Kt
GEO.scaling_coefficients["[mass]"]= KM
GEO.scaling_coefficients["[temperature]"] = KT
```

### Tools

It is sometime necessary to scale or convert values back to units.

We provide 2 function to process the conversion:


```python
GEO.nonDimensionalize
GEO.Dimensionalize
```

The nonDimensionalize function is also available as:

```python
GEO.nd
```

### Example

1. define a length of 300 kilometers. 
2. use the GEO.nd function to scale it.
3. convert the value back to SI units.

```python
length = 300. * u.kilometers
scaled_length = GEO.nd(length)
length_meters = GEO.Dimensionalize(scaled_length, u.meters)
```

## The Model object

The central element or "object" of the UWGeodynamics module is the **Model** object.

It has several uses:
- It defines the extent and the outside geometry of your problem.
- It works as a container for the field variables.

It basically defines the universe on which you are going to apply physical rules (Gravity field, boundary condition, composition, temperature etc.)
It is the equivalent of the box in which you would put the sand and silicon if you were to build an analog experiment in a lab. 
One important difference is that the "box" his not empty, it is populated with particles that have already some properties.
The properties are changed by defining new materials.


```python
import UWGeodynamics as GEO
u = GEO.u
Model = GEO.Model(elementRes=(64, 64), 
                  minCoord=(0. * u.kilometer, 0. * u.kilometer),
                  maxCoord=(64. * u.kilometer, 64. * u.kilometer))
```

## The Material object

The *UWGeodynamics* module is designed around the idea of materials, which are essentially
a way to define physical properties across the Model domain.

Materials are defined using the **Material** object as follow:

```python
import UWGeodynamics as GEO

crust = GEO.Material(name="Crust")
```
Typing the name of the material in an empty cell will return a table
which summarizes the property of the material:

[[img/Material1.png]]

As you can see, most of the property are undefined.

They are several ways to define the physical parameters of our Material.

- The first one is to add them directly when creating the object itself:

```python
import UWGeodynamics as GEO

crust = GEO.Material(name="Crust", density=3000*u.kilogram/u.metre**3)

```

- The second option is to change the property after creating the **Material**:

```python
import UWGeodynamics as GEO

crust = GEO.Material(name="Crust")
crust.density = 3000. * u.kilogram / u.metre **3

```

The second option is often easier to read.

**UWGeodynamics contains some basic dimensionality checks. Entering wrong units will
raise an error**	

Material can be added to a model as follow: 
```python
import UWGeodynamics as GEO
u = GEO.u
Model = GEO.Model()
crust = Model.add_material(name="Crust")
```
Although optional, tt is a good idea to give a **name** to the material.
The **Model.add_material** method will return a Material object. 
That object is a python object that will then be used to define the property of the material.


### Material shape

A material (or a phase) is first defined by the space it takes in the box (its shape).

There is a range of shapes available:
    
- [[Layers]]
- [[Polygons]]
- [[Box]]
- [[Disk]]
- [[Annulus]]
- [[MultiShape]] (Combination of any of the above)

#### Layers

```python
shape = GEO.shapes.Layer(top=30.*u.kilometer, bottom=0.*u.kilometer)
material2 = Model.add_material(name="Material 2", shape=shape)
Fig = Model.plot.material(figsize=(400, 400), fn_size=3.0)
```
[[/img/layers.png]]

#### Polygon

```python
polygon = GEO.shapes.Polygon(vertices=[(10.* u.kilometer, 10.*u.kilometer),
                                       (20.* u.kilometer, 35.*u.kilometer),
                                       (35.* u.kilometer, 5.*u.kilometer)])
material4 = Model.add_material(name="Material 4", shape=polygon)
Fig = Model.plot.material(figsize=(400, 400), fn_size=3.0)
```
[[/img/polygon.png]]

#### Box

```python
box = GEO.shapes.Box(top=10.* u.kilometer, bottom=5*u.kilometer,
                     minX=10.*u.kilometer, maxX=15*u.kilometer)
material4 = Model.add_material(name="Material 3", shape=box)
Fig = Model.plot.material(figsize=(400, 400), fn_size=3.0)
```

[[/img/box.png]]

#### Disk

```python
disk = GEO.shapes.Disk(center=(32. * u.kilometer, 32. * u.kilometer), radius=10.*u.kilometer)
material3 = Model.add_material(name="Material 3", shape=disk)
Fig = Model.plot.material(figsize=(400, 400), fn_size=3.0)
```
[[/img/disk.png]]

#### Annulus

```python
annulus = GEO.shapes.Annulus(center=(35.*u.kilometer, 50.*u.kilometer),
                             r1=5.*u.kilometer, 
                             r2=10.*u.kilometer)

material5 = Model.add_material(name="Material 5", shape=annulus)
Fig = Model.plot.material(figsize=(400, 400), fn_size=3.0)
```
[[/img/annulus.png]]

#### MultiShape

Several shapes can be combined to form a material shape:

```python
disk1 = GEO.shapes.Disk(center=(10. * u.kilometer, 10. * u.kilometer), radius=10.*u.kilometer)
disk2 = GEO.shapes.Disk(center=(20. * u.kilometer, 20. * u.kilometer), radius=5.*u.kilometer)
shape = GEO.shapes.MultiShape([disk1, disk2])
material6 = Model.add_material(name="Material 6", shape=shape)
Fig = Model.plot.material(figsize=(400, 400), fn_size=3.0)
```

[[/img/multishape.png]]

### Material Attributes 

```python
Model.density = 200. * u.kg / u.m**3
material2.density = 3000 * u.kilogram / u.meter**3
Fig = Model.plot.density(figsize=(400, 400))
```
[[/img/density.png]]

