
# Initialize /  run the Model

## Initial temperature Field


```python
import UWGeodynamics as GEO

u = GEO.u

Model = GEO.Model(elementRes=(64, 64),
                  minCoord=(0. * u.kilometer, 0. * u.kilometer),
                  maxCoord=(64. * u.kilometer, 64. * u.kilometer))
```




```python
Model.set_temperatureBCs(top=273.15 * u.degK, bottom=1603.15 * u.degK)
```


```python
Fig = Model.plot.temperature()
```




```python
Model.diffusivity = 1.0 * u.centimetre**2 / u.hour
Model.radiogenicHeatProd = 0.0 * u.microwatt
```


```python
Model.solve_temperature_steady_state()
```


```python
Fig = Model.plot.temperature()
```


