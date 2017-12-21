
# coding: utf-8

# # UWGeodynamics "Model"

import UWGeodynamics as GEO


u = GEO.u


Model = GEO.Model(elementRes=(64, 64), 
                  minCoord=(0. * u.kilometer, 0. * u.kilometer),
                  maxCoord=(64. * u.kilometer, 64. * u.kilometer))

