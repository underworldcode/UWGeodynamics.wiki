
# Velocity Boundary Conditions

Kinematic or mechanichal boundary conditions are a critical part of any geodynamic model design.
In the following, we quickly detail the options available to define boundary conditions in Underworld using the UWGeodynamics module.

How to define boundary conditions and how to make sure those are consistent are questions beyond the scope of this manual.

We will define a simple model for the sake of the example.

```python
>>> import UWGeodynamics as GEO

>>> u = GEO.u

>>> Model = GEO.Model(elementRes=(64, 64),
                      minCoord=(0. * u.kilometer, 0. * u.kilometer),
                      maxCoord=(64. * u.kilometer, 64. * u.kilometer))
```
Kinematic or mechanical boundary conditions are set using the **set_velocityBCs** method. 
Conditions are defined for each wall (left, right, bottom, top, back and front (3D only)).
For each wall, the user must define the condition for each degree of freedom (2 in 2D (x,y), 3 in 3D (x,y,z).

if $V$ is a vector ($V_x$, $V_y$, $V_z$) that we want to apply on the left wall, the *left*
parameter must be defined as follow:

```
left=[Vx, Vy, Vz]
```

In the following example we set the boundary condition to be:

- left wall: $V_x = -1.0 \text{cm / yr}$, $Vy=None$
- right wall: $V_x = 1.0 \text{cm / yr}$, $Vy=None$
- bottom wall: $V_x = None$, $V_y= 0.$ (free slip)

It is an extension model with a total rate of extension equal to 2.0 centimetre / year.
No $V_x$ is prescribed at the bottom, while $V_y$ is set to $0.$ no material will be able to enter or leave the model domain from that side. The material is free to move vertically along the side walls.

```python
>>> Model.set_velocityBCs(left=[1.0*u.centimetre/u.year, None],
                          right=[-1.0*u.centimetre/u.year, None],
                          bottom=[None, 0.],
                          top=[None,0.])

>>> Fig = Model.plot.velocityField()
```

[[/img/mechanicalBCs1.png]]

# Support Conditions

Isostasy is an important concept in geodynamics. It is essentially a consequence of the redistribution of mass within a deforming Earth. One important limitation of our geodynamic model is that we model special cases inside rectangular boxes while earth is actually a sphere. One may however need to provide a way to maintain the volume / mass inside the domain in order to mimic isostasy. There is no ideal way to model isostasy in a boxed model, it is however possible to approach isostasy using a support condition.

Options are to:

- Balance flows using a kinematic condition at the base of the model.
- Balance flows using a stress condition at the base of the model.
- Balance flows along the sides.

## Lecode Isostasy


The Lecode Isostasy submodule provides a way to model isostatic support at the base of the model. It calculates the velocity to apply at the base of each elemental column. It applies the principles of Airy isostatic model by approximating the weight of each column.  The calculation is done dynamically and velocities will change from one step to the next. It is a good option to use in most cases.

The option can be used by creating a LecodeIsostasy object using the `GEO.LecodeIsostasy` class. The object requires the index of the material of reference (the material number). One can apply an average velocity (calculated across each column base) using the `average` parameter (default to False). 

```python
>>> Model.set_velocityBCs(left=[1.0*u.centimetre/u.year, None],
                          right=[-1.0*u.centimetre/u.year, None],
                          bottom=[None, GEO.LecodeIsostasy(reference_mat=Model.index)],
                          top=[None,0.])
```

## Traction Condition (Stress)

Another approach to model isostasy is to defined a stress at the base of the model. This is done using units of stress (derived SI units = pascal). The model will then maintain the stress by adjusting the flow (and thus velocities) across the border.
Units are important: units of stress defines a stress while units of velocity define a velocity.

```python
>>> Model.set_velocityBCs(left=[1.0*u.centimetre/u.year, None],
                          right=[-1.0*u.centimetre/u.year, None],
                          bottom=[None, 10.*u.megapascal],
                          top=[None,0.])
```

# Velocity varying along a wall

It is sometime necessary to define a velocity only for a section of a wall.
That can be done using a **condition**. A condition is a set of rule to apply on a wall.

As an example, we will apply a velocity of $5.0\text{cm/yr}$ for the part of the left wall below 32 kilometre. Velocity is set to be $1.0\text{cm/yr}$ above.


```python
>>> conditions = [(Model.y < GEO.nd(32 * u.kilometer), GEO.nd(5.0 * u.centimeter/u.year)),
                  (True, GEO.nd(1.0*u.centimeter/u.year))]
  
>>> Model.set_velocityBCs(left=[conditions, None],
                          right=[-1.0*u.centimetre/u.year, None],
                          bottom=[None, 10.*u.megapascal],
                          top=[None,0.])
>>> Fig = Model.plot.velocityField()
```

[[/img/mechanicalBCs2.png]]


## IndexSets

(to be implemented)

# 3D Model

Defining boundary conditions for a 3D model is no different than above. The user must define the velocity components with 3 degree of freedom instead of 2.


```python
>>> Model2 = GEO.Model(elementRes=(16, 16, 16),
                       minCoord=(0. * u.kilometer, 0. * u.kilometer, 0. * u.kilometer),
                       maxCoord=(64. * u.kilometer, 64. * u.kilometer, 64. * u.kilometer))
```


```python
>>> Model2.set_velocityBCs(left=[1.0*u.centimetre/u.year, None, 0.],
                           right=[-1.0*u.centimetre/u.year, None, 0.],
                           bottom=[None, None, 0.],
                           top=[None, None, 0.],
                           front=[None, 0., None],
                           back=[None, 0., None])
```

