
# coding: utf-8

# # Temperature Boundary Conditions

import UWGeodynamics as GEO


u = GEO.u


Model = GEO.Model(elementRes=(64, 64),
                  minCoord=(0. * u.kilometer, 0. * u.kilometer),
                  maxCoord=(64. * u.kilometer, 64. * u.kilometer))


Model.set_temperatureBCs(top=500. * u.degK, bottom=1600. * u.degK)


Fig = Model.plot.temperature()


Model.set_temperatureBCs(right=500. * u.degK, left=1600. * u.degK)


Fig = Model.plot.temperature()

