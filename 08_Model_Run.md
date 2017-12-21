
# coding: utf-8

# # Initialize /  run the Model

# ## Initial temperature Field

import UWGeodynamics as GEO

u = GEO.u

Model = GEO.Model(elementRes=(64, 64),
                  minCoord=(0. * u.kilometer, 0. * u.kilometer),
                  maxCoord=(64. * u.kilometer, 64. * u.kilometer))


Model.set_temperatureBCs(top=273.15 * u.degK, bottom=1603.15 * u.degK)


Fig = Model.plot.temperature()


Model.diffusivity = 1.0 * u.centimetre**2 / u.hour
Model.radiogenicHeatProd = 0.0 * u.microwatt


Model.solve_temperature_steady_state()


Fig = Model.plot.temperature()

