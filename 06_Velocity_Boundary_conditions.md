
# coding: utf-8

# # Velocity Boundary Conditions

import UWGeodynamics as GEO

u = GEO.u

Model = GEO.Model(elementRes=(64, 64),
                  minCoord=(0. * u.kilometer, 0. * u.kilometer),
                  maxCoord=(64. * u.kilometer, 64. * u.kilometer))


Model.set_velocityBCs(left=[1.0*u.centimetre/u.year, None],
                      right=[-1.0*u.centimetre/u.year, None],
                      bottom=[None, 0.],
                      top=[None,0.])


Fig = Model.plot.velocityField()


# # Support Conditions
# 
# ## Lecode Isostasy

Model.set_velocityBCs(left=[1.0*u.centimetre/u.year, None],
                      right=[-1.0*u.centimetre/u.year, None],
                      bottom=[None, GEO.LecodeIsostasy(reference_mat=Model.index)],
                      top=[None,0.])


# ## Traction Condition (Stress)

Model.set_velocityBCs(left=[1.0*u.centimetre/u.year, None],
                      right=[-1.0*u.centimetre/u.year, None],
                      bottom=[None, 10.*u.megapascal],
                      top=[None,0.])


# # Conditional 

conditions = [(Model.y < GEO.nd(32 * u.kilometer), GEO.nd(5.0 * u.centimeter/u.year)),
              (True, GEO.nd(1.0*u.centimeter/u.year))]

Model.set_velocityBCs(left=[conditions, None],
                      right=[-1.0*u.centimetre/u.year, None],
                      bottom=[None, 10.*u.megapascal],
                      top=[None,0.])


Fig = Model.plot.velocityField()


# ## IndexSets
# 
# (to be implemented)

# # 3D Model

Model2 = GEO.Model(elementRes=(16, 16, 16),
                  minCoord=(0. * u.kilometer, 0. * u.kilometer, 0. * u.kilometer),
                  maxCoord=(64. * u.kilometer, 64. * u.kilometer, 64. * u.kilometer))


Model2.set_velocityBCs(left=[1.0*u.centimetre/u.year, None, 0.],
                      right=[-1.0*u.centimetre/u.year, None, 0.],
                      bottom=[None, None, 0.],
                      top=[None, None, 0.],
                      front=[None, 0., None],
                      back=[None, 0., None])


Fig = Model2.plot.velocityField()

