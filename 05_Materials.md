
# coding: utf-8

# # UWGeodynamics Materials

import UWGeodynamics as GEO

u = GEO.u

Model = GEO.Model(elementRes=(64,64),
                  minCoord=(0.*u.kilometer, 0.* u.kilometer),
                  maxCoord=(64.* u.kilometer, 64 * u.kilometer))


material1 = Model.add_material(name="Material 1")


Model.materials


# ## Material shape
# 
# 

shape = GEO.shapes.Layer(top=30.*u.kilometer, bottom=0.*u.kilometer)


material2 = Model.add_material(name="Material 2", shape=shape)


Fig = Model.plot.material(projected=False, figsize=(400, 400), fn_size=3.0)


# #### Disk

disk = GEO.shapes.Disk(center=(32. * u.kilometer, 32. * u.kilometer), radius=10.*u.kilometer)

material3 = Model.add_material(name="Material 3", shape=disk)


Fig = Model.plot.material(figsize=(400, 400))


# #### Polygon

polygon = GEO.shapes.Polygon(vertices=[(10.* u.kilometer, 10.*u.kilometer),
                                       (20.* u.kilometer, 35.*u.kilometer),
                                       (35.* u.kilometer, 5.*u.kilometer)])
material4 = Model.add_material(name="Material 4", shape=polygon)


Fig = Model.plot.material()


# ##### Annulus

annulus = GEO.shapes.Annulus(center=(35.*u.kilometer, 50.*u.kilometer), r1=5.*u.kilometer, r2=10.*u.kilometer)

material5 = Model.add_material(name="Material 5", shape=annulus)


Fig = Model.plot.material()


# ### Material attributes, property

Model.density = 200. * u.kg / u.m**3
material2.density = 3000 * u.kilogram / u.meter**3


Fig = Model.plot.density(projected=False, figsize=(400, 400))


Model.viscosity = 1e17 * u.pascal * u.second
material2.viscosity = 1e21 * u.pascal * u.second
material3.viscosity = 1e22 * u.pascal * u.second
material4.viscosity = 1e20 * u.pascal * u.second
material5.viscosity = 1e19 * u.pascal * u.second


Fig = Model.plot.viscosity(projected=False, figsize=(400, 400))

