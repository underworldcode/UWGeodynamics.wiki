
# coding: utf-8

# # Passive Tracers

import UWGeodynamics as GEO

u = GEO.u

Model = GEO.Model(elementRes=(64,64),
                  minCoord=(0.*u.kilometer, 0.* u.kilometer),
                  maxCoord=(64.* u.kilometer, 64 * u.kilometer))


import numpy as np

x = np.linspace(Model.minCoord[0], Model.maxCoord[0], 1000)
y = 32. * u.kilometer


P = Model.add_passive_tracers(vertices=[x,y])

